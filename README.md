# DevOps, SRE & Observability Engineering Portfolio

A hands-on, sequential engineering program to develop strong DevOps skills while specializing in Site Reliability Engineering (SRE) and observability. The aim is to build, operate, troubleshoot and improve realistic systems, not merely install tools or reproduce tutorials.

**Status:** Planning — no project implementation or acceptance tests have been completed yet.

## Projects

| Order | Project | Core skills | Design | Status |
| --- | --- | --- | --- | --- |
| 1 | Kubernetes & GitOps delivery platform | Docker, Kubernetes, Helm, GitHub Actions, Argo CD, progressive delivery | [High-level design](projects/01-kubernetes-gitops/HLD.md) | Not started |
| 2 | Infrastructure automation platform | Linux, networking, Terraform, Ansible, cloud infrastructure | [High-level design](projects/02-infrastructure-automation/HLD.md) | Not started |
| 3 | SRE reliability & chaos engineering lab | SLIs, SLOs, error budgets, alerting, troubleshooting, recovery | [High-level design](projects/03-sre-reliability/HLD.md) | Not started |
| 4 | Distributed observability platform | Prometheus, Grafana, OpenTelemetry, Alloy, Loki, Tempo, Mimir, Pyroscope | [High-level design](projects/04-distributed-observability/HLD.md) | Not started |

Start with Project 1 and complete its acceptance criteria before moving to Project 2. Later projects reuse earlier work where useful. Each remains independently documented.

## Learning workflow

1. Follow the [roadmap](ROADMAP.md) and read the relevant high-level design (HLD).
2. Confirm the next milestone and its assumptions before implementing it.
3. Learn the relevant concepts and perform the work manually before automating it.
4. Commit small, understandable changes; test each milestone and record evidence.
5. Break the system deliberately in a controlled lab, investigate, recover and document lessons.
6. Review the project's completion criteria before marking it complete.

## Design principles

- Prefer a reproducible local lab initially; cloud exercises are opt-in and require budget awareness.
- Use a small workload first, then a realistic multi-service application when resources permit.
- Do not commit credentials, private telemetry, kubeconfigs, Terraform state or sensitive logs. Use placeholder examples and appropriate secret storage.
- Pin reviewed versions of tools, images, dependencies and providers during implementation.
- Treat reliability as measurable user-facing outcomes, not just dashboards or component health.
- Distinguish proposed design, implementation, validation evidence and remaining limitations.
- Do not present lab simulations as production experience.

## Documentation and implementation layout

```text
README.md
ROADMAP.md
projects/
  01-kubernetes-gitops/HLD.md
  02-infrastructure-automation/HLD.md
  03-sre-reliability/HLD.md
  04-distributed-observability/HLD.md
```

As we build, each project can add its own README, configuration, automation, runbooks, architecture decisions and evidence. The current repository establishes the designs and learning backlog only.

## References

Use original documentation and open-source repositories as learning references, not as completed portfolio deliverables. Each HLD links the relevant upstream projects. The learning roadmap includes additional practice resources.
