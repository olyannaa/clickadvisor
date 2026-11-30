---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"How
topic: how-we-made-our-internal-data-warehouse-ai-first-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 7
total_chunks_in_doc: 8
---

this customer stacked by service name"* What's remarkable is that these queries often require multiple JOINs across different data marts, complex aggregations, and business logic that would typically take an analyst 15\-30 minutes to write and validate. ![image1.png](/_next/image?url=%2Fuploads%2Fimage1_cc9857577a.png&w=2048&q=75)

*Fig. 2 \- Example answer and a visual*

## The 70/30 split: What stays in traditional BI \#

Despite DWAINE's success, approximately 30% of our analytics workload remains in Superset and other traditional BI tools. These include:

### Repeatable metrics \#

In general, these are standardized reports and dashboards that teams access regularly with no variation in the underlying questions or presentation format. When you need the same metric displayed the same way multiple times per day or week, there's no advantage to asking an AI assistant to regenerate identical charts when a bookmarked dashboard provides instant, consistent access to the information.  

On the other hand, such questions and metrics do not overload our DWH team, as internal users can check them independently.

### Certified financial metrics \#

- Board\-level KPIs that require formal certification
- Regulatory reporting metrics
- Metrics with complex, multi\-stakeholder approval processes

### Deep operational dashboards \#

- Real\-time operational monitoring for SRE teams
- Complex system health dashboards
- Multi\-dimensional performance tracking interfaces

### Specialized technical analysis \#

- Advanced statistical analysis requiring specific visualization libraries
- Custom interactive applications built on our data
- Integration with external specialized tools

Also, we ask our internal users not to make really important decisions based on DWAINE’s analysis only. If a really important decision must be made, we ask users to ask DWAINE to write a SQL query to prove the results of his research with comprehensive comments. The user could then take this query to a traditional ad\-hoc SQL tool and check DWAINE’s logic.

## Lessons learned and best practices \#

### What worked well \#

- **ClickHouse Cloud's performance was crucial:** Sub\-second query response times maintain the illusion of conversing with a human analyst
- **Comprehensive documentation pays dividends**: Our existing MDBook wiki reduced hallucinations dramatically
- **MCP standardization**: Using open standards prevented vendor lock\-in and enabled easy integration expansion
- **Gradual rollout**: Starting with power users and expanding based on feedback improved adoption

### Challenges we faced \#
