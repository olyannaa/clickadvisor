---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Why
topic: why-openai-chose-clickhouse-for-petabyte-scale-observability-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 4
total_chunks_in_doc: 6
---

by the knowledge that we had 50% headroom in CPU utilization, and woke up to find that was wiped out in a single night.” CPU usage spiked by 50% following the launch of image generation in GPT\-4o: ![OpenAI-03.png](/_next/image?url=%2Fuploads%2FOpen_AI_03_8ef7a955dc.png&w=2048&q=75)

Obviously, this wasn’t sustainable. “We knew we had to control ingest and scale up ClickHouse somehow,” Poom says. They added a third replica for queries only, so expensive lookups wouldn’t interfere with ingest. They began sampling aggressively and broke down logs by service, cluster, and container to find bottlenecks. While effective in a crisis, a core goal of modern observability is to analyze all data without resorting to sampling, a strategy detailed in our [cost optimization playbook](/resources/engineering/observability-cost-optimization-playbook). “But ultimately, that wasn’t enough.”

The breakthrough came when they profiled ClickHouse itself. In the stack traces, a pattern jumped out: more than half the CPU time was being spent building [Bloom filters](https://clickhouse.com/docs/optimize/skipping-indexes#bloom-filter-types)—index structures designed to skip over irrelevant data blocks during queries. The culprit? A single division instruction buried deep in the Bloom filter code.

As Poom explains, division operations are around 30 times slower than additions or bitwise operations, and ClickHouse was doing one for every insert. “We realized we were dividing by the same number over and over again. Every time we added an element to this Bloom filter, we were dividing its hash by the size of the array.”

With “almost a one\-line change”—replacing that division with a multiplication and bit shift—they “immediately saw a 40% reduction in CPU usage.” Poom shared a graph showing the before and after, and joked, “One could also say this was a time series of my heart rate over the period of that incident.”

CPU usage dropped by 40% after optimizing Bloom filter indexing with a one\-line fix:
![OpenAI-04.png](/_next/image?url=%2Fuploads%2FOpen_AI_04_2647fd0444.png&w=2048&q=75)

After the dust settled, a teammate upstreamed the change so the broader ClickHouse community could benefit. “The cloud\-nativeness and open\-sourceness of ClickHouse really saved us when we were in a pinch,” Akshay adds.

## What’s next for OpenAI and ClickHouse \#
