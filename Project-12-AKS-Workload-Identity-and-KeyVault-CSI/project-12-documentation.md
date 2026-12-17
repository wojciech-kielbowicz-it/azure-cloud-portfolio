# Project 12: Zero-Trust AKS Workload Identity & Key Vault CSI Secrets Store

![Azure](https://img.shields.io/badge/azure-%230072C6.svg?style=for-the-badge&logo=microsoftazure&logoColor=white) ![Terraform](https://img.shields.io/badge/terraform-%235835CC.svg?style=for-the-badge&logo=terraform&logoColor=white) ![Kubernetes](https://img.shields.io/badge/kubernetes-%23326ce5.svg?style=for-the-badge&logo=kubernetes&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white) ![Zero Trust](https://img.shields.io/badge/Security-OIDC_Workload_Identity_%26_CSI-107C10?style=for-the-badge)

> This project implements a **Zero-Trust, secretless application identity and secret-injection architecture** on top of the Azure Kubernetes Service (AKS) platform built in Project 11 (`aks-spoke-compute-ghww9`). Instead of storing static Azure credentials, Service Principal secrets, or plaintext Kubernetes `Secret` objects inside the cluster, workloads exchange projected **OIDC ServiceAccount tokens** via **Azure Workload Identity** and mount secrets directly into memory-backed volumes using the **Azure Key Vault Provider for Secrets Store CSI Driver** over a dedicated **Private Endpoint (`privatelink.vaultcore.azure.net`)**.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Cloud Architecture](#cloud-architecture)
3. [Tech Stack & Azure Services](#tech-stack--azure-services)
4. [Infrastructure as Code (IaC) & Kubernetes Manifests](#infrastructure-as-code-iac--kubernetes-manifests)
5. [CI/CD Pipelines](#cicd-pipelines)
6. [Zero-Trust Identity & Secret Lifecycle](#zero-trust-identity--secret-lifecycle)
7. [Verification & End-to-End Validation Evidence](#verification--end-to-end-validation-evidence)
8. [Cost Optimization (FinOps)](#cost-optimization-finops)

---

## Project Overview

### Business Context

Traditional Kubernetes deployments often rely on long-lived Service Principal credentials stored in base64-encoded Kubernetes `Secret` manifests or CI/CD environment variables to authenticate to cloud vaults. If a pod or etcd backup is compromised, attackers gain persistent access to sensitive database connection strings and API keys. This project eliminates static credentials at every layer: pods authenticate to Microsoft Entra ID using short-lived, cryptographically signed OIDC tokens bound to a Kubernetes `ServiceAccount` (`sa-zero-trust-app`), while secrets (`DatabaseConnectionString`) are fetched dynamically from a private Azure Key Vault (`kvspokecomputek4izr6`) and mounted as read-only files in `/mnt/secrets-store`.

### Key Features

* **RBAC-Authorized Compute Key Vault (`kvspokecomputek4izr6`):** Deployed in `rg-spoke-compute` (`Standard` SKU) with Azure RBAC authorization (`rbac_authorization_enabled = true`) and Soft Delete (`7` days).
* **Private Link Integration (`pe-kv-spoke-compute`):** Exposes the Key Vault privately inside `subnet-db` (`10.3.3.0/24`) and registers DNS records in the Hub Private DNS Zone (`privatelink.vaultcore.azure.net` from Project 04), followed by disabling public network access (`Disable public access`) after initial secret seeding.
* **OIDC Federated Identity (`id-aks-workload-spoke-compute`):** Links a User-Assigned Managed Identity to the AKS OIDC Issuer URL (`https://swedencentral.oic.prod-aks.azure.com/...`) via `fic-aks-workload-spoke-compute` scoped strictly to `system:serviceaccount:default:sa-zero-trust-app`.
* **Least-Privilege Secret Access (`Key Vault Secrets User`):** Grants read-only secret retrieval permissions exclusively to `id-aks-workload-spoke-compute`, while separating administrative secret seeding (`Key Vault Secrets Officer`) to the deployment identity.
* **Declarative Kubernetes Provisioning (`kubectl_manifest` & CSI Driver):** Deploys the annotated `ServiceAccount`, `SecretProviderClass` (`azure-kvname-wi`), and hardened `zero-trust-app-pod` (`allowPrivilegeEscalation: false`, read-only CSI volume mount at `/mnt/secrets-store`) directly via Terraform's `alekc/kubectl` provider authenticated with `kubelogin`.

---

## Cloud Architecture

Below is the end-to-end architecture diagram illustrating the integration between the AKS cluster (`aks-spoke-compute-ghww9` in `subnet-api`), the Compute Key Vault (`kvspokecomputek4izr6`) bound via Private Endpoint (`pe-kv-spoke-compute`) in `subnet-db`, the Hub Private DNS Zone (`privatelink.vaultcore.azure.net`), and the OIDC Federation trust between Kubernetes `ServiceAccount` (`sa-zero-trust-app`) and Entra ID Managed Identity (`id-aks-workload-spoke-compute`).

### Architecture Diagram (SVG)

![Azure Cloud Architecture](./diagrams/All-Resources-Diagram.svg)

### Secretless Token Exchange & CSI Mount Flow

1. **Projected OIDC Token Injection:**
   * When `zero-trust-app-pod` starts with `serviceAccountName: sa-zero-trust-app` and label `azure.workload.identity/use: "true"`, the Azure Workload Identity mutating admission webhook injects `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_AUTHORITY_HOST`, and a projected service account token volume at `/var/run/secrets/azure/tokens/azure-identity-token`.
2. **Entra ID Token Federation:**
   * The Secrets Store CSI Driver (`secrets-store.csi.k8s.io`) presents the pod's projected JWT to Microsoft Entra ID. Entra ID validates the signature against the AKS cluster's OIDC discovery document (`oidc_issuer_url`) and verifies the `subject` (`system:serviceaccount:default:sa-zero-trust-app`) and `audience` (`api://AzureADTokenExchange`) defined in `fic-aks-workload-spoke-compute`.
3. **Private Endpoint Secret Retrieval:**
   * Entra ID issues a short-lived access token for `id-aks-workload-spoke-compute`. The CSI provider resolves `kvspokecomputek4izr6.vault.azure.net` via `privatelink.vaultcore.azure.net` to `pe-kv-spoke-compute` (`subnet-db`), authorizes against the `Key Vault Secrets User` RBAC role, and mounts `DatabaseConnectionString` into `/mnt/secrets-store/DatabaseConnectionString` inside the container.

---

## Tech Stack & Azure Services

| Category | Service / Technology | Purpose |
| :--- | :--- | :--- |
| **Workload Identity** | Azure Managed Identity & OIDC Federation | Passwordless pod-to-Azure authentication (`id-aks-workload-spoke-compute` + `fic-aks-workload-spoke-compute`) |
| **Secret Management** | Azure Key Vault (`Standard`, RBAC Mode) | Centralized storage for `DatabaseConnectionString` with `Key Vault Secrets User` / `Officer` separation |
| **Secret Injection** | Secrets Store CSI Driver (`secrets-store.csi.x-k8s.io/v1`) | `SecretProviderClass` (`azure-kvname-wi`) mounting Key Vault secrets directly into pod filesystem |
| **Private Networking** | Azure Private Endpoint & Private DNS Zone | `pe-kv-spoke-compute` in `subnet-db` integrated with Hub `privatelink.vaultcore.azure.net` (`Project 04`) |
| **Container Platform** | AKS (`aks-spoke-compute-ghww9`) & Private ACR | Hosts `zero-trust-app-pod` running hardened container image with `allowPrivilegeEscalation: false` |
| **IaC & CI/CD** | Terraform (`>= 1.10.0`), `alekc/kubectl`, `kubelogin` & GitHub Actions | Dedicated workflow (`tf_infra_deploy_P12_k8s.yml`) with Checkov IaC scanning & Entra ID `kubelogin` auth |

---

## Infrastructure as Code (IaC) & Kubernetes Manifests

The Terraform configuration is located in `Project-12-AKS-Workload-Identity-and-KeyVault-CSI/terraform/`, while a reusable standalone reference manifest is maintained in `k8s/workload-csi.yaml`. Remote state is stored in `aks-workload-identity-kv-csi.tfstate` inside `sttfstatewojtech2026` (`container = "tfstate"`) using OIDC authentication.

### Directory Structure

```text
Project-12-AKS-Workload-Identity-and-KeyVault-CSI/
├── diagrams/
│   └── All-Resources-Diagram.svg                  # End-to-end AKS Workload Identity, Key Vault Private Link & CSI diagram
├── k8s/
│   └── workload-csi.yaml                          # Standalone parameterized Kubernetes manifest (ServiceAccount, SecretProviderClass, Pod)
├── photos/                                        # CI/CD, Managed Identity, Federation, Key Vault & kubectl validation screenshots (01–08)
└── terraform/
    ├── main.tf                                    # Key Vault, Private Endpoint, Managed Identity, OIDC Federation, RBAC & kubectl_manifest resources
    ├── providers.tf                               # Terraform, azurerm (~> 5.11.0), random (~> 3.6.0) & alekc/kubectl (~> 2.1.0) via kubelogin
    └── variables.tf                               # Input variables & validation rules (swedencentral, Key Vault SKU, k8s namespace/SA)
```

### Key Terraform & Kubernetes Resources (`main.tf` & `k8s/workload-csi.yaml`)

* **Cross-Project Data Sources:** Queries existing resources from **Project 03** (`rg-network-hub`, `rg-spoke-compute`, `vnet-spoke-compute`, `subnet-db`), **Project 04** (`privatelink.vaultcore.azure.net`), and **Project 11** (`aks-spoke-compute-ghww9`, `acrspokecomputeghww9`).
* `azurerm_key_vault.kv_compute` & `azurerm_private_endpoint.pe_kv`: Provisions `kvspokecomputek4izr6` (`rbac_authorization_enabled = true`) and connects it privately to `subnet-db` via `pe-kv-spoke-compute`.
* `azurerm_role_assignment.spn_kv_secrets_officer` & `azurerm_key_vault_secret.db_connection_string`: Grants temporary deployment RBAC to seed the `DatabaseConnectionString` secret (`Server=tcp:sql-zerotrust.database.windows.net,1433;Database=core;Authentication=Active Directory Workload Identity;`).
* `azurerm_user_assigned_identity.id_workload`, `azurerm_role_assignment.workload_kv_secrets_user` & `azurerm_federated_identity_credential.fic_workload`: Configures `id-aks-workload-spoke-compute` with `Key Vault Secrets User` RBAC and OIDC federation (`subject = "system:serviceaccount:default:sa-zero-trust-app"`).
* `kubectl_manifest.sa_workload`, `secret_provider_class` & `zero_trust_pod`: Applies the Kubernetes `ServiceAccount` (`sa-zero-trust-app`), `SecretProviderClass` (`azure-kvname-wi`), and `Pod` (`zero-trust-app-pod`) directly against the Entra-protected AKS API server using `kubelogin` (`--login azurecli --server-id 6dae42f8-4368-4678-94ff-3960e28e3630`).

---

## CI/CD Pipelines

Because Project 12 provisions Kubernetes objects directly inside an Entra-ID-authenticated AKS cluster (`local_account_disabled = true`), it utilizes a dedicated GitHub Actions workflow (`.github/workflows/tf_infra_deploy_P12_k8s.yml`) equipped with Azure CLI AKS tooling and `kubelogin`.

![GitHub Actions Project-12 Workflow Apply](./photos/01-workflow.png)

### Pipeline Stages & Checkov Governance

1. **Job 1: Checkov Scan & Terraform Plan (`plan`)**
   * Runs **Checkov** (`bridgecrewio/checkov-action@v12`) against `Project-12-AKS-Workload-Identity-and-KeyVault-CSI/terraform` (`soft_fail: false`).
   * *Documented Lab/FinOps Checkov Suppressions (`skip_check`):* `CKV_AZURE_41`, `CKV_AZURE_42`, `CKV_AZURE_109`, `CKV_AZURE_110`, `CKV_AZURE_114`, `CKV_AZURE_189`, `CKV2_AZURE_31`, `CKV2_AZURE_32` — applied intentionally for lab/FinOps lifecycle requirements (allowing transient public network access during Terraform secret seeding before switching public access off, omitting `purge_protection_enabled` and secret expiration dates so lab teardowns cleanly purge Key Vaults without 90-day retention locks, and using a single-subnet Private Endpoint without redundant NSGs).
   * Logs into Azure via **OIDC**, installs `kubelogin` (`sudo az aks install-cli`), initializes Terraform, generates `tfplan`, publishes the plan summary, and uploads the plan artifact.
2. **Job 2: Approve & Execute (`execute`)**
   * Requires manual approval in the `production` environment, installs `kubelogin`, and applies `tfplan` to provision both Azure and Kubernetes resources into `aks-workload-identity-kv-csi.tfstate`.

---

## Zero-Trust Identity & Secret Lifecycle

| Security Layer | Control / Mechanism | Implementation Details |
| :--- | :--- | :--- |
| **Secretless Pod Auth** | OIDC Federated Identity Credential | Exchanges short-lived Kubernetes projected JWTs for Entra ID tokens; zero client secrets or certificates |
| **Least-Privilege RBAC** | `Key Vault Secrets User` | Restricts `id-aks-workload-spoke-compute` strictly to reading secret values (no key/certificate/write rights) |
| **Network Isolation** | `pe-kv-spoke-compute` + Public Access Off | All runtime secret retrieval traverses `subnet-db` via `privatelink.vaultcore.azure.net`; public access disabled post-seed |
| **In-Memory Secret Mount** | Secrets Store CSI Driver (`readOnly: true`) | Mounts secrets as ephemeral files in `/mnt/secrets-store` without creating base64 Kubernetes `Secret` objects in `etcd` |
| **Container Hardening** | `allowPrivilegeEscalation: false` | Prevents privilege escalation within `app-container` while restricting secret volume permissions to read-only |

---

## Verification & End-to-End Validation Evidence

All 8 verification screenshots confirming CI/CD deployment, Managed Identity OIDC federation, Private Key Vault hardening, and live secret injection inside `zero-trust-app-pod` are stored in `/photos`:

* **CI/CD Deployment & Remote State:**

GitHub Actions Apply Run (`Project-12-AKS-Workload-Identity-and-KeyVault-CSI/terraform` with `kubelogin` OIDC execution): ![Workflow Apply Run](./photos/01-workflow.png)

Remote Terraform State Container (`aks-workload-identity-kv-csi.tfstate` alongside all 11 deployed state files): ![Remote Terraform State](./photos/02-tfstate.png)

* **Managed Identity & OIDC Federated Credential:**

User-Assigned Managed Identity Overview (`id-aks-workload-spoke-compute`, Client ID `4ee5765e-8434-4874-9724-2cc5213ff9d1`): ![Managed Identity Overview](./photos/03-id-aks-workload-spoke-compute.png)

Federated Identity Credential (`fic-aks-workload-spoke-compute` bound to AKS OIDC Issuer & `system:serviceaccount:default:sa-zero-trust-app`): ![Federated Identity Credential](./photos/04-id-aks-workload-spoke-compute-fed-cred.png)

* **Compute Key Vault (`kvspokecomputek4izr6`) & Private Endpoint Isolation:**

Key Vault Overview (`kvspokecomputek4izr6` in `rg-spoke-compute`, `Standard` SKU, Soft-Delete Enabled): ![Key Vault Properties](./photos/05-kvspokecompute-prop.png)

Key Vault Private Endpoint Connection (`pe-kv-spoke-compute` in `vnet-spoke-compute/subnet-db`, Approved): ![Key Vault Private Endpoint](./photos/06-pe-kv-spoke-compute.png)

Key Vault Networking Hardening (`Disable public access` enabled post-provisioning, Trusted Microsoft Services allowed): ![Key Vault Public Access Disabled](./photos/07-kvspokecompute-networking-manually-switched.png)

* **End-to-End `kubectl` Workload Identity & CSI Secret Mount Validation:**

Terminal Validation (`kubectl get serviceaccount sa-zero-trust-app -o yaml`, `kubectl get secretproviderclass`, `kubectl get pods` showing `zero-trust-app-pod` `1/1 Running`, `kubectl describe pod` confirming injected `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, and `AZURE_FEDERATED_TOKEN_FILE`, and `kubectl exec zero-trust-app-pod -- cat /mnt/secrets-store/DatabaseConnectionString` returning `Server=tcp:sql-zerotrust.database.windows.net,1433;Database=core;Authentication=Active Directory Workload Identity;`): ![Kubernetes Workload Identity and CSI Validation](./photos/08-validation-terminal.png)

---

## Cost Optimization (FinOps)

* **Zero Additional Compute Overhead:** Reuses the existing `aks-spoke-compute-ghww9` node pool and `privatelink.vaultcore.azure.net` Private DNS Zone from Projects 11 and 04, running the demo pod with minimal resource requests (`100m` CPU, `128Mi` RAM).
* **Standard Key Vault & Clean Teardown Lifecycle:** Uses the cost-effective `Standard` Key Vault tier (`~$0.03` per 10,000 secret operations) with `purge_protection_enabled = false` and `purge_soft_delete_on_destroy = true`, ensuring instant, zero-cost cleanup when tearing down lab environments.
* **Post-Deployment Attack Surface & Ingress Reduction:** Disables public Key Vault network access immediately after Terraform secret seeding so all runtime CSI volume mounts operate exclusively over the internal VNet Private Endpoint (`pe-kv-spoke-compute`).