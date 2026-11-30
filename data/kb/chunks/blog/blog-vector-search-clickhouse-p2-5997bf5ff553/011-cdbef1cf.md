---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Vector
topic: vector-search-with-clickhouse-part-2-clickhouse
ch_version_introduced: '0.33110910654067993'
last_updated: '2026-11-30'
chunk_index: 11
total_chunks_in_doc: 30
---

│ 1.71 │ 17└──────────────────┴─────────────────┴─────────────────┴───────────────────┴───────┘ 18 192 rows in set. Elapsed: 0.026 sec. ``` Copy command Note that higher values for ZSTD will slow down compression and data insertion, although decompression speeds should remain reasonably constant (around [20% variance](https://engineering.fb.com/2016/08/31/core-data/smaller-and-faster-data-compression-with-zstandard/))).

The compression of floating point numbers is an area of research, with several lossy candidates based on quantization, such as the SZ algorithm being possible additions to ClickHouse. Other options include reducing the precision of our floating points to 16 bits. We discuss this below in the “Improving compression” section.

## Searching vectors in ClickHouse \#

As we covered in [Part 1 of this series](https://docs.google.com/document/d/1bmjP6Tb4hIp6ef9V2l-Pw01T0g23j9_rf8vCCBTgc50/edit#heading=h.rmyhuljgdjn9), performing vector search means comparing an input vector against a repository of vectors to find the closest match.

The input vector represents the concept of interest. In our case, this is either an encoded image or caption. The repository of vectors represents other images and their captions we wish to compare against.

When performing the search, the vectors are compared for proximity or distance. Two vectors that are close in distance represent similar concepts. The two vectors that are the *closest* in distance are the most similar in the set.

### Choosing a distance function \#

Given the high dimensionality of vectors, there are many ways to compare distance. These different mechanisms are referred to as *distance functions*.

ClickHouse supports a wide range of distance functions \- you can choose which is most appropriate for you, given your use case. For this post, we focus on two which are very commonly used in vector search:
