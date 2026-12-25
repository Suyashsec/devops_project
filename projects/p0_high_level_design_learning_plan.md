# P0 — Automated Containerized Service & CI/CD Delivery Pipeline: High-Level Design

**Status:** Proposed design; foundational precursor to P1 (Kubernetes & GitOps).

---

## 1. Goal and Scope

Build a reliable, end-to-end delivery pipeline for a stateful Python web application running on a single Linux virtual machine before introducing Kubernetes abstractions. The primary objective is to master how Linux processes, network sockets, reverse proxies, container isolation, persistent volumes, automated CI security gates, and health-checked deployments operate at the operating-system level.

Start by deploying a small Python HTTP API and PostgreSQL database manually on Linux to observe raw networking and process management (`systemd`), then replace manual operations incrementally with Docker Compose, Nginx, GitHub Actions, Trivy, GitHub Container Registry (GHCR), automated rollback logic, and baseline Prometheus/Grafana metrics.

**Out of scope:**
- Container orchestration / Kubernetes, Helm, and GitOps controllers (covered in **P1**).
- Multi-VM cloud provisioning and Infrastructure as Code / Terraform (covered in **P2**).
- Formal SRE error-budget policies and chaos engineering (covered in **P3**).
- Distributed tracing and centralized log aggregation stacks (covered in **P4**).

---

## 2. Proposed Architecture

### 2.1 End-to-End Delivery & Runtime Flowchart

```mermaid
flowchart TD
    subgraph Workstation["Developer Workstation (WSL)"]
        Dev[Developer] -->|Write code & pytest| GitPush[Push Branch / Open PR]
    end

    subgraph GitHub["GitHub & Supply Chain (CI)"]
        GitPush --> GHA[GitHub Actions CI]
        GHA -->|1. Lint & Unit Test| Pytest[pytest Suite]
        Pytest -->|2. Multi-stage Build| Build[Docker Image Build]
        Build -->|3. Vulnerability Scan| Trivy[Trivy Security Gate]
        Trivy -->|4. Push Immutable SHA/Digest| GHCR[(GitHub Container Registry)]
    end

    subgraph CD["Automated Deployment (CD)"]
        GHCR -.->|Image Pull| DeployScript
        Trivy -->|5. On Merge to main: SSH Trigger| DeployScript[deploy.sh + Health Check Gate]
    end

    subgraph AzureVM["Azure Linux Virtual Machine (Runtime Host)"]
        NSG[Azure NSG Firewall: Allow 80, Restricted 22] --> Nginx

        subgraph DockerHost["Docker Engine"]
            subgraph FrontNet["frontend-net (Bridge)"]
                Nginx[Nginx Reverse Proxy :80] --> App[Python FastAPI Service :8000]
            end

            subgraph BackNet["backend-net (Isolated Bridge)"]
                App --> Postgres[(PostgreSQL :5432)]
            end

            subgraph MonNet["monitoring-net (Bridge)"]
                Prom[Prometheus] -->|Scrape /metrics| App
                Prom -->|Scrape Host Metrics| NodeExp[Node Exporter]
                Grafana[Grafana Dashboard] --> Prom
            end

            PGVol[(Named Volume: pgdata)] --- Postgres
        end

        DeployScript -->|Update Container & Poll /readyz| App
        DeployScript -->|Auto-Rollback on Failure| App
    end

    Client([External User / Browser]) --> NSG
```

### 2.2 Architectural Boundaries
1. **Workstation vs. Target Host:** Code authoring, local unit testing, and Git operations happen on the developer's WSL environment; runtime services execute strictly on the remote Azure Linux VM.
2. **Network Segmentation:** External traffic enters solely through the Azure NSG on TCP port `80` to **Nginx**. Application port `8000` and PostgreSQL port `5432` are isolated on internal Docker bridge networks and never exposed directly to the public internet.
3. **Immutable Releases:** Every merged commit builds a container image pinned to its Git commit SHA and cryptographic SHA256 digest rather than relying on mutable `:latest` tags, making rollbacks deterministic.

---

## 3. Component Responsibilities

| Component | Responsibility | How It Prepares You for P1 (Kubernetes & GitOps) |
| :--- | :--- | :--- |
| **Linux VM + `systemd` + Azure NSG** | Host OS, firewall port filtering, daemon lifecycle management, SSH hardening | Kubernetes Worker Node, `kubelet` process supervision, and `NetworkPolicy` |
| **Python FastAPI + PostgreSQL** | Stateless HTTP REST API paired with a stateful relational database | Stateless `Deployment` vs. stateful `StatefulSet` design |
| **Nginx (Reverse Proxy)** | Single public entry point, HTTP routing, header forwarding, connection buffering | Kubernetes `Ingress` Controller / Gateway API and `Service` load balancing |
| **Docker & Docker Compose** | Multi-stage builds, non-root execution, isolated virtual networks, named volumes | Container runtime (`containerd`), `Pod` specs, and `PersistentVolumeClaim` |
| **GitHub Actions + GHCR** | Automated unit testing, reproducible builds, immutable container registry | Identical CI stage carried directly into P1 |
| **Trivy** | Scan OS layers, Python packages, and `Dockerfile` misconfigurations for CVEs | Supply-chain security gate carried directly into P1 |
| **Deploy & Rollback Script (`deploy.sh`)** | Record current digest, start new container, verify `/readyz`, revert on failure | Kubernetes `RollingUpdate`, Readiness Probes, and Argo CD rollbacks |
| **Prometheus + Node Exporter + Grafana** | Scrape RED metrics (Rate, Errors, Duration) and Linux host CPU/RAM health | Rollout health signals and HPA autoscaling telemetry in P1 |

---

## 4. Functional and Operational Requirements

### 4.1 Application Contract
- `GET /tasks` and `POST /tasks`: Read and write task items in PostgreSQL to prove data durability across container restarts and version upgrades.
- `GET /healthz`: **Liveness endpoint** — confirms the Python HTTP event loop is alive (returns `200 OK` without querying downstream dependencies).
- `GET /readyz`: **Readiness endpoint** — executes a lightweight `SELECT 1` against PostgreSQL; returns `200 OK` only when the service can handle real traffic, or `503 Service Unavailable` if the database is unreachable.
- `GET /metrics`: Exposes Prometheus telemetry (request count by status code, request latency histograms, active requests).

### 4.2 Security & Hardening Requirements
- **Zero secrets in Git:** Database credentials, SSH deploy keys, and registry tokens must reside in GitHub Actions Secrets or restricted `.env` files (`chmod 600`) on the VM.
- **Container hardening:** Multi-stage `Dockerfile`, minimal base image (pinned version), `.dockerignore` excluding `.git`/`venv`/`.env`, and execution under an explicit non-root UID/GID.
- **Least-privilege network exposure:** Verify from an external machine that `<AZURE_PUBLIC_IP>:80` responds while `<AZURE_PUBLIC_IP>:8000` and `<AZURE_PUBLIC_IP>:5432` are unreachable.

### 4.3 Deployment & Recovery Requirements
- Before pulling or starting a new release, the deployment script stores the currently running image identifier in a `.last_good_release` state file.
- After starting the new container, the deployment script polls `/readyz` across a bounded retry window (e.g., 10 attempts, 2 seconds apart).
- If `/readyz` fails to report `200 OK`, the deployment script captures container logs for debugging, automatically restarts the `.last_good_release` image, re-verifies `/readyz`, and fails the CI/CD job with a non-zero exit code.

---

## 5. Planned Repository Structure

```text
p0-container-cicd-platform/
├── .github/
│   └── workflows/
│       └── ci-cd.yml             # Test -> Build -> Trivy Scan -> Push GHCR -> Deploy
├── app/
│   ├── __init__.py
│   ├── main.py                   # FastAPI endpoints (/tasks, /healthz, /readyz, /metrics)
│   ├── db.py                     # PostgreSQL connection pool & schema bootstrap
│   └── requirements.txt          # Pinned Python dependencies
├── tests/
│   └── test_app.py               # pytest unit & endpoint tests
├── nginx/
│   └── nginx.conf                # Reverse proxy routing & security headers
├── monitoring/
│   └── prometheus.yml            # Scrape targets (app:8000, node-exporter:9100)
├── scripts/
│   └── deploy.sh                 # Idempotent rollout, readiness check, auto-rollback
├── Dockerfile                    # Multi-stage, non-root production image
├── .dockerignore
├── docker-compose.yml            # Multi-network service & volume orchestration
├── .env.example                  # Documented environment variables (no real secrets)
└── README.md                     # Runbook, architecture notes, troubleshooting log
```

