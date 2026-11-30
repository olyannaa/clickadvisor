---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Building
topic: building-clickhouse-cloud-from-scratch-in-a-year-clickhouse
ch_version_introduced: '3.25'
last_updated: '2026-11-30'
chunk_index: 15
total_chunks_in_doc: 18
---

multi\-cloud infrastructure offering. When a new subscriber registers through AWS, Tackle completes the handshake and redirects them to ClickHouse Cloud. Tackle also provides an API for reporting billings from m3ter to AWS. ## UI and Product Analytics \#

It is very important for us at ClickHouse to provide the best user interface for our customers. In order to achieve this, we need to understand how our clients use our UI and identify what works well, what is confusing, and what should be improved. One way to get more observability of the client's behavior is using an event logging system. Luckily, we have the best OLAP DB in\-house! All web UI clicks and other product usage events are stored in a ClickHouse service running in ClickHouse Cloud, and both engineering and product teams rely on this granular data to assess product quality and analyze usage and adoption. We report a small subset of these events to [Segment](https://segment.com/)**,** which helps our marketing team observe the user journey and conversions across all of our touchpoints.

![User journey](/_next/image?url=%2Fuploads%2Fuser_journey_8561075410.png&w=2048&q=75)

We use Apache [Superset](https://superset.apache.org/) as a visualization layer on top of ClickHouse to see all of our data in one place. It is a powerful and easy\-to\-use open source BI tool that is perfect for our needs. Because of how this setup aggregates data from otherwise disparate systems, it is critical for operating ClickHouse Cloud. For example, we use this setup to track our conversion rates, fine\-tune our autoscaling, control our AWS infrastructure costs, and serve as a reporting tool at our weekly internal meetings. Because it’s powered by ClickHouse, we never have to worry about overloading the system with “too much data”!

## Takeaways \#

Over the course of building ClickHouse Cloud we’ve learned a lot. If we had to net it out, the most important takeaways for us were these.
