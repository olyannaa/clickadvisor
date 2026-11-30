---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Anlytic.com
topic: anlytic-com-big-data-analytics-at-the-dutch-police-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 4
total_chunks_in_doc: 5
---

extreme. The same holds for the runtime of the data pipelines. At this moment, we are processing around 1 billion rows per month, reducing the cost of these pipelines significantly. ### What alternative databases did you consider? \#

The main alternative was Snowflake. One major issue with Snowflake is the lack of an On\-Prem solution. Some of our clients run a complete Anlytic.com instance on their cloud for, them having the option to spin up ClickHouse ourselves saves us a lot of extra work.

### What were the considerations when weighing the use of cloud vs self\-managed ClickHouse? \#

The cloud instance has an excellent sleeping mode. This makes the cost go down significantly while still having a heavy instance running during working hours. As I said, we are using both self\-managed instances for our On\-Prem solution and the Cloud instance for our cloud\-hosted instances. 

### Can you share some quantitative metrics about ClickHouse's performance (e.g., ingest/query latency/overall data volumes/cost efficiency)? \#

We are still in the early stages. For now, we see that on our primary cloud instance, we read more than 1\.8TB per month. With over 90 billion rows monthly read. All with an average query time of around 0\.3 seconds.

### Looking forward, what's next for you (and your use of ClickHouse)? \#

Soon, we will add a managed ClickHouse option to Anlytic.com. Together with our managed databases, we will start writing data connectors. 

Next to managed databases, we are working on adding metrics and real\-time data to the system. 

My goal is to create predefined data hubs. For example, I want to make a SaaS data hub that connects to Stripe, a CRM, Google Analytics, and Application metrics. Then, we can combine Postgres for low data volumes and ClickHouse for large data volumes. 

### How would you describe ClickHouse in 3 words?  \#

- Unprecedented Fast
- Heavyweight
- Flexible

Interested in learning more? [Watch Anlytic's Meetup presentation.](https://www.youtube.com/watch?v=NJ99IsdfMSs)

[Get started](https://clickhouse.cloud/signUp?loc=blog-cta-footer&utm_source=clickhouse&utm_medium=web&utm_campaign=blog) with ClickHouse Cloud today and receive $300 in credits. At the end of your 30\-day trial, continue with a pay\-as\-you\-go plan, or [contact us](/company/contact?loc=blog-cta-footer) to learn more about our volume\-based discounts. Visit our [pricing page](/pricing?loc=blog-cta-header) for details.

### Get started today
