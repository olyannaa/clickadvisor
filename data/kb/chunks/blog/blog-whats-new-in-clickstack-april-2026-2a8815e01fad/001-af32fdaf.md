---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"What's
topic: what-s-new-in-clickstack-april-2026-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 1
total_chunks_in_doc: 11
---

# What's new in ClickStack \- April 2026 \| ClickHouse

\[{"@context":"https://schema.org","@type":"BlogPosting","headline":"What's new in ClickStack \- April 2026","description":"ClickStack’s April release ","publisher":{"@type":"Organization","@id":"https://clickhouse.com/\#organization","name":"ClickHouse","url":"https://clickhouse.com/","logo":{"@type":"ImageObject","url":"https://clickhouse.com/\_next/static/immutable/media/icon1\.3b4swr1c2xvk2\.png"}},"datePublished":"2026\-05\-19T15:11:26\.759Z","dateModified":"2026\-05\-19T15:11:26\.681Z","image":"/uploads/clickstack\_apr2026\_image1\_62fc5a7a64\.png","author":{"@context":"https://schema.org","@type":"Person","name":"The ClickStack Team","url":"https://clickhouse.com/authors/the\-clickstack\-team","@id":"https://clickhouse.com/authors/the\-clickstack\-team\#person","image":"/uploads/neutral\_avatar\_white\_add9f20d0f.png"}}]\-\>Scroll to top\<\-Back- [Blog](/blog)
- /
- [Engineering](/blog?category=engineering)

Copy pageCopied!More actions- ![View as Markdown](/_next/static/immutable/media/icon-markdown.2-p3ljls89_ww.svg)**View as Markdown** Open this page in Markdown
- ![Open in ChatGPT](/_next/static/immutable/media/icon-chatgpt.0aw932qxrira1.svg)**Open in ChatGPT** Ask questions about this page
- ![Open in Claude](/_next/static/immutable/media/icon-claude.42qslf9ajhpwk.svg)**Open in Claude** Ask questions about this page
- ![Open in v0](/_next/static/immutable/media/icon-v0.0mczhus58alob.svg)**Open in v0** Ask questions about this page
# What's new in ClickStack \- April 2026

![neutral avatar white](/_next/image?url=%2Fuploads%2Fneutral_avatar_white_add9f20d0f.png&w=96&q=75)[The ClickStack Team](/authors/the-clickstack-team)May 19, 2026 · 17 minutes readWelcome to the April edition of What's New in ClickStack.

April was a release focused on tightening the core experience across querying, alerting, and dashboards.

SQL\-powered alerts landed this month, rounding out the SQL\-native observability workflow we [started building last month](https://clickhouse.com/blog/whats-new-in-clickstack-march-2026#sql-charts-with-grafana-style-macros). You can now move from writing queries and building dashboards directly into alerting, without switching query languages or maintaining separate rule pipelines.

Under the hood, we also redesigned the default logs schema around ClickHouse's text index. Combined with a follow\-up optimization for map attribute filtering, this delivers up to Nx faster performance in our benchmarks for common search and filtering workloads.

Autocomplete also got a major overhaul. Metadata discovery now runs through materialized\-view rollups behind the scenes, making suggestions feel substantially faster and more responsive, especially on larger datasets.

Heatmaps are now a first\-class chart type available anywhere in dashboards, instead of being limited to Event Deltas. This makes it much easier to visualize latency distributions, density, and outliers directly alongside the rest of your operational views.

Alongside the larger changes, April also included a long list of quality\-of\-life improvements across alerting, table layouts, pie charts, and per\-series number formatting.

## Open House \#

If you're attending [Open House](https://clickhouse.com/openhouse/san-francisco), we'll also have a dedicated observability track this year with talks from several ClickStack developers and contributors, alongside customer sessions from teams covering how they're running observability workloads on ClickHouse in production.

If you can't make it live, all sessions will be recorded and published afterward.

## Contributing \#

As always, thank you to our open source contributors and users whose feedback continues to shape ClickStack.
