# IroncladStack

<img src="doc/images/logo.png" alt="drawing" width="200"/>

Air-gapped cloud platform and PaaS alternative to Cozystack.
## Overview
IroncladStack is a free, open-source platform for building clouds in fully air-gapped environments. It transforms bare metal servers into an intelligent system with a simple REST API for spawning Kubernetes clusters, Database-as-a-Service, virtual machines, load balancers, HTTP caching services, and other services with ease.
Designed from the ground up for zero external connectivity, IroncladStack targets regulated industries (defense, finance, healthcare) where internet access is restricted or prohibited.
## Features
| # | Feature | Description |
|---|---------|-------------|
| 1 | **Zero-Touch Air-Gapped Bootstrap** | One-command installation requiring zero external connectivity. Pre-seeded certificates, internal CA, and DNS resolution configured entirely offline. No dependency on external package registries or cloud-init during initial setup. |
| 2 | **Immutable, Signed Offline Artifact Registry** | All container images, VM templates, OS packages, and CLI binaries pre-cached and cryptographically signed. No pull from Docker Hub, Quay, or other external registries. Updates delivered via offline media (USB, tape, internal mirror). |
| 3 | **Enhanced Security & Compliance** | FIPS 140-2/140-3 validated cryptography stack. HSM/KMIP integration for key management. Zero-trust networking with mTLS by default, mandatory access controls (SELinux/AppArmor), and CIS-hardened defaults. Built-in audit logging, SIEM forwarding, and compliance reporting (SOC 2, ISO 27001, NIST 800-53). |
| 4 | **Stronger Multi-Tenant Isolation** | Kernel-level or hypervisor-level isolation beyond standard Kubernetes namespaces (e.g., Kata Containers, gVisor, or custom lightweight VMs). Network policies enforced at the virtual switch level, not just CNI plugins. |
| 5 | **GitOps-Native Control Plane** | Entire cluster state managed via Git; works entirely with local Git servers (Gitea/GitLab Community Edition bundled). Offline commit/push workflows; no dependency on GitHub/GitLab.com. |
| 6 | **Integrated Backup & Disaster Recovery** | Air-gapped backup to tape/LTO, offline NAS, or encrypted removable media. Point-in-time recovery without network; automated snapshot scheduling with air-gapped retention policies. |
| 7 | **Developer-First Offline Experience** | Local dev environments (devcontainers/devboxes) that mirror production exactly. One-command IDE setup with offline package caching. Comprehensive CLI with fully offline help and local documentation. |
| 8 | **Policy as Code & Governance** | OPA/Gatekeeper integration plus a custom policy engine for air-gapped constraints. Automated compliance scanning and remediation without internet access. |
| 9 | **Cost Governance & Showback** | Granular resource quotas with hard limits per tenant. Showback/chargeback dashboards; cost anomaly detection based on local usage metrics. |
| 10 | **Edge & IoT Extension** | Lightweight agent for resource-constrained edge nodes. Intermittent connectivity support with sync-on-connect and conflict resolution. |
| 11 | **Multi-Hypervisor & Multi-Architecture Support** | Support for KVM, VMware, Hyper-V, and bare metal. Cross-architecture VM templates (x86_64, ARM64, RISC-V) for heterogeneous clusters. |
| 12 | **Bundled Observability Stack** | Pre-configured Prometheus, Grafana, Loki, and Jaeger that operate entirely offline. No external data collection or cloud-based alerting. |
| 13 | **AI/ML Workload Suite** | Model registry, experiment tracking, and MLOps pipelines (KubeFlow-like but fully offline). GPU scheduling with NVIDIA/AMD driver bundling and air-gapped CUDA toolkit distribution. |
| 14 | **Simple API & Ecosystem** | Intuitive REST API and Terraform provider. Community plugin SDK for adding new services without core code changes. Extensive local documentation and examples. |
## Strategic Edge
IroncladStack treats air-gapping as the primary design constraint, not an afterthought. Every component is fully self-contained, signed, and upgradeable via offline media. This targets regulated industries where Cozystack's current model falls short.
## License
Apache 2.0
