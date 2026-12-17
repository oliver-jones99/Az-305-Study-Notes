# Design data storage solutions (20–25%)

## Resources:

-

## Design data storage solutions for relational data

#### -Recommend a solution for storing relational data

#### -Recommend a database service tier and compute tier

#### -Recommend a solution for database scalability

#### -Recommend a solution for data protection

## Design data storage solutions for semi-structured and unstructured data

#### -Recommend a solution for storing semi-structured data

#### -Recommend a solution for storing unstructured data

##### Options at a glance

| Option | What it is | Choose when | Cost model | Key limits |
|---|---|---|---|---|
| Blob storage (block/append/page) | Object storage over HTTPS/REST | App data by URL: web assets, backups, logs, media, snapshots | Pay per GB + transactions; Hot/Cool/Cold/Archive tiers | Flat namespace; "folders" are just `/` in blob names |
| Data Lake Storage Gen2 | Blob + hierarchical namespace (HNS) | Big-data analytics (Fabric, Databricks, Synapse, Spark); folder-level permissions | Same storage price as Blob, slightly higher transactions | HNS is one-way (can't disable); some Blob features limited (e.g. point-in-time restore) |
| Azure Files | Managed SMB/NFS file shares | Lift-and-shift file servers, mapped drives, apps needing a file path | Standard (pay as you go) or Premium (provisioned SSD) | SMB needs port 445; NFS is Premium only |
| Azure File Sync | Syncs an Azure file share to on-prem Windows Servers | Branch offices, poor WAN, keep local copies, multi-site same data | Storage Sync Service + per-server charge | Needs Windows Server 2016+ on-site |
| Azure NetApp Files | Enterprise NAS (NFS/SMB), sub-ms latency | SAP HANA, HPC, Oracle, demanding Linux workloads | Provisioned capacity pools, expensive | Overkill for general file shares |
| Premium block blob | Blob on SSD (BlockBlobStorage account kind) | High transaction rates, low latency (IoT, AI training) | Higher per GB, lower per transaction | Separate account kind; no access tiers |
| Managed disks | Block storage attached to VMs | VM OS/data disks | Per provisioned disk size | Not shared storage (except shared disks for clustering) |

##### Storage account kinds

| Kind | Supports |
|---|---|
| Standard general-purpose v2 | Blob, Data Lake Gen2, Files, Queues, Tables; all redundancy options; the default |
| Premium BlockBlobStorage | Block/append blobs on SSD |
| Premium FileStorage | Premium file shares (SMB + NFS) |
| Premium page blobs | Page blobs only (unmanaged disks) |

##### Blob vs Data Lake Gen2 (HNS)
- HNS gives real directories, **atomic directory rename/delete** (big performance win for Spark/analytics) and **POSIX ACLs** per file/directory.
- Enable at creation where possible; an upgrade from flat namespace is possible but **one-way**.
- Without an analytics or ACL need, leave HNS off to keep the full Blob feature set.
- **RBAC is evaluated before ACLs**: an RBAC data role (e.g. Storage Blob Data Reader at account scope) grants access everywhere and the ACLs are never consulted. For ACL-only control, give no data role.
- A principal needs **Execute (x)** on every parent directory to reach a child item.
- POSIX ACLs have **no deny entries**.
- Storage Blob Data **Owner** is needed to set ACLs/ownership.

##### Azure Files + File Sync
- Sync group = one **cloud endpoint** (Azure file share) + one or more **server endpoints** (folders on registered servers).
- **Cloud tiering**: hot files cached in full locally, cold files become placeholders recalled on open. Local server disk can be smaller than the full data set.
- The server is a cache, not the source of truth: rebuild it and it re-syncs. Back up the Azure share (Azure Backup for Files), not the server.
- Users connect to the local server share, so no port 445 to the internet is needed.

##### Azure Files identity-based access (SMB)

| Method | Client requirement | Notes |
|---|---|---|
| AD DS | Domain-joined, line of sight to a DC | Storage account joined to on-prem AD |
| Microsoft Entra Domain Services | Joined to Entra DS domain | Managed domain in Azure |
| Microsoft Entra Kerberos | Entra-joined or hybrid-joined devices | Hybrid identities; no DC line of sight needed. Cloud-only identity support is newer, check current docs |
| Storage account key | Any | Full access, avoid; blocked if shared key is disabled |

- Authorisation in two layers: **share-level Azure RBAC** (Storage File Data SMB Share Reader/Contributor/Elevated Contributor) + **NTFS permissions** on files and folders.
- Remote connectivity: direct over the internet (if port 445 is open), P2S/S2S VPN or ExpressRoute with a private endpoint, or Entra Private Access (Global Secure Access).

##### Access control for Blob

| Method | Identity-backed | Use for | Notes |
|---|---|---|---|
| Entra ID + RBAC data roles | Yes | Users, apps, managed identities | Recommended default |
| ABAC conditions | Yes | Restrict a role by container, path or blob index tags | Adds conditions to role assignments |
| User delegation SAS | Yes (signed with an Entra-issued key) | Time-limited access for people without accounts | Max 7 days; revoke by revoking delegation keys (kills all of them) or removing the signer's role |
| Service SAS | No (account key) | One service (Blob/Queue/Table/Files) | Can be linked to a **stored access policy** for individual revocation |
| Account SAS | No (account key) | Several services at once | Only revocable by rotating the key |
| Shared key | No | Legacy apps | Full admin access; disable with `allowSharedKeyAccess = false` |
| Anonymous | No | Public static content | Disable with `allowBlobPublicAccess = false` |

- Control plane vs data plane: **Owner/Contributor can create containers but can't read or write blobs** with Entra auth. That needs a data role (Storage Blob Data Reader/Contributor/Owner).
- Data role assignments can take several minutes to apply; the portal caches permissions.
- Disabling shared key also blocks account SAS and service SAS. Only Entra auth and user delegation SAS work.

##### Workload identities to storage
- Azure resources: **managed identity** + a data role at the narrowest scope (container where possible).
- On-premises servers: **Azure Arc** gives a system-assigned managed identity (local HIMDS token endpoint), so no secrets on disk. Supported by Az CLI (`az login --identity`) and Azure SDKs (`DefaultAzureCredential`).
- Avoid SAS or service principal secrets for long-running workloads: they need renewal, storage and rotation.

##### Moving data into storage

| Tool | Use for |
|---|---|
| AzCopy | Scripted copies/sync; supports Entra login |
| Storage Explorer | GUI, ad hoc |
| Azure Storage Mover | Managed, agent-based SMB/NFS migrations |
| Azure File Sync | Ongoing hybrid sync with caching |
| Data Box | Offline transfer of large volumes over limited bandwidth |

##### Exam gotchas
- "Users map a drive" / "replace the file server" → **Azure Files**, not Blob.
- "Branch office" / "slow WAN" / "keep local copies" / "same data across sites" → **Azure Files + File Sync with cloud tiering**.
- "Folder-level permissions" / "POSIX ACLs" / "analytics with Spark/Databricks" → **Data Lake Gen2 (HNS)**.
- "Lowest-latency NFS for SAP HANA/HPC" → **Azure NetApp Files**.
- "Very high transaction rate, low latency blobs" → **Premium block blob**.
- "Temporary access for someone without an account" → **user delegation SAS** (7-day max). The B2B guest + RBAC alternative gives named identity and auditing but needs an account.
- "No secrets / no keys" for an Azure resource → **managed identity**; for an on-prem server → **Azure Arc managed identity**.
- "Automatically tier or delete by age" → **lifecycle management policy**, not a Function or script.
- Owner on the subscription still gets "no permission to list data" → missing a **Storage Blob Data** role.
- Users read data their ACL shouldn't allow → an **RBAC data role at a broader scope** overrides ACLs (RBAC is checked first).
- Cheapest tier that still gives immediate access to data untouched for 90+ days → **Cold**, not Cool (Cool costs more to store; Archive needs hours of rehydration).
- Tier minimums: Cool 30 days, Cold 90, Archive 180; early deletion is charged.
- Revoking a leaked SAS: user delegation → revoke delegation keys; service SAS → stored access policy; account SAS → rotate the key.
- In design answers, always name **both** the storage option and how access is granted; the access half often decides the answer.

#### -Recommend a data storage solution to balance features, performance, and costs

##### Access tiers (Blob storage)
| Tier | Storage cost | Access/transaction cost | Min. retention | Latency | Notes |
|---|---|---|---|---|---|
| Hot | Highest | Lowest | None | ms | Frequently read/written data |
| Cool | Lower | Higher | 30 days | ms | Infrequent access, still online |
| Cold | Lower still | Higher still | 90 days | ms | Rarely accessed but needs instant access |
| Archive | Lowest | Highest + rehydration | 180 days | Hours (offline) | Rarely accessed, retrieval can wait |
| Smart | Hot rates for access ops, no retrieval fees | — | — | ms | Auto-tiers between online tiers by access; account-level; zonal redundancy only |

- Account **default tier**: Hot or Cool (Smart on zonal accounts). **Cold and Archive can never be the account default.**
- Blob tier shown as **"(Inferred)"** = inherits the account default; changing the default changes all inferred blobs.
- Tier can be set per blob at upload, by **Set Blob Tier**, or by lifecycle rules.
- Early deletion: deleting or re-tiering before the minimum is charged pro-rata for the remaining days.

##### Archive tier
- Offline: blob data can't be read or edited; metadata, properties, tags and list still work.
- **Only LRS, GRS, RA-GRS** accounts support Archive. Not ZRS, GZRS, RA-GZRS.
- Rehydration methods:

| Method | Result | Use when |
|---|---|---|
| Set Blob Tier (Hot/Cool/Cold) | Same blob moves online | You want the original back |
| Copy Blob to an online tier | New online copy; original stays archived | Must keep archived copy (compliance), or avoid early-deletion charges |

- Priority: **Standard** up to 15 hours; **High** usually < 1 hour for blobs < 10 GB (dearer).
- Large rehydrations at High priority are expensive — use Standard for planned retrievals.

##### Premium block blob accounts
- Separate account type (SSD), not a tier. No Cool/Cold/Archive.
- Highest per-GB storage, lowest transaction cost, consistent low latency.
- Choose for: high transaction rates, many small objects, low latency (IoT, analytics, AI/ML, interactive apps).
- Can't convert Standard → Premium in place: create a new account and copy data.

##### Lifecycle management
- Rules: scope (all blobs or filters: blob prefix `container/path`, blob index tags), blob types (block/append), subtypes (base blobs, versions, snapshots).
- Actions: tier to Cool / Cold / Archive, delete; actions apply in tier order.
- Runs roughly once a day; new or changed policies can take up to 24 hours (sometimes longer) to take effect.

| Condition | Clock based on | Best for |
|---|---|---|
| Last modified | Last write | Write-once data (logs, snapshots, footage after editing) |
| Created | Creation time | Fixed retention/deletion periods |
| Last accessed | Last read or write (needs **access tracking** enabled) | Unpredictable reads; supports **auto-tier back to Hot when accessed** |

- Different actions in one rule can use different conditions (e.g. tier on last accessed, delete on created).
- Access tracking: last access time updated at most once per 24h per blob.
- Change feed ≠ access tracking (change feed is a log of create/modify/delete events).

##### Other cost levers
- Reserved capacity (1 or 3 years) for large, predictable volumes (Hot/Cool/Archive, standard accounts).
- Redundancy: geo-redundancy roughly doubles storage cost; zonal blocks Archive.
- Blob inventory + access tracking to find data in the wrong tier.
- At small volumes, tier savings are tiny — simpler designs (e.g. Cool then delete) may win on admin effort.

##### Exam gotchas
- "Cheapest, retrieval can wait hours/days" → Archive. "Rarely accessed but needed instantly" → **Cold** (not Archive).
- "Needed within 1 hour from Archive" → **High** priority. "Must stay archived" → **Copy Blob**, not Set Blob Tier.
- "High transaction rate / small objects / low latency" → **Premium block blob** account.
- Lifecycle can't move to Archive on ZRS/GZRS/RA-GZRS → convert redundancy to LRS/GRS/RA-GRS, move to a new account, or accept Cold.
- Moving frequently read data to Cool/Cold **raises** the bill.
- Reopened/re-read data must go back to Hot → **Last accessed** + auto-tier to Hot. Last modified leaves it in a cool tier.
- Delete on **Created**, not Last accessed — reads would keep resetting retention.
- Tier on **Last modified** not Created when the active/editing period can overrun.
- Read the numbers: retention periods and deadlines in case studies (e.g. 3 years ≠ 2 years).
- Lifecycle rules aren't instant (≈ daily). Archive has a 180-day minimum.

#### -Recommend a data solution for protection and durability

## Design data integration

#### -Recommend a solution for data integration

#### -Recommend a solution for data analysis
