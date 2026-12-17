# Project 07: Zero-Trust Enterprise AI & RAG Foundation (Azure AI Search & AI Services)

![Azure](https://img.shields.io/badge/azure-%230072C6.svg?style=for-the-badge&logo=microsoftazure&logoColor=white) ![Terraform](https://img.shields.io/badge/terraform-%235835CC.svg?style=for-the-badge&logo=terraform&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white) ![Azure AI](https://img.shields.io/badge/Azure_AI-Search_%26_Foundry-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white) ![Checkov](https://img.shields.io/badge/Checkov-Security_Scan-success?style=for-the-badge)

> This project establishes the Zero-Trust Retrieval-Augmented Generation (RAG) and enterprise AI foundation inside `rg-spoke-ai-data` (`swedencentral`). Deployed via Terraform and GitHub Actions (OIDC), it provisions **Azure AI Search** (`srch-spoke-ai-*`, Basic tier with Free Semantic Search) and **Azure AI Services** (`ais-spoke-ai-*`, `S0` multi-service account), completely isolated from the public internet via **Private Endpoints** and centralized **Private DNS Zones** (`privatelink.search.windows.net` and `privatelink.cognitiveservices.azure.com`). It enforces passwordless **Microsoft Entra ID authentication**, grants least-privilege Managed Identity RBAC access (`Storage Blob Data Reader`) to the ADLS Gen2 Data Lake from Project 06, streams diagnostic telemetry to **Microsoft Sentinel**, and seeds structured and unstructured enterprise knowledge bases (`Wojtech-Cloud Solutions`) for downstream Copilot Studio agents.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Cloud Architecture](#cloud-architecture)
3. [Tech Stack & Azure Services](#tech-stack--azure-services)
4. [Infrastructure as Code (IaC)](#infrastructure-as-code-iac)
5. [CI/CD Pipelines](#cicd-pipelines)
6. [Enterprise Knowledge Base Seeding (Unstructured RAG & Structured SQL)](#enterprise-knowledge-base-seeding-unstructured-rag--structured-sql)
7. [Security & Zero-Trust Compliance](#security--zero-trust-compliance)
8. [Verification & Deployment Evidence](#verification--deployment-evidence)
9. [Cost Optimization (FinOps)](#cost-optimization-finops)

---

## Project Overview

### Business Context

To power enterprise AI assistants and Copilot Studio agents without exposing proprietary SLA contracts, runbooks, or client operational metrics to the public internet, AI inference and vector retrieval engines must reside inside a private VNet perimeter. This project deploys the AI & RAG compute/indexing layer on top of the Hub-and-Spoke network (Project 03), Central Sentinel SIEM (Project 05), and Zero-Trust Data Platform (Project 06). Alongside Terraform infrastructure provisioning, it initializes the corporate knowledge domain (`Wojtech-Cloud Solutions` MSP) across both unstructured Markdown playbooks in ADLS Gen2 and relational CRM/ITSM tables in Azure SQL.

### Key Features

* **Private Azure AI Search (`srch-spoke-ai-*`):** Provisioned on the `basic` SKU (required for Private Endpoint support) with `semantic_search_sku = "free"`, `public_network_access_enabled = false`, `local_authentication_enabled = false` (Entra ID RBAC only), and a System-Assigned Managed Identity.
* **Private Azure AI Services (`ais-spoke-ai-*`):** Multi-service `AIServices` (`S0`) account for LLM inference and embeddings with `local_auth_enabled = false`, `public_network_access_enabled = false`, and `network_acls { default_action = "Deny" }`.
* **Centralized Hub Private DNS Zones:** Adds `privatelink.search.windows.net` and `privatelink.cognitiveservices.azure.com` to `rg-network-hub` (bringing total Hub Private DNS zones to 6) and links both zones across `vnet-hub`, `vnet-spoke-ai-data`, and `vnet-spoke-compute`.
* **Zero-Trust Managed Identity RBAC:** Automatically assigns `Storage Blob Data Reader` to the Azure AI Search System-Assigned Managed Identity on `stadlsaiuky372`, enabling passwordless document indexing from `ai-knowledge-docs`.
* **Enterprise Knowledge Corpus & Relational Schema:** Seeds two Markdown governance/SOP documents into ADLS Gen2 (`ai-knowledge-docs`) and creates 4 relational tables plus a unified SQL view (`vw_WojtechCloudOperations`) inside `sqldb-ai-knowledge`.

---

## Cloud Architecture

Below is the end-to-end architecture diagram showing how Azure AI Search and Azure AI Services integrate into `subnet-private-endpoints`, resolve via Hub Private DNS Zones, authenticate to ADLS Gen2 via Managed Identity, and stream diagnostic logs to Microsoft Sentinel.

### Architecture Diagram (SVG)

![Azure Cloud Architecture](./diagrams/All-Resources-Diagram.svg)

### Network, Identity & Data Flow

1. **Cross-Project Infrastructure References (`data` sources):**
   * Reads `rg-network-hub`, `rg-spoke-ai-data`, `rg-spoke-compute`, their respective VNets, and `subnet-private-endpoints` (`10.2.1.0/24`) from Project 03.
   * Reads `law-secops-central-ktdi8h` (`rg-secops-monitoring`) from Project 05 and queries the ADLS Gen2 storage account (`stadlsaiuky372`) from Project 06 via `azurerm_resources`.
2. **Private Link & Centralized DNS Resolution:**
   * `pe-aisearch-spoke-ai` (`searchService`) and `pe-aiservices-spoke-ai` (`account`) allocate private IPs inside `subnet-private-endpoints` and register `A` records in `privatelink.search.windows.net` and `privatelink.cognitiveservices.azure.com`.
3. **Passwordless RAG Ingestion & SIEM Auditing:**
   * Azure AI Search reads unstructured playbooks from `stadlsaiuky372/ai-knowledge-docs` using its System-Assigned Managed Identity (`Storage Blob Data Reader`).
   * Diagnostic settings (`diag-aisearch-to-sentinel` and `diag-aiservices-to-sentinel`) stream `allLogs` to `law-secops-central-ktdi8h`.

---

## Tech Stack & Azure Services

| Category | Technology / Azure Service | Purpose |
| :--- | :--- | :--- |
| **Cloud Provider** | Microsoft Azure (`swedencentral`) | Primary cloud hosting region enforced by Azure Policy |
| **Vector & Hybrid Search** | Azure AI Search (`basic` + Free Semantic) | Private RAG indexing engine (`srch-spoke-ai-*`) with System-Assigned Identity |
| **AI Foundry / Cognitive** | Azure AI Services (`AIServices`, `S0`) | Multi-service LLM & embedding endpoint (`ais-spoke-ai-*`) with Entra-only auth |
| **Private Networking** | Azure Private Link & Private DNS Zones | Private connectivity (`searchService`, `account`) linked across 3 Hub-and-Spoke VNets |
| **Knowledge Stores** | ADLS Gen2 (`ai-knowledge-docs`) & Azure SQL | Unstructured Markdown SOPs/Playbooks and structured CRM/ITSM relational views |
| **SIEM Integration** | Azure Monitor Diagnostic Settings & Sentinel | Streams `allLogs` from AI Search and AI Services to `law-secops-central-ktdi8h` |
| **IaC & State** | Terraform (`>= 1.10.0`, `azurerm`, `random`) | Declarative provisioning with remote OIDC state (`ai-rag-foundation.tfstate`) |
| **CI/CD & Security** | GitHub Actions & Checkov | Static IaC security scanning, plan artifact review, and gated `production` deployment |

---

## Infrastructure as Code (IaC)

The Terraform configuration is located in `Project-07-AI-RAG-Foundation/terraform/`. Remote state is stored in `ai-rag-foundation.tfstate` inside `sttfstatewojtech2026` (`container = "tfstate"`) using Entra ID OIDC authentication (`use_azuread_auth = true`, `use_oidc = true`).

### Directory Structure

```text
Project-07-AI-RAG-Foundation/
├── diagrams/
│   └── All-Resources-Diagram.svg                                  # End-to-end AI/RAG & Hub-Spoke diagram
├── photos/                                                          # Deployment & knowledge seeding screenshots (01–11)
├── rag-docs/
│   ├── WC-POL-2026-01_Wojtech_Cloud_MSP_SLA_and_Commercial_Playbook.md
│   └── WC-SOP-2026-02_L3_Cloud_Engineering_and_SecOps_Troubleshooting_Guide.md
├── sql/
│   └── seed_wojtech_cloud_ops.sql                                   # Relational schema, seed data & AI Search view
└── terraform/
    ├── main.tf                                    # Private DNS, AI Search, AI Services, PEs, RBAC, Private DNS, Diagnostics
    ├── providers.tf                               # Terraform, azurerm (~> 5.11.0), random (~> 3.6.0) + OIDC backend
    └── variables.tf                               # Region validation (swedencentral), basic Search & S0 AI SKUs
```

### Key Terraform Resources (`main.tf`)

* **Private DNS Zones & Multi-VNet Links:** Creates `privatelink.search.windows.net` and `privatelink.cognitiveservices.azure.com` in `rg-network-hub` and links both zones across `vnet-hub`, `vnet-spoke-ai-data`, and `vnet-spoke-compute` (6 VNet links via `for_each = local.vnets`).
* `azurerm_search_service.ai_search`: Provisions `srch-spoke-ai-*` (`sku = "basic"`, `semantic_search_sku = "free"`, `public_network_access_enabled = false`, `local_authentication_enabled = false`, `SystemAssigned` identity).
* `azurerm_cognitive_account.ai_services`: Provisions `ais-spoke-ai-*` (`kind = "AIServices"`, `sku_name = "S0"`, `local_auth_enabled = false`, `public_network_access_enabled = false`, `network_acls { default_action = "Deny" }`, `SystemAssigned` identity).
* `azurerm_private_endpoint.pe_search` & `pe_cognitive`: Exposes `searchService` and `account` privately inside `subnet-private-endpoints` with automatic Private DNS Zone Group registration.
* `azurerm_role_assignment.search_to_adls_reader`: Grants `Storage Blob Data Reader` to `azurerm_search_service.ai_search` on `stadlsaiuky372`.
* `azurerm_monitor_diagnostic_setting.diag_search` & `diag_cognitive`: Streams `allLogs` to `law-secops-central-ktdi8h`.

---

## CI/CD Pipelines

Infrastructure deployment is automated via the multi-project GitHub Actions workflow (`.github/workflows/tf_infra_deployment.yml`), which at this stage of the portfolio contained selectable configurations for **six projects**:

1. `Project-01-AD-DC-Simulation-Entra-Cloud-Sync-Polcies`
2. `Project-03-Hub-and-Spoke`
3. `Project-04-Private-DNS-Key-Vault`
4. `Project-05-Monitoring-Sentinel`
5. `Project-06-Private-Data-Platform`
6. `Project-07-AI-RAG-Foundation`

![GitHub Actions Workflow](./photos/02-workflow.png)

### Pipeline Stages & RBAC Prerequisites

1. **Service Principal RBAC (`github-actions-terraform`):** Granted `Contributor` (inherited from subscription) and `User Access Administrator` scoped to `rg-spoke-ai-data` so Terraform can execute `azurerm_role_assignment` for the AI Search Managed Identity.
2. **Job 1: Checkov Scan & Terraform Plan (`plan`)**
   * Executes **Checkov** (`bridgecrewio/checkov-action@v12`) against `Project-07-AI-RAG-Foundation/terraform` (`soft_fail: false`).
   * *Intentional Checkov Suppressions (`skip_check`) for Project-07:* `CKV2_AZURE_22`, `CKV_AZURE_208`, `CKV_AZURE_209` (reflecting standard `basic` single-replica AI Search SKU for FinOps efficiency and Microsoft-managed keys instead of Customer-Managed Keys for lab AI Services).
   * Logs in via **OIDC**, generates `tfplan`, outputs the summary, and uploads the plan artifact.
3. **Job 2: Approve & Execute (`execute`)**
   * Waits for manual approval in the `production` environment before applying `tfplan` to `ai-rag-foundation.tfstate`.

---

## Enterprise Knowledge Base Seeding (Unstructured RAG & Structured SQL)

To prepare realistic enterprise grounding data for Copilot Studio and RAG pipelines, two complementary knowledge layers were populated for **Wojtech-Cloud Solutions**:

### 1. Unstructured RAG Documents (`stadlsaiuky372/ai-knowledge-docs`)

Created the private blob container `ai-knowledge-docs` inside ADLS Gen2 (`stadlsaiuky372`) using Entra ID user authentication and uploaded two operational governance documents:

* `WC-POL-2026-01_Wojtech_Cloud_MSP_SLA_and_Commercial_Playbook.md`: Defines managed support tiers (`Mission-Critical-24x7` 15-min P1 SLA, `Business-Pro` 60-min P1 SLA, `Developer-Standard` 240-min P1 SLA), SLA breach penalty credit calculations (`5.0%` / `2.5%`), fixed-price consulting margin floors (`40.0%`), `Delayed-Client-Blocker` standby retainer rules (`1,500 EUR/week`), and FinOps optimization guarantees.
* `WC-SOP-2026-02_L3_Cloud_Engineering_and_SecOps_Troubleshooting_Guide.md`: Standardized L3 remediation runbooks covering `NET-DNS-01` (Private Endpoint `NXDOMAIN`), `SEC-KV-02` (Key Vault `HTTP 403` surges), `DB-AUTH-03` (`SQL Error 18456` Entra-only auth), `FIN-LOG-04` (Log Analytics ingestion spikes), and `IAM-SYNC-05` (Entra Cloud Sync heartbeat timeouts).

### 2. Structured Relational Knowledge Base (`sqldb-ai-knowledge`)

Assigned `bg_adm_01@wojtech-cloud.com` (`Break Glass Account 01`) as Microsoft Entra Admin on `sql-spoke-ai-uky372` and executed the relational seed script in Query Editor to create and populate:

* **`ManagedClients`:** 6 enterprise accounts (`PayFlow FinTech Bank S.A.`, `NordicMed Diagnostics AB`, `OmniCart E-Commerce GmbH`, `LogiTrack Supply SaaS B.V.`, `PixelForge Game Studios Ltd.`, `AeroSpace Telemetry Corp.`) with support tiers, guaranteed SLAs, monthly retainers, and compliance frameworks (`DORA`, `NIS2`, `PCI-DSS v4.0`, `ISO 27001`).
* **`CloudServiceCatalog`:** 6 consulting and managed service packages (`WC-SVC-LZ01` through `WC-SVC-AKS06`) with delivery costs, standard prices, and target gross margins.
* **`CloudMigrationProjects`:** 6 active/completed engagements (`PRJ-WC-2026-01` through `PRJ-WC-2026-06`), including `Delayed-Client-Blocker` tracking.
* **`SupportEscalationTickets`:** 5 L2/L3 operational incidents (`TCK-WC-701` through `TCK-WC-705`) mapped directly to the L3 SOP runbooks, including SLA breach flags (`SLABreached = 1` on `TCK-WC-703`).
* **`vw_WojtechCloudOperations`:** Unified denormalized SQL view joining `SupportEscalationTickets` and `ManagedClients` for direct consumption by Azure AI Search indexers and Copilot Studio agents.

---

## Security & Zero-Trust Compliance

* **API Key Elimination (`local_authentication_enabled = false` / `local_auth_enabled = false`):** Both Azure AI Search and Azure AI Services disable admin/query API keys at the control plane, enforcing Microsoft Entra ID RBAC and Managed Identity authentication exclusively.
* **Complete Private Perimeter:** Public network access is disabled on both AI resources (`public_network_access_enabled = false`), and `ais-spoke-ai-*` enforces `network_acls { default_action = "Deny" }`.
* **Least-Privilege Service-to-Service RBAC:** Azure AI Search authenticates to ADLS Gen2 via its System-Assigned Managed Identity scoped strictly to `Storage Blob Data Reader` on `stadlsaiuky372`.
* **Full SIEM Telemetry:** Both `diag-aisearch-to-sentinel` and `diag-aiservices-to-sentinel` forward `allLogs` to `law-secops-central-ktdi8h`.

---

## Verification & Deployment Evidence

Complete visual verification of RBAC permissions, GitHub Actions CI/CD execution, Terraform state, ADLS Gen2 RAG document uploads, Azure SQL seeding queries, and centralized Hub Private DNS zones is stored in the `/photos` directory:

* **CI/CD, RBAC & Terraform State:**

Service Principal RBAC (`Contributor` + `User Access Administrator` on `rg-spoke-ai-data`): ![Service Principal RBAC](./photos/01-workflow-rbac.png)

Successful GitHub Actions Workflow (`Project-07-AI-RAG-Foundation/terraform`): ![GitHub Actions Workflow](./photos/02-workflow.png)

Remote Terraform State (`ai-rag-foundation.tfstate`): ![Remote Terraform State](./photos/03-tfstate.png)

* **Unstructured RAG Knowledge Base (`stadlsaiuky372/ai-knowledge-docs`):**

Private Container `ai-knowledge-docs` Creation: ![AI Knowledge Docs Container](./photos/04-ai-knowledge-docs-container.png)

Uploaded Governance & Troubleshooting Markdown Documents (`WC-POL-2026-01` & `WC-SOP-2026-02`): ![Uploaded RAG Documents](./photos/05-ai-knowledge-docs-rag-docs-upload.png)

* **Structured Knowledge Base (`sqldb-ai-knowledge`) & Hub Private DNS:**

Microsoft Entra Admin Configuration on `sql-spoke-ai-uky372`: ![SQL Server Entra Admin](./photos/06-sql-spoke-ai-entra-admin-conf.png)

Relational Schema & Seed Script Execution in Query Editor: ![SQL Seed Query Execution](./photos/07-sqldb-ai-knowledge-seed-query-execution.png)

Verification Query on `CloudMigrationProjects`: ![Query CloudMigrationProjects](./photos/08-sqldb-ai-knowledge-query-CloudMigrationProjects-table.png)

Verification Query on Unified View `vw_WojtechCloudOperations`: ![Query vw_WojtechCloudOperations](./photos/09-sqldb-ai-knowledge-query-vw_WojtechCloudOperations-view.png)

Azure SQL Database Diagnostic Settings (`diag-sqldb-to-sentinel`): ![SQL Database Diagnostic Settings](./photos/10-sqldb-ai-knowledge-diag-settings.png)

Resource Group `rg-network-hub` Showing All 6 Centralized Private DNS Zones: ![Hub Private DNS Zones](./photos/11-private-endpoints-rg-network-hub.png)

---

## Cost Optimization (FinOps)

* **Azure AI Search `basic` SKU + Free Semantic Ranker:** Uses the lowest tier supporting Private Endpoints (`basic`) paired with `semantic_search_sku = "free"` (up to 1,000 free semantic queries/month) instead of costly `Standard` (`S1`/`S2`) tiers.
* **Pay-As-You-Go Azure AI Services (`S0`):** Consumption-based billing (`S0`) incurs zero idle compute charges when embeddings or LLM completions are not actively invoked.
* **Serverless SQL Grounding (`sqldb-ai-knowledge`):** Leverages the `GP_S_Gen5_1` auto-pausing database from Project 06 so relational knowledge queries incur compute charges only during active Copilot/indexer sessions.