# P2 — Infrastructure automation platform: high-level design

**Status:** Proposed design; implementation not started.

## 1. Goal and scope

Provision reproducible infrastructure, configure Linux hosts and prepare an environment suitable for hosting the P1 workload. Learn cloud networking, Infrastructure as Code, configuration management, remote state, security and infrastructure lifecycle.

Begin with a disposable local lab or isolated test hosts. A cloud extension may use AWS (VPC/EC2/EKS is the reference example) or Azure (VNet/VM/AKS is an equivalent alternative). Final provider and cluster type must be chosen before implementation. Do not provision paid services until a budget, permissions and teardown plan are approved.

## 2. Proposed architecture (cloud target example)

```mermaid
flowchart TD
    Engineer[Engineer] --> Git[Infrastructure Git repository]
    Git --> CI[CI: format, validate, policy and plan]
    CI --> Approval[Reviewed apply on protected environment]
    Approval --> TF[Terraform]
    TF <--> State[Restricted encrypted remote state and locking]
    TF --> Net[Virtual network: public and private subnets]
    Net --> LB[Public application load balancer]
    Net --> Nodes[Private Linux hosts or managed Kubernetes nodes]
    LB --> Nodes
    TF --> Inv[Sanitized inventory or outputs]
    Inv --> Ansible[Ansible playbooks]
    Ansible --> Hosts[User-managed Linux hosts]
    Nodes --> App[Project 1 workload]
    Hosts --> App
```

The diagram is a target for cloud practice, not a requirement for the local lab. Ansible manages user-controlled Linux hosts; managed Kubernetes nodes should use provider-supported configuration rather than manual package changes. Use a reachable, controlled administrative path (for example, provider session access or restricted bastion) instead of exposing SSH widely.

## 3. Components and boundaries

| Component | Responsibility |
| --- | --- |
| Terraform modules | Network/subnets/routing, access policies, compute and optional managed cluster |
| State backend | Durable, encrypted, access-controlled state with supported locking and recovery |
| Environment configuration | Separate state and variables per environment; no plaintext secrets in Git |
| Ansible | Packages, users, systemd services, configuration and baseline host controls |
| CI pipeline | Format, validate, lint, security scan, review plan; separate approved apply and destroy |
| P1 workload | Repeatable application deployment, kept separate from infrastructure provisioning |

For local practice, Terraform may provision disposable VMs or other isolated supported resources. Select a provider that actually fits the installed lab and demonstrate meaningful resource lifecycle; do not treat a no-op local example as cloud infrastructure experience.

## 4. Requirements and design decisions

- Design network CIDRs, subnets, routing, DNS, inbound/outbound access and a packet/request path; explain why each rule exists.
- Write reusable modules with explicit inputs/outputs, pinned providers and configuration.
- Apply least privilege: split read/plan and deployment roles as supported; prefer short-lived CI identity instead of stored cloud access keys.
- State can contain secrets. Protect backend and plan artifacts, never commit state or saved plans, and document recovery procedures.
- Re-running a stable Terraform plan should produce no unexpected changes. Re-running Ansible should be idempotent except explicitly documented operations.
- Separate destructive changes from normal apply; inspect plan before execution.
- Use budget notifications, tags, time-boxed resources and teardown verification; budget alerts alone do not cap all charges.

## 5. Implementation milestones

| Milestone | Work | Evidence/gate |
| --- | --- | --- |
| P2.1 | Select local or cloud target; design topology and access | Diagram, CIDR/routing table, cost assumptions and approved target |
| P2.2 | Terraform modules, state and environment variables | Successful validation, reviewed plan, apply to isolated lab; verify no unexpected drift |
| P2.3 | Ansible inventory, roles, systemd configuration | Host health verified; second run shows intended idempotency |
| P2.4 | CI validation, plan approval, security and lifecycle | Invalid config blocked; approved deploy succeeds; no secrets exposed |
| P2.5 | Deploy workload, teardown and document | Connectivity and workload health; confirmed cleanup and reproducibility |

## 6. Completion criteria

- [ ] Infrastructure comes from reviewed declarative code, not undocumented console changes.
- [ ] One complete provision → configure → validate → destroy cycle is recorded.
- [ ] Network access works as designed and unauthorized exposure is absent in the tested scope.
- [ ] State and credentials are protected; no secrets appear in the repository or logs.
- [ ] Stable Terraform plan and repeated Ansible execution show expected behavior.
- [ ] Cost/resource cleanup and recovery limitations are documented.

## 7. References

- [Terraform documentation](https://developer.hashicorp.com/terraform/docs)
- [Ansible documentation](https://docs.ansible.com/)
- [TechiesCamp DevOps Projects](https://github.com/techiescamp/devops-projects) — AWS VPC design/automation and cloud networking examples
- [AWS VPC documentation](https://docs.aws.amazon.com/vpc/)
- [Azure virtual network documentation](https://learn.microsoft.com/en-us/azure/virtual-network/)
