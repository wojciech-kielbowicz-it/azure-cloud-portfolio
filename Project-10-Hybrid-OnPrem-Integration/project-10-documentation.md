# Project 10: Zero-Trust Hybrid On-Premises Integration & Centralized Azure Firewall Inspection

![Azure](https://img.shields.io/badge/azure-%230072C6.svg?style=for-the-badge&logo=microsoftazure&logoColor=white) ![Terraform](https://img.shields.io/badge/terraform-%235835CC.svg?style=for-the-badge&logo=terraform&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white) ![Azure Firewall](https://img.shields.io/badge/Azure_Firewall-Premium_IDPS-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white) ![Zero Trust](https://img.shields.io/badge/Architecture-Zero_Trust_UDR_%26_DNS-107C10?style=for-the-badge)

> This project establishes a **Zero-Trust hybrid network integration** connecting the simulated on-premises Active Directory Domain Controller enclave (`vnet-onpremises`, `10.0.0.0/16` from Project 01) with the Azure Hub-and-Spoke Landing Zone (`vnet-hub`, `10.1.0.0/16` and `vnet-spoke-ai-data`, `10.2.0.0/16` from Project 03). Instead of allowing unrestricted lateral movement across VNet peerings, all cross-premises and cross-spoke packets are forced through **Azure Firewall Premium (`afw-hub-central` at `10.1.1.4`)** using custom **User Defined Routes (UDRs)** with BGP route propagation disabled, paired with centralized **Private DNS Zone links** (`privatelink.*`) and granular L4 Network + L7 Application rule collections.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Cloud Architecture](#cloud-architecture)
3. [Tech Stack & Azure Services](#tech-stack--azure--services)
4. [Infrastructure as Code (IaC)](#infrastructure-as-code-iac)
5. [CI/CD Pipelines](#cicd-pipelines)
6. [Zero-Trust Routing, Private DNS & Firewall Policy](#zero-trust-routing-private-dns--firewall-policy)
7. [Verification & Hybrid Connectivity Evidence](#verification--hybrid-connectivity-evidence)
8. [Cost Optimization (FinOps Lifecycle)](#cost-optimization-finops-lifecycle)

---

## Project Overview

### Business Context

In regulated hybrid enterprise environments (DORA, NIS2, ISO/IEC 27001), on-premises workloads—such as domain controllers (`vm-dc01`) running Microsoft Entra Cloud Sync or legacy enterprise servers accessing private Azure PaaS endpoints—must never bypass perimeter security inspection or rely on public internet endpoints. This project integrates the on-premises enclave with the central Hub-and-Spoke topology while enforcing strict Layer 4/Layer 7 firewall inspection and split-horizon Private DNS resolution.

### Key Features

* **Bidirectional Hub-and-Spoke Hybrid Peering:** Connects `vnet-onpremises` (`10.0.0.0/16`) and `vnet-hub` (`10.1.0.0/16`) with `allow_forwarded_traffic = true` to enable transitive routing exclusively via the Hub NVA (`afw-hub-central`).
* **Zero-Trust User Defined Routes (UDRs):** Attaches `rt-onprem-zero-trust` to `subnet-onpremises` (`10.0.1.0/24`) and `rt-spoke-ai-zero-trust` to `subnet-private-endpoints` (`10.2.1.0/24`) and `subnet-appservice-integration` (`10.2.2.0/24`), forcing symmetric inspection through `10.1.1.4` (`bgp_route_propagation_enabled = false`).
* **Hybrid Private DNS Resolution:** Links four centralized Hub Private DNS Zones (`privatelink.vaultcore.azure.net`, `privatelink.database.windows.net`, `privatelink.blob.core.windows.net`, `privatelink.dfs.core.windows.net`) directly to `vnet-onpremises` so `vm-dc01` resolves PaaS FQDNs to private `10.2.1.x` IPs without duplicate DNS zones.
* **Azure Firewall Premium Rule Collection Group (`rcg-hybrid-zero-trust`):** Enforces least-privilege L4 Network rules (permitting `10.0.1.10` to `10.2.1.0/24` and `10.2.2.0/24` only on TCP `443` and `1433`, blocking unauthorized ports like SSH `22`) and L7 Application rules remediating incident **`TCK-WC-705`** (`*.login.microsoftonline.com`, `*.msappproxy.net`, `*.servicebus.windows.net`, `*.azurewebsites.net`).
* **End-to-End FinOps Lifecycle Validation:** Demonstrates full provisioning (`apply`), hybrid connectivity verification from `vm-dc01`, controlled teardown (`destroy` of Project 10), and toggling `firewall_switch = false` in Project 03 to eliminate \~\$900+/month idle Azure Firewall Premium charges in the lab environment.

---

## Cloud Architecture

Below is the complete multi-project architecture diagram illustrating `vnet-onpremises` (`vm-dc01` at `10.0.1.10`) peered to `vnet-hub`, symmetric UDR traffic steering through `afw-hub-central` (`10.1.1.4` governed by `afwp-hub-default`), Private DNS links to the Hub, and controlled access to the Private Endpoints (`10.2.1.x`) in `vnet-spoke-ai-data`.

### Architecture Diagram (SVG)

![Azure Cloud Architecture](./diagrams/All-Resources-Diagram.svg)

### Symmetric Hybrid Traffic Inspection Flow

1. **Private DNS Resolution from On-Premises (`vm-dc01` at `10.0.1.10`):**
   * `vm-dc01` queries Azure DNS (`168.63.129.16`) via the Hub Private DNS Zone Virtual Network Links, resolving `stadlsaiuky372.blob.core.windows.net` to `10.2.1.5` and `sql-spoke-ai-uky372.database.windows.net` to `10.2.1.6`.
2. **Outbound UDR Steering (`rt-onprem-zero-trust`):**
   * Instead of taking the default system VNet peering route directly to `10.2.0.0/16`, `subnet-onpremises` (`10.0.1.0/24`) matches the UDR `route-to-spoke-ai` (`10.2.0.0/16` $\rightarrow$ `VirtualAppliance` `10.1.1.4`).
3. **Azure Firewall Premium Inspection (`afw-hub-central` / `afwp-hub-default`):**
   * `rcg-hybrid-zero-trust` (`priority = 500`) evaluates L4/L7 policies:
     * TCP `443` and `1433` from `10.0.1.10` to `10.2.1.0/24` are **Allowed**.
     * Unauthorized ports (e.g., TCP `22` SSH to `10.2.1.6`) are **Implicitly Denied**.
     * Outbound HTTPS (`443`) to Entra Cloud Sync FQDNs (`*.msappproxy.net`, `*.servicebus.windows.net`) is **Allowed** (remediating `TCK-WC-705`).
4. **Symmetric Return Path (`rt-spoke-ai-zero-trust`):**
   * Return packets from `10.2.1.0/24` and `10.2.2.0/24` destined for `10.0.0.0/16` match `route-to-onprem` $\rightarrow$ `10.1.1.4`, preventing asymmetric routing drops.

---

## Tech Stack & Azure Services

| Category | Service / Technology | Purpose |
| :--- | :--- | :--- |
| **Hybrid Networking** | Azure Virtual Network Peering | Bidirectional peering (`peer-onprem-to-hub` & `peer-hub-to-onprem`) with forwarded traffic enabled |
| **Zero-Trust Routing** | Azure Route Tables (UDRs) | `rt-onprem-zero-trust` & `rt-spoke-ai-zero-trust` with `bgp_route_propagation_enabled = false` |
| **Perimeter Security** | Azure Firewall Premium (`afw-hub-central`) & Policy (`afwp-hub-default`) | Stateful L4/L7 inspection (`rcg-hybrid-zero-trust`) & IDPS (`Deny` mode) at `10.1.1.4` |
| **Hybrid DNS** | Azure Private DNS Zones | Links Hub `privatelink` zones (`vaultcore`, `database`, `blob`, `dfs`) to `vnet-onpremises` |
| **On-Premises Simulation** | Windows Server 2025 Datacenter (`vm-dc01`) | Domain Controller (`10.0.1.10`) validating `nslookup` and `Test-NetConnection` over Private Link |
| **IaC & CI/CD** | Terraform (`>= 1.10.0`) & GitHub Actions (OIDC) | Multi-project `apply` & `destroy` lifecycle (`hybrid-onprem-integration.tfstate`) with Checkov |

---

## Infrastructure as Code (IaC)

The Terraform configuration is located in `Project-10-Hybrid-OnPrem-Integration/terraform/`. Remote state is persisted in `hybrid-onprem-integration.tfstate` inside `sttfstatewojtech2026` (`container = "tfstate"`) using Entra ID OIDC authentication (`use_azuread_auth = true`, `use_oidc = true`).

### Directory Structure

```text
Project-10-Hybrid-OnPrem-Integration/
├── diagrams/
│   └── All-Resources-Diagram.svg                # End-to-end Hybrid Peering, UDR, Azure Firewall & Private Link diagram
├── photos/                                        # CI/CD, Firewall rules, vm-dc01 tests & FinOps teardown screenshots (01–22)
└── terraform/
    ├── main.tf                                    # Hybrid VNet peerings, Private DNS links, Zero-Trust UDRs & Firewall RCG
    ├── providers.tf                               # Terraform & azurerm (~> 5.11.0) with OIDC remote backend
    └── variables.tf                               # Input variables & validations (swedencentral, 10.0.1.10, priority 500)
```

### Key Terraform Resources (`main.tf`)

* **Cross-Project Data Sources:** Reads existing infrastructure from **Project 01** (`rg-onpremises`, `vnet-onpremises`, `subnet-onpremises`), **Project 03** (`rg-network-hub`, `vnet-hub`, `afw-hub-central`, `afwp-hub-default`, `rg-spoke-ai-data`, `vnet-spoke-ai-data`, `subnet-private-endpoints`, `subnet-appservice-integration`), and **Projects 04 & 06** (4 Hub Private DNS Zones).
* `azurerm_virtual_network_peering.onprem_to_hub` & `hub_to_onprem`: Establishes bidirectional peering with `allow_forwarded_traffic = true`.
* `azurerm_private_dns_zone_virtual_network_link`: Creates 4 VNet links (`link-dns-kv-to-onprem`, `link-dns-sql-to-onprem`, `link-dns-blob-to-onprem`, `link-dns-dfs-to-onprem`) to `vnet-onpremises`.
* `azurerm_route_table.rt_onprem` & `rt_spoke_ai`: Enforces symmetric routing via `afw-hub-central` private IP (`10.1.1.4`) with `bgp_route_propagation_enabled = false`.
* `azurerm_firewall_policy_rule_collection_group.rcg_hybrid`: Provisions `rcg-hybrid-zero-trust` (`priority = 500`) containing `net-allow-onprem-to-spoke-ai` (`priority = 100`) and `app-allow-onprem-entra-sync` (`priority = 200`).

---

## CI/CD Pipelines

Infrastructure deployment and teardown are automated via the multi-project GitHub Actions workflow (`.github/workflows/tf_infra_deployment.yml`), which at this stage of the portfolio contained selectable configurations for **nine projects**:

1. `Project-01-AD-DC-Simulation-Entra-Cloud-Sync-Polcies`
2. `Project-03-Hub-and-Spoke`
3. `Project-04-Private-DNS-Key-Vault`
4. `Project-05-Monitoring-Sentinel`
5. `Project-06-Private-Data-Platform`
6. `Project-07-AI-RAG-Foundation`
7. `Project-08-Secure-Compute-App-Platform`
8. `Project-09-Copilot-Studio-Enterprise-Agent`
9. `Project-10-Hybrid-OnPrem-Integration`

![GitHub Actions Workflow Apply](./photos/01-workflow-firewall-on.png)

### Pipeline Stages & Checkov Governance

1. **Job 1: Checkov Scan & Terraform Plan (`plan`)**
   * Runs **Checkov** (`bridgecrewio/checkov-action@v12`) against `Project-10-Hybrid-OnPrem-Integration/terraform` (`soft_fail: false`).
   * *Zero Checkov Suppressions Required for Project-10:* All peerings, UDRs, Private DNS links, and Firewall Policy Rule Collection Groups pass Checkov security checks cleanly with zero `skip_check` overrides required.
   * Authenticates via **OIDC**, generates `tfplan` (supporting both `apply` and `destroy` actions), publishes the plan summary, and uploads the artifact.
2. **Job 2: Approve & Execute (`execute`)**
   * Requires manual approval in the `production` environment before modifying Azure resources and updating `hybrid-onprem-integration.tfstate`.

---

## Zero-Trust Routing, Private DNS & Firewall Policy

| Rule Collection | Type & Priority | Source | Destination | Ports / Protocols | Action & Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `net-allow-onprem-to-spoke-ai` | Network (`100`) | `10.0.1.10` (`vm-dc01`) | `10.2.1.0/24`, `10.2.2.0/24` | TCP `443`, `1433` | **Allow** HTTPS (ADLS/KV/WebApp) & TDS (Azure SQL) over Private Endpoints |
| `app-allow-onprem-entra-sync` | Application (`200`) | `10.0.1.10` (`vm-dc01`) | `*.login.microsoftonline.com`, `*.msappproxy.net`, `*.servicebus.windows.net`, `*.azurewebsites.net` | HTTPS (`443`) | **Allow** Entra Cloud Sync heartbeat & hybrid endpoints (remediating `TCK-WC-705`) |

---

## Verification & Hybrid Connectivity Evidence

All 22 verification screenshots documenting CI/CD execution, Azure Firewall Premium policies, UDR routing tables, `vm-dc01` PowerShell network validation, and FinOps cost-optimization teardown are archived in `/photos`:

* **CI/CD Deployment & Remote State:**

GitHub Actions Apply Run (`Project-10-Hybrid-OnPrem-Integration/terraform` with Firewall Active): ![Workflow Apply Firewall On](./photos/01-workflow-firewall-on.png)

GitHub Actions Workflow Run Overview: ![Workflow Run Overview](./photos/02-workflow_2.png)

Remote Terraform State Container (`hybrid-onprem-integration.tfstate` alongside all 9 project states): ![Remote Terraform State](./photos/03-tfstate_2.png)

* **Azure Resource Inspection (`rg-onpremises`, Azure Firewall Premium, UDRs & Spoke VNet):**

`rg-onpremises` Resource Group (`vm-dc01`, `nic-dc01`, `nsg-dc01`, `rt-onprem-zero-trust`, `vnet-onpremises`): ![rg-onpremises Resources](./photos/04-rg-onpremises-resources.png)

Central Azure Firewall Premium (`afw-hub-central` at `10.1.1.4` in `vnet-hub`): ![Azure Firewall Hub Central](./photos/05-afw-hub-central-prop.png)

Azure Firewall Policy (`afwp-hub-default` — Premium SKU, IDPS `Deny` mode): ![Azure Firewall Policy Overview](./photos/06-afwp-hub-default-overview.png)

Rule Collection Group (`rcg-hybrid-zero-trust`, Priority `500`): ![Firewall Policy Rule Collections](./photos/07-afwp-hub-default-rule-collections.png)

L4 Network Rule (`Allow-DC01-to-Private-PaaS`: `10.0.1.10` $\rightarrow$ `10.2.1.0/24, 10.2.2.0/24` on TCP `443, 1433`): ![Firewall Policy Network Rules](./photos/08-afwp-hub-default-network-rules.png)

L7 Application Rule (`Allow-Entra-Cloud-Sync-TCK-WC-705`: `10.0.1.10` $\rightarrow$ Entra & App Service FQDNs on HTTPS `443`): ![Firewall Policy Application Rules](./photos/09-afwp-hub-default-application-rules.png)

AI Spoke Virtual Network (`vnet-spoke-ai-data`, `10.2.0.0/16` with 7 Private Endpoints): ![VNet Spoke AI Data](./photos/10-vnet-spoke-ai-data.png)

On-Premises Zero-Trust Route Table (`rt-onprem-zero-trust` routing `10.2.0.0/16` & `10.3.0.0/16` via `10.1.1.4`): ![Route Table On-Prem Zero Trust](./photos/11-rt-onprem-zero-trust.png)

On-Premises Domain Controller (`vm-dc01` — Windows Server 2025 Datacenter at `10.0.1.10`): ![VM DC01 Properties](./photos/12-vm-dc01-prop.png)

* **End-to-End Hybrid DNS & Firewall Inspection Verification on `vm-dc01`:**

`nslookup stadlsaiuky372.blob.core.windows.net` Resolving via Hub Private DNS Zone to `10.2.1.5`: ![DC01 nslookup Storage Account](./photos/13-vm-dc01-nslookup-storage-account.png)

`nslookup sql-spoke-ai-uky372.database.windows.net` Resolving via Hub Private DNS Zone to `10.2.1.6`: ![DC01 nslookup SQL Spoke AI](./photos/14-vm-dc01-nslookup-sql-spoke-ai.png)

`Test-NetConnection -ComputerName sql-spoke-ai-uky372.database.windows.net -Port 1433` (`TcpTestSucceeded : True` via Firewall): ![DC01 Test-NetConnection SQL](./photos/15-vm-dc01-Test-NetConnection-sql-spoke-ai.png)

`Test-NetConnection -ComputerName stadlsaiuky372.privatelink.blob.core.windows.net -Port 443` (`TcpTestSucceeded : True` via Firewall): ![DC01 Test-NetConnection Storage](./photos/16.vm-dc01-Test-NetConnection-storage-account.png)

Negative Zero-Trust Security Test — `Test-NetConnection -ComputerName 10.2.1.6 -Port 22` (`TcpTestSucceeded : False`, Blocked by Azure Firewall): ![DC01 Test-NetConnection SSH Failed](./photos/17-vm-dc01-Test-NetConnection-SSH-failled.png)

Positive Zero-Trust Security Test — `Test-NetConnection -ComputerName 10.2.1.6 -Port 443` (`TcpTestSucceeded : True`, Permitted by Firewall): ![DC01 Test-NetConnection HTTPS Successful](./photos/18-vm-dc01-Test-NetConnection-successful-HTTPS.png)

* **FinOps Cost-Optimization Lifecycle (Controlled Teardown & Firewall Deprovisioning):**

Updating `firewall_switch = false` in `Project-03-Hub-and-Spoke/terraform/variables.tf`: ![Terraform Variables Firewall False](./photos/19-tf-variables-firewall-false.png)

Git Commit & Push of FinOps Firewall Switch Update: ![Git Push Firewall False](./photos/20-git-tf-varialbes-firewall-false-push.png)

GitHub Actions Destroy Run for `Project-10-Hybrid-OnPrem-Integration/terraform` (Removing Firewall-Dependent UDRs & Rules): ![Workflow Destroy Project 10](./photos/21-workflow-destroy.png)

GitHub Actions Apply Run for `Project-03-Hub-and-Spoke/terraform` (`azurerm_firewall.fw_hub[0]` Destroyed to Eliminate Idle Cost): ![Workflow Apply Firewall Off](./photos/22-workflow-firewall-off.png)

---

## Cost Optimization (FinOps)

* **On-Demand Azure Firewall Premium Lifecycle (`firewall_switch`):** Azure Firewall Premium (`afw-hub-central`) incurs continuous hourly deployment charges (\~\$1.75/hour or \~\$1,260/month) regardless of traffic volume. After verifying end-to-end hybrid Private DNS resolution and L4/L7 firewall rule enforcement from `vm-dc01`, Project 10 resources were cleanly decommissioned via GitHub Actions `destroy` and `firewall_switch` was toggled to `false` in Project 03—reducing ongoing lab spend to near zero while preserving all Infrastructure-as-Code definitions for instant one-click redeployment.