---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Postgres
topic: postgres-week-in-the-netherlands-pgday-lowlands-percona-live-2026-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 1
total_chunks_in_doc: 6
---

# Postgres week in the Netherlands: PGDay Lowlands \& Percona Live 2026 \| ClickHouse

\[{"@context":"https://schema.org","@type":"BlogPosting","headline":"Postgres week in the Netherlands: PGDay Lowlands \& Percona Live 2026","description":"Notes from three days in the Netherlands, featuring a lightning talk on pg\_clickhouse and pg\_stat\_ch at PGDay Lowlands and a session on PostgreSQL 19 monitoring at Percona Live Amsterdam.","publisher":{"@type":"Organization","@id":"https://clickhouse.com/\#organization","name":"ClickHouse","url":"https://clickhouse.com/","logo":{"@type":"ImageObject","url":"https://clickhouse.com/\_next/static/immutable/media/icon1\.3b4swr1c2xvk2\.png"}},"datePublished":"2026\-09\-18T09:44:41\.366Z","dateModified":"2026\-09\-18T09:44:41\.269Z","image":"/uploads/gulcin\_2\_16189e477c.png","author":{"@context":"https://schema.org","@type":"Person","name":"Gülçin Yıldırım Jelínek","url":"https://clickhouse.com/authors/gulcin\-yildirim","@id":"https://clickhouse.com/authors/gulcin\-yildirim\#person","image":"/uploads/Image\_512x512\_8\_55beb746f6\.png"}}]\-\>Scroll to top\<\-Back- [Blog](/blog)
- /
- [Community](/blog?category=community)

Copy pageCopied!More actions- ![View as Markdown](/_next/static/immutable/media/icon-markdown.2-p3ljls89_ww.svg)**View as Markdown** Open this page in Markdown
- ![Open in ChatGPT](/_next/static/immutable/media/icon-chatgpt.0aw932qxrira1.svg)**Open in ChatGPT** Ask questions about this page
- ![Open in Claude](/_next/static/immutable/media/icon-claude.42qslf9ajhpwk.svg)**Open in Claude** Ask questions about this page
- ![Open in v0](/_next/static/immutable/media/icon-v0.0mczhus58alob.svg)**Open in v0** Ask questions about this page
# Postgres week in the Netherlands: PGDay Lowlands \& Percona Live 2026

![image 512x512 8](/_next/image?url=%2Fuploads%2FImage_512x512_8_55beb746f6.png&w=96&q=75)[Gülçin Yıldırım Jelínek](/authors/gulcin-yildirim)Sep 18, 2026 · 10 minutes readLast week, I spent three days in the Netherlands and gave two talks at two conferences: a lightning talk at [PGDay Lowlands](https://2026.pgday.nl/) in Utrecht on Thursday, September 10, and a session at [Percona Live](https://perconalive.com/2026-amsterdam/) in Amsterdam on Friday, September 11\. In this blog post, I’m going to share my notes from both.

As often happens with conferences (or any big events, really), there was a minor hurdle to overcome before we could get there. On Wednesday, September 9, just one day before PGDay Lowlands, a nationwide 24\-hour public transport strike stopped trains, buses, trams and metros across the whole country. Not the ideal warm\-up for a conference that draws people from all over the world, but by Thursday morning everything was moving again and the day went ahead as planned. Yay!

## PGDay Lowlands, Utrecht \#

PGDay Lowlands is a one\-day Dutch PostgreSQL conference (although all the talks are in English), organized by [PostgreSQL Europe](https://2026.pgday.nl/organisation/). This was its third edition, and the event moves around: last year, it was held at Blijdorp Zoo in Rotterdam; this year, it took place at TivoliVredenburg, a music venue in the center of Utrecht, with the main track in a hall called Cloud Nine.

Last year I gave a full 45\-minute talk, my now famous [Anatomy of Table\-Level Locks in PostgreSQL](https://www.postgresql.eu/events/pgdaynl2025/schedule/session/6730-anatomy-of-table-level-locks-in-postgresql/) (the recording is on [YouTube](https://youtu.be/2Zsjn47a7b8)). This year, I went for the other end of the spectrum: a five\-minute lightning talk. It’s the format I struggle with the most, but I tried anyway.
