# Awesome-Serverless-Operational-Database

# Top Serverless Operational Database Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Auto-Scaling Postgres, Scale-to-Zero & Distributed SQL*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Serverless Operational Databases**. These databases decouple compute from storage, automatically scale capacity to match demand, and suspend when idle—eliminating the provisioning and capacity-planning burden of traditional database instances.

**Examples** include Databricks Lakebase Postgres, Neon, Supabase, Amazon Aurora Serverless, Google Cloud AlloyDB, CockroachDB Cloud, PlanetScale, Crunchy Bridge, YugabyteDB Aeon, Timescale (Tiger Cloud), and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This is a category where the open-source foundations are strong even when the managed serverless wrappers are not. **PostgreSQL** is the engine beneath Lakebase, Neon, Supabase, Crunchy Bridge, AlloyDB, and Aurora. **CockroachDB**, **YugabyteDB**, **Vitess**, and **TimescaleDB** are all open-source distributed or time-series databases with managed cloud offerings. However, the *serverless orchestration* layer—autoscaling, scale-to-zero, copy-on-write branching—is generally proprietary. Self-hosting gives you the engine, not the managed elasticity.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Databricks Lakebase Postgres](https://www.databricks.com/product/lakebase)**  
  Serverless Postgres with compute/storage separation, auto-scaling to zero when idle, instant zero-copy branching, point-in-time recovery, and Unity Catalog governance. GA on AWS (select regions) and beta on Azure; supports up to 8TB per instance and Postgres 17 with pgvector . Neon is now positioned as a set of backend primitives built around Lakebase Postgres .

- **[Neon](https://neon.com/)**  
  Serverless Postgres with autoscaling (up to 16 CU on Launch/Scale), scale-to-zero after 5 minutes idle, instant branching, and built-in PgBouncer pooling. Free plan (1 GB storage, 2 CU max); Launch at $0.106/CU-hour + $0.35/GB-month; typical small database ~$15/month, production ~$701/month . Now part of Databricks, with Lakebase Postgres at its center .

- **[Supabase](https://supabase.com/)**  
  Backend-as-a-service built on Postgres with Auth, Edge Functions, Storage, and Realtime. Compute instances range from Nano (free, shared, 0.5 GB RAM) to 16XL (64 vCPU, 256 GB RAM, ~$3,730/month). **Scale-to-zero is not available on paid plans**; Free plan projects pause after 7 days of inactivity . Pro from $25/month including $10 compute credit; Micro instance is $10/month .

- **[Amazon Aurora Serverless v2](https://aws.amazon.com/rds/aurora/serverless/)**  
  Auto-scaling Aurora configuration that adjusts capacity in fine-grained increments (ACUs) and can scale to zero when min capacity is 0. Supports MySQL and PostgreSQL-compatible editions with full Aurora features (Global Database, Multi-AZ, read replicas). Pay per second for capacity consumed; claims up to 90% savings versus peak provisioning .

- **[Google Cloud AlloyDB](https://cloud.google.com/alloydb)**  
  Disaggregated Postgres-compatible database with separate compute and storage layers; storage scales automatically across zones, compute nodes can be added for read pools. **Not strictly serverless**—instances are provisioned VMs with manual sizing, though memory/storage management is automated. Consumption-based pricing .

- **[CockroachDB Cloud](https://www.cockroachlabs.com/)**  
  Distributed SQL with Basic, Standard, and Advanced tiers. Basic/Standard are multi-tenant with sub-second cold starts, automatic scale-to-zero, and multi-region operation; Advanced provides dedicated resources. Strong isolation via virtualized clusters prevents noisy neighbors .

- **[PlanetScale](https://planetscale.com/)**  
  MySQL-compatible (Vitess) and Postgres-compatible database with horizontal sharding, branching, and non-blocking schema changes. Base plan includes 10 GB storage, 1 production branch, ~1,440 development branch hours; storage overage at $0.50/GB (network-attached) or $1.50/GB (HA). Metal databases use local NVMe for higher performance .

- **[Crunchy Bridge](https://www.crunchydata.com/products/crunchy-bridge)**  
  Fully managed Postgres with in-place resizing, read replicas, cross-zone HA failover, automated backups included, and Postgres 15/16/17 support. Pay-as-you-go by the minute for compute and storage, no networking/egress fees, connection pooling and backup storage included. SOC 2 Type 2, HIPAA-capable, VPC peering .

- **[YugabyteDB Aeon](https://www.yugabyte.com/)**  
  Fully managed YugabyteDB (distributed SQL, Postgres-compatible) on AWS, Azure, and GCP. Sandbox cluster is free (single node, 10 GB); Dedicated clusters scale to unlimited nodes/storage with RF-3 fault tolerance (node, AZ, or region level). Billed by the minute; single-tenant VPC isolation .

- **[Timescale (Tiger Cloud)](https://www.timescale.com/)**  
  Managed TimescaleDB (Postgres extension for time-series). Performance from $30/month, Scale from $36/month, Enterprise custom. Storage effective at 5× compression: $0.212/GB-month on Scale; tiered storage to object storage at $0.021/GB-month. Read replicas, multi-node HA, PITR up to 14 days (Scale) or 180 days (Enterprise) .

## Open-Source GitHub Projects

- **[PostgreSQL](https://github.com/postgres/postgres)**  
  The engine beneath nearly every Postgres-compatible serverless offering (Lakebase, Neon, Supabase, Crunchy Bridge, AlloyDB, Aurora). Open-source (PostgreSQL License). Self-hosting gives you the database but **not** the serverless orchestration layer—no built-in autoscaling, scale-to-zero, or copy-on-write branching without additional tooling.

- **[CockroachDB](https://github.com/cockroachdb/cockroach)**  
  Open-source distributed SQL database (BSL 1.1, with Apache-2.0 for some components) with Postgres wire compatibility, automatic sharding, multi-region replication, and strong consistency. The open-source core powers CockroachDB Cloud's Basic/Standard tiers; the multi-tenant virtualization layer is proprietary .

- **[YugabyteDB](https://github.com/yugabyte/yugabyte-db)**  
  Open-source distributed SQL database (Apache-2.0) with Postgres-compatible YSQL API, automatic sharding, RF-3 fault tolerance, and multi-region deployment. Aeon is the managed service built on this core .

- **[Vitess](https://github.com/vitessio/vitess)**  
  Open-source database clustering system for MySQL (Apache-2.0) that powers PlanetScale. Provides horizontal sharding, connection pooling (VTGate), and schema management. Self-hosting requires significant operational expertise; PlanetScale adds branching and managed operations .

- **[TimescaleDB](https://github.com/timescale/timescaledb)**  
  Open-source Postgres extension for time-series data (Apache-2.0 and TSL for some features). Adds hypertables, continuous aggregates, and compression. Tiger Cloud is the managed service; self-hosting requires you to operate both Postgres and the extension .

### Additional Strong Open-Source Options

- **Basin** — Early-stage open-source (Apache-2.0) Postgres-compatible database storing data as Parquet on S3 with Iceberg branching. Explicitly **not** for high-frequency single-project OLTP; targets multi-project SaaS and audit/event log workloads where storage cost dominates. Claims Pro tier covers 10 projects at $29/month versus Neon's ~$190/month at $19/project .
- **Pigsty** — Open-source Postgres distribution with HA, connection pooling, monitoring, and backup tooling; not serverless but provides the operational foundation for self-managed Postgres.
- **CloudNativePG** — Kubernetes operator for Postgres (Apache-2.0) with automated failover, backups, and scaling; the closest open-source pattern to a "managed" Postgres experience on Kubernetes.

**Frameworks for building custom systems**: For **Postgres-compatible serverless**, the open-source path requires assembling **PostgreSQL** with **CloudNativePG** (Kubernetes operator) or **Pigsty** (bare-metal/VM distribution) for HA and backups, plus custom tooling for autoscaling and branching. **CockroachDB** or **YugabyteDB** provide distributed SQL with built-in replication if multi-region resilience is the priority. **Vitess** covers MySQL sharding at scale. **TimescaleDB** adds time-series capabilities to Postgres. The managed serverless experience (scale-to-zero, instant branching, zero infrastructure ops) remains a proprietary convenience layer on top of these open engines.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **"Serverless" is not a single definition**: Neon, Lakebase, CockroachDB Basic, and Aurora Serverless v2 scale to zero. Supabase does **not** scale to zero on paid plans . AlloyDB separates compute/storage but provisions instances . PlanetScale and Crunchy Bridge are managed but not scale-to-zero by default . Evaluate whether you need true scale-to-zero or just managed operations.
- **Open-source gives you the engine, not the serverless layer**: PostgreSQL, CockroachDB, YugabyteDB, Vitess, and TimescaleDB are open-source, but autoscaling, branching, and scale-to-zero orchestration are proprietary to the managed services built on them.
- **Pricing varies significantly**: Neon's ~$15/month small database vs. Supabase's $25/month Pro plan plus $10 compute vs. Aurora's per-ACU-second billing vs. PlanetScale's $0.50/GB storage overage. The cheapest option depends on your idle time, storage volume, and whether you need branching.
- **Licensing varies**: PostgreSQL is permissive; CockroachDB uses BSL 1.1 (converts to Apache-2.0 after a period); YugabyteDB and Vitess are Apache-2.0; TimescaleDB has Apache-2.0 and TSL components. Verify compatibility with your distribution model.

---

**Made for platform engineers, database administrators, and developers evaluating serverless operational database options.**  
Let's make database elasticity more transparent, cost-predictable, and honestly scoped.
