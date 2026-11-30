---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Enhanced
topic: enhanced-clickhouse-cloud-monitoring-with-prometheus-clickhouse
ch_version_introduced: '2.15437109'
last_updated: '2026-11-30'
chunk_index: 3
total_chunks_in_doc: 7
---

Furthermore, it meant users would need to create a user with appropriate roles and permissions for each instance and distribute these credentials to their agent. For many organizations, this would represent a security risk and seem unnecessarily complicated.

The logical place for this endpoint to sit was our [existing Cloud API](https://clickhouse.com/docs/en/cloud/manage/api/api-overview). This API already allows users to create and configure instances. Furthermore, it provides an organizational\-level access control where users can create (and revoke!) API keys with a few clicks. By exposing this endpoint through the Cloud API, we could minimize the security attack surface and provide a simple\-to\-use endpoint that requires no knowledge of ClickHouse or SQL!

We have, therefore, provided a single simple Cloud API endpoint where users can securely request Prometheus metrics for a specific organization and instance.

![prometheus_01.png](/_next/image?url=%2Fuploads%2Fprometheus_01_a5a8008aad.png&w=2048&q=75)

> API keys are organization level and can be defined as either "Developer" or "Admin". Developer access permissions are sufficient for the Prometheus endpoints, ensuring compromise credentials do not allow services to be created or disrupted.

## Implementation \#

The decision to implement the endpoint through the Cloud API meant the implementation remained simple. The Cloud API is already aware of the state of each instance, allowing it to not issue the request to idling instances. Assuming the instance is running, the request is made using a specific user with limited permission scope. The requests from this user are subsequently ignored by the data plane when considering whether to idle instances.

### Efficient metric collection \#

This just left the appropriate query for the system tables to be formulated. Given that the metrics we expected users would be interested in collecting were spread across many system tables, the resulting query is quite complex and has an appreciable overhead. To avoid issuing this query on every request to the endpoint, we exploit a recently released [ClickHouse feature: Refreshable Materialized Views](https://clickhouse.com/blog/clickhouse-release-23-12#refreshable-materialized-views).

This view periodically (currently every minute) executes the query, sending the results to a target table `system.custom_metrics`, and atomically its current rows. This target table, which contains only the result set, uses the Memory engine and can be efficiently queried by the Cloud API. For the curious reader, we show the table and a sample of the view below:
