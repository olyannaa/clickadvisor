---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"How
topic: how-we-made-clickstack-5x-faster-for-clickhouse-observability-clickhouse
ch_version_introduced: '0.001'
last_updated: '2026-11-30'
chunk_index: 16
total_chunks_in_doc: 19
---

for any strict equality operations. All queries benefit greatly from this, with some seeing up to 10x improvements in benchmarks. ![](/_next/image?url=%2Fuploads%2Fclickstack_perf_jul2026_image12_715d184dff.png&w=2048&q=75) *The green bars represent Bloom filters, while the yellow bars show text indexes using the direct\_read optimization.*

An added bonus is that text indexes are themselves searchable. Because the index is organized by token, it can efficiently support prefix lookups using `startsWith`. This opens up new possibilities for introspection. For example, by indexing concatenated key\-value pairs, we can quickly discover distinct values for a given key by querying for tokens that begin with `foo=`. ClickStack uses these capabilities to power autocomplete, filter suggestions, and other metadata\-driven features throughout the application, all without scanning the underlying telemetry data. The key and value introspection query improvements open up entire product features that were previously impractical.

![](/_next/image?url=%2Fuploads%2Fclickstack_perf_jul2026_image1_3ba5976db0.png&w=2048&q=75)
*The green bars represent the previous ClickStack introspection queries, while the yellow bars show introspection powered by these same text indices.*

## Conclusion \#

The optimizations described above have all been incorporated into the default ClickStack schema. Together, they address the most common observability query patterns while balancing query performance, ingestion efficiency, storage overhead, and operational complexity. The resulting schema looks substantially different from the one we started with, reflecting months of benchmarking, iteration, and validation against real\-world workloads.
