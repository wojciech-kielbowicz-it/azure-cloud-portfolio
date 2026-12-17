# Project 05: Centralized Log Analytics, Microsoft Sentinel SIEM & Threat Detection

![Azure](https://img.shields.io/badge/azure-%230072C6.svg?style=for-the-badge&logo=microsoftazure&logoColor=white) ![Terraform](https://img.shields.io/badge/terraform-%235835CC.svg?style=for-the-badge&logo=terraform&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white) ![Microsoft Sentinel](https://img.shields.io/badge/Microsoft_Sentinel-SIEM-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white) ![Checkov](https://img.shields.io/badge/Checkov-Security_Scan-success?style=for-the-badge)

> This project establishes the centralized observability and Security Information and Event Management (SIEM) plane for the `Wojtech-Cloud` enterprise landing zone in `swedencentral`. Deployed via Terraform and GitHub Actions (OIDC), it provisions a central **Log Analytics Workspace** (`law-secops-central-*`), onboards **Microsoft Sentinel**, streams network telemetry (`allLogs`) from all Hub and Spoke NSGs, integrates **Azure Key Vault** audit diagnostics and **Azure Activity** logs via Azure Policy, and configures a custom KQL Scheduled Analytics Rule validated with the **Azure Copilot Observability Agent**.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Cloud Architecture](#cloud-architecture)
3. [Tech Stack & Azure Services](#tech-stack--azure-services)
4. [Infrastructure as Code (IaC)](#infrastructure-as-code-iac)
5. [CI/CD Pipelines](#cicd-pipelines)
6. [SIEM Ingestion & KQL Analytics Rule](#siem-ingestion--kql-analytics-rule)
7. [Security & Compliance](#security--compliance)
8. [Verification & Deployment Evidence](#verification--deployment-evidence)
9. [Cost Optimization (FinOps)](#cost-optimization-finops)

---

## Project Overview

### Business Context

Without centralized log aggregation and automated threat detection, security events across segmented networks (Project 03) and zero-trust secret stores (Project 04) remain siloed and invisible to SecOps teams. This project builds a dedicated SecOps resource group (`rg-secops-monitoring`) hosting a central **Log Analytics Workspace** integrated with **Microsoft Sentinel**, establishing real-time visibility into NSG flow/rule events, subscription-level control-plane operations, and unauthorized Key Vault access attempts (`HTTP 403 Forbidden`).

### Key Features

* **Centralized SIEM Foundation (`rg-secops-monitoring`):** Provisions `law-secops-central-ktdi8h` (`PerGB2018` SKU, 30-day retention) and activates **Microsoft Sentinel** (`azurerm_sentinel_log_analytics_workspace_onboarding`).
* **Cross-Project Network Telemetry Ingestion:** Dynamically references `nsg-hub-baseline`, `nsg-spoke-ai-baseline`, and `nsg-spoke-compute-baseline` from Project 03 via `data` sources and routes `allLogs` to Sentinel.
* **Key Vault & Subscription Activity Connectors:** Streams `audit` logs and `All Metrics` from `kv-spoke-ai-e425jd` (`diag-kv-audit-to-sentinel`) and enforces subscription-wide **Azure Activity** log streaming via Azure Policy (`Configure Azure Activity logs to stream to specified Log Analytics workspace`).
* **Proactive KQL Threat Detection & AI-Assisted Hunting:** Implements a scheduled Sentinel Analytics Rule detecting failed or forbidden (`HttpStatusCode >= 400`) Key Vault operations and verifies telemetry ingestion using the **Observability Agent** in Log Analytics.

---

## Cloud Architecture

Below is the architecture diagram illustrating the centralized Log Analytics Workspace and Microsoft Sentinel instance ingesting telemetry from Hub-and-Spoke NSGs, Key Vault, and subscription Activity Logs in `swedencentral`.

### Architecture Diagram (SVG)

![Azure Cloud Architecture](./diagrams/All-Resources-Diagram.svg)

### Telemetry & Detection Pipeline

1. **SecOps Control Plane (`rg-secops-monitoring`):**
   * **Log Analytics Workspace** (`law-secops-central-ktdi8h`) acts as the unified data lake (`Env = "SecOps"`, `Role = "Logs"`).
   * **Microsoft Sentinel** sits on top of the workspace to correlate events, evaluate scheduled KQL rules, and generate security incidents.
2. **Data Collection & Diagnostic Connectors:**
   * **Network Security Groups (Terraform-managed):** `diag-nsg-hub-to-law`, `diag-nsg-spoke-ai-to-law`, and `diag-nsg-spoke-compute-to-law` forward all NSG diagnostic categories (`allLogs`).
   * **Azure Key Vault (`kv-spoke-ai-e425jd`):** Diagnostic setting `diag-kv-audit-to-sentinel` streams `Audit Logs` and `All Metrics` into `AzureDiagnostics`.
   * **Subscription Control Plane (`Cloud-Portfolio`):** Policy-driven remediation automatically connects Azure Activity logs to `law-secops-central-ktdi8h`.
3. **Detection & Investigation:**
   * Scheduled KQL rule parses `AzureDiagnostics` for `MICROSOFT.KEYVAULT` failures (`ResultType != "Success" or HttpStatusCode >= 400`).
   * Validated against a real blocked `SecretList` request (`HTTP 403 Forbidden` from external IP `37.248.173.199`).

---

## Tech Stack & Azure Services

| Category | Technology / Azure Service | Purpose |
| :--- | :--- | :--- |
| **Cloud Provider** | Microsoft Azure (`swedencentral`) | Primary cloud hosting region enforced by Azure Policy |
| **SIEM & SOAR** | Microsoft Sentinel | Cloud-native SIEM for security analytics, hunting, and incident response |
| **Log Aggregation** | Azure Log Analytics Workspace (`PerGB2018`) | Central repository for platform, diagnostic, and security logs (30-day retention) |
| **Telemetry Connectors** | Azure Monitor Diagnostic Settings & Azure Policy | Streams NSG `allLogs`, Key Vault `audit` logs, and subscription `Azure Activity` logs |
| **Query & AI Hunting** | Kusto Query Language (KQL) & Observability Agent | Custom scheduled detection rules and natural-language log investigation |
| **IaC & State** | Terraform (`>= 1.10.0`, `azurerm`, `random`) | Declarative SIEM deployment with remote OIDC state (`monitoring-sentinel.tfstate`) |
| **CI/CD & Security** | GitHub Actions & Checkov | Static IaC security scanning, plan artifact review, and gated `production` deployment |

---

## Infrastructure as Code (IaC)

The Terraform configuration is located in `Project-05-Monitoring-Sentinel/terraform/`. Remote state is isolated in `monitoring-sentinel.tfstate` inside the `sttfstatewojtech2026` storage account (`container = "tfstate"`) using Entra ID OIDC authentication (`use_azuread_auth = true`, `use_oidc = true`).

### Directory Structure

```text
Project-05-Monitoring-Sentinel/
├── diagrams/
│   └── All-Resources-Diagram.svg  # Centralized Sentinel & telemetry topology diagram
├── photos/                          # Deployment & verification screenshots (01–06)
└── terraform/
    ├── main.tf                      # NSG data sources, RG, Log Analytics, Sentinel onboarding, Diagnostic Settings
    ├── providers.tf                 # Terraform, azurerm (~> 5.11.0), random (~> 3.6.0) + OIDC backend
    └── variables.tf                 # Region validation (swedencentral), LAW SKU & retention validation (30–730 days)
```

### Key Terraform Resources (`main.tf`)

* **Cross-Project NSG Data Sources:** Queries `rg-network-hub`, `rg-spoke-ai-data`, and `rg-spoke-compute` along with `nsg-hub-baseline`, `nsg-spoke-ai-baseline`, and `nsg-spoke-compute-baseline` deployed in Project 03.
* `azurerm_resource_group.rg_secops`: Creates `rg-secops-monitoring` in `swedencentral` with tags `Env = "SecOps"` and `Role = "SIEM-Monitoring"`.
* `random_string.law_suffix` & `azurerm_log_analytics_workspace.law_central`: Provisions `law-secops-central-ktdi8h` with `sku = "PerGB2018"` and `retention_in_days = 30`.
* `azurerm_sentinel_log_analytics_workspace_onboarding.sentinel`: Onboards `law-secops-central-ktdi8h` to Microsoft Sentinel (`customer_managed_key_enabled = false`).
* `azurerm_monitor_diagnostic_setting.diag_nsg_*`: Attaches three diagnostic settings (`diag-nsg-hub-to-law`, `diag-nsg-spoke-ai-to-law`, `diag-nsg-spoke-compute-to-law`) streaming `allLogs` to the central workspace.

---

## CI/CD Pipelines

Infrastructure deployment is automated via the multi-project GitHub Actions workflow (`.github/workflows/tf_infra_deployment.yml`), which at this stage of the portfolio contained selectable configurations for **four projects**:

1. `Project-01-AD-DC-Simulation-Entra-Cloud-Sync-Polcies`
2. `Project-03-Hub-and-Spoke`
3. `Project-04-Private-DNS-Key-Vault`
4. `Project-05-Monitoring-Sentinel`

![GitHub Actions Workflow](./photos/01-workflow.png)

### Pipeline Stages

1. **Job 1: Checkov Scan & Terraform Plan (`plan`)**
   * Checks out the repository and executes **Checkov** (`bridgecrewio/checkov-action@v12`) targeting `Project-05-Monitoring-Sentinel/terraform` (`soft_fail: false`).
   * *Intentional Checkov Suppression (`skip_check`) for Project-05:*
     * `CKV_AZURE_212`: Accommodates lab Log Analytics Workspace configuration without dedicated Customer-Managed Keys (CMK) or Dedicated Clusters (`customer_managed_key_enabled = false`), avoiding enterprise commitment tier costs.
   * Authenticates via **OIDC** (`azure/login@v2`), runs `terraform init` and `terraform plan -out=tfplan`, publishes the plan to `$GITHUB_STEP_SUMMARY`, and uploads the `tfplan` artifact.
2. **Job 2: Approve & Execute (`execute`)**
   * Enforces a manual approval gate via the GitHub `production` environment before applying `tfplan` to `monitoring-sentinel.tfstate`.

---

## SIEM Ingestion & KQL Analytics Rule

### 1. Additional Data Connectors Configured

* **Key Vault Diagnostic Settings (`diag-kv-audit-to-sentinel`):** Configured on `kv-spoke-ai-e425jd` to forward `audit` category group logs and `All Metrics` to `law-secops-central-ktdi8h`.
* **Azure Activity Data Connector (Azure Policy):** Assigned `Configure Azure Activity logs to stream to specified Log Analytics workspace` at the `Cloud-Portfolio` subscription scope with automated remediation.

### 2. Scheduled KQL Analytics Rule (Key Vault Access Denials)

A custom scheduled rule in Microsoft Sentinel / Defender monitors `AzureDiagnostics` for failed or blocked Key Vault API calls (`HTTP >= 400` or `ResultType != "Success"`):

```kusto
AzureDiagnostics
| where ResourceProvider == "MICROSOFT.KEYVAULT"
| extend
    ResultType = column_ifexists("ResultType", ""),
    ResultSignature = column_ifexists("ResultSignature", ""),
    HttpStatusCode = toint(column_ifexists("httpStatusCode_d", "")),
    CallerIP = column_ifexists("CallerIPAddress", ""),
    Operation = column_ifexists("OperationName", "")
| where ResultType != "Success" or HttpStatusCode >= 400
| project TimeGenerated, Resource, Operation, ResultType, ResultSignature, HttpStatusCode, CallerIP
```

### 3. Live Detection Verification (Observability Agent)

Using the **Observability Agent** inside `law-secops-central-ktdi8h`, the KQL query successfully surfaced a real blocked access attempt against `KV-SPOKE-AI-E425JD`:

* **Operation:** `SecretList`
* **HTTP Status / Signature:** `403` / `Forbidden`
* **Caller IP:** `37.248.173.199` (external request blocked by Project 04 Private Link / network ACL controls)

---

## Security & Compliance

* **Unified Security Visibility:** Consolidates network perimeter logs (`NSG`), secret-store audit trails (`Key Vault`), and subscription control-plane mutations (`Azure Activity`) into a single tamper-evident SIEM workspace.
* **Proactive Defense-in-Depth Validation:** Combines Project 04's preventative controls (`public_network_access_enabled = false` on Key Vault) with Project 05's detective controls (KQL alerting on `403 Forbidden` attempts).
* **Policy-Compliant Tagging & Region Lock:** Deployed strictly in `swedencentral` with standardized `Env = "SecOps"` tags enforced by Project 01 Azure Policies.

---

## Verification & Deployment Evidence

Complete visual verification of the CI/CD pipeline, Terraform state, diagnostic configurations, Azure Policy assignment, and live KQL detection is stored in the `/photos` directory:

* **CI/CD Pipeline & Remote State:**

Successful GitHub Actions Workflow (`Project-05-Monitoring-Sentinel/terraform`): ![GitHub Actions Workflow](./photos/01-workflow.png)

Remote Terraform State (`monitoring-sentinel.tfstate`): ![Remote Terraform State](./photos/02-tfstate.png)

* **Diagnostic Settings & Azure Activity Connector:**

Key Vault Diagnostic Settings (`diag-kv-audit-to-sentinel`): ![Key Vault Diagnostic Settings](./photos/03-kv-spoke-ai-diag-settings.png)

Azure Activity Log Streaming Policy Assignment (`Cloud-Portfolio` scope): ![Azure Activity Policy Assignment](./photos/04-azure-activity-policy.png)

* **Microsoft Sentinel Analytics Rule & Live KQL Detection:**

Scheduled Analytics Rule Wizard (`MICROSOFT.KEYVAULT` KQL Logic): ![Microsoft Sentinel Analytics Rule](./photos/05-analytics-rule.png)

Observability Agent Live Query (`403 Forbidden` SecretList Detection): ![Observability Agent KQL Detection](./photos/06-observability-agent-query.png)

---

## Cost Optimization (FinOps)

* **Pay-As-You-Go Ingestion (`PerGB2018`):** Uses consumption-based Log Analytics pricing rather than fixed capacity reservations (`100+ GB/day` commitment tiers), keeping costs minimal for lab telemetry volumes.
* **30-Day Interactive Retention:** Configured at the minimum free interactive retention tier (`retention_in_days = 30`), avoiding additional per-GB monthly data retention charges.
* **Microsoft Sentinel Free Trial / Low-Volume Ingestion:** Leverages low-volume security event ingestion and avoids Dedicated Cluster / CMK (`customer_managed_key_enabled = false`) overhead.