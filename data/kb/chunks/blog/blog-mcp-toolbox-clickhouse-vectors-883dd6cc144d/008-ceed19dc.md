---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"How
topic: how-mcp-toolbox-turns-agent-text-into-clickhouse-vectors-clickhouse
ch_version_introduced: '1.9'
last_updated: '2026-11-30'
chunk_index: 8
total_chunks_in_doc: 19
---

= SharedMergeTree('/clickhouse/tables/{uuid}/{shard}', '{replica}') 9ORDER BY id 10SETTINGS index_granularity = 8192 ``` Copy command### Step 2: The Toolbox configuration \# Everything lives in one `tools.yaml`. Three kinds of resources: a source, an embedding model, and the tools. **The source**

ClickHouse Cloud connects over HTTPS on 8443; a local instance uses HTTP on 8123:

```
1kind: source
2name: my-clickhouse
3type: clickhouse
4host: ${CLICKHOUSE_HOST}
5port: ${CLICKHOUSE_PORT}
6database: ${CLICKHOUSE_DATABASE}
7user: ${CLICKHOUSE_USER}
8password: ${CLICKHOUSE_PASSWORD}
9protocol: ${CLICKHOUSE_PROTOCOL}
10secure: true
```
Copy command**The embedding model**  

As of 1\.9, `gemini` is the *only* supported provider \- there's a single `gemini` package under `internal/embeddingmodels`, and `openai`, `ollama`, `bedrock` and friends are all rejected at config parse time. If you need a different provider today, you're embedding outside Toolbox.

There are two ways to authenticate, and the choice is implied by which fields you set. An API key from Google AI Studio:

```
1kind: embeddingModel
2name: gemini-embedder
3type: gemini
4model: gemini-embedding-001
5apiKey: ${GOOGLE_API_KEY}
6dimension: 768
```
Copy commandOr `project` and `location` instead of `apiKey`, which switches it to the Vertex AI backend and picks up your Application Default Credentials:

```
1kind: embeddingModel
2name: gemini-embedder
3type: gemini
4model: gemini-embedding-001
5project: ${GOOGLE_CLOUD_PROJECT}
6location: ${GOOGLE_CLOUD_LOCATION}   # e.g. us-central1
7dimension: 768
```
Copy commandWith `gcloud auth application-default login` already done, that second form works with no further setup, and the server confirms which path it took on startup:

```
1INFO "Using Vertex AI backend for Gemini embedding" "my-project" "us-central1"
2INFO "Initialized 1 embeddingModels: gemini-embedder"
```
Copy commandThe field list is short and strict: `model`, `dimension`, and then either `apiKey` or `project` \+ `location`. Plausible\-looking extras (`useVertex`, `taskType`, `outputDimensionality`) are all rejected as unknown fields. You can see the reason for rejecting these fields in the source:
