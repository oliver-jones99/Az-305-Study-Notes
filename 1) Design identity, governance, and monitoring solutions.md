# Design identity, governance, and monitoring solutions (25–30%)

## Resources:

-

## Design solutions for logging and monitoring

#### -Recommend a logging solution

##### Log types – what they show

| Log | Scope | Shows | On by default? | Default retention | How to collect |
|---|---|---|---|---|---|
| **Activity Log** | Subscription (control plane / ARM) | Who created, changed or deleted a *resource* – RBAC, policy, deletes, Service Health | Yes | 90 days | Subscription diagnostic setting (Export Activity Logs) → `AzureActivity` |
| **Resource logs** | Per resource (data plane) | What happened *inside* a resource – blob deleted, secret read, SQL queries | **No** | Not kept | Diagnostic setting on **each** resource → e.g. `StorageBlobLogs`, `AzureDiagnostics` |
| **Entra ID logs** | Tenant (identity) | Sign-ins (who, where, MFA result) and directory changes (users, groups, roles) | Yes, in Entra | 7–30 days (by licence) | Entra ID → Diagnostic settings → `SigninLogs`, `AuditLogs` |
| **Guest OS logs** | Inside a VM | Windows events, Syslog, performance counters | No | – | **Azure Monitor Agent + data collection rule** (MMA retired) |

- A **diagnostic setting** = "send these logs there". No setting means no resource logs.
- Logging is **forward-only** – nothing older is backfilled.
- Control-plane actions show *who* in `AzureActivity` (`Caller`), not in the resource log.
- Resource logs only show *who* with **Entra auth** (UPN). Account key or trusted access = no identity → disable shared key.
- Ingestion delay is roughly 5–15 minutes.
- At scale: **DeployIfNotExists** policy at management-group level to enforce diagnostic settings (needs a managed identity, plus a remediation task for existing resources).

##### Architecture – one central workspace

**Default:** one Log Analytics workspace in the **management subscription** (CAF platform). Every subscription sends to it – a workspace can collect from any subscription in the tenant.

```
mg-platform
 └─ sub-management (lab: sub-platform)
     └─ rg-logging → law-central
            ▲              ▲                ▲
   Activity Log    Activity Log      Resource logs
   (sub-platform)  (sub-landingzone) (KV, storage, SQL…)
```

**Why one:** a single KQL view across everything · one place for alerts, workbooks and Sentinel · pooled free allowance and commitment tiers · less admin.

**Only split for:** data residency · billing separation · hard access boundaries (another tenant, MSP customers).

**Not reasons to split:**
- Teams only seeing their own logs → **resource-context access** ("Use resource or workspace permissions")
- Different retention → set **per table**

**Retention:** interactive (~30 days included; `AzureActivity` 90 days free) → long-term (cheap, up to 12 years, via search job or restore) → export to storage for immutable/WORM compliance.


#### -Recommend a solution for routing logs

**Destinations:**
 
| Destination | What it's for | Think of it as |
|---|---|---|
| **Log Analytics workspace** | KQL queries, alerts, workbooks, Sentinel | The **investigation room** |
| **Storage account** | Cheap long-term archive; can be made immutable (WORM) | The **filing cabinet with a lock** |
| **Event Hubs** | Streams logs out in near real time to something else (a third-party SIEM, Splunk, a custom app) | The **conveyor belt** out of Azure |
| **Partner solution** | Native integrations (e.g. Datadog, Elastic) | A **direct line** to a vendor |
 
**Rules worth knowing:**
- One diagnostic setting can send to **several destinations at once**, but only **one of each type**.
- A resource can have **up to 5 diagnostic settings** – use another one for, e.g., a second workspace, or different log categories going to different places.
- **Storage and Event Hubs must be in the same region as the resource.** Log Analytics doesn't have this restriction.
**Exam gotchas:**
- "Stream", "third-party SIEM", "Splunk/QRadar", "near real time" → **Event Hubs**. "**Microsoft Sentinel**" → **Log Analytics**, because Sentinel sits on top of a workspace.
- Event Hub or storage in a different region from the resource → it won't appear in the diagnostic setting. Fix: create one in the resource's region (the SIEM can still read it cross-region).

#### -Recommend a monitoring solution
##### Metrics vs logs
 
Every Azure Monitor alert starts from one of two data types. Which one a requirement needs is often the hidden answer in exam questions.
 
| | Metrics | Logs |
|---|---|---|
| What | Numbers sampled over time (CPU %, requests/sec) | Records of events with detail (who, what, result) |
| Speed | Near real time (about a minute) | Delayed by ingestion (a few minutes) |
| Cost | Platform metrics are free | You pay for ingestion into Log Analytics |
| Good for | "Is it too high or too low right now?" | "What happened, who did it, and how does it link to other events?" |
 
**Rule of thumb:** use a metric alert when a simple number crosses a threshold and you need to know fast. Use a log search alert when you need KQL to filter, join or count events.
 
##### The five alert types
 
Each alert type watches a different source of data. Picking the right one is the core of most monitoring exam questions.
 
| Alert type | Watches |
|---|---|
| Metric alert | Numbers sampled over time (CPU %, disk, network) |
| Log search alert | A KQL query over logs |
| Activity log alert | Control-plane events (someone deleted or changed a resource) |
| Service Health alert | Azure-wide incidents in a region |
| Resource Health alert | One specific resource becoming unhealthy because of Azure |

## Design authentication and authorization solutions

#### -Recommend an authentication solution

##### Authentication methods (weakest → strongest)
| Method | Type | Phishing-resistant | Notes |
|---|---|---|---|
| Password only | Single factor | No | Never enough on its own |
| SMS / voice call | MFA | No | Weakest MFA; SIM swap risk |
| Email OTP | MFA (B2B guests / SSPR) | No | Mainly for external users |
| Software/hardware OATH tokens | MFA | No | Codes can be phished |
| Microsoft Authenticator (push + number matching) | MFA / passwordless phone sign-in | No | Number matching on by default; still open to MFA fatigue / AiTM |
| Passkeys (FIDO2) – synced or device-bound | Passwordless | **Yes** | Bound to the real sign-in origin |
| Windows Hello for Business | Passwordless | **Yes** | Key in TPM, PIN/biometric unlocks it; corporate Windows devices |
| Certificate-based auth (CBA) | Passwordless | **Yes** | Smart cards / PIV; needs PKI |
| Temporary Access Pass (TAP) | Time-limited passcode | — | Onboard passwordless or recover a lost device without a password |

