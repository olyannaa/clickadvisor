---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Can
topic: can-your-postgres-survive-a-bad-query-clickhouse
ch_version_introduced: '8.2'
last_updated: '2026-11-30'
chunk_index: 1
total_chunks_in_doc: 11
---

# Can your Postgres survive a bad query? \| ClickHouse

\[{"@context":"https://schema.org","@type":"BlogPosting","headline":"Can your Postgres survive a bad query?","description":"How do Postgres providers handle a query that exhausts memory? A recursive query benchmark compares query failures and cluster survival across ClickHouse Managed Postgres, Cloud SQL, PlanetScale, and Amazon RDS.","publisher":{"@type":"Organization","@id":"https://clickhouse.com/\#organization","name":"ClickHouse","url":"https://clickhouse.com/","logo":{"@type":"ImageObject","url":"https://clickhouse.com/\_next/static/immutable/media/icon1\.3b4swr1c2xvk2\.png"}},"datePublished":"2026\-09\-28T15:37:06\.430Z","dateModified":"2026\-09\-28T15:37:05\.830Z","image":"/uploads/postgres\_bad\_query\_sep2026\_banner\_0474ac0e73\.png","author":{"@context":"https://schema.org","@type":"Person","name":"Kevin Biju Kizhake Kanichery","url":"https://clickhouse.com/authors/kevin\-biju\-kizhake\-kanichery","@id":"https://clickhouse.com/authors/kevin\-biju\-kizhake\-kanichery\#person","image":"/uploads/Image\_512x512\_4\_929da07148\.jpeg"}}]\-\>Scroll to top\<\-Back- [Blog](/blog)
- /
- [Engineering](/blog?category=engineering)

Copy pageCopied!More actions- ![View as Markdown](/_next/static/immutable/media/icon-markdown.2-p3ljls89_ww.svg)**View as Markdown** Open this page in Markdown
- ![Open in ChatGPT](/_next/static/immutable/media/icon-chatgpt.0aw932qxrira1.svg)**Open in ChatGPT** Ask questions about this page
- ![Open in Claude](/_next/static/immutable/media/icon-claude.42qslf9ajhpwk.svg)**Open in Claude** Ask questions about this page
- ![Open in v0](/_next/static/immutable/media/icon-v0.0mczhus58alob.svg)**Open in v0** Ask questions about this page
# Can your Postgres survive a bad query?

![kevin biju kizhake kanichery](/_next/image?url=%2Fuploads%2FImage_512x512_4_929da07148.jpeg&w=96&q=75)[Kevin Biju Kizhake Kanichery](/authors/kevin-biju-kizhake-kanichery)Sep 28, 2026 · 16 minutes readWith no shortage of Postgres providers in 2026, one may be confused where to deploy the database powering their next app. One could of course look at dimensions like performance (we do [*pretty well*](https://clickhouse.com/blog/postgresbench) there), pricing, and extension support. A dimension not as prevalent in the zeitgeist is *reliability*.

Database reliability has many facets. Postgres itself is stubbornly reliable. Hardware reliability is an interesting concern, but hyperscalers either offer or host every Postgres option we’re examining today. So on that front, every option here performs about as reliably as hardware can.

To me, a product is reliable when it holds up under workloads it shouldn't have to. While we stress test to shake out bugs in our Postgres offering, customers sometimes punish their database by accident because Postgres memory tuning isn't a solved problem, and the growing share of Postgres databases now provisioned and driven entirely by agents means the "by accident" route will only get busier.

## The quicksand of memory management and query tuning \#

Postgres unfortunately does not have a setting that says "a query can only use X MB of RAM at most please". What it has is `work_mem` (default `4MB`), a ceiling that applies per “operation”, not per query. Every query node in a plan that needs memory gets its own `work_mem` budget, and a plan can have several such nodes at once. Hash\-based nodes get an additional budget multiplier on top from `hash_mem_multiplier`. The Postgres docs clearly state that actual memory use "could be many times the value of `work_mem`."
