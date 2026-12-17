# Project 14: Zero-Trust AKS GitOps Continuous Delivery with ArgoCD

![Azure](https://img.shields.io/badge/azure-%230072C6.svg?style=for-the-badge&logo=microsoftazure&logoColor=white) ![Terraform](https://img.shields.io/badge/terraform-%235835CC.svg?style=for-the-badge&logo=terraform&logoColor=white) ![ArgoCD](https://img.shields.io/badge/ArgoCD-GitOps-EF7B4D?style=for-the-badge&logo=argo&logoColor=white) ![Kubernetes](https://img.shields.io/badge/kubernetes-%23326ce5.svg?style=for-the-badge&logo=kubernetes&logoColor=white) ![Helm](https://img.shields.io/badge/Helm-3.0-0F1689?style=for-the-badge&logo=helm&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white)

> This project transitions the **Zero-Trust AKS Web Application** (from Project 13) from imperative/Terraform-pushed Kubernetes manifests to a fully declarative **GitOps Continuous Delivery model powered by ArgoCD**. Bootstrapped via Terraform + Helm (`argo-cd` chart `7.7.10`) with **zero public exposure (`ClusterIP` only)**, ArgoCD continuously reconciles `Project-14-AKS-GitOps-ArgoCD-ZeroTrust/k8s-manifests/base` from GitHub with `automated.prune: true` and `selfHeal: true`. A dedicated CI pipeline (`ci_app_gitops_P14.yml`) builds new container versions (`v2.0.0`) inside the private Azure Container Registry (`acrspokecomputeghww9`) and automatically commits the updated image tag back to Git, triggering a zero-downtime `RollingUpdate` (`maxUnavailable: 0`, `maxSurge: 1`).

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Cloud & GitOps Architecture](#cloud--gitops-architecture)
3. [Tech Stack & Azure Services](#tech-stack--azure-services)
4. [Infrastructure as Code (IaC), Manifests & Scripts](#infrastructure-as-code-iac-manifests--scripts)
5. [CI/CD & GitOps Pipelines](#cicd--gitops-pipelines)
6. [Zero-Trust Controls & Continuous Reconciliation](#zero-trust-controls--continuous-reconciliation)
7. [Verification & End-to-End GitOps Validation Evidence](#verification--end-to-end-gitops-validation-evidence)
8. [Cost Optimization (FinOps)](#cost-optimization-finops)

---

## Project Overview

### Business Context

Managing application workloads directly from infrastructure Terraform state (`kubectl_manifest`) couples infrastructure lifecycle with rapid application releases and prevents automatic drift remediation inside the cluster. By introducing **ArgoCD** as the single source of truth reconciler inside `aks-spoke-compute-ghww9`, the platform decouples **Infra-as-Code (Terraform)** from **App-as-Code (GitOps)**, enforces least-privilege deployment boundaries via `AppProject`, and provides instant automated rollback/self-healing whenever cluster state diverges from Git.

### Key Features

* **Zero-Trust ArgoCD Control Plane (`ClusterIP` Only):** Installed via the official Helm chart (`argo-cd` `7.7.10`) in namespace `argocd` with `server.service.type: ClusterIP` and `server.insecure: true` (accessed exclusively via encrypted `kubectl port-forward` using `bash/connect-argocd.sh`).
* **Least-Privilege GitOps Boundaries (`AppProject` & `Application`):** Restricts ArgoCD (`zero-trust-project`) strictly to the `azure-cloud-portfolio` repository and `default` namespace, deploying `zero-trust-web-gitops` with `prune: true` and `selfHeal: true`.
* **Automated Private ACR CI-to-GitOps Loop:** `ci_app_gitops_P14.yml` dynamically opens the private ACR firewall, builds `zero-trust-web:v2.0.0` via `az acr build`, guarantees firewall lockdown with `if: always()`, and commits the new image tag directly into `k8s-manifests/base/deployment.yaml`.
* **Zero-Downtime Rolling Updates & Probes:** `deployment.yaml` enforces `maxUnavailable: 0`, `maxSurge: 1`, `imagePullPolicy: Always`, `livenessProbe`, and `readinessProbe` against `/healthz`, seamlessly maintaining service availability behind the Hub Application Gateway WAF v2 (`172.130.184.12`).
* **Clean Migration from Project 13:** Documents explicit removal of legacy Terraform-managed Kubernetes objects (`zero-trust-web-deployment`, `zero-trust-web-ilb`, `allow-only-agw-and-internal`) before handing ownership over to ArgoCD.

---

## Cloud & GitOps Architecture

Below is the architecture diagram illustrating the complete environment integrating the Hub Application Gateway WAF v2 (`agw-hub-zerotrust`), AKS Spoke-Compute cluster (`aks-spoke-compute-ghww9`), ArgoCD control plane (`argocd` namespace), GitHub CI/CD pipelines, and private Azure Container Registry (`acrspokecomputeghww9`).

### Architecture Diagram (SVG)

![Azure Cloud Architecture](./diagrams/All-Resources-Diagram.svg)

### End-to-End GitOps Flow

1. **Migration & Bootstrap (`tf_infra_deploy_p14_argo.yml`):**
   * Start `agw-hub-zerotrust` (`01-agw-hub-zerotrust-start.png`) and verify the existing `v1.0.0` application (`02-web-app-before.png`).
   * Remove legacy Project 13 Kubernetes objects (`Deployment`, `Service`, `NetworkPolicy`) so ArgoCD owns them cleanly without conflicts.
   * Bootstrap ArgoCD (`helm_release.argocd`), `AppProject` (`zero-trust-project`), and `Application` (`zero-trust-web-gitops`) via Terraform.
2. **Code Change & Continuous Integration (`ci_app_gitops_P14.yml`):**
   * Update `Project-13-AKS-AGW-ZeroTrust-App/src/templates/index.html` from the blue Project 13 banner to the emerald green **Project 14 - Zero Trust AKS & Application Gateway (v2.0 - GitOps ArgoCD)** banner and push to `main`.
   * Run `ci_app_gitops_P14.yml` with `image_tag = v2.0.0` to build the image in `acrspokecomputeghww9`, close the ACR firewall (`if: always()`), and auto-commit the tag bump in `k8s-manifests/base/deployment.yaml`.
3. **Continuous Delivery & Self-Healing (ArgoCD):**
   * ArgoCD detects the new commit in `main`, transitions `zero-trust-web-gitops` from `Synced/Healthy` $\rightarrow$ `Progressing/Synced` $\rightarrow$ `Healthy/Synced`, and rolls out the new `v2.0.0` pods with zero downtime.

---

## Tech Stack & Azure Services

| Category | Service / Technology | Purpose |
| :--- | :--- | :--- |
| **GitOps Controller** | ArgoCD (Helm chart `7.7.10`) | Continuously reconciles Kubernetes manifests from Git (`prune: true`, `selfHeal: true`) |
| **Kubernetes Platform** | Azure Kubernetes Service (`aks-spoke-compute-ghww9`) | Hosts `argocd` control plane and `zero-trust-web` workloads with Workload Identity & Key Vault CSI |
| **Ingress & WAF** | Azure Application Gateway `WAF_v2` (`agw-hub-zerotrust`) | Routes external traffic (`172.130.184.12`) to AKS Internal LB (`10.3.1.250`) |
| **Container Registry** | Private ACR (`acrspokecomputeghww9`) | Stores immutable `zero-trust-web:v1.0.0` and `v2.0.0` images with automated firewall toggling |
| **IaC & Templating** | Terraform (`>= 1.10.0`), `hashicorp/helm` (`~> 3.0.0`), `alekc/kubectl` (`~> 2.1.0`) | Bootstraps ArgoCD via Helm and applies `AppProject` + `Application` CRDs via `kubelogin` |
| **CI/CD Pipelines** | GitHub Actions (`tf_infra_deploy_p14_argo.yml` & `ci_app_gitops_P14.yml`) | Separates infra bootstrap (with Checkov) from app CI image builds & manifest bumps |

---

## Infrastructure as Code (IaC), Manifests & Scripts

### Directory Structure

```text
Project-14-AKS-GitOps-ArgoCD-ZeroTrust/
├── bash/
│   └── connect-argocd.sh                          # Retrieves argocd-initial-admin-secret & opens localhost:8080 port-forward
├── diagrams/
│   └── All-Resources-Diagram.svg                  # Full Azure Hub-Spoke, AKS, ACR & GitOps architecture diagram
├── k8s-manifests/
│   └── base/
│       ├── deployment.yaml                        # Zero Trust Web App Deployment (2 replicas, RollingUpdate, probes, CSI mount)
│       ├── network-policy.yaml                    # Calico NetworkPolicy restricting ingress on TCP port 80
│       └── service.yaml                           # Internal LoadBalancer Service (10.3.1.250 in subnet-web)
├── photos/                                        # Migration, CI/CD, Git Push, ArgoCD UI & FinOps screenshots (01–16)
└── terraform/
    ├── main.tf                                    # helm_release.argocd, AppProject (zero-trust-project) & Application (zero-trust-web-gitops)
    ├── outputs.tf                                 # Exports argocd_namespace, argocd_application_name & port-forward command
    ├── providers.tf                               # azurerm (~> 5.11.0), helm (~> 3.0.0) & kubectl (~> 2.1.0) with kubelogin
    └── variables.tf                               # Variables & validation (swedencentral, chart 7.7.10, repo URL, manifests path)
```

### Key Components

* **Remote State (`providers.tf`):** Stored in `aks-gitops-argocd.tfstate` inside `sttfstatewojtech2026` (`container = "tfstate"`) via OIDC authentication.
* **ArgoCD Helm Release (`main.tf`):** Deploys `argo-cd` (`7.7.10`) with resource bounds on `controller` (`100m` CPU / `256Mi` RAM req, `500m` / `512Mi` limit) and `repoServer` (`50m` / `128Mi` req, `250m` / `256Mi` limit).
* **Declarative Manifests (`k8s-manifests/base/`):** All managed objects are labeled `managed-by: argocd`, maintaining identical Zero-Trust controls (`allowPrivilegeEscalation: false`, read-only `/mnt/secrets-store` CSI volume, Calico `NetworkPolicy`, Internal LB `10.3.1.250`).
* **Secure Local Access (`bash/connect-argocd.sh`):** Extracts the initial admin password from `argocd-initial-admin-secret` and forwards `svc/argocd-server` to `http://localhost:8080`.

---

## CI/CD & GitOps Pipelines

Project 14 implements **two decoupled GitHub Actions workflows**:

### 1. Infrastructure Bootstrap (`tf_infra_deploy_p14_argo.yml`)

* **Job 1 (`plan`):** Runs **Checkov** (`bridgecrewio/checkov-action@v12`, `soft_fail: false` with **zero `skip_check` suppressions**), authenticates via OIDC, installs `kubelogin`, generates `tfplan`, publishes summary, and uploads artifact.
* **Job 2 (`execute`):** Requires manual approval in the `production` environment, installs `kubelogin`, and applies `tfplan` into `aks-gitops-argocd.tfstate`.

![GitHub Actions Project-14 Bootstrap Workflow](./photos/06-workflow.png)

### 2. Application CI & GitOps Manifest Updater (`ci_app_gitops_P14.yml`)

* Triggered via `workflow_dispatch` with input `image_tag` (default `v2.0.0`).
* Temporarily opens `acrspokecomputeghww9`, builds and pushes `zero-trust-web:<image_tag>` from `Project-13-AKS-AGW-ZeroTrust-App/src`, and **always** locks the ACR firewall back down (`if: always() && env.ACR_NAME != ''`).
* Uses `sed` to update the `image:` line inside `Project-14-AKS-GitOps-ArgoCD-ZeroTrust/k8s-manifests/base/deployment.yaml` and pushes a bot commit (`chore(gitops): bump zero-trust-web to v2.0.0`) directly to `main`.

![GitHub Actions Project-14 App CI Workflow](./photos/11-app-CI-workflow.png)

---

## Zero-Trust Controls & Continuous Reconciliation

| Control Domain | Implementation | Security Benefit |
| :--- | :--- | :--- |
| **Control Plane Exposure** | `server.service.type: ClusterIP` | Zero public endpoint for ArgoCD UI; accessible only via authenticated `kubectl port-forward` |
| **Checkov IaC Compliance** | `soft_fail: false` (0 suppressions) | Clean security scan across Terraform + Helm bootstrap configuration |
| **ACR Firewall Hygiene** | `if: always()` lockdown step | Ensures `acrspokecomputeghww9` returns to `public-network-enabled: false` even if `az acr build` fails |
| **GitOps Guardrails** | `AppProject: zero-trust-project` | Limits source repo and target namespace/cluster resources following least privilege |
| **Drift Remediation** | `prune: true`, `selfHeal: true` | Automatically reverts unauthorized manual `kubectl` changes and removes orphaned resources |

---

## Verification & End-to-End GitOps Validation Evidence

All 16 screenshots documenting the full lifecycle—from starting App Gateway and migrating Project 13 workloads, through ArgoCD bootstrap, `v2.0.0` CI build, live reconciliation, and FinOps shutdown—are stored in `/photos`:

* **Pre-Migration Start & Baseline Check:**

Starting Hub Application Gateway (`az network application-gateway start -g rg-network-hub -n agw-hub-zerotrust`): ![Start Application Gateway](./photos/01-agw-hub-zerotrust-start.png)

Baseline Live Application (`v1.0.0` Blue Banner served by pod `zero-trust-web-deployment-68db75f95c-zkmlh`): ![Web App Before GitOps](./photos/02-web-app-before.png)

* **Removing Legacy Terraform-Managed Kubernetes Resources:**

Deleting `zero-trust-web-deployment`: ![Delete Deployment](./photos/03-kubectl-zero-trust-web-deployment-deployment-app-deletion.png)

Deleting `zero-trust-web-ilb` service: ![Delete Service](./photos/04-kubectl-zero-trust-web-ilb-service-namespace-deletion.png)

Deleting `allow-only-agw-and-internal` network policy: ![Delete NetworkPolicy](./photos/05-kubectl-allow-only-agw-and-internal-network-policy-namespace-deletion.png)

* **ArgoCD Bootstrap via Terraform & Remote State:**

GitHub Actions Apply Run (`tf_infra_deploy_p14_argo.yml` — `helm_release.argocd` plan & apply): ![ArgoCD Bootstrap Workflow](./photos/06-workflow.png)

Remote Terraform State Container (`aks-gitops-argocd.tfstate` alongside all 13 deployed state files): ![Remote Terraform State](./photos/07-tfstate.png)

* **Application Code Update (`v1.0.0` $\rightarrow$ `v2.0.0`) & CI Pipeline:**

`index.html` before edit (Project 13 blue banner): ![Index HTML Before](./photos/08-web-app-code-before-edition.png)

`index.html` after edit (Project 14 emerald green `v2.0 - GitOps ArgoCD` banner): ![Index HTML After](./photos/09-web-app-code-after-edition.png)

Git commit & push to `main` (`Edit index.html for Project-14`): ![Git Push](./photos/10-git-push.png)

GitHub Actions App CI Run (`ci_app_gitops_P14.yml` — `build-and-update-gitops` succeeded in `1m 9s`): ![App CI Workflow](./photos/11-app-CI-workflow.png)

* **ArgoCD UI Reconciliation & Post-Update Verification:**

ArgoCD UI initial synced state (`zero-trust-web-gitops` — `Healthy` & `Synced`): ![ArgoCD Initial State](./photos/12-argo.png)

ArgoCD UI during rolling update (`Progressing` & `Synced`): ![ArgoCD Progressing](./photos/13-argo-refresh.png)

ArgoCD UI after rollout completion (`Healthy` & `Synced`): ![ArgoCD Healthy After Sync](./photos/14-argo-after-refresh.png)

Live Web Application after GitOps rollout (Emerald green **Project 14 - Zero Trust AKS & Application Gateway (v2.0 - GitOps ArgoCD)** banner served by pod `zero-trust-web-deployment-5c895bf766-9vvgg`, masked Key Vault secret intact): ![Web App After GitOps](./photos/15-web-app-after.png)

* **Post-Validation Cost Shutdown (FinOps):**

Stopping Hub Application Gateway (`az network application-gateway stop -g rg-network-hub -n agw-hub-zerotrust`): ![Stop Application Gateway FinOps](./photos/16-agw-hub-zerotrust-stop.png)

---

## Cost Optimization (FinOps)

* **On-Demand Application Gateway Start/Stop:** `agw-hub-zerotrust` is started only during validation (`01-agw-hub-zerotrust-start.png`) and stopped immediately after verifying the `v2.0.0` GitOps rollout (`16-agw-hub-zerotrust-stop.png`).
* **Resource-Bounded ArgoCD Footprint:** Helm values cap `controller` (`500m` CPU / `512Mi` RAM) and `repoServer` (`250m` CPU / `256Mi` RAM) so the GitOps control plane runs comfortably on the existing single/dual `Standard_B2s_v2` AKS node pool from Project 11.
* **Zero Extra Load Balancer Costs:** By exposing ArgoCD exclusively as `ClusterIP` (`connect-argocd.sh`), no extra Azure Load Balancer or Public IP charges are incurred.