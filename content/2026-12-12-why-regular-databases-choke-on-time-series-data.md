Title: Why Regular Databases Choke on Time-Series Data
Date: 2026-12-12
Category: Data Engineering
Tags: Data Engineering, Databases, time-series, postgresql, system-design
Slug: why-regular-databases-choke-on-time-series-data

It sounds like the obvious move when you are building your first backend: put everything into PostgreSQL or MySQL and call it a day. Up to a few hundred thousand rows, that works without a single complaint.

Once your application starts logging data tied to a ticking clock—sensor readings, API latency, or stock ticks—that same database quietly starts falling behind.

Imagine trying to log every single cricket ball bowled across every local match in India into one giant spreadsheet, and every time someone asks for the average score in the last over, you have to scroll through ten million rows from top to bottom. Sounds ridiculous, right? That is essentially what happens when you force a regular relational table to handle high-speed time-series workloads.

When I first started studying backend systems beyond standard CRUD apps, I assumed a well-indexed SQL table could handle any workload you threw at it. Here is what actually breaks under the hood when time-series data scales up.

## What time-series data actually means

In a normal application database, you care about the **current state**. If a user changes their email address or updates an order status from "pending" to "shipped," you overwrite the existing row.

Time-series data works on the exact opposite principle: you never overwrite history. Every new event is continuously appended as a brand-new record so you can study how a system changes over time.

**Timestamp** — The exact moment an event happened, recorded down to the millisecond or nanosecond so events stay ordered.

**Metric or Field** — The numerical measurement you actually want to analyze, such as `cpu_temp = 74.2` or `voltage = 229.8`.

**Tags or Metadata** — Indexed labels describing where the reading came from, such as `server_id = web-02` or `region = ap-south-1`.

## Bottleneck #1: The B-tree index wall

Standard relational databases rely on **B-tree indexes** to locate rows quickly. A B-tree keeps keys sorted in a balanced structure so lookups stay fast when your table has a few hundred thousand rows.

When 50,000 sensors or microservices fire off telemetry readings every single second, that same B-tree turns into your biggest bottleneck. Once the table grows to hundreds of millions of rows, its index grows larger than your server's available RAM.

Every incoming insert then forces the database to swap index pages back and forth between RAM and disk. Disk I/O spikes, CPU usage climbs, and write throughput drops off a cliff.

## Bottleneck #2: Storage bloat from repetitive readings

A traditional row-oriented database treats every single row as a completely independent record on disk. If an environmental sensor reports `24.1°C` ten thousand times in a row because the room temperature barely moved, a regular database writes that floating-point number ten thousand separate times.

Time-series databases (TSDBs) exploit the fact that consecutive measurements change gradually. By grouping values of the same column together and applying specialized algorithms—such as **delta-of-delta encoding** for timestamps and **Gorilla XOR compression** for floating-point numbers—TSDBs routinely shrink disk usage by **80% to 90%** compared to standard relational tables.

## Bottleneck #3: The time math you do not want to write in raw SQL

Try writing a clean, fast query in standard SQL to compute a 5-minute rolling average over the last 30 days while filling missing sensor gaps with zeros. You end up nesting window functions, `generate_series()` joins, and subqueries that are painful to maintain and slow to execute.

TSDBs build time-series primitives directly into the query engine:

- **Time-bucketing** — Grouping raw timestamps into clean 1-minute, 15-minute, or 1-hour intervals automatically.
- **Gap-filling** — Interpolating missing intervals or carrying forward the last known reading when a sensor temporarily drops offline.
- **Retention policies** — Dropping raw second-by-second data older than 30 days automatically while keeping hourly summary rollups intact.

## When you should stick to a regular database

A TSDB is not a replacement for your primary transactional database, and treating it like one will create headaches fast.

> A time-series database shines when you are continuously appending immutable measurements over time. If your workload needs frequent row-level updates, complex multi-table foreign keys, or user authentication tables, stick to a standard relational database.

If you are building a portfolio project involving IoT telemetry, server monitoring, or financial ticks, stop trying to cram millions of timestamped rows into a single unpartitioned table. Spin up a local container with a TSDB first and observe how differently it handles bulk ingestion and time-window scans.

---

### Verification & Sources (Not for Publishing)
* **B-Tree Index & Memory Bottlenecks:** Tiger Data (TimescaleDB) Documentation — *Why Use a Time-Series Database* & *Hypertable Architecture* (2025/2026).
* **Compression Ratios & Algorithms:** Pelkonen et al., *Gorilla: A Fast, Scalable, In-Memory Time Series Database* (VLDB); Tiger Data Compression Docs.