- **System-preferred MFA** prompts for the strongest method a user has registered.
- **How a passkey / WHfB works:** key pair created on the device; the private key stays in the TPM/authenticator, Entra stores the public key; sign-in = device signs a challenge. The PIN never leaves the device; the TPM blocks brute force (anti-hammering).
- **Passkey profiles / attestation:**
  - *Enforce attestation* = the authenticator must prove its make/model (AAGUID) with a manufacturer-signed statement → only genuine **device-bound** keys. Synced passkeys (password managers, iCloud, Google) are rejected.
  - *Target specific AAGUIDs* = allow/block particular key models (only meaningful with attestation).
  - Profiles let you apply strict rules to admins and relaxed ones to everyone else.
- One passkey per account per authenticator; register **several devices/keys** per user for resilience.

##### Enforcing MFA
| Option | Licence | Choose when | Limits |
|---|---|---|---|
| Security defaults | Free | Small tenant, no P1, want a baseline | All-or-nothing, no exclusions; **can't be used alongside CA** |
| Per-user MFA | Free (legacy) | Avoid | No conditions; being retired in favour of CA |
| Conditional Access | **P1** | Any conditions, exclusions or targeting | Needs design and testing |
| Risk-based CA (sign-in / user risk) | **P2** (ID Protection) | Respond to leaked credentials, impossible travel, etc. | P2 cost |

- **CA building blocks:** assignments (users/groups/roles, workload identities) + target resources + conditions (location, platform, client app, device filter, risk) → grant (MFA, **authentication strength**, compliant/hybrid-joined device, terms of use) or session controls (sign-in frequency, app-enforced restrictions).
- **Target types:** cloud apps · **user actions** (register security info, register/join devices) · **authentication context** (step-up inside an app, e.g. a sensitive SharePoint site or PIM activation).
- **Authentication strengths:** require a class of method (built-in MFA, Passwordless MFA, **Phishing-resistant MFA**, or custom).
- **Rollout:** report-only first → **What If** tool + sign-in logs (Report-only tab) + CA insights workbook → then On. Report-only catches lockouts *and* silent gaps (under-scoped policies).
- **Microsoft mandatory MFA** is now enforced for Azure admin portals (Azure portal, Entra admin centre, Intune, then CLI/PowerShell/IaC) regardless of CA exclusions.

##### Break-glass (emergency access) accounts
- At least two; **cloud-only** (ideally `.onmicrosoft.com`), never synced from AD.
- **Permanent active** Global Administrator (not PIM-eligible).
- Excluded from **all** CA policies via a dedicated exclusion group.
- **Phishing-resistant MFA** that doesn't depend on one person/phone: FIDO2 keys stored separately, or CBA.
- Long password stored securely; **alert on every sign-in** (log search alert on SigninLogs).
- Why cloud-only: must work when on-prem is down, and an on-prem AD compromise mustn't give control of it. Same reason all privileged Entra roles should use cloud-only accounts.

##### Hybrid sign-in
| Method | How | Choose when | Downsides |
|---|---|---|---|
| **Password hash sync (PHS)** | Hash of the password hash synced to Entra; Entra validates | **Default.** Least infrastructure, survives on-prem outage, enables **leaked-credential detection** | Account state changes (disable/lockout) only apply at the next sync, unless that's added |
| Pass-through auth (PTA) | Lightweight agents validate the password against on-prem AD | Requirement that passwords are validated on-prem / on-prem policies (logon hours) enforced instantly | Sign-in depends on on-prem agents and DCs; need ≥3 agents for HA |
| Federation (AD FS / third-party IdP) | Entra redirects to the on-prem IdP | Existing smart-card / third-party MFA / claims requirements that only AD FS meets | Most infrastructure, single point of failure, Microsoft recommends migrating off |

- Seamless SSO works with PHS or PTA (domain-joined devices on the corporate network). PHS can be enabled alongside PTA/federation as a backup.

##### Workload (non-human) identities
| Option | Credentials | Runs where | Choose when |
|---|---|---|---|
| **System-assigned managed identity** | Azure-managed, invisible | Azure resource (or Arc server) | One resource, own permissions; lifecycle tied to the resource (deleted with it) |
| **User-assigned managed identity** | Azure-managed | Azure resources (shareable) | Many resources share access; identity + roles must exist **before** the resource; resources often rebuilt |
| Service principal + **certificate** | Private key in the local cert store (non-exportable), public key on the app registration | Anywhere | Unattended workloads outside Azure with no federation option |
| Service principal + client secret | String secret | Anywhere | Avoid; leaks, expires |
| **Workload identity federation** | None stored; trusts an external OIDC token (GitHub, GitLab, Kubernetes, other clouds) | Outside Azure | CI/CD pipelines and external platforms; can be configured on an app registration **or a user-assigned MI** |

- A managed identity **is** a service principal that Azure manages.
- **Object (principal) ID** → used in RBAC role assignments. **Client ID** → used by code to pick which identity to get a token as (e.g. `AZURE_CLIENT_ID` when a resource has several UAMIs).
- Deleting a resource with a system-assigned MI leaves **orphaned role assignments** ("Identity not found / Unknown"). Clean them up.
- **Delegated vs app-only permissions:** delegated = the app acts *as the signed-in user* (interactive scripts, `Connect-MgGraph` with a login); app-only = the app acts as itself (unattended jobs), needs its own identity.
- Rule of thumb: **in Azure → managed identity; outside Azure → federation; otherwise a certificate; secrets last.**

##### External users
| Need | Answer |
|---|---|
| Partners sign in with their own work accounts | **B2B collaboration** (guests) |
| Trust a partner tenant's MFA / compliant-device claims, control inbound/outbound B2B | **Cross-tenant access settings** (works *with* B2B) |
| Seamless access to shared Teams channels across orgs | B2B direct connect |
| Sync users between tenants in the **same** organisation (mergers, multi-tenant orgs) | Cross-tenant synchronisation |
| Public customers sign up to your app | **External ID for customers** (Azure AD B2C is legacy for new builds) |
| Time-limited / reviewed guest access | Access packages + access reviews (identity governance, P2) |

##### Exam gotchas
- "No exceptions possible / free baseline" → security defaults. Any exclusion or condition → **Conditional Access** (P1). Risk → **P2**.
- "Except from the office IP range" → CA + **named location**.
- "Admins must use phishing-resistant MFA" → CA with **authentication strength: Phishing-resistant MFA** (not disabling methods, not per-user MFA).
- "New starters go passwordless on day one" → **Temporary Access Pass**.
- "Users approving fake push prompts" (MFA fatigue) → number matching + move to passkeys / phishing-resistant MFA; reset the password, since a push usually means the password is known (or passwordless phone sign-in lets anyone with the username trigger a prompt).
- **PHS** = resilient to on-prem outage + leaked-credential detection + least infrastructure. Pick PTA only if validation **must** happen on-prem; federation only for a hard requirement (smart cards, third-party MFA). *(Got this wrong — chose AD FS.)*
- Identity must exist **before** the resource, or is shared by many resources → **user-assigned MI**.
- Pipeline / GitHub deploying to Azure without secrets → **workload identity federation** (OIDC).
- Synced passkeys rejected → **attestation enforced**.
- Break-glass: cloud-only, permanent active GA, excluded from CA, phishing-resistant MFA, sign-in alert. Never PIM-eligible.
- Partners with their own credentials → **B2B**; skip duplicate MFA → **cross-tenant access settings (inbound trust)**. Cross-tenant **sync** is for the *same* organisation. *(Got this half right — picked only cross-tenant settings; "which two" needed B2B as well.)*
- Report-only + What If before enabling CA; watch for the portal auto-excluding the signed-in admin.

#### -Recommend an identity management solution

### Source of authority
| Model | How it works | Choose it when | Watch out |
|---|---|---|---|
| Cloud-only | Users created and managed in Entra ID | No on-prem AD, small or new org | Entra is the only source |
| Synced (Entra Cloud Sync / Entra Connect Sync) | AD DS is the source, mirrored to Entra | On-prem AD stays | Synced attributes are read-only in Entra — edit them in AD |
| HR-driven (inbound) provisioning | HR system creates, updates and disables users | Joiner/mover/leaver must be automatic | HR becomes the source of truth for attributes; provisions to AD via the provisioning agent when AD is kept, or straight to Entra if cloud-only |
 
- Cloud Sync: lightweight agents, supports disconnected forests; Microsoft steers new deployments to it where it has the features you need.
- Writeback: password writeback (P1, makes SSPR work for synced users), group provisioning to AD, device writeback (Connect Sync).
- Trap: "users reset passwords in the cloud but can't use them on-prem" → password writeback isn't enabled.
### Groups
| Type | Notes |
|---|---|
| Assigned | Membership managed manually |
| Dynamic user / device | Membership by attribute rule; needs P1 for members in scope |
| Role-assignable | Can be assigned Entra admin roles; **can't be dynamic** |
| Security vs Microsoft 365 | Security for access and licences; M365 for collaboration (mailbox, Teams, SharePoint) |
 
- Example rule: `(user.department -eq "Finance") -and (user.userType -eq "Member")`
- Exclude guests in department rules, or guests with a matching attribute join the group.
- Dynamic membership isn't instant — processing can take minutes or longer.
- Group-based licensing: licences follow group membership.
- Whoever can edit an attribute controls access, so the attribute source must be trusted.
### Administrative units
- Delegate admin roles (e.g. Helpdesk Administrator, User Administrator) over a subset of users, groups or devices — e.g. a branch, school or department.
- Membership can be assigned or dynamic (P1).
- Scoped admins can't manage users who hold admin roles.
- Restricted management AUs: protect objects from tenant-level admins too.
- Trap: AUs delegate **admin**, not access to resources — use groups and RBAC for that.
### External identities
| Option | Use it for |
|---|---|
| B2B collaboration | Partners sign in with their own identity (Entra, Microsoft account, Google, email OTP); appear as guests |
| B2B direct connect | Teams shared channels with another Entra org; no guest object created |
| Cross-tenant synchronisation | Multiple tenants in the **same** organisation; users provisioned as members, removed when they leave |
| Entra External ID for customers | Consumer/customer sign-up for your apps |
 
- Cross-tenant access settings control inbound/outbound B2B and trust of the partner's MFA and device claims.
- Guest UPN format: `user_domain.com#EXT#@yourtenant.onmicrosoft.com`
- B2B billing: monthly active users; first 50,000 MAU free.
- Grant partners access via access packages with expiry and access reviews, not standing group membership.
- Trap: don't create accounts for partners — invite them.
### Joiner / mover / leaver
- Joiner: HR provisioning sets attributes → dynamic groups grant access and licences.
- Mover: attribute change moves the user between groups automatically.
- Leaver: HR disables the account; for an urgent leaver, disable and **revoke sessions** — continuous access evaluation cuts supporting apps off quickly.
- Lifecycle workflows (Entra ID Governance): pre-hire tasks (e.g. Temporary Access Pass), leaver clean-up.
- SCIM app provisioning pushes users into SaaS apps; it doesn't provision Entra itself.
### Licensing
| Feature | Licence |
|---|---|
| Dynamic groups, administrative units, group-based licensing, HR provisioning, password writeback | P1 |
| PIM, ID Protection, access reviews, entitlement management | P2 (or Entra ID Governance) |
| B2B guests | MAU billing, first 50k free |
 
- Licensed per user who benefits, not per tenant. P1 is in M365 Business Premium/E3; P2 in E5.
- "Minimise cost" → license P2 only for users who need it (e.g. admins using PIM).
### Exam traps
- Role-assignable groups can't be dynamic.
- Partner organisation → B2B; same organisation, multiple tenants → cross-tenant sync.
- Synced users: change attributes on-prem, not in the Entra portal.
- AUs delegate admin; groups and RBAC grant access.
- Dynamic membership has a delay — not suitable for "remove access immediately".

#### -Recommend a solution for authorizing access to Azure resources

