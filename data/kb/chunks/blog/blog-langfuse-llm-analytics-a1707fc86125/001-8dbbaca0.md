---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"How
topic: how-langfuse-is-scaling-llm-observability-for-the-agentic-era-with-clickhouse-cloud-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 1
total_chunks_in_doc: 7
---

# How Langfuse is scaling LLM observability for the agentic era with ClickHouse Cloud \| ClickHouse

\[{"@context":"https://schema.org","@type":"BlogPosting","headline":"How Langfuse is scaling LLM observability for the agentic era with ClickHouse Cloud","description":"“We’re building observability for engineering teams working on the most complex and advanced agentic systems. ClickHouse has served us really, really well.” Max Deichmann, Co\-Founder and CTO","publisher":{"@type":"Organization","@id":"https://clickhouse.com/\#organization","name":"ClickHouse","url":"https://clickhouse.com/","logo":{"@type":"ImageObject","url":"https://clickhouse.com/\_next/static/immutable/media/icon1\.3b4swr1c2xvk2\.png"}},"datePublished":"2026\-02\-02T15:52:21\.931Z","dateModified":"2026\-03\-03T12:31:20\.287Z","image":"/uploads/Langfuse\_Issue\_1225\_daec4946bc.png","author":{"@context":"https://schema.org","@type":"Person","name":"ClickHouse","url":"https://clickhouse.com/authors/clickhouse","@id":"https://clickhouse.com/authors/clickhouse\#person","image":"/uploads/neutral\_avatar\_400804ae96\_5c370e757b.png"}}]\-\>Scroll to top\<\-Back- [Blog](/blog)
- /
- [User stories](/blog?category=user-stories)

Copy pageCopied!More actions- ![View as Markdown](/_next/static/immutable/media/icon-markdown.2-p3ljls89_ww.svg)**View as Markdown** Open this page in Markdown
- ![Open in ChatGPT](/_next/static/immutable/media/icon-chatgpt.0aw932qxrira1.svg)**Open in ChatGPT** Ask questions about this page
- ![Open in Claude](/_next/static/immutable/media/icon-claude.42qslf9ajhpwk.svg)**Open in Claude** Ask questions about this page
- ![Open in v0](/_next/static/immutable/media/icon-v0.0mczhus58alob.svg)**Open in v0** Ask questions about this page
# How Langfuse is scaling LLM observability for the agentic era with ClickHouse Cloud

![neutral avatar 400804ae96](/_next/image?url=%2Fuploads%2Fneutral_avatar_400804ae96_5c370e757b.png&w=96&q=75)[ClickHouse](/authors/clickhouse)Feb 3, 2026 · 11 minutes read## Summary

div.w\-full \+ p, 
pre \+ p,
span.relative \+ p {
 text\-align: center;
 font\-style: italic;
}

Langfuse uses ClickHouse Cloud to power real\-time observability and analytics for complex, agentic LLM applications at scale. Migrating from Postgres to ClickHouse Cloud cut query latency from minutes to near real\-time while supporting rapidly growing ingestion volumes. An upcoming shift to immutable, wide\-table modeling reduces memory usage by 3x and results in 20x faster analytical queries.

When [Langfuse](https://langfuse.com/) first shared its [journey from Postgres to ClickHouse](https://clickhouse.com/blog/langfuse-and-clickhouse-a-new-data-stack-for-modern-llm-applications) in March 2025, the challenge was clear. Their open\-source LLM engineering platform had outgrown a simple, developer\-friendly architecture, and the team needed a new data foundation to keep pace with rapidly scaling usage. ClickHouse became that foundation, allowing Langfuse to ingest and analyze orders of magnitude more data without sacrificing performance or flexibility.

By October, at our [Open House roadshow in Amsterdam](https://clickhouse.com/openhouse/amsterdam), the focus had naturally shifted. [ClickHouse Cloud](https://clickhouse.com/cloud) was running in production, and the questions were no longer about database choice. They were about how the shape of LLM applications themselves is changing, and what starts to break when systems that once handled millions of records are suddenly dealing with billions every month. As teams move from relatively simple RAG workflows to complex, agentic systems, observability must evolve along with them. The bottlenecks that matter most are no longer the obvious ones.
