---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"SQL
topic: sql-dynamic-column-selection-with-clickhouse-clickhouse
ch_version_introduced: '120.3'
last_updated: '2026-11-30'
chunk_index: 4
total_chunks_in_doc: 4
---

6round(avg(tolls_amount), 2): 0.52 7round(multiply(avg(total_amount), 2), 2): 54.04 8round(avg(airport_fee), 2): 0.1 ``` Copy command We can see that those two columns have both been replaced and the other columns are as they were in the previous query. Excluding columns

We can also choose to exclude a field by using the EXCEPT clause. For example, to remove the tolls\_amount column, we would write the following query:

```
1FROM trips 
2SELECT 
3  COLUMNS('.*_amount|fee|tax') EXCEPT(tolls_amount)
4  REPLACE(
5    total_amount*2 AS total_amount,
6    mta_tax/1.1 AS mta_tax
7  ) 
8  APPLY(avg)
9  APPLY(col -> round(col, 2))
10FORMAT Vertical;
```
Copy command

```
1Row 1:
2──────
3round(avg(fare_amount), 2):               18.37
4round(divide(avg(mta_tax), 1.1), 2):      0.44
5round(avg(tip_amount), 2):                3.37
6round(multiply(avg(total_amount), 2), 2): 54.04
7round(avg(airport_fee), 2):               0.1
```
Copy command
`tolls_amount` has now been removed and the other columns remain.

## In Conclusion \#

Hopefully you’ve seen that even with a dataset that didn’t have that many columns, ClickHouse’s dynamic column selection functionality saves us a bunch of typing in our SQL queries.

Give these clauses a try on your own data and let us know how you get on!

### Get started today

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

Alexey Bakharev and James Cunningham · Nov 25, 2026![clickhouse security nov2026 banner](/_next/image?url=%2Fuploads%2Fclickhouse_security_nov2026_banner_b561b84619.jpg&w=750&q=75)Product### [What is ClickHouse Security? A technical overview of the agentic SIEM built on ClickHouse](/blog/clickhouse-security-agentic-siem-overview)

Kira Furuichi · Nov 24, 2026![durable and auditable workflows with dbos and clickhouse](/_next/image?url=%2Fuploads%2FDurable_and_Auditable_Workflows_with_DBOS_and_Click_House_45d820bd7b.png&w=750&q=75)Engineering### [Durable and auditable workflows with DBOS and ClickHouse Managed Postgres](/blog/dbos-clickhouse-managed-postgres-durable-workflows)

Qian Li · Nov 24, 2026[View all Blogs](/blog)## Follow us

[![X](/_next/static/immutable/media/x.3nm91lx52ia7n.svg)](https://x.com/ClickhouseDB "X")[![Bluesky](/_next/static/immutable/media/bluesky.292c8t8kns7n1.svg)](https://bsky.app/profile/clickhouse.com "Bluesky")[![Slack](/_next/static/immutable/media/slack.2_pspehyws_jz.svg)](/slack "Slack")[![Github](/_next/static/immutable/media/github.3ofxqpa2uzt_a.svg)](https://github.com/ClickHouse/ClickHouse "Github")[![Telegram](/_next/static/immutable/media/telegram.0054ol1lpoidb.svg)](https://telegram.me/clickhouse_en "Telegram")[![Meetup](/_next/static/immutable/media/meetup.2tf1x11zaaepo.svg)](https://www.meetup.com/pro/clickhouse "Meetup")[![RSS](/_next/static/immutable/media/rss.1pu3aqlsglh-q.svg)](/rss.xml "RSS")
