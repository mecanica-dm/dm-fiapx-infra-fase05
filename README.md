# DM FIAP X - Infraestrutura Kubernetes (Terraform + Kubernetes)

![Kubernetes](https://img.shields.io/badge/K8s-1.32-blue?logo=kubernetes)
![Terraform](https://img.shields.io/badge/Terraform-1.15.4-purple?logo=terraform)
![AWS](https://img.shields.io/badge/AWS-EKS-orange?logo=amazon-aws)

Repositório de infraestrutura que provisiona o cluster **Amazon EKS** e os add-ons de
plataforma (API Gateway Kong, metrics-server e a stack de observabilidade no New Relic)
para a aplicação **DM FIAP X** em produção.

> **Fronteira importante:** este repositório cuida do **cluster e dos add-ons**.
> Os manifests da aplicação (Deployment, Service, Ingress, HPA, seed/migrações),
> a imagem e os secrets da aplicação vivem no **repositório da app**.

## Estrutura

```
.
├── main.tf                 # VPC, EKS, namespaces, SSM compartilhado, SG da Lambda
├── variables.tf            # variáveis do módulo raiz
├── providers.tf            # providers aws/kubernetes + backend S3
├── outputs.tf              # cluster_name, cluster_endpoint, vpc_id, observability_enabled
├── k8s/
│   └── addons/
│       ├── kong/kong.yaml
│       ├── metrics-server/components.yaml
│       └── observability/
│           ├── kube-state-metrics.yaml
│           ├── prometheus-agent.yaml
│           └── otel-collector.yaml
└── .github/workflows/
    ├── ci-cd.yml           # Terraform + add-ons
    └── destroy.yml         # botão vermelho
```

## O que é gerenciado aqui

| Camada | Responsável |
|---|---|
| VPC, subnets, NAT, EKS, node group | Terraform (`main.tf`) |
| Namespaces `dm-fiapx`, `kong`, `observability` | Terraform |
| ServiceAccount do Kong (`kong-serviceaccount`) | Terraform |
| Parâmetros SSM `/dm-fiapx/prod/vpc_id`, `/eks_node_sg_id`, `/lambda_sg_id`, `/lambda_subnet_a` e `/lambda_subnet_b` | Terraform |
| SG da Lambda validate-cpf (saída para o RDS) | Terraform (`main.tf`) |
| Add-ons Kong, metrics-server | `kubectl apply` no `ci-cd.yml` |
| Stack de observabilidade (kube-state-metrics, Prometheus Agent, OTel Collector) | `kubectl apply` no `ci-cd.yml` |
| Secret `newrelic-license-key` (namespace `observability`) | `ci-cd.yml`, a partir do GitHub secret `NEW_RELIC_LICENSE_KEY` |
| Deployment/Service/Ingress/HPA/seed da app | **repositório da app** |
| Secrets da app (mail, New Relic, banco) | **repositório da app** |

Não usamos **Helm**, **External Secrets Operator** nem **DNS gerenciado** (Route 53 /
ExternalDNS) neste repositório.

## Pré-requisitos no GitHub

**Secrets** (environment `prod`):

| Secret | Uso |
|---|---|
| `AWS_ACCESS_KEY_ID` | credencial AWS da pipeline |
| `AWS_SECRET_ACCESS_KEY` | credencial AWS da pipeline |
| `NEW_RELIC_LICENSE_KEY` | license key (tipo `Ingest - License`) usada pela stack de observabilidade; se ausente, a stack é ignorada com warning |

**Variables** (opcionais — os workflows têm defaults):

| Variable | Default | Uso |
|---|---|---|
| `AWS_REGION` | `us-east-1` | região AWS |
| `TF_STATE_BUCKET` | `dm-fiapx-tfstate` | bucket do state (precisa ser globalmente único na AWS) |
| `TF_STATE_KEY` | `terraform/dm-fiapx/terraform.tfstate` | key do state da raiz |
| `EKS_CLUSTER_NAME` | `dm-fiapx-prod` | nome do cluster (também vira `TF_VAR_cluster_name`) |

> As credenciais estáticas são uma pendência conhecida: o ideal é migrar para
> **OIDC** (`role-to-assume`), eliminando os access keys.

## State

- Bucket S3 `dm-fiapx-tfstate`, key `terraform/dm-fiapx/terraform.tfstate`.
- **Sem workspaces**: um único ambiente (`prod`).
- **Lock nativo do S3** (`use_lockfile=true`), suportado a partir do Terraform 1.10.
  Requer versionamento no bucket — o `ci-cd.yml` garante isso.

## Primeira subida (do zero)

1. **Infra**: rode o `CI/CD - Terraform EKS + Kubernetes` na `main`. Em um ambiente
   vazio o workflow cria VPC + EKS primeiro (`-target=module.eks`), porque o provider
   `kubernetes` depende do cluster existir; depois faz o plan/apply do restante e
   aplica os add-ons.
2. **App**: o pipeline do repositório da app faz o deploy no namespace `dm-fiapx`.

## Pipelines

### `ci-cd.yml`
Dispara em `push`/`pull_request` na `main` quando muda `*.tf`, `.terraform.lock.hcl`,
`k8s/**` ou o próprio workflow, além de `workflow_dispatch`.

- PR: init → fmt → validate → plan (sem apply).
- `main`/manual: bootstrap do cluster (se necessário) → plan → apply → kubeconfig →
  add-ons → stack de observabilidade → rollout.

```mermaid
flowchart LR
    T([push / pull_request / manual]) --> E{Evento}
    E -->|PR| I1[init] --> F1[fmt] --> V1[validate] --> P1[plan]
    E -->|main / manual| B{Cluster existe?}
    B -->|não| BS[bootstrap] --> P2
    B -->|sim| P2[plan] --> A[apply] --> K[kubeconfig] --> AO[add-ons]
    AO --> OB[stack de observabilidade] --> R[rollout]
```

### `destroy.yml`
Manual, exige digitar `DESTRUIR`. Remove os add-ons antes do destroy (para liberar o
NLB do Kong), executa `terraform destroy` e lista recursos órfãos.

```mermaid
flowchart LR
    T([workflow_dispatch]) --> C{Digitou DESTRUIR?}
    C -->|não| X([abort])
    C -->|sim| RA[remove add-ons] --> D[terraform destroy] --> O[lista recursos órfãos]
```

## Add-ons

- **Kong** (`k8s/addons/kong/kong.yaml`): Gateway + Ingress Controller, exposto por um
  Service `LoadBalancer` (NLB). O hostname do NLB é obtido via `kubectl get svc -n kong`.
- **metrics-server** (`k8s/addons/metrics-server/components.yaml`): fornece métricas
  para o HPA da app. Usa `--kubelet-insecure-tls` porque os certificados de serving do
  kubelet no EKS são autoassinados.
- **kube-state-metrics** (`k8s/addons/observability/kube-state-metrics.yaml`): expõe o
  estado dos objetos do cluster (Deployments, Pods, Nodes, HPA, Jobs).
- **Prometheus Agent** (`k8s/addons/observability/prometheus-agent.yaml`): faz scrape do
  kube-state-metrics e envia via `remote_write` para o New Relic.
- **OpenTelemetry Collector** (`k8s/addons/observability/otel-collector.yaml`): DaemonSet
  com `kubeletstats` (CPU/memória de node, pod e container), `k8s_cluster` (estado do
  cluster) e `k8s_events` (OOMKilled, FailedScheduling etc.), exportando via OTLP/HTTP.
  `k8s_cluster`/`k8s_events` usam o `k8s_leader_elector` (lease no namespace
  `observability`), então só o pod líder coleta — sem séries duplicadas por node.

## Observabilidade

O APM da aplicação é feito pelo **New Relic Java agent** no repositório da app. A parte
de **cluster** é feita sem Helm:

| Dado | Origem | Como chega ao New Relic |
|---|---|---|
| CPU/memória/rede por node, pod e container | `otel-collector` (`kubeletstats`) | OTLP/HTTP (`otlp.nr-data.net:4318`) |
| Estado do cluster (nodes Ready, pods por fase) | `otel-collector` (`k8s_cluster`) | OTLP/HTTP |
| Eventos do cluster | `otel-collector` (`k8s_events`) | OTLP/HTTP (logs) |
| Deployments, réplicas, HPA, Jobs, PVCs | `kube-state-metrics` | Prometheus `remote_write` |
| Latência, erros, traces, JVM, slow queries | Java agent (repo da app) | APM |
