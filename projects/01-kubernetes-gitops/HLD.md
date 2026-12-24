# P1 — Kubernetes & GitOps delivery platform: high-level design

**Status:** Proposed design; implementation not started.

## 1. Goal and scope

Build a repeatable delivery platform that turns a reviewed source-code change into a tested container image, a declarative Kubernetes deployment and a safely promoted application. Learn how Kubernetes behaves under normal and failed deployments.

Start with a small HTTP service exposing health endpoints; add a realistic microservices workload only after the baseline works. Choose one upstream reference during P1.1: [Google Online Boutique](https://github.com/GoogleCloudPlatform/microservices-demo) or [AWS Retail Store](https://github.com/aws-containers/retail-store-sample-app). Pin the chosen upstream revision and respect its license. Write and explain your own platform configurations; do not simply copy a completed deployment.

**Out of scope:** paid cloud infrastructure (P2), full reliability program (P3) and a dedicated observability platform (P4).

## 2. Proposed architecture

```mermaid
flowchart TD
    Dev[Developer] --> PR[Source pull request]
    PR --> CI[GitHub Actions: test, build, scan]
    CI --> Registry[Container registry: immutable image]
    CI --> Change[GitOps configuration pull request]
    Registry --> Workload
    Change --> Git[Git: desired deployment state]
    Git --> Argo[Argo CD]
    Argo --> NsDev[Development namespace]
    Argo --> NsStage[Staging namespace]
    Argo --> NsProd[Simulated production namespace]
    NsProd --> Workload[Ingress or Gateway and workload]
    Workload --> Monitor[Basic Prometheus and Grafana]
    Monitor --> Analysis[Rollout health checks]
    Analysis --> Workload
```

The namespaces are local learning environments, not a claim of production-grade isolation. Use a separate cluster/account if practicing stronger isolation later. The source and GitOps configuration can be in clearly separated directories in this repository initially; separate repositories are optional later.

## 3. Component responsibilities

| Component | Responsibility |
| --- | --- |
| Docker + registry (GHCR proposed) | Build a reproducible, tagged image; deploy a pinned digest |
| Kubernetes | Scheduling, workload lifecycle, service discovery, configuration and resource controls |
| Helm | Package manifests and parameterize environments without committing rendered secrets |
| GitHub Actions | Run tests, manifest validation and image build/scanning; publish only approved changes |
| Trivy | Scan images and relevant configuration; define a documented severity/exception policy |
| Argo CD | Reconcile reviewed Git desired state; show drift and deployment health |
| Argo Rollouts | Optional controlled canary progression, metric analysis and abort |
| Prometheus/Grafana | Baseline request/error/latency and resource telemetry; rollout health signals |

CI must not directly mutate the cluster in the GitOps stage. Promotion is a reviewed update to image/config in Git. Use least-privilege CI and registry permissions, namespace-scoped access where feasible, and appropriately scoped secret storage.

## 4. Functional and operational requirements

- Kubernetes basics: Deployment, Service, ConfigMap, Secret references, requests/limits, readiness/liveness/startup probes, rollout history.
- Networking: trace client → ingress/gateway → Service → Pod; understand DNS and Service selectors; verify policy enforcement rather than assume support in the current CNI.
- Deploy two revisions, promote from dev to staging to simulated production, demonstrate drift detection, and revert a bad Git change.
- Introduce HPA once usable metrics are available; verify actual scaling and bound resources.
- Document stateful dependencies and persistent storage before adding them. A local cluster is not highly available.
- No credentials or tokens in source. Avoid floating image tags; keep rollback-compatible versions.

## 5. Implementation milestones

| Milestone | Work | Evidence/gate |
| --- | --- | --- |
| P1.1 | Select small workload, Dockerfile and local deployment | Build/test image; healthy HTTP response; explain image and network flow |
| P1.2 | Kubernetes manifests, Helm, environment configuration | Helm lint/render, service connectivity, probes, resource behavior; demonstrate pod recreation |
| P1.3 | CI and registry, Argo CD | Test failure blocks merge/publish; successful commit produces image; reviewed Git change reconciles |
| P1.4 | Security, rollout checks, HPA and rollback | Bad revision fails readiness or canary criteria; recover to known-good revision; load test and inspect scaling |
| P1.5 | Documentation and acceptance | Recreate from a clean local lab using documented steps; archive sanitized evidence |

## 6. Completion criteria

- [ ] A reviewer can reproduce the local environment and successful request path.
- [ ] CI rejects a deliberately broken test or invalid manifest and publishes a known-good immutable image.
- [ ] Argo CD reconciles a reviewed configuration change; drift and rollback are demonstrated.
- [ ] A failing release is detected and stopped or reverted; verify user-facing recovery.
- [ ] Access controls, resource budgets, limitations, and cleanup steps are documented.
- [ ] Deployment history, diagrams, test output, and a troubleshooting runbook are committed.

## 7. References

- [Kubernetes documentation](https://kubernetes.io/docs/)
- [Helm documentation](https://helm.sh/docs/)
- [GitHub Actions](https://docs.github.com/en/actions)
- [Argo CD](https://argo-cd.readthedocs.io/)
- [Argo CD example applications](https://github.com/argoproj/argocd-example-apps)
- [Argo Rollouts demo](https://github.com/argoproj/rollouts-demo)
- [Trivy](https://github.com/aquasecurity/trivy)