##### Azure RBAC basics
- A **role assignment** = security principal (user, group, service principal, managed identity) + role definition + scope.
- **Scope hierarchy:** management group → subscription → resource group → resource. Assignments inherit downwards.
- RBAC is **additive**: permissions from all assignments combine. There is no "deny" role.
- Assign to **groups**, at the **highest sensible scope**, with **built-in roles first**.
- Limit: 4,000 role assignments per subscription, so groups keep you well under it.
- Role changes can take up to ~10 minutes to apply.

##### Control plane vs data plane
| | Control plane | Data plane |
|---|---|---|
| What | Managing the resource | The data inside it |
| Endpoint | Azure Resource Manager (`management.azure.com`) | The service itself (e.g. `<account>.blob.core.windows.net`) |
| Role field | `Actions` / `NotActions` | `DataActions` / `NotDataActions` |
| Examples | Create a VM, start it, change settings, list keys | Read a blob, read a Key Vault secret, sign in to a VM with Entra |

- Owner/Contributor/Reader have **no DataActions**, so they can't read blobs or secrets with Entra auth.
- Owner *can* call `listKeys` (a control-plane action), and the account key gives full data access. Disable shared key access to close this.
- Entra sign-in to a VM is a **DataAction** (Virtual Machine User Login / Administrator Login).

##### Key built-in roles
| Role | Can do | Note |
|---|---|---|
| Owner | Everything, including assigning roles | No data access |
| Contributor | Manage everything except access | Can't assign roles |
| Reader | View only | Can't list keys |
| User Access Administrator | Manage role assignments | Can assign *any* role, including Owner |
| Role Based Access Control Administrator | Manage role assignments | Can be **constrained with conditions** to specific roles/principals |
| Storage Blob Data Reader / Contributor / Owner | Blob data access | Data roles |
| Key Vault Secrets User / Officer | Read / manage secrets | Data roles |
| Virtual Machine Contributor | Manage VMs | No sign-in to the VM, no access to the VNet/storage account itself |

##### Custom roles
- Use one when no built-in role fits least privilege.
- JSON fields: `Actions`, `NotActions`, `DataActions`, `NotDataActions`, `AssignableScopes`.
- `NotActions` **isn't a deny**: it subtracts from that role only. Another role can still grant the action.
- `AssignableScopes` limits where the role can be assigned (management group, subscription, resource group).
- Limit: 5,000 custom roles per tenant.
- Trade-off: you maintain it yourself; built-in roles update when Microsoft adds actions.
- Create by: cloning a built-in role, starting from scratch, or from JSON (portal, PowerShell, CLI, Bicep/Terraform).

