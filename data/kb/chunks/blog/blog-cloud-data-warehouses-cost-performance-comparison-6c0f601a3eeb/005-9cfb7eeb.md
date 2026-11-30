---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"How
topic: how-the-5-major-cloud-data-warehouses-compare-on-cost-performance-clickhouse
ch_version_introduced: '9.236'
last_updated: '2026-11-30'
chunk_index: 5
total_chunks_in_doc: 13
---

axes.)* ![Blog-Costs.011.png](/_next/image?url=%2Fuploads%2FBlog_Costs_011_a2429a91bc.png&w=2048&q=75) *(Shown configurations represent the full spectrum for each engine; [details in Appendix](/blog/cloud-data-warehouses-cost-performance-comparison#what-configurations-we-compare).)* At 10B rows, the first real separation appears. Systems begin drifting out of the "Fast \& Low\-Cost" [quadrant](/blog/cloud-data-warehouses-cost-performance-comparison#how-to-read-the-scatter-plot-charts) as runtimes stretch and costs rise.

| Category | System / Tier | Runtime | Cost |
| --- | --- | --- | --- |
| **These are the only two systems still in the ideal quadrant at 10B rows, but with very different speed profiles.** | | | |
| `Fast & Low-Cost` | **ClickHouse Cloud** ([20 nodes](https://clickhouse.com/blog/clickhouse-parallel-replicas)) | [\~67 s](https://github.com/ClickHouse/CostBench/blob/9455db619f29f5141b35f9efd93025867af1f56c/clickhouse-cloud/results_10B/aws.20.236.parallel_replicas.json) | [\~$4\.27](https://github.com/ClickHouse/CostBench/blob/9455db619f29f5141b35f9efd93025867af1f56c/clickhouse-cloud/results_10B/aws.20.236.parallel_replicas.json) |
| `Fast & Low-Cost` | **Databricks (Large)** | [\~604 s](https://github.com/ClickHouse/CostBench/blob/9455db619f29f5141b35f9efd93025867af1f56c/databricks/results_10B/clickbench_Large_enriched.json) | [\~$4\.70](https://github.com/ClickHouse/CostBench/blob/9455db619f29f5141b35f9efd93025867af1f56c/databricks/results_10B/clickbench_Large_enriched.json) |
| **These systems are still reasonably fast, but prices jump sharply as data grows.** | | | |
| `Fast & High-Cost` | **Snowflake (4X\-Large)** | [\~135 s](https://github.com/ClickHouse/CostBench/blob/9455db619f29f5141b35f9efd93025867af1f56c/snowflake/results_10B/4xl_enriched.json) | [\~$14\.41](https://github.com/ClickHouse/CostBench/blob/9455db619f29f5141b35f9efd93025867af1f56c/snowflake/results_10B/4xl_enriched.json) |
| `Fast & High-Cost` | **Databricks (4X\-Large)** | [\~188 s](https://github.com/ClickHouse/CostBench/blob/9455db619f29f5141b35f9efd93025867af1f56c/databricks/results_10B/clickbench_4X-Large_enriched.json) | [\~$19\.28](https://github.com/ClickHouse/CostBench/blob/9455db619f29f5141b35f9efd93025867af1f56c/databricks/results_10B/clickbench_4X-Large_enriched.json) |
| `Fast & High-Cost` | **BigQuery Enterprise (capacity)** | [\~350 s](https://github.com/ClickHouse/CostBench/blob/9455db619f29f5141b35f9efd93025867af1f56c/bigquery/results_10B/result_enriched.json) | [\~$11\.73](https://github.com/ClickHouse/CostBench/blob/9455db619f29f5141b35f9efd93025867af1f56c/bigquery/results_10B/result_enriched.json) |
| **BigQuery On\-Demand runs reasonably fast, but the on\-demand billing model pushes its costs high, far outside the scatter plot’s axis range.** | | | |
| `Fast & High-Cost` (off\-chart) | **BigQuery On\-Demand** | [\~350 s](https://github.com/ClickHouse/CostBench/blob/9455db619f29f5141b35f9efd93025867af1f56c/bigquery/results_10B/result_enriched.json) | [\~$169](https://github.com/ClickHouse/CostBench/blob/9455db619f29f5141b35f9efd93025867af1f56c/bigquery/results_10B/result_enriched.json) |
| **Costs stay low, but runtimes drift into multi\-minute or multi\-hour territory.** | | | |
| `Slow & Low-Cost` | **Snowflake (Large)** | [\~1,213 s](https://github.com/ClickHouse/CostBench/blob/9455db619f29f5141b35f9efd93025867af1f56c/snowflake/results_10B/large_enriched.json) | [\~$8\.09](https://github.com/ClickHouse/CostBench/blob/9455db619f29f5141b35f9efd93025867af1f56c/snowflake/results_10B/large_enriched.json) |
| `Slow & Low-Cost` | **Snowflake (X\-Small)** | [\~9,547 s (2\.6 hours)](https://github.com/ClickHouse/CostBench/blob/9455db619f29f5141b35f9efd93025867af1f56c/snowflake/results_10B/xs_enriched.json) | [\~$7\.96](https://github.com/ClickHouse/CostBench/blob/9455db619f29f5141b35f9efd93025867af1f56c/snowflake/results_10B/xs_enriched.json) |
| **These two are both slower *and* more expensive than far faster alternatives.** | | | |
| `Slow & High-Cost` | **Redshift Serverless (128 RPU)** | [\~1,068 s](https://github.com/ClickHouse/CostBench/blob/9455db619f29f5141b35f9efd93025867af1f56c/redshift-serverless/results_10B/enriched_10b.json) | [\~$13\.58](https://github.com/ClickHouse/CostBench/blob/9455db619f29f5141b35f9efd93025867af1f56c/redshift-serverless/results_10B/enriched_10b.json) |
| `Slow & High-Cost` | **Databricks (2X\-Small)** | [\~17,558 s (4\.9 hours)](https://github.com/ClickHouse/CostBench/blob/9455db619f29f5141b35f9efd93025867af1f56c/databricks/results_10B/clickbench_2X-Small_enriched.json) | [\~$13\.66](https://github.com/ClickHouse/CostBench/blob/9455db619f29f5141b35f9efd93025867af1f56c/databricks/results_10B/clickbench_2X-Small_enriched.json) |


When we look at the [cost\-performance score](/blog/cloud-data-warehouses-cost-performance-comparison#how-we-measure-overall-cost-performance-ranking), the separation becomes unmistakable:

![Blog-Costs.012.png](/_next/image?url=%2Fuploads%2FBlog_Costs_012_7d7df43431.png&w=2048&q=75)

The gap widens at 10 B rows:
