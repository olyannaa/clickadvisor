---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"ClickHouse
topic: clickhouse-forecasting-and-anomaly-detection-with-time-series-foundation-models-clickhouse
ch_version_introduced: '3.0'
last_updated: '2026-11-30'
chunk_index: 10
total_chunks_in_doc: 10
---

request timeouts need to be bounded. The SQL examples use historical data and do not establish streaming latency or production throughput. Interval coverage and scoring thresholds also need to be checked for the intended use. ## Conclusion \#

We connected ClickHouse to a time\-series foundation model and used SQL to forecast demand, detect anomalies, and supply known\-future events that help explain expected changes. ClickHouse prepares and orders the data, while the model supplies forecasts without per\-series training. Predictions return as ordinary query results, ready for joins, filtering, and further time\-series analysis in the database.

The same SQL\-to\-model approach could connect ClickHouse to tabular foundation models for predictions on structured rows. In a future post, we'll explore how to prepare tabular inputs in ClickHouse, call a tabular foundation model, and use its predictions in SQL.

### Get started today

Interested in seeing how ClickHouse works on your data? Get started with ClickHouse Cloud in minutes and receive $300 in free credits.

[Sign up](https://console.clickhouse.cloud/signUp?loc=blog-cta-3054-get-started-today-sign-up&utm_blogctaid=3054)### Get started today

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
