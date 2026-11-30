---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"How
topic: how-clickhouse-makes-top-n-queries-faster-with-granule-level-data-skipping-clickhouse
ch_version_introduced: '0.044'
last_updated: '2026-11-30'
chunk_index: 1
total_chunks_in_doc: 8
---

# How ClickHouse makes Top\-N queries faster with granule\-level data skipping \| ClickHouse

\[{"@context":"https://schema.org","@type":"BlogPosting","headline":"How ClickHouse makes Top\-N queries faster with granule\-level data skipping","description":"A deep dive into how ClickHouse uses data\-skipping metadata to turn Top\-N queries into a pruning problem, cutting I/O and speeding up queries at scale.","publisher":{"@type":"Organization","@id":"https://clickhouse.com/\#organization","name":"ClickHouse","url":"https://clickhouse.com/","logo":{"@type":"ImageObject","url":"https://clickhouse.com/\_next/static/immutable/media/icon1\.3b4swr1c2xvk2\.png"}},"datePublished":"2026\-01\-19T10:29:01\.538Z","dateModified":"2026\-03\-03T12:31:15\.630Z","image":"/uploads/Release\_Highlight\_Template\_1200\_x\_630\_0d9cf2bc14\.png","author":{"@context":"https://schema.org","@type":"Person","name":"Tom Schreiber","url":"https://clickhouse.com/authors/tom\-schreiber","@id":"https://clickhouse.com/authors/tom\-schreiber\#person","image":"/uploads/tom\_schreiber\_headshot\_a0cb0ce627\.jpeg","jobTitle":"Sr. Manager, Product Marketing Engineering at ClickHouse"}}]\-\>Scroll to top\<\-Back- [Blog](/blog)
- /
- [Engineering](/blog?category=engineering)

Copy pageCopied!More actions- ![View as Markdown](/_next/static/immutable/media/icon-markdown.2-p3ljls89_ww.svg)**View as Markdown** Open this page in Markdown
- ![Open in ChatGPT](/_next/static/immutable/media/icon-chatgpt.0aw932qxrira1.svg)**Open in ChatGPT** Ask questions about this page
- ![Open in Claude](/_next/static/immutable/media/icon-claude.42qslf9ajhpwk.svg)**Open in Claude** Ask questions about this page
- ![Open in v0](/_next/static/immutable/media/icon-v0.0mczhus58alob.svg)**Open in v0** Ask questions about this page
# How ClickHouse makes Top\-N queries faster with granule\-level data skipping

![tom schreiber headshot](/_next/image?url=%2Fuploads%2Ftom_schreiber_headshot_a0cb0ce627.jpeg&w=96&q=75)[Tom Schreiber](/authors/tom-schreiber)Jan 19, 2026 · 13 minutes read
> **TL;DR**  
>   
> ClickHouse treats Top\-N as a first\-class query pattern. By using min/max metadata from data\-skipping indexes, it can skip entire granules before reading any data. In our examples this yields 5–10× faster Top\-N queries and 10–100× less data read, especially effective on large tables and cold cache.

**Prefer a quick walkthrough?**  

Watch Mark explain how ClickHouse optimizes Top\-N queries:

## Optimizing common query patterns \#

ClickHouse’s performance [leadership](https://benchmark.clickhouse.com/) comes from systematically identifying **common analytical query patterns** and aggressively optimizing **each of them** at the engine level.

Top\-N queries are one of the most important of these patterns.

They appear frequently in real analytical workloads, dashboards, monitoring queries, ranking reports, and exploratory analysis.

“Show me the latest events.”

“Who are the top customers by revenue?”

“What are the most expensive orders today?”

```
SELECT *
FROM orders
ORDER BY total_amount DESC
LIMIT 3;
```
Copy command

Over time, the engine has accumulated a large number of low\-level optimizations specifically designed to make Top\-N queries fast: streaming execution, read\-in\-order, lazy reading, and more.

This blog focuses on one additional optimization in that toolbox: a new way to **use data skipping indexes to eliminate work before any data is read**, further accelerating Top\-N queries as data sizes grow.

## How ClickHouse already optimizes Top\-N queries \#

ClickHouse already applies several optimizations to run Top\-N queries efficiently and fast:

1. [Streaming](https://clickhouse.com/docs/sql-reference/statements/select#implementation-details) Top\-N (bounded memory):
