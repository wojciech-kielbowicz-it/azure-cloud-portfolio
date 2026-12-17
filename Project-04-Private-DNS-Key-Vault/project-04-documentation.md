# Project 04: Private DNS Zones & Zero-Trust Azure Key Vault Integration

![Azure](https://img.shields.io/badge/azure-%230072C6.svg?style=for-the-badge&logo=microsoftazure&logoColor=white) ![Terraform](https://img.shields.io/badge/terraform-%235835CC.svg?style=for-the-badge&logo=terraform&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white) ![Azure Key Vault](https://img.shields.io/badge/Azure_Key_Vault-Private_Link-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white) ![Checkov](https://img.shields.io/badge/Checkov-Security_Scan-success?style=for-the-badge)

> This project establishes centralized private name resolution and zero-trust secret management for the `Wojtech-Cloud` enterprise landing zone in `swedencentral`. Built on top of the Project 03 Hub-and-Spoke network topology via Terraform and GitHub Actions (OIDC), it deploys a hub-hosted **Azure Private DNS Zone** (`privatelink.vaultcore.azure.net`) linked across all Hub and Spoke VNets, alongside an **Azure Key Vault** (`kv-spoke-ai-*`) hardened with RBAC authorization, Purge Protection, full public network isolation (`public_network_access_enabled = false`), and a dedicated **Private Endpoint** (`pe-kv-spoke-ai`) inside `vnet-spoke-ai-data`.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Cloud Architecture](#cloud-architecture)
3. [Tech Stack & Azure Services](#tech-stack--azure-services)
4. [Infrastructure as Code (IaC)](#infrastructure-as-code-iac)
5. [CI/CD Pipelines](#cicd-pipelines)
6. [Private DNS & Private Link Architecture](#private-dns--private-link-architecture)
7. [Security & Compliance](#security--compliance)
8. [Verification & Deployment Evidence](#verification--deployment-evidence)
9. [Cost Optimization (FinOps)](#cost-optimization-finops)

---

## Project Overview

### Business Context

Exposing cryptographic key stores and secrets vaults over public internet endpoints introduces significant credential-theft and exfiltration risks. Furthermore, in a segmented **Hub-and-Spoke** architecture (Project 03), workloads across multiple Virtual Networks require consistent, centralized private DNS resolution to reach PaaS services over internal RFC 1918 IP addresses. This project solves both requirements by centralizing the `privatelink.vaultcore.azure.net` Private DNS Zone inside `rg-network-hub`, linking it to all Hub and Spoke VNets, and deploying a locked-down **Azure Key Vault** inside `rg-spoke-ai-data` accessible strictly through an Azure Private Endpoint (`10.2.1.4`).

### Key Features

* **Cross-Project Infrastructure Reference (`data` blocks):** Dynamically queries existing Hub-and-Spoke resources (`rg-network-hub`, `rg-spoke-ai-data`, `rg-spoke-compute`, VNets, and `subnet-private-endpoints`) from Project 03 without duplicating network state.
* **Centralized Hub Private DNS:** Deploys `privatelink.vaultcore.azure.net` in `rg-network-hub` and establishes Virtual Network Links to `vnet-hub`, `vnet-spoke-ai-data`, and `vnet-spoke-compute` so all tiers resolve the vault's private IP natively.
* **Zero-Trust Key Vault Hardening:** Enforces `public_network_access_enabled = false`, `default_action = "Deny"` network ACLs, Entra ID **RBAC authorization** (`rbac_authorization_enabled = true`) instead of legacy access policies, and mandatory **Purge Protection** compliant with Project 01 Azure Policies.
* **Automated Private DNS Zone Group Registration:** Binds `pe-kv-spoke-ai` directly to the Private DNS Zone via `private_dns_zone_group`, automatically managing the DNS `A` record (`kv-spoke-ai-e425jd.privatelink.vaultcore.azure.net` $\rightarrow$ `10.2.1.4`).

---

## Cloud Architecture

Below is the architecture diagram illustrating the centralized Private DNS Zone in the Hub, the VNet links across Spokes, and the Private Endpoint connection to Azure Key Vault in `swedencentral`.

### Architecture Diagram (SVG)

![Azure Cloud Architecture](./diagrams/All-Resources-Diagram.svg)

### Network & DNS Resolution Flow

1. **Central DNS Control Plane (`rg-network-hub`):**
   * **Azure Private DNS Zone** `privatelink.vaultcore.azure.net` is hosted centrally in the Hub resource group (`Env = "Network"`, `Role = "DNS"`).
   * Three **Virtual Network Links** (`link-dns-kv-to-hub`, `link-dns-kv-to-spoke-ai`, `link-dns-kv-to-spoke-compute`) attach the zone to `10.1.0.0/16`, `10.2.0.0/16`, and `10.3.0.0/16`.
2. **Private Data Plane (`rg-spoke-ai-data`):**
   * **Private Endpoint** (`pe-kv-spoke-ai`) is injected into `subnet-private-endpoints` (`10.2.1.0/24`), receiving private NIC IP `10.2.1.4`.
   * **Azure Key Vault** (`kv-spoke-ai-e425jd`) denies all public traffic and accepts TLS connections exclusively via `psc-kv-spoke-ai` (`subresource_names = ["vault"]`).
3. **Internal Split-Horizon Name Resolution:**
   * When any workload in `vnet-hub`, `vnet-spoke-ai-data`, or `vnet-spoke-compute` queries `kv-spoke-ai-e425jd.vault.azure.net`, Azure DNS resolves the CNAME chain to `kv-spoke-ai-e425jd.privatelink.vaultcore.azure.net` $\rightarrow$ `10.2.1.4`, keeping all secret retrieval traffic on the Microsoft backbone.

---

## Tech Stack & Azure Services

| Category | Technology / Azure Service | Purpose |
| :--- | :--- | :--- |
| **Cloud Provider** | Microsoft Azure (`swedencentral`) | Primary cloud hosting region enforced by Azure Policy |
| **Secret Management** | Azure Key Vault (`Standard` SKU) | RBAC-controlled storage for secrets, keys, and certificates with Purge Protection |
| **Private Connectivity** | Azure Private Link & Private Endpoint | Exposes Key Vault privately inside `subnet-private-endpoints` (`10.2.1.4`) |
| **Name Resolution** | Azure Private DNS Zone | Centralized `privatelink.vaultcore.azure.net` zone linked across Hub & Spokes |
| **IaC & State** | Terraform (`>= 1.10.0`, `azurerm`, `random`) | Declarative deployment with remote OIDC state (`priv-dns-key-vault.tfstate`) |
| **CI/CD & Security** | GitHub Actions & Checkov | Static IaC security scanning, plan artifact review, and gated `production` deployment |

---

## Infrastructure as Code (IaC)

The Terraform configuration is located in `Project-04-Private-DNS-Key-Vault/terraform/`. Remote state is isolated in its own state file (`priv-dns-key-vault.tfstate`) inside the shared `sttfstatewojtech2026` storage account (`container = "tfstate"`) using Entra ID OIDC authentication (`use_azuread_auth = true`, `use_oidc = true`).

### Directory Structure

```text
Project-04-Private-DNS-Key-Vault/
├── diagrams/
│   └── All-Resources-Diagram.svg  # Private DNS & Key Vault topology diagram
├── photos/                          # Deployment & verification screenshots (01–05)
└── terraform/
    ├── main.tf                      # Data sources, Private DNS Zone, VNet Links, Key Vault, Private Endpoint
    ├── providers.tf                 # Terraform, azurerm (~> 5.11.0), random (~> 3.6.0), Key Vault provider features
    └── variables.tf                 # Region validation, SKU validation, Purge Protection & Soft Delete settings
```

### Key Terraform Resources (`main.tf` & `providers.tf`)

* **Upstream Network Data Sources:** Uses `data` blocks to read `rg-network-hub`, `rg-spoke-ai-data`, `rg-spoke-compute`, their respective VNets, and `subnet-private-endpoints` deployed in Project 03.
* `azurerm_private_dns_zone.dns_kv` & `azurerm_private_dns_zone_virtual_network_link.*`: Provisions `privatelink.vaultcore.azure.net` in `rg-network-hub` and links it to all three VNets (`link_hub`, `link_spoke_ai`, `link_spoke_compute`).
* `random_string.kv_suffix`: Generates a 6-character lowercase alphanumeric suffix (`e425jd`) to guarantee globally unique Key Vault naming (`kv-spoke-ai-e425jd`).
* `azurerm_key_vault.kv_ai`: Configured with `sku_name = "standard"`, `purge_protection_enabled = true`, `soft_delete_retention_days = 7`, `rbac_authorization_enabled = true`, `public_network_access_enabled = false`, and `network_acls` (`default_action = "Deny"`, `bypass = "AzureServices"`).
* `azurerm_private_endpoint.pe_kv`: Deploys `pe-kv-spoke-ai` in `subnet-private-endpoints` with `private_dns_zone_group` bound to `dns_kv`.
* **Provider Safeguards (`providers.tf`):** Configures `key_vault { purge_soft_delete_on_destroy = false, recover_soft_deleted_key_vaults = true }` to align with Purge Protection constraints during Terraform lifecycle operations.

---

## CI/CD Pipelines

Infrastructure deployment is automated via the multi-project GitHub Actions workflow (`.github/workflows/tf_infra_deployment.yml`), which at this stage of the portfolio contained selectable configurations for **three projects**:

1. `Project-01-AD-DC-Simulation-Entra-Cloud-Sync-Polcies`
2. `Project-03-Hub-and-Spoke`
3. `Project-04-Private-DNS-Key-Vault`

![GitHub Actions Workflow](./photos/01-workflow.png)

### Pipeline Stages

1. **Job 1: Checkov Scan & Terraform Plan (`plan`)**
   * Checks out the repository and executes **Checkov** (`bridgecrewio/checkov-action@v12`) targeting `Project-04-Private-DNS-Key-Vault/terraform` (`soft_fail: false`).
   * *Intentional Checkov Suppressions (`skip_check`) for Project-04:*
     * `CKV2_AZURE_32`: Accommodates lab Private Endpoint setups where Azure DNS Zone Group integration is verified separately from specific Checkov Private DNS heuristics.
     * `CKV_AZURE_109` & `CKV_AZURE_189`: Accommodate Key Vault lab network ACL / firewall bypass configurations (`bypass = "AzureServices"`) alongside full public network access disablement (`public_network_access_enabled = false`).
   * Authenticates via **OIDC** (`azure/login@v2`), runs `terraform init` and `terraform plan -out=tfplan`, publishes the plan to `$GITHUB_STEP_SUMMARY`, and uploads the `tfplan` artifact.
2. **Job 2: Approve & Execute (`execute`)**
   * Enforces a manual approval gate via the GitHub `production` environment before applying `tfplan` to `priv-dns-key-vault.tfstate`.

---

## Private DNS & Private Link Architecture

Centralizing Private DNS zones in `rg-network-hub` follows Microsoft's **Cloud Adoption Framework (CAF)** best practices for Hub-and-Spoke networking:

| Component | Resource Name | Resource Group / Scope | Configuration Details |
| :--- | :--- | :--- | :--- |
| **Private DNS Zone** | `privatelink.vaultcore.azure.net` | `rg-network-hub` | Authoritative private zone for all Key Vault Private Endpoints |
| **Hub VNet Link** | `link-dns-kv-to-hub` | `vnet-hub` (`10.1.0.0/16`) | Enables private resolution for Hub jump hosts & services |
| **AI Spoke VNet Link** | `link-dns-kv-to-spoke-ai` | `vnet-spoke-ai-data` (`10.2.0.0/16`) | Enables private resolution for AI & App Service workloads |
| **Compute Spoke Link** | `link-dns-kv-to-spoke-compute` | `vnet-spoke-compute` (`10.3.0.0/16`) | Enables private resolution for Web/API/AKS tiers |
| **Private Endpoint** | `pe-kv-spoke-ai` | `rg-spoke-ai-data` (`10.2.1.0/24`) | Private NIC IP: `10.2.1.4` (`subresource_names = ["vault"]`) |
| **DNS A Record** | `kv-spoke-ai-e425jd` | `privatelink.vaultcore.azure.net` | Auto-managed via `private_dns_zone_group` $\rightarrow$ `10.2.1.4` |

---

## Security & Compliance

* **Complete Public Network Isolation:** `kv-spoke-ai-e425jd` sets `public_network_access_enabled = false` and `network_acls.default_action = "Deny"`. Any connection attempt outside the linked VNets is rejected at the Azure front end.
* **Azure RBAC Authorization (`rbac_authorization_enabled = true`):** Replaces legacy Key Vault Access Policies with granular Entra ID Role-Based Access Control (e.g., *Key Vault Secrets User*, *Key Vault Secrets Officer*), allowing unified PIM and Conditional Access enforcement (Project 02).
* **Policy-Compliant Immutability:** Enforces `purge_protection_enabled = true` (validated at the Terraform variable level) and `soft_delete_retention_days = 7`, directly satisfying the `Key vaults should have deletion protection enabled` Azure Policy assigned in Project 01.
* **Policy-Enforced Tagging:** All resources carry compliant `Env` and `Role` tags (`Env = "Network"` in Hub, `Env = "Spoke-AI"` and `Role = "Secrets"` in Spoke 1).

---

## Verification & Deployment Evidence

Complete visual verification of the CI/CD pipeline, Terraform state, deployed Key Vault properties, and Private Endpoint DNS integration is stored in the `/photos` directory:

* **CI/CD Pipeline & Remote State:**

Successful GitHub Actions Workflow (`Project-04-Private-DNS-Key-Vault/terraform`): ![GitHub Actions Workflow](./photos/01-workflow.png)

Remote Terraform State (`priv-dns-key-vault.tfstate`): ![Remote Terraform State](./photos/02-tfstate.png)

* **Key Vault & Private Endpoint DNS Verification:**

AI Spoke Resource Group Inventory (`rg-spoke-ai-data`): ![AI Spoke Resource Group Resources](./photos/03-rg-spoke-ai-data-resources.png)

Azure Key Vault Properties (`kv-spoke-ai-e425jd` – Soft-Delete & Purge Protection Enabled): ![Key Vault Properties](./photos/04-kv-spoke-ai-prop.png)

Private Endpoint DNS Configuration (`pe-kv-spoke-ai` $\rightarrow$ `10.2.1.4` / `privatelink.vaultcore.azure.net`): ![Private Endpoint DNS Configuration](./photos/05-pe-kv-spoke-ai.png)

---

## Cost Optimization (FinOps)

* **Standard Key Vault SKU (`kv_sku = "standard"`):** Uses software-protected keys and secrets rather than HSM-backed `Premium` keys, avoiding dedicated HSM hourly charges while supporting full Private Link and RBAC capabilities.
* **Single Private Endpoint & Shared DNS Zone:** Consolidates DNS resolution into a single central Private DNS Zone (`~$0.50/month`) and one Private Endpoint (`~$0.01/hour`), keeping fixed infrastructure overhead minimal across all linked VNets.
* **Lifecycle Management:** Integrated into the `workflow_dispatch` pipeline with `destroy` support (configured with `purge_soft_delete_on_destroy = false` in `providers.tf` so Terraform destroy completes cleanly without failing on Purge Protection).