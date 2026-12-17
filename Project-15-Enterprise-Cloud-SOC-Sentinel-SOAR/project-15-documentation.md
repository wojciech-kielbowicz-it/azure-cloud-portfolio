# Project 15: Enterprise Cloud SOC with Microsoft Sentinel & Automated SOAR

![Azure](https://img.shields.io/badge/azure-%230072C6.svg?style=for-the-badge&logo=microsoftazure&logoColor=white) ![Microsoft Sentinel](https://img.shields.io/badge/Microsoft%20Sentinel-SIEM%2FSOAR-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white) ![Microsoft Defender](https://img.shields.io/badge/Microsoft%20Defender-XDR-00A4EF?style=for-the-badge&logo=microsoft&logoColor=white) ![Terraform](https://img.shields.io/badge/terraform-%235835CC.svg?style=for-the-badge&logo=terraform&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white) ![MITRE ATT&CK](https://img.shields.io/badge/MITRE%20ATT%26CK-Mapped-D92D20?style=for-the-badge)

> This project consolidates the entire **15-project Azure Zero-Trust Cloud Portfolio** into a unified **Enterprise Security Operations Center (SOC)** powered by **Microsoft Sentinel (SIEM)** and **Azure Logic Apps (SOAR)**. Reusing the central Log Analytics Workspace (`law-secops-central-ktdi8h` in `rg-secops-monitoring` from Project 05), it wires diagnostic telemetry from **Hub Application Gateway WAF v2**, **Azure Firewall**, **Spoke-Compute Key Vault**, **AKS (`kube-audit` & `kube-audit-admin`)**, and **Private ACR**, deploys **6 MITRE ATT&CK-mapped KQL scheduled analytics rules**, provisions an **Auto-Triage Automation Rule & SOAR Playbook**, and validates the entire detection-to-incident pipeline via a live Red-Teaming simulation script (`bash/simulate-attack.sh`).

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Enterprise SOC & SOAR Architecture](#enterprise-soc--soar-architecture)
3. [Tech Stack & Azure Services](#tech-stack--azure-services)
4. [Infrastructure as Code (IaC) & Scripts](#infrastructure-as-code-iac--scripts)
5. [CI/CD Pipeline & Checkov Security Scan](#cicd-pipeline--checkov-security-scan)
6. [Analytics Rules (KQL & MITRE ATT&CK Mapping)](#analytics-rules-kql--mitre-attck-mapping)
7. [SOAR Automation & Red-Teaming Validation Evidence](#soar-automation--red-teaming-validation-evidence)
8. [Cost Optimization (FinOps)](#cost-optimization-finops)

---

## Project Overview

### Business Context

Zero-Trust preventive controls (private endpoints, WAF v2, RBAC, Calico NetworkPolicy, and GitOps drift remediation) must be paired with continuous **detective and responsive controls**. Project 15 establishes centralized visibility across the Hub-and-Spoke landing zone, Data Platform, AI/RAG workloads, Copilot API, Private AKS cluster, and ArgoCD GitOps control plane—turning raw platform logs into **high-fidelity Microsoft Defender / Sentinel Cases** that are automatically triaged and tagged within seconds.

### Key Features

* **Unified Multi-Spoke Telemetry Ingestion:** Streams `allLogs` / `audit` / `kube-audit` / `kube-audit-admin` diagnostics from Hub (`agw-hub-zerotrust`, Azure Firewall) and Spoke-Compute (`kvspokecompute*`, `aks-spoke-compute-*`, `acrspokecompute*`) into `law-secops-central-ktdi8h`.
* **6 Custom MITRE ATT&CK-Mapped KQL Rules:** Covers **Initial Access (`T1190`)**, **Credential Access (`T1552`)**, **Execution & Defense Evasion (`T1609`, `T1562`)**, and **Collection/Exfiltration** across Web/WAF, Key Vault, AKS/GitOps, Data Platform (SQL/ADLS Gen2), Copilot API Web App, and Azure AI Services.
* **SOAR Playbook & Auto-Triage Automation:** Deploys Logic App `playbook-soc-incident-triage` with a System-Assigned Managed Identity (`Microsoft Sentinel Responder` RBAC) and Sentinel Automation Rule `Auto-Triage Enterprise SOC Incidents` (sets status to `Active` and applies labels `Auto-Triaged`, `Project-15-SOC`).
* **Automated Red-Teaming Validation (`bash/simulate-attack.sh`):** Executes benign-controlled probes for SQLi, XSS, Path Traversal, unauthorized Key Vault secret enumeration, and manual `NetworkPolicy` deletion on AKS—proving both **preventive blocking**, **ArgoCD self-healing**, and **SIEM/SOAR incident generation**.

---

## Enterprise SOC & SOAR Architecture

Below is the architecture diagram illustrating the complete enterprise security posture integrating all Hub, Spoke-Compute, Data, AI, Hybrid, AKS, GitOps, and central SecOps/Sentinel components.

### Architecture Diagram (SVG)

![Azure Cloud Architecture](./diagrams/All-Resources-Diagram.svg)

### End-to-End Detection & Response Flow

1. **Telemetry Collection (`azurerm_monitor_diagnostic_setting`):** Resource logs from Hub WAF v2, Hub Azure Firewall, Spoke-Compute Key Vault, AKS (`kube-audit` + `kube-audit-admin`), and Private ACR flow directly into `law-secops-central-ktdi8h`.
2. **Scheduled KQL Correlation:** Sentinel evaluates the 6 analytics rules every `PT5M` or `PT10M` with `trigger_threshold > 0` and IP entity mapping (`ClientIP`, `CallerIPAddress`, `CallerIpAddress`, `CIp`).
3. **Automated Triage (SOAR):** When an alert triggers an incident/case in Microsoft Defender XDR / Sentinel, `Auto-Triage Enterprise SOC Incidents` (`order = 1`) updates status to `Active` and tags the case with `Auto-Triaged` and `Project-15-SOC`.

---

## Tech Stack & Azure Services

| Category | Service / Technology | Purpose |
| :--- | :--- | :--- |
| **SIEM / XDR** | Microsoft Sentinel & Defender XDR (`law-secops-central-ktdi8h`) | Central log analytics, KQL analytics rules, entity mapping & Case management |
| **SOAR Automation** | Azure Logic Apps (`playbook-soc-incident-triage`) & Sentinel Automation Rule | Managed Identity playbook with `Microsoft Sentinel Responder` RBAC & automated incident tagging |
| **Telemetry Sources** | App Gateway WAF v2, Azure Firewall, Key Vault, AKS, ACR, Storage/SQL, App Service, AI Services | Cross-platform diagnostic log ingestion (`AzureDiagnostics`, `StorageBlobLogs`, `AppServiceHTTPLogs`) |
| **IaC & Remote State** | Terraform (`>= 1.10.0`), `hashicorp/azurerm` (`~> 5.11.0`) | Declarative SOC deployment backed by `enterprise-soc-sentinel-soar.tfstate` via OIDC |
| **CI/CD & Security** | GitHub Actions (`tf_infra_deploy_P{1,3..11,15}.yml`) & Checkov | Multi-project Terraform pipeline with zero `skip_check` suppressions for Project 15 |
| **Red-Teaming** | Bash (`bash/simulate-attack.sh`), `curl`, `az`, `kubectl` | Live validation of WAF blocking, Key Vault RBAC, GitOps tampering & Sentinel detection |

---

## Infrastructure as Code (IaC) & Scripts

### Directory Structure

```text
Project-15-Enterprise-Cloud-SOC-Sentinel-SOAR/
├── bash/
│   └── simulate-attack.sh                         # Red-Teaming simulation (SQLi, XSS, Path Trav., KV 401, AKS tamper)
├── diagrams/
│   └── All-Resources-Diagram.svg                  # Complete 15-project Azure Cloud & SOC architecture diagram
├── photos/                                        # CI/CD, Sentinel, Defender Cases, Red-Teaming & Self-Heal screenshots (01–12)
└── terraform/
    ├── main.tf                                    # Diagnostic settings, 6 KQL alert rules, Logic App playbook, RBAC & automation rule
    ├── providers.tf                               # azurerm (~> 5.11.0) & remote state (enterprise-soc-sentinel-soar.tfstate)
    └── variables.tf                               # Region (swedencentral), LAW name (law-secops-central-ktdi8h) & SecOps RG
```

### Key Components

* **Remote State (`providers.tf`):** Stored in `enterprise-soc-sentinel-soar.tfstate` inside `sttfstatewojtech2026` (`container = "tfstate"`) via OIDC authentication.
* **Diagnostic Settings (`main.tf`):** Uses dynamic `count` guards (`length(...) > 0 ? 1 : 0`) so diagnostic bindings remain resilient across Hub and Spoke-Compute resources (`diag_agw_hub`, `diag_kv_compute`, `diag_aks_compute`, `diag_acr_compute`, `diag_fw_hub`).
* **SOAR Playbook & RBAC (`main.tf`):** Provisions `azurerm_logic_app_workflow.soc_playbook` (`playbook-soc-incident-triage`) with a `SystemAssigned` identity granted `Microsoft Sentinel Responder` on `rg-secops-monitoring`.

---

## CI/CD Pipeline & Checkov Security Scan

Project 15 is deployed via the unified multi-project GitHub Actions workflow **`tf_infra_deploy_P{1,3..11,15}.yml`**, which at the time of this deployment managed **11 project folders**:

* `Project-01-AD-DC-Simulation-Entra-Cloud-Sync-Polcies`
* `Project-03-Hub-and-Spoke`
* `Project-04-Private-DNS-Key-Vault`
* `Project-05-Monitoring-Sentinel`
* `Project-06-Private-Data-Platform`
* `Project-07-AI-RAG-Foundation`
* `Project-08-Secure-Compute-App-Platform`
* `Project-09-Copilot-Studio-Enterprise-Agent`
* `Project-10-Hybrid-OnPrem-Integration`
* `Project-11-Private-AKS-and-Container-Platform`
* **`Project-15-Enterprise-Cloud-SOC-Sentinel-SOAR`**

### Checkov Configuration (`soft_fail: false`)

The same 11-project conditional structure applies to the **Checkov** IaC security scan step (`bridgecrewio/checkov-action@v12`). Because Project 15 follows strict least-privilege RBAC and diagnostic monitoring best practices, it evaluates to the fallback empty string (`''`) — passing with **zero `skip_check` suppressions**.

![GitHub Actions Project-15 Workflow](./photos/01-workflow.png)

---

## Analytics Rules (KQL & MITRE ATT&CK Mapping)

| Analytics Rule Display Name | Severity | Frequency / Period | MITRE Tactics & Techniques | Log Source Table |
| :--- | :--- | :--- | :--- | :--- |
| **WAF v2 - Blocked Web Attack (SQLi/XSS/OWASP)** | High | `PT5M` | Initial Access (`T1190`) | `AzureDiagnostics` (`ApplicationGatewayFirewallLog`) |
| **Key Vault - Unauthorized Access Attempt (401/403)** | Medium | `PT10M` | Credential Access (`T1552`) | `AzureDiagnostics` (`MICROSOFT.KEYVAULT`) |
| **AKS - Suspicious Pod Exec or GitOps/NetworkPolicy Tampering** | High | `PT5M` | Execution, Defense Evasion, Impact (`T1609`, `T1562`) | `AzureDiagnostics` (`kube-audit`, `kube-audit-admin`) |
| **Data Platform - Failed SQL or ADLS Gen2 Access** | Medium | `PT10M` | Collection, Exfiltration | `StorageBlobLogs` |
| **Copilot API Web App - Unauthorized Access or Server Errors** | Medium | `PT10M` | Initial Access, Impact (`T1190`) | `AppServiceHTTPLogs` |
| **Azure AI Services - Unauthorized API Calls or Throttling Spike** | Medium | `PT10M` | Initial Access, Impact (`T1190`) | `AzureDiagnostics` (`MICROSOFT.COGNITIVESERVICES`) |

---

## SOAR Automation & Red-Teaming Validation Evidence

All 12 screenshots documenting deployment, rule activation, live attack simulation, ArgoCD self-healing, and Microsoft Defender XDR / Sentinel incident auto-triage are stored in `/photos`:

* **Deployment & Central SecOps Workspace:**

GitHub Actions Apply Run (`tf_infra_deploy_P{1,3..11,15}.yml` — succeeded in `3m 18s`): ![Workflow Run](./photos/01-workflow.png)

Remote Terraform State Container (`enterprise-soc-sentinel-soar.tfstate` alongside all 14 deployed state files): ![Remote Terraform State](./photos/02-tfstate.png)

Central SecOps Resource Group (`rg-secops-monitoring` containing `law-secops-central-ktdi8h`, `playbook-soc-incident-triage`, `ContainerInsights`, and `SecurityInsights`): ![SecOps Resource Group](./photos/03-rg-secops-monitoring.png)

Log Analytics Workspace Properties (`law-secops-central-ktdi8h`, `Pay-as-you-go`, Sweden Central): ![Log Analytics Workspace Properties](./photos/04-law-secops-central-prop.png)

* **Microsoft Defender / Sentinel Active Rules & Automation:**

7 Active Analytics Rules (6 deployed by Project 15 + 1 baseline Key Vault rule from Project 05): ![Defender Active Rules](./photos/05-defender-active-rules.png)

Defender Automation Blade (`1 Automation rule`, `1 Enabled rule`, `1 Enabled playbook`): ![Defender Automation](./photos/06-defender-automation.png)

Automation Rule Configuration (`Auto-Triage Enterprise SOC Incidents` — `When incident is created` $\rightarrow$ `Change status: Active` & labels): ![Automation Rule Properties](./photos/07-automation-rule-prop.png)

* **Red-Teaming Attack Simulation (`bash/simulate-attack.sh`) & Self-Healing:**

Live execution output confirming Baseline `200`, SQLi `403`, XSS `403`, Path Traversal `404`, Key Vault unauthenticated `401`, and manual deletion of `allow-only-agw-and-internal` `NetworkPolicy`: ![Red-Teaming Simulation](./photos/08-red-teaming-simulation.png)

ArgoCD Self-Healing Verification (`kubectl get networkpolicy` — `allow-only-agw-and-internal` automatically restored within `61s`): ![ArgoCD NetworkPolicy Self-Healed](./photos/09-kubectl-get-networkpolicy.png)

* **Generated Microsoft Defender XDR Cases & Auto-Triage Audit:**

Cases Queue (7 Open Cases generated from the simulation — all automatically tagged `Auto-Triaged` and `Project-15-SOC`, covering `WAF v2`, `Key Vault`, and `AKS`): ![Defender Cases Queue](./photos/10-defender-cases.png)

Case ID `16` Overview (`AKS - Suspicious Pod Exec or GitOps/NetworkPolicy Tampering`, Severity `High`, MITRE `T1609` & `T1562`, updated by `Auto-Triage Enterprise SOC Incidents`): ![Case 16 Overview](./photos/11-AKS-suspicious-pod-exec-gitops-networkpolicy-tampering-overview.png)

Case ID `16` Activities Timeline (automated Case creation, Alert link, Priority Score assignment, Tag update & Property update): ![Case 16 Activities](./photos/12-AKS-suspicious-pod-exec-gitops-networkpolicy-tampering-activities.png)

---

## Cost Optimization (FinOps)

* **Reusing Central Log Analytics Workspace:** Rather than provisioning a second SIEM workspace, Project 15 attaches all new diagnostic settings, alert rules, and automation directly to `law-secops-central-ktdi8h` (Project 05).
* **Targeted KQL Lookbacks (`PT5M`/`PT10M`):** Lightweight aggregations (`summarize ... by ClientIP/CallerIPAddress`) minimize query execution cost and avoid duplicate alert storms.
* **Serverless SOAR Playbook:** `playbook-soc-incident-triage` runs on Azure Logic Apps Consumption pricing, incurring cost strictly when an actual security incident fires.