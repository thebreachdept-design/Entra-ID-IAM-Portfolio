# Entra-ID-IAM-Portfolio

*Rick's SC-300 Labs*

## SC-300 Lab: Microsoft Identity and Access Administrator

Hands-on lab documenting my preparation for the Microsoft **SC-300: Identity and Access Administrator** exam. This repository covers configuring and managing identity solutions in Microsoft Entra ID (formerly Azure AD), with step-by-step notes, screenshots, and scripts.

**Status:** In progress | **Last updated:** December 2026

---

## Table of Contents

- [Overview](#overview)
- [Lab Environment](#lab-environment)
- [Prerequisites](#prerequisites)
- [Lab Modules](#lab-modules)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
- [Key Takeaways](#key-takeaways)
- [Resources](#resources)
- [Disclaimer](#disclaimer)

---

## Overview

The goal of this lab is to build practical, hands-on experience with the skills measured in SC-300, including:

- Implementing and managing identities in Microsoft Entra ID
- Implementing authentication and access management
- Planning and implementing workload identities
- Planning and implementing identity governance

## Lab Environment

| Component | Details |
|---|---|
| Tenant | Microsoft 365 Developer / Entra ID Free / P2 trial *(update)* |
| Licensing | Entra ID P1 / P2 *(update)* |
| Custom domain | `yourdomain.onmicrosoft.com` *(update)* |
| Tools | Azure Portal, Entra admin center, Microsoft Graph PowerShell, Azure CLI |
| Hybrid components | Entra Connect / Cloud Sync *(if used)* |

## Prerequisites

- An Azure subscription and Microsoft Entra tenant
- Global Administrator access in the lab tenant
- PowerShell 7+ with the Microsoft Graph PowerShell module installed
- Basic familiarity with identity concepts (authentication, authorization, SSO, MFA)

## Lab Modules

### 1. Implement and Manage Identities

- Create and manage users and groups
- Configure custom domains and tenant settings
- Manage external identities (B2B collaboration, B2B direct connect)
- Configure hybrid identity (Entra Connect / Cloud Sync)
- Manage devices (Entra join, hybrid join, registration)

### 2. Implement Authentication and Access Management

- Configure Multifactor Authentication (MFA)
- Enable Self-Service Password Reset (SSPR)
- Create Conditional Access policies
- Implement Entra ID Protection (user risk and sign-in risk policies)
- Configure Azure RBAC and Entra roles

### 3. Plan and Implement Workload Identities

- Register applications and create service principals
- Configure managed identities
- Manage app permissions and admin consent
- Configure enterprise applications and SSO (SAML / OIDC)
- Configure Application Proxy *(optional)*

### 4. Plan and Implement Identity Governance

- Configure Entitlement Management (access packages)
- Set up Access Reviews
- Configure Privileged Identity Management (PIM)
- Review sign-in and audit logs
- Configure Terms of Use

## Repository Structure

```text
.
├── README.md
├── docs/            # Step-by-step lab write-ups
│   ├── 01-identities.md
│   ├── 02-authentication-access.md
│   ├── 03-workload-identities.md
│   └── 04-identity-governance.md
├── scripts/         # PowerShell / CLI scripts
├── screenshots/     # Evidence and walkthrough images
├── templates/       # CSV files, JSON policies, etc.
└── notes/           # Study notes and exam tips
```

> Adjust this to match your actual layout.

## Getting Started

**1. Clone the repository**

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
```

**2. Connect to Microsoft Graph**

```powershell
Install-Module Microsoft.Graph -Scope CurrentUser
Connect-MgGraph -Scopes "User.ReadWrite.All", "Group.ReadWrite.All", "Policy.ReadWrite.ConditionalAccess"
```

**3. Work through the modules** in the `docs/` folder in order.

## Key Takeaways

*Add your own lessons learned here. For example:*

- Conditional Access policies should be tested in **report-only mode** before enforcement.
- Always keep at least one **break-glass (emergency access) account** excluded from CA policies.
- PIM provides **just-in-time elevation**, which reduces standing privileged access.

## Resources

- [SC-300 Exam Page](https://learn.microsoft.com/credentials/certifications/identity-and-access-administrator/)
- [SC-300 Study Guide](https://learn.microsoft.com/credentials/certifications/resources/study-guides/sc-300)
- [Microsoft Entra Documentation](https://learn.microsoft.com/entra/)
- [Microsoft Learn: SC-300 Learning Path](https://learn.microsoft.com/training/courses/sc-300t00)

## Disclaimer

This repository is for educational purposes only and is not affiliated with or endorsed by Microsoft. Do not commit secrets, tenant IDs, credentials, or personally identifiable information. Redact screenshots before uploading.
