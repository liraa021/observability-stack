# Observability Stack

[![Grafana](https://img.shields.io/badge/Grafana-10.4+-F46800?logo=grafana)](https://grafana.com/)
[![Prometheus](https://img.shields.io/badge/Prometheus-2.48+-E6522C?logo=prometheus)](https://prometheus.io/)
[![Loki](https://img.shields.io/badge/Loki-2.9+-00A3E0?logo=grafana)](https://grafana.com/oss/loki/)
[![Tempo](https://img.shields.io/badge/Tempo-2.4+-00A3E0?logo=grafana)](https://grafana.com/oss/tempo/)
[![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-1.24+-0069AD?logo=opentelemetry)](https://opentelemetry.io/)
[![Build Status](https://github.com/liraa021/observability-stack/actions/workflows/ci.yml/badge.svg)](https://github.com/liraa021/observability-stack/actions)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Full-Stack Observability with Grafana Stack (Mimir/Loki/Tempo/Pyroscope), Prometheus, OpenTelemetry, SLO Burn Rate Alerting, Trace-Logs Correlation.**

A production-ready, full-stack observability platform implementing the Grafana LGTM stack (Loki, Grafana, Tempo, Mimir) with Pyroscope for continuous profiling, OpenTelemetry for instrumentation, and SLO-based alerting with burn rate detection.

## ✨ Features

| Component | Version | Purpose |
|---|---|---|
| **Grafana** | 10.4+ | Visualization, dashboards, alerting, incident response |
| **Mimir** | 2.12+ | Long-term metrics storage, multi-tenancy, ruler |
| **Loki** | 2.9+ | Log aggregation, LogQL, structured metadata |
| **Tempo** | 2.4+ | Distributed tracing, TraceQL, trace-to-logs correlation |
| **Pyroscope** | 1.6+ | Continuous profiling, CPU/memory/lock profiling |
| **Prometheus** | 2.48+ | Metrics collection, service discovery, Alertmanager |
| **OpenTelemetry Collector** | 0.106+ | Vendor-neutral instrumentation, OTLP |
| **Alertmanager** | 0.26+ | Alert routing, deduplication, inhibition, silencing |

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────┐
                    Applications                                   
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐            │
│  │  App 1  │  │  App 2  │  │  App 3  │  │  ...    │            │
│  │ (OTel)  │  │ (OTel)  │  │ (OTel)  │  │ (OTel)  │            │
│  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘            │
└───────┼────────────┼────────────┼────────────┼──────────────────┘
        │            │            │            │
        ▼            ▼            ▼            ▼
┌─────────────────────────────────────────────────────────────────┐
                    OpenTelemetry Collector                         
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              │
│  │  Receivers  │  │ Processors  │  │  Exporters  │              │
│  │  (OTLP,     │  │  (batch,    │  │  (Mimir,    │              │
│  │   Prom,     │  │   memory_   │  │   Loki,     │              │
│  │   Zipkin)   │  │   limiter,  │  │   Tempo,    │              │
│  │             │  │   transform)│  │   Pyroscope)│              │
│  └─────────────┘  └─────────────┘  └─────────────┘              │
└─────────────────────────────────────────────────────────────────┘
        │                    │                    │
        ▼                    ▼                    ▼
┌─────────────────────────────────────────────────────────────────┐
                    Storage & Analysis                              
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐            │
│  │ Mimir   │  │  Loki   │  │ Tempo   │  │Pyroscope│            │
│  │(Metrics)│  │ (Logs)  │  │(Traces) │  │(Profiles)           │
│  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘            │
└───────┼────────────┼────────────┼────────────┼──────────────────┘
        │            │            │            │
        ▼            ▼            ▼            ▼
┌─────────────────────────────────────────────────────────────────┐
                    Visualization & Alerting                       
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              │
│  │  Grafana    │  │ Alertmanager│  │  SLO/Error  │              │
│  │  Dashboards │  │  (Routing,  │  │  Budgeting  │              │
│  │  (LGTM)     │  │  Inhibition)│  │  (Burn Rate)│              │
│  └─────────────┘  └─────────────┘  └─────────────┘              │
└─────────────────────────────────────────────────────────────────┘
```

## 🚀 Quick Start

### Prerequisites

- Kubernetes 1.28+ cluster
- Helm 3.13+, kubectl, kustomize
- Cloud provider credentials (for cloud storage backends)

### Deploy with Helm

```bash
# 1. Clone repository
git clone https://github.com/liraa021/observability-stack.git
cd observability-stack

# 2. Configure values for your environment
cp production/values.yaml.example production/values.yaml
# Edit: storage backends, retention, ingress, TLS

# 3. Deploy OpenTelemetry Collector (first)
helm repo add open-telemetry https://open-telemetry.github.io/opentelemetry-helm-charts
helm upgrade --install otel-collector open-telemetry/opentelemetry-collector \
  -f production/values/otel-collector.yaml \
  -n observability --create-namespace

# 4. Deploy Grafana Stack (LGTM)
helm repo add grafana https://grafana.github.io/helm-charts
helm upgrade --install lgtm grafana/lgtm-distributed \
  -f production/values/lgtm.yaml \
  -n observability

# 5. Deploy Pyroscope
helm repo add pyroscope https://grafana.github.io/pyroscope-helm-chart
helm upgrade --install pyroscope grafana/pyroscope \
  -f production/values/pyroscope.yaml \
  -n observability

# 6. Deploy Alertmanager & Rules
kubectl apply -k production/alerting/
```

### Local Development

```bash
# Start local stack with Docker Compose
cd local
docker compose up -d

# Access Grafana: http://localhost:3000 (admin/admin)
# Access Tempo: http://localhost:3200
# Access Loki: http://localhost:3100
# Access Mimir: http://localhost:9009
# Access Pyroscope: http://localhost:4040
```

## 📁 Project Structure

```
observability-stack/
├── .github/
│   └── workflows/
│       ├── ci.yml              # CI for configs, dashboards
│       └── validate.yml        # Yamllint, promtool, grafana-toolkit
├── alerting/
│   ├── alertmanager/
│   │   ├── config.yaml
│   │   └── templates/
│   └── rules/
│       ├── kubernetes.yaml
│       ├── slo-burn-rate.yaml
│       ├── infrastructure.yaml
│       └── application.yaml
├── dashboards/
│   ├── application/
│   │   ├── golden-signals.json
│   │   ├── kubernetes-overview.json
│   │   └── service-mesh.json
│   ├── infrastructure/
│   │   ├── node-exporter.json
│   │   ├── cadvisor.json
│   │   └── network.json
│   ├── logs/
│   │   ├── log-volume.json
│   │   └── error-rate.json
│   ├── traces/
│   │   ├── service-map.json
│   │   └── latency-heatmap.json
│   ├── profiles/
│   │   ├── cpu-profile.json
│   │   └── memory-profile.json
│   └── slo/
│       ├── error-budget.json
│       └── burn-rate.json
├── docs/
│   └── runbooks/
├── local/
│   ├── docker-compose.yaml
│   └── values/
├── otel-collector/
│   ├── config.yaml
│   └── pipelines/
├── production/
│   ├── terraform/              # Cloud storage backends
│   ├── values/
│   │   ├── lgtm.yaml
│   │   ├── otel-collector.yaml
│   │   └── pyroscope.yaml
│   └── values.yaml.example
├── otel-collector/
│   ├── config.yaml
│   └── pipelines/
├── .yamllint.yaml
├── renovate.json
└── README.md
```

## 🔥 SLO-Based Alerting with Burn Rate

```yaml
# alerting/rules/slo-burn-rate.yaml
groups:
  - name: slo-burn-rate
    rules:
      # Fast burn (2% error budget consumed in 1h)
      - alert: SLOFastBurn
        expr: |
          (
            sum(rate(http_requests_total{status=~"5.."}[1h]))
            /
            sum(rate(http_requests_total[1h]))
          ) > 0.02
        for: 5m
        labels:
          severity: critical
          slo: availability
        annotations:
          summary: "Fast burn rate detected for {{ $labels.service }}"
          description: "Error budget burning at {{ humanizePercentage $value }} per hour"
          runbook_url: "https://runbooks.example.com/slo-fast-burn"

      # Slow burn (5% error budget consumed in 6h)
      - alert: SLOSlowBurn
        expr: |
          (
            sum(rate(http_requests_total{status=~"5.."}[6h]))
            /
            sum(rate(http_requests_total[6h]))
          ) > 0.05
        for: 30m
        labels:
          severity: warning
          slo: availability
        annotations:
          summary: "Slow burn rate detected for {{ $labels.service }}"
          description: "Error budget burning at {{ humanizePercentage $value }} per 6 hours"
          runbook_url: "https://runbooks.example.com/slo-slow-burn"
```

## 📊 Dashboards Included

| Category | Dashboards |
|---|---|
| **Application** | Golden Signals, RED Method, Kubernetes Overview, Service Mesh |
| **Infrastructure** | Node Exporter, cAdvisor, Network, Disk, CPU/Memory |
| **Logs** | Log Volume, Error Rate, Log Latency, Structured Logs |
| **Traces** | Service Map, Latency Heatmap, Trace Duration, Error Traces |
| **Profiles** | CPU Profile, Memory Profile, Lock Profile, Goroutine Profile |
| **SLO** | Error Budget, Burn Rate, SLO Compliance, Multi-window |

## 🔧 OpenTelemetry Collector Config

```yaml
# otel-collector/config.yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318
  prometheus:
    config:
      scrape_configs:
        - job_name: 'kubernetes-pods'
          kubernetes_sd_configs:
            - role: pod
  zipkin:
    endpoint: 0.0.0.0:9411

processors:
  batch:
    timeout: 10s
    send_batch_size: 1000
  memory_limiter:
    check_interval: 1s
    limit_mib: 1000
  transform:
    error_mode: ignore
    trace_statements:
      - context: span
        statements:
          - set(attributes["deployment.environment"], "production")

exporters:
  prometheus:
    endpoint: "0.0.0.0:9090"
  prometheusremotewrite:
    endpoint: "http://mimir:9009/api/v1/push"
  loki:
    endpoint: "http://loki:3100/loki/api/v1/push"
  tempo:
    endpoint: "tempo:4317"
    insecure: true
  pyroscope:
    endpoint: "http://pyroscope:4040"
  logging:
    loglevel: debug

service:
  pipelines:
    traces:
      receivers: [otlp, zipkin]
      processors: [batch, memory_limiter, transform]
      exporters: [tempo, logging]
    metrics:
      receivers: [otlp, prometheus]
      processors: [batch, memory_limiter, transform]
      exporters: [prometheusremotewrite, prometheus]
    logs:
      receivers: [otlp]
      processors: [batch, memory_limiter, transform]
      exporters: [loki, logging]
    profiles:
      receivers: [otlp]
      processors: [batch, memory_limiter]
      exporters: [pyroscope]
```

## 🔐 Alertmanager Configuration

```yaml
# alerting/alertmanager/config.yaml
global:
  resolve_timeout: 5m

route:
  group_by: ['alertname', 'cluster', 'service']
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  receiver: 'default'
  routes:
    - match:
        severity: critical
      receiver: 'pagerduty'
      continue: true
    - match:
        severity: warning
      receiver: 'slack'

receivers:
  - name: 'default'
    slack_configs:
      - api_url: '<SLACK_WEBHOOK>'
        channel: '#alerts'
        send_resolved: true
    pagerduty_configs:
      - service_key: '<PAGERDUTY_KEY>'
        severity: critical
```

## 📄 License

MIT License - see [LICENSE](LICENSE) for details.

## 👤 Author

**Rodrigo Lira** — Cloud Engineer | Platform Engineer | SRE
- LinkedIn: [linkedin.com/in/liraa021](https://linkedin.com/in/liraa021)
- Email: rodrigolira94@gmail.com
- GitHub: [@liraa021](https://github.com/liraa021)

## 🙏 Acknowledgments

- [Grafana Labs](https://grafana.com/) — LGTM Stack
- [OpenTelemetry](https://opentelemetry.io/) — Vendor-neutral instrumentation
- [Prometheus](https://prometheus.io/) — Monitoring and alerting
- [kubernetes-mixin](https://github.com/kubernetes-monitoring/kubernetes-mixin) — Dashboards and rules
- [kube-prometheus-stack](https://github.com/prometheus-community/helm-charts) — Inspiration