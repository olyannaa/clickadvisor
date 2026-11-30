---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"How
topic: how-sony-liv-uses-clickhouse-cloud-to-deliver-live-streaming-analytics-at-billion-row-scale-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 1
total_chunks_in_doc: 6
---

# How Sony LIV uses ClickHouse Cloud to deliver live streaming analytics at billion\-row scale \| ClickHouse

\[{"@context":"https://schema.org","@type":"BlogPosting","headline":"How Sony LIV uses ClickHouse Cloud to deliver live streaming analytics at billion\-row scale","description":"Sony LIV consolidated fragmented batch, Elasticsearch, and BigQuery workloads on ClickHouse Cloud, delivering sub\-second analytics across billions of daily streaming events.","publisher":{"@type":"Organization","@id":"https://clickhouse.com/\#organization","name":"ClickHouse","url":"https://clickhouse.com/","logo":{"@type":"ImageObject","url":"https://clickhouse.com/\_next/static/immutable/media/icon1\.3b4swr1c2xvk2\.png"}},"datePublished":"2026\-08\-18T16:20:22\.442Z","dateModified":"2026\-08\-18T16:20:22\.363Z","image":"/uploads/2026\_08\_11\_2f9421ec\_01\_sony\_liv\_customer\_story\_blog\_cover\_yellow\_004abd96ab.jpg","author":{"@context":"https://schema.org","@type":"Person","name":"ClickHouse","url":"https://clickhouse.com/authors/clickhouse","@id":"https://clickhouse.com/authors/clickhouse\#person","image":"/uploads/neutral\_avatar\_400804ae96\_5c370e757b.png"}}]\-\>Scroll to top\<\-Back- [Blog](/blog)
- /
- [User stories](/blog?category=user-stories)

Copy pageCopied!More actions- ![View as Markdown](/_next/static/immutable/media/icon-markdown.2-p3ljls89_ww.svg)**View as Markdown** Open this page in Markdown
- ![Open in ChatGPT](/_next/static/immutable/media/icon-chatgpt.0aw932qxrira1.svg)**Open in ChatGPT** Ask questions about this page
- ![Open in Claude](/_next/static/immutable/media/icon-claude.42qslf9ajhpwk.svg)**Open in Claude** Ask questions about this page
- ![Open in v0](/_next/static/immutable/media/icon-v0.0mczhus58alob.svg)**Open in v0** Ask questions about this page
# How Sony LIV uses ClickHouse Cloud to deliver live streaming analytics at billion\-row scale

![neutral avatar 400804ae96](/_next/image?url=%2Fuploads%2Fneutral_avatar_400804ae96_5c370e757b.png&w=96&q=75)[ClickHouse](/authors/clickhouse)Aug 18, 2026 · 9 minutes read## Summary

- Sony LIV uses ClickHouse to power real\-time QoS and QoE analytics across its OTT streaming platform, ingesting billions of telemetry events per day.
- Their team consolidated a fragmented stack of batch pipelines, Elasticsearch, and BigQuery into a single, scalable, cloud\-native data platform on ClickHouse Cloud.
- Queries that previously took tens of seconds to minutes now complete in less than a second, dramatically improving operational responsiveness during live events.
![2026-08-11_2f9421ec_01_sony-liv-customer-story-blog-cover-yellow.jpg](/_next/image?url=%2Fuploads%2F2026_08_11_2f9421ec_01_sony_liv_customer_story_blog_cover_yellow_004abd96ab.jpg&w=2048&q=75)

When a marquee cricket match reaches its final over, or a UEFA Champions League knockout match goes to penalties, millions of people reach for their phones. Traffic spikes without warning. For a streaming platform like [Sony LIV](https://www.sonyliv.com/), that moment is the ultimate test.

Launched in 2013, Sony LIV has grown into one of India’s leading OTT platforms, serving live sports, entertainment, originals, movies, and TV content across millions of users and devices. It operates at enormous scale, particularly during live sporting events, where concurrency and telemetry volumes can rise sharply within very short time windows.

Beyond video delivery, Sony LIV’s data and platform engineering team is responsible for providing the infrastructure to understand what’s happening across the platform, from how individual users are experiencing the stream, to how the service is holding up, to how ads are performing. As VP of Platform Engineering Vaibhav Gupta puts it, “Real\-time operational visibility and user analytics are business critical.”
