---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Postgres
topic: postgres-cdc-in-clickhouse-a-year-in-review-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 1
total_chunks_in_doc: 11
---

# Postgres CDC in ClickHouse, A year in review \| ClickHouse

\[{"@context":"https://schema.org","@type":"BlogPosting","headline":"Postgres CDC in ClickHouse, A year in review","description":"A look back at the evolution of the Postgres CDC connector in ClickHouse Cloud over its first year, following the 2024 PeerDB acquisition. ","publisher":{"@type":"Organization","@id":"https://clickhouse.com/\#organization","name":"ClickHouse","url":"https://clickhouse.com/","logo":{"@type":"ImageObject","url":"https://clickhouse.com/\_next/static/immutable/media/icon1\.3b4swr1c2xvk2\.png"}},"datePublished":"2025\-12\-03T12:06:02\.081Z","dateModified":"2026\-03\-03T12:38:58\.300Z","image":"/uploads/Postgres\_CDC\_Click\_House\_Review\_d759b27c8b.jpg","author":{"@context":"https://schema.org","@type":"Person","name":"Sai Srirampur","url":"https://clickhouse.com/authors/sai\-srirampur","@id":"https://clickhouse.com/authors/sai\-srirampur\#person","image":"/uploads/display\_pic\_copy\_5b0aedef94\.jpeg"}}]\-\>Scroll to top\<\-Back- [Blog](/blog)
- /
- [Product](/blog?category=product)

Copy pageCopied!More actions- ![View as Markdown](/_next/static/immutable/media/icon-markdown.2-p3ljls89_ww.svg)**View as Markdown** Open this page in Markdown
- ![Open in ChatGPT](/_next/static/immutable/media/icon-chatgpt.0aw932qxrira1.svg)**Open in ChatGPT** Ask questions about this page
- ![Open in Claude](/_next/static/immutable/media/icon-claude.42qslf9ajhpwk.svg)**Open in Claude** Ask questions about this page
- ![Open in v0](/_next/static/immutable/media/icon-v0.0mczhus58alob.svg)**Open in v0** Ask questions about this page
# Postgres CDC in ClickHouse, A year in review

![Sai Srirampur](/_next/image?url=%2Fuploads%2Fdisplay_pic_copy_5b0aedef94.jpeg&w=96&q=75)[Sai Srirampur](/authors/sai-srirampur)Dec 3, 2025 · 18 minutes readIt’s been about a year since we launched [the private preview](https://clickhouse.com/blog/postgres-cdc-connector-clickpipes-private-preview) of the Postgres CDC connector in ClickHouse Cloud as part of ClickPipes, built on the integration of PeerDB, which we [acquired](https://clickhouse.com/blog/clickhouse-acquires-peerdb-to-boost-real-time-analytics-with-postgres-cdc-integration) in 2024\. Since then, it has gone through several iterations, progressed through [public beta](https://clickhouse.com/blog/postgres-cdc-connector-clickpipes-public-beta), and reached [GA](https://clickhouse.com/blog/postgres-cdc-connector-clickpipes-ga) in May. I want to reflect on that journey, the learnings and experiences from integrating a product post\-acquisition, how customer adoption shaped the connector, the features I’m most excited about, the gaps we’re tackling next, and the key lessons along the way. So let’s get started.

## The Goal \#

The primary goal of this connector was to make it easy for customers to integrate two open\-source database technologies, each purpose\-built for a specific use case, Postgres and ClickHouse. The idea was simple: **give customers a straightforward way to sync transactional data from Postgres to ClickHouse** and seamlessly offload analytics to ClickHouse.

## The Roots \- PeerDB acquisition \#

Keeping the above goal in mind, ClickHouse acquired [PeerDB](https://github.com/PeerDB-io/peerdb), a state\-of\-the\-art free and open product built specifically for Postgres CDC, in July 2024\. Within just four months, PeerDB was fully integrated into ClickHouse Cloud and became the engine powering the Postgres CDC connector in ClickPipes.
