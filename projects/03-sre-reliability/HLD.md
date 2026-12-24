# P3 — SRE reliability & chaos engineering lab: high-level design

**Status:** Proposed design; implementation not started.

## 1. Goal and scope

Operate a distributed application using user-facing reliability objectives, evidence-based diagnosis, measured recovery and a disciplined incident response loop. Learn SLIs, SLOs, error budgets, burn-rate alerting, load testing and safe chaos engineering.

Use an isolated local instance of the P1 app or [OpenTelemetry Astronomy Shop](https://github.com/open-telemetry/opentelemetry-demo). Choose one workload based on telemetry readiness and resource budget. No experiments on employer/shared/production systems.

## 2. Proposed architecture

```mermaid
flowchart TD
    User[Synthetic user or k6 traffic] --> App[Application and dependencies]
    Experiment[Bounded Chaos Mesh experiment] --> App
    App --> Metrics[Prometheus request and dependency metrics]
    App --> Signals[Logs and traces through OpenTelemetry]
    SLO[Reviewed SLO definitions] --> Rules[Sloth generated or reviewed Prometheus rules]
    Metrics --> Rules
    Rules --> Grafana[SLI, SLO and error-budget dashboards]
    Rules --> Alerts[Alertmanager or Grafana alert routing]
    Alerts --> OnCall[Operator and incident runbook]
    Signals --> OnCall
    Grafana --> OnCall
    OnCall --> Recovery[Mitigate or rollback]
    Recovery --> App
    OnCall --> Postmortem[Timeline, evidence, root cause and actions]
```

Use one alert evaluation/routing ownership path per alert to avoid duplicate pages. P1 basic telemetry is enough to start; the comprehensive signal backend is P4.

## 3. Proposed reliability indicators

Treat these as illustrative lab targets, not contractual or validated production SLOs. Measure baseline and define exclusions/semantics before adoption.

| User journey | SLI (ratio of good events to eligible events) | Example target / window |
| --- | --- | --- |
| HTTP availability | Successful eligible HTTP requests / all eligible HTTP requests | 99.9% over 30 days |
| HTTP latency | Eligible requests completed within 500 ms / all eligible requests | 99% over 30 days |
| Checkout | Successful logical checkout attempts / all eligible attempts | 99.5% over 30 days |

Document treatment of client-caused errors, retries, unavailable telemetry, low traffic and empty denominators; no-data is unknown, never automatically healthy. Validate exact instrumented metrics and histogram buckets before choosing queries. In an experiment, use shorter explicitly labeled test windows; a short lab run cannot establish 30-day compliance.

Error budget = 1 − SLO target (availability example: 0.1% of eligible requests may be bad). Burn rate = observed bad-event ratio / allowed bad-event ratio. Use fast/slow windows with documented alert/page thresholds. Define an error-budget policy governing release pauses, investigation and reliability improvement.

## 4. Failure scenarios and acceptance

Run one controlled experiment at a time with a hypothesis, verified baseline, target labels and duration, safety limits, abort condition, recovery action and independent health check.

| Scenario | Observe | Recover / verify |
| --- | --- | --- |
| App pod deletion | Readiness, restarts, availability, replacement | Replica replacement and healthy traffic |
| CPU contention or throttling | CPU metrics, latency, saturation | Resource tuning/removal of controlled load |
| Memory limit failure | OOM events, memory, restart behavior | Restore safe configuration; verify stability |
| DNS or network impairment | DNS resolution, dependency errors, traces | Remove impairment; verify successful request |
| Dependency outage | Checkout errors, dependency telemetry, error budget | Restore dependency and verify business journey |
| Bounded traffic surge | RPS, p95/p99 latency, saturation, HPA | Scale or stop load; report measured recovery |
| Bad application release | Readiness and error/latency SLOs | Git revert or rollout abort; verify known-good version |

Use Kubernetes events, logs, metrics and distributed traces to distinguish symptoms from causes. Abort if the blast radius exceeds the planned lab or if abort/recovery is uncertain. Avoid node-wide resource stress on a laptop until capacity and safeguards are verified.

## 5. Implementation milestones

| Milestone | Work | Evidence/gate |
| --- | --- | --- |
| P3.1 | Choose journey and collect steady-state baseline | Document SLI definition, units, scope and verified data |
| P3.2 | SLO rules, dashboard, burn-rate alerts and routing | Synthetic test data or controlled error traffic verifies correct alerts and no-data behavior |
| P3.3 | k6 baseline and bounded chaos configuration | Repeatable load profile; approved blast radius and abort controls |
| P3.4 | Run incidents and measure recovery | Detection time, mitigation time, recovery time; verified service restoration |
| P3.5 | Postmortem and improvements | Evidence, uncertainty, action items, repeated drill after fix |

## 6. Completion criteria

- [ ] At least two meaningful user-facing SLIs with verified queries, documented denominators, and SLO/error-budget dashboards.
- [ ] Burn-rate alerts are exercised against known conditions; unknown/no telemetry is handled distinctly.
- [ ] At least four different lab incidents, including a deployment or dependency failure, have repeatable evidence and verified recovery.
- [ ] Each incident has timeline, impact, evidence-supported cause or explicit uncertainty, mitigation, and preventative action.
- [ ] Repeat one experiment after improvement and compare measured SLI behavior/recovery.

## 7. References

- [Google SRE Workbook](https://sre.google/workbook/table-of-contents/)
- [Implementing SLOs](https://sre.google/workbook/implementing-slos/)
- [Sloth](https://github.com/slok/sloth)
- [Chaos Mesh](https://github.com/chaos-mesh/chaos-mesh)
- [Grafana k6](https://github.com/grafana/k6)
- [Kubernetes Failure Stories](https://github.com/hjacobs/kubernetes-failure-stories)
- [SadServers](https://sadservers.com/scenarios)
