# Design data storage solutions (20–25%)

## Resources:

-

## Design data storage solutions for relational data

#### -Recommend a solution for storing relational data

##### Relational vs non-relational (when to pick relational)
- Relational = tables with a fixed schema, SQL queries, joins, constraints, transactions (ACID).
- Pick relational for **reporting and aggregation across many rows** (e.g. "uptime per server per month"), joins between entities, and strict consistency.
- Pick non-relational (e.g. Cosmos DB) for **fast key lookups at scale**, flexible JSON schemas and global distribution.
- The deciding factor is the **query pattern**, not just the shape of the data.

##### The options
| Option | What it is | Choose when | Not when |
|---|---|---|---|
| **Azure SQL Database** | PaaS single database (or elastic pool) on a logical server | New cloud apps, least admin, per-database scaling | Need SQL Agent, cross-database queries, CLR, linked servers, Service Broker |
| **Azure SQL Managed Instance** | Full SQL Server instance as PaaS, injected into a dedicated VNet subnet | Lift-and-shift needing **instance-level features** with no OS management | Simple apps (cost), many independent DBs with no feature need (use an elastic pool) |
| **SQL Server on Azure VM** | IaaS: you run SQL Server on Windows/Linux | **OS access** (RDP, agents), a pinned SQL version, unsupported features (e.g. SSRS on the box), full control | You want to avoid patching or backups |
| **Azure Database for PostgreSQL / MySQL (flexible server)** | Managed open-source engines | App already on PostgreSQL/MySQL | SQL Server compatibility needed |

**Decision flow:** start with SQL Database → instance-level feature needed? → Managed Instance → OS-level requirement? → SQL Server on VM.

##### Azure SQL Database building blocks
- **Logical server** = management container, not a machine: DNS name (`<name>.database.windows.net`), firewall rules, networking, Entra admin, auditing. Every SQL Database needs one, including serverless.
- **Single database** vs **elastic pool**: a pool shares compute between many databases whose peaks happen at different times. Databases in a pool still **can't** query each other.
- **Purchasing models:** DTU (bundled) vs vCore (separate compute and storage; Azure Hybrid Benefit and reservations are vCore only).
- **Service tiers (vCore):** General Purpose, Business Critical (local SSD, built-in readable replica), Hyperscale (up to 128 TB, fast scale and restore).
- **SKU names:** `GP_S_Gen5_2` = General Purpose, Serverless, Gen5 hardware, max 2 vCores (no `S` = provisioned).

##### Compute tier: provisioned vs serverless
| | Provisioned | Serverless |
|---|---|---|
| Billing | Per hour, used or not | Per vCore-second used; storage only while paused |
| Scaling | Fixed vCores | Scales between min and max vCores |
| Idle | Keeps running | **Auto-pauses** after a set delay (min 1 hour) |
| Best for | Steady, predictable, latency-sensitive load | Intermittent, unpredictable use; dev/test |
| Drawbacks | Pay when idle | Resume delay, first connection may fail (error 40613), so apps need retry logic; dearer per second under constant load |
- Serverless is available in General Purpose and Hyperscale only.

##### Free offer (Azure SQL Database)
- Per database: 100,000 vCore-seconds of compute, 32 GB data and 32 GB backup storage a month, for the life of the subscription (up to 10 free databases per subscription — check current limits).
- General Purpose serverless only. When the limit is reached, choose **auto-pause until next month** or **continue with billing**.
- Region availability can be restricted for some subscription types: the region simply doesn't appear in the location list. Fix with a region-access support request (quotas → SQL Database) or pick another region.

##### Networking and connectivity
| Connectivity method | Notes |
|---|---|
| No access | Default: public endpoint closed until you configure access |
| Public endpoint | Internet-reachable, filtered by firewall rules |
| Private endpoint | Private IP in your VNet; disable public access; needs private DNS (`privatelink.database.windows.net`) |
- **Allow Azure services and resources to access this server** = a 0.0.0.0 rule that allows **any Azure IP, including other customers' tenants**. Avoid it; use private endpoints or specific rules.
- **Firewall rules:** server-level (portal/CLI/T-SQL in master, applies to all DBs) vs database-level (T-SQL `sp_set_database_firewall_rule` only, travels with the DB).
- The firewall check happens **before** authentication (error 40615 = IP not allowed).
- **Connection policy:** Default (Redirect inside Azure, Proxy outside), Proxy (all traffic through the gateway, port 1433), Redirect (direct to the node, lower latency, needs ports 11000–11999 outbound).

