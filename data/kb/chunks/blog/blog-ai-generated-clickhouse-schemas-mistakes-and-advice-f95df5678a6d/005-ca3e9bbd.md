---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"AI
topic: ai-doesn-t-always-generate-perfect-clickhouse-schemas-yet-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 5
total_chunks_in_doc: 8
---

JSON type is powerful, and can allow you to build highly performant analytics over semi\-structured data](https://clickhouse.com/blog/json-data-type-gets-even-better), even when your data has thousands of key paths. However, it needs to be used appropriately for the nature of your data.

Under the hood, ClickHouse creates physical sub\-columns for your key paths, up to a set limit (`max_dynamic_paths`, default \= 1000\). Using physical sub\-columns makes sense when these key paths are common, and you’re likely to use those columns in your analytics.

However, if your data is truly dynamic with user\-defined properties, varying schemas, or unpredictable fields, you can create hundreds of persistent columns that are mostly empty and never queried. Or worse, raise the `max_dynamic_paths` limit to tens of thousands to accommodate.

The JSON type can be used effectively in both cases, but must be applied differently. We see LLMs rarely apply the appropriate settings for either scenario.

**What to do instead:** If your data is highly dynamic with unpredictable key paths, set `max_dynamic_paths` to 0\. This gives you a bucketed map type with no persistent sub\-columns, and it works well for data where you don't need columnar access to individual keys. Do **not** raise the `max_dynamic_paths` into the thousands.

If your data is semi\-structured and you have a manageable amount of frequently used key paths, use the JSON type and name which specific fields should be stored in a physical sub\-column. If your data is semi\-structured but legitimately has thousands of frequently used key paths, look into the [**advanced serialisation format** within the JSON type](https://clickhouse.com/blog/json-data-type-gets-even-better#advanced-shared-data). Note that the different serialisation formats have their own trade offs, particularly in regards to ingest performance.

### 5\. Projections that don't scale \#

**The scenario:** A user needs to serve queries with different ordering requirements. The LLM suggests adding projections. At development scale, perhaps a few hundred gigabytes, this works beautifully. But when the table grows to 5\-10\+ terabytes, latency spikes.

At query time, ClickHouse evaluates the mark counts across all projections to choose the optimal one for the query. As data grows, this evaluation itself becomes expensive. A projection that saved you time at small scale can add one to two seconds of latency at large scale, on every query, regardless of whether that projection is ultimately used.
