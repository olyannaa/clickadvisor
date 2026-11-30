---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Building
topic: building-a-unified-data-platform-with-clickhouse-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 6
total_chunks_in_doc: 8
---

also leverage ClickHouse for internal BI use cases. We’ve found this setup very practical, as we can flexibly create new analytical views of our customer data without moving it from our production operational systems. ## In\-app Analytics \#

With all customer data in one place, using our ClickHouse cluster as a backbone for many other use cases was natural.
Our customers wanted to understand how their systems work at a higher level. They want to analyze the uptime of models and the frequency of errors, to reason about investments in data quality. Or understand the speed and cost of their models to maximize the value of their data infrastructure dollar investments.

All necessary observability, runtime, and quality metrics can be calculated from our log data. It’s also a perfect use case for a combination of ClickHouse and dbt.

To power our analytics views, we settled on a design with a dozen tables, each precalculating metrics for a particular set of use cases with predefined minimal time granularity to segment data. Our customers typically want to analyze trends in metrics monthly. We’ve decided to aggregate data into days to show the inter\-month trends.

We have composed a few layers of logic: We included additional materialized views to parse out metadata from JSON objects in raw logs. With raw data extracted, we then aggregate log\-level events into daily buckets, drastically reducing the tables’ size. Each UI query needs several thousands of rows tightly co\-located in the underlying storage. This is due to optimizations we’ve done with table ORDER KEYs. The typical query has to scan very little data from the disk. We consistently observe latency around \~100ms on the API endpoint level, where each API calls queries at least five different metrics, which are part of the overall UI and is very snappy.

Our in\-app analytics is as fast as any other application part, mainly thanks to optimized ClickHouse tables.

![synq_4.png](/_next/image?url=%2Fuploads%2Fsynq_4_06c8d45b50.png&w=2048&q=75)
![synq_5.png](/_next/image?url=%2Fuploads%2Fsynq_5_0d0a6b97db.png&w=2048&q=75)

## Conclusion \#

We've achieved a lot not even a year into our journey with ClickHouse. Our ClickHouse cluster needed tuning, but that is also its power.
