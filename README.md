### Hi there 👋


Started out writing embedded software for rocket guidance computers - real-time, no second attempts if the math was wrong. These days I point that same instinct at data platforms and databases: correctness first, then speed.

That means building data platforms - PostgreSQL, Citus (columnar), DuckDB, BigQuery, Airflow, dbt - and contributing to the engines and tools themselves: a merged pull request to [DuckDB](https://github.com/duckdb/duckdb)'s core engine, fixes to [browserless](https://github.com/browserless/browserless)'s session/process internals, and data-quality tooling ([Great Expectations](https://github.com/fivetran/great_expectations)). I'm currently building [KeyShred](https://github.com/keyshred-io/keyshred) - an open-source crypto-shredding encryption layer for the lakehouse, shipped as a DuckDB extension and Rust SDK, not an app built on top of one.

I also work on data acquisition - extracting data from a wide range of sources: web scraping, gRPC (real-time blockchain event streaming), document parsing, and browser automation.

Outside of my day job I write about data engineering and the tools I build and use.

---

### 🚀 Projects - Active Author / Maintainer

- **[KeyShred](https://github.com/keyshred-io/keyshred)** ![](https://img.shields.io/github/stars/keyshred-io/keyshred.svg?cacheSeconds=86400) - crypto-shredding for the lakehouse: per-subject field encryption for Parquet/lakehouse data, so erasing someone means destroying their key, not rewriting files. DuckDB-first query path, Python package, hash-chained audit log.

---

### ✍️ Articles

- **[Understanding MySQL Table Partitioning: Types and Examples](https://medium.com/@alex_m_datatogo/understanding-mysql-table-partitioning-types-and-examples-d094a77cc19c)** - Medium
- **[Which Upwork jobs end in a hire: a 7-question checklist vs. ML on 11,500 jobs](https://dou-ua.translate.goog/forums/topic/63372/?_x_tr_sl=uk&_x_tr_tl=en&_x_tr_hl=en&_x_tr_pto=wapp)** - dou.ua
- **[Extracting and Visualizing Binance Data with Apache Airflow, Tableau, and Docker](https://medium.com/@alex_m_datatogo/extracting-and-visualizing-binance-data-with-apache-airflow-tableau-and-docker-part-i-2bf318c5b80e)** - Medium

More posts on my [Medium blog](https://medium.com/@alex_m_datatogo).

---

### 🎤 Speaking

- **DEV Labs 2013** (Luxoft "Soft Labs" online conference) - "Big Data & Oracle Technologies" - [full archive: speaker list, agenda, slides](https://github.com/Aleksey-Movchanyuk/conference-archive/tree/main/DevLabs-SoftLabs-2013)
- **SOA-Day 2010** (Kyiv) - "SOA-based data integration for building real-time data marts" - [full archive: program, press coverage, photos](https://github.com/Aleksey-Movchanyuk/conference-archive/tree/main/SOA-Day-2010)

---

### 🔧 Recent open-source contributions

| Project | Pull Request | Result |
|---|---|---|
| [DuckDB](https://github.com/duckdb/duckdb) | [#29539](https://github.com/duckdb/duckdb/pull/29539) - regression tests for `fsum`/`favg` with infinite inputs | Merged |
| [browserless](https://github.com/browserless/browserless) | [#5689](https://github.com/browserless/browserless/pull/5689) - clear a stale `SingletonLock` before launching Chrome | Merged |
| [browserless](https://github.com/browserless/browserless) | [#5747](https://github.com/browserless/browserless/pull/5747) - `TIMEOUT=-1` now disables the per-job timeout instead of firing it after 1ms | Merged |
| [browserless](https://github.com/browserless/browserless) | [#5674](https://github.com/browserless/browserless/pull/5674) - `TOKEN_HEADER` opt-in setting to safely accept a token from the URL | Merged, shipped in v2.63.0 |
| [browserless](https://github.com/browserless/browserless) | [#5616](https://github.com/browserless/browserless/pull/5616) - per-session CPU/memory monitoring (full process tree, not just the main process) | Merged, shipped in v2.63.0 |
| [Great Expectations](https://github.com/fivetran/great_expectations) | [#12320](https://github.com/fivetran/great_expectations/pull/12320) - fixed a content-vs-id mismatch in `delete_expectation` | Merged |
| [browserless](https://github.com/browserless/browserless) | [#5585](https://github.com/browserless/browserless/pull/5585) - fixed a stale debugger `localStorage` URL | Merged, shipped in v2.58.3 |
| [browserless](https://github.com/browserless/browserless) | [#5594](https://github.com/browserless/browserless/pull/5594) - proper RFC 6455 close frame on session timeout | Merged, shipped in v2.57.1 |

<!--
**Aleksey-Movchanyuk/Aleksey-Movchanyuk** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
