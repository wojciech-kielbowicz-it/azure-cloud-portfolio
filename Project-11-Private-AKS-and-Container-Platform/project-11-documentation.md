# Project 11: Private Azure Kubernetes Service (AKS) & Zero-Trust Container Platform

![Azure](https://img.shields.io/badge/azure-%230072C6.svg?style=for-the-badge&logo=microsoftazure&logoColor=white) ![Terraform](https://img.shields.io/badge/terraform-%235835CC.svg?style=for-the-badge&logo=terraform&logoColor=white) ![Kubernetes](https://img.shields.io/badge/kubernetes-%23326ce5.svg?style=for-the-badge&logo=kubernetes&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white) ![Zero Trust](https://img.shields.io/badge/Security-Entra_RBAC_%26_Private_ACR-107C10?style=for-the-badge)

> This project provisions an enterprise-grade, passwordless **Azure Kubernetes Service (AKS) and Private Azure Container Registry (ACR) platform** inside the Compute Spoke (`vnet-spoke-compute`, `10.3.0.0/16` from Project 03). Designed around Zero-Trust identity and network isolation principles, the platform completely disables local Kubernetes accounts (`local_account_disabled = true`), enforces **Microsoft Entra ID RBAC** and **OIDC Workload Identity**, isolates container registry traffic over **Private Link (`privatelink.azurecr.io`)** with public access disabled, and grants passwordless image pull permissions (`AcrPull`) to the AKS Kubelet Managed Identity.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Cloud Architecture](#cloud-architecture)
3. [Tech Stack & Azure Services](#tech-stack--azure-services)
4. [Infrastructure as Code (IaC)](#infrastructure-as-code-iac)
5. [CI/CD Pipelines](#cicd-pipelines)
6. [Zero-Trust Identity, Network & Container Security](#zero-trust-identity-network--container-security)
7. [Verification & Cluster Validation Evidence](#verification--cluster-validation-evidence)
8. [Cost Optimization (FinOps)](#cost-optimization-finops)

---

## Project Overview

### Business Context

Modern cloud-native workloads require strict separation between control-plane authentication, container artifact storage, and pod-level network segmentation. Exposing container registries to the public internet or relying on static admin credentials (`admin_enabled = true`) or local Kubernetes certificates creates severe supply-chain and lateral-movement risks. This project establishes a hardened container platform within the Hub-and-Spoke Landing Zone, enabling private image distribution across all spokes and on-premises networks while centralizing telemetry in Log Analytics (`Project 05`).

### Key Features

* **Private Azure Container Registry (`acrspokecomputeghww9`):** Deployed with `Premium` SKU, zone redundancy enabled, local admin user disabled (`admin_enabled = false`), and public network access disabled (`public_network_access_enabled = false`).
* **Private Link & Multi-VNet Private DNS (`privatelink.azurecr.io`):** Exposes ACR exclusively through Private Endpoint `pe-acr-spoke-compute` in `subnet-db` (`10.3.3.0/24`), resolving both the registry endpoint (`10.3.3.5`) and regional data endpoint (`10.3.3.4`) across `vnet-hub`, `vnet-spoke-compute`, `vnet-spoke-ai-data`, and `vnet-onpremises`.
* **Passwordless AKS Cluster (`aks-spoke-compute-ghww9`, Kubernetes `1.36.5`):** Deployed into `subnet-api` (`10.3.2.0/24`) with local accounts disabled (`local_account_disabled = true`), native **Entra ID RBAC**, **OIDC Issuer**, and **Workload Identity** enabled for secretless pod authentication.
* **Azure CNI Overlay & Calico Network Policies:** Configures scalable overlay pod networking (`192.168.0.0/16`) and service CIDR (`172.16.0.0/16`) with Calico micro-segmentation, Azure Policy add-on (`azure_policy_enabled = true`), Key Vault Secrets Store CSI Driver with automatic rotation, and Container Insights (`oms_agent`).
* **Passwordless `AcrPull` & Break-Glass Cluster Admin RBAC:** Binds `AcrPull` directly to the AKS Kubelet Managed Identity (`aks-spoke-compute-ghww9-agentpool`) and assigns `Azure Kubernetes Service RBAC Cluster Admin` to the deployment/break-glass identity.

---

## Cloud Architecture

Below is the complete multi-project architecture diagram illustrating the Compute Spoke (`vnet-spoke-compute`), AKS cluster (`aks-spoke-compute-ghww9`) in `subnet-api`, Private ACR (`acrspokecomputeghww9`) bound via Private Endpoint (`pe-acr-spoke-compute`) in `subnet-db`, centralized `privatelink.azurecr.io` DNS links across Hub, Spokes, and On-Premises, and telemetry integration with Log Analytics.

### Architecture Diagram (SVG)

![Azure Cloud Architecture](./diagrams/All-Resources-Diagram.svg)

### Private Container Pull & Identity Flow

1. **Entra ID & OIDC Authentication:**
   * Cluster administrators authenticate via `az aks get-credentials` using Entra ID tokens (`Azure Kubernetes Service RBAC Cluster Admin`), with local `kubeconfig` certificates disabled at the API layer.
   * Pods authenticate to Azure services (Key Vault, Storage, SQL) using projected OIDC service account tokens via **Azure Workload Identity** without stored secrets.
2. **Private DNS & Private Link Image Pull:**
   * When a pod schedules on `aks-systempool`, the Kubelet resolves `acrspokecomputeghww9.azurecr.io` (`10.3.3.5`) and `acrspokecomputeghww9.swedencentral.data.azurecr.io` (`10.3.3.4`) through the Hub `privatelink.azurecr.io` Private DNS Zone.
   * The Kubelet authenticates using its User-Assigned Managed Identity (`aks-spoke-compute-ghww9-agentpool`), authorized via the `AcrPull` RBAC assignment, pulling images entirely over the private VNet backbone (`subnet-api` $\rightarrow$ `subnet-db`).

---

## Tech Stack & Azure Services

| Category | Service / Technology | Purpose |
| :--- | :--- | :--- |
| **Container Orchestration** | Azure Kubernetes Service (`AKS v1.36.5`) | Managed Kubernetes cluster (`Free` tier) with `Azure CNI Overlay` & `Calico` Network Policy |
| **Container Registry** | Azure Container Registry (`Premium`) | Zone-redundant private registry with `admin_enabled = false` & public access disabled |
| **Private Networking** | Azure Private Endpoint & Private DNS Zone | `pe-acr-spoke-compute` in `subnet-db` + `privatelink.azurecr.io` linked to 4 VNets |
| **Identity & Access** | Microsoft Entra ID RBAC & Workload Identity | Passwordless cluster RBAC (`local_account_disabled = true`), OIDC issuer & `AcrPull` MI |
| **Governance & Secrets** | Azure Policy for AKS & CSI Secrets Driver | Enforces cluster governance policies & mounts Key Vault secrets with auto-rotation |
| **Observability** | Container Insights (`oms_agent`) | Streams node/pod metrics and container logs to the Hub Log Analytics Workspace (`Project 05`) |
| **IaC & CI/CD** | Terraform (`>= 1.10.0`) & GitHub Actions (OIDC) | Multi-project deployment (`private-aks-container-platform.tfstate`) with Checkov scanning |

---

## Infrastructure as Code (IaC)

The Terraform configuration is located in `Project-11-Private-AKS-and-Container-Platform/terraform/`. Remote state is persisted in `private-aks-container-platform.tfstate` inside `sttfstatewojtech2026` (`container = "tfstate"`) using Entra ID OIDC authentication (`use_azuread_auth = true`, `use_oidc = true`).

### Directory Structure

```text
Project-11-Private-AKS-and-Container-Platform/
├── diagrams/
│   └── All-Resources-Diagram.svg               # End-to-end AKS, Private ACR, Private Link & Hub-Spoke diagram
├── photos/                                        # CI/CD, ACR Private Link, RBAC, AKS Security & kubectl screenshots (01–15)
└── terraform/
    ├── main.tf                                    # Private DNS Zone, ACR + Private Endpoint, AKS cluster & RBAC assignments
    ├── providers.tf                               # Terraform, azurerm (~> 5.11.0) & random (~> 3.6.0) with OIDC backend
    └── variables.tf                               # Input variables & validations (swedencentral, Premium ACR, Standard_B2s_v2)
```

### Key Terraform Resources (`main.tf`)

* **Cross-Project Data Sources:** References existing VNets and subnets from **Project 01** (`vnet-onpremises`), **Project 03** (`vnet-hub`, `vnet-spoke-ai-data`, `vnet-spoke-compute`, `subnet-api`, `subnet-db`), and the Log Analytics Workspace from **Project 05** (`Microsoft.OperationalInsights/workspaces`).
* `azurerm_private_dns_zone.dns_acr` & 4 `azurerm_private_dns_zone_virtual_network_link`: Creates `privatelink.azurecr.io` in `rg-network-hub` and links it to Hub, Compute Spoke, AI Spoke, and On-Premises VNets.
* `azurerm_container_registry.acr_compute` & `azurerm_private_endpoint.pe_acr`: Provisions `acrspokecomputeghww9` (`Premium`, `admin_enabled = false`, `public_network_access_enabled = false`, `zone_redundancy_enabled = true`) bound to Private Endpoint `pe-acr-spoke-compute` in `subnet-db`.
* `azurerm_user_assigned_identity.id_aks` & `azurerm_role_assignment.aks_network_contributor`: Creates `id-aks-spoke-compute` with `Network Contributor` scoped to `vnet-spoke-compute`.
* `azurerm_kubernetes_cluster.aks_compute`: Provisions `aks-spoke-compute-ghww9` (`Free` SKU tier, `local_account_disabled = true`, `oidc_issuer_enabled = true`, `workload_identity_enabled = true`, `azure_policy_enabled = true`, `Azure CNI Overlay` + `Calico`, Key Vault CSI Secrets Provider with auto-rotation, and `oms_agent`).
* `azurerm_role_assignment.aks_kubelet_acrpull` & `aks_cluster_admin`: Grants `AcrPull` to the AKS Kubelet Managed Identity on ACR and `Azure Kubernetes Service RBAC Cluster Admin` to the deployment principal.

---

## CI/CD Pipelines

Infrastructure deployment is automated via the multi-project GitHub Actions workflow (`.github/workflows/tf_infra_deploy.yml`), which at this stage of the portfolio contained selectable configurations for **ten projects**:

 1. `Project-01-AD-DC-Simulation-Entra-Cloud-Sync-Polcies`
 2. `Project-03-Hub-and-Spoke`
 3. `Project-04-Private-DNS-Key-Vault`
 4. `Project-05-Monitoring-Sentinel`
 5. `Project-06-Private-Data-Platform`
 6. `Project-07-AI-RAG-Foundation`
 7. `Project-08-Secure-Compute-App-Platform`
 8. `Project-09-Copilot-Studio-Enterprise-Agent`
 9. `Project-10-Hybrid-OnPrem-Integration`
10. `Project-11-Private-AKS-and-Container-Platform`

![GitHub Actions Workflow Apply](./photos/01-workflow_6.png)

### Pipeline Stages & Checkov Governance

1. **Job 1: Checkov Scan & Terraform Plan (`plan`)**
   * Runs **Checkov** (`bridgecrewio/checkov-action@v12`) against `Project-11-Private-AKS-and-Container-Platform/terraform` (`soft_fail: false`).
   * *Documented Lab/FinOps Checkov Suppressions (`skip_check`):* `CKV_AZURE_6`, `CKV_AZURE_115`, `CKV_AZURE_116`, `CKV_AZURE_117`, `CKV_AZURE_141`, `CKV_AZURE_163`, `CKV_AZURE_164`, `CKV_AZURE_165`, `CKV_AZURE_166`, `CKV_AZURE_167`, `CKV_AZURE_168`, `CKV_AZURE_170`, `CKV_AZURE_171`, `CKV_AZURE_226`, `CKV_AZURE_227`, `CKV_AZURE_232`, `CKV_AZURE_237`, `CKV2_AZURE_31` — applied intentionally for lab/FinOps architecture choices (using `Free` AKS SKU tier instead of paid Uptime SLA, keeping API server accessible for direct Entra-authenticated `kubectl` management without provisioning a separate jumpbox/bastion, using platform-managed disk encryption and single-zone `Standard_B2s_v2` system nodes, and omitting ACR geo-replication/content-trust/quarantine policies in a single-region Sweden Central lab).
   * Authenticates via **OIDC**, generates `tfplan`, publishes the plan summary, and uploads the artifact.
2. **Job 2: Approve & Execute (`execute`)**
   * Requires manual approval in the `production` environment before deploying resources and updating `private-aks-container-platform.tfstate`.

---

## Zero-Trust Identity, Network & Container Security

| Security Layer | Control / Configuration | Implementation Details |
| :--- | :--- | :--- |
| **Control Plane Auth** | `local_account_disabled = true` & Entra RBAC | Blocks static X.509 client certificates; all `kubectl` access requires Entra ID authentication & RBAC roles |
| **Pod Identity** | OIDC Issuer & Workload Identity | Enables pods to exchange projected service account tokens for Entra ID tokens without static secrets |
| **Registry Isolation** | `public_network_access_enabled = false` | Blocks all public internet access to `acrspokecomputeghww9.azurecr.io`; traffic traverses `pe-acr-spoke-compute` |
| **Registry Auth** | `admin_enabled = false` & `AcrPull` MI | Eliminates shared registry admin passwords; Kubelet pulls images via Managed Identity RBAC |
| **Cluster Network** | `Azure CNI Overlay` + `Calico` Policy | Isolates pod CIDR (`192.168.0.0/16`) from VNet address exhaustion and enforces L3/L4 pod network policies |

---

## Verification & Cluster Validation Evidence

All 15 verification screenshots documenting CI/CD execution, Private ACR configuration, Private DNS records, AKS security/networking settings, RBAC assignments, and live `kubectl` cluster validation are archived in `/photos`:

* **CI/CD Deployment & Remote State:**

GitHub Actions Apply Run (`Project-11-Private-AKS-and-Container-Platform/terraform`): ![Workflow Apply Run](./photos/01-workflow_6.png)

Remote Terraform State Container (`private-aks-container-platform.tfstate` alongside all 10 project states): ![Remote Terraform State](./photos/02-tfstate_6.png)

* **Private Azure Container Registry (`acrspokecomputeghww9`) & Private Link:**

Container Registries Blade (`acrspokecomputeghww9` in `rg-spoke-compute`, `Sweden Central`): ![Container Registries List](./photos/03-container-registry.png)

ACR Properties (`Premium` SKU, `acrspokecomputeghww9.azurecr.io`): ![ACR Properties](./photos/04-acrspokecompute-prop.png)

ACR Public Network Access (`Disabled`, Trusted Microsoft Services Allowed): ![ACR Public Networking Disabled](./photos/05-acrspokecompute-networking.png)

ACR Private Endpoint Connection (`pe-acr-spoke-compute` Approved + Dedicated Regional Data Endpoint): ![ACR Private Endpoint Connection](./photos/06-acrspokecompute-priv-endpoint.png)

Private Endpoint Properties (`pe-acr-spoke-compute` in `vnet-spoke-compute/subnet-db`): ![Private Endpoint Properties](./photos/07-pe-acr-spoke-compute-prop.png)

ACR Managed Identities Overview (`aks-spoke-compute-ghww9-agentpool`, `id-aks-spoke-compute`, `azurekeyvaultsecretsprovider`, `azurepolicy`, `omsagent`): ![ACR RBAC Managed Identities](./photos/08-acrspokecompute-rbac.png)

Passwordless `AcrPull` Role Assignment for AKS Kubelet Identity (`aks-spoke-compute-ghww9-agentpool`): ![ACR Pull RBAC Assignment](./photos/09-acr-pull.png)

Hub Private DNS Zone (`privatelink.azurecr.io` A Records: `10.3.3.5` for Registry & `10.3.3.4` for Sweden Central Data Endpoint): ![Private DNS Zone ACR Records](./photos/10-privatelink-azurecr-io-records.png)

* **Azure Kubernetes Service (`aks-spoke-compute-ghww9`), RBAC & Live `kubectl` Validation:**

AKS Networking Profile (`Azure CNI Overlay`, Pod CIDR `192.168.0.0/16`, Service CIDR `172.16.0.0/16`, `Calico` Network Policy): ![AKS Networking Configuration](./photos/11-aks-spoke-compute-networking.png)

AKS Properties (Kubernetes `1.36.5`, `Base` SKU, `Free` Pricing Tier, `1 node pool`): ![AKS Properties](./photos/12-aks-spoke-compute-prop.png)

AKS Security Configuration (OIDC Issuer Enabled, Workload Identity Enabled, Entra ID Authentication with Azure RBAC): ![AKS Security Configuration](./photos/13-aks-spoke-compute-sec-conf.png)

Azure RBAC Assignment (`Azure Kubernetes Service RBAC Cluster Admin` granted to `bg_adm_01`): ![RBAC Cluster Admin Assignment](./photos/14-rbac-cluster-admin-for-bg-adm.png)

Terminal Validation (`az aks get-credentials`, `kubectl get nodes -o wide` showing `aks-systempool` `Ready` on `10.3.2.4` / Ubuntu 24.04.5 LTS, and `kubectl get pods -n kube-system` showing all system, CSI, Azure Policy, Workload Identity, and OMS pods `Running`): ![Kubernetes Cluster Terminal Validation](./photos/15-k8s-validation-terminal.png)

---

## Cost Optimization (FinOps)

* **Free AKS Control Plane Tier (`sku_tier = "Free"`):** Avoids the \~\$73/month Uptime SLA control-plane surcharge while preserving full enterprise API features (Entra ID RBAC, OIDC Workload Identity, Calico Network Policies, and Container Insights).
* **Right-Sized Autoscaling System Node Pool (`Standard_B2s_v2`, `min_count = 1`, `max_count = 2`):** Uses cost-efficient burstable `Standard_B2s_v2` VMs with `64 GB` Managed OS disks and cluster autoscaling starting at a single node (`1` node during baseline operation), keeping compute spend minimal while retaining elasticity up to 2 nodes (`max_pods = 50`).
* **Azure CNI Overlay IP Conservation:** Decouples pod IP addressing (`192.168.0.0/16`) from the VNet subnet (`subnet-api`), preventing subnet exhaustion and eliminating the need to allocate oversized VNet address blocks.