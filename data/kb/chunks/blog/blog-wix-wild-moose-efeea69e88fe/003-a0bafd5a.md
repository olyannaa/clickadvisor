---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"How
topic: how-wix-built-ai-driven-incident-response-at-scale-with-clickhouse-and-wild-moose-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 3
total_chunks_in_doc: 6
---

investigate, not as a black box - It must integrate into existing workflows (Slack, Grafana, logs) - It needs to automate tribal knowledge without replacing human judgment - And it must scale without disrupting human access to data

Together, these requirements made Wild Moose the right choice \- AI built to work the way engineers do, at production scale.

[Wild Moose](https://wildmoose.ai) is an agentic AI SRE platform designed to codify how experienced engineers debug incidents. Instead of static rules or generic summaries, Wild Moose ingests institutional knowledge and automatically executes investigation workflows. It runs incident analysis the same way engineers do, only faster and in parallel.

“Wild Moose had the most mature approach for automating tribal knowledge. The responsiveness in tuning and adapting the product to our unique needs made it clear this was the right partnership,” Aviva Peisach, head of backend engineering at Wix shares.

When an alert fires, Wild Moose agents query logs, correlate signals across services, examine recent deployments, and compare against historical patterns. Enriched findings are delivered directly to Slack in under a minute, giving engineers high\-confidence starting points instead of raw alerts or noisy summaries.

"With Wild Moose, we’re able to spot the root cause \- whether it’s a recent GA, traffic switch, new experiment, or something environmental. Wild Moose helps pinpoint the actual root cause service causing the problem in a very complex environment with billions of requests coming in through a very long chain of calls between services,” says Peisach.

## How ClickHouse and Wild Moose Work Together \#

At Wix, ClickHouse and Wild Moose together formed a system capable of supporting AI\-driven incident response under real production constraints.

### 1\. AI\-driven execution operationalizes incident response \#

By shifting incident investigations from human\-driven or rule\-based workflows to continuously running AI agents, Wild Moose transforms ClickHouse into a central hotspot for reliability logic at Wix. Unlike human\-driven or rule\-based systems, Wild Moose systematically leverages ClickHouse’s concurrency model by issuing many parallel queries per alert, fully exercising the database’s real\-time analytics capabilities. Wix teams can now compose, test, and iterate on SQL queries directly inside Wild Moose agents, where those queries are executed automatically during incidents.

### 2\. Query performance enables parallel investigations \#
