---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"What
topic: what-is-wal-backpressure-and-why-does-clickhouse-managed-postgres-need-it-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 4
total_chunks_in_doc: 5
---

holds exactly the drain path, sorted there by process title, including the `archive_command` children the archiver spawned. The 48 client backends sit in the throttled group, and the literal `io.max` shows the 20% cap applies to writes only:

```
1== immune ==
24679  /usr/lib/postgresql/16/bin/postgres -D /dat/16/data
34680  postgres: 16/main: checkpointer
44681  postgres: 16/main: background writer
54683  postgres: 16/main: walwriter
64685  postgres: 16/main: archiver archiving 00000001000000000000009E
78354  pv -q -L 4m pg_wal/00000001000000000000009E
8
9== throttled ==
104684  postgres: 16/main: autovacuum launcher
114973  postgres: 16/main: postgres bench [local] COMMIT
124974  postgres: 16/main: postgres bench [local] COMMIT
13      ... 46 more client backends ...
14
15$ cat throttled/io.max
16259:1 rbps=max wbps=104857600 riops=max wiops=max
```
Copy commandOne caveat in this run, this workload's bytes are almost entirely WAL, and commits ride through the immune WAL writer, so the caps cut throughput much harder than they cut WAL production, which fell only about 10%. The throttle buys time against the disk; how much depends on how data\-heavy the writes are.

## The takeaway \#

A few minutes of slower workload buys an instance that never writes itself to death. The tiers engage exactly at their thresholds, the drain path runs at full speed through the whole incident, and the cap releases itself the moment the backlog clears. Every ClickHouse Managed Postgres server ships with this by default.

### Try Postgres managed by ClickHouse

ClickHouse \+ Postgres has become the unified data stack for applications that scale. With Managed Postgres now available in ClickHouse Cloud, this stack is a day\-1 decision.

[Sign up](https://clickhouse.com/cloud/postgres?loc=blog-cta-1473-try-postgres-managed-by-clickhouse-sign-up&utm_blogctaid=1473)### Get started today

Interested in seeing how ClickHouse works on your data? Get started with ClickHouse Cloud in minutes and receive $300 in free credits.

[Sign up](https://console.clickhouse.cloud/signUp?loc=blog-global-cta&utm_blogctaid=0)

---

Share this post

- Copy URL
- [![Y Combinator icon](/_next/static/immutable/media/ycombinator.37q2g-no9bowl.svg)](https://news.ycombinator.com/submitlink?u= "Share on Y Combinator")
- [![X icon](/_next/static/immutable/media/x.3nm91lx52ia7n.svg)](https://x.com/intent/tweet?text= "Share on X")
- [![Bluesky icon](/_next/static/immutable/media/bluesky.292c8t8kns7n1.svg)](https://bsky.app/intent/compose?text= "Share on Bluesky")
- [![Facebook icon](/_next/static/immutable/media/facebook.32ysyflv7kktz.svg)](https://www.facebook.com/sharer/sharer.php?u= "Share on Facebook")
- [![LinkedIn icon](/_next/static/immutable/media/linkedin.37911rnwi-sdg.svg)](https://www.linkedin.com/sharing/share-offsite/?url= "Share on LinkedIn")
### Subscribe to our newsletter

Stay informed on feature releases, product roadmap, support, and cloud offerings!

## Recent posts

[View all Blogs](/blog)![img 6403](/_next/image?url=%2Fuploads%2FIMG_6403_61a671fbea.png&w=750&q=75)Engineering### [Hints and hazards: pg\_plan\_advice in PG19](/blog/pg-plan-advice-postgresql-19)

Colton Shepard · Nov 25, 2026![how well is clickhouse tested thumbnail](/_next/image?url=%2Fuploads%2Fhow_well_is_clickhouse_tested_thumbnail_2be6121c7f.jpg&w=750&q=75)Engineering### [How well is ClickHouse tested? A detailed view of increasing our own coverage](/blog/how-well-is-clickhouse-tested)
