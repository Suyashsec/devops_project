# P4 — Distributed observability platform: high-level design

**Status:** Proposed design; implementation not started.

## 1. Goal and scope

Build a reusable observability platform that supports multiple workloads and hosts, separates telemetry collection from storage and visualization, and can be operated as an infrastructure service. Focus on signal correlation, reliability of telemetry pipelines, cardinality, sampling, retention, and measurable resource use rather than repeating basic dashboard setup.

Start with a compact local deployment. Use distributed/multi-replica backend configurations only when resource capacity and test goals justify them; single replicas are not proof of high availability.

## 2. Proposed architecture

```mermaid
flowchart TD
    Apps[Instrumented applications] --> OTLP[OTLP receiver: OpenTelemetry Collector or Alloy]
    Nodes[Host and Kubernetes exporters] --> Scrape[Prometheus-compatible scrape]
    Logs[Container and host logs] --> LogAgent[Alloy or collector log pipeline]
    Profiles[Supported application profiling agents] --> Pyro[Pyroscope]
    OTLP --> Proc[Enrich, batch, limit memory, route]
    Proc --> Metrics[Prometheus-compatible metric backend]
    Scrape --> Metrics
    Proc --> Loki[Loki]
    LogAgent --> Loki
    Proc --> Tempo[Tempo]
    Metrics --> Grafana[Grafana dashboards and alerts]
    Loki --> Grafana
    Tempo --> Grafana
    Pyro --> Grafana
    Proc --> Self[Collector and backend health metrics]
    Self --> Metrics
```

Choose one authoritative collection route for each source/signal to avoid duplicate ingestion. For the compact lab, Prometheus may scrape/store metrics directly; if using an OTLP metric pipeline, explicitly configure a compatible export/receiver path and test it. Optional scale-out: use remote-write into Mimir and suitable object storage for backends that require it. Do not deploy all backend modes simultaneously by default.

## 3. Components and responsibilities

| Layer | Technology | Purpose |
| --- | --- | --- |
| Instrumentation | OpenTelemetry SDK/auto-instrumentation, exporters, supported profilers | Generate context and signal data |
| Collection | OpenTelemetry Collector or Grafana Alloy | Receive, scrape, enrich, filter, batch and export |
| Metrics | Prometheus; optional Mimir | Time series, recording rules and alerts |
| Logs | Loki | Structured logs and query/retention strategy |
| Traces | Tempo | Distributed span collection and trace search |
| Profiles | Pyroscope | Supported application profiling and resource investigation |
| Presentation | Grafana | Provisioned data sources, dashboards, alerting and signal correlation |

Use Kubernetes metadata and standards-aligned resource attributes consistently: service name, namespace, deployment environment, instance identity and suitable Kubernetes identifiers. Use bounded metric labels; avoid request IDs, trace IDs or user IDs as metric labels. Include trace/span IDs in relevant structured log records, and configure supported exemplars/data links and trace-to-profile correlation where instrumentation supports them.

## 4. Operational and nonfunctional requirements

- Design agent vs gateway responsibilities; make ownership of enrichment and routing explicit.
- Protect ingestion and query endpoints via appropriate access boundaries/authentication/TLS when crossing trust boundaries; do not expose unauthenticated telemetry services publicly.
- Avoid logging secrets/PII, and define data minimization and retention before ingestion.
- Bound queues, retries, timeouts and memory; choose durable buffering only where supported/configured and verify loss behavior. Track accepted, exported, failed, dropped and backlog counters where available.
- Set explicit resource budgets and retention for the local lab. Measure ingestion rate, query latency, disk growth and collector CPU/memory at a documented load level.
- Establish a cardinality baseline before changes; compare active series and retention impact.
- Start with unsampled or bounded baseline traces; demonstrate sampling trade-offs separately. Preserve the interpretation of sampled data.
- Provision data source configs, dashboard JSON and alert rules as code; use a compatible test environment to validate rules.
- For optional scale-out, evaluate replicas, object storage, failover and recovery with controlled experiments; record what is and is not proven.

## 5. Implementation milestones

| Milestone | Work | Evidence/gate |
| --- | --- | --- |
| P4.1 | Choose workload, signal schema, lab topology and resource budgets | Architecture decision, resource measurements and data routing map |
| P4.2 | Metrics, logs, traces end-to-end | Known test request produces expected metrics/logs/traces and relevant correlation |
| P4.3 | Profiling, dashboards/alerts as code and self-monitoring | Supported profile visible; reproducible dashboards; collector/backend health alerts |
| P4.4 | Load/cardinality/sampling and controlled backend outage | Documented throughput, resource, loss and recovery observations |
| P4.5 | Recreate and validate platform; optional scale-out | Clean rebuild, versioned config, cleanup, runbook and measured limitations |

## 6. Completion criteria

- [ ] Two workloads or sources can be onboarded through documented configuration instead of separate monitoring stacks.
- [ ] A known request is traceable across relevant available signals; correlation failures and unsupported links are documented.
- [ ] Metrics cardinality, retention and ingestion overhead are measured at a repeatable test load.
- [ ] Disrupting a backend produces observable telemetry pipeline errors; restored export and any loss/backlog are verified.
- [ ] Dashboards and alert rules are versioned and reproducible; basic access and data safeguards are tested.
- [ ] Any HA or scale-out claims are supported by actual experiments; otherwise label them as proposed.

## 7. References

- [OpenTelemetry documentation](https://opentelemetry.io/docs/)
- [OpenTelemetry Astronomy Shop](https://github.com/open-telemetry/opentelemetry-demo)
- [Grafana Alloy](https://github.com/grafana/alloy)
- [Prometheus](https://github.com/prometheus/prometheus)
- [Grafana Mimir](https://github.com/grafana/mimir)
- [Grafana Loki](https://github.com/grafana/loki)
- [Grafana Tempo](https://github.com/grafana/tempo)
- [Grafana Pyroscope](https://github.com/grafana/pyroscope)
- [Grafana documentation](https://grafana.com/docs/)
