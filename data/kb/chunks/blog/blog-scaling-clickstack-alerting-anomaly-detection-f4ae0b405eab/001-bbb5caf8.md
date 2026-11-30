---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Scaling
topic: scaling-clickstack-alerting-with-built-in-anomaly-detection-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 1
total_chunks_in_doc: 8
---

# Scaling ClickStack alerting with built\-in anomaly detection \| ClickHouse

\[{"@context":"https://schema.org","@type":"BlogPosting","headline":"Scaling ClickStack alerting with built\-in anomaly detection","description":"Managed ClickStack now flags unusual values on the charts you already use with built\-in z\-score anomaly detection, and a faster, sharded scheduler lets teams bring tens of thousands of alerts over from tools like Grafana.","publisher":{"@type":"Organization","@id":"https://clickhouse.com/\#organization","name":"ClickHouse","url":"https://clickhouse.com/","logo":{"@type":"ImageObject","url":"https://clickhouse.com/\_next/static/immutable/media/icon1\.3b4swr1c2xvk2\.png"}},"datePublished":"2026\-10\-16T19:03:03\.462Z","dateModified":"2026\-10\-16T19:03:02\.676Z","image":"/uploads/clickstack\_oct2026\_banner\_a2f2ac2cb1\.png","author":{"@context":"https://schema.org","@type":"Person","name":"Mike Shi","url":"https://clickhouse.com/authors/mike\-shi","@id":"https://clickhouse.com/authors/mike\-shi\#person","image":"/uploads/mike\_shi\_5b7145e7d7\.jpg"}}]\-\>Scroll to top\<\-Back- [Blog](/blog)
- /
- [Product](/blog?category=product)

Copy pageCopied!More actions- ![View as Markdown](/_next/static/immutable/media/icon-markdown.2-p3ljls89_ww.svg)**View as Markdown** Open this page in Markdown
- ![Open in ChatGPT](/_next/static/immutable/media/icon-chatgpt.0aw932qxrira1.svg)**Open in ChatGPT** Ask questions about this page
- ![Open in Claude](/_next/static/immutable/media/icon-claude.42qslf9ajhpwk.svg)**Open in Claude** Ask questions about this page
- ![Open in v0](/_next/static/immutable/media/icon-v0.0mczhus58alob.svg)**Open in v0** Ask questions about this page
# Scaling ClickStack alerting with built\-in anomaly detection

![mike shi](/_next/image?url=%2Fuploads%2Fmike_shi_5b7145e7d7.jpg&w=96&q=75)[Mike Shi](/authors/mike-shi)Oct 15, 2026 · 13 minutes read## TL;DR

Managed ClickStack now supports statistical anomaly detection on query\-builder charts, scales alerting to support even larger workloads, and provides better tools to visualize and manage alerts. These improvements help teams move more of their alerting workloads from tools such as Grafana into ClickStack.

## Introduction \#

In May, we introduced [SQL charting and alerting](https://clickhouse.com/blog/clickstack-sql-charting-and-alerting) in response to customers who needed more complex alert conditions. Users could express these in arbitrary ClickHouse SQL, including checks for spikes in errors relative to a rolling baseline. That flexibility also meant writing and maintaining the SQL to calculate baselines and decide when alerts should fire.

Many of these requirements came down to detecting unusual values compared with recent history. Users wanted to apply those checks to existing query\-builder visualizations, so we've added built\-in anomaly detection to Managed ClickStack using z\-scores. Users can adjust the sensitivity and preview when alerts would have fired over a selected historical range, such as the last two hours or the previous day. Each z\-score compares a value with data from a preceding window of up to 24 hours. We've paid particular attention to avoiding false positives from small fluctuations in otherwise stable metrics.

Teams adopting Managed ClickStack, including those migrating from Grafana, also brought tens of thousands of existing alerts. We’ve improved the scheduler and introduced sharding to distribute evaluation across multiple workers to handle alerting workloads at scale.