##### Authentication
- **Microsoft Entra-only authentication** disables SQL logins entirely; a SQL admin login still exists in the background but can't be used.
- Set the Entra admin to a **group**, not one user, to avoid a single point of failure.
- Apps should use **managed identities**, so there are no stored passwords.

##### SQL Server on a VM essentials
- Licensing: Express/Developer images are free; pay-as-you-go images include the licence; Azure Hybrid Benefit for existing licences.
- **SQL IaaS Agent extension** (free): automated patching, automated backup, licence management in the portal.
- Backup with **Azure Backup for SQL in VM** (log backups as often as every 15 minutes).
- Cost control: auto-shutdown or a start/stop schedule (deallocate, not OS shutdown); disks still billed.
- Secure admin access: **Bastion** (no public IP; Standard/Premium for shareable links), **JIT VM access** (Defender for Servers P2), or P2S VPN.

##### Exam gotchas
- SQL Agent / cross-database queries / CLR / linked servers / Service Broker → **Managed Instance**.
- OS access, RDP, specific SQL version, unsupported features → **SQL Server on VM**.
- "Minimise admin effort" with no special features → **SQL Database**.
- **Many databases with different peak times → elastic pool**, not Managed Instance. MI is chosen for features, not for the number of databases. *(Got this wrong in the exam check.)*
- Intermittent use / dev/test / minimise idle cost → **serverless**; steady load or can't tolerate delays → **provisioned**.
- Every Azure SQL Database needs a **logical server**, even serverless; the logical server isn't compute.
- "Allow Azure services" ≠ secure — it opens the server to all Azure IPs.
- Database-level firewall rules are **T-SQL only**.
- No SQL logins allowed at all → **Entra-only authentication**.
- "RDP without a public IP" → Bastion; "open RDP only on request" → JIT.
- Azure SQL VM Express limits: 10 GB per database.

#### -Recommend a database service tier and compute tier

##### The three decisions
1. **Purchasing model:** DTU or vCore
2. **Service tier:** how the database is built (speed, resilience, maximum size)
3. **Compute tier (vCore only):** provisioned or serverless

##### DTU vs vCore

