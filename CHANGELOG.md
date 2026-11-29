[2026-10-29] - Initial Phase & Core Infrastructure Completion
Added
- **GCP Phase 1 (Foundation):** Successfully provisioned core VPC networking, subnets, and GKE control plane/node pools from a clean state.

- **AWS Phase 1 (Foundation):**Validated baseline VPC and EKS infrastructure state.

Trivy (Security): Scan files for any misconfiguration and vulnerabilities.

[2026-10-30]

- **AWS Phase 2 (Security):**  Deployed IRSA (IAM Role for Service Accounts). 

- **AWS Phase 3 (Workload):**  
  - Introduced GitHub workflow for the CI/CD portion of phase 3, and succeeding phases.  
  - Deployed app/ that contains the Docker components. This is further pushed to AWS ECR via GitHub actions.  
  - Deployed the Kubernetes manifests/ file (locally) and validated through a quick simulation.

[2026-11-01]

- **GCP Phase 2 (Security):** Deployed workload identity.

[2026-11-02]

- **AWS Phase 4 (ArgoCD and Observability):**  
  - Increased EKS desired node size to accommodate the deployment of Prometheus and Grafana.
  - Introduced ArgoCD for GitOps-based continuous deployment and manifest synchronization. 
  - Deployed Prometheus and Grafana via the kube-prometheus-stack Helm chart.
  - Validated service discovery and accessibility for both ArgoCD and the Grafana dashboard via localhost.

[2026-11-03]

- **Git repository:**  
  - Rename the repository to reflect the project's actual vision and architecture. 

[2026-11-04]

- **AWS Phase 2 (Security):**  
  - Modified controller-irsa.aws.tf to add necessary roles and policies that'll be used for the Phase 5 of the lab.

[2026-11-05]

- **AWS Phase 4 (ArgoCD and Observability):**  
  - Add ArgoCD parameters and kustomization yaml. This is necessary for the Phase 5 of the lab.

- **AWS Phase 5 (Load Balancer):**  
  - Implement ArgoCD Ingress Controller and define a routing path for argocd. 
  - Secure ALB's security group to only allow inbound rule from port 80.

[2026-11-06]
- **AWS Phase 4 (ArgoCD and Observability):**  
  - Configured Grafana server settings (`grafana.ini` with explicit domain, root URL, and sub-path routing) to support ALB path-based routing and prevent issues with redirect loops.

- **AWS Phase 5 (Load Balancer):**  
  - Implemented the Ingress resource and path routing rules to expose Grafana through the shared AWS ALB.

[2026-11-11]
- **AWS Phase 6 (Notification & Alerts):** 
  - Slack Webhook Integration: Configured Alertmanager routes and receivers to dispatch critical firing alerts and recovery messages directly to a dedicated Slack channel `#alerts-channel`.
  - Implemented a targeted `ServiceMonitor` custom resource (`monitoring-stack-grafana-custom`) to handle Prometheus metrics collection cleanly, bypassing sub-path routing conflicts (`/grafana/`).
  - Upgraded and synchronized the monitoring infrastructure using `kube-prometheus-stack` Helm chart version `58.2.2` managed declaratively through Argo CD.
  - Adjusted Grafana `root_url` and `serve_from_sub_path` parameters to support clean ingress sub-path routing under `/grafana/`
  - Fixed connection-refused errors on Prometheus target scraping caused by automatic sub-path prefixing on the `/metrics` endpoint.
  - Suppressed `KubeSchedulerDown` and `KubeControllerManagerDown` rules inside `defaultRules.disabled` to account for AWS EKS managed control plane architecture where master node components run externally.

[2026-11-16] 
- **Documentation update:** 
  - Add `README.md` for /terraform/aws/phase-1-foundation/
  - Update root `README.md` initilization phase and add hyperlink for ease-of-use.

[2026-11-129 
- **Documentation update:** 
  - Fix the proceudres on `README.md` of /terraform/aws/phase-1-foundation/
  - Add `README.md` for /terraform/aws/phase-2-security/ and /terraform/aws/phase-3-workload/
  - Update root `README.md` initilization phase and add hyperlink for ease-of-use.
 