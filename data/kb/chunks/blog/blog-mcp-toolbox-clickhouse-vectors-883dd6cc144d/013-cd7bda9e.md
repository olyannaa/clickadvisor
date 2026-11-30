---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"How
topic: how-mcp-toolbox-turns-agent-text-into-clickhouse-vectors-clickhouse
ch_version_introduced: '1.9'
last_updated: '2026-11-30'
chunk_index: 13
total_chunks_in_doc: 19
---

is more interesting than it sounds. Be careful which columns you ask for, though: `data_uncompressed_bytes` covers column data only, while `bytes_on_disk` includes the secondary indices, so comparing those two directly tells you nothing. Break the index out separately:

```
1SELECT sum(rows) AS docs,
2       formatReadableSize(sum(data_uncompressed_bytes))              AS col_uncompressed,
3       formatReadableSize(sum(data_compressed_bytes))                AS col_compressed,
4       formatReadableSize(sum(secondary_indices_uncompressed_bytes)) AS idx_uncompressed,
5       formatReadableSize(sum(secondary_indices_compressed_bytes))   AS idx_compressed,
6       formatReadableSize(sum(bytes_on_disk))                        AS on_disk
7FROM system.parts
8WHERE database = 'vectors' AND table = 'documents' AND active
```
Copy command
```
1┌─docs─┬─col_uncompressed─┬─col_compressed─┬─idx_uncompressed─┬─idx_compressed─┬─on_disk────┐
21. │   57 │ 178.36 KiB       │ 162.34 KiB     │ 100.77 KiB       │ 69.05 KiB      │ 231.85 KiB │
3   └──────┴──────────────────┴────────────────┴──────────────────┴────────────────┴────────────┘
```
Copy commandEmbeddings really are close to incompressible \- 178\.36 KiB down to 162\.34 KiB is a compression ratio of **1\.1x**, where log and metric columns often manage 10x or more, because high\-entropy floats give the codecs nothing to work with. (That figure covers all three columns, but `embedding` is most of it; `content` is a few KiB of the total.) And the HNSW index is **29\.8% of the part** at this scale, 69 KiB of the 232 KiB total, buying you nothing over a brute\-force scan of 57 rows. So if you’re asking "should I add the index?" for a small corpus: not yet.

## Searching it \#

Now the part that either works or doesn't. Four queries, none of which share meaningful keywords with the documents they should retrieve, top three hits each with cosine distance:

**"making queries faster"**

```
10.1653  Distributed tables fan a query out to shards and merge the partial results…
20.1708  Dictionaries hold reference data in memory so joins become key lookups…
30.1715  Reading fewer columns is the single biggest lever on scan performance…
```
Copy command**"why did my container get killed"**

```
10.1833  The OOMKilled reason on a terminated container means it exceeded its memory limit…
20.2313  Liveness probes restart a container; readiness probes only remove it from…
30.2345  A pod stuck in CrashLoopBackOff is usually failing its own startup…
```
Copy command**"staying safe in bad weather on a hill"**
