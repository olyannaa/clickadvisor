---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"How
topic: how-the-5-major-cloud-data-warehouses-really-bill-you-a-unified-engineer-friendly-guide-clickhouse
ch_version_introduced: '3.64'
last_updated: '2026-11-30'
chunk_index: 16
total_chunks_in_doc: 18
---

unused RPUs. RPUs will drop to zero if you don't run queries in the Redshift serverless environment, and if this remains at zero for an extended period, a cold start will occur (see the Metering granularity section below).

> **How Redshift’s scaling differs from BigQuery’s**  
>   
> BigQuery scales threads dynamically during execution; Redshift scales the entire compute envelope upfront: Compared with BigQuery’s slot\-based model, Redshift Serverless **adjusts the entire query’s compute size (RPUs) upfront**, whereas BigQuery **redistributes many small execution threads (slots) across stages while the query runs**.   
>   
> Once Redshift selects the RPU level, the whole query runs on that fixed amount of compute.

### Compute pricing \#

*(Official pricing, November 2025 → <https://aws.amazon.com/redshift/pricing/>)*

For **US East (N. Virginia)**, the on\-demand price is **$0\.375 per RPU\-hour**.

### Metering granularity \#

*(Metering behavior, November 2025 → AWS docs: [Amazon Redshift Serverless compute pricing details](https://aws.amazon.com/redshift/pricing/))*

Redshift Serverless bills RPU usage per second, with a 60\-second minimum charge.

Redshift automatically manages compute capacity and instantly scales to zero when not in use. There is no manual idle\-timeout setting, the service auto\-pauses internally until new queries arrive.

Redshift Serverless typically resumes quickly when the warm pool is still active. However, after longer idle periods, AWS may de\-allocate resources and a cold start can introduce tens of seconds of delay, even though this behavior is not surfaced explicitly in public documentation.

### How CostBench computes Redshift Serverless costs \#

Click to see the pricing logic

Mapping Redshift Serverless to cost follows the same CostBench pattern as the other engines, with one important twist:

**Redshift does not bill for wall\-clock runtime. It bills for RPU\-time.**

That means:

RPU\-time \= (wall\-clock runtime) × (RPUs actively used)  
  

…and the raw ClickBench output only contains wall\-clock runtime.

To compute real dollar costs, we extended the ClickBench runner to also fetch **billed RPU\-seconds** for every query using Redshift’s system tables and AWS APIs.

That extension lives in [get\_metrics.sh](https://github.com/ClickHouse/CostBench/blob/9455db619f29f5141b35f9efd93025867af1f56c/redshift-serverless/clickbench/redshift-serverless_extended/get_metrics.sh)

With that in place, the pipeline works like this:
