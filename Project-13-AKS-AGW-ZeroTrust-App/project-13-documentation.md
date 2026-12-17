# Project 13: Zero-Trust AKS Application Gateway WAF v2 & Cloud-Native Web Application

![Azure](https://img.shields.io/badge/azure-%230072C6.svg?style=for-the-badge&logo=microsoftazure&logoColor=white) ![Terraform](https://img.shields.io/badge/terraform-%235835CC.svg?style=for-the-badge&logo=terraform&logoColor=white) ![Kubernetes](https://img.shields.io/badge/kubernetes-%23326ce5.svg?style=for-the-badge&logo=kubernetes&logoColor=white) ![Python](https://img.shields.io/badge/python-3.9-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54) ![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white) ![WAF v2](https://img.shields.io/badge/Security-WAF_v2_OWASP_3.2_%26_Calico-107C10?style=for-the-badge)

> This project delivers an **end-to-end Zero-Trust ingress and application architecture** connecting a public-facing **Azure Application Gateway WAF v2 (`OWASP 3.2` in `Prevention` mode)** in the Hub VNet (`subnet-appgw`) to a private **Azure Kubernetes Service (AKS) Internal Load Balancer (`10.3.1.250`)** in `subnet-web` (`vnet-spoke-compute`). A containerized Python Flask web application (`zero-trust-web:v1.0.0`), built and stored in the private Azure Container Registry (`acrspokecomputeghww9`), runs across 2 AKS pod replicas protected by **Calico Kubernetes NetworkPolicies** and **NSG micro-segmentation**, reading its `DatabaseConnectionString` dynamically from memory (`tmpfs`) via **Entra Workload Identity** and the **Key Vault CSI Secrets Store Driver**.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Cloud Architecture](#cloud-architecture)
3. [Tech Stack & Azure Services](#tech-stack--azure-services)
4. [Infrastructure as Code (IaC) & Application Source](#infrastructure-as-code-iac--application-source)
5. [CI/CD Pipelines](#cicd-pipelines)
6. [Zero-Trust Ingress & Defense-in-Depth Controls](#zero-trust-ingress--defense-in-depth-controls)
7. [Verification & End-to-End Validation Evidence](#verification--end-to-end-validation-evidence)
8. [Cost Optimization (FinOps)](#cost-optimization-finops)

---

## Project Overview

### Business Context

Exposing containerized microservices directly via public Kubernetes `LoadBalancer` services bypasses centralized perimeter security inspection and expands the external attack surface. In an enterprise Hub-and-Spoke topology, all external HTTP/HTTPS traffic must terminate at a centralized **Web Application Firewall (WAF v2)** in the Hub network, traverse VNet peering into an **Internal Load Balancer** in the workload Spoke, and reach only explicitly authorized pods. This project integrates the networking foundation (Project 03), private AKS & ACR platform (Project 11), and Workload Identity + Key Vault CSI secret injection (Project 12) into a live, verifiable multi-replica cloud-native application.

### Key Features

* **Centralized Hub Ingress with WAF v2 (`agw-hub-zerotrust`):** Deployed across Availability Zones `1, 2, 3` in `subnet-appgw` (`10.1.4.0/24`) with autoscaling (`1–2` instances), static zone-redundant Public IP (`pip-agw-hub-central`: `172.130.184.12`), and WAF policy `wafpol-agw-hub-zerotrust` (`OWASP 3.2`, `Prevention` mode).
* **Private AKS Internal Load Balancer (`zero-trust-web-ilb`):** Exposes the `zero-trust-web-deployment` (`2` replicas) exclusively on internal IP `10.3.1.250` inside `subnet-web` (`vnet-spoke-compute`), with custom health probes targeting `/healthz` (`HTTP 200`).
* **Multi-Layer Network Micro-Segmentation (NSG + Calico):** Restricts Hub `nsg-hub-baseline` inbound access to `GatewayManager` (`65200-65535`) and `Internet` (`80`), limits Spoke `nsg-spoke-compute-baseline` inbound traffic strictly to the App Gateway subnet (`10.1.4.0/24`) and `AzureLoadBalancer` probes, and enforces pod-level ingress filtering via Calico `NetworkPolicy` (`allow-only-agw-and-internal`).
* **Automated Private ACR Image Build Pipeline:** GitHub Actions temporarily opens `acrspokecomputeghww9` firewall rules, builds and pushes `zero-trust-web:v1.0.0` via `az acr build` (ACR Tasks), and immediately locks public network access back down (`--public-network-enabled false --default-action Deny`).
* **Secretless Runtime Architecture:** Application pods run as `sa-zero-trust-app` (`azure.workload.identity/use: "true"`), mounting `/mnt/secrets-store/DatabaseConnectionString` in read-only RAM (`tmpfs`) and rendering masked secret verification alongside pod hostname/IP and `X-Forwarded-For` proxy headers.

---

## Cloud Architecture

Below is the architecture diagram illustrating the traffic and identity flow across the Hub Application Gateway WAF v2 (`subnet-appgw`), VNet peering to `vnet-spoke-compute`, AKS Internal Load Balancer (`10.3.1.250` in `subnet-web`), multi-replica Flask pods, Private ACR (`acrspokecomputeghww9`), and Key Vault CSI secret mounting (`kvspokecomputek4izr6`).

### Architecture Diagram (SVG)

![Azure Cloud Architecture](./diagrams/All-Resources-Diagram.svg)

### End-to-End Request & Security Flow

1. **Perimeter WAF Inspection (Hub VNet — `10.1.4.0/24`):**
   * Client HTTP requests arrive at `pip-agw-hub-central` (`172.130.184.12`), pass through `nsg-hub-baseline`, and are inspected by `wafpol-agw-hub-zerotrust` (`OWASP 3.2` in `Prevention` mode).
   * `agw-hub-zerotrust` appends reverse-proxy headers (`X-Forwarded-For`, `X-Forwarded-Proto`, `X-Appgw-Trace-Id`) and forwards traffic to backend pool `be-pool-aks-spoke-compute` (`10.3.1.250`).
2. **Spoke VNet Routing & Internal Load Balancing (`10.3.1.250`):**
   * Traffic traverses Hub-to-Spoke VNet peering into `subnet-web`, passing `nsg-spoke-compute-baseline` (`Allow-Hub-AppGW-To-AKS-InternalLB` from `10.1.4.0/24`) and Calico `NetworkPolicy` (`allow-only-agw-and-internal`).
   * The internal Azure Load Balancer (`zero-trust-web-ilb`) distributes requests across the 2 `zero-trust-web-deployment` pod replicas (`192.168.0.0/16` overlay network), while continuous health probes poll `/healthz` every 30 seconds.
3. **Secretless Secret Retrieval (Workload Identity + CSI):**
   * Inside each pod (`app.py`), Flask reads `/mnt/secrets-store/DatabaseConnectionString` mounted from Azure Key Vault via OIDC Workload Identity (`sa-zero-trust-app`) and displays a masked preview (`Server=tcp:sql-zerotrust.******`) without storing any credentials in container images or environment variables.

---

## Tech Stack & Azure Services

| Category | Service / Technology | Purpose |
| :--- | :--- | :--- |
| **Ingress & WAF** | Azure Application Gateway `WAF_v2` & WAF Policy | Zone-redundant L7 load balancer (`172.130.184.12`) with `OWASP 3.2` ruleset in `Prevention` mode |
| **Internal Load Balancing** | Kubernetes `Service` (`LoadBalancer` Internal) | Exposes AKS workload privately on `10.3.1.250` inside `vnet-spoke-compute/subnet-web` |
| **Pod Micro-Segmentation** | Calico `NetworkPolicy` & Azure NSGs | Enforces L3/L4 perimeter (`nsg-hub-baseline`, `nsg-spoke-compute-baseline`) and pod-level ingress rules |
| **Web Application** | Python `3.9-slim`, Flask `3.0.0`, Tailwind CSS | Serves `/` (pod metadata, masked Key Vault secret, HTTP headers) and `/healthz` health probe endpoint |
| **Container Registry & Auth** | Private ACR (`acrspokecomputeghww9`) & Workload Identity | Stores `zero-trust-web:v1.0.0` privately; pods pull images via `AcrPull` and mount secrets via Key Vault CSI |
| **IaC & CI/CD** | Terraform (`>= 1.10.0`), `alekc/kubectl`, `kubelogin` & GitHub Actions | Dedicated workflow (`tf_infra_deploy_P13_K8s.yml`) building ACR image & deploying Azure + K8s resources |

---

## Infrastructure as Code (IaC) & Application Source

The Terraform configuration resides in `Project-13-AKS-AGW-ZeroTrust-App/terraform/`, while the containerized Flask web application source code resides in `Project-13-AKS-AGW-ZeroTrust-App/src/`. Remote state is stored in `aks-agw-zerotrust-app.tfstate` inside `sttfstatewojtech2026` (`container = "tfstate"`) using OIDC authentication.

### Directory Structure

```text
Project-13-AKS-AGW-ZeroTrust-App/
├── diagrams/
│   └── All-Resources-Diagram.svg                  # End-to-end Hub WAF v2, AKS Internal LB & Workload Identity diagram
├── photos/                                        # CI/CD, Application Gateway WAF v2, Backend Health, Live App & FinOps screenshots (01–10)
├── src/
│   ├── app.py                                     # Flask application reading /mnt/secrets-store/DatabaseConnectionString & exposing /healthz
│   ├── Dockerfile                                 # Lightweight python:3.9-slim container image exposing port 80
│   ├── requirements.txt                           # Python dependencies (Flask==3.0.0, Werkzeug==3.0.1)
│   └── templates/
│       └── index.html                               # Responsive diagnostic UI displaying Pod Replica info, Masked Secret & AppGW Headers
└── terraform/
    ├── main.tf                                    # NSG rules, Public IP, WAF Policy, Application Gateway v2, K8s Deployment, Internal LB & Calico Policy
    ├── outputs.tf                                 # Exports application_gateway_public_ip and aks_internal_lb_ip (10.3.1.250)
    ├── providers.tf                               # Terraform, azurerm (~> 5.11.0), random (~> 3.6.0) & alekc/kubectl (~> 2.1.0) via kubelogin
    └── variables.tf                               # Input variables & validation rules (swedencentral, WAF_v2 SKU, k8s namespace, image tag v1.0.0)
```

### Key Terraform & Application Components (`main.tf` & `src/`)

* **Cross-Project Data Sources:** References **Project 03** networking (`rg-network-hub`, `subnet-appgw`, `nsg-hub-baseline`, `rg-spoke-compute`, `subnet-web`, `nsg-spoke-compute-baseline`), **Project 11** (`aks-spoke-compute-ghww9`, `acrspokecomputeghww9`), and **Project 12** (`sa-zero-trust-app`, `azure-kvname-wi`).
* `azurerm_network_security_rule` (4 rules): Opens `GatewayManager` (`65200-65535`) and `Internet` (`80`) on `nsg-hub-baseline`, and permits `10.1.4.0/24` (`80`, `30000-32767`) plus `AzureLoadBalancer` health probes on `nsg-spoke-compute-baseline`.
* `azurerm_web_application_firewall_policy.waf_policy` & `azurerm_application_gateway.agw_hub`: Configures `wafpol-agw-hub-zerotrust` (`OWASP 3.2`, `Prevention` mode) and zone-redundant `agw-hub-zerotrust` routing HTTP traffic to `10.3.1.250` with `/healthz` health probing.
* `kubectl_manifest.app_deployment`, `app_internal_lb_service` & `calico_network_policy`: Deploys `2` replicas of `zero-trust-web:v1.0.0` (`allowPrivilegeEscalation: false`, read-only CSI mount), binds internal Load Balancer IP `10.3.1.250` in `subnet-web`, and enforces Calico `NetworkPolicy` (`allow-only-agw-and-internal`).
* `src/app.py` & `src/templates/index.html`: Reads `/mnt/secrets-store/DatabaseConnectionString` from RAM (`tmpfs`), masks sensitive connection string details (`raw_secret[:25] + "******"`), renders pod hostname/IP and HTTP proxy headers (`X-Forwarded-For`, `X-Appgw-Trace-Id`), and exposes `/healthz` for Application Gateway probes.

---

## CI/CD Pipelines

Project 13 uses a dedicated GitHub Actions workflow (`.github/workflows/tf_infra_deploy_P13_K8s.yml`) that combines **Checkov IaC security scanning**, **temporary firewall-controlled `az acr build` image creation** in the private ACR, and **`kubelogin`-authenticated Terraform deployment**.

![GitHub Actions Project-13 Workflow Apply](./photos/01-workflow.png)

### Pipeline Stages & Checkov Governance

1. **Job 1: Checkov Scan, Private ACR Build & Terraform Plan (`plan`)**
   * Runs **Checkov** (`bridgecrewio/checkov-action@v12`) against `Project-13-AKS-AGW-ZeroTrust-App/terraform` (`soft_fail: false`).
   * *Documented Lab/FinOps Checkov Suppressions (`skip_check`):* `CKV_AZURE_41`, `CKV_AZURE_42`, `CKV_AZURE_109`, `CKV_AZURE_110`, `CKV_AZURE_114`, `CKV_AZURE_189`, `CKV2_AZURE_31`, `CKV2_AZURE_32`, `CKV_AZURE_120`, `CKV_AZURE_217`, `CKV_AZURE_218`, `CKV_AZURE_160` — applied intentionally for lab/FinOps scope (testing unencrypted HTTP port 80 ingress on a raw public IP without custom TLS domain certificates, using NSG rules rather than WAF custom exclusions, and maintaining compatibility with shared baseline rules).
   * Logs into Azure via **OIDC**, installs `kubelogin` (`sudo az aks install-cli`), dynamically discovers `acrspokecomputeghww9`, temporarily enables ACR public access (`--public-network-enabled true --default-action Allow`), builds and pushes `zero-trust-web:v1.0.0` via `az acr build`, and immediately disables public ACR access (`--public-network-enabled false --default-action Deny`).
   * Initializes Terraform, generates `tfplan`, publishes the plan summary, and uploads the plan artifact.
2. **Job 2: Approve & Execute (`execute`)**
   * Requires manual approval in the `production` environment, installs `kubelogin`, and applies `tfplan` into `aks-agw-zerotrust-app.tfstate`.

---

## Zero-Trust Ingress & Defense-in-Depth Controls

| Layer | Security Control | Implementation Details |
| :--- | :--- | :--- |
| **Layer 7 Perimeter** | WAF v2 (`OWASP 3.2` Prevention) | Blocks SQLi, XSS, and OWASP Top 10 exploits at `agw-hub-zerotrust` before traffic enters VNet peering |
| **Hub & Spoke NSGs** | Subnet-Scoped Firewall Rules | Restricts `subnet-appgw` inbound to `Internet:80` & `GatewayManager` and `subnet-web` inbound strictly to `10.1.4.0/24` |
| **Private Workload IP** | AKS Internal Load Balancer (`10.3.1.250`) | Eliminates public IPs on AKS nodes and services; cluster workload is reachable only via Hub VNet peering |
| **Pod Network Policy** | Calico `NetworkPolicy` | Enforces whitelist-only ingress (`10.1.4.0/24`, `10.3.0.0/16`, `192.168.0.0/16`, `168.63.129.16/32`) on TCP port `80` |
| **Supply Chain & Runtime** | Private ACR + Workload Identity CSI | Image built via ACR Tasks and pulled passwordlessly (`AcrPull`); secrets mounted read-only in RAM (`tmpfs`) |

---

## Verification & End-to-End Validation Evidence

All 10 verification screenshots confirming CI/CD execution, Application Gateway WAF v2 configuration, backend health probing, live web application rendering, and FinOps cost shutdown are stored in `/photos`:

* **CI/CD Deployment & Remote State:**

GitHub Actions Apply Run (`Project-13-AKS-AGW-ZeroTrust-App/terraform` with `az acr build` and `kubelogin`): ![Workflow Apply Run](./photos/01-workflow.png)

Remote Terraform State Container (`aks-agw-zerotrust-app.tfstate` alongside all 12 deployed state files): ![Remote Terraform State](./photos/02-tfstate.png)

* **Application Gateway WAF v2 (`agw-hub-zerotrust`) & Backend Pool Health:**

Application Gateways Overview (`agw-hub-zerotrust` in `rg-network-hub`, `Sweden Central`): ![Application Gateway List](./photos/03-app-gateway-list.png)

Application Gateway Properties (`WAF V2` Tier, Availability Zones `2, 3, 1`, `vnet-hub/subnet-appgw`, Frontend Public IP `172.130.184.12`): ![Application Gateway Properties](./photos/04-agw-hub-zerotrust-prop.png)

Backend Pools Overview (`be-pool-aks-spoke-compute` linked to `rule-route-to-aks-spoke`): ![Backend Pools Overview](./photos/05-agw-hub-zerotrust-backend-pools.png)

Backend Pool Target Configuration (`10.3.1.250` — AKS Internal Load Balancer IP in `subnet-web`): ![Backend Pool Target](./photos/06-agw-hub-zerotrust-backend-pool-prop.png)

Backend Health Verification (`10.3.1.250` Status: `Healthy`, Port `80`, `Success. Received 200 status code` from `/healthz`): ![Backend Health Status](./photos/07-agw-hub-zerotrust-backend-health.png)

* **Live Application Validation (`http://172.130.184.12`):**

Live Web Application Top View (Serving Pod `zero-trust-web-deployment-68db75f95c-996jw`, Pod IP `192.168.1.139`, Masked Key Vault CSI Secret `Server=tcp:sql-zerotrust.******`): ![Live Web Application Overview](./photos/08-web-app-overview.png)

Live Web Application HTTP Headers View (`X-Forwarded-Proto: http`, `X-Forwarded-Port: 80`, `X-Forwarded-For`, and `X-Appgw-Trace-Id` confirming traffic traversal through Hub WAF v2): ![Live Web Application HTTP Headers](./photos/09-web-app-overview-2.png)

* **Post-Validation Cost Shutdown (FinOps):**

Stopping Application Gateway via Azure CLI (`az network application-gateway stop -g rg-network-hub -n agw-hub-zerotrust`): ![Stop Application Gateway FinOps](./photos/10-agw-hub-zerotrust-stop.png)

---

## Cost Optimization (FinOps)

* **On-Demand Application Gateway Shutdown:** Because Application Gateway `WAF_v2` incurs continuous hourly fixed and capacity-unit charges (\~\$250+/month if left running 24/7), the gateway is stopped immediately after end-to-end validation using `az network application-gateway stop -g rg-network-hub -n agw-hub-zerotrust` (`10-agw-hub-zerotrust-stop.png`), eliminating compute billing while preserving the Terraform configuration and IP allocations.
* **Bounded Autoscaling (`min_capacity = 1`, `max_capacity = 2`):** Prevents unexpected horizontal scaling cost spikes under traffic bursts while maintaining availability across zones.
* **Lightweight Pod Footprint & Shared Infrastructure:** Reuses the existing `aks-spoke-compute-ghww9` cluster (Project 11), `kvspokecomputek4izr6` Key Vault (Project 12), and Hub-and-Spoke VNet peering (Project 03), running 2 minimal `python:3.9-slim` replicas (`100m` CPU / `128Mi` RAM each).