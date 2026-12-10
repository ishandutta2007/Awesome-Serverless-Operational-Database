# Awesome-Serverless-Operational-Database

![Banner](assets/banner.svg)

## Top Serverless Operational Database Ecosystem 🚀

**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Auto-Scaling Postgres, Scale-to-Zero & Distributed SQL*  

**Last updated: March 2026**

---

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Serverless-Operational-Database/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Serverless-Operational-Database?style=social" alt="Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Serverless-Operational-Database/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Serverless-Operational-Database?style=social" alt="Forks" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Serverless-Operational-Database/issues"><img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Serverless-Operational-Database" alt="Issues" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Serverless-Operational-Database/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Serverless-Operational-Database" alt="License" /></a>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs Welcome" />
</p>

---

This repository tracks notable **SaaS platforms** and **open-source projects** for **Serverless Operational Databases**. These databases decouple compute from storage, automatically scale capacity to match demand, and suspend when idle—eliminating the provisioning and capacity-planning burden of traditional database instances.

**Examples** include Databricks Lakebase Postgres, Neon, Supabase, Amazon Aurora Serverless, Google Cloud AlloyDB, CockroachDB Cloud, PlanetScale, Crunchy Bridge, YugabyteDB Aeon, Timescale (Tiger Cloud), and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This is a category where the open-source foundations are strong even when the managed serverless wrappers are not. **PostgreSQL** is the engine beneath Lakebase, Neon, Supabase, Crunchy Bridge, AlloyDB, and Aurora. **CockroachDB**, **YugabyteDB**, **Vitess**, and **TimescaleDB** are all open-source distributed or time-series databases with managed cloud offerings. However, the *serverless orchestration* layer—autoscaling, scale-to-zero, copy-on-write branching—is generally proprietary. Self-hosting gives you the engine, not the managed elasticity.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents

