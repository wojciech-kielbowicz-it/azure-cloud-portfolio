# Project 03: Enterprise Hub-and-Spoke Network Architecture & Zero-Trust Segmentation

![Azure](https://img.shields.io/badge/azure-%230072C6.svg?style=for-the-badge&logo=microsoftazure&logoColor=white) ![Terraform](https://img.shields.io/badge/terraform-%235835CC.svg?style=for-the-badge&logo=terraform&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white) ![Azure Networking](https://img.shields.io/badge/Azure_Networking-Hub_&_Spoke-0089D6?style=for-the-badge&logo=microsoftazure&logoColor=white) ![Checkov](https://img.shields.io/badge/Checkov-Security_Scan-success?style=for-the-badge)

> This project implements the core enterprise **Hub-and-Spoke** virtual network topology for the `Wojtech-Cloud` platform in `swedencentral`. Provisioned declaratively via Terraform and GitHub Actions (OIDC), it establishes a centralized connectivity hub (`vnet-hub`) peered bi-directionally with two isolated workload spokes—`vnet-spoke-ai-data` and `vnet-spoke-compute`—enforcing Zero-Trust subnet segmentation, default inbound internet denial (`Deny-Internet-Inbound`), and FinOps-controlled conditional deployment (`firewall_switch`) for Azure Firewall Premium.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Cloud Architecture](#cloud-architecture)
3. [Tech Stack & Azure Services](#tech-stack--azure-services)
4. [Infrastructure as Code (IaC)](#infrastructure-as-code-iac)
5. [CI/CD Pipelines](#cicd-pipelines)
6. [Network Topology & IP Address Management (IPAM)](#network-topology--ip-address-management-ipam)
7. [Security & Zero-Trust Segmentation](#security--zero-trust-segmentation)
8. [Verification & Deployment Evidence](#verification--deployment-evidence)
9. [Cost Optimization (FinOps)](#cost-optimization-finops)

---

## Project Overview

### Business Context

As cloud adoption scales beyond foundational identity and governance layers (Projects 01 and 02), workloads require strict network isolation, non-overlapping IP addressing, and centralized ingress/egress inspection points. Deploying all workloads into a flat virtual network creates lateral movement risks and administrative bottlenecks. This project builds a modular **Hub-and-Spoke** foundation separating shared network security services (`rg-network-hub`) from AI/Data services (`rg-spoke-ai-data`) and multi-tier Compute/AKS applications (`rg-spoke-compute`), preparing the landing zone for private endpoints, App Services, and containerized workloads in subsequent projects.

### Key Features

* **Three-Tier Resource Group Separation:** Isolates network lifecycle and RBAC boundaries across `rg-network-hub` (`Role = "Hub"`), `rg-spoke-ai-data` (`Role = "Spoke"`), and `rg-spoke-compute` (`Role = "Spoke"`), all tagged with `Env = "Network"` in compliance with Project 01 Azure Policies.
* **Non-Overlapping `/16` VNet Address Plan:** Cleanly allocates `10.1.0.0/16` (Hub), `10.2.0.0/16` (AI & Data Spoke), and `10.3.0.0/16` (Compute Spoke) alongside the existing `10.0.0.0/16` simulated on-premises VNet (`vnet-onpremises`).
* **Zero-Trust Baseline NSGs:** Dynamically injects a default `Deny-Internet-Inbound` rule (priority `4096`) across all spoke Network Security Groups (`nsg-spoke-ai-baseline`, `nsg-spoke-compute-baseline`) and enforces `private_endpoint_network_policies = "Enabled"` on Private Endpoint subnets.
* **FinOps Firewall Feature Flag (`firewall_switch`):** Includes complete Infrastructure as Code for a zone-redundant (`Zones 1, 2, 3`) **Azure Firewall Premium** (`afw-hub-central`) with DNS Proxy and IDPS (`Deny` mode), controlled via a boolean toggle (`default = false`) to preserve trial credits when active traffic inspection is not running.

---

## Cloud Architecture

Below is the architecture diagram illustrating the deployed Hub-and-Spoke resource groups, virtual networks, subnets, NSGs, and bi-directional VNet peerings in `swedencentral`.

### Architecture Diagram (SVG)

![Azure Cloud Architecture](./diagrams/All-Resources-Diagram.svg)

### Network & Traffic Flow

1. **Central Connectivity Hub (`vnet-hub` – `10.1.0.0/16`):**
   * Pre-provisioned with dedicated service subnets for **Azure Firewall** (`AzureFirewallSubnet`), **Azure Bastion** (`AzureBastionSubnet`), **VPN/ExpressRoute Gateway** (`GatewaySubnet`), and **Application Gateway** (`subnet-appgw`).
   * Connected via bi-directional VNet peerings (`allow_forwarded_traffic = true`) to both workload spokes (`peer-hub-to-spoke-ai` and `peer-hub-to-spoke-compute`).
2. **Spoke 1 – AI & Data Platform (`vnet-spoke-ai-data` – `10.2.0.0/16`):**
   * Dedicated to PaaS data stores, Key Vaults, and AI services accessed exclusively via **Private Endpoints** (`subnet-private-endpoints`, `10.2.1.0/24`) and VNet-integrated web applications (`subnet-appservice-integration`, `10.2.2.0/24` delegated to `Microsoft.Web/serverFarms`).
3. **Spoke 2 – Multi-Tier Compute & AKS (`vnet-spoke-compute` – `10.3.0.0/16`):**
   * Segmented into three application tiers: `subnet-web` (`10.3.1.0/24`), `subnet-api` (`10.3.2.0/24`), and `subnet-db` (`10.3.3.0/24`), each bound to `nsg-spoke-compute-baseline`.

---

## Tech Stack & Azure Services

| Category | Technology / Azure Service | Purpose |
| :--- | :--- | :--- |
| **Cloud Provider** | Microsoft Azure (`swedencentral`) | Primary cloud hosting region enforced by Azure Policy |
| **Core Networking** | Azure Virtual Network (VNet) & VNet Peering | Hub-and-Spoke isolation (`10.1.0.0/16`, `10.2.0.0/16`, `10.3.0.0/16`) with transit routing enabled |
| **Network Security** | Network Security Groups (NSGs) | Subnet-level micro-segmentation and Zero-Trust inbound internet blocking |
| **Perimeter Inspection** | Azure Firewall (`AZFW_VNet` / `Premium`) | Optional zone-redundant L3–L7 firewall with DNS Proxy & IDPS (`firewall_switch`) |
| **Subnet Delegation** | Azure App Service VNet Integration | Dedicated `/24` subnet delegated to `Microsoft.Web/serverFarms` |
| **Private Connectivity** | Azure Private Link / Private Endpoints | Dedicated subnet with `private_endpoint_network_policies = "Enabled"` |
| **IaC & State** | Terraform (`>= 1.10.0`) & Azure Blob Storage | Declarative network provisioning with remote OIDC state (`hub-spoke-base.tfstate`) |
| **CI/CD & Security** | GitHub Actions & Checkov | Static IaC security scanning, plan artifact review, and gated `production` deployment |

---

## Infrastructure as Code (IaC)

The Terraform configuration resides in `Project-03-Hub-and-Spoke/terraform/` and stores its remote state in the shared `sttfstatewojtech2026` storage account (`container = "tfstate"`, `key = "hub-spoke-base.tfstate"`) using Entra ID OIDC authentication (`use_azuread_auth = true`, `use_oidc = true`).

### Directory Structure

```text
Project-03-Hub-and-Spoke/
├── diagrams/
│   └── All-Resources-Diagram.svg  # Hub-and-Spoke network topology diagram
├── photos/                          # Deployment & verification screenshots (01–06)
└── terraform/
    ├── main.tf                      # RGs, Hub & Spoke VNets, Subnets, NSGs, Peerings, Conditional Firewall
    ├── providers.tf                 # Terraform & azurerm (~> 5.11.0) + OIDC backend
    └── variables.tf                 # Region validation, firewall_switch, firewall_sku, Zero-Trust NSG rule
```

### Key Terraform Resources (`main.tf`)

* **Resource Groups:** `azurerm_resource_group.rg_hub`, `rg_spoke_ai`, and `rg_spoke_compute` deployed in `swedencentral` with `Env = "Network"` and `Role` tags.
* **Hub Network (`vnet-hub`):** 4 subnets (`AzureFirewallSubnet`, `AzureBastionSubnet`, `GatewaySubnet`, `subnet-appgw`) + `nsg-hub-baseline` associated with `subnet-appgw`.
* **Spoke 1 (`vnet-spoke-ai-data`):** `subnet-private-endpoints` (with Private Endpoint network policies enabled) and `subnet-appservice-integration` (with `Microsoft.Web/serverFarms` delegation) + `nsg-spoke-ai-baseline`.
* **Spoke 2 (`vnet-spoke-compute`):** `subnet-web`, `subnet-api`, and `subnet-db` + `nsg-spoke-compute-baseline`.
* **Bi-Directional VNet Peerings:** `hub_to_ai` / `ai_to_hub` and `hub_to_compute` / `compute_to_hub` configured with `allow_forwarded_traffic = true` to support future hub firewall routing.
* **Conditional Azure Firewall (`count = var.firewall_switch ? 1 : 0`):**
  * `azurerm_public_ip.pip_fw` (`Standard`, `Zones ["1", "2", "3"]`)
  * `azurerm_firewall_policy.fw_policy` (`dns.proxy_enabled = true`, `intrusion_detection.mode = "Deny"` when `firewall_sku == "Premium"`)
  * `azurerm_firewall.fw_hub` (`AZFW_VNet`, `Zones ["1", "2", "3"]`)

---

## CI/CD Pipelines

Infrastructure deployment is executed via the multi-project GitHub Actions workflow (`.github/workflows/tf_infra_deployment.yml`), which at this stage of the portfolio managed two selectable project folders: `Project-01-AD-DC-Simulation-Entra-Cloud-Sync-Polcies` and `Project-03-Hub-and-Spoke`.

![GitHub Actions Workflow](./photos/01-workflow.png)

### Pipeline Stages

1. **Job 1: Checkov Scan & Terraform Plan (`plan`)**
   * Checks out the repository and executes **Checkov** (`bridgecrewio/checkov-action@v12`) scoped specifically to the selected project folder (`Project-03-Hub-and-Spoke/terraform`) with `soft_fail: false`.
   * *Intentional Checkov Suppressions (`skip_check`) for Project-03:*
     * `CKV2_AZURE_31`: Accommodates dedicated Azure service subnets (`AzureFirewallSubnet`, `AzureBastionSubnet`, `GatewaySubnet`) where Azure prohibits or does not require standard user-managed NSG attachments.
     * `CKV_AZURE_216`: Accommodates conditional/lab firewall deployment configurations where threat intelligence alert/deny tuning is managed dynamically via feature flags.
   * Authenticates via **OIDC** (`azure/login@v2`), runs `terraform init` and `terraform plan -out=tfplan`, publishes the execution plan summary, and uploads the `tfplan` artifact.
2. **Job 2: Approve & Execute (`execute`)**
   * Enforces a manual approval gate via the GitHub `production` environment before running `terraform apply -auto-approve tfplan` against `hub-spoke-base.tfstate`.

---

## Network Topology & IP Address Management (IPAM)

All virtual networks follow a structured `/16` CIDR allocation plan designed to prevent IP overlap across the entire `Wojtech-Cloud` enterprise portfolio:

| Virtual Network | Resource Group | Address Space | Subnet Name | Subnet Prefix | Role / Delegation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`vnet-hub`** | `rg-network-hub` | `10.1.0.0/16` | `AzureFirewallSubnet` | `10.1.1.0/26` | Reserved for `afw-hub-central` (64 IPs) |
| **`vnet-hub`** | `rg-network-hub` | `10.1.0.0/16` | `AzureBastionSubnet` | `10.1.2.0/26` | Reserved for Azure Bastion secure jump host |
| **`vnet-hub`** | `rg-network-hub` | `10.1.0.0/16` | `GatewaySubnet` | `10.1.3.0/27` | Reserved for VPN / ExpressRoute Gateway |
| **`vnet-hub`** | `rg-network-hub` | `10.1.0.0/16` | `subnet-appgw` | `10.1.4.0/24` | Application Gateway WAF ingress (`nsg-hub-baseline`) |
| **`vnet-spoke-ai-data`** | `rg-spoke-ai-data` | `10.2.0.0/16` | `subnet-private-endpoints` | `10.2.1.0/24` | Private Endpoints (`network_policies = Enabled`) |
| **`vnet-spoke-ai-data`** | `rg-spoke-ai-data` | `10.2.0.0/16` | `subnet-appservice-integration` | `10.2.2.0/24` | Delegated to `Microsoft.Web/serverFarms` |
| **`vnet-spoke-compute`** | `rg-spoke-compute` | `10.3.0.0/16` | `subnet-web` | `10.3.1.0/24` | Frontend / Web tier (`nsg-spoke-compute-baseline`) |
| **`vnet-spoke-compute`** | `rg-spoke-compute` | `10.3.0.0/16` | `subnet-api` | `10.3.2.0/24` | Application / API tier (`nsg-spoke-compute-baseline`) |
| **`vnet-spoke-compute`** | `rg-spoke-compute` | `10.3.0.0/16` | `subnet-db` | `10.3.3.0/24` | Backend Database tier (`nsg-spoke-compute-baseline`) |

---

## Security & Zero-Trust Segmentation

* **Default Deny Inbound Internet (`nsg_rule_zero_trust`):** Both `nsg-spoke-ai-baseline` and `nsg-spoke-compute-baseline` dynamically iterate over `var.nsg_rule_zero_trust` to enforce `Deny-Internet-Inbound` (Priority `4096`, Source `Internet`, Protocol `*`, Action `Deny`), ensuring no spoke workload can be directly exposed to public internet ingress.
* **Private Endpoint Policy Enforcement:** `subnet-private-endpoints` explicitly sets `private_endpoint_network_policies = "Enabled"`, allowing NSG rules and User-Defined Routes (UDRs) to inspect traffic destined for Private Endpoints.
* **Hub-and-Spoke Lateral Isolation:** Because VNet peering is non-transitive by default in Azure, `vnet-spoke-ai-data` and `vnet-spoke-compute` cannot communicate directly with each other unless explicitly routed through a central Network Virtual Appliance / Azure Firewall in `vnet-hub` (`allow_forwarded_traffic = true`).
* **Azure Firewall Premium Capabilities:** When `firewall_switch = true` is toggled, `afwp-hub-default` enables **DNS Proxy** (for FQDN-based network filtering) and **Intrusion Detection and Prevention System (IDPS)** in active `Deny` mode across Availability Zones 1, 2, and 3.

---

## Verification & Deployment Evidence

Complete visual verification of the CI/CD execution, Terraform state, resource groups, and Hub VNet configuration is stored in the `/photos` directory:

* **CI/CD Pipeline & Remote State:**

Successful GitHub Actions Workflow (`Project-03-Hub-and-Spoke/terraform`): ![GitHub Actions Workflow](./photos/01-workflow.png)

Remote Terraform State (`hub-spoke-base.tfstate`): ![Remote Terraform State](./photos/02-tfstate.png)

* **Azure Resource Groups & Hub Network Topology:**

Subscription Resource Groups Overview (`rg-network-hub`, `rg-spoke-ai-data`, `rg-spoke-compute`): ![Resource Groups View](./photos/03-resource-groups-view.png)

Hub Virtual Network Properties (`vnet-hub` – `10.1.0.0/16`, Tag `Env: Network`): ![Hub VNet Properties](./photos/04-vnet-hub-prop.png)

Hub Subnets Configuration (`AzureFirewallSubnet`, `GatewaySubnet`, `AzureBastionSubnet`, `subnet-appgw`): ![Hub VNet Subnets](./photos/05-vnet-hub-subnets.png)

Hub-to-Spoke Bi-Directional VNet Peerings (`peer-hub-to-spoke-ai`, `peer-hub-to-spoke-compute`): ![Hub VNet Peerings](./photos/06-vnet-hub-peering.png)

---

## Cost Optimization (FinOps)

* **Conditional Azure Firewall Toggle (`firewall_switch = false`):** Azure Firewall Premium incurs significant hourly fixed charges (\~\$1.75/hour + data processing). By wrapping `azurerm_firewall`, `azurerm_firewall_policy`, and `azurerm_public_ip` in `count = var.firewall_switch ? 1 : 0`, the entire Hub-and-Spoke VNet, Subnet, NSG, and Peering foundation runs at **\$0.00/hour** while remaining ready to spin up the firewall on demand for live traffic inspection labs.
* **Zero-Cost Core Networking:** Azure Virtual Networks, Subnets, and Network Security Groups incur no baseline hourly fees, and intra-region VNet peering traffic is billed only per GB transferred during active lab testing.
* **Clean Lifecycle Teardown:** Supports on-demand environment destruction via the `destroy` option in `workflow_dispatch`.