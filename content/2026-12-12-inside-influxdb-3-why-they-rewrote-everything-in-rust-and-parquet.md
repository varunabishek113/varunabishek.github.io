Title: Inside InfluxDB 3: Why They Rewrote Everything in Rust and Parquet
Date: 2026-12-12
Category: Data Engineering
Tags: Data Engineering, Databases, influxdb, apache-arrow, apache-parquet, rust
Slug: inside-influxdb-3-why-they-rewrote-everything-in-rust-and-parquet

If you search for InfluxDB tutorials online, you will quickly run into a confusing mess of versions—InfluxDB 1.x, InfluxDB 2.x with a custom scripting language called Flux, and now InfluxDB 3.

Knowing why InfluxData threw out their old storage engine and rebuilt version 3 from scratch teaches you a lot about how modern data infrastructure is engineered.

## The cardinality trap that broke older versions

InfluxDB 1 and 2 were written in Go using a custom storage engine called TSM (Time-Structured Merge Tree). That architecture worked well until cloud infrastructure shifted toward ephemeral containers, serverless functions, and millions of unique IoT devices.

**Cardinality** — The number of unique combinations of indexed tag values in your dataset (for example, `region` × `host` × `container_id`).

In InfluxDB 1 and 2, every unique tag combination had to be tracked inside an in-memory inverted index. When Kubernetes pods started spinning up and dying every few minutes—each generating a brand-new `pod_id`—cardinality exploded into the tens of millions, spiking RAM usage until instances crashed.

## Rebuilding on the FDAP stack

To eliminate that memory ceiling, the engineering team rewrote the core database in **Rust** and built InfluxDB 3 on four open-source Apache projects—often called the **FDAP stack**:

**Apache Arrow** — Holds recent incoming data in memory in a standardized, zero-copy columnar layout for fast real-time queries.

**Apache DataFusion** — Acts as the SQL and InfluxQL query planner and vectorized execution engine.

**Apache Parquet** — Persists older, compacted data onto disk or cheap object storage like Amazon S3 or Google Cloud Storage.

**Apache Arrow Flight** — Streams high-volume query results over gRPC without expensive serialization overhead.

## How compute and storage stay separate

InfluxDB 3 decouples data ingestion from long-term storage:

- **Ingest buffer** — Incoming metrics hit an ingester, get written to a short-term Write-Ahead Log (WAL) for crash durability, and stay buffered in memory as Apache Arrow tables.
- **Background compaction** — Periodically, a compactor converts those in-memory Arrow buffers into sorted, compressed **Apache Parquet** files and flushes them to object storage.

Because tags are stored as dictionary-encoded Parquet columns on disk rather than a giant in-memory index, InfluxDB 3 removes the old cardinality bottleneck and handles virtually unlimited tag cardinality.

## Why Parquet persistence matters for AI and data science

This is the architectural detail that caught my attention most as an AI & Data Science student. In traditional databases, historical data sits locked inside a proprietary binary format—meaning you have to write fragile ETL pipelines just to export data for model training.

Because InfluxDB 3 stores historical telemetry as standard **Apache Parquet** files on object storage, external tools like **Pandas, Polars, DuckDB, and Apache Spark** can query those files directly without extra conversion steps.

## What they dropped along the way

InfluxDB 2 introduced **Flux**, a custom functional query language with a steep learning curve. InfluxDB 3 dropped Flux in favor of **standard SQL** (via DataFusion) alongside classic **InfluxQL**.

> InfluxDB 3 is built strictly as a high-throughput analytical telemetry engine. It does not support multi-table ACID transactions, foreign keys, or relational user schemas—so keep your transactional application tables elsewhere.

If you are studying data engineering, look closely at how the FDAP stack fits together; understanding Arrow, DataFusion, and Parquet explains how a huge portion of modern analytical engines are being built right now.

---

### Verification & Sources (Not for Publishing)
* **InfluxDB 3 Architecture & FDAP Stack:** InfluxData Learn Hub — *Architecture Overview of InfluxDB 3* (Oct 2026); InfluxData Blog — *Flight, DataFusion, Arrow, and Parquet* (Feb 2024).
* **Rust Rewrite & Cardinality Engineering:** InfoQ — *Engineering a Time Series Database Using Open Source: Rebuilding InfluxDB 3 in Apache Arrow and Rust* (Sep 2025).