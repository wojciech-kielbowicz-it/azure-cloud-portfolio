# Project 08: Zero-Trust Secure Compute & App Platform (VNet-Integrated Linux Web App & FastAPI Copilot Backend)

![Azure](https://img.shields.io/badge/azure-%230072C6.svg?style=for-the-badge&logo=microsoftazure&logoColor=white) ![Terraform](https://img.shields.io/badge/terraform-%235835CC.svg?style=for-the-badge&logo=terraform&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-Python_3.12-009688?style=for-the-badge&logo=fastapi&logoColor=white) ![Checkov](https://img.shields.io/badge/Checkov-Security_Scan-success?style=for-the-badge)

> This project establishes a Zero-Trust PaaS compute and API hosting layer inside `rg-spoke-ai-data` (`swedencentral`). Deployed via Terraform and GitHub Actions (OIDC), it provisions a Linux App Service Plan (`asp-wojtech-ai-*`, `B1` SKU) and a VNet-integrated Python 3.12 Linux Web App (`app-wojtech-copilot-api-*`) hosting the **Wojtech-Cloud Enterprise Zero Trust & Copilot API** (FastAPI). Outbound traffic is forced through `subnet-appservice-integration` (`10.2.2.0/24`, `vnet_route_all_enabled = true`) to reach ADLS Gen2, Azure SQL, Key Vault, and AI Services strictly over Private Endpoints (`10.2.1.0/24`), while inbound traffic is isolated via a Private Endpoint (`pe-webapp-copilot-api`) and centralized Private DNS Zone (`privatelink.azurewebsites.net`). Authentication to downstream data stores is 100% passwordless using a **User-Assigned Managed Identity** (`id-wojtech-copilot-api`).

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Cloud Architecture](#cloud-architecture)
3. [Tech Stack & Azure Services](#tech-stack--azure-services)
4. [Infrastructure as Code (IaC)](#infrastructure-as-code-iac)
5. [CI/CD Pipelines](#cicd-pipelines)
6. [FastAPI Microservice & Deployment Workflow](#fastapi-microservice--deployment-workflow)
7. [Security & Zero-Trust Compliance](#security--zero-trust-compliance)
8. [Verification & Deployment Evidence](#verification--deployment-evidence)
9. [Cost Optimization (FinOps)](#cost-optimization-finops)

---

## Project Overview

### Business Context

Enterprise AI agents (such as Microsoft Copilot Studio) require a secure middleware API layer to query private enterprise knowledge bases, inspect operational databases, and verify network routing without exposing backend PaaS services to the public internet or embedding static credentials in application settings. This project builds that compute foundation by combining bi-directional VNet integration (Regional VNet Integration for outbound calls + Private Endpoint for inbound calls), passwordless User-Assigned Managed Identity RBAC, and centralized Sentinel diagnostics.

### Key Features

* **Bi-Directional Zero-Trust App Service Networking:**
  * *Outbound:* Integrated with `subnet-appservice-integration` (`10.2.2.0/24`, delegated to `Microsoft.Web/serverFarms`) with `vnet_route_all_enabled = true` and `WEBSITE_DNS_SERVER = 168.63.129.16`, forcing all API outbound traffic through the VNet and resolving Hub Private DNS zones.
  * *Inbound:* Disables public internet access (`public_network_access_enabled = false`) and exposes the Web App privately via `pe-webapp-copilot-api` (`subresource_names = ["sites"]`) inside `subnet-private-endpoints` (`10.2.1.0/24`).
* **Centralized Hub Private DNS (`privatelink.azurewebsites.net`):** Adds the 7th centralized Private DNS Zone to `rg-network-hub` and links it across `vnet-hub`, `vnet-spoke-ai-data`, and `vnet-spoke-compute`.
* **Passwordless User-Assigned Managed Identity (`id-wojtech-copilot-api`):** Eliminates connection strings and storage account keys by assigning `Storage Blob Data Reader` on ADLS Gen2 (`stadlsaiuky372`, Project 06) and `Key Vault Secrets User` on Key Vault (`kv-spoke-ai-*`, Project 04).
* **FastAPI Enterprise Microservice (`app/main.py`):** Exposes `/health`, `/api/v1/network-diagnostics` (live DNS resolution verification against `10.2.1.5`, `10.2.1.6`, `10.2.1.7`), and `/api/v1/datalake-documents` (passwordless listing of RAG documents in `ai-knowledge-docs`).

---

## Cloud Architecture

Below is the complete architecture diagram illustrating how the VNet-integrated Linux Web App connects outbound via `subnet-appservice-integration` (`10.2.2.0/24`), resolves FQDNs via Hub Private DNS Zones, reaches ADLS Gen2/SQL/Key Vault over `subnet-private-endpoints` (`10.2.1.0/24`), and streams logs to Microsoft Sentinel.

### Architecture Diagram (SVG)

![Azure Cloud Architecture](./diagrams/All-Resources-Diagram.svg)

### End-to-End Request & Routing Flow

1. **Cross-Project Infrastructure Discovery (`data` sources):**
   * Reads `rg-network-hub`, `rg-spoke-ai-data`, `rg-spoke-compute`, all three VNets, `subnet-private-endpoints` (`10.2.1.0/24`), and `subnet-appservice-integration` (`10.2.2.0/24`) from Project 03.
   * Reads `law-secops-central-ktdi8h` from Project 05, plus existing Key Vault (Project 04), ADLS Gen2 Storage Account (Project 06), and Azure SQL Server (Project 06) via `azurerm_resources`.
2. **Outbound Private DNS & VNet Routing:**
   * When FastAPI queries `stadlsaiuky372.blob.core.windows.net`, `stadlsaiuky372.dfs.core.windows.net`, or `sql-spoke-ai-uky372.database.windows.net`, traffic leaves via `10.2.2.0/24`, queries Azure DNS (`168.63.129.16`), resolves to `10.2.1.5`, `10.2.1.7`, and `10.2.1.6` respectively, and traverses the private backbone.
3. **Inbound Private Access & Telemetry:**
   * Clients inside peered VNets resolve `app-wojtech-copilot-api-34iut3.azurewebsites.net` via `privatelink.azurewebsites.net` to its Private Endpoint IP in `10.2.1.0/24`.
   * Diagnostic setting `diag-webapp-to-sentinel` streams `allLogs` to `law-secops-central-ktdi8h`.

---

## Tech Stack & Azure Services

| Category | Technology / Azure Service | Purpose |
| :--- | :--- | :--- |
| **Cloud Provider** | Microsoft Azure (`swedencentral`) | Primary cloud hosting region enforced by Azure Policy |
| **Compute & PaaS** | Azure App Service (`B1` Linux, Python 3.12) | Hosts `app-wojtech-copilot-api-34iut3` with VNet Integration & Private Endpoint |
| **Application Framework** | FastAPI (`0.115.0`) & Uvicorn (`0.30.6`) | High-performance Python REST API with OpenAPI `/docs` swagger UI |
| **Identity & RBAC** | User-Assigned Managed Identity (`id-wojtech-copilot-api`) | Passwordless authentication to ADLS Gen2 (`Storage Blob Data Reader`) & Key Vault |
| **Private Networking** | Regional VNet Integration + Private Link + Private DNS | Outbound `10.2.2.0/24` routing, inbound `10.2.1.0/24` PE, `privatelink.azurewebsites.net` |
| **SIEM Integration** | Azure Monitor Diagnostic Settings & Sentinel | Streams HTTP, Console, Application & Audit logs (`diag-webapp-to-sentinel`) |
| **IaC & State** | Terraform (`>= 1.10.0`, `azurerm`, `random`) | Declarative provisioning with remote OIDC state (`compute-app-platform.tfstate`) |
| **CI/CD & Security** | GitHub Actions & Checkov | Static IaC security scanning, plan artifact review, and gated `production` deployment |

---

## Infrastructure as Code (IaC)

The Terraform configuration is located in `Project-08-Secure-Compute-App-Platform/terraform/`. Remote state is stored in `compute-app-platform.tfstate` inside `sttfstatewojtech2026` (`container = "tfstate"`) using Entra ID OIDC authentication (`use_azuread_auth = true`, `use_oidc = true`).

### Directory Structure

```text
Project-08-Secure-Compute-App-Platform/
├── app/
│   ├── main.py                                    # FastAPI microservice (health, network-diagnostics, datalake-documents)
│   └── requirements.txt                           # Python dependencies (fastapi, uvicorn, azure-identity, azure-storage-blob)
├── diagrams/
│   └── All-Resources-Diagram.svg                # End-to-end Compute, AI/RAG & Hub-Spoke diagram
├── photos/                                        # Deployment, Kudu zip-deploy & API verification screenshots (01–10)
└── terraform/
    ├── main.tf                                    # App Service Plan, Linux Web App, UAMI, RBAC, PE, Private DNS, Diagnostic
    ├── providers.tf                               # Terraform, azurerm (~> 5.11.0), random (~> 3.6.0) + OIDC backend
    └── variables.tf                               # Region validation (swedencentral) and B1 App Service Plan SKU
```

### Key Terraform Resources (`main.tf`)

* `azurerm_private_dns_zone.dns_webapp` & `azurerm_private_dns_zone_virtual_network_link.link_webapp`: Creates `privatelink.azurewebsites.net` in `rg-network-hub` and links it across `vnet-hub`, `vnet-spoke-ai-data`, and `vnet-spoke-compute`.
* `azurerm_user_assigned_identity.app_identity`: Provisions `id-wojtech-copilot-api` in `rg-spoke-ai-data`.
* `azurerm_role_assignment.app_to_adls_reader` & `app_to_kv_secrets`: Grants `Storage Blob Data Reader` on `stadlsaiuky372` and `Key Vault Secrets User` on `kv-spoke-ai-*` to `id-wojtech-copilot-api`.
* `azurerm_service_plan.asp_ai`: Provisions Linux App Service Plan `asp-wojtech-ai-34iut3` (`sku_name = "B1"`).
* `azurerm_linux_web_app.webapp_copilot_api`: Provisions `app-wojtech-copilot-api-34iut3` with `https_only = true`, `public_network_access_enabled = false`, `virtual_network_subnet_id = subnet-appservice-integration`, `vnet_route_all_enabled = true`, `ftps_state = "Disabled"`, disabled FTP/WebDeploy basic auth, and injected environment variables (`AZURE_CLIENT_ID`, `ADLS_ACCOUNT_NAME`, `SQL_SERVER_FQDN`, `TARGET_SQL_DB`, `WEBSITE_DNS_SERVER = 168.63.129.16`, `SCM_DO_BUILD_DURING_DEPLOYMENT = true`).
* `azurerm_private_endpoint.pe_webapp`: Exposes `sites` subresource in `subnet-private-endpoints` (`10.2.1.0/24`) with automatic Private DNS registration.
* `azurerm_monitor_diagnostic_setting.diag_webapp`: Streams `allLogs` to `law-secops-central-ktdi8h`.

---

## CI/CD Pipelines

Infrastructure deployment is automated via the multi-project GitHub Actions workflow (`.github/workflows/tf_infra_deployment.yml`), which at this stage of the portfolio contained selectable configurations for **seven projects**:

1. `Project-01-AD-DC-Simulation-Entra-Cloud-Sync-Polcies`
2. `Project-03-Hub-and-Spoke`
3. `Project-04-Private-DNS-Key-Vault`
4. `Project-05-Monitoring-Sentinel`
5. `Project-06-Private-Data-Platform`
6. `Project-07-AI-RAG-Foundation`
7. `Project-08-Secure-Compute-App-Platform`

![GitHub Actions Workflow](./photos/01-workflow.png)

### Pipeline Stages & Checkov Governance

1. **Job 1: Checkov Scan & Terraform Plan (`plan`)**
   * Executes **Checkov** (`bridgecrewio/checkov-action@v12`) against `Project-08-Secure-Compute-App-Platform/terraform` (`soft_fail: false`).
   * *Intentional Checkov Suppressions (`skip_check`) for Project-08:* `CKV_AZURE_13`, `CKV_AZURE_88`, `CKV_AZURE_211`, `CKV_AZURE_212`, `CKV_AZURE_213`, `CKV_AZURE_214`, `CKV_AZURE_225`, `CKV2_AZURE_31` (reflecting `B1` single-instance App Service SKU for FinOps efficiency and Entra-managed application authentication rather than App Service EasyAuth).
   * Authenticates via **OIDC**, generates `tfplan`, publishes the plan summary, and uploads the plan artifact.
2. **Job 2: Approve & Execute (`execute`)**
   * Requires manual approval in the `production` environment before applying `tfplan` to `compute-app-platform.tfstate`.

---

## FastAPI Microservice & Deployment Workflow

The backend microservice (`Project-08-Secure-Compute-App-Platform/app/main.py`) is packaged as `app.zip` (`main.py` + `requirements.txt`) and deployed via Azure CLI Kudu Zip Deploy (`az webapp deploy --resource-group rg-spoke-ai-data --name app-wojtech-copilot-api-34iut3 --src-path app.zip --type zip`) with `SCM_DO_BUILD_DURING_DEPLOYMENT=true` installing dependencies and launching `uvicorn main:app --host 0.0.0.0 --port 8000`.

### API Endpoints

| Method | Endpoint | Purpose & Zero-Trust Verification |
| :--- | :--- | :--- |
| `GET` | `/health` | Returns service health status, VNet integration context, and `User-Assigned Managed Identity` Client ID. |
| `GET` | `/api/v1/network-diagnostics` | Resolves ADLS Blob, ADLS DFS, and Azure SQL FQDNs using `168.63.129.16` to prove private IP resolution (`10.2.1.5`, `10.2.1.7`, `10.2.1.6`). |
| `GET` | `/api/v1/datalake-documents` | Authenticates via `DefaultAzureCredential(managed_identity_client_id=CLIENT_ID)` to list Markdown playbooks inside `stadlsaiuky372/ai-knowledge-docs`. |

---

## Security & Zero-Trust Compliance

* **Zero Public Ingress & Forced Private Egress:** `public_network_access_enabled = false` blocks all direct internet requests to `app-wojtech-copilot-api-34iut3`, while `vnet_route_all_enabled = true` ensures every outbound call routes through `10.2.2.0/24` into the Hub-and-Spoke private network.
* **Disabled Legacy Publishing Protocols:** `ftps_state = "Disabled"`, `ftp_publish_basic_authentication_enabled = false`, and `webdeploy_publish_basic_authentication_enabled = false` eliminate password-based deployment endpoints.
* **TLS 1.2 & HTTPS Enforcement:** Enforces `https_only = true`, `minimum_tls_version = "1.2"`, `http2_enabled = true`, and optional client certificates (`client_certificate_enabled = true`).
* **Passwordless Data Plane Access:** Uses `id-wojtech-copilot-api` (`UserAssigned` Managed Identity) with least-privilege RBAC (`Storage Blob Data Reader` and `Key Vault Secrets User`)—zero secrets or SAS tokens stored in App Settings.

---

## Verification & Deployment Evidence

Complete visual verification of GitHub Actions CI/CD execution, Terraform state, App Service properties, Kudu deployment, live FastAPI Swagger verification of Private DNS resolution (`10.2.1.5` / `10.2.1.6` / `10.2.1.7`), passwordless ADLS Gen2 document listing, and Sentinel diagnostics is stored in the `/photos` directory:

* **CI/CD, Terraform State & Web App Configuration:**

Successful GitHub Actions Workflow (`Project-08-Secure-Compute-App-Platform/terraform`): ![GitHub Actions Workflow](./photos/01-workflow.png)

Remote Terraform State (`compute-app-platform.tfstate`): ![Remote Terraform State](./photos/02-tfstate.png)

Linux Web App Properties (`app-wojtech-copilot-api-34iut3`, Python 3.12, VNet Integration & PE): ![Web App Properties](./photos/03-app-wojtech-copilot-api-prop.png)

Web App Environment Variables (`AZURE_CLIENT_ID`, `ADLS_ACCOUNT_NAME`, `SQL_SERVER_FQDN`, `WEBSITE_DNS_SERVER`): ![Web App Environment Variables](./photos/09-app-wojtech-copilot-api-env-variables.png)

* **Deployment & Live Zero-Trust API Verification:**

Kudu Zip Deployment via Azure CLI (`az webapp deploy`): ![Kudu App Deployment](./photos/04-kudu-app-deployment.png)

FastAPI Swagger UI Overview (`/docs`): ![FastAPI Swagger Overview](./photos/05-web-app-overview.png)

Live Cross-Spoke Private DNS Verification (`/api/v1/network-diagnostics` -> `10.2.1.5`, `10.2.1.7`, `10.2.1.6`): ![DNS Routing Verification](./photos/06-dns-routing-verification.png)

Live Passwordless ADLS Gen2 Document Retrieval (`/api/v1/datalake-documents`): ![AI Knowledge Docs Integration](./photos/07-ai-knowledge-docs-integration.png)

* **SIEM Logging & Cross-Project RBAC:**

Web App Diagnostic Settings Streaming to Microsoft Sentinel (`diag-webapp-to-sentinel`): ![Web App Diagnostic Settings](./photos/08-app-wojtech-copilot-api-diag-settings.png)

ADLS Gen2 IAM Verification (`Storage Blob Data Reader` RBAC Assignment): ![Storage Account RBAC Verification](./photos/10-azure-search-rbac-on-storage-account.png)

---

## Cost Optimization (FinOps)

* **Linux App Service Plan `B1` Tier:** Selected the `B1` Basic Linux SKU (`zone_balancing_enabled = false`), which is the most cost-effective tier supporting both **Regional VNet Integration** and **Inbound Private Endpoints**, avoiding the high fixed cost of `PremiumV3` (`P1v3`) plans.
* **Lightweight FastAPI Runtime:** Python 3.12 with `uvicorn` runs comfortably within `B1` memory/CPU limits while handling concurrent Copilot Studio webhook and RAG retrieval calls.