---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Agentic
topic: agentic-coding-at-clickhouse-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 2
total_chunks_in_doc: 24
---

and is not possible. AI will not replace all the jobs. It will replace some of them. Maybe it will replace your job, though if you are reading this article, it is [less likely](https://en.wikipedia.org/wiki/Bayesian_inference). ## Why now? \#

Claude Code appeared in February 2025\. When I tested it a year ago, it had limited use. It could successfully generate small JavaScript applications, especially those written many times before, and it can write one\-off Python and shell scripts. It helped me with various boilerplate tasks in small repositories, e.g., [ClickBench](https://github.com/ClickHouse/ClickBench/pull/596). But when I tried it on our main [C\+\+ code base](https://github.com/ClickHouse/ClickHouse) it got lost and produced undesirable code.

Anyway, there are many such boilerplate tasks, and even one year ago, the agents were useful \- we needed them in the company. So we signed contracts with Anthropic, Windsurf, and Cursor (it took some time to resolve all legal and security questions, and many questions required reconciliation inside the company).

We started using it, not only for boilerplate, but for vibe\-coding internal tools, such as performance tests and release status dashboards. We also introduced our own agents: [DWAINE](https://clickhouse.com/blog/agenthouse-demo-clickhouse-llm-mcp), **CAISER**, and **TRAISA** (the names are weird, because they were AI\-generated), plus an agent in the SQL console and AI SRE, and it was so difficult to stop that we [acquired Librechat](https://clickhouse.com/blog/librechat-open-source-agentic-data-stack) and [Langfuse](https://clickhouse.com/blog/langfuse-and-clickhouse-a-new-data-stack-for-modern-llm-applications) for AI observability.

Claude Sonnet 4\.5 (Sept 2025\) was a big step in quality \- as an example, the [Team Productivity Dashboard](https://velocity.clickhouse.com/) was built in a session with 112 prompts, which I also recorded, so you can [navigate through all the steps](https://velocity.clickhouse.com/history/).

Even then, it was doubtful for the main ClickHouse C\+\+ code base. In October 2025, at the all\-company offsite, we were discussing mostly [sporadic usage examples](https://github.com/ClickHouse/ClickHouse/pull/80857#issuecomment-3508492999) of agents for very limited tasks, and half of the team didn't use coding agents ever before. So the question \- are coding agents good for the backend C\+\+ development?

## It's easy to be skeptical \#

There is a common story \- if you tried an agent half a year ago on your precious code base, it didn't solve the task and produced bad code, and you went disappointed... Similarly, if you open an agent and type "prove the Riemann hypothesis", you might be disappointed \- AI is not that good (yet).
