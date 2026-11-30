---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Migrating
topic: migrating-to-clickhouse-cloud-in-just-three-months-with-no-downtime-a-120-terabyte-data-journey-and-its-benefits-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 4
total_chunks_in_doc: 10
---

without a straightforward fix that didn't involve updates. 2. Airflow engineers faced constant disruptions when ETL processes broke, which, in one way or another, happened every time something failed. It affected data availability timelines and new feature development.

Although we automated as much as possible to minimize these issues, significant time was still required for ETL support, impacting morale.

## Alternative solutions we considered other than ClickHouse Cloud \#

![Bunker Wars.jpeg](/_next/image?url=%2Fuploads%2FBunker_Wars_c30c5bffb4.jpeg&w=2048&q=75)

Finding the right solution took considerable time. Let me remind you of the main tasks we need to address:

1. Storage reliability.
2. Operational reliability.
3. Ease of maintenance.
4. Flexibility for growth.
5. Optimal cost for our budget.

These were our options:

**1\. Stay on bare metal, but change provider — the rest remains as is**

This would address the fourth point, but it wouldn’t keep costs the same.

**2\. Move to AWS/Google/Azure**

Properly configured, this option could solve issues with storage reliability, operational reliability, and cost flexibility. With expertise in Kubernetes, we could partially address ease of maintenance.

However, the cost issue still needs to be solved. Here’s a detailed explanation: Moving to AWS without ClickHouse Cloud provides more powerful hardware but at a much higher price due to the large amount of data. AWS can help mitigate inefficient configurations by allowing the use of a single "fat" server. We could use one large shard instead of multiple smaller ones and put a ton of drives in there, but we’d still need at least two replicas. This would mean managing 240 TB of data on disks, costing thousands of extra dollars for storage alone, not including other expenses. So, cost remains a significant concern.

There are also options to split data into hot and cold storage, potentially halving the costs. However, these solutions need extensive planning, testing, and time from a highly qualified engineer. The challenge is finding the correct configuration for our data processing patterns without compromising speed and service quality in the future.

**3\. Stay with the previous provider, but move within its framework**

This option would allow us to update to the latest software versions and address some technical debt. However, it would only superficially touch on the other goals.

## Why we chose ClickHouse Cloud \#
