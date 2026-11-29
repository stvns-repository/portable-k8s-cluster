# Portable Kubernetes Infrastructure (AWS EKS and GCP GKE)

[![Project Status: In Progress](https://img.shields.io/badge/status-in_progress-yellow.svg)](#)

> **Work in Progress:** This repository contains an ongoing portable infrastructure deployment utilizing **Terraform** to provision and configure decoupled, Kubernetes environments on **Google Cloud Platform (GCP)** and **Amazon Web Services (AWS)** respectively.

---

## Architecture Overview

This repository is constructed in a way that the execution phases (using remote state references) are decoupled to ensure clear separation of concerns, basic security boundaries, and modular lifecycle management:

- **Phase 1: Foundation**
  - **GCP:** VPC creation, custom subnets, secondary IP ranges, and GKE cluster provisioning.
  - **AWS:** VPC networking, subnets, routing, and EKS cluster provisioning.
- **Phase 2: Security & Identity** 
  - **GCP:** Google Service Accounts (GSA) and Workload Identity IAM bindings (`roles/iam.workloadIdentityUser`). 
  - **AWS:** IAM Roles for Service Accounts (IRSA) and OIDC federated trust policies.
- **Phase 3: Workloads & Initial Kubernetes components (with testing)** 
  - **GCP:** *(Upcoming)*
  - **AWS:**
    - Deploy a containerized multi-component app stack that simulates an active workload via GitOps. 
    - Deploy pre-defined Kubernetes manifest files and validate.
- **Phase 4: ArgoCD and Observability**
  - **AWS:** 
    - Deploy ArgoCD.
    - Deploy Prometheus and Grafana (Observability) using the kube-prometheus-stack Helm chart.
    - (Simulate) Validate accessibility of ArgoCD and Grafana dashboard (via localhost) by running port-forwarding.
- **Phase 5: Ingress**
  - **AWS:** 
    - Deployed the AWS LB Controller (Ingress Controller) via Helm to manage external traffic routing directly from Kubernetes Ingress resources.
    - Deployed a shared external Application Load Balancer (ALB) utilizing target-type ip for container-native routing.
    - Configured path-based routing (/argocd/) targeting the Argo CD server service.
    - Configured path-based routing (/grafana/) targeting the Grafana service.

- **Phase 6: Notification and Alerts**
  - **AWS:** 
    - Deployed and configured `kube-prometheus-stack` via Argo CD with automated synchronization and server-side apply policies.
    - Fixed Prometheus-to-Grafana scraping metrics path discrepancies by using a dedicated custom `ServiceMonitor` targeting the correct un-prefixed `/metrics` endpoint.
    - Configured routing rules and integrated Slack webhook notifications on a dedicated channel (`#alerts-channel`).
    - Suppressed false-positive control plane alerts (`KubeSchedulerDown`, `KubeControllerManagerDown`).
---

## Backend & State Architecture

- **Partial Configurations:** Terraform backends are decoupled using `backend.hcl` files per phase/cloud provider.
- **Naming Conventions & Isolation:**
  - GCP State Prefix: `gcp/foundation`, `gcp/security`
  - AWS State Prefix: `aws/foundation`, `aws/security`

---
## Security & Governance

To maintain standards across the files for this specific project, I decided to integrate **Trivy** for automated security scanning.
You are free to remove the trivy.yml from the .github/workflows directory.

---
## Deployment & Verification
Because each phase uses decoupled remote state (`backend.hcl`) and specific prerequisites, please follow the dedicated setup guides inside each directory:

- **Phase 1: Foundation**
  - [AWS Foundation Guide](portable-k8s-cluster/terraform/aws/phase-1-foundation/README.md)
  - [GCP Foundation Guide](./terraform/gcp/phase-1-foundation/README.md) *(Upcoming)*

### Phase 2 Initialization
  - [AWS Foundation Guide](portable-k8s-cluster/terraform/aws/phase-2-security/README.md)
  - [GCP Foundation Guide] *(Upcoming)*

### Phase 3 Initialization
  - [AWS Foundation Guide](portable-k8s-cluster/terraform/aws/phase-3-workload/README.md)
  - [GCP Foundation Guide] *(Upcoming)*


### Phase 4 Initialization
*(Upcoming)*

### Phase 5 Initialization
*(Upcoming)*

### Phase 6 Initialization
*(Upcoming)*
