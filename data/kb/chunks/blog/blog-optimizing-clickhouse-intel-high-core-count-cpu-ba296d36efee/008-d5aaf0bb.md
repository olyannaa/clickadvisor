---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Optimizing
topic: optimizing-clickhouse-for-intel-s-ultra-high-core-count-processors-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 8
total_chunks_in_doc: 18
---

PR \#2842](https://github.com/jemalloc/jemalloc/pull/2842), but jemalloc didn’t have new stable releases for an extended period. Fortunately, we could resolve this issue through jemalloc's configuration parameters at compilation time. Based on ClickHouse [PR \#80245](https://github.com/ClickHouse/ClickHouse/pull/80245), the fix involved tuning jemalloc's configuration parameters:

```
1/// Original jemalloc configuration
2JEMALLOC_CONFIG_MALLOC_CONF = "oversize_threshold:0,muzzy_decay_ms:0,dirty_decay_ms:5000"
3/// lg_extent_max_active_fit defaults to 6, meaning memory can be reused from extents up to 64x larger than the requested allocation size
```
Copy command

```
1/// Optimized jemalloc configuration
2JEMALLOC_CONFIG_MALLOC_CONF = "oversize_threshold:0,muzzy_decay_ms:0,dirty_decay_ms:5000,lg_extent_max_active_fit:8"
3/// lg_extent_max_active_fit is set to 8.
4/// This allows memory reuse from extents up to 256x larger
5/// than the requested allocation size (2^8 = 256x vs default 2^6 = 64x).
6/// The 256x limit matches ClickHouse's two-level hash table structure (256 buckets).
7/// This enables efficient reuse of merged hash table memory blocks.
```
Copy command
**Performance impact**

The optimization improved

- the performance of ClickBench query Q35 by 96\.1%,
- memory usage (VmRSS, resident memory) and page faults reduced for the same query went down by 45\.4% and 71%, respectively.

The behavior of the memory allocator can have a dramatic impact on ultra\-high core count systems.

### **Optimization 2\.2: AST Query Rewriting for Memory Reduction ([PR \#57853](https://github.com/ClickHouse/ClickHouse/pull/57853))** \#

ClickBench query Q29 was memory\-bound and bottlenecked in excessive memory accesses caused by redundant computations of the form `sum(column + literal)`.

**Understanding the memory bottleneck**

ClickBench query Q29 contains multiple sum expressions with literals:

```
1SELECT SUM(ResolutionWidth), SUM(ResolutionWidth + 1), SUM(ResolutionWidth + 2), 
2       SUM(ResolutionWidth + 3), SUM(ResolutionWidth + 4), SUM(ResolutionWidth + 5), 
3       SUM(ResolutionWidth + 6), SUM(ResolutionWidth + 7), SUM(ResolutionWidth + 8), 
4       SUM(ResolutionWidth + 9), SUM(ResolutionWidth + 10), SUM(ResolutionWidth + 11), 
5       SUM(ResolutionWidth + 12), SUM(ResolutionWidth + 13), SUM(ResolutionWidth + 14), 
6       SUM(ResolutionWidth + 15), SUM(ResolutionWidth + 16), SUM(ResolutionWidth + 17), 
7       SUM(ResolutionWidth + 18), SUM(ResolutionWidth + 19), SUM(ResolutionWidth + 20),
8       -- ... continues up to SUM(ResolutionWidth + 89)
9FROM hits;
```
Copy command
The original query execution

1. **Loaded column** “ResolutionWidth” from storage once,
2. **Compute expressions** \- 90 times, creating 90 temporary columns (one per expression),
3. **Sum values** performing 90 separate aggregation operations on each computed column.

Creating 90 temporary columns and running 90 redundant aggregations obviously created massive memory pressure.

**Frontend query optimization for memory efficiency**
