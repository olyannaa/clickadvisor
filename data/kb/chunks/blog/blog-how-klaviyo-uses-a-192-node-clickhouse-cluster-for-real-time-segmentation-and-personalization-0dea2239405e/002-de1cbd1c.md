---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"How
topic: how-klaviyo-uses-a-192-node-clickhouse-cluster-for-real-time-segmentation-and-personalization-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 2
total_chunks_in_doc: 5
---

Jake Vernon](https://clickhouse.com/openhouse#video-klaviyo) to talk about the value of segmentation, how Klaviyo rebuilt its system with ClickHouse, and which new ClickHouse features he’s most excited to bring back to the team. ## From hours to seconds with ClickHouse \#

Real\-time segmentation is one of Klaviyo’s superpowers. It’s how brands discover patterns in customer behavior, target high\-value users, and trigger timely, relevant campaigns. Whether someone browsed a product, signed up recently, or hasn’t opened an email in a while, personalization is all about seeing the right data and acting on it quickly.

“Our customers want to be able to identify trends in their customer base and interact meaningfully with their customers,” Patrick says. “A lot of that is about targeted marketing, creating a segment of users that qualify for certain criteria, and then targeting them.”

Klaviyo’s original segmentation engine was orchestrated in Python, with logic scattered across multiple systems, including MySQL databases and a massive Cassandra cluster storing pre\-aggregated event counters. But this architecture had major limitations. For large customers, segment evaluation could take over an hour. Pre\-aggregating data meant computing metrics in advance, even if they were never used. Making changes, like adding a new condition, could require replaying more than a trillion events.

To make matters worse, Patrick adds, “The solution we had was also really expensive.”

### Get started today

Interested in seeing how ClickHouse works on your data? Get started with ClickHouse Cloud in minutes and receive $300 in free credits.

[Sign up](https://console.clickhouse.cloud/signUp?loc=blog-global-cta&utm_blogctaid=1)

By 2022, the team was ready for a change. They began exploring alternatives and landed on ClickHouse. Its [columnar design](https://clickhouse.com/docs/faq/general/columnar-database), speed, scalability, and rich SQL capabilities gave them the flexibility they needed. Their engineers already had experience using it, which made adoption easier. “We knew it was fast, and that it could satisfy our use case,” Patrick says.

What followed was a [full system rebuild](https://clickhouse.com/videos/rebuilding-segmentation-with-clickhouse)—30 epics, 117 features, and 821 user stories over the course of a year. Now, instead of spreading logic across systems, Klaviyo replicates all segment\-relevant data into ClickHouse and computes memberships with a single query. “We just execute the query,” Patrick says, “and we can compute a segment in one second.”

## Optimizing for real\-time performance \#
