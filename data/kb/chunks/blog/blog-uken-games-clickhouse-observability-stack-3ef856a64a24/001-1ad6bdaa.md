---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"How
topic: how-uken-games-reduces-observability-costs-by-87-with-clickhouse-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 1
total_chunks_in_doc: 6
---

# How Uken Games reduces observability costs by 87% with ClickHouse \| ClickHouse

\[{"@context":"https://schema.org","@type":"BlogPosting","headline":"How Uken Games reduces observability costs by 87% with ClickHouse","description":"Uken Games replaced Datadog with an open\-source observability stack built on ClickHouse, cutting costs by 87% while storing every trace on a single node.","publisher":{"@type":"Organization","@id":"https://clickhouse.com/\#organization","name":"ClickHouse","url":"https://clickhouse.com/","logo":{"@type":"ImageObject","url":"https://clickhouse.com/\_next/static/immutable/media/icon1\.3b4swr1c2xvk2\.png"}},"datePublished":"2026\-09\-01T15:28:24\.755Z","dateModified":"2026\-09\-01T15:28:24\.662Z","image":"/uploads/Uken\_Games\_Customer\_Story\_Cover\_61fbc16b51\.jpg","author":{"@context":"https://schema.org","@type":"Person","name":"ClickHouse","url":"https://clickhouse.com/authors/clickhouse","@id":"https://clickhouse.com/authors/clickhouse\#person","image":"/uploads/neutral\_avatar\_400804ae96\_5c370e757b.png"}}]\-\>Scroll to top\<\-Back- [Blog](/blog)
- /
- [User stories](/blog?category=user-stories)

Copy pageCopied!More actions- ![View as Markdown](/_next/static/immutable/media/icon-markdown.2-p3ljls89_ww.svg)**View as Markdown** Open this page in Markdown
- ![Open in ChatGPT](/_next/static/immutable/media/icon-chatgpt.0aw932qxrira1.svg)**Open in ChatGPT** Ask questions about this page
- ![Open in Claude](/_next/static/immutable/media/icon-claude.42qslf9ajhpwk.svg)**Open in Claude** Ask questions about this page
- ![Open in v0](/_next/static/immutable/media/icon-v0.0mczhus58alob.svg)**Open in v0** Ask questions about this page
# How Uken Games reduces observability costs by 87% with ClickHouse

![neutral avatar 400804ae96](/_next/image?url=%2Fuploads%2Fneutral_avatar_400804ae96_5c370e757b.png&w=96&q=75)[ClickHouse](/authors/clickhouse)Sep 1, 2026 · 9 minutes read## Summary

- Uken Games uses ClickHouse as the trace store for its observability platform, monitoring the backend behind its mobile games for millions of players.
- They replaced Datadog with an open\-source, ClickHouse\-based stack, reducing observability costs by 87%.
- A single ClickHouse node holds all of Uken’s traces in about 170 GB, fed by OpenTelemetry collectors alongside SigNoz, Prometheus, and Grafana.
When you’re building games for millions of players and partnering with the world’s biggest brands, one question tops all others: how do you know if players are having fun?

[Uken Games](https://uken.com/) is an independent game studio based in Toronto. Founded in 2009, it has partnered with the likes of Sony Pictures and Apple, built a mobile game embedded in the Tim Hortons app, and sold a game for $100 million to game developer Jam City.

The gaming studio’s success rises and falls on its ability not only to keep players engaged, but also to observe and understand their behavior. Otherwise, players will churn and go to the competition. At a [June 2026 ClickHouse meetup in Toronto](https://clickhouse.com/videos/meetuptorjun0201), Alexei Zenin, who at the time was a Uken software developer, spoke about how they approach answering this question and deciding what to capture.

Alexei divides observability into two layers. On top are the product analytics that reveal whether a game is fun: daily active users, levels completed, in\-app purchases, session length, and retention. Beneath that is the foundation he calls tech observability: the CPU, RAM, latency, and error signals that confirm the machinery is working at all.
