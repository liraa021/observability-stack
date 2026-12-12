# Observability Stack — Grafana Stack (Mimir/Loki/Tempo/Pyroscope) + Prometheus + OpenTelemetry

[![Prometheus](https://img.shields.io/badge/Prometheus-2.52+-E6522C?logo=prometheus&logoColor=white)]()
[![Grafana](https://img.shields.io/badge/Grafana-11.0+-F46800?logo=grafana&logoColor=white)]()
[![Mimir](https://img.shields.io/badge/Mimir-Long_Term_Storage-000000?logo=grafana&logoColor=white)]()
[![Loki](https://img.shields.io/badge/Loki-Log_Aggregation-000000?logo=grafana&logoColor=white)]()
[![Tempo](https://img.shields.io/badge/Tempo-Distributed_Tracing-000000?logo=grafana&logoColor=white)]()
[![Pyroscope](https://img.shields.io/badge/Pyroscope-Continuous_Profiling-000000?logo=grafana&logoColor=white)]()
[![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-Collector-5C2D91?logo=opentelemetry&logoColor=white)]()
[![Alertmanager](https://img.shields.io/badge/Alertmanager-Alerting-FF6F00?logo=prometheus&logoColor=white)]()

> **Observabilidade Full-Stack production-ready** — Métricas (Prometheus/Mimir), Logs (Loki), Traces (Tempo), Profiles (Pyroscope), Alerting (Alertmanager), SLO/SLI Dashboards, Burn Rate Alerting, Trace-to-Logs Correlation, Profiling Contínuo. OpenTelemetry Collector como pipeline unificado.

---

## 🏗️ Arquitetura

```mermaid
graph TB
    subgraph APPS[Applications / Workloads]
        APP1[App 1\n+ OTEL SDK]
        APP2[App 2\n+ OTEL SDK]
        APP3[App 3\n+ OTEL Auto-Instrument]
        K8S[Kubernetes\nCluster Events]
        INFRA[Infra\nNode Exporter, kube-state-metrics]
    end
    
    subgraph OTEL[OpenTelemetry Collector\n(DaemonSet + Deployment)]
        RECV[Receivers:\notlp, prometheus,\nkafka, k8s_events]
        PROC[Processors:\nbatch, memory_limiter,\ntail_sampling, transform,\nresource, k8sattributes]
        EXPORT[Exporters:\notlphttp (Mimir),\notlphttp (Tempo),\nloki, prometheusremotewrite]
    end
    
    subgraph STORAGE[Storage Layer]
        MIMIR[(Grafana Mimir\nMetrics - Long Term)]
        LOKI[(Grafana Loki\nLogs - Structured)]
        TEMPO[(Grafana Tempo\nTraces - Object Store)]
        PYRO[(Grafana Pyroscope\nProfiles - Continuous)]
        ALERT[Alertmanager\nAlert Routing]
    end
    
    subgraph VIS[Visualization & Analysis]
        GRAFANA[Grafana\nDashboards, Explore,\nSLO, Alerting, IRM]
        PYROSCOPE_UI[Pyroscope UI\nFlame Graphs]
    end
    
    APPS -->|OTLP/HTTP| OTEL
    K8S -->|k8s_events| OTEL
    INFRA -->|prometheus| OTEL
    
    OTEL -->|Metrics| MIMIR
    OTEL -->|Logs| LOKI
    OTEL -->|Traces| TEMPO
    OTEL -->|Profiles| PYRO
    
    MIMIR -->|Query| GRAFANA
    LOKI -->|Query| GRAFANA
    TEMPO -->|Query| GRAFANA
    PYRO -->|Query| PYROSCOPE_UI
    PYRO -->|Query| GRAFANA
    
    MIMIR -->|Alert Rules| ALERT
    LOKI -->|Alert Rules| ALERT
    ALERT -->|Notify| PAGERDUTY[PagerDuty/Slack/Email]
```

---

## 📦 Componentes

| Componente | Versão | Role | Deployment |
|------------|--------|------|------------|
| **Prometheus Operator** | 0.75+ | ServiceMonitors, PodMonitors, PrometheusRules, AlertmanagerConfig | Helm (kube-prometheus-stack) |
| **Grafana Mimir** | 2.12+ | Métricas long-term, multi-tenant, HA, compactor, ruler | Helm (mimir-distributed) ou Grafana Cloud |
| **Grafana Loki** | 3.0+ | Logs aggregation, structured metadata, index-free, boltdb-shipper | Helm (loki-distributed) |
| **Grafana Tempo** | 2.5+ | Traces, TraceQL, Apache Parquet, object store (S3/GCS) | Helm (tempo-distributed) |
| **Grafana Pyroscope** | 1.6+ | Continuous profiling, flame graphs, symbolication | Helm (pyroscope) |
| **OpenTelemetry Collector** | 0.110+ | Pipeline unificado (receivers/processors/exporters) | DaemonSet + Deployment (Helm) |
| **Grafana** | 11.0+ | Visualização, Explore, SLO, Alerting, IRM, Plugin Pyroscope | Helm (grafana) |
| **Alertmanager** | 0.27+ | Deduplication, grouping, inhibition, silences, HA | Helm (kube-prometheus-stack) |
| **Grafana Alloy** | 1.0+ | Substituto moderno do OTEL Collector + Promtail (opcional) | DaemonSet |

---

## 🚀 Quick Start

### 1. Local (Kind + Helm)
```bash
git clone https://github.com/liraa021/observability-stack.git
cd observability-stack

# Cria cluster Kind
kind create cluster --config=local/kind-config.yaml

# Instala stack completa (ordem importa)
helm repo add grafana https://grafana.github.io/helm-charts
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add open-telemetry https://open-telemetry.github.io/opentelemetry-helm-charts
helm repo update

# 1. Prometheus Operator + Alertmanager + Grafana (base)
helm upgrade --install kps prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace \
  -f local/values/kube-prometheus-stack.yaml

# 2. Mimir (metrics long-term)
helm upgrade --install mimir grafana/mimir-distributed \
  -n monitoring \
  -f local/values/mimir.yaml

# 3. Loki (logs)
helm upgrade --install loki grafana/loki-distributed \
  -n monitoring \
  -f local/values/loki.yaml

# 4. Tempo (traces)
helm upgrade --install tempo grafana/tempo-distributed \
  -n monitoring \
  -f local/values/tempo.yaml

# 5. Pyroscope (profiles)
helm upgrade --install pyroscope grafana/pyroscope \
  -n monitoring \
  -f local/values/pyroscope.yaml

# 6. OpenTelemetry Collector
helm upgrade --install otel open-telemetry/opentelemetry-collector \
  -n monitoring \
  -f local/values/otel-collector.yaml

# 7. Grafana (dashboards, datasources, alerting)
helm upgrade --install grafana grafana/grafana \
  -n monitoring \
  -f local/values/grafana.yaml
```

### 2. Produção (EKS + Grafana Cloud ou Self-Hosted)
```bash
# Opção A: Grafana Cloud (managed) — recomendado para maioria
# 1. Cria stack no Grafana Cloud → pega tokens
# 2. Configura values com remote_write para Mimir/Loki/Tempo/Pyroscope Cloud
# 3. Deploy apenas: Prometheus Operator + OTEL Collector + Grafana (dashboards)

# Opção B: Self-Hosted em EKS (EC2/ECS/EKS Fargate)
# 1. Provisiona: S3 buckets (Mimir, Loki, Tempo, Pyroscope), IAM roles (IRSA)
# 2. Deploy via Helm com values de produção (replicas, resources, persistence)
# 3. Configura: Cert-Manager + Ingress (ALB/NLB) + External-DNS para endpoints
```

### 3. Estrutura de Diretórios
```
observability-stack/
├── local/                      # Valores para desenvolvimento local (Kind)
│   ├── kind-config.yaml
│   └── values/
│       ├── kube-prometheus-stack.yaml
│       ├── mimir.yaml
│       ├── loki.yaml
│       ├── tempo.yaml
│       ├── pyroscope.yaml
│       ├── otel-collector.yaml
│       └── grafana.yaml
├── production/                 # Valores para produção (EKS/Grafana Cloud)
│   ├── values/
│   │   ├── kube-prometheus-stack.yaml
│   │   ├── mimir.yaml
│   │   ├── loki.yaml
│   │   ├── tempo.yaml
│   │   ├── pyroscope.yaml
│   │   ├── otel-collector.yaml
│   │   └── grafana.yaml
│   └── terraform/              # Infra: S3 buckets, IAM roles, VPC endpoints
├── dashboards/                 # Dashboards Grafana (JSON + Grafonnet/Jsonnet)
│   ├── slo/
│   │   ├── kubernetes-slo.jsonnet
│   │   ├── application-slo.jsonnet
│   │   └── business-slo.jsonnet
│   ├── infrastructure/
│   │   ├── kubernetes-cluster.json
│   │   ├── node-exporter.json
│   │   └── network.json
│   ├── application/
│   │   ├── golden-signals.json
│   │   ├── RED-metrics.json
│   │   └── USE-metrics.json
│   ├── logs/
│   │   ├── loki-logs-explore.json
│   │   └── error-patterns.json
│   ├── traces/
│   │   ├── tempo-trace-explore.json
│   │   └── service-map.json
│   └── profiles/
│       └── pyroscope-flamegraphs.json
├── alerting/                   # Alertas (PrometheusRule + AlertmanagerConfig)
│   ├── rules/
│   │   ├── slo-burn-rate.yaml      # SLO-based alerting (multi-window, multi-burn-rate)
│   │   ├── kubernetes.yaml         # K8s: pod crashloop, oomkill, cpu/mem pressure
│   │   ├── node.yaml               # Node: disk, cpu, memory, network
│   │   ├── application.yaml        # App: latency, error rate, throughput
│   │   ├── logs.yaml               # Logs: error rate, exception spikes
│   │   └── traces.yaml             # Traces: error rate, latency p99
│   ├── alertmanager/
│   │   ├── config.yaml             # Routes, receivers, inhibition, templates
│   │   └── templates/              # Go templates para notificações
│   └── runbooks/                   # Runbooks vinculados a alertas (markdown)
├── otel-collector/             # Configuração OTEL Collector (config.yaml + pipeline)
│   ├── config.yaml
│   ├── pipelines/
│   │   ├── metrics.yaml
│   │   ├── logs.yaml
│   │   ├── traces.yaml
│   │   └── profiles.yaml
│   └── processors/
│       ├── k8sattributes.yaml
│       ├── transform.yaml
│       ├── tailsampling.yaml
│       └── memorylimiter.yaml
├── .github/
│   └── workflows/
│       ├── validate.yml          # Helm lint, kubeconform, yaml lint, jsonnet fmt
│       ├── deploy-staging.yml    # Deploy para staging (Helm + Kustomize)
│       ├── deploy-prod.yml       # Deploy para prod (manual approval)
│       ├── dashboard-sync.yml    # Sync dashboards para Grafana (API)
│       ├── alert-test.yml        # Testa regras de alerta (promtool test rules)
│       └── chaos-validation.yml  # Litmus chaos experiments para validar observabilidade
├── docs/
│   ├── architecture.md
│   ├── slo-guide.md
│   ├── trace-correlation.md
│   ├── profiling-guide.md
│   └── runbooks/
└── renovate.json
```

---

## 🎯 SLO/SLI & Burn Rate Alerting

### Definição de SLO (Service Level Objective)
```yaml
# Exemplo: Latência p99 < 500ms para 99.9% das requests (30d rolling)
apiVersion: monitoring.grafana.com/v1alpha1
kind: SLO
metadata:
  name: api-latency-p99
spec:
  target: 0.999
  window: 30d
  sli:
    events:
      good:
        - metric: 'histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket{handler=~"api.*"}[5m])) by (le))'
          threshold: 0.5
      total:
        - metric: 'sum(rate(http_requests_total{handler=~"api.*"}[5m]))'
```

### Multi-Window, Multi-Burn-Rate Alerting (Google SRE)
```promql
# Alerta: Burn rate alto (2% do error budget em 1h) — Page
- alert: HighBurnRate1h
  expr: |
    (
      (1 - slo:ratio:30d) / (1 - 0.999)
    ) > 2
    and
    (
      (1 - slo:ratio:1h) / (1 - 0.999)
    ) > 2
  for: 2m
  labels:
    severity: page
    slo: api-latency-p99
  annotations:
    summary: "High burn rate (1h window) for {{ $labels.service }}"
    runbook_url: "https://github.com/liraa021/observability-stack/docs/runbooks/high-burn-rate.md"

# Alerta: Burn rate médio (10% do error budget em 6h) — Ticket
- alert: MediumBurnRate6h
  expr: |
    (
      (1 - slo:ratio:30d) / (1 - 0.999)
    ) > 10
    and
    (
      (1 - slo:ratio:6h) / (1 - 0.999)
    ) > 10
  for: 15m
  labels:
    severity: ticket
    slo: api-latency-p99
```

---

## 🔗 Trace-to-Logs Correlation

```yaml
# OTEL Collector: Adiciona trace_id/span_id aos logs (processor transform)
processors:
  transform/logs:
    log_statements:
      - context: log
        statements:
          - set(attributes["trace_id"], trace_id)
          - set(attributes["span_id"], span_id)
          - set(attributes["trace_flags"], trace_flags)

# Loki: Indexa trace_id como label estruturado
# Grafana: Link automático Trace → Logs (via trace_id)
# Tempo: TraceQL query por trace_id → mostra spans + logs correlacionados
```

---

## 📊 Dashboards Principais (Grafonnet/Jsonnet)

| Dashboard | Descrição | SLI/SLO |
|-----------|-----------|---------|
| **Kubernetes Cluster SLO** | API server latency, scheduler, controller manager, etcd | Availability, Latency |
| **Application Golden Signals** | Latency, Traffic, Errors, Saturation (RED) por serviço | Latency, Error Rate, Throughput |
| **Node/Infrastructure USE** | Utilization, Saturation, Errors por node (CPU, Mem, Disk, Net) | Saturation, Errors |
| **Log Error Patterns** | Top errors por serviço, exception trends, structured logs | Error Rate |
| **Trace Service Map** | Dependências, latência p50/p95/p99, error rate por edge | Latency, Error Rate |
| **Continuous Profiling** | CPU/Memory/Block/Goroutine flame graphs, diff entre deploys | Saturation, Performance |

---

## 🧪 Validação & Testes

```bash
# 1. Helm lint + template
helm lint production/values/
helm template release production/values/ --debug

# 2. Kubeconform (schema validation)
kubeconform -strict -ignore-missing-schemas production/values/**/*.yaml

# 3. Promtool test rules (alertas)
promtool test rules alerting/rules/*.yaml

# 4. Jsonnet fmt + lint
jsonnet fmt -i dashboards/**/*.jsonnet

# 5. OTEL Collector config validation
otelcol-contrib --config=otel-collector/config.yaml --dry-run

# 6. Chaos Engineering (Litmus) — valida se alertas disparam
kubectl apply -f chaos/pod-kill-experiment.yaml
# Verifica: alerta "PodCrashLoop" disparou? Runbook linkado?
```

---

## 📈 Métricas de Sucesso da Observabilidade

| Métrica | Target | Medição |
|---------|--------|---------|
| **MTTD** (Mean Time to Detect) | < 2 min | Tempo do incidente → alerta disparado |
| **MTTA** (Mean Time to Acknowledge) | < 5 min | Alerta → ACK no PagerDuty/Slack |
| **MTTR** (Mean Time to Resolve) | < 30 min | ACK → Resolução (incident closed) |
| **Alert Noise** | < 10% false positives | Alertas fired vs. incidentes reais |
| **Dashboard Adoption** | > 80% serviços cobertos | Serviços com dashboard SLO ativo |
| **Trace Coverage** | > 95% requests traced | Spans exported / Total requests |
| **Log Structured %** | > 90% JSON logs | Structured logs / Total log lines |

---

## 📚 Documentação

- [Arquitetura](docs/architecture.md)
- [Guia de SLO/SLI](docs/slo-guide.md)
- [Correlação Trace-Logs](docs/trace-correlation.md)
- [Profiling Contínuo](docs/profiling-guide.md)
- [Runbooks](docs/runbooks/)

---

## 🤝 Contribuindo

```bash
# 1. Adiciona dashboard (Jsonnet) em dashboards/
# 2. Adiciona regra de alerta em alerting/rules/
# 3. Atualiza OTEL Collector config se novo signal
# 4. Testa local (kind) + valida alertas
# 5. PR com screenshots do dashboard + runbook
```

---

## 📄 Licença

MIT — veja [LICENSE](LICENSE).

---

> **Mantido por [Rodrigo Lira](https://github.com/liraa021)** — Cloud DevSecOps Engineer.  
> *Issues e PRs bem-vindos. Para dúvidas de observabilidade, abra Discussion.*