---

## 6. Phase-Wise Learning & Implementation Plan

Every phase follows a **Concept-First** approach: build the layer cleanly, observe how it works under the hood, and perform a deliberate failure exercise before advancing.

| Phase | Core Concepts Mastered | Implementation Milestones | "Break It to Learn It" Gate / Evidence |
| :--- | :--- | :--- | :--- |
| **Phase 1: Linux, Processes & Networking** | TCP ports & sockets (`127.0.0.1` vs `0.0.0.0`), Linux `systemd` units, environment variables, Azure NSG firewall rules, Nginx reverse proxying | Write the Python FastAPI + PostgreSQL app in WSL. Deploy **manually without Docker** on the Azure VM using `systemd` and Nginx. | Kill Python with `kill -9` and verify `systemd` restarts it; stop PostgreSQL and prove `/healthz` returns `200` while `/readyz` returns `503`. |
| **Phase 2: Containers & Multi-Container Networking** | Image layers, build caching, multi-stage builds, non-root UIDs, virtual bridge networks, internal DNS discovery, named persistent volumes | Write a hardened `Dockerfile` and `docker-compose.yml` (`nginx`, `app`, `postgres`) across isolated frontend/backend networks. | Insert rows via `POST /tasks`, run `docker compose down` and `up -d`, and verify all rows survived inside the `pgdata` volume. |
| **Phase 3: CI & Supply-Chain Security** | CI pipelines, unit test gates, container registries (GHCR), mutable tags vs. immutable SHA digests, CVE scanning with Trivy | Build `.github/workflows/ci-cd.yml` (CI jobs): run `pytest`, build image, scan with Trivy, publish pinned SHA image to GHCR. | Open a PR with a broken unit test or vulnerable dependency and capture evidence that GitHub Actions blocks image publication. |
| **Phase 4: Automated CD, Health Gates & Rollback** | Least-privilege SSH deploy keys, GitHub Secrets, zero-trust configuration, post-deploy readiness polling, automated rollback | Write `scripts/deploy.sh` and wire the CD job on merge to `main`. Deploy automatically to the Azure VM with rollback protection. | Merge a deliberately poisoned build (e.g., broken DB init); verify `deploy.sh` detects `/readyz` failure and restores the previous working release. |
| **Phase 5: Baseline Observability & Runbook** | Pull-based telemetry, counters vs. gauges vs. histograms, RED metrics (Rate, Errors, Duration), host resource utilization | Add Prometheus, Node Exporter, and Grafana to Compose. Generate synthetic traffic bursts and document a clean rebuild runbook. | Trigger a load spike and intentional `500` errors from WSL; capture Grafana screenshots showing request rate, error percentage, and latency spikes. |

---

## 7. Completion Criteria

- [ ] A reviewer can follow `README.md` to provision the stack on a fresh Ubuntu VM and verify `POST /tasks` and `GET /tasks` via port `80`.
- [ ] PostgreSQL data persists intact across container restarts and application version upgrades.
- [ ] External scans/requests confirm ports `8000` and `5432` are inaccessible from outside the Azure VM.
- [ ] CI rejects a deliberately failing `pytest` test or Trivy critical vulnerability before publishing to GHCR.
- [ ] Merging a failing application release triggers automated rollback on the Azure VM with captured failure logs and restored user traffic.
- [ ] Grafana visualizes live request rate, error rate, request latency, and VM CPU/RAM utilization.
- [ ] Cleanup and VM deallocation instructions are documented to prevent unnecessary cloud spend.

---

## 8. References

- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [Docker Multi-Stage Builds](https://docs.docker.com/build/building/multi-stage/)
- [Docker Compose Networking](https://docs.docker.com/compose/how-tos/networking/)
- [Nginx Reverse Proxy Guide](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Trivy Vulnerability Scanner](https://github.com/aquasecurity/trivy)
- [Prometheus Querying & Metric Types](https://prometheus.io/docs/concepts/metric_types/)