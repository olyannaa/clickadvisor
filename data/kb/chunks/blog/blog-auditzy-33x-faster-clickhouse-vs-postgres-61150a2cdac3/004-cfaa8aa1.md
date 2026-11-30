---
source: blog
url: "https://schema.org\",\"@type\":\"BlogPosting\",\"headline\":\"\u201CLike"
topic: like-night-and-day-how-auditzy-made-queries-33x-faster-by-switching-from-postgres-to-clickhouse-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 4
total_chunks_in_doc: 5
---

client devices into a Golang backend, passing through AWS Kinesis and landing in a database. But the switch from Postgres to ClickHouse, Mayank says, has “made a huge impact.” Auditzy’s new ClickHouse\-based architecture: fast, scalable, and reliable: ![495743694-a7fa2698-896f-4e35-8d5a-bd518436e0f2.png](/_next/image?url=%2Fuploads%2F495743694_a7fa2698_896f_4e35_8d5a_bd518436e0f2_4ed2057f75.png&w=2048&q=75)

The biggest and most obvious win is query speed. Median queries that once took around 10 seconds in Postgres now return in just 300 milliseconds—a 33x boost. Even the most complex queries, which previously dragged on for a full minute, now complete in about 15 seconds. “And we’re continuously working to bring it down further,” Mayank says.

Storage efficiency has been just as impressive. A dataset of 2 billion rows that consumed 2\.5 TB in Postgres shrank to 250 GB in ClickHouse, a 10x compression rate. “This has drastically reduced our storage cost,” he says.

With ClickHouse, technical debt has all but disappeared. “All the workarounds we used to do before—we’ve removed all of that,” Mayank says. Freed from maintenance, the team can move much faster. “Earlier, we used to release a couple of features in a month. Now, we can directly query raw data and create new dashboards or analytics on the fly.”

## A “game\-changer” for the future \#

Mayank and the team didn’t stop at a successful migration. “Once we got the boost and the base we needed, thanks to ClickHouse, we started asking ourselves: how can we make this performance data more understandable and easier for our customers to use?” he says.

The answer is Auditzy Copilot, a conversational assistant designed to bring real\-time analytics to everyone in an organization. Instead of navigating fixed dashboards or relying on pre\-built reports, users can ask questions in plain language—why a product detail page is slower than usual, how checkout performs in a specific browser, which visitor personas are converting best—and get instant answers.

Behind the scenes, ClickHouse provides the speed, while LLMs supply the intelligence. The [ClickHouse MCP server](https://clickhouse.com/blog/integrating-clickhouse-mcp) acts as the bridge between the two, translating natural\-language prompts into database queries and returning results in real time. The vision is to make analytics more dynamic, accessible, and collaborative. Developers can still dig into the details, but marketers, product managers, and business leaders will be able to generate insights on their own, without waiting on analysts or engineers.
