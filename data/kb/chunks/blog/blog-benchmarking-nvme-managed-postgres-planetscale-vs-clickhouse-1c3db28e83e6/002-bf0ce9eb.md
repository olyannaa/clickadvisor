---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Benchmarking
topic: benchmarking-nvme-backed-managed-postgres-planetscale-and-clickhouse-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 2
total_chunks_in_doc: 4
---

a dedicated **16 vCPU, 64 GB** instance in the same region, ensuring the client was never the bottleneck. **In short, both services were tested on the same VM family, instance sizes, region, and benchmark configuration.** ## Results \#

### \~100 GB dataset (scale 6849\) \#

| System | Machine | TPS | Avg latency (ms) | P95 (ms) | P99 (ms) |
| --- | --- | --- | --- | --- | --- |
| PlanetScale Metal | 16vCPU, 128GB RAM | 16,887\.23 | 15\.144 | 25\.729 | 32\.894 |
| ClickHouse Managed Postgres | 16vCPU, 128GB RAM | 25,429\.48 | 10\.073 | 20\.228 | 29\.146 |
| PlanetScale Metal | 4vCPU, 32GB RAM | 4,675\.85 | 54\.714 | 81\.073 | 103\.579 |
| ClickHouse Managed Postgres | 4vCPU, 32GB RAM | 6,242\.29 | 41\.050 | 80\.137 | 115\.215 |


The results show that ClickHouse Managed Postgres consistently outperformed PlanetScale Metal across both instance sizes. On the **16 vCPU / 128 GB** configuration, ClickHouse delivered **25,429 TPS**, about **51% higher throughput** than PlanetScale's **16,887 TPS**, while reducing average latency from **15\.1 ms** to **10\.1 ms**, **\~33% lower**.

On the **4 vCPU / 32 GB** configuration, ClickHouse achieved **6,242 TPS** vs **4,676 TPS**, a \~34% higher throughput and reduced average latency from **54\.7 ms** to **41\.1 ms** (\~25% lower).

Tail latencies (P95/P99\) were comparable on the smaller instance and consistently lower on the larger instance.

### \~500 GB dataset (scale 34247\) \#

| System | Machine | TPS | Avg latency (ms) | P95 (ms) | P99 (ms) |
| --- | --- | --- | --- | --- | --- |
| PlanetScale Metal | 16vCPU, 128GB RAM | 14,046\.42 | 18\.239 | 30\.756 | 38\.608 |
| ClickHouse Managed Postgres | 16vCPU, 128GB RAM | 21,693\.71 | 11\.809 | 23\.859 | 31\.369 |


The same trend continued with the larger **500 GB** dataset. On the **16 vCPU / 128 GB** configuration, ClickHouse Managed Postgres delivered **21,694 TPS**, compared to **14,046 TPS** for PlanetScale Metal, a **54% improvement in throughput**. At the same time, average latency dropped from **18\.2 ms** to **11\.8 ms**, with P95 and P99 latencies also consistently lower.

## Why is ClickHouse Managed Postgres faster than PlanetScale Postgres? \#
