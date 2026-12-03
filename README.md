# Awesome-User-Lifecycle-Management

# Top User Lifecycle Management Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Joiner–Mover–Leaver (JML), Identity Provisioning, SCIM, IGA & Automated Access Lifecycle*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **User Lifecycle Management**. These systems automate account creation, role changes, and deprovisioning across directories and SaaS apps—so joiners get access on day one and leavers lose it immediately.

**Examples** include Sage User Management, Okta Lifecycle Management, JumpCloud, Microsoft Entra ID, BetterCloud, Zluri, Torii, Lumos, Rippling User Management, and OneLogin.

**Open-source emphasis**: Full identity governance is available in open source. **midPoint**, **Apache Syncope**, **OpenIAM**, **Keycloak** (with workflows), and related IDM stacks cover provisioning, policies, and JML automation. This section is heavily expanded.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Okta Lifecycle Management, Microsoft Entra ID Governance, OneLogin](https://www.okta.com/)**  
  Enterprise identity platforms with lifecycle workflows, HR-driven provisioning, and app assignments (SCIM and native connectors).

- **[JumpCloud, Rippling User Management](https://jumpcloud.com/)**  
  Directory-centric and HRIS-tied user management—device + identity + app access in one operational layer.

- **[BetterCloud, Zluri, Torii, Lumos](https://www.bettercloud.com/)**  
  SaaS management platforms focused on discovery, access reviews, and automated joiner/mover/leaver for cloud apps.

- **[Sage and other HR/ERP-adjacent user management](https://www.sage.com/)**  
  HR and finance suites that often act as the system of record for employee lifecycle events.

- **[Other commercial IGA / SaaS governance platforms](https://www.microsoft.com/en-us/security/business/identity-access/microsoft-entra-id)**  
  Additional access governance, discovery, and automated deprovisioning products.

## Open-Source GitHub Projects

### Full IGA / Identity Lifecycle Platforms

- **[midPoint (Evolveum)](https://github.com/Evolveum/midpoint)**  
  Leading open-source Identity Governance and Administration (IGA) platform—provisioning, deprovisioning, roles, org structures, access certification, SoD policies, and simulations (Apache-2.0 / EUPL).

- **[Apache Syncope](https://github.com/apache/syncope)**  
  Open identity management and provisioning—synchronization, workflows (BPMN), policies, and SCIM 2.0 support (Apache-2.0).

- **[OpenIAM](https://github.com/OpenIAM)**  
  Open identity and access management with community edition—IGA plus access management patterns (check CE vs Enterprise feature split).

- **[Soffid IAM](https://github.com/SoffidIAM)**  
  Open identity governance platform—lifecycle, SSO, and related IAM capabilities.

### Identity Providers with Lifecycle Automation

- **[Keycloak](https://github.com/keycloak/keycloak)**  
  Open IAM for modern apps—user federation, admin APIs, and evolving **Workflows** for event-driven onboarding, inactivity handling, and lifecycle automation (Apache-2.0).

- **[Authentik](https://github.com/goauthentik/authentik)**  
  Open identity provider—SSO, MFA, flows, and user management often paired with midPoint or HR sync for full JML.

- **[FreeIPA](https://github.com/freeipa/freeipa)**  
  Open Linux identity management—centralized users, groups, sudo, and policies for on-prem and hybrid fleets.

- **[ZITADEL](https://github.com/zitadel/zitadel)**  
  Open identity and access management—multi-tenancy, automation APIs, and project-oriented access suitable for product and org lifecycle.

- **[Casdoor](https://github.com/casdoor/casdoor)**  
  Open UI-first identity platform—SSO, user management, and organization models useful as a lifecycle hub.

### Sync, SCIM & Specialized Lifecycle Tools

- **[JIM (TetronIO)](https://github.com/TetronIO/JIM)**  
  Modern identity lifecycle / metaverse-style sync—container-native, air-gapped capable, JML-oriented connectors (LDAP, SCIM, SQL, files).

- **[SCIM server libraries & connectors](https://github.com/search?q=SCIM+server+open+source)**  
  Open SCIM 2.0 implementations used to push joiner/mover/leaver events into SaaS apps from any IDM core.

- **[Ory (Kratos, Hydra, Keto)](https://github.com/ory)**  
  Open identity stack—account management, OAuth2/OIDC, and permissions; compose with external HR/IDM for full enterprise lifecycle.

### Additional Strong Open-Source Options

- **Complete open IGA**: midPoint (roles, certification, SoD, simulations).
- **Provisioning-first**: Apache Syncope.
- **SSO + growing lifecycle rules**: Keycloak Workflows.
- **Directory for Linux estates**: FreeIPA.
- **Composable stacks**: HR/CSV/LDAP → **midPoint** or **Syncope** → SCIM/LDAP connectors → apps; or **Keycloak** + HR webhooks for lighter JML.
- Commercial platforms still lead for hundreds of SaaS connectors, discovery of shadow IT, and turnkey HRIS integrations.

**Frameworks for building custom systems**:  
**midPoint** as the governance brain; **Apache Syncope** for provisioning pipelines; **Keycloak**/**Authentik** as the IdP; **SCIM** and LDAP connectors for app reach; optional **Temporal**/workflow engines for multi-step approvals.  
Fully open user lifecycle management is production-viable for regulated and cost-sensitive organizations.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS/hosted or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- User lifecycle systems control access to critical systems—test deprovisioning thoroughly, enforce least privilege, log every change, and align with HR termination processes. Misconfigured automation can lock out staff or leave orphaned accounts.
- Open-source IGA offers full control and auditability. SaaS platforms shift connector maintenance and scale to the vendor. Neither replaces clear ownership of the HR source of truth and regular access reviews.

---

**Made for identity engineers, IT ops, and security teams who need reliable joiner–mover–leaver automation.**  
Let's expand open user lifecycle management while recognizing the connector breadth and polish of leading commercial IGA and SaaS management platforms.