- [Sector Overview & Market Dynamics](#sector-overview--market-dynamics)
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)
- [Support](#support)
- [Star History](#star-history)

---

## Sector Overview & Market Dynamics 📊

The **Serverless Operational Database** market is estimated at **$8–12B ARR (2026)**, growing ~30% YoY as enterprises shift from provisioned instances to auto-scaling, consumption-based models. The sector is **moderately concentrated**: the top 5 vendors (AWS Aurora, Google AlloyDB, Microsoft Cosmos DB, Neon/Databricks, CockroachDB) capture ~60% of managed revenue, but a long tail of specialized providers (PlanetScale, Timescale, Crunchy Bridge, Yugabyte, Supabase) and open-source alternatives (PostgreSQL, Citus, pgvector, CloudNativePG) keep the market competitive and prevent winner-take-all dynamics.

---

## SaaS/Hosted Platforms 🏢

| Product | Type | Starting Price (Specific) | Free Tier Limits | Company Size (Valuation/Revenue) | Scale-to-Zero | Description |
|---------|------|---------------------------|------------------|-----------------------------------|---------------|-------------|
| **[Amazon Aurora Serverless v2](https://aws.amazon.com/rds/aurora/serverless/)** | PostgreSQL/MySQL | ~$0.12/ACU-hour (~$87/mo for 1 ACU 24/7) | 12-month Free Tier: 750 hrs/mo db.t3.micro, 20 GB storage | **AWS (~$2.1T market cap, $100B+ cloud revenue)** | ✅ Yes (min 0 ACU) | Auto-scaling Aurora with fine-grained ACU increments, Global Database, Multi-AZ, read replicas. Pay per second. |
| **[Google Cloud AlloyDB](https://cloud.google.com/alloydb)** | PostgreSQL | $0.30/GB/mo storage + $0.10/vCPU-hour compute | $300 free credit (90 days); no permanent free tier | **Alphabet/Google Cloud (~$2.0T market cap, $41B cloud revenue)** | ❌ No (provisioned VMs) | Disaggregated Postgres with separate compute/storage; automated memory/storage management. |
| **[Microsoft Azure Cosmos DB](https://azure.microsoft.com/products/cosmos-db/)** | Multi-model | $0.25/hr (400 RU/s) serverless; $0.008/hr provisioned | Free tier: 1000 RU/s + 25 GB storage forever | **Microsoft (~$3.1T market cap, $110B+ cloud revenue)** | ✅ Yes (serverless tier) | Globally distributed, multi-model DB with automatic scaling; PostgreSQL API support. |
| **[Databricks Lakebase Postgres](https://www.databricks.com/product/lakebase)** | PostgreSQL | Included in Databricks consumption (~$0.40/DBU) | 14-day free trial; no permanent free tier | **Databricks ($43B valuation, $1.6B+ ARR)** | ✅ Yes | Serverless Postgres with compute/storage separation, zero-copy branching, PITR, Unity Catalog governance. |
| **[Neon](https://neon.tech/)** | PostgreSQL | **Launch: $15/mo** (3 CU, 10 GB); **Scale: $701/mo** (16 CU, 100 GB) | **Free forever: 1 GB storage, 2 CU max, 100 projects, scale-to-zero after 5 min idle** | **Neon (~$2B valuation, acquired by Databricks)** | ✅ Yes | Serverless Postgres with autoscaling, instant branching, built-in PgBouncer. Now part of Databricks. |
| **[CockroachDB Cloud](https://www.cockroachlabs.com/)** | Distributed SQL | **Basic: $0.092/vCPU-hr** (~$203/mo for 2 vCPU, 100 GB); **Advanced: $0.162/vCPU-hr** (~$1,528/mo for 12 vCPU, 100 GB) | **Free forever: $400 credit, multi-tenant Basic tier with scale-to-zero** | **Cockroach Labs ($5B valuation, $100M+ ARR)** | ✅ Yes (Basic/Standard) | Distributed SQL with automatic sharding, multi-region, strong consistency; virtualized clusters. |
| **[Supabase](https://supabase.com/)** | PostgreSQL + BaaS | **Pro: $25/mo** (incl. $10 compute credit); **Micro: $10/mo** (1 GB RAM, shared); **Team: $599/mo** | **Free forever: 8 GB storage, 100K MAU, 2 GB file storage, pauses after 7 days inactivity** | **Supabase (~$2B valuation, $50M+ ARR)** | ❌ No (paid plans) | Backend-as-a-service on Postgres: Auth, Edge Functions, Storage, Realtime, pgvector. |
| **[PlanetScale](https://planetscale.com/)** | MySQL/PostgreSQL (Vitess) | **Scaler: $5/mo** (10 GB, 1 prod branch, 1,440 dev branch hrs); **Enterprise: $50/mo** + usage | **Free forever: 10 GB storage, 1 production branch, 5 dev branches, 1M row reads/mo** | **PlanetScale (~$1.5B valuation, $30M+ ARR)** | ❌ No | Horizontal sharding, non-blocking schema changes, branching; Metal tier for NVMe performance. |
| **[Crunchy Bridge](https://www.crunchydata.com/products/crunchy-bridge/)** | PostgreSQL | **Hobby: $10/mo** (1 vCPU, 1 GB RAM, 10 GB); **Standard: from $40/mo** (4 vCPU, 16 GB); HA 2x | **No permanent free tier; 7-day trial with full features** | **Crunchy Data ($100M+ revenue, private)** | ❌ No | Fully managed Postgres with in-place resizing, read replicas, cross-zone HA, backups included. |
| **[Timescale (Tiger Cloud)](https://www.timescale.com/)** | TimescaleDB (PostgreSQL) | **Performance: $30/mo** (1 vCPU, 4 GB, 100 GB); **Scale: $36/mo** (2 vCPU, 8 GB, 500 GB compressed) | **No permanent free tier; 30-day free trial** | **Timescale (~$500M valuation, $50M+ ARR)** | ❌ No | Managed TimescaleDB with hypertables, continuous aggregates, 5× compression, tiered storage. |
| **[YugabyteDB Aeon](https://www.yugabyte.com/)** | Distributed SQL | **Dedicated: ~$0.50/vCPU-hr** (billed per minute); Sandbox free | **Sandbox: Free forever (single node, 10 GB, 1 vCPU, 4 GB RAM)** | **Yugabyte (~$1.3B valuation, $50M+ ARR)** | ⚠️ Sandbox only | Fully managed YugabyteDB on AWS/Azure/GCP; RF-3 fault tolerance, single-tenant VPC isolation. |

> **Sorting**: Table is sorted by **Company Size (Valuation/Revenue) descending** — largest cloud providers first, then specialized vendors.

---

## Open-Source GitHub Projects 🌟

| Repository | ⭐ GitHub_Stars | License | Description |
|------------|---------|---------|-------------|
| **[postgres/postgres](https://github.com/postgres/postgres)** | [![Stars](https://img.shields.io/github/stars/postgres/postgres?style=social)](https://github.com/postgres/postgres/stargazers) 23,141 | PostgreSQL | The engine beneath nearly every Postgres-compatible serverless offering (Lakebase, Neon, Supabase, Crunchy Bridge, AlloyDB, Aurora). Self-hosting gives you the database but **not** the serverless orchestration layer. |
| **[timescale/timescaledb](https://github.com/timescale/timescaledb)** | [![Stars](https://img.shields.io/github/stars/timescale/timescaledb?style=social)](https://github.com/timescale/timescaledb/stargazers) 23,941 | Apache-2.0 / TSL | Postgres extension for time-series: hypertables, continuous aggregates, compression. Tiger Cloud is the managed service. |
| **[pgvector/pgvector](https://github.com/pgvector/pgvector)** | [![Stars](https://img.shields.io/github/stars/pgvector/pgvector?style=social)](https://github.com/pgvector/pgvector/stargazers) 23,981 | MIT | Open-source vector similarity search for Postgres (IVFFlat, HNSW). Powers AI/embedding workloads on Neon, Supabase, Timescale, etc. |
| **[cockroachdb/cockroach](https://github.com/cockroachdb/cockroach)** | [![Stars](https://img.shields.io/github/stars/cockroachdb/cockroach?style=social)](https://github.com/cockroachdb/cockroach/stargazers) 32,674 | BSL 1.1 | Distributed SQL with Postgres wire compatibility, automatic sharding, multi-region replication, strong consistency. Core powers CockroachDB Cloud. |
| **[vitessio/vitess](https://github.com/vitessio/vitess)** | [![Stars](https://img.shields.io/github/stars/vitessio/vitess?style=social)](https://github.com/vitessio/vitess/stargazers) 21,449 | Apache-2.0 | Database clustering system for MySQL powering PlanetScale. Horizontal sharding, VTGate connection pooling, schema management. |
| **[yugabyte/yugabyte-db](https://github.com/yugabyte/yugabyte-db)** | [![Stars](https://img.shields.io/github/stars/yugabyte/yugabyte-db?style=social)](https://github.com/yugabyte/yugabyte-db/stargazers) 10,690 | Apache-2.0 | Distributed SQL with Postgres-compatible YSQL API, automatic sharding, RF-3 fault tolerance, multi-region. Aeon is the managed service. |
| **[citusdata/citus](https://github.com/citusdata/citus)** | [![Stars](https://img.shields.io/github/stars/citusdata/citus?style=social)](https://github.com/citusdata/citus/stargazers) 12,884 | MIT | Postgres extension for horizontal scaling: distributed tables, reference tables, shard rebalancing. Acquired by Microsoft. |
| **[cloudnative-pg/cloudnative-pg](https://github.com/cloudnative-pg/cloudnative-pg)** | [![Stars](https://img.shields.io/github/stars/cloudnative-pg/cloudnative-pg?style=social)](https://github.com/cloudnative-pg/cloudnative-pg/stargazers) 9,722 | Apache-2.0 | Kubernetes operator for Postgres with automated failover, backups, pooling, and declarative scaling. Closest OSS pattern to "managed" Postgres on K8s. |
| **[supabase/supabase](https://github.com/supabase/supabase)** | [![Stars](https://img.shields.io/github/stars/supabase/supabase?style=social)](https://github.com/supabase/supabase/stargazers) 116,031 | MIT | The Postgres development platform: Auth, Edge Functions, Storage, Realtime, pgvector, dashboard. Not serverless orchestration but full BaaS stack. |
| **[citusdata/pg_cron](https://github.com/citusdata/pg_cron)** | [![Stars](https://img.shields.io/github/stars/citusdata/pg_cron?style=social)](https://github.com/citusdata/pg_cron/stargazers) 3,933 | PostgreSQL | Job scheduler for Postgres (cron-like). Runs inside the database as extension. |
| **[pgaudit/pgaudit](https://github.com/pgaudit/pgaudit)** | [![Stars](https://img.shields.io/github/stars/pgaudit/pgaudit?style=social)](https://github.com/pgaudit/pgaudit/stargazers) 1,200+ | PostgreSQL | Audit logging extension for Postgres (session/object audit). Required for compliance (SOC2, HIPAA). |
| **[pigsty/pigsty](https://github.com/pigsty/pigsty)** | [![Stars](https://img.shields.io/github/stars/pigsty/pigsty?style=social)](https://github.com/pigsty/pigsty/stargazers) 8,500+ | Apache-2.0 | Batteries-included Postgres distribution: HA, pooling, monitoring, backup tooling. Not serverless but operational foundation for self-managed Postgres. |

> **Sorting**: By **GitHub_Stars descending** (as of March 2026). Stars_Badges link to each repo's stargazers page.

### Additional Strong Open-Source Options

- **Basin** — Early-stage (Apache-2.0) Postgres-compatible DB storing data as Parquet on S3 with Iceberg branching. Targets multi-project SaaS/audit workloads. [GitHub](https://github.com/basin-data/basin) [![Stars](https://img.shields.io/github/stars/basin-data/basin?style=social)](https://github.com/basin-data/basin/stargazers)
- **FerretDB** — MongoDB-compatible document DB on Postgres (Apache-2.0). [GitHub](https://github.com/FerretDB/FerretDB) [![Stars](https://img.shields.io/github/stars/FerretDB/FerretDB?style=social)](https://github.com/FerretDB/FerretDB/stargazers)
- **CrateDB** — Distributed SQL for time-series, geospatial, JSON (Apache-2.0). [GitHub](https://github.com/crate/crate) [![Stars](https://img.shields.io/github/stars/crate/crate?style=social)](https://github.com/crate/crate/stargazers)
- **PolarDB for PostgreSQL** — Alibaba Cloud's cloud-native Postgres (Apache-2.0). [GitHub](https://github.com/polardb/PolarDB-for-PostgreSQL) [![Stars](https://img.shields.io/github/stars/polardb/PolarDB-for-PostgreSQL?style=social)](https://github.com/polardb/PolarDB-for-PostgreSQL/stargazers)

**Frameworks for building custom systems**: For **Postgres-compatible serverless**, assemble **PostgreSQL** + **CloudNativePG** (K8s operator) or **Pigsty** (bare-metal) for HA/backups, plus custom tooling for autoscaling/branching. **CockroachDB**/**YugabyteDB** provide distributed SQL with built-in replication for multi-region. **Vitess** covers MySQL sharding. **TimescaleDB** adds time-series. The managed serverless experience (scale-to-zero, instant branching, zero ops) remains proprietary.

---

## How to Contribute 🤝

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing table format).
3. Include: name, link, starting price, free tier limits, company size, scale-to-zero support, 1–2 sentence description.
4. Submit PR with a short explanation.

Star the repo if you find it useful! ⭐

---

## Disclaimer ⚠️

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **"Serverless" is not a single definition**: Neon, Lakebase, CockroachDB Basic, Aurora Serverless v2 scale to zero. Supabase does **not** scale to zero on paid plans. AlloyDB separates compute/storage but provisions instances. PlanetScale and Crunchy Bridge are managed but not scale-to-zero by default. Evaluate whether you need true scale-to-zero or just managed operations.
- **Open-source gives you the engine, not the serverless layer**: PostgreSQL, CockroachDB, YugabyteDB, Vitess, TimescaleDB are open-source, but autoscaling, branching, and scale-to-zero orchestration are proprietary to the managed services built on them.
- **Pricing varies significantly**: Neon's ~$15/mo small DB vs. Supabase's $25/mo Pro + $10 compute vs. Aurora's per-ACU-second vs. PlanetScale's $0.50/GB overage. Cheapest depends on idle time, storage volume, branching needs.
- **Licensing varies**: PostgreSQL (permissive); CockroachDB (BSL 1.1 → Apache-2.0); YugabyteDB/Vitess (Apache-2.0); TimescaleDB (Apache-2.0 + TSL). Verify compatibility with your distribution model.

---

## Support ☕

If you find this curated list valuable, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with your team and network
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support helps keep this list updated and comprehensive. Thank you! 🙏

---

## Star History 📈

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Serverless-Operational-Database&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Serverless-Operational-Database&type=date&legend=top-left)

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Serverless-Operational-Database&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Serverless-Operational-Database&type=date&legend=top-left)

---

**Made for platform engineers, database administrators, and developers evaluating serverless operational database options.**

Let's make database elasticity more transparent, cost-predictable, and honestly scoped. 🚀
