---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"ClickHouse
topic: clickhouse-agents-is-now-available-for-managed-postgres-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 2
total_chunks_in_doc: 5
---

extends to all Managed Postgres services in ClickHouse Cloud. Now devs can query Postgres and ClickHouse together through an agentic interface, aligning with our vision of offering a unified data stack for OLTP and OLAP. ## **Demo** \#

Loading video...The demo shows how ClickHouse Agents directly link to a Managed Postgres instance. By leveraging the `run_postgres_select_query` tool, the agent parses the schema to identify available databases and tables. To evaluate service health, we utilize `get_postgres_metrics` and `list_postgres_slow_query_patterns`, surfacing real\-time performance data and identifying bottlenecks automatically.

## **Use cases** \#

### **Query Postgres in plain English** \#

Point an agent at a Managed Postgres service and explore your operational data in plain English. Ask *"how many active subscriptions do we have by plan, and which churned in the last 30 days?"* and the agent inspects the schema, runs the query, and returns the answer along with the SQL it used. Access is read\-only by default, so anyone on the team can explore safely with no risk of changing data.

ClickHouse Agents already lets you build custom agents backed by data in ClickHouse Cloud, and now that includes Postgres. Give an agent the context it needs (your schema, your conventions, the questions your team asks most) and it becomes a specialist over your operational data. Postgres support allows your transactional data to now feed directly into the custom agents you build.

### **Query Postgres (OLTP) and ClickHouse (OLAP) together** \#

Point an agent at a Postgres service and a ClickHouse service together and it can reason across both. It queries each engine, OLTP and OLAP, independently and merges the answers, so you can bring live operational data into your analytics

*"Take last week's signups from Postgres, match them to their event counts in ClickHouse, and show me which plans activated fastest."*

Behind that one request, the agent runs a query against Postgres for the signups, a query against ClickHouse for each user's event counts, lines the two up by user, and ranks the plans for you.

### **Migrate from Postgres to ClickHouse for analytics** \#
