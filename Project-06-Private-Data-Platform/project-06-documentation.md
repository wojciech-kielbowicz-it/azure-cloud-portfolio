# Project 06: Zero-Trust Private Data Platform (ADLS Gen2 & Serverless Azure SQL)

![Azure](https://img.shields.io/badge/azure-%230072C6.svg?style=for-the-badge&logo=microsoftazure&logoColor=white) ![Terraform](https://img.shields.io/badge/terraform-%235835CC.svg?style=for-the-badge&logo=terraform&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white) ![Azure SQL](https://img.shields.io/badge/Azure_SQL-Serverless-0078D4?style=for-the-badge&logo=microsoftsqlserver&logoColor=white) ![Checkov](https://img.shields.io/badge/Checkov-Security_Scan-success?style=for-the-badge)

> This project establishes a Zero-Trust, private-only enterprise data platform inside `rg-spoke-ai-data` (`swedencentral`) to serve structured and unstructured knowledge bases for downstream AI/RAG and Copilot workloads. Deployed via Terraform and GitHub Actions (OIDC), it provisions an **Azure Data Lake Storage Gen2** account (`stadlsaiuky372`) with Hierarchical Namespace enabled and an **Azure SQL Database** (`sqldb-ai-knowledge` on `sql-spoke-ai-uky372`), completely isolated from the public internet using **Azure Private Endpoints**, centralized **Private DNS Zones** (`blob`, `dfs`, `database`), **Entra ID-only authentication**, and full diagnostic log streaming to **Microsoft Sentinel**.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Cloud Architecture](#cloud-architecture)
3. [Tech Stack & Azure Services](#tech-stack--azure-services)
4. [Infrastructure as Code (IaC)](#infrastructure-as-code-iac)
5. [CI/CD Pipelines](#cicd-pipelines)
6. [Zero-Trust Data & Networking Configuration](#zero-trust-data--networking-configuration)
7. [Security & Compliance](#security--compliance)
8. [Verification & Deployment Evidence](#verification--deployment-evidence)
9. [Cost Optimization (FinOps)](#cost-optimization-finops)

---

## Project Overview

### Business Context

Enterprise AI and Retrieval-Augmented Generation (RAG) architectures require both unstructured document repositories (Data Lake) and structured relational knowledge stores (SQL) without exposing sensitive corporate data over public endpoints or relying on static shared access keys / SQL passwords. This project deploys the foundational data layer inside the dedicated AI & Data spoke (`vnet-spoke-ai-data`), enforces passwordless Microsoft Entra ID authentication across both storage and database planes, integrates private name resolution across all Hub-and-Spoke VNets, and streams all data-plane audit logs directly into the central SIEM built in Project 05.

### Key Features

* **Unstructured Data Lake (`stadlsaiuky372`):** StorageV2 account with Hierarchical Namespace (`is_hns_enabled = true`) for ADLS Gen2 analytics, Shared Access Keys disabled (`shared_access_key_enabled = false`), public network access disabled, and dual Private Endpoints (`blob` and `dfs` subresources).
* **Structured Serverless Database (`sqldb-ai-knowledge`):** Azure SQL Server (`sql-spoke-ai-uky372`) configured with Entra ID-only authentication (`azuread_authentication_only = true`), public network access disabled, Private Endpoint (`10.2.1.6`), and `GP_S_Gen5_1` Serverless compute with 60-minute auto-pause.
* **Centralized Private DNS Resolution:** Provisions `privatelink.blob.core.windows.net`, `privatelink.dfs.core.windows.net`, and `privatelink.database.windows.net` in `rg-network-hub` and links all three zones across `vnet-hub`, `vnet-spoke-ai-data`, and `vnet-spoke-compute` using Terraform `for_each`.
* **End-to-End Sentinel Telemetry:** Streams `allLogs` from both `sqldb-ai-knowledge` (`diag-sqldb-to-sentinel`) and `stadlsaiuky372` (`diag-adls-blob-to-sentinel`) to `law-secops-central-ktdi8h`.

---

## Cloud Architecture

Below is the architecture diagram illustrating the Data Lake Storage Gen2 account, Serverless Azure SQL Server/Database, three Private Endpoints in `subnet-private-endpoints`, centralized Private DNS Zones, and diagnostic integration with Microsoft Sentinel.

### Architecture Diagram (SVG)

![Azure Cloud Architecture](./diagrams/All-Resources-Diagram.svg)

### Network & Data Flow

1. **Cross-Project Dependencies (`data` sources):**
   * References `rg-network-hub`, `rg-spoke-ai-data`, `rg-spoke-compute`, their respective VNets, and `subnet-private-endpoints` (`10.2.1.0/24`) from Project 03.
   * References `law-secops-central-ktdi8h` in `rg-secops-monitoring` from Project 05.
2. **Private Connectivity & DNS Resolution:**
   * Three Private Endpoints (`pe-adls-blob-ai`, `pe-adls-dfs-ai`, and `pe-sql-spoke-ai`) allocate private IP addresses inside `10.2.1.0/24` (e.g., `10.2.1.6` for `sql-spoke-ai-uky372`).
   * Private DNS Zone Groups automatically register DNS `A` records in `privatelink.blob.core.windows.net`, `privatelink.dfs.core.windows.net`, and `privatelink.database.windows.net`, making private endpoints resolvable from any peered spoke or hub subnet.
3. **Identity-First Data Access & Telemetry:**
   * Storage Account access keys and local users are disabled; SQL Server disables SQL authentication entirely in favor of `EntraAdmin-OIDC`.
   * Diagnostic settings forward all control-plane and data-plane logs to Microsoft Sentinel.

---

## Tech Stack & Azure Services

| Category | Technology / Azure Service | Purpose |
| :--- | :--- | :--- |
| **Cloud Provider** | Microsoft Azure (`swedencentral`) | Primary cloud hosting region enforced by Azure Policy |
| **Unstructured Storage** | Azure Data Lake Storage Gen2 (`StorageV2`, `LRS`) | Hierarchical Namespace storage (`stadlsaiuky372`) for AI/RAG documents |
| **Relational Database** | Azure SQL Database Serverless (`GP_S_Gen5_1`) | Structured knowledge database (`sqldb-ai-knowledge`) with 60-min auto-pause |
| **Private Networking** | Azure Private Link & Private DNS Zones | Zero-trust private connectivity (`blob`, `dfs`, `sqlServer`) across 3 VNets |
| **Identity & Access** | Microsoft Entra ID Authentication | Passwordless RBAC access (`shared_access_key_enabled = false`, `azuread_authentication_only = true`) |
| **SIEM Integration** | Azure Monitor Diagnostic Settings & Sentinel | Streams `allLogs` from ADLS Blob service and Azure SQL DB to `law-secops-central-ktdi8h` |
| **IaC & State** | Terraform (`>= 1.10.0`, `azurerm`, `random`) | Declarative provisioning with remote OIDC state (`data-platform.tfstate`) |
| **CI/CD & Security** | GitHub Actions & Checkov | Static IaC security scanning, plan artifact review, and gated `production` deployment |

---

## Infrastructure as Code (IaC)

The Terraform configuration is located in `Project-06-Private-Data-Platform/terraform/`. Remote state is stored in `data-platform.tfstate` inside `sttfstatewojtech2026` (`container = "tfstate"`) using Entra ID OIDC authentication (`use_azuread_auth = true`, `use_oidc = true`).

### Directory Structure

```text
Project-06-Private-Data-Platform/
├── diagrams/
│   └── All-Resources-Diagram.svg  # Private Data Platform & Hub-Spoke integration diagram
├── photos/                          # Deployment & verification screenshots (01–13)
└── terraform/
    ├── main.tf                      # Private DNS zones/links, ADLS Gen2, SQL Server/DB, PEs, Diagnostics
    ├── providers.tf                 # Terraform, azurerm (~> 5.11.0), random (~> 3.6.0) + OIDC backend
    └── variables.tf                 # Region validation (swedencentral), LRS replication & Serverless SQL SKU
```

### Key Terraform Resources (`main.tf`)

* **Private DNS Zones & Multi-VNet Links:** Creates `privatelink.blob.core.windows.net`, `privatelink.dfs.core.windows.net`, and `privatelink.database.windows.net` in `rg-network-hub` and links each zone to `vnet-hub`, `vnet-spoke-ai-data`, and `vnet-spoke-compute` (9 total VNet links via `for_each = local.vnets`).
* `azurerm_storage_account.adls_ai`: Provisions `stadlsaiuky372` (`Standard_LRS`, `StorageV2`, `is_hns_enabled = true`, `TLS1_2`, `https_traffic_only_enabled = true`, `shared_access_key_enabled = false`, `local_user_enabled = false`, `public_network_access = "Disabled"`).
* `azurerm_private_endpoint.pe_adls_blob` & `pe_adls_dfs`: Exposes `blob` and `dfs` subresources privately in `subnet-private-endpoints`.
* `azurerm_mssql_server.sql_server_ai` & `azurerm_mssql_database.sql_db_ai`: Deploys `sql-spoke-ai-uky372` (Entra ID authentication only, TLS 1.2, no public access) and `sqldb-ai-knowledge` (`GP_S_Gen5_1`, `max_size_gb = 2`, `auto_pause_delay_in_minutes = 60`, `min_capacity = 0.5`).
* `azurerm_private_endpoint.pe_sql`: Connects `sqlServer` privately to `subnet-private-endpoints` (`10.2.1.6`).
* `azurerm_monitor_diagnostic_setting.diag_sql_db` & `diag_adls_blob`: Streams `allLogs` to `law-secops-central-ktdi8h`.

---

## CI/CD Pipelines

Infrastructure deployment is automated via the multi-project GitHub Actions workflow (`.github/workflows/tf_infra_deployment.yml`), which at this stage of the portfolio contained selectable configurations for **five projects**:

1. `Project-01-AD-DC-Simulation-Entra-Cloud-Sync-Polcies`
2. `Project-03-Hub-and-Spoke`
3. `Project-04-Private-DNS-Key-Vault`
4. `Project-05-Monitoring-Sentinel`
5. `Project-06-Private-Data-Platform`

![GitHub Actions Workflow](./photos/01-workflow.png)

### Pipeline Stages

1. **Job 1: Checkov Scan & Terraform Plan (`plan`)**
   * Checks out the repository and executes **Checkov** (`bridgecrewio/checkov-action@v12`) against `Project-06-Private-Data-Platform/terraform` (`soft_fail: false`).
   * *Intentional Checkov Suppressions (`skip_check`) for Project-06:* `CKV_AZURE_23`, `CKV_AZURE_24`, `CKV_AZURE_33`, `CKV_AZURE_43`, `CKV_AZURE_44`, `CKV_AZURE_59`, `CKV_AZURE_206`, `CKV_AZURE_224`, `CKV_AZURE_229`, `CKV2_AZURE_1`, `CKV2_AZURE_2`, `CKV2_AZURE_18`, `CKV2_AZURE_27`, `CKV2_AZURE_33`, `CKV2_AZURE_38`, `CKV2_AZURE_40`, `CKV2_AZURE_41` (accommodating lab-grade FinOps decisions such as `LRS` storage replication instead of geo-redundant `GRS`/`GZRS`, Service-Managed Keys instead of Customer-Managed Keys, and omitting Azure SQL Vulnerability Assessment / Defender for SQL add-on costs).
   * Authenticates via **OIDC** (`azure/login@v2`), runs `terraform init` and `terraform plan -out=tfplan`, publishes the execution plan to `$GITHUB_STEP_SUMMARY`, and uploads the `tfplan` artifact.
2. **Job 2: Approve & Execute (`execute`)**
   * Enforces a manual approval gate via the GitHub `production` environment before applying `tfplan` to `data-platform.tfstate`.

---

## Zero-Trust Data & Networking Configuration

| Resource | Endpoint / FQDN | Private IP / DNS Zone | Authentication & Network Posture |
| :--- | :--- | :--- | :--- |
| **ADLS Gen2 (Blob)** | `stadlsaiuky372.blob.core.windows.net` | `privatelink.blob.core.windows.net` | Entra ID RBAC only (Storage keys & SAS disabled), Public Access: `Disabled` |
| **ADLS Gen2 (DFS)** | `stadlsaiuky372.dfs.core.windows.net` | `privatelink.dfs.core.windows.net` | Entra ID RBAC only, HNS enabled, TLS 1.2 minimum |
| **Azure SQL Server** | `sql-spoke-ai-uky372.database.windows.net` | `10.2.1.6` (`privatelink.database.windows.net`) | Entra ID Authentication Only (`EntraAdmin-OIDC`), Public Access: `Disabled` |
| **Azure SQL DB** | `sqldb-ai-knowledge` | Hosted on `sql-spoke-ai-uky372` | Serverless `GP_S_Gen5_1`, `allLogs` streamed to Microsoft Sentinel |

---

## Security & Compliance

* **Elimination of Shared Secrets & SQL Logins:** Both `shared_access_key_enabled = false` (Storage) and `azuread_authentication_only = true` (Azure SQL) prevent credential leakage and enforce centralized Entra ID Conditional Access and RBAC governance.
* **Complete Public Network Isolation:** All three data services (`blob`, `dfs`, `sqlServer`) reject public internet traffic (`public_network_access = "Disabled"` / `public_network_access_enabled = false`) and restrict network rules to `Deny` by default with `AzureServices` trusted bypass.
* **Encryption in Transit & At Rest:** Enforces `TLS 1.2` (`min_tls_version = "TLS1_2"` / `"1.2"`) and HTTPS-only traffic across all endpoints, alongside Transparent Data Encryption (TDE) and Azure Storage Service Encryption.
* **Full SIEM Auditability:** Diagnostic settings (`diag-sqldb-to-sentinel` and `diag-adls-blob-to-sentinel`) stream all data-plane operations into `law-secops-central-ktdi8h` for Sentinel correlation.

---

## Verification & Deployment Evidence

Complete visual verification of the CI/CD pipeline, Terraform state, resource group layout, Zero-Trust storage/SQL settings, Private DNS records, and Sentinel diagnostic streaming is stored in the `/photos` directory:

* **CI/CD Pipeline, State & Resource Group Overview:**

Successful GitHub Actions Workflow (`Project-06-Private-Data-Platform/terraform`): ![GitHub Actions Workflow](./photos/01-workflow.png)

Remote Terraform State (`data-platform.tfstate`): ![Remote Terraform State](./photos/02-tfstate.png)

Resource Group `rg-spoke-ai-data` (14 Total Resources): ![Resource Group rg-spoke-ai-data](./photos/03-rg-spoke-ai-data-new-resources.png)

* **Azure Data Lake Storage Gen2 (`stadlsaiuky372`) Verification:**

ADLS Gen2 Properties (Hierarchical Namespace Enabled, `LRS`): ![ADLS Gen2 Properties](./photos/04-storage-account-prop.png)

ADLS Gen2 Networking (Public Network Access Disabled, 2 Private Endpoints): ![ADLS Gen2 Networking](./photos/05-storage-account-networking.png)

ADLS Gen2 Configuration (Storage Account Key Access Disabled, TLS 1.2): ![ADLS Gen2 Entra Auth Configuration](./photos/06-storage-account-entra-auth.png)

* **Azure SQL Server, Serverless Database & Private DNS Verification:**

Azure SQL Server Properties (`sql-spoke-ai-uky372`): ![Azure SQL Server Properties](./photos/07-sql-spoke-ai-prop.png)

Azure SQL Server Microsoft Entra Authentication Only (`EntraAdmin-OIDC`): ![Azure SQL Entra Auth Only](./photos/08-sql-entra-auth-only.png)

Private DNS Zone `privatelink.database.windows.net` (3 Virtual Network Links): ![Private DNS Zone Database](./photos/09-privatelink-database.png)

Private DNS Zone `A` Record (`sql-spoke-ai-uky372` -> `10.2.1.6`): ![Private DNS Zone Records](./photos/10-privatelink-database-records.png)

Azure SQL Database Properties (`sqldb-ai-knowledge` Serverless `GP_S_Gen5_1`): ![Azure SQL Database Properties](./photos/11-sqldb-ai-knowledge-prop.png)

Azure SQL Server Networking (Public Network Access Disabled): ![Azure SQL Server Networking](./photos/12-sql-spoke-ai-networking.png)

Azure SQL Database Diagnostic Settings (`diag-sqldb-to-sentinel` -> `law-secops-central-ktdi8h`): ![Azure SQL Database Diagnostic Settings](./photos/13-sqldb-ai-knowledge-diag-logs.png)

---

## Cost Optimization (FinOps)

* **Serverless SQL Auto-Pause (`GP_S_Gen5_1`):** Configured with `min_capacity = 0.5` vCores, `max_size_gb = 2`, and `auto_pause_delay_in_minutes = 60`, automatically suspending compute billing during idle periods while preserving storage.
* **Locally Redundant Storage (`LRS`):** Uses `Standard_LRS` (`storage_replication_type = "LRS"`) instead of geo-redundant `GRS`/`GZRS` replication to minimize lab storage expenses within the \$200 Azure trial budget.
* **Service-Managed Encryption Keys:** Avoids dedicated Azure Key Vault HSM / Customer-Managed Key (CMK) rotation overhead for lab datasets while maintaining full encryption at rest.