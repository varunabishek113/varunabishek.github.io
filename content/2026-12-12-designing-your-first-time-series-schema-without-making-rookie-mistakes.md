Title: Designing Your First Time-Series Schema Without Making Rookie Mistakes
Date: 2026-12-12
Category: Data Engineering
Tags: Data Engineering, Databases, schema-design, timescaledb, influxdb
Slug: designing-your-first-time-series-schema-without-making-rookie-mistakes

I have not deployed a million-sensor production cluster yet, so I am not going to pretend I have battle scars from scaling one at 3 AM.

What I *have* done while studying how TimescaleDB and InfluxDB work is examine the exact schema mistakes that trip beginners up the moment they move past a 100-row tutorial. If you design a time-series table the same way you design a normal CRUD table, your queries will crawl no matter which engine you install.

## Mistake #1: Mixing up tags and fields

Every time-series data model divides columns into indexed metadata used for filtering and unindexed raw numbers used for math.

**Tags (Indexed)** — Low-to-medium cardinality labels you put inside a `WHERE` or `GROUP BY` clause, such as `device_id`, `city`, or `sensor_type`.

**Fields (Unindexed)** — The actual numerical measurements you average, sum, or plot, such as `temperature = 28.4` or `memory_mb = 4096`.

The classic rookie mistake is putting a continuously changing floating-point number (like `temperature`) into an indexed tag column. You will generate millions of useless index entries and destroy write throughput.

## Mistake #2: Ignoring chunk sizing in TimescaleDB

When you create a hypertable, TimescaleDB asks for a chunk time interval (which defaults to 7 days). If your sensors emit 10 rows per minute, 7 days per chunk works fine. If your system ingests 50 million rows per day, a 7-day chunk balloons to 350 million rows—far too large for its B-tree indexes to fit inside RAM.

A standard sizing guideline documented by Tiger Data is choosing a chunk interval so that the active chunk's indexes occupy **no more than 25% of your server's available RAM**, leaving plenty of headroom for query execution and caching.

```sql
SELECT create_hypertable(
    'device_telemetry',
    by_range('recorded_at', INTERVAL '1 day')
);
```

## Mistake #3: Waiting until disk is full to set lifecycle policies

Do not wait until your server disk hits 99% full to think about data retention. Right after creating your table, configure two automated background policies:

- **Compression policy** — Convert chunks older than 7 days into compressed columnar storage so historical data takes up up to 90% less disk space.
- **Retention policy** — Automatically drop raw second-by-second chunks older than 90 days once your continuous aggregate has already saved the hourly summaries.

## Mistake #4: Putting unbounded IDs into tag columns

Never place unbounded, high-cardinality values—such as a random UUID per HTTP request, a raw user email address, or a full error stack trace—into an indexed tag column. Keep tags restricted to bounded categories (regions, device models, HTTP status codes) and store unique request IDs or payloads as unindexed fields.

## Mistake #5: Querying raw rows for live dashboards

If you know your frontend chart always displays 1-hour averages over the last 30 days, do not force the database to scan millions of raw 1-second rows every time a user refreshes the page.

> Build a continuous aggregate in TimescaleDB or a scheduled downsampling query in InfluxDB so your API reads pre-computed time buckets in milliseconds instead of rescanning raw history.

If you want to practice this hands-on on a standard laptop with 8 GB of RAM, spin up TimescaleDB in Docker, generate 5 million synthetic sensor rows with a short Python script, and compare `EXPLAIN ANALYZE` query latency before and after enabling chunk compression and a continuous aggregate.

---

### Verification & Sources (Not for Publishing)
* **Chunk Sizing & Memory Rule (25% RAM):** Tiger Data Documentation — *Best Practices for Sizing Chunks* (2025/2026).
* **Tags vs. Fields & Cardinality Hygiene:** InfluxData Documentation — *Schema Design and Data Layout Best Practices* (2026).