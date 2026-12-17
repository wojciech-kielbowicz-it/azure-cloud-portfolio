# Project 01: On-Premises AD DS Simulation, Entra Cloud Sync & Azure Governance

![Azure](https://img.shields.io/badge/azure-%230072C6.svg?style=for-the-badge&logo=microsoftazure&logoColor=white) ![Terraform](https://img.shields.io/badge/terraform-%235835CC.svg?style=for-the-badge&logo=terraform&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white) ![PowerShell](https://img.shields.io/badge/PowerShell-%235391FE.svg?style=for-the-badge&logo=powershell&logoColor=white) ![Checkov](https://img.shields.io/badge/Checkov-Security_Scan-success?style=for-the-badge)

> This project establishes the foundational hybrid identity and cloud governance layer for the `Wojtech-Cloud` enterprise environment. It provisions an isolated on-premises Active Directory Domain Services (AD DS) simulation on an Azure Windows Server 2025 VM via Terraform and GitHub Actions (OIDC), populates it with 100 simulated users across 7 departments, synchronizes identities to Microsoft Entra ID using Entra Cloud Sync, and enforces organizational compliance via Azure Management Groups and Azure Policy.

---

## Table of Contents

 1. [Project Overview](#project-overview)
 2. [Cloud Architecture](#cloud-architecture)
 3. [Tech Stack & Azure Services](#tech-stack--azure-services)
 4. [Infrastructure as Code (IaC)](#infrastructure-as-code-iac)
 5. [CI/CD Pipelines](#cicd-pipelines)
 6. [Active Directory & Hybrid Identity Setup](#active-directory--hybrid-identity-setup)
 7. [Governance & Azure Policies](#governance--azure-policies)
 8. [Security & Compliance](#security--compliance)
 9. [Verification & Deployment Evidence](#verification--deployment-evidence)
10. [Cost Optimization (FinOps)](#cost-optimization-finops)

---

## Project Overview

### Business Context

Before deploying cloud-native workloads, an organization requires strict governance guardrails and a unified hybrid identity plane. This project simulates a traditional on-premises corporate network (`wojtech-cloud.local`) hosted inside an isolated Azure Virtual Network (`rg-onpremises`), integrates it with **Microsoft Entra ID** (`wojtech-cloud.com`) using lightweight cloud-managed provisioning (**Entra Cloud Sync**), and establishes top-down Azure Policy enforcement at the Management Group level (`mg-cloud-portfolio`).

### Key Features

* **Governance-First Approach:** Automated creation of the `mg-cloud-portfolio` Management Group and assignment of 6 foundational Azure Policies (region restriction, VM SKU whitelisting, mandatory tagging, tag inheritance, HTTPS enforcement, and Key Vault deletion protection).
* **Passwordless CI/CD (OIDC):** Zero long-lived credentials in GitHub; Terraform authenticates to Azure via Workload Identity Federation (OpenID Connect) with a manual approval gate for `production`.
* **Automated AD DS & Org Chart Provisioning:** PowerShell automation promotes a Windows Server 2025 VM to a Domain Controller, configures DNS, registers an alternative UPN suffix (`wojtech-cloud.com`), creates 8 Organizational Units (OUs), generates 100 unique users, assigns department security groups (`SG-*`), and builds reporting hierarchies (`Manager` attributes).
* **Lightweight Hybrid Sync:** Uses the **Microsoft Entra Provisioning Agent** with a Group Managed Service Account (`gMSA`) to synchronize on-premises users and security groups to Entra ID without the overhead of a full Azure AD Connect SQL server.

---

## Cloud Architecture

Below is the architecture diagram illustrating the Azure resources deployed in `rg-onpremises` (`swedencentral`) and their logical relationships.

### Architecture Diagram (SVG)

![Azure Cloud Architecture](./diagrams/All-Resources-Diagram.svg)

### Network & Identity Flow

1. **Governance Boundary:** Subscription `Cloud-Portfolio` is nested under Management Group `mg-cloud-portfolio`, enforcing compliance rules before any resource deployment.
2. **Simulated On-Premises Perimeter (`rg-onpremises`):**
   * Virtual Network `vnet-onpremises` (`10.0.0.0/16`) containing `subnet-onpremises` (`10.0.1.0/24`).
   * Network Security Group `nsg-dc01` attached to `nic-dc01`, permitting inbound RDP (`TCP/3389`) for initial administrative configuration.
   * Domain Controller `vm-dc01` assigned static private IP `10.0.1.10` and static Standard Public IP `pip-dc01`.
   The use of a public IP address here is intentional, as it aims to reduce the implementation costs for the entire portfolio. I am aware that, from a production standpoint, using Azure Bastion would be a safer and more appropriate solution; however, for the purposes of this project—and in order to manage the $200 credit provided for the trial account—I opted for a public IP address.
3. **Hybrid Identity Synchronization:**
   * Outbound-only TLS communication from the **Microsoft Entra Provisioning Agent** on `vm-dc01` to Microsoft Entra ID (`Wojtech-Cloud` tenant).
   * Synchronizes 100 on-premises AD users (mapped to `@wojtech-cloud.com` UPNs) and 7 departmental security groups alongside existing cloud-only Break Glass accounts (`bg_adm_01`, `bg_adm_02`).

---

## Tech Stack & Azure Services

| Category | Technology / Azure Service | Purpose |
| :--- | :--- | :--- |
| **Cloud Provider** | Microsoft Azure (`swedencentral`) | Primary cloud hosting and identity platform |
| **Governance** | Azure Management Groups & Azure Policy | Top-down compliance, FinOps SKU/region guardrails, and tag inheritance |
| **Compute** | Azure Virtual Machine (`Standard_D2als_v6`) | Hosts Windows Server 2025 Datacenter Gen2 (`vm-dc01`) |
| **Networking** | Azure VNet, Subnet, NSG, Static Public IP | Isolated simulated on-premises network (`10.0.0.0/16`) |
| **Identity (On-Prem)** | Active Directory Domain Services (AD DS) & DNS | Local forest `wojtech-cloud.local` with routable UPN `wojtech-cloud.com` |
| **Hybrid Sync** | Microsoft Entra Cloud Sync | Lightweight agent-based synchronization of users, groups, and org hierarchy |
| **IaC & State** | Terraform (`>= 1.10.0`) & Azure Blob Storage | Declarative provisioning with remote OIDC-authenticated state (`ad-dc.tfstate`) |
| **CI/CD & Security** | GitHub Actions & Checkov | Automated static security scanning, planning, and gated deployment |
| **Scripting** | Azure CLI (Bash) & PowerShell | Governance bootstrapping and AD DS forest/user/group automation |

---

## Infrastructure as Code (IaC)

The infrastructure code is located in `Project-01-AD-DC-Simulation-Entra-Cloud-Sync-Polcies/terraform/`. State files are stored remotely in Azure Storage (`sttfstatewojtech2026` / container `tfstate` / key `ad-dc.tfstate`) using Entra ID OIDC authentication (`use_azuread_auth = true`, `use_oidc = true`).

### Directory Structure

```text
Project-01-AD-DC-Simulation-Entra-Cloud-Sync-Polcies/
├── bash/
│   └── mgm_and_policies.sh        # Management Group & Azure Policy bootstrapping
├── diagrams/
│   └── All-Resources-Diagram.svg  # Resource topology diagram
├── photos/                        # Deployment & verification screenshots (01–16)
├── powershell/
│   ├── dns_addc_config.ps1        # AD DS & DNS installation and forest promotion
│   └── users_groups.ps1           # UPN suffix, OUs, 100 users, SG-* groups & managers
└── terraform/
    ├── main.tf                    # RG, VNet, Subnet, PIP, NIC, NSG, Windows VM
    ├── providers.tf               # Terraform & azurerm (~> 5.11.0) + OIDC backend
    └── variables.tf               # Region validation (swedencentral) & VM admin secret
```

### Key Terraform Resources (`main.tf`)

* `azurerm_resource_group.rg_onprem`: Deployed in `swedencentral` with mandatory tag `Env = "On-Prem"`.
* `azurerm_virtual_network.vnet_onprem` & `azurerm_subnet.subnet_onprem`: Address space `10.0.0.0/16` and subnet `10.0.1.0/24`.
* `azurerm_network_interface.nic_onprem`: Static private IP `10.0.1.10` (required for reliable DNS/AD DS operation) paired with `azurerm_public_ip.public_ip_onprem` (`pip-dc01`).
* `azurerm_network_security_group.nsg_dc01`: Associated at the NIC level with rule `Allow-RDP-Inbound` (`TCP/3389`).
* `azurerm_windows_virtual_machine.vm_dc01`: `Standard_D2als_v6` running `WindowsServer 2025-datacenter-g2` with `encryption_at_host_enabled = true` and `StandardSSD_LRS` OS disk.

---

## CI/CD Pipelines

Infrastructure deployment is automated via GitHub Actions (`.github/workflows/tf_infra_deployment.yml`), triggered manually via `workflow_dispatch` targeting `Project-01-AD-DC-Simulation-Entra-Cloud-Sync-Polcies/terraform`.

![GitHub Actions Workflow](./photos/06-workflow.png)

### Pipeline Stages

1. **Job 1: Checkov Scan & Terraform Plan (`plan`)**
   * Checks out the repository and executes **Checkov** (`bridgecrewio/checkov-action@v12`) against `Project-01-AD-DC-Simulation-Entra-Cloud-Sync-Polcies/terraform` (`soft_fail: false`).
   * *Intentional Checkov Suppressions (`skip_check`):* `CKV_AZURE_9`, `CKV2_AZURE_10`, `CKV2_AZURE_31`, `CKV_AZURE_50`, `CKV_AZURE_119` (accommodating lab-specific design choices such as direct RDP access on `nsg-dc01`, Standard Public IP on the standalone lab DC, and custom script execution).
   * Authenticates to Azure via **OIDC** (`azure/login@v2`), runs `terraform init` and `terraform plan -out=tfplan`, publishes the execution plan to `$GITHUB_STEP_SUMMARY`, and uploads `tfplan` as a short-lived artifact.
2. **Job 2: Approve & Execute (`execute`)**
   * Bound to the GitHub `production` environment, enforcing a **manual approval gate** (verified via Federated Credential `github-actions-production-env`).
   * Downloads the approved `tfplan` artifact, authenticates via OIDC, and runs `terraform apply -auto-approve tfplan`.

---

## Active Directory & Hybrid Identity Setup

Once `vm-dc01` was provisioned, configuration scripts were executed directly via **Azure VM Run Command** (`RunPowerShellScript`), eliminating manual pre-configuration steps:

### 1. Forest Promotion & DNS (`dns_addc_config.ps1`)

* Installs `AD-Domain-Services` and `DNS` Windows features along with RSAT management tools.
* Promotes `vm-dc01` to the root Domain Controller of a new forest:
  * **Forest / Domain FQDN:** `wojtech-cloud.local`
  * **NetBIOS Name:** `wojtech-cloud`
  * **Domain / Forest Mode:** `WinThreshold`

### 2. Organizational Structure & Population (`users_groups.ps1`)

* **Routable UPN Suffix:** Adds `wojtech-cloud.com` to the AD Forest so user UPNs match the verified Entra ID custom domain without needing post-sync UPN rewrites.
* **Organizational Units (OUs):** Creates 8 top-level OUs under `DC=wojtech-cloud,DC=local`: `IT`, `HR`, `Finance`, `Sales`, `Marketing`, `Operations`, `Test`, and `Groups`.
* **100 Simulated Users:** Generates 100 unique name combinations with collision-safe `SamAccountName` truncation ($\le 20$ chars) distributed proportionally across departments:
  * **Sales:** 30% | **IT:** 15% | **Marketing:** 15% | **Operations:** 15% | **HR:** 10% | **Finance:** 10% | **Test:** 5%
* **Security Groups & Reporting Hierarchy:** Creates global security groups (`SG-IT`, `SG-HR`, `SG-Finance`, `SG-Sales`, `SG-Marketing`, `SG-Operations`, `SG-Test`) inside `OU=Groups`, adds all respective OU users, assigns the first user in each department as the department manager, and populates the `Manager` and `Department` attributes for all subordinates.

### 3. Microsoft Entra Cloud Sync Configuration

* Installed the **Microsoft Entra Provisioning Agent** on `vm-dc01`, configured with a Group Managed Service Account (`wojtech-cloud.local\provAgentgMSA`).
* Verified attribute mappings (including `Department`, `DisplayName`, `AccountEnabled`, and `Manager`) and validated synchronization using **Provision on demand** (tested with user `Anthony Walker`) before enabling full directory sync.
* **Final Tenant State (`Wojtech-Cloud`):** 102 total users (100 synced AD users + 2 cloud-native Break Glass accounts) and 17 security groups (7 synced `SG-*` department groups + cloud PIM/administrative groups).

---

## Governance & Azure Policies

Prior to deploying Terraform resources, `bash/mgm_and_policies.sh` was executed to establish the `mg-cloud-portfolio` Management Group under the Tenant Root Group and assign 6 Azure Policies:

![Azure Policy Assignments](./photos/03-policies.png)

| Assignment Name | Policy Definition | Parameters / Effect | Purpose |
| :--- | :--- | :--- | :--- |
| **Allowed Location (Sweden Central)** | `Allowed locations` | `["swedencentral"]` | Data residency & regional consolidation |
| *Allowed VM SKUs series (Standard_D*)\* | `Allowed virtual machine size SKUs` | `Standard_D2als_v6`, `Standard_D2alds_v6`, `Standard_D2lds_v6` | Cost control (prevents oversized VM deployments) |
| **Require HTTPS for Storage Accounts** | `Secure transfer to storage accounts should be enabled` | Built-in (`Audit`/`Deny`) | Enforces TLS encryption in transit |
| **Require an "Env" tag on resource groups** | `Require a tag on resource groups` | `tagName = "Env"` | Enforces environment classification (validated by `Env = "On-Prem"` on `rg-onpremises`) |
| **Key vaults should have deletion protection enabled** | `Key vaults should have deletion protection enabled` | `effect = "Audit"` | Protects cryptographic secrets from accidental purge |
| **Inherit an "Env" tag from the resource group** | `Inherit a tag from the resource group` | `tagName = "Env"` + System-Assigned Managed Identity | Automatically propagates `Env` tag to child resources |

---

## Security & Compliance

* **Passwordless OIDC Authentication:** No static client secrets exist in Entra ID App Registration `github-actions-terraform` (`Client secrets (0)`, `Certificates (0)`). Authentication relies strictly on **Federated Credentials** scoped to the GitHub repository and `production` environment.
* **Encrypted Host & Remote State:** `vm-dc01` enforces `encryption_at_host_enabled = true`. Terraform state (`ad-dc.tfstate`) is stored in an Azure Storage container configured with Entra ID authentication (`use_azuread_auth = true`).
* **Break Glass Resilience:** Two cloud-only Global Administrator emergency accounts (`Break Glass Account 01` and `02`) remain excluded from on-premises sync (`On-premises sync: No`) to prevent lockout in case of on-premises AD DS failure.
* **Shift-Left IaC Security:** Every Terraform deployment must pass **Checkov** static analysis before generating a `tfplan` artifact.

---

## Verification & Deployment Evidence

Complete visual documentation of every deployment stage is stored in the `/photos` directory:


* **Governance & CLI Bootstrapping:** 

Bash Script Output 1: ![Bash Script Output 1](./photos/01-bash-script-output-1.png)

Bash Script Output 2: ![Bash Script Output 2](./photos/02-bash-script-output-2.png)

Policy overview: ![Policy overview](./photos/03-policies.png)




* **OIDC Federation & GitHub Actions CI/CD:** 

GitHub Actions Workflow Federation Authentication: ![GitHub Actions Workflow Federation Authentication](./photos/04-federation-auth.png)

GitHub Actions Secrets: ![GitHub Actions Secrets](./photos/05-actions-secrets-variables.png)

Successful Workflow: ![Successful Workflow](./photos/06-workflow.png)

Tfstate: ![Tfstate](./photos/07-tfstate.png)




* **VM Provisioning & Run Command AD DS Setup:** 

VM Properties: ![VM Properties](./photos/08-vm-prop.png)

PowerShell Script 1 Output: ![PowerShell Script 1 Output](./photos/09-ps-script-output-1.png)

PowerShell Script 2 Output: ![PowerShell Script 2 Output](./photos/10-ps-script-output-2.png)




* **Entra Cloud Sync & Tenant Verification:** 

Entra Cloud Sync Agent: ![Entra Cloud Sync Agent](./photos/11-cloud-sync-agent.png)

Entra Cloud Sync Attributes Mapping: ![Entra Cloud Sync Attributes Mapping](./photos/12-cloud-sync-att-mapping.png)

Entra Cloud Sync Provision On Demand: ![Entra Cloud Sync Provision On Demand](./photos/13-cloud-sync-provision-on-demand.png)

Entra ID Users: ![Entra ID Users](./photos/14-entra-users.png)

Entra ID Groups: ![Entra ID Groups](./photos/15-entra-groups.png)

Entra ID Overview: ![Entra ID Overview](./photos/16-entra-overview.png)

---

## Cost Optimization (FinOps)

* **SKU Governance:** Azure Policy restricts compute deployments strictly to cost-effective `Standard_D2*` v6 SKUs (`2 vCPUs, 4 GiB RAM`), preventing accidental deployment of high-cost instances.
* **Storage Tiering:** OS disk uses `StandardSSD_LRS` instead of Premium SSD.
* **Lifecycle Management:** The CI/CD workflow includes a dedicated `destroy` input option (`workflow_dispatch`) to cleanly tear down lab infrastructure when idle.