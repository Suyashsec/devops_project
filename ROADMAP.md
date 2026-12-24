# Project-based learning roadmap

## Objective and constraints

Develop the practical ability to deliver software safely, provision infrastructure, diagnose failures, define and measure reliability, and engineer a reusable telemetry platform. Work one project at a time.

**Working assumptions:** approximately three hours of study per day when available; a 16 GB laptop with WSL2 and local Kubernetes. The timeline is an estimate, not a deadline. Existing observability familiarity can accelerate fundamentals, but Kubernetes, Linux, networking and infrastructure automation need deliberate hands-on practice.

## Sequence and estimated effort

| Phase | Deliverable | Estimate | Exit gate |
| --- | --- | --- | --- |
| P0 | Foundational practice and lab preparation | 1–2 weeks, then ongoing | Explain the basic request path, troubleshoot a Linux service, containerize a small app and deploy it locally |
| P1 | [Kubernetes & GitOps](projects/01-kubernetes-gitops/HLD.md) | 4–6 weeks | Reproducible delivery pipeline, safe rollout, rollback, basic operational monitoring |
| P2 | [Infrastructure automation](projects/02-infrastructure-automation/HLD.md) | 4–6 weeks | Repeatable provision/configure/validate/destroy lifecycle with controlled state and permissions |
| P3 | [SRE reliability](projects/03-sre-reliability/HLD.md) | 4–6 weeks | Measured SLOs and repeatable failure-to-recovery drills with postmortems |
| P4 | [Distributed observability](projects/04-distributed-observability/HLD.md) | 4–6 weeks | Reusable telemetry pipelines with correlation, measured performance and failure handling |

A ~5–6 month target is reasonable if study time stays consistent. Extend it as needed rather than skipping acceptance gates.

## P0 — Foundations

- Linux: systemd, processes, signals, memory, CPU, disk, permissions, journal logs, basic Bash scripting.
- Networking: DNS, TCP/HTTP/TLS, IP addressing, routing, ports, proxies, network troubleshooting.
- Git: branching, commits, pull requests, conflict resolution, revert and review.
- Docker: images vs containers, build layers, networking, volumes, Compose and resource limits.
- Kubernetes: Pods, Deployments, Services, configuration, scheduling, namespaces, events, logs and probes.

Practice resources:
- [KodeKloud](https://kodekloud.com/) — Kubernetes fundamentals and exercises (access terms vary).
- [SadServers](https://sadservers.com/scenarios) — Linux and DevOps troubleshooting labs.
- [TechiesCamp DevOps Projects](https://github.com/techiescamp/devops-projects) — practical infrastructure projects.
- [DevOps Exercises](https://github.com/bregman-arie/devops-exercises) — exercises and concept checks.
- [90 Days of DevOps](https://github.com/MichaelCade/90DaysOfDevOps) — supplementary learning path.
- [Roadmap.sh DevOps projects](https://roadmap.sh/devops/projects) — focused exercises.
- [Kubernetes The Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way) — optional later study of Kubernetes internals.

## Milestone tracker

- [ ] P0.1 Verify WSL, Docker, Kubernetes, Git and laptop resource baseline.
- [ ] P0.2 Complete foundational Linux/network/Kubernetes exercises.
- [ ] P1.1 Select workload and deploy/containerize locally.
- [ ] P1.2 Write manifests and Helm chart; verify Kubernetes lifecycle.
- [ ] P1.3 Implement CI, image registry and GitOps deployment.
- [ ] P1.4 Add health, security controls and rollout/rollback tests.
- [ ] P1.5 Document acceptance evidence.
- [ ] P2.1 Choose lab infrastructure target and define network design.
- [ ] P2.2 Build reusable Terraform modules and state approach.
- [ ] P2.3 Configure hosts with Ansible and validate idempotency.
- [ ] P2.4 Add reviewable pipeline and lifecycle tests.
- [ ] P2.5 Document acceptance evidence and cleanup.
- [ ] P3.1 Define reliability targets and measure baseline.
- [ ] P3.2 Implement SLI/SLO rules, error budgets and alerts.
- [ ] P3.3 Add bounded load and chaos experiments.
- [ ] P3.4 Run incident response, recovery verification and postmortems.
- [ ] P3.5 Document acceptance evidence.
- [ ] P4.1 Design telemetry schema and pipeline routing.
- [ ] P4.2 Collect metrics, logs and traces and validate correlation.
- [ ] P4.3 Add profiling, provisioning as code and self-monitoring.
- [ ] P4.4 Test throughput, cardinality, failure buffering and recovery.
- [ ] P4.5 Document acceptance evidence and optional scale-out experiment.

## How to work on each milestone

Use a short implementation plan, a feature branch and small commits. Include a change summary, architecture decision (if any), validation commands, expected vs observed results, relevant sanitized output/screenshots, and a known-limitations section. Record failed experiments honestly and avoid claiming completion based on installation alone.

Prefer automation in this order: understand manually → make reproducible → validate → automate → test failure and recovery. Use assistance to explain and review, but be able to reproduce and explain the critical steps yourself.

Before any paid cloud deployment, approve a target architecture, budget, spending controls, access scope and teardown plan. Do not run chaos experiments against shared or production systems.

## Resource-aware lab strategy

A 16 GB laptop is suitable for limited local exercises, not necessarily every full stack together. Start with one small app and one local cluster; stop unused services, use explicit resource requests/limits, conservative replicas, and short telemetry retention. Record actual resource use before increasing workload size. The full multi-service app and distributed/multi-node experiments are optional until resources allow.
