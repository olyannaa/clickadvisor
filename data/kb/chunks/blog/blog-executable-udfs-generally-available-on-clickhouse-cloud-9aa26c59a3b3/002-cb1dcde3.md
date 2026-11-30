---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Executable
topic: executable-udfs-are-now-generally-available-on-clickhouse-cloud-clickhouse
ch_version_introduced: '3.25'
last_updated: '2026-11-30'
chunk_index: 2
total_chunks_in_doc: 17
---

wanted to see what their UDFs were doing to the cluster. Today, we are happy to announce that **executable UDFs are generally available on ClickHouse Cloud** on AWS, GCP, and Azure. Since the beta announcement, we have added:

- Native runtime \- upload a precompiled, statically linked binary instead of a Python script. Rust, Go, C\+\+, and JavaScript (compiled with Bun ) are supported today.
- Network access \- the private\-beta feature from the beta post is now available in every organization. UDFs can make outbound calls to public endpoints.
- Azure \- UDFs now run on all three clouds.
- A per\-process memory limit, and a `deterministic` flag that lets the query cache serve queries that call your UDF.
- 12 UDF endpoints in the Cloud API, and `clickhouse_udf` / `clickhouse_udf_attachment` resources in the Terraform provider (3\.24\.0\+) with per\-service version pinning.
- 8 `ProfileEvents` counters and 2 asynchronous metrics in ClickHouse 26\.6\+, so a query's UDF cost (wall time, pool wait, CPU, memory, bytes over the pipe) shows up in `system.query_log` next to everything else.

UDFs are not billed separately. They run inside your service's pods and consume the same CPU and memory as your queries.

The beta post scored \~6 billion stock trades with a PyTorch autoencoder. This time we built something closer to what most of you told us you're doing with UDFs, which is accounting \- in this case, working out where an LLM bill goes using the prompts you're already logging into ClickHouse. Full source for the UDFs, SQL, and Terraform is at [github.com/ClickHouse/llm\-token\-udf](https://github.com/ClickHouse/llm-token-udf).

## Why tokens? \#

If you run anything on top of an LLM, you log the calls somewhere: prompt, completion, model, latency, probably a trace ID. Increasingly that somewhere is ClickHouse, via ClickStack, Langfuse, or an OpenTelemetry collector using the GenAI semantic conventions.