| | DTU | vCore |
|---|---|---|
| What you buy | Fixed bundle of CPU, memory and IO | vCores and storage chosen separately |
| Tiers | Basic, Standard, Premium | General Purpose, Business Critical, Hyperscale |
| Serverless | No | Yes (General Purpose, Hyperscale) |
| Azure Hybrid Benefit | No | Yes, with limits (see below) |
| Reservations | No | Yes, provisioned compute |
| Choose when | Small, simple, predictable monthly cost | Flexibility, licence reuse, larger workloads (Microsoft's recommended model) |

DTU tiers:

| Tier | Max size | Use for |
|---|---|---|
| Basic | 2 GB, 5 DTU | Dev/test, very small databases |
| Standard | 1 TB | General workloads |
| Premium | 4 TB | High IO, readable copy, In-Memory OLTP |

- You can convert between DTU and vCore while the database is online.
- SQL Managed Instance is vCore only.

##### vCore service tiers

| | General Purpose | Business Critical | Hyperscale |
|---|---|---|---|
| How it's built | One engine, remote storage | Several copies, each with local SSD | Engine separated from storage spread over page servers |
| Max size | 4 TB | 4 TB | 128 TB |
| Typical IO latency | 5–10 ms | 1–2 ms | 1–2 ms for frequently used (cached) data |
| Readable copies | None | 1, included in the price | Up to 4 HA replicas, plus named replicas |
| In-Memory OLTP | No | Yes | No |
| Serverless | Yes | **No** | Yes |
| Hybrid Benefit | Yes (provisioned) | Yes | Not for new databases |
| Relative cost | Lowest | Roughly 2.5x GP per vCore | Between the two; replicas cost extra |
| Choose when | Most workloads (default) | Low latency, fast failover, built-in read copy | Very large or fast growing, quick backup/restore and scaling |

All three offer zone redundancy.

##### Provisioned vs serverless

| | Provisioned | Serverless |
|---|---|---|
| Billing | Per hour for the vCores configured | Per second for the vCores used |
| Scaling | Manual | Automatic between min and max vCores |
| Auto-pause | No | Yes; only storage is billed while paused |
| Unit price | Lower | Higher per vCore |
| Hybrid Benefit / reservations | Yes | No |
| Choose when | Steady or busy workloads | Intermittent, unpredictable, dev/test |

- Auto-pause delay on General Purpose: 15 minutes to 7 days, default 60 minutes, or disabled. On Hyperscale, auto-pause is in preview with a 60-minute minimum.
- While running, you pay for at least the **minimum** vCores and memory, even when idle.
- The first connection to a paused database can fail (error 40613) while it resumes: use retry logic.
- Some features stop a database auto-pausing, e.g. geo-replication and long-term retention.

##### Reading the SKU name
- `GP_Gen5_2`: General Purpose, provisioned, Gen5 hardware, 2 vCores
- `GP_S_Gen5_2`: the same, but **S**erverless with a maximum of 2 vCores
- `BC_Gen5_2`: Business Critical
- `HS_Gen5_2`: Hyperscale

##### Changing tier
- Scaling is online. There's a **short connection break** at the switchover, and uncommitted transactions are rolled back, so apps need retry logic.
- A database **created** in Hyperscale can't move to another tier.
- A database **migrated** to Hyperscale can go back to General Purpose within 45 days.
- A database using In-Memory OLTP can't move down to General Purpose or Standard.

##### Elastic pools
- Many databases share one pool of DTUs or vCores.
- Best for lots of databases with **different, unpredictable peaks**. Not for one large or constantly busy database.

##### Decision order
1. Bigger than 4 TB or growing fast? **Hyperscale**
2. Very low latency, or a readable copy included? **Business Critical**
3. Quiet for long periods and a wake-up delay is fine? **General Purpose serverless**
4. Otherwise: **General Purpose provisioned**

##### Exam gotchas
- Low latency + built-in readable copy → **Business Critical**
- Tens of TB as a single database → **Hyperscale**
- Reuse SQL Server licences → **vCore**, provisioned (not DTU, not serverless)
- Intermittent use, lowest cost → **serverless**
- Steady, busy all day → **provisioned** (serverless costs more per vCore)
- No delay allowed on first connection → provisioned, or turn auto-pause off
- Error on first connection after idle, lowest-cost fix → **retry logic**, not a bigger tier
- Serverless isn't available on Business Critical or in the DTU model
- Reports only use the readable copy if the connection string has `ApplicationIntent=ReadOnly`
- Many databases with varied peaks → **elastic pool**

#### -Recommend a solution for database scalability

#### -Recommend a solution for data protection

##### The three states of data

| State | Example threat | Protection |
|---|---|---|
| At rest (files, backups, logs) | Stolen disk or backup | TDE |
| In transit (network) | Intercepted traffic | TLS (set a minimum of 1.2) |
| In use (queried, in memory) | A database admin reading sensitive values | Always Encrypted |

##### Which control for which requirement

| Control | What it does | Choose it when | Main limit |
|---|---|---|---|
| TDE, service-managed key | Encrypts data files, logs and backups. On by default for new Azure SQL databases | Encrypt at rest with the least effort | Anyone allowed to query sees readable data |
| TDE, customer-managed key (CMK) | Same encryption, but you own the key in Key Vault or Managed HSM | You must control, rotate or revoke the key | You carry the risk of losing the key |
| Always Encrypted | The client app encrypts chosen columns; the database never holds the usable key | Admins must not be able to read the data | App must support it; limited searching and filtering |
| Dynamic data masking | Hides part of a column in query results | Show only the last 4 digits, no app changes | Not encryption; admins see everything |
| Row-level security (RLS) | Filters which rows each user gets | Each customer or department sees only its own rows | Doesn't hide columns |
| Auditing | Records who ran what, when and from where | Prove who accessed data | Detects, doesn't prevent |
| Microsoft Defender for SQL | Threat alerts (e.g. SQL injection) and vulnerability assessment | Detect suspicious activity | Paid; alerts rather than blocks |
| Data Discovery & Classification | Finds and labels sensitive columns | Find out where personal data is | Labels only, no protection |
| Ledger | Cryptographic proof that data hasn't been changed | Prove records weren't tampered with | Doesn't hide or encrypt data |

##### TDE: service-managed or customer-managed key

| | Service-managed | Customer-managed |
|---|---|---|
| Who looks after the key | Microsoft | You |
| Rotation | Automatic | You control it (can be automated) |
| Can you revoke it? | No | Yes, and the database becomes inaccessible |
| Needs | Nothing | Key Vault with soft delete **and** purge protection, plus a managed identity for the server |
| Choose when | Least admin effort | Compliance or separation of duties demands it |

- The server's managed identity needs get, wrap key and unwrap key permissions (RBAC role: Key Vault Crypto Service Encryption User).
- Deleting the key or the identity, or removing its access, makes the databases inaccessible.
- Keep old key versions: older backups may still need them.

##### Always Encrypted

- **Deterministic:** the same value always encrypts the same way. Allows equality searches and joins, but patterns can be guessed.
- **Randomised:** more secure, but can't be searched without secure enclaves.
- **Secure enclaves:** allow richer queries, such as ranges and pattern matching, on encrypted columns.
- Only works if the database admins can't get to the keys, so keep the database admin and key admin roles separate.

##### Dynamic data masking

- Mask types: default, email, partial (custom string), random number, datetime.
- Admins always see unmasked data. Other users need the `UNMASK` permission.
- Can be bypassed by guessing: a `WHERE` filter runs against the real value.

##### Row-level security

- **Filter predicate:** silently hides rows on read. There's no error, so the user isn't told.
- **Block predicate:** stops writes that break the rule.
- The rule lives in the database, so every app gets it automatically.
- Common fit: multi-tenant apps sharing one database.

##### Auditing

| Destination | Choose it when |
|---|---|
| Log Analytics | You want to query and alert on the logs |
| Storage account | Cheap long-term retention, rarely read |
| Event Hubs | Streaming to a SIEM or third-party tool |

- Turn it on at server level to cover every database on the server, including new ones.
- For logs nobody can alter: storage with a **locked** time-based immutability policy.
- SQL writes audit logs as append blobs, so set "Allow protected append writes" to append blobs before locking the policy.
- Append blobs can't be moved between Hot, Cool, Cold and Archive. Lifecycle rules can still delete them.
- Logs hold the full query text, so they can contain sensitive data. Control who can read them.

##### Access and network

- **Entra-only authentication:** turns off SQL logins. Gives you MFA, Conditional Access and managed identities.
- **Least privilege:** give roles inside the database to groups, not individuals.
- **Private endpoint + public access disabled:** the database is only reachable from your networks.
- **Firewall rules:** limit which public IPs can connect, if public access stays on.

##### Exam gotchas

- **"Hide data from database admins" → Always Encrypted.** Not TDE, and not masking.
- **"The application can't be modified" + hide part of a value → dynamic data masking.** Always Encrypted needs app support.
- **"Each customer sees only their own rows" → row-level security.**
- **"We must manage or revoke the key" → TDE with a customer-managed key.** If it isn't asked for, service-managed is the least effort.
- **Customer-managed key → the vault needs soft delete AND purge protection.** Same for storage account CMKs. Not the firewall, a private endpoint or the Premium SKU. *(Got this wrong in the exam check: ask "what if the key is permanently deleted?")*
- **"Nobody, including admins, can alter the logs" → locked immutability policy.** A resource lock isn't enough, because an admin can remove it.
- **"Encrypt files and backups at rest" → TDE.**
- **"Who viewed the record?" → auditing. "Alert on SQL injection" → Defender for SQL. "Block SQL injection" → WAF.**
- Masking is not encryption, and auditing is not prevention.

## Design data storage solutions for semi-structured and unstructured data

#### -Recommend a solution for storing semi-structured data

##### What is semi-structured data?

- Data with some structure (usually JSON) but no fixed schema: each item can have different fields.
- In a relational table, varying fields mean lots of NULL columns and a schema change for every new field.
- Clues in a question: "schema varies", "fields change often", "JSON documents", "key-value".

##### Choosing a service

| Option | Choose it when | Watch out for |
|---|---|---|
| Cosmos DB for NoSQL | New app, flexible JSON, low latency, global scale | Poor partition key = high cost |
| Cosmos DB for MongoDB (RU) | Moving a MongoDB app with few code changes; RU-based scaling | Check supported MongoDB features |
| Azure DocumentDB (MongoDB compatible) | MongoDB app that suits vCore-based sizing | Formerly Cosmos DB for MongoDB (vCore), renamed Nov 2025; the exam may use either name |
| Cosmos DB for Apache Cassandra | Existing Cassandra app | Only when Cassandra is named |
| Cosmos DB for Apache Gremlin | Graph data (relationships between things) | Only when graph is needed |
| Cosmos DB for Table | Table storage app needing global reach or guaranteed latency | Dearer than Table storage |
| Azure Table storage | Simple key-value lookups at the lowest cost | Basic queries; no global distribution or latency guarantee |
| JSON in Azure SQL | Mostly relational data with a few flexible fields | Not built for huge, global scale |

- Table storage finds items by `PartitionKey` + `RowKey`.

##### Partition keys

- The partition key decides how Cosmos DB groups and spreads data.
- A good key has:
  1. High cardinality (many different values)
  2. Even spread of data and requests
  3. A place in most queries' filters
- Hard to change later: plan on copying the data to a new container.
- One item per partition key value is fine. There is no limit on the number of logical partitions.

| | Logical partition | Physical partition |
|---|---|---|
| What it is | All items sharing one key value | Actual storage and compute holding many logical partitions |
| Managed by | You (through the key) | Cosmos DB |
| Limits | 20 GB; 10,000 RU/s | About 50 GB; 10,000 RU/s |

- **Single-partition query:** filters on the partition key and goes to one place. Cheap at scale.
- **Cross-partition query:** doesn't filter on the key and fans out to every physical partition. Dearer as data grows.
- **Hot partition:** one key value gets most of the traffic, causing 429 errors while others sit idle.
- A bad key looks fine in testing, because a small container has only one physical partition.

| Good keys | Poor keys |
|---|---|
| `customerId`, `userId`, `deviceId` | `status`, `country`, `os`, a date |

##### Request units (RUs)

- The currency for all work: CPU, memory and I/O.
- Reading one 1 KB item by ID and partition key costs about 1 RU. Writes and queries cost more.
- Going over the provisioned RU/s returns **429** (too many requests).

##### Throughput modes

| Mode | Billing | Choose it when | Limits |
|---|---|---|---|
| Manual provisioned | Fixed RU/s, billed hourly whether used or not | Steady, predictable traffic | Spikes over the limit get 429s |
| Autoscale | Scales between 10% and 100% of a maximum | Variable or spiky traffic | 1.5x the manual rate per RU/s (single write region) |
| Serverless | Pay per RU used, no minimum | Light traffic with long idle gaps, dev/test | **One region only** |

- Free tier: first 1,000 RU/s and 25 GB free, one account per subscription. Must be chosen when the account is created. Not available with serverless.
- Provisioned throughput is charged in **every** region: RU/s x number of regions.

##### Consistency levels (strongest to weakest)

| Level | Guarantee | Choose it when |
|---|---|---|
| Strong | Always the latest write | Stale reads are never acceptable |
| Bounded staleness | Behind by no more than a set time or number of writes | "No more than X minutes behind" |
| Session (default) | You always see your own writes | User-facing apps |
| Consistent prefix | May be behind, but never out of order | Order matters, freshness doesn't |
| Eventual | Catches up in the end, any order | Lowest latency and cost, e.g. like counts |

- Strong and bounded staleness reads cost about 2x the RUs of the others.
- Strong works with multiple **read** regions, but writes are slower because every region must confirm.
- Strong isn't supported with multiple **write** regions.
- For multi-region accounts, the bounded staleness minimum is 300 seconds or 100,000 writes.
- Set at account level; individual reads can be relaxed to a weaker level.

##### Global distribution

- Regions can be added or removed at any time on provisioned accounts.
- Single write region + read regions: simpler and cheaper, with local reads.
- Multiple write regions: local writes and higher write availability, but you must handle conflicts and it costs more.
- Check data residency before adding a region.

##### Exam gotchas

- **Serverless = one region.** Look for a second region in the requirements before choosing it, even if traffic is spiky and cost matters. *(Got this wrong in the exam check.)*
- **Strong + multi-region reads = allowed. Strong + multi-region writes = not allowed.** *(Mixed these up in the session.)*
- "Minimise cost" only applies among options that meet **every** requirement. Rule options out first, then compare cost.
- Categories like OS or status feel tidy but make poor partition keys. *(Picked OS first.)*

| Keyword | Answer |
|---|---|
| Move MongoDB with minimal code change | Cosmos DB for MongoDB / Azure DocumentDB |
| Simple key-value, lowest cost | Table storage |
| Table storage app needs global reach | Cosmos DB for Table |
| Relationships, social network, graph | Cosmos DB for Gremlin |
| See own updates immediately | Session |
| At most X minutes behind | Bounded staleness |
| Unpredictable spikes + multiple regions | Autoscale |
| Occasional use, dev/test, one region | Serverless |
| 429s on one partition, others idle | Hot partition: choose a better key |
| High RU cost, queries don't filter on the key | Cross-partition queries |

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

##### Redundancy options (Azure Storage)

| Option | Copies | Protects against | Read secondary without failover? | Rough cost vs LRS |
|---|---|---|---|---|
| LRS | 3 copies, one datacentre (sync) | Disk, rack, node failure | — | 1× |
| ZRS | 3 copies across 3 availability zones (sync) | Datacentre/zone failure — no failover, no data loss | — | ~1.25× |
| GRS | LRS in primary + LRS in paired region (async) | Region failure | No — needs failover | ~2× |
| RA-GRS | As GRS | Region failure | Yes (`<account>-secondary` endpoint) | ~2.1× |
| GZRS | ZRS in primary + LRS in paired region (async) | Zone **and** region failure | No — needs failover | ~2.5× |
| RA-GZRS | As GZRS | Zone **and** region failure | Yes | ~2.6× |

- Within the primary region, replication is **synchronous**; to the secondary region it's **asynchronous** (RPO typically < 15 min, no SLA on it).
- **Last Sync Time**: writes before it are guaranteed on the secondary; anything after may be missing.
- Secondary = the **paired region** (e.g. UK South → UK West); you don't choose it.
- Not every option is available for every account type (e.g. premium block blob / file shares: LRS or ZRS only).
- Changing redundancy: LRS ↔ GRS is a simple setting change; LRS/GRS → ZRS/GZRS needs a conversion (customer-initiated or Microsoft-initiated) or a manual migration.

##### Failover

| Type | When | Notes |
|---|---|---|
| Customer-managed (unplanned) failover | Primary region down | Secondary becomes primary; **data after Last Sync Time is lost**; account becomes **LRS** afterwards — reconfigure geo-redundancy |
| Customer-managed planned failover | DR testing / planned move | No data loss; geo-redundancy kept (roles swap) |
| Microsoft-managed failover | Whole-region disaster | Microsoft's decision — don't design around it |

- Zone failures never need a failover with ZRS/GZRS — the other zones keep serving automatically.

##### Data protection features (Blob)

| Feature | Protects against | Notes |
|---|---|---|
| Blob soft delete | Blob deletes (and overwrites when versioning is **off**, via soft-deleted snapshots) | 1–365 days; on by default (7 days) for new accounts |
| Container soft delete | Container deletes | 1–365 days; on by default (7 days) |
| Versioning | Overwrites and deletes — previous versions kept automatically | Every write = new version → cost; tidy with lifecycle rules ("delete versions after N days") |
| Change feed | Nothing directly — ordered log of creates/updates/deletes | Needed for point-in-time restore; audit/event processing |
| Point-in-time restore | Rolling block blobs in containers back to an earlier time | Needs soft delete + versioning + change feed; restore window < soft delete retention; not for containers deleted outright |
| Resource lock (CanNotDelete / ReadOnly) | Deleting the **storage account** (management plane) | Doesn't stop data-plane blob deletes; applies even to Owners |
| Immutable storage (WORM) | Modification/deletion by **anyone**, incl. admins | Time-based retention and/or legal hold |
| Azure Backup (operational / vaulted blob backup) | Account deletion, longer-term recovery | Covered in backup objectives; vaulted copy survives account deletion |

- Microsoft recommends: **soft delete + container soft delete + versioning + a CanNotDelete lock** as the baseline.
- **Redundancy is not backup**: deletes and corruption replicate to every copy, including the secondary region.

##### Immutable storage (WORM)

| | Time-based retention | Legal hold |
|---|---|---|
| Duration | Fixed period (1 day – 146,000 days) | Until hold is cleared |
| Use | Regulatory retention (SEC 17a-4(f), FINRA, CFTC) | Litigation / investigation |
| Can coexist | Yes — both can apply at once | Yes |

| | Unlocked policy | Locked policy |
|---|---|---|
| Delete policy | Yes | Never |
| Shorten | Yes | No |
| Extend | Yes | Yes (max 5 times) |
| Compliant for regulators | No — testing only | Yes |

- **Scope**: container-level WORM or **version-level WORM** (needs versioning; protects every version; policy can be at account, container or individual version level).
- With version-level WORM + versioning, overwrites **succeed** (new current version) but previous versions stay immutable — history can't be destroyed.
- Can't delete a container/account while it holds blobs under an active locked retention period.
- Changing access tier (Hot → Cool/Cold/Archive) is allowed under WORM — use lifecycle rules for long retention cost.
- WORM ignores RBAC — even Owner/Storage Blob Data Owner can't delete.

##### Choosing — keyword → answer

| Requirement | Answer |
|---|---|
| Survive datacentre/zone failure, no data loss, cheapest | ZRS |
| Survive region failure, cheapest | GRS |
| Read data during a regional outage without failover | RA-GRS / RA-GZRS |
| Survive zone + region failure, highest durability | GZRS / RA-GZRS |
| Recover accidentally deleted blob/container | Soft delete / container soft delete |
| Recover previous content after overwrite | Versioning |
| Restore a container to how it was at 09:00 | Point-in-time restore |
| Stop someone deleting the storage account | CanNotDelete lock |
| Nobody (incl. admins) may modify/delete for N years | Locked time-based retention (WORM) |
| Keep data during a lawsuit, end date unknown | Legal hold |
| Ransomware protection for blobs | Versioning + version-level WORM (+ vaulted backup) |

##### Exam gotchas
- "Datacentre/zone failure, no failover, cheapest" → **ZRS**, not RA-GZRS (failover is only a region-level concept). *(Missed this one.)*
- GRS/GZRS secondary is **not readable** until failover — "read during outage" needs **RA-**.
- After an unplanned failover the account is **LRS** — reconfigure geo-redundancy.
- Missing recent data on the secondary → async replication → check **Last Sync Time**.
- Redundancy ≠ backup — a deleted container is deleted in the secondary too.
- Soft delete **does** protect overwrites when versioning is off (soft-deleted snapshots).
- CanNotDelete lock = management plane only; blobs can still be deleted.
- **ReadOnly lock on a storage account blocks List Keys** → key/connection-string access breaks.
- Unlocked WORM isn't compliant; "test first, then enforce" → unlocked then lock.
- Scope WORM to its own container so it doesn't block deleting other data.
- Point-in-time restore needs soft delete + versioning + change feed.
- Versioning adds cost per version — pair with lifecycle rules.

## Design data integration

#### -Recommend a solution for data integration

#### -Recommend a solution for data analysis
