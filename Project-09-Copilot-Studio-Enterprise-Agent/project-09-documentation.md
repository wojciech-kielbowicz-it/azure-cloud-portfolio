# Project 09: Enterprise Copilot Studio Agent & Zero-Trust Live SQL/RAG Orchestration

![Azure](https://img.shields.io/badge/azure-%230072C6.svg?style=for-the-badge&logo=microsoftazure&logoColor=white) ![Terraform](https://img.shields.io/badge/terraform-%235835CC.svg?style=for-the-badge&logo=terraform&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white) ![Microsoft Copilot Studio](https://img.shields.io/badge/Copilot_Studio-Enterprise_Agent-742774?style=for-the-badge&logo=microsoft&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-v2.1.0_SQL_%2B_ADLS-009688?style=for-the-badge&logo=fastapi&logoColor=white)

> This project delivers the end-to-end **Wojtech-Cloud Ops Copilot**—an enterprise AI agent built in **Microsoft Copilot Studio** backed by Azure OpenAI models (`gpt-6.1-terra` and `text-embedding-ada-002`) deployed via Terraform into `ais-spoke-ai-*`, and integrated through a **Power Platform Custom Connector** (`WojtechCloudAPI`) with the Zero-Trust FastAPI backend (`app-wojtech-copilot-api-34iut3`). Using passwordless **Entra ID OAuth2 tokens (`SQL_COPT_SS_ACCESS_TOKEN`)** over Private Endpoints (`10.2.1.x`), the agent correlates unstructured SOP/SLA playbooks in ADLS Gen2 with **real-time relational operational data** in `sqldb-ai-knowledge`—proven via live database state mutation (`TCK-WC-705` updated from `Open-Investigating` to `Closed-Resolved`) immediately reflected in Copilot responses.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Cloud Architecture](#cloud-architecture)
3. [Tech Stack & Azure / Power Platform Services](#tech-stack--azure--power-platform-services)
4. [Infrastructure as Code (IaC)](#infrastructure-as-code-iac)
5. [CI/CD Pipelines](#cicd-pipelines)
6. [Backend API v2.1.0 & Passwordless SQL/ADLS Integration](#backend-api-v210--passwordless-sqladls-integration)
7. [Copilot Studio Agent & Custom Connector Configuration](#copilot-studio-agent--custom-connector-configuration)
8. [Verification & Real-Time SQL Integration Evidence](#verification--real-time-sql-integration-evidence)
9. [Cost Optimization (FinOps)](#cost-optimization-finops)

---

## Project Overview

### Business Context

Cloud Architects, L3 SecOps Engineers, and Account Managers at **Wojtech-Cloud Solutions** need an AI assistant capable of answering complex operational and commercial questions by synthesizing two distinct sources of truth:

1. **Unstructured Policy & Engineering Runbooks:** Commercial SLA playbooks (`WC-POL-2026-01`) and L3 troubleshooting SOPs (`WC-SOP-2026-02`) stored in ADLS Gen2 (`ai-knowledge-docs`).
2. **Real-Time Relational State:** Live support escalation tickets (`SupportEscalationTickets`), active migration engagements (`CloudMigrationProjects`), and client SLA tiers (`ManagedClients`) stored in Azure SQL Database (`sqldb-ai-knowledge`).

### Key Features

* **Azure AI Model Deployments via Terraform:** Provisions `gpt-copilot-enterprise` (`gpt-6.1-terra`, `GlobalStandard`, capacity `10`) for enterprise reasoning and `text-embedding-ada-002` (`Standard`, capacity `10`) for vectorizing ADLS Gen2 knowledge documents inside `ais-spoke-ai-*` (Project 07).
* **FastAPI Backend Upgrade (`v2.1.0`) with Live Azure SQL Connector:** Adds `pyodbc` with **Entra ID OAuth2 token injection** (`SQL_COPT_SS_ACCESS_TOKEN = 1256`) for `id-wojtech-copilot-api`, Serverless SQL auto-pause retry logic, `/api/v1/datalake-documents/read` for full Markdown retrieval, and `/api/v1/copilot/operations-summary` for live SQL queries over `10.2.1.6`.
* **Least-Privilege SQL Database RBAC:** Grants `db_datareader` to external Entra ID principal `[id-wojtech-copilot-api]` inside `sqldb-ai-knowledge` (`CREATE USER [id-wojtech-copilot-api] FROM EXTERNAL PROVIDER`).
* **Power Platform Custom Connector (`WojtechCloudAPI`):** Imports `wojtech-swagger.json` (OpenAPI 2.0) to expose four REST actions (`GetZeroTrustNetworkDiagnostics`, `ListDataLakeKnowledgeDocs`, `ReadDataLakeDocumentContent`, and `GetWojtechCloudOperations`) directly as Copilot Studio Tools.
* **Verified Real-Time SQL State Synchronization:** Validated across 5 end-to-end test scenarios—including updating P1 ticket `TCK-WC-705` in SQL (`Open-Investigating` $\rightarrow$ `Closed-Resolved`) and confirming that the Copilot immediately reports `0 open P1 tickets` on the next prompt.

---

## Cloud Architecture

Below is the complete architecture diagram showing the Azure OpenAI model deployments inside `ais-spoke-ai-*`, the VNet-integrated FastAPI microservice (`10.2.2.0/24`) querying both ADLS Gen2 and Azure SQL (`sqldb-ai-knowledge`) over Private Endpoints (`10.2.1.x`), and the Power Platform Custom Connector bridging Copilot Studio to the Zero-Trust API.

### Architecture Diagram (SVG)

![Azure Cloud Architecture](./diagrams/All-Resources-Diagram.svg)

### End-to-End Agent Orchestration Flow

1. **User Prompt in Copilot Studio (`Wojtech-Cloud Ops Copilot`):**
   * An engineer asks an operational or financial question (e.g., checking SLA breaches, delayed migration standby fees, or active P1 tickets).
2. **Tool Invocation via `WojtechCloudAPI` Custom Connector:**
   * Copilot Studio invokes `GetWojtechCloudOperations` (`/api/v1/copilot/operations-summary`) for live SQL state and `ReadDataLakeDocumentContent` (`/api/v1/datalake-documents/read`) for exact policy/SOP rules.
3. **Zero-Trust Private Link & Managed Identity Execution:**
   * `app-wojtech-copilot-api-34iut3` resolves `stadlsaiuky372.blob.core.windows.net` (`10.2.1.5`) and `sql-spoke-ai-uky372.database.windows.net` (`10.2.1.6`) via Hub Private DNS Zones, acquires Entra ID tokens for `id-wojtech-copilot-api`, and executes read-only queries.
4. **Grounded Synthesis & Financial/SOP Citation:**
   * The agent correlates SQL metrics with Markdown clauses, citing exact Document IDs (`WC-POL-2026-01`, `WC-SOP-2026-02`), Ticket Numbers (`TCK-WC-703`, `TCK-WC-705`), Project Codes (`PRJ-WC-2026-03`), and exact EUR penalties.

---

## Tech Stack & Azure / Power Platform Services

| Category | Technology / Service | Purpose |
| :--- | :--- | :--- |
| **Conversational AI** | Microsoft Copilot Studio | Hosts **Wojtech-Cloud Ops Copilot** agent with custom system instructions & tool orchestration |
| **Foundation Models** | Azure AI Services (`gpt-6.1-terra` & `text-embedding-ada-002`) | Enterprise reasoning & vector embedding deployments inside `ais-spoke-ai-*` |
| **Integration Layer** | Power Platform Custom Connector (`WojtechCloudAPI`) | OpenAPI 2.0 (`wojtech-swagger.json`) connector exposing 4 FastAPI endpoints as agent tools |
| **Backend Microservice** | FastAPI `v2.1.0` + `pyodbc` (`ODBC Driver 18`) | Passwordless Entra OAuth2 SQL queries & ADLS Gen2 Markdown retrieval over Private Endpoints |
| **Database & Storage** | Azure SQL Serverless (`sqldb-ai-knowledge`) & ADLS Gen2 | Live relational CRM/Ops tables (`vw_WojtechCloudOperations`) & RAG Markdown playbooks |
| **IaC & CI/CD** | Terraform (`>= 1.10.0`) & GitHub Actions (OIDC) | Declarative Cognitive Deployments (`copilot-enterprise-agent.tfstate`) with Checkov scanning |

---

## Infrastructure as Code (IaC)

The Terraform configuration is located in `Project-09-Copilot-Studio-Enterprise-Agent/terraform/`. Remote state is stored in `copilot-enterprise-agent.tfstate` inside `sttfstatewojtech2026` (`container = "tfstate"`) using Entra ID OIDC authentication (`use_azuread_auth = true`, `use_oidc = true`).

### Directory Structure

```text
Project-09-Copilot-Studio-Enterprise-Agent/
├── app/
│   ├── main.py                                    # FastAPI v2.1.0 (ADLS reader + Entra OAuth2 Azure SQL connector)
│   └── requirements.txt                           # Python dependencies including pyodbc==5.1.0
├── copilot-config/
│   ├── sample-test-prompts.md                     # 5 verification prompts & expected SQL/RAG outputs
│   ├── system-prompt.md                           # Agent persona, grounding rules & citation mandates
│   └── wojtech-swagger.json                       # Swagger 2.0 specification for Power Apps Custom Connector
├── diagrams/
│   └── All-Resources-Diagram.svg                # End-to-end Copilot Studio, AI Models, API, SQL & ADLS diagram
├── photos/                                        # Redeployment, SQL RBAC, Connector & Copilot test screenshots (01–15)
└── terraform/
    ├── main.tf                                    # azurerm_cognitive_deployment for gpt-6.1-terra & text-embedding-ada-002
    ├── providers.tf                               # Terraform & azurerm (~> 5.11.0) with OIDC remote backend
    └── variables.tf                               # Region validation (swedencentral)
```

### Key Terraform Resources (`main.tf`)

* `data.azurerm_resources.ai_services`: Discovers the existing Azure AI Services multi-service account (`ais-spoke-ai-rcrt5f`) provisioned in Project 07 inside `rg-spoke-ai-data`.
* `azurerm_cognitive_deployment.gpt_copilot`: Deploys `gpt-copilot-enterprise` (`format = "OpenAI"`, `name = "gpt-6.1-terra"`, `version = "2026-10-26"`, `sku = "GlobalStandard"`, `capacity = 10`).
* `azurerm_cognitive_deployment.text_embedding`: Deploys `text-embedding-ada-002` (`format = "OpenAI"`, `name = "text-embedding-ada-002"`, `version = "2"`, `sku = "Standard"`, `capacity = 10`).

---

## CI/CD Pipelines

Infrastructure deployment is automated via the multi-project GitHub Actions workflow (`.github/workflows/tf_infra_deployment.yml`), which at this stage of the portfolio contained selectable configurations for **eight projects**:

1. `Project-01-AD-DC-Simulation-Entra-Cloud-Sync-Polcies`
2. `Project-03-Hub-and-Spoke`
3. `Project-04-Private-DNS-Key-Vault`
4. `Project-05-Monitoring-Sentinel`
5. `Project-06-Private-Data-Platform`
6. `Project-07-AI-RAG-Foundation`
7. `Project-08-Secure-Compute-App-Platform`
8. `Project-09-Copilot-Studio-Enterprise-Agent`

![GitHub Actions Workflow](./photos/03-workflow.png)

### Pipeline Stages & Checkov Governance

1. **Job 1: Checkov Scan & Terraform Plan (`plan`)**
   * Executes **Checkov** (`bridgecrewio/checkov-action@v12`) against `Project-09-Copilot-Studio-Enterprise-Agent/terraform` (`soft_fail: false`).
   * *Zero Checkov Suppressions Required for Project-09:* `azurerm_cognitive_deployment` resources pass all Checkov security checks cleanly with zero `skip_check` overrides needed.
   * Authenticates via **OIDC**, generates `tfplan`, publishes the plan summary, and uploads the artifact.
2. **Job 2: Approve & Execute (`execute`)**
   * Requires manual approval in the `production` environment before deploying the AI models and updating `copilot-enterprise-agent.tfstate`.

---

## Backend API v2.1.0 & Passwordless SQL/ADLS Integration

To support real-time relational queries alongside ADLS Gen2 document retrieval, `app/main.py` was upgraded to `v2.1.0` (adding `pyodbc==5.1.0`) and redeployed via Kudu (`az webapp deploy`).

### Passwordless SQL Authentication & Database RBAC

1. **External Entra ID Principal in `sqldb-ai-knowledge`:**

   ```sql
   CREATE USER [id-wojtech-copilot-api] FROM EXTERNAL PROVIDER;
   ALTER ROLE db_datareader ADD MEMBER [id-wojtech-copilot-api];
   ```
2. **ODBC Token Injection (`get_sql_connection()`):**
   * Acquires an Entra ID token for `https://database.windows.net/.default` using `DefaultAzureCredential(managed_identity_client_id=CLIENT_ID)`, encodes it as `UTF-16-LE`, and passes it via `SQL_COPT_SS_ACCESS_TOKEN (1256)` to `ODBC Driver 18 for SQL Server` with a 3-attempt retry loop to gracefully handle Serverless SQL auto-pause wake-up.

### Exposed OpenAPI Actions (`wojtech-swagger.json`)

| Operation ID | Method & Path | Description |
| :--- | :--- | :--- |
| `GetZeroTrustNetworkDiagnostics` | `GET /api/v1/network-diagnostics` | Verifies private DNS resolution (`10.2.1.5`, `10.2.1.7`, `10.2.1.6`) via `168.63.129.16`. |
| `ListDataLakeKnowledgeDocs` | `GET /api/v1/datalake-documents` | Lists Markdown documents in `stadlsaiuky372/ai-knowledge-docs`. |
| `ReadDataLakeDocumentContent` | `GET /api/v1/datalake-documents/read` | Downloads and returns full Markdown content of `WC-POL-2026-01` or `WC-SOP-2026-02`. |
| `GetWojtechCloudOperations` | `GET /api/v1/copilot/operations-summary` | Queries `vw_WojtechCloudOperations` and `CloudMigrationProjects` in `sqldb-ai-knowledge`. |

---

## Copilot Studio Agent & Custom Connector Configuration

* **Custom Connector (`WojtechCloudAPI`):** Created in Power Apps (`make.powerapps.com`) by importing `copilot-config/wojtech-swagger.json` pointing to `https://app-wojtech-copilot-api-34iut3.azurewebsites.net`.
* **System Instructions (`copilot-config/system-prompt.md`):** Configures **Wojtech-Cloud Ops Copilot** to combine unstructured ADLS Gen2 Markdown playbooks with live SQL operational data, strictly citing Document IDs, Ticket Numbers, Project Codes, and exact EUR financial penalties.

---

## Verification & Real-Time SQL Integration Evidence

Complete visual verification of Kudu redeployment, SQL RBAC setup, GitHub Actions CI/CD, Power Platform Custom Connector setup, and 5 multi-step Copilot Studio test queries—including real-time SQL state mutation verification—is stored in `/photos`:

* **Backend Redeployment, SQL RBAC & Terraform CI/CD:**

Kudu Zip Redeployment of FastAPI `v2.1.0` (`pyodbc` + SQL Endpoint): ![Kudu App Redeployment](./photos/01-kudo-app-redeployment.png)

Azure SQL Query Editor Granting `db_datareader` to `id-wojtech-copilot-api`: ![SQL Database RBAC Role Assignment](./photos/02-sqldb-ai-knowledge-dbreader-role-for-app-wojtech-copilot-apipng.png)

GitHub Actions Workflow (`Project-09-Copilot-Studio-Enterprise-Agent/terraform`): ![GitHub Actions Workflow](./photos/03-workflow.png)

Remote Terraform State (`copilot-enterprise-agent.tfstate`): ![Remote Terraform State](./photos/04-tfstate.png)

* **Power Platform Custom Connector & Copilot Studio Configuration:**

Copilot Studio System Prompt & Instructions (`Wojtech-Cloud Ops Copilot`): ![Copilot System Prompt](./photos/05-wojtech-cloud-ops-copilot-system-prompt.png)

Power Apps Custom Connector General Configuration (`WojtechCloudAPI`): ![Power Apps Connector Config](./photos/06-power-apps-conector-config.png)

Power Apps Custom Connector Actions Definition (4 OpenAPI Operations): ![Power Apps Connector Definition](./photos/07-power-apps-connector-definition.png)

Copilot Studio Agent Tools Binding (`List`, `Read`, `Diagnostics`, `Live SQL Summary`): ![Copilot System Config](./photos/08-wojtech-cloud-ops-copilot-system-config.png)

* **End-to-End Agent Test Queries & Real-Time SQL Database Verification:**

Test Query 1 — SLA Breach Detection (`TCK-WC-703`) & Penalty Calculation (`237.50 EUR` per `WC-POL-2026-01`): ![Copilot Test Query 1](./photos/09-wojtech-cloud-ops-copilot-test-query-1.png)

Test Query 2 — Client-Blocked Migration (`PRJ-WC-2026-03`) & Standby Fee Policy (`1,500 EUR/week`): ![Copilot Test Query 2](./photos/10-wojtech-cloud-ops-copilot-test-query-2.png)

Test Query 3 — SQL Error `18456` Resolution (`TCK-WC-704`) & T-SQL Runbook (`WC-SOP-2026-02` / `DB-AUTH-03`): ![Copilot Test Query 3](./photos/11-wojtech-cloud-ops-copilot-test-query-3.png)

Test Query 4 (Before SQL Update) — Active P1 Ticket Triage (`TCK-WC-705` `Open-Investigating` + `IAM-SYNC-05` Runbook): ![Copilot Test Query 4](./photos/12-wojtech-cloud-ops-copilot-test-query-4.png)

Test Query 5 — Live Private DNS & VNet Diagnostics (`10.2.1.5`, `10.2.1.7`, `10.2.1.6` via `168.63.129.16`): ![Copilot Test Query 5](./photos/13-wojtech-cloud-ops-copilot-test-query-5.png)

Real-Time SQL Database Update (`UPDATE SupportEscalationTickets SET Status = 'Closed-Resolved' WHERE TicketNumber = 'TCK-WC-705'`): ![SQL Ticket Status Update](./photos/14-sqldb-ai-knowledge-ticket-status-update.png)

Test Query 4 (After SQL Update) — Real-Time SQL Verification Confirming `0 open P1 tickets` and `TCK-WC-705` Transition to `Closed-Resolved`: ![Copilot Test Query 4 After SQL State Update](./photos/15-wojtech-cloud-ops-copilot-test-query-4-after-ticket-state-update.png)

---

## Cost Optimization (FinOps)

* **Pay-As-You-Go Token Consumption (`GlobalStandard` / `Standard`):** Deploying `gpt-6.1-terra` and `text-embedding-ada-002` with `capacity = 10` (10K TPM) on existing `ais-spoke-ai-rcrt5f` incurs zero idle compute fees—billing strictly per API token processed.
* **Serverless SQL Resilience (`GP_S_Gen5`):** Built-in 3-attempt retry logic in `app/main.py` allows `sqldb-ai-knowledge` to remain in cost-saving auto-pause mode during idle periods without failing Copilot Studio tool calls upon wake-up.