# Awesome Ontology Modeling & Development

![Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-✔-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jjc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

---

## 📊 Sector Overview & Market Dynamics

The **Ontology Modeling & Knowledge Graph** sector is estimated at **$3.2–4.5B TAM (2024)**, growing at ~22% CAGR driven by enterprise AI adoption, regulatory compliance (GDPR, AI Act), and the rise of semantic layers for BI/AI agents. The market is **moderately concentrated** at the enterprise tier (Palantir, Neo4j, Stardog, TopBraid dominate large deals) but **highly fragmented** in the open-source/semantic-layer segment where Cube, Hasura, dbt, and emerging tools compete on different abstraction layers (OWL editors vs. metric layers vs. GraphQL APIs vs. property-graph specs). No single winner-take-all dynamic exists yet—enterprises typically adopt a *portfolio* (formal ontology editor + semantic layer + graph database).

---

## 🏢 SaaS / Hosted Platforms

| Platform | Description | Pricing (Starting Tier) | Free Tier / Trial | Company Size (Valuation/Revenue) |
|----------|-------------|-------------------------|-------------------|----------------------------------|
| **[Palantir Ontology](https://www.palantir.com/docs/foundry/ontology/overview/)** | Operational layer of Foundry—transforms raw data into real-world concepts. Object Types, Link Types, Interfaces, Action Types, Functions (TypeScript/Python/SQL), OSDK for type-safe SDKs. Best for Foundry customers wanting ontology-native modeling integrated with operational apps & AI agents. | **~$150K–$500K/year** (Foundry platform minimum; Ontology module included). No public per-seat pricing. | **No free tier**. 30-day guided trial via Palantir sales engagement (requires NDA, dedicated environment). | **~$60B market cap** (NYSE: PLTR, 2024). $2.2B+ ARR (FY2023). |
| **[Neo4j Aura / Ontology Graph Spec](https://neo4j.com/docs/ontology-graph-spec/)** | Open-source specification (Nov 2024) for machine-readable domain knowledge—JSON/YAML validated against JSON schema. Core primitives: nodes/relationships with stable IDs, labels, descriptions, aliases; full Neo4j type system (temporal, spatial, vector); cardinality, constraints, reference fields, named extensions. Interoperability mappings to RDFS/SHACL. Best for Neo4j users wanting pragmatic graph-oriented ontology spec with W3C interoperability. | **AuraDB Professional: $65/month** (1 vCPU, 4GB RAM, 20GB storage). **AuraDB Enterprise: ~$2,500/month** (dedicated, HA). Ontology Graph Spec itself is free (open spec). | **AuraDB Free: Forever free** — 1 vCPU, 1GB RAM, 5GB storage, 1 database, no HA. No time limit. | **~$2.5B valuation** (Series F, 2021). ~$200M ARR (2023 est.). |
| **[Stardog](https://www.stardog.com/)** | Semantic AI platform where ontologies are executable foundations for AI, analytics, reasoning. v12: streamlined mapping UX, model-mapping validation, ontology-driven knowledge extraction from unstructured text, granular Designer roles, synthetic data generation. Best for teams wanting ontology-driven knowledge extraction with production-grade Semantic AI. | **Stardog Cloud: $0.75/hour** (~$550/month) for Standard (4 vCPU, 16GB). **Enterprise: ~$3,000–$5,000/month** (dedicated, HA, SSO, audit). On-prem: custom. | **30-day free trial** (full Cloud Standard features). **Community Edition: Free forever** (on-prem, single-node, no HA, no Cloud features, max 50M triples). | **~$300M valuation** (Series C, 2021). ~$30–50M ARR (est.). |
| **[TopBraid EDG](https://www.topquadrant.com/)** | Knowledge graph creation & curation platform built on RDF. 20+ years semantic web expertise; 300+ preloaded ontologies. v8.5: complete OWL round-trip interoperability, EDG Copilot for AI-powered linking, PolicyPilot (GDPR KG, glossary gen), Medical Term Management. W3C standards compliance—no vendor lock-in. Best for enterprises needing RDF-based KGs with OWL interoperability & governance workflows. | **~$50K–$150K/year** (team license, 5–10 users). Enterprise: $200K+. Per-seat ~$10K–$15K/user/year. | **No free tier**. **60-day evaluation license** (full features, requires sales contact). Community/academic discounts available. | **Private (TopQuadrant)**. Est. **$15–25M ARR**. Profitable, 20+ years. |

> **Sorting:** By company size (valuation/revenue) descending → Palantir → Neo4j → Stardog → TopBraid EDG.

---

## 🔓 Open-Source GitHub Projects

| Project | ⭐ GitHub_Stars | Description |
|---------|---------|-------------|
| **[Hasura GraphQL Engine](https://github.com/hasura/graphql-engine)** [![Stars](https://img.shields.io/github/stars/hasura/graphql-engine?style=social)](https://github.com/hasura/graphql-engine/stargazers) | 32,122 | Open-source GraphQL engine (Apache 2.0) turning PostgreSQL into instant GraphQL API—queries, nested joins, aggregates, mutations, realtime subscriptions. Declarative row/column-level permissions. Actions, Remote Schemas, Event Triggers. Self-hostable Community Edition free. **Best for**: devs wanting instant permission-aware GraphQL API over PostgreSQL. |
| **[Cube Core](https://github.com/cube-js/cube)** [![Stars](https://img.shields.io/github/stars/cube-js/cube?style=social)](https://github.com/cube-js/cube/stargazers) | 21,445 | Leading open-source semantic layer (Apache 2.0 backend, MIT client) on top of Snowflake, BigQuery, Redshift, Databricks. Define metrics, dimensions, join paths once as code. Pre-aggregation caching. APIs: SQL, REST, GraphQL, **MCP server for AI agents**, DAX/MDX. **Best for**: governed metric layer with multi-protocol access for BI, embedded analytics, AI agents. |
| **[Neo4j](https://github.com/neo4j/neo4j)** [![Stars](https://img.shields.io/github/stars/neo4j/neo4j?style=social)](https://github.com/neo4j/neo4j/stargazers) | 17,563 | Native graph database (Community: GPLv3, Enterprise: commercial). Cypher query language, ACID, clustering. Foundation for Neo4j Ontology Graph Spec. **Best for**: graph-native applications needing property-graph storage & traversal. |
| **[Apache Doris](https://github.com/apache/incubator-doris)** [![Stars](https://img.shields.io/github/stars/apache/incubator-doris?style=social)](https://github.com/apache/incubator-doris/stargazers) | 16,323 | Real-time analytical database (Apache 2.0) with MPP architecture, vectorized engine, semi-structured data support. Used as semantic layer backend. **Best for**: high-concurrency OLAP with sub-second latency. |
| **[Apache Iceberg](https://github.com/apache/incubator-iceberg)** [![Stars](https://img.shields.io/github/stars/apache/incubator-iceberg?style=social)](https://github.com/apache/incubator-iceberg/stargazers) | 9,509 | Open table format (Apache 2.0) for huge analytic datasets. Schema evolution, time travel, partition evolution. Foundation for lakehouse semantic layers. **Best for**: ACID tables on object storage with multi-engine support (Spark, Flink, Trino). |
| **[Matter (Connected Home IP)](https://github.com/project-chip/connectedhomeip)** [![Stars](https://img.shields.io/github/stars/project-chip/connectedhomeip?style=social)](https://github.com/project-chip/connectedhomeip/stargazers) | 9,035 | Open-source connectivity standard (Apache 2.0) for IoT devices. Uses semantic modeling for device types, clusters, attributes. **Best for**: cross-platform IoT device interoperability with formal data models. |
| **[Apache AGE](https://github.com/apache/age)** [![Stars](https://img.shields.io/github/stars/apache/age?style=social)](https://github.com/apache/age/stargazers) | 4,977 | PostgreSQL extension (Apache 2.0) adding graph database support—openCypher queries, property graphs, hybrid relational+graph. **Best for**: Postgres users wanting graph capabilities without separate DB. |
| **[RDFLib](https://github.com/rdflib/rdflib)** [![Stars](https://img.shields.io/github/stars/rdflib/rdflib?style=social)](https://github.com/rdflib/rdflib/stargazers) | 2,579 | Pure Python library (BSD-3) for working with RDF—parsing, serializing, querying (SPARQL), reasoning. Foundation for many Python semantic web tools. **Best for**: Python developers building RDF/OWL pipelines. |
| **[Apache Kyuubi](https://github.com/apache/incubator-kyuubi)** [![Stars](https://img.shields.io/github/stars/apache/incubator-kyuubi?style=social)](https://github.com/apache/incubator-kyuubi/stargazers) | 2,383 | Distributed multi-tenant JDBC/ODBC server (Apache 2.0) for Spark, Flink, Trino. Unified SQL gateway for semantic layers. **Best for**: multi-tenant SQL access to lakehouse engines. |
| **[Protégé](https://github.com/protegeproject/protege)** [![Stars](https://img.shields.io/github/stars/protegeproject/protege?style=social)](https://github.com/protegeproject/protege/stargazers) | 1,693 | Free, open-source ontology editor (BSD-2) for **OWL 2.0**. Plugin architecture, DL reasoner integration, configurable rendering. Used by Gene Ontology project. Requires 4GB+ RAM (12–16GB for GO). **Best for**: ontologists & biomedical researchers editing formal OWL ontologies. |
| **[dbt MetricFlow](https://github.com/dbt-labs/metricflow)** [![Stars](https://img.shields.io/github/stars/dbt-labs/metricflow?style=social)](https://github.com/dbt-labs/metricflow/stargazers) | 1,946 | Open-source SQL generation & metric definition engine (Apache 2.0) powering dbt Semantic Layer. Metrics as code in dbt projects. JDBC API for querying metrics/dimensions. Reserved `metric_time` dimension. **Best for**: dbt-centric teams wanting metric definitions in code with self-hosted query engine. |
| **[Apache Atlas](https://github.com/apache/atlas)** [![Stars](https://img.shields.io/github/stars/apache/atlas?style=social)](https://github.com/apache/atlas/stargazers) | 2,170 | Data governance & metadata platform (Apache 2.0) with classification, lineage, search. HBase/Solr backend. **Best for**: enterprise data catalog & governance with Atlas metadata model. |
| **[Apache TinkerPop](https://github.com/apache/tinkerpop)** [![Stars](https://img.shields.io/github/stars/apache/tinkerpop?style=social)](https://github.com/apache/tinkerpop/stargazers) | 2,159 | Graph computing framework (Apache 2.0)—Gremlin traversal language, OLTP/OLAP providers. Vendor-agnostic graph abstraction. **Best for**: graph application developers needing portable traversal logic. |
| **[Apache Pekko](https://github.com/apache/incubator-pekko)** [![Stars](https://img.shields.io/github/stars/apache/incubator-pekko?style=social)](https://github.com/apache/incubator-pekko/stargazers) | 1,685 | Actor-based concurrency toolkit (Apache 2.0) for distributed systems. Successor to Akka. **Best for**: building resilient, scalable semantic/data processing pipelines. |
| **[openCypher](https://github.com/opencypher/openCypher)** [![Stars](https://img.shields.io/github/stars/opencypher/openCypher?style=social)](https://github.com/opencypher/openCypher/stargazers) | 1,031 | Open specification & reference implementation (Apache 2.0) for Cypher query language. Used by Neo4j, AGE, RedisGraph, Memgraph. **Best for**: standardizing graph query language across engines. |
| **[Blazegraph](https://github.com/blazegraph/database)** [![Stars](https://img.shields.io/github/stars/blazegraph/database?style=social)](https://github.com/blazegraph/database/stargazers) | 987 | High-performance RDF graph database (GPLv2) with SPARQL 1.1, RDFS/OWL reasoning, quad store. Used by Wikidata. **Best for**: large-scale RDF knowledge graphs with SPARQL endpoints. |
| **[Eclipse RDF4J](https://github.com/eclipse/rdf4j)** [![Stars](https://img.shields.io/github/stars/eclipse/rdf4j?style=social)](https://github.com/eclipse/rdf4j/stargazers) | 430 | Java framework (BSD-3) for RDF processing—parsing, storing, querying (SPARQL), reasoning. Multiple backends (memory, native, Elasticsearch). **Best for**: JVM-based semantic web applications. |

> **Sorting:** By GitHub_Stars descending. Stars_Badges link to each repo's stargazers page. Style: `social`, color: `white` (default).

### 📦 Additional Strong Open-Source Options

- **Prisma ORM** — Open-source database toolkit with schema modeling language (models, fields, relations, attributes) mapping to tables/collections, generating type-safe client APIs. **Best for**: application developers modeling data schemas for relational/MongoDB databases—not formal ontology modeling, but pragmatic schema-as-code.
- **ODK (Open Data Kit)** — Open-source data collection platform with XLSForm-based form building, offline collection, Central server. **Not an ontology modeling tool**—included per user reference; verify relevance before adoption.
- **Apache Jena** — Java framework for RDF/SPARQL/OWL (Apache 2.0). Includes TDB triple store, Fuseki SPARQL server. **Best for**: JVM semantic web stacks needing full RDF toolchain.
- **RDFox** — High-performance RDF triple store (commercial/academic free) with Datalog reasoning, incremental materialization. **Best for**: reasoning-heavy knowledge graphs with low-latency queries.
- **Wikibase** — MediaWiki extension powering Wikidata. Entity-centric data model, multilingual labels, statements with references/qualifiers. **Best for**: collaborative knowledge bases with provenance.

---

## 🛠️ Frameworks for Building Custom Systems

| Category | Recommended Tool | Why |
|----------|------------------|-----|
| **Formal OWL Ontology Editing** | **Protégé** | Established open-source standard; used by Gene Ontology & biomedical researchers worldwide. |
| **Governed Semantic Layer (Metrics/Dimensions)** | **Cube Core** | Pre-aggregation caching, multi-protocol APIs (SQL, REST, GraphQL, MCP), compile-time access control. |
| **dbt-Native Metric Definitions** | **MetricFlow** | Metric definitions in code with JDBC querying, version-controlled, reviewed, tested. |
| **Application-Level Schema Modeling** | **Prisma** | Schema-as-code for relational & MongoDB databases, type-safe client generation. |
| **Pragmatic GraphQL API Generation** | **Hasura** | Instant permission-aware GraphQL API over PostgreSQL without writing resolvers. |
| **Enterprise Ontology + Operational Workflows** | **Palantir Ontology** | Object types, link types, interfaces, action types, functions, OSDK—integrated with Foundry. |
| **Ontology-Driven Knowledge Extraction** | **Stardog** | Extracts knowledge from unstructured text using domain ontologies, normalizes & links to structured data. |
| **Enterprise Governance + 300+ Preloaded Ontologies** | **TopBraid EDG** | RDF-based, OWL round-trip, AI-powered linking (Copilot), GDPR KG (PolicyPilot), medical term mgmt. |

> **Gap Analysis**: No open-source project matches Palantir's Ontology integration with operational Action Types & Functions, Stardog's ontology-driven knowledge extraction from unstructured documents, or TopBraid EDG's enterprise governance with 300+ preloaded ontologies.

---

## 🤝 How to Contribute

1. **Fork** the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, SaaS or open-source, pricing/free-tier (for SaaS), GitHub_Stars (for OSS).
4. Submit PR with a short explanation.

⭐ **Star the repo if you find it useful!**

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Ontology modeling vs. semantic layer vs. schema modeling are distinct**:
  - **Protégé** = formal ontology editor for OWL/RDF 🦉
  - **Cube Core** & **MetricFlow** = semantic layers for metrics/dimensions over warehouse data 📊
  - **Prisma** & **Hasura** = schema/API modeling tools for application development 🛠️
  - **Palantir Ontology**, **TopBraid EDG**, **Stardog** = enterprise platforms combining ontology with operational workflows, governance, or knowledge extraction 🏢
  - These solve different problems and are not interchangeable.
- **Hasura's managed cloud has pivoted** away from the open-source engine: current pricing lists only the newer "DDN" supergraph product—no separate plan for the Community Edition engine. Self-hosting Community Edition is free under Apache 2.0.
- **Protégé requires significant RAM** for large ontologies: GO Ontology Editors need at least 4GB RAM, ideally 12–16GB for the Gene Ontology. ID range management and automatic creation date annotation require configuration.
- **Neo4j Ontology Graph Specification is new (November 2024)**: It is an **open specification**, not a full platform—validate schema and tooling support before production adoption.
- **ODK is not an ontology modeling tool**: It is a data collection platform—included per user reference only.

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Ontology-Modeling-Development&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Ontology-Modeling-Development&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Ontology-Modeling-Development&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Ontology-Modeling-Development&type=date&legend=top-left)

---

## ☕ Support

If you find this curated list helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** it for your own use
- 📢 **Sharing** it with colleagues and peers
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support helps maintain and improve this resource for the ontology modeling and knowledge graph community. Thank you! 🙏

---

<p align="center">
  <strong>Made for ontologists, knowledge engineers, data architects, and developers evaluating ontology modeling and semantic layer infrastructure.</strong> 🧠🔗
</p>

<p align="center">
  Let's be honest about the gap between open-source OWL editors and enterprise ontology platforms. 💡
</p>
