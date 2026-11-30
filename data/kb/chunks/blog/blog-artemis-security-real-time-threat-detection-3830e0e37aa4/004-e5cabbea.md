---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"How
topic: how-artemis-security-runs-69x-faster-detection-queries-with-clickhouse-cloud-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 4
total_chunks_in_doc: 7
---

bump the limit to 1 MB and add size\-aware batching with a binary\-split fallback. If a batch fails, the system splits it in half to isolate the problematic rule, so one bad query never poisons an entire batch.

Sergey acknowledges that the system requires ongoing maintenance. The security research team regularly writes queries that push the classifier's heuristics, and keeping the coalescing percentage high means regularly tuning it for new edge cases. "It's an investment in platform stability, not set\-and\-forget," he says. "Overall, we find it quite worth it. Oftentimes, it's not through working with our great ClickHouse solution architects, reading documentation, or doing schema optimizations that get you the biggest results. Sometimes it pays to take a step back and look at your application usage."

## Solution \#2: AI\-powered ClickHouse debugging with Claude \#

Diagnosing performance issues in a high\-throughput ClickHouse deployment isn't exactly straightforward. For Artemis, understanding what went wrong means correlating signals across ClickHouse system tables, CloudWatch metrics, Datadog dashboards, the application database, and source code. Doing that manually takes time, requires deep familiarity with the infrastructure, and is error\-prone even for experienced engineers.

Artemis's solution is a Claude Code skill they call "/poke" (named in part for one of the office's favorite food options), a single debugging command that ties all of those systems together in one interface. A natural language prompt is enough to kick off an autonomous investigation. Sergey says he runs it around 20 times a day and calls it the team's "Swiss Army knife command" for infrastructure debugging.

The /poke skill is built on a relatively simple markdown file containing example ClickHouse system table queries, references to internal architecture documentation, and pointers to relevant source code. That context is enough for Claude to autonomously generate queries, pull data from multiple systems, write Python and bash scripts on the fly to massage the results, and surface actionable recommendations. "It performs crazy well," Sergey says.
