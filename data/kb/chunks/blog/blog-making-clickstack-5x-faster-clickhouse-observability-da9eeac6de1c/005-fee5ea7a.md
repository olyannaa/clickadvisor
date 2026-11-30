---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"How
topic: how-we-made-clickstack-5x-faster-for-clickhouse-observability-clickhouse
ch_version_introduced: '0.001'
last_updated: '2026-11-30'
chunk_index: 5
total_chunks_in_doc: 19
---

were the only variables. Throughput was pegged at 640 MiB/s (approximately 1\.5 PB/month), deployments consisted of three replicas with 24 CPU cores each, and all tests used a representative dataset ordered by timestamp to mimic real\-world ingestion patterns.

> This represented a realistic production environment and provided a strong baseline for evaluating schema changes. While individual deployments may benefit from further tuning based on their specific requirements, the resulting optimizations would be effective across a broad range of observability workloads we saw within our user base.

Focusing initially on the logs schema, we decided to use a dataset that was derived from the same OpenTelemetry corpus used in our [ClickCannon benchmarking work](https://clickhouse.com/blog/building-clickcannon-a-tool-for-benchmark-clickhouse#intro). This dataset had been adjusted to include characteristics such as the number of keys in `ResourceAttributes`, aligning them more closely with the average telemetry profiles seen in production. We continue to evolve this dataset over time, using insights from anonymized platform telemetry to ensure it remains representative of production workloads and the query patterns our customers rely on most.

## Evaluating improvements \#

Measuring the success of a schema change is more nuanced than simply looking at query latency. Every optimization introduces trade\-offs, and an improvement in one area can create regressions elsewhere. Our goal was not to produce the fastest possible benchmark result for a single query, but to improve ClickStack's overall efficiency, i.e., improving query performance while preserving a balanced operational profile. To achieve this, every schema iteration was evaluated against a consistent set of metrics and qualifying criteria before being considered for adoption.

> All benchmarks were performed using [ClickHouse Cloud warehouses](https://clickhouse.com/docs/cloud/reference/warehouses). Writes were directed to a parent service while queries were executed against a dedicated child service, allowing ingestion and query workloads to be isolated and evaluated independently.

We always begin by evaluating ingestion performance by measuring throughput, write\-service CPU utilization, write\-service memory consumption, and `MaxPartCountForPartition` — a metric that provides insight into how effectively ClickHouse is balancing inserts and merges. Depending on the nature of the optimization, some degradation in these metrics could be acceptable **if it delivers meaningful gains elsewhere**.

We then evaluate the impact on the compute\-compute\-separated read service, accounting for changes in CPU and memory requirements. Again, if these are appreciably impacted, they must be evaluated against the gains made in query performance.
