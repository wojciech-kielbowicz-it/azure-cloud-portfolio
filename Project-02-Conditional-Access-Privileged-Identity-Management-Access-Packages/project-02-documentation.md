# Project 02: Zero-Trust Identity Security – Conditional Access, PIM & Access Packages

![Microsoft Entra ID](https://img.shields.io/badge/Microsoft_Entra_ID-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white) ![Zero Trust](https://img.shields.io/badge/Security-Zero_Trust-005A9E?style=for-the-badge&logo=microsoft&logoColor=white) ![Conditional Access](https://img.shields.io/badge/Conditional_Access-16_Policies-2B579A?style=for-the-badge&logo=shield&logoColor=white) ![Entra PIM](https://img.shields.io/badge/Entra_PIM-Just_In_Time-107C10?style=for-the-badge&logo=microsoftazure&logoColor=white) ![Identity Governance](https://img.shields.io/badge/ID_Governance-Access_Packages-5C2D91?style=for-the-badge&logo=microsoftazure&logoColor=white)

> This project implements a comprehensive Zero-Trust identity security and governance framework on top of the `Wojtech-Cloud` hybrid tenant established in Project 01. It enforces granular access controls via 16 Microsoft Entra Conditional Access policies, eliminates standing administrative privileges using Privileged Identity Management (PIM) with role-assignable security groups, and automates time-bound, approval-driven travel exceptions through Microsoft Entra Identity Governance Access Packages.

---

## Table of Contents

 1. [Project Overview](#project-overview)
 2. [Identity Security Architecture](#identity-security-architecture)
 3. [Tech Stack & Entra ID Services](#tech-stack--entra-id-services)
 4. [Project Structure](#project-structure)
 5. [Conditional Access Policy Matrix](#conditional-access-policy-matrix)
 6. [Identity Governance & Access Packages](#identity-governance--access-packages)
 7. [Privileged Identity Management (PIM)](#privileged-identity-management-pim)
 8. [Security & Compliance](#security--compliance)
 9. [Verification & Deployment Evidence](#verification--deployment-evidence)
10. [Licensing & Cost Optimization (FinOps)](#licensing--cost-optimization-finops)

---

## Project Overview

### Business Context

Having synchronized 100 corporate users and departmental security groups into Microsoft Entra ID in Project 01, the organization must protect its cloud perimeter against credential theft, unauthorized administrative portal access, legacy protocol abuse, and risky sign-ins. At the same time, security controls cannot block legitimate business operations—such as employees traveling internationally or engineers requiring temporary elevated permissions. This project balances strict Zero-Trust enforcement with self-service, auditable governance workflows.

### Key Features

* **16-Policy Conditional Access Baseline:** Comprehensive defense-in-depth covering phishing-resistant MFA for admins, legacy authentication blocking, geofencing (`Poland` & `Sweden` only), token protection, BYOD mobile app protection, device compliance checks, and Identity Protection risk remediation.
* **Dynamic Geo-Location Exception Workflow:** Integrates Conditional Access exclusions with **Entra ID Entitlement Management (`Access Packages`)**, allowing eligible Operations employees (`SG-Operations`) to self-request temporary international travel access (`AP-Temporary-Travel`) for up to 7 days upon manager/approver sign-off.
* **Zero Standing Privilege (ZSP) via PIM:** Replaces permanent administrative assignments with Just-In-Time (JIT) elevation backed by dedicated PIM security groups (`SG-PIM-Global-Admin`, `SG-PIM-Intune-And-User-Admins`, `SG-PIM-Security-And-User-Admins`).
* **Break Glass & Report-Only Safety:** Implements dedicated emergency exclusion groups (`00-Break-Glass`) and stages policies in `Report-only` mode prior to enforcement to prevent accidental tenant lockout.

---

## Identity Security Architecture

### Zero-Trust Control Flow

1. **Authentication & Signal Evaluation:** Every sign-in request to `Wojtech-Cloud` (`wojtech-cloud.com`) is evaluated in real time against user role, group membership, device platform/compliance state, network location, client app protocol, and Entra ID Protection risk signals.
2. **Portal & Perimeter Hardening:**
   * Non-privileged users are explicitly blocked from accessing administrative portals (`CA-Block-Admin-Portal`, returning `AADSTS53003`).
   * Sign-ins originating outside Poland or Sweden are denied (`CA-Geo-Poland-Sweden-Only`) unless the user holds an active, approved membership in `SG-Temporary-Travel`.
3. **Self-Service Governance (`My Access`):**
   * Traveling employees request `AP-Temporary-Travel` via `myaccess.microsoft.com` with business justification.
   * Designated approvers (`SG-Temporary-Travel-Access-Approvers`) review and approve the request, automatically provisioning time-bound membership (max 7 days) into `SG-Temporary-Travel`.
4. **Just-In-Time Privilege Elevation (`PIM`):**
   * Administrators operate with standard user permissions during daily tasks and activate elevated roles (e.g., `Global Administrator`) on demand through PIM.

---

## Tech Stack & Entra ID Services

| Category | Technology / Service | Purpose |
| :--- | :--- | :--- |
| **Identity Provider** | Microsoft Entra ID (`Premium P2`) | Core cloud identity plane (`Wojtech-Cloud` tenant) |
| **Access Control** | Microsoft Entra Conditional Access | Policy-based Zero-Trust enforcement across users, apps, devices, and locations |
| **Threat Detection** | Microsoft Entra ID Protection | Real-time sign-in risk and user risk evaluation and remediation |
| **Privileged Access** | Privileged Identity Management (PIM) | Just-In-Time (JIT) role activation and auditable privilege elevation |
| **Lifecycle Governance** | Entra ID Entitlement Management | Self-service, approval-based, time-limited `Access Packages` |
| **Testing & Validation** | Proton VPN (`Netherlands` endpoint) | Simulating out-of-region sign-ins to validate geofencing and travel exceptions |

---

## Project Structure

This project is implemented directly within the **Microsoft Entra Admin Center** (`entra.microsoft.com`) and **My Access Portal** (`myaccess.microsoft.com`), leveraging the synchronized hybrid identities and security groups created in Project 01.

```text
Project-02-Conditional-Access-Privileged-Identity-Management-Access-Packages/
└── photos/                        # Deployment & verification screenshots (01–16)
```

---

## Conditional Access Policy Matrix

A total of **16 Conditional Access policies** were designed and deployed following Microsoft Zero-Trust naming and exclusion best practices (staged in `Report-only` mode for impact analysis and selectively toggled to `On` during live enforcement tests):

| Policy Name | Target Scope / Condition | Access Control (Grant / Session) | Purpose |
| :--- | :--- | :--- | :--- |
| **CA-Admins-Req-PhishResistant-MFA** | Privileged administrative roles / PIM groups | Grant: Phishing-resistant MFA strength | Protects high-privilege accounts against AiTM/phishing attacks |
| **CA-BYOD-Mobile-App-Protection** | iOS & Android unmanaged mobile devices | Grant: Require App Protection Policy (MAM) | Secures corporate data on personal mobile devices |
| **CA-Block-Admin-Portal** | All users (excluding Break Glass & `SG-PIM-*` groups) targeting Azure/Entra Admin Portals | Grant: **Block access** | Prevents standard users from enumerating or accessing management planes |
| **CA-Block-Legacy-Auth** | All users using Exchange ActiveSync / Other legacy clients | Grant: **Block access** | Eliminates protocols that do not support modern MFA |
| **CA-Block-Unknown-Device-Platform** | Sign-ins from unsupported or spoofed OS platforms | Grant: **Block access** | Reduces attack surface from unrecognized user agents |
| **CA-Geo-Poland-Sweden-Only** | All users (excluding Break Glass & `SG-Temporary-Travel`) outside `Allowed-Poland-Sweden` | Grant: **Block access** | Restricts access strictly to operational countries unless travel is approved |
| **CA-High-User-Risk-Remediation** | Users flagged with `High` user risk (ID Protection) | Grant: Require MFA + Password change | Automatically remediates compromised credentials |
| **CA-Office365-Req-Company-Devices** | Users accessing Office 365 cloud apps | Grant: Require compliant / Hybrid Entra joined device | Ensures M365 workloads are accessed from trusted endpoints |
| **CA-Persistent-Admin-Sessions** | Administrative roles / portals | Session: Sign-in frequency + Non-persistent browser session | Prevents session hijacking on privileged browser sessions |
| **CA-Protect-Device-Registration** | Security info / device join registration action | Grant: Require MFA / Trusted location | Stops unauthorized device registration by attackers |
| **CA-Risky-SignIn-Reverify** | Sign-ins flagged with `Medium` or `High` sign-in risk | Grant: Require MFA re-authentication | Challenges anomalous sign-in attempts in real time |
| **CA-Security-Registration-Trusted-Or-MFA** | Users registering MFA/SSPR security info | Grant: Require MFA or Trusted Network | Secures initial credential enrollment |
| **CA-Token-Protection-Azure** | Users accessing Azure management endpoints | Session: Require Token Protection (token binding) | Prevents replay of stolen refresh/access tokens |
| **CA-Token-Protection-Desktop-App** | Desktop client applications | Session: Require Token Protection | Cryptographically binds tokens to the device |
| **CA-Unmanaged-Device-Persistent-Only** | Sign-ins from unmanaged browsers/devices | Session: Disable persistent browser session | Forces re-authentication when browser closes on unmanaged hosts |
| **CA-Users-Req-MFA** | All standard users across all cloud apps | Grant: Require Multifactor Authentication | Enforces baseline MFA across the entire tenant |

---

## Identity Governance & Access Packages

To avoid manual administrative overhead when employees travel abroad—and to prevent permanent exemptions from `CA-Geo-Poland-Sweden-Only`—an automated **Entitlement Management** workflow was built:

### 1. Access Package Configuration (`AP-Temporary-Travel`)

* **Catalog:** `General`
* **Resource Role Included:** Security Group `SG-Temporary-Travel` (`Member` role) — this group is explicitly excluded from the `CA-Geo-Poland-Sweden-Only` policy.
* **Target Audience (Who can get access):** Members of `SG-Operations` (Operations department users synchronized from on-premises AD).
* **Request & Approval Policy:**
  * **Requestor Justification:** Required (`Yes`).
  * **Approval:** 1-stage approval required (`Yes`), routed to members of `SG-Temporary-Travel-Access-Approvers`.
  * **Lifecycle:** Time-limited assignment for a maximum of **7 days** (with extension option), after which Entra ID automatically revokes group membership and re-applies the geofence.

### 2. End-to-End Validation Scenario

1. **Out-of-Region Block Test:** User `Barbara Davis` (`barbara.davis@wojtech-cloud.com`, member of `SG-Operations`) connected via **Proton VPN (`Amsterdam NL-FREE#102`, Netherlands)**. Attempting to sign in triggered `CA-Geo-Poland-Sweden-Only`, blocking access (*"You cannot access this right now"*).
2. **Self-Service Request:** `Barbara Davis` navigated to `myaccess.microsoft.com` and submitted a request for `AP-Temporary-Travel`.
3. **Manager/Approver Sign-Off:** Approver `Andrew Anderson` (`andrew.anderson@wojtech-cloud.com`, member of `SG-Temporary-Travel-Access-Approvers`) reviewed and approved the pending request in the **My Access Approvals** portal.
4. **Verified Access:** Following automatic provisioning into `SG-Temporary-Travel`, `Barbara Davis` successfully signed in to `myaccount.microsoft.com` while remaining connected to the **Netherlands VPN** endpoint, with assignment expiration clearly tracked (`1 expiring`).

---

## Privileged Identity Management (PIM)

To enforce the Principle of Least Privilege and eliminate standing Global Administrator accounts (aside from excluded Break Glass accounts), administrative roles were bound to **Role-Assignable Security Groups** in **Microsoft Entra PIM**:

* **PIM Role-Assignable Groups:**
  * `SG-PIM-Global-Admin` (assigned as **Eligible** for the `Global Administrator` directory role)
  * `SG-PIM-Intune-And-User-Admins`
  * `SG-PIM-Security-And-User-Admins`
* **Just-In-Time (JIT) Elevation Flow:**
  1. Group `SG-PIM-Global-Admin` was configured with a **Permanent Eligible** assignment to `Global Administrator` at tenant scope (`Wojtech-Cloud`).
  2. Standard user `Barbara Harris` (`barbara.harris@wojtech-cloud.com`) navigated to **Privileged Identity Management → My roles → Microsoft Entra roles** and initiated activation for `Global Administrator`.
  3. PIM executed its 3-stage validation pipeline (*Processing request → Validating activation → Activation completed successfully*), temporarily elevating `Barbara Harris` to `Global Administrator` (`High privileged role assignments: 4`).

---

## Security & Compliance

* **Emergency Access Protection:** Break Glass accounts (`bg_adm_01`, `bg_adm_02`) are grouped under `00-Break-Glass` and systematically excluded from blocking Conditional Access policies (`CA-Block-Admin-Portal`, `CA-Geo-Poland-Sweden-Only`) to guarantee recovery access during misconfigurations or service outages.
* **Defense-in-Depth Admin Isolation:** Even before elevating privileges via PIM, only members of `SG-PIM-*` groups are exempted from `CA-Block-Admin-Portal`. Standard users receive error `AADSTS53003` when attempting to open administrative blades.
* **Time-Bound Access & Auditability:** Both PIM role activations and `AP-Temporary-Travel` memberships are strictly time-boxed and logged in Entra Audit Logs, ensuring privileges automatically expire without manual cleanup.

---

## Verification & Deployment Evidence

Complete visual verification of all policies, governance workflows, and PIM activations is stored in the `/photos` directory:

* **Conditional Access Policies & Portal Hardening:**

Conditional Access Policies Overview (16 Policies): ![Conditional Access Policies Overview](./photos/01-CA-policies.png)

CA-Block-Admin-Portal Configuration & Exclusions: ![CA-Block-Admin-Portal Configuration](./photos/02-CA-Block-Admin-Portal.png)

CA-Block-Admin-Portal Enforcement (`AADSTS53003`): ![CA-Block-Admin-Portal Effect](./photos/03-CA-Block-Admin_Portal-effect.png)

CA-Geo-Poland-Sweden-Only Policy Configuration: ![CA-Geo-Poland-Sweden-Only Configuration](./photos/04-CA-Geo-Poland-Sweden-Only.png)

* **Identity Governance (`Access Packages`) & Geofencing Test:**

AP-Temporary-Travel Access Package Configuration: ![AP-Temporary-Travel Configuration](./photos/05-AP-Temporary-Travel.png)

End-User Access Package Request (`Barbara Davis`): ![Access Package Request](./photos/06-AP-request.png)

VPN Connection Simulation (`Netherlands` Endpoint): ![VPN Netherlands](./photos/07-VPN-Netherlands.png)

Geofencing Block Enforcement Prior to Approval: ![CA-Geo-Poland-Sweden-Only Effect](./photos/08-CA-Geo-Poland-Sweden-Only-effect.png)

Approver Sign-Off (`Andrew Anderson`): ![Access Package Approval](./photos/09-AP-approval.png)

Successful Sign-In via Netherlands VPN After Approval: ![Logging with VPN after approval](./photos/10-Logging-with-VPN-after-approval.png)

* **Privileged Identity Management (PIM) Just-In-Time Elevation:**

PIM Eligible Assignment (`SG-PIM-Global-Admin`): ![PIM Assignment](./photos/11-PIM-assignment.png)

PIM 3-Stage Role Activation (`Barbara Harris`): ![PIM Activation](./photos/12-PIM-activation.png)

Active Global Administrator Role Verification: ![Role Change Verification](./photos/13-role-change.png)

---

## Licensing & Cost Optimization (FinOps)

* **Trial / Lab License Optimization:** Leverages **Microsoft Entra ID Premium P2** and **Microsoft Entra ID Governance** trial capabilities within the `Wojtech-Cloud` tenant, incurring **\$0 additional Azure infrastructure compute cost** while testing enterprise-grade security features (PIM, ID Protection, Token Protection, and Entitlement Management).
* **Group-Based Role & Access Management:** Assigning PIM eligibility and Access Packages to security groups (`SG-PIM-*`, `SG-Operations`) rather than individual users minimizes administrative overhead and scales cleanly as users are added or removed in on-premises Active Directory.