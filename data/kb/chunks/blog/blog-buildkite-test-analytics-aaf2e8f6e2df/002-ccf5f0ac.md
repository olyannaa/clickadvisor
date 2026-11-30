---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"How
topic: how-buildkite-transformed-test-analytics-and-cut-costs-with-clickhouse-cloud-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 2
total_chunks_in_doc: 7
---

Gordon told the story of how Test Engine went from a simple Rails app to a streaming architecture—and why the team ultimately reached for [ClickHouse Cloud](https://clickhouse.com/cloud) to power customer\-facing analytics. ## From Rails app to streaming overload \#

Test Engine first launched with a traditional architecture using Ruby on Rails backed by Postgres. “It was great at the time, just to get started,” Gordon says. “But as more customers wanted to use the product, we realized the architecture couldn’t serve information at the speed and scale required by our customers. We needed to scale the platform.”

So in 2024, over six months, the team re\-architected ingestion, introducing Kafka to propagate test events and Flink to handful stateful processing and pre\-aggregations. Data flowed into multiple stores: Postgres for some aggregates, DynamoDB for fast key\-value lookups, and Iceberg tables in S3 queried via Athena (and later Trino) for flexible analysis. For a while, it looked like a success. “We unlocked the platform for large enterprise customers,” Gordon says. “They could onboard onto Test Engine, and everyone was happy.”

But as customers saw what was possible, they wanted more. “Our customers had a really strong demand to leverage the data in a way that’s intuitive to them,” Gordon says. They wanted to tag each test execution with arbitrary metadata—instance type, architecture, language version, cloud provider, feature flag—and then slice, dice, and group on the fly.

The existing tools weren’t built for that level of interactive, high\-cardinality analytics. Flink was great for “rule\-based actions” like detecting flaky tests, but “not very good for aggregations across lots of arbitrary user\-specified tags.” DynamoDB was “good for fast retrieval of individual records, but not really capable of doing real\-time analytics.” Iceberg plus Athena or Trino offered flexible querying, but it wasn’t nearly fast enough. And Kafka, Gordon says, was “never designed for the type of querying or aggregation we wanted to do.”

In short, Test Engine had the data, but not the interactive analytics experience customers were asking for. The team knew they needed a different kind of engine.

## Why ClickHouse Cloud was the perfect fit \#