##### ABAC (attribute-based access control)
- A **condition** added to a role assignment: "allow this role, but only when attributes match".
- Attributes: resource (container name, blob path, **blob index tags**), request, principal (Entra custom security attributes), environment (private endpoint / network).
- Supported on **Azure Storage data actions** (blobs, queues) and on **role assignment delegation**. Not VMs or general control-plane actions.
- Why: finer than scope allows (scope can't go below a container) and fewer assignments.
- **Gotcha:** a condition only restricts the actions you select. Select *Read a blob* only and **listing** (`Blob.List` sub-operation) is still allowed everywhere.

##### Delegating role assignment safely
- Need: "let someone assign roles, but only certain ones".
- Answer: **Role Based Access Control Administrator + condition** (constrain roles and/or principal types/groups).
- Not User Access Administrator (assigns anything); not a custom role with `roleAssignments/write` (also assigns anything).

##### Privileged Identity Management (PIM)
- **Eligible** = can activate when needed. **Active** = has it now (permanent or time-bound).
- Activation settings: maximum duration, require MFA, justification, ticket info, **approval** (named approvers).
- Assignment settings: eligible/active assignments can have **start and expiry dates** (e.g. contract end).
- Covers **Azure resource roles**, **Entra roles** and **PIM for Groups** (just-in-time group membership/ownership).
- Audit history of requests, approvals and activations; access reviews of role holders (#12).
- Approval notifications are **email only**, so approvers need a monitored mailbox.
- Licensing: **Entra ID P2** or **Entra ID Governance** for users who benefit.
- Keywords: *just-in-time*, *time-bound*, *approval*, *no standing access* → PIM.

##### Other controls (not RBAC)
| Control | Purpose | Key facts |
|---|---|---|
| Resource lock: **CanNotDelete** | Stop deletion | Applies to everyone, Owners included; inherited by child resources; Owner can remove it (`Microsoft.Authorization/locks/*`) |
| Resource lock: **ReadOnly** | Stop any change | Can break things: e.g. blocks `listKeys` (a POST), scaling, adding a VM disk |
| **Deny assignment** | Block actions regardless of roles | Can't create directly. Created by **deployment stacks (deny settings)** and managed applications |
| **Azure Policy** | Control *what* can be deployed/configured | Doesn't control *who*; complements RBAC |
| **Entra roles** | Manage the tenant (users, groups, apps) | Separate system from Azure RBAC. Global Admin has no Azure access by default (can elevate to User Access Administrator at root) |

##### External and MSP access
| Option | When | Notes |
|---|---|---|
| **B2B guests** + Azure roles | Partners working in your tenant | Invite, don't create accounts; govern with access reviews |
| **Azure Lighthouse** | MSP managing many customers from its own tenant | No guest accounts; **built-in roles only** (no custom roles, no Owner); supports **eligible authorisations** (PIM), with P2 needed in the **MSP's** tenant |
| Cross-tenant sync | Multiple tenants in the *same* organisation | Not for partners |

##### Workload access
- Apps and services use **managed identities** with Azure roles, not secrets.
- User-assigned when several resources share an identity or it must exist first; system-assigned is tied to the resource's lifecycle.
- External systems (e.g. GitHub Actions) → **workload identity federation**.

##### Licensing
| Feature | Licence |
|---|---|
| Azure RBAC, custom roles, ABAC conditions, locks | Free |
| PIM, access reviews | Entra ID P2 or Entra ID Governance |
| Entra custom security attributes (for ABAC on principal attributes) | Free to define; the assigner needs the right Entra role |

##### Exam gotchas
- Owner/Contributor can't read data with Entra auth → assign a data role.
- Least privilege for blob reading → **Storage Blob Data Reader** at the **container** scope.
- Delegate role assignment but restrict which roles → **RBAC Administrator with conditions**.
- "Prevent accidental deletion" → **CanNotDelete lock**; "even admins can't override" → deployment stack deny settings.
- `NotActions` isn't a deny.
- Dynamic groups *can* hold Azure roles; **role-assignable groups** (for Entra roles) can't be dynamic.
- Global Administrator ≠ Azure access.
- MSP across many customers → **Lighthouse**.
- A user with only data roles signs in with `az login --allow-no-subscriptions` and uses `--auth-mode login`.

#### -Recommend a solution for authorizing access to on-premises resources

##### Hybrid identity: getting on-prem identities into Entra

| | Entra Cloud Sync | Entra Connect Sync |
|---|---|---|
| On-prem footprint | Lightweight provisioning agent; config lives in the cloud | Full sync engine + SQL DB on a server |
| High availability | Multiple agents, all active | One active server + **staging server** (manual failover) |
| Disconnected forests (mergers/acquisitions) | ✓ (agent per forest, outbound only) | ✗ needs line of sight to every forest |
| Device sync / **Microsoft Entra hybrid join** | ✗ | ✓ |
| Pass-through auth / federation | ✗ (**PHS only**) | ✓ |
| Complex attribute flows, large directories, full writeback | Limited | ✓ |
| Runs as | **gMSA** (`provAgentgMSA$`) + agent certificate in Entra | Persistent accounts: AD DS connector (`MSOL_xxx`), Entra connector (`Sync_xxx`), ADSync service account |
| Microsoft direction | Preferred for new deployments | Still needed for the gaps above |

- Both can run **side by side** (e.g. Connect Sync in the main forest, Cloud Sync for a disconnected acquired forest).
- Cloud Sync install creds: Hybrid Identity Administrator (activate via PIM, not Global Admin) + Domain Admin to create the gMSA. Creds are used once at install, not stored. A pre-created custom gMSA avoids needing Domain Admin.
- Scope the sync to staff OUs. Don't sync privileged on-prem accounts. Cloud admins should be **cloud-only accounts** (isolate privilege in both directions).
- UPN suffix on-prem must match a **verified domain** in Entra, or users land as `@<tenant>.onmicrosoft.com`. The AD domain name (e.g. `ad.contoso.com`) doesn't need to match: add an alternative UPN suffix.
- Cloud Sync interval: ~2 minutes. Accidental deletion protection threshold defaults to 500 objects.
- Synced users' source of authority is on-prem AD: their attributes are read-only in Entra.
- **Provision on demand** tests a single object (import → scope → match → action) without waiting for a cycle.

##### Hybrid authentication methods

| | Password hash sync (PHS) | Pass-through auth (PTA) | Federation (AD FS) |
|---|---|---|---|
| Password validated | In Entra (hash of the hash) | On-prem DC via agents | On-prem AD FS farm |
| Survives on-prem outage | ✓ | ✗ | ✗ |
| Leaked credential detection | ✓ | Only if PHS also enabled | Only if PHS also enabled |
| On-prem policy enforced instantly (disabled account, logon hours) | No (sync delay) | ✓ | ✓ |
| Infrastructure | None extra | 3+ agents recommended | AD FS + WAP servers + certs |
| Choose when | **Default** | "Hashes must never leave on-prem" / instant on-prem policy | Smart cards, third-party MFA/IdP features Entra can't meet |

- **Seamless SSO** gives silent sign-in on domain-joined PCs; works with PHS or PTA (not federation).
- Best practice: enable PHS as a backup alongside PTA/federation, unless policy forbids hashes in the cloud.
- PTA/"instant" caveat: PTA blocks new sign-ins immediately, but existing tokens/sessions can live up to ~1 hour. **Continuous Access Evaluation (CAE)** narrows the gap.

##### Licensing that drives these designs

| Plan | Audience | Entra ID level |
|---|---|---|
| M365 Business Basic/Standard | SMB, apps only | Free |
| M365 Business Premium | SMB, **max 300 users** | **P1** (+ Intune, Defender for Business) |
| M365 E3 | Enterprise | P1 |
| M365 E5 | Enterprise | **P2** |

- **P1**: Conditional Access, App Proxy, dynamic groups, SSPR writeback.
- **P2**: risk-based CA (sign-in/user risk via ID Protection), PIM, access reviews.
- CA works tenant-wide once one P1 licence exists, but **every user in scope must be licensed** (licensing terms, not enforcement).
- Guests: External ID **MAU billing** (first 50,000 MAU free), not per-user P1.
- **Security defaults vs Conditional Access are mutually exclusive tenant-wide.** Enabling CA means disabling security defaults; unlicensed users then need P1 (or legacy per-user MFA) to keep MFA.
  - "Free, minimal effort, MFA for everyone" → security defaults.
  - Exclusions, locations, per-app targeting → Conditional Access (P1).

##### Access to on-prem apps

| Option | What it is | Choose when | Licence/cost |
|---|---|---|---|
| **Entra Application Proxy** | Reverse proxy for **web apps** (+ RD Web), Entra pre-auth, outbound-only connectors | Publish internal web apps without VPN or inbound ports, with CA/MFA | Included in **P1** |
| **Entra Private Access** | ZTNA for **any TCP/UDP** (SMB, RDP, SSH, non-web) via Global Secure Access client | Replace VPN for non-web apps | Extra licence (Private Access / **Entra Suite**) |
| **VPN** (P2S/S2S) | Network-level access | Genuinely need full network access | Gateway costs; least zero-trust |
| **Entra Domain Services** | Managed domain **in Azure** (LDAP/Kerberos/NTLM) | Apps **lifted to Azure** that still need domain services, without running DCs | ~£80–90/month+; not AD DS (no Domain Admin, no schema extensions) |
| **Entra Kerberos / cloud Kerberos trust** | Entra issues Kerberos tickets | Passwordless (WHfB, FIDO2) to on-prem resources; Azure Files with hybrid identities | Included |
| **Azure Arc** | Project on-prem servers into Azure | Apply Azure RBAC, Policy, monitoring to on-prem servers | Arc control plane free; add-ons paid |

**App Proxy details**
- **Connector** (now the "private network connector", shared with Private Access): Windows Server, outbound 80/443 only, needs line of sight to the app. Doesn't host the app.
- **Connector groups**: Entra load-balances across connectors in a group. Run **2+ per group** for HA. Place connectors close to the app, ideally not on the app server.
- App HA is separate: two connectors don't help if the single app server dies.
- **Pre-authentication**: *Microsoft Entra ID* (CA/MFA apply) vs *Passthrough* (no Entra auth, so no MFA).
- Default external URL `*.msappproxy.net`; custom domain needs verified domain + **CNAME** + uploaded **PFX certificate**.
- Assignment required by default: unassigned users (even Global Admins) are denied.

**SSO to the back-end app (via App Proxy)**

| App auth type | SSO method |
|---|---|
| Integrated Windows Auth (Kerberos) | **Kerberos constrained delegation (KCD)**: connector must be domain-joined; delegate connector's computer account to the app's SPN |
| Reads identity from HTTP headers | Header-based SSO |
| SAML-capable | SAML SSO |
| Forms-based login | Password-based SSO, or just pass the page through after pre-auth |

##### Exam gotchas
- "Disconnected forests / merger / no connectivity" → **Cloud Sync**.
- "Hybrid join devices" or "PTA" or "federation" → **Connect Sync** (Cloud Sync can't). One requirement can silently force the sync tool; read every requirement before choosing.
- Mixed requirements (hybrid join in forest A + disconnected forest B) → **Connect Sync in A + Cloud Sync in B**.
- "Keep working if on-prem is down" / "leaked credentials" / "minimise infrastructure" → **PHS**.
- "Passwords/hashes must never leave on-prem" → **PTA** (flag: on-prem outage = no sign-in; 3+ agents).
- "Disabled AD account loses access immediately" → **PTA** (+ CAE for existing sessions).
- "Minimise accounts to manage / gMSA" → Cloud Sync. Connect Sync has persistent connector/service accounts to protect.
- "Web app + Windows Integrated Auth + SSO, no VPN" → **App Proxy + KCD**. Not Entra Domain Services (that's for apps in Azure).
- "SMB / RDP / SSH, no VPN" → **Private Access** (App Proxy is web only).
- "Minimise cost" with P1 already owned → App Proxy over Private Access where it fits.
- Windows auth over Private Access only works if DC ports (Kerberos 88, LDAP 389…) are also published as app segments.
- "Require MFA outside the office" → CA with named location (**P1**). "MFA when sign-in is risky" → risk-based CA (**P2**).
- Security defaults and CA can't coexist.
- App Proxy pre-auth must be **Entra ID** for CA/MFA to apply; passthrough bypasses it.
- Connectors are outbound-only: no inbound firewall rules, no DMZ.

#### -Recommend a solution to manage secrets, certificates, and keys
 
| Option | What it is | When to choose it | Rough cost |
|---|---|---|---|
| Key Vault Standard | Multi-tenant vault; keys protected by software | Most apps: secrets, certs, software keys | Pennies per 10k operations |
| Key Vault Premium | Same vault, HSM-backed keys available | "HSM-protected" keys, shared service acceptable | ~$1 per HSM key/month + operations |
| Managed HSM | Single-tenant HSM pool you control (FIPS 140-3 L3) | "Single-tenant" / "full control" + Azure CMK integration | ~$3/hour |
| Azure Cloud HSM (replacing Dedicated HSM) | Dedicated HSM you administer directly | Lift-and-shift apps needing direct HSM access (PKCS#11) | £££ |
 
Access model: Azure RBAC (recommended) vs legacy access policies (vault-wide only, can't scope to one secret).
 
**Cost**
Pennies for operations. Scheduled key rotation and certificate renewal may carry small per-event charges (roughly $1 per rotation, ~$3 per renewal; check current pricing). Test ACI: pennies, deleted the same day.
 
**Which role for which job**
- Read a password, connection string, or a cert with its private key → **Key Vault Secrets User**
- Encrypt with a key without ever seeing it (customer-managed keys) → **Key Vault Crypto Service Encryption User**
**Standard vs Premium vs Managed HSM**
- **Standard** vault: keys are protected by software. They're still encrypted and secure, but no dedicated hardware is involved.
- **Premium**: keys live inside Microsoft's HSMs, which are shared between customers.
- **Managed HSM**: an HSM pool that only you use.
 



## Design governance

#### -Recommend a structure for management groups, subscriptions, and resource groups, and a strategy for resource tagging

## What each layer is for
| Layer | Use it for | Group by |
|---|---|---|
| Management group | Applying the same policy and RBAC to many subscriptions | **Policy archetype** (platform, Corp, Online, sandbox), not the org chart or projects |
| Subscription | Unit of **billing, quota, RBAC and blast radius**. In CAF, each one is a landing zone | One per workload (and environment) |
| Resource group | Unit of **lifecycle**: things deployed and deleted together | App tier or lifecycle |
 
## Key rules
- **Assign as high as sensible.** Inheritance does the work, and new subscriptions get it automatically.
- Child scopes **can't remove** inherited policy. They can only be **exempted**.
- **Exemptions** apply to a whole assignment, at a scope you choose (management group, subscription, resource group or resource):
  - Categories: *Waiver* or *Mitigated*. Set an expiry date.
  - Exempting a single "Not allowed resource types" assignment allows **every** listed type.
- **Moving a subscription** between management groups instantly changes its inherited policy and RBAC.
- **New subscriptions land under the Tenant Root Group** by default. Fix this in *Hierarchy settings → Default management group*.
- **Separate subscriptions vs resource groups and tags:** tags give **cost visibility**; subscriptions give **isolation** (security, quota, blast radius).

## Exam traps
- "Create a subscription to group subscriptions" → never valid. Use a **management group**.
- "Smallest change to allow X for one app" → a **policy exemption scoped to the resource group**, not moving or removing the assignment.
- Owner **can't override** a Deny policy.
- Administrative units scope **Entra ID** roles, not Azure resources.
- A management group per environment is wrong if the environments need the same policies.


## Design principle
Enforce tags where there's nothing to inherit from (resource groups), and let everything below inherit. You get consistent data without blocking delivery teams.
 
## Designing a taxonomy
Start from the requirements: who pays, who owns it, what automation needs. Keep the set small, and define the naming convention first; tags hold what the name can't.
 
| Category | Example tags | Drives |
|---|---|---|
| Functional | `workload`, `env` | Cost per project and environment |
| Billing | `costcentre`, `owner` | Chargeback, accountability |
| Classification | `dataclass` | Security and compliance |
| Operational | `criticality`, `backup`, `shutdown` | Automation |

## Gotchas
- **Policy comparisons are case-insensitive.** `in` and `equals` let `Dev` through; use `match`/`notMatch` for exact case.
- **Deny doesn't fix existing resources;** they just show as non-compliant. Use Modify plus remediation.
- **Remediation fails while new resources still get tagged** = the identity lacks a role on the targets.
- **Tags aren't a security boundary.** Reader can see them, and they appear in cost exports. Never put secrets in tags.
- **Azure-created resource groups** (e.g. `NetworkWatcherRG`) won't have your tags, so a resource group Deny blocks them. Plan an exemption.
- **Tags don't do anything by themselves.** Automation has to read them (runbook, Function).
- **Limits:** 50 tags per resource; tag names are case-insensitive, values case-sensitive.

#### -Recommend a solution for managing compliance

 
## Policy building blocks
 
**Policy definition vs initiative**
- A policy definition is one rule (e.g. "Require a tag on resource groups").
- An initiative (policy set) bundles several definitions into one unit: one assignment, one managed identity, one compliance score.
- Regulatory standards (CIS, ISO 27001, MCSB) are just large built-in initiatives.
- Exam: "apply many policies together and report as one" → initiative.
**Definition vs assignment**
- The definition/initiative is *what* the rules are. It's saved at a definition location (e.g. mg-sandbox) and does nothing on its own.
- The assignment is *where and how* the rules apply: scope, enforcement mode, managed identity, exclusions, parameter values, non-compliance message.
- One initiative can have many assignments (e.g. Audit in sandbox, Deny in landing zone).
- Exemptions and remediation tasks attach to the assignment, not the definition.
- The definition location limits where it can be assigned: saved at mg-sandbox means it can only be assigned at mg-sandbox and below. Save at mg-lab to reuse it everywhere.
**Policy parameters vs initiative parameters**
- Policy parameters are inputs to each individual policy (tag name, effect). "Set value" fixes them inside the initiative.
- Initiative parameters are filled in at assignment time. Use "Use initiative parameter" to defer a value, so one initiative behaves differently per scope, and one parameter can feed several policies.
- Exam: "reuse one initiative across environments with different values" → initiative parameters.
## Assignment settings
 
**Enforcement mode**
| Portal | API value | Behaviour |
|---|---|---|
| Default (enforcement) | Default | Effects applied – Deny blocks, Modify changes |
| Do not enforce | DoNotEnforce | Evaluates and reports only – use to test before enforcing |
| Enroll (preview) | Enroll | Enforces only on scopes added via Policy Enrollments (CLI/ARM/Bicep/AzAPI). Not exam material |
 
**Exclusions vs exemptions**
| | Exclusion | Exemption |
|---|---|---|
| Set on | The assignment (notScopes) | Separate object linked to the assignment |
| Expiry | None – permanent | Optional expiry date |
| Reason recorded | No | Yes – Waiver or Mitigated, plus description |
| Compliance view | Not evaluated at all | Shows as Exempt |
- Time-limited, auditable break for one team → exemption (Waiver + expiry).
**Effect values: `deny` vs `Deny`**
- Effects aren't case-sensitive. Some built-ins list both spellings for backwards compatibility. Use `Deny`.
## How effects behave
 
**Deny**
- Blocks create and update requests only. It does not change or remove existing non-compliant resources – they just show as non-compliant.
- Proved: with enforcement on, creating a storage account with anonymous blob access failed at validation.
**Modify / "Inherit a tag from the resource group if missing"**
- Only applies on create/update. Existing resources need a **remediation task**.
- Needs a **managed identity** with a role that can write tags (e.g. Tag Contributor). The portal creates it when assigning – but creating the role assignment needs Owner or User Access Administrator, not Resource Policy Contributor.
- Only flags a resource when the RG **has** the tag and the resource **doesn't**. If the RG has no tag, there's nothing to inherit, so the resource shows compliant.
- Design pattern: pair *Require a tag on resource groups* (Deny) with *Inherit a tag from the RG* (Modify). Deny guarantees the parent has the tag; Inherit copies it down. Neither works well alone. (My existing `env` tag setup on mg-sandbox already works this way.)
- "Create remediation task" is greyed out when no resources are non-compliant with a Modify/DINE policy.

## Compliance scans
 
- New or updated resources: evaluated within about 15 minutes.
- Full standard scan: every 24 hours.
- On demand: `az policy state trigger-scan --resource-group <rg>` (or `--subscription`). Queued on Microsoft's side, takes 5–15+ minutes. It re-evaluates **every** assignment in scope (CIS, MCSB etc.), not just mine.
- **"Compliant" with 0 total resources = not evaluated yet**, not passed. Always check the Total resources column.
## Defender for Cloud
 
**Resource provider registration**
- Services need their resource provider (here `Microsoft.Security`) registered per subscription. Check under Subscriptions → Resource providers. Registering is free.
- "Unregistered" in Environment settings can lag even after the provider is registered – click into the subscription to check.
**Adding a regulatory standard (CIS)**
- Path: Defender for Cloud → Environment settings → subscription → Security policies → Standards → toggle the standard On (pick the highest version).
- This creates an Azure Policy assignment of the CIS initiative (mostly Audit effects), which then shows under Policy → Compliance.
- Worked on the **free Foundational CSPM** tier – no paid plan needed to add it. Paid Defender CSPM adds extras (attack paths, cloud security explorer).
- The Regulatory compliance dashboard can take up to 24 hours to fill in.
- Policy *enforces* guardrails; Defender for Cloud *measures* posture against frameworks. Same engine underneath.
## Proving Microsoft's compliance
 
- **Service Trust Portal** (servicetrust.microsoft.com) → Certifications, Reports and Resources → ISO/IEC.
- Exam trap: Policy and Defender check *your* resources. Proof of *Microsoft's* certifications (ISO 27001, SOC reports) → Service Trust Portal.


#### -Recommend a solution for identity governance

##### What identity governance covers
- Making sure the **right people have the right access for the right time**, and proving it.
- Main tools: **Entitlement management** (access packages), **Access reviews**, **PIM** (privileged access), **Lifecycle workflows** (joiner/mover/leaver), **Terms of use**.
- Covers employees, guests (B2B) and privileged roles.

##### Licensing
| Feature | Licence |
|---|---|
| Dynamic groups | Entra ID P1 |
| Access reviews, entitlement management (core), PIM | Entra ID P2 (or Entra ID Governance) |
| Lifecycle workflows, on-behalf-of requests, catalog reviews, other advanced governance features | Entra ID Governance add-on |
| Guest users | Billed by monthly active users (MAU) under External ID |

##### Entitlement management
- **Catalog**: container of resources (groups/Teams, apps, SharePoint sites, some Entra roles). Can be delegated to catalog owners (e.g. a department).
- **Access package**: a bundle of resource roles that users **request**. Holds one or more **policies**:
  - **Who can request**: specific users/groups, all members, all members incl. guests, or **connected organisations** (external).
  - **Approval**: single- or multi-stage; approver = manager, sponsor, specific users; fallback approver; justification.
  - **Lifecycle**: expiry (date, number of days, never), extensions, built-in access reviews of the assignments.
  - Requestor questions, custom extensions (Logic Apps).
- Users request via **My Access** (myaccess.microsoft.com). External users need the **tenant-specific link** (`myaccess.microsoft.com/@tenant`).
- **Connected organisations**: partner tenants/domains whose users can request a package. The **guest account is created automatically** on approval.
- **External user lifecycle settings**: when a guest has no assignments left, **block sign-in**, then **delete** after X days.
- One package can have **several policies** (e.g. internal: no expiry + quarterly review; external: connected org + approval + 90 days).
- Resource groups must be **assigned** membership. **Dynamic groups can't be managed** by entitlement management.

##### Access packages vs dynamic groups vs others
| Need | Use |
|---|---|
| Access everyone in a role gets automatically (birthright) | Dynamic group (P1) |
| Access some people request, with approval and/or expiry | Access package |
| Temporary elevation to a privileged role or group | PIM (roles, or PIM for Groups) |
| Periodic "does this person still need it?" check | Access review |
| Automate joiner/mover/leaver tasks (e.g. pre-hire TAP, disable on leave date) | Lifecycle workflows |
| Users must accept terms before access | Terms of use (Conditional Access) |
| Delegate admin of a subset of users | Administrative units (not governance) |

##### Access reviews
- **Can review**: group/Team memberships, app assignments, access package assignments, Entra roles and Azure resource roles (via PIM), guests across all groups/Teams.
- **Templates (new portal)**: Resource review (one resource type, the classic review) vs Catalog review (everything a user has in a catalog; newer, may need Governance licence).
- **Scope**: all users, guests only, inactive users (no sign-in for X days).
- **Reviewers**:

| Reviewer | Best for | Weakness |
|---|---|---|
| Group/resource owner | "Should they be in my resource?" | May not know about role changes |
| Manager | "Do they still need it for their job?" | Doesn't know what the resource grants |
| Self-review | Large, low-risk populations | People rarely remove themselves |
| Selected users (e.g. security team) | Compliance-driven reviews | Bottleneck at scale |
| Multi-stage | High-risk access (e.g. manager then owner) | Slower |

- **Fallback reviewer** when a user has no manager or the group has no owner.
- **Recurrence**: one-time, weekly, monthly, quarterly, semi-annual, annual; duration in days.
- **Decision helpers**: recommendations based on sign-in activity (and user-to-group affiliation). They only look at activity, not role changes.
- **Upon completion**: auto-apply results (removes denied users). If auto-apply is off, apply manually from the review. Manual Apply is greyed out when auto-apply is on.
- **If reviewers don't respond**:

| Option | Effect | Use when |
|---|---|---|
| No change | Everyone keeps access | Critical access where an outage is worse than stale access |
| Remove access | Unreviewed users lose access | Guests, high-risk access |
| Approve access | Everyone confirmed | Rarely sensible; defeats the review |
| Take recommendations | Removes only inactive users | A balance between the two |

- Results and audit logs show **who decided what and why**: audit evidence.
- Don't run a separate group access review on a group managed by an access package. Review the **package's assignments** instead, or the two will conflict.

##### PIM as a governance control
- **Eligible vs active** assignments; just-in-time activation.
- **Role settings**: maximum activation duration, require MFA / authentication context on activation, justification, ticket info, **approval**, assignment expiry (turn off permanent eligible/active), notifications.
- **Access reviews of eligible assignments** re-confirm who can elevate.
- Works for Entra roles, Azure resource roles and **PIM for Groups**.

##### Other governance pieces
- **Lifecycle workflows**: JML automation driven by HR attributes (employeeHireDate, employeeLeaveDateTime); needs Entra ID Governance.
- **Terms of use**: require acceptance (e.g. guests) via Conditional Access.
- **Inactive guests**: find them with access reviews scoped to inactive users, or sign-in activity reports.
- **Cross-tenant synchronisation**: for tenants within the **same organisation** (e.g. after a merger), not for partners.

##### Exam gotchas
- "Users **request** access", "approval", "expires", "partners request access" → **access package** (entitlement management).
- "Automatically based on department/job title" → **dynamic group**.
- "Periodically confirm users still need access", "remove stale guests" → **recurring access review** with auto-apply + remove if no response.
- "Confirm who should still be **able** to elevate" → access review of **PIM eligible** assignments (not PIM activation settings).
- "No standing admin, time-limited, approved elevation" → **PIM** (eligible + approval + max duration + MFA on activation).
- External firm, minimal admin, guests removed at the end → **connected organisation + access package with expiry + external user lifecycle settings** (block sign-in then delete). Don't invite them manually.
- Dynamic groups can't be access package resources.
- Access packages and access reviews need **P2** (or Governance); lifecycle workflows and on-behalf-of requests need **Entra ID Governance**.
- Cross-tenant sync = same organisation, not partners. B2B guests use their own credentials.
- Guests and personal accounts use the tenant-specific My Access URL.
- Decision helpers only consider sign-in activity, so a human still has to catch role changes.
