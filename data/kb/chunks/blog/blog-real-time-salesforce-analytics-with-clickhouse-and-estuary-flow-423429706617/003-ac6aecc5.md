---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Real\-time
topic: real-time-salesforce-analytics-with-clickhouse-and-estuary-flow-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 3
total_chunks_in_doc: 4
---

Debezium, the overall system becomes more streamlined and easier to manage. 5. **Broader Source Support:** ClickHouse users now have access to Estuary Flow's extensive library of connectors, significantly expanding the range of data sources they can work with.

## Implementing Real\-time Salesforce Analytics with ClickHouse and Estuary Flow \#

Let’s take a look at the steps needed to set up this powerful integration.

### Configure the Real\-time Salesforce Connector \#

1. Head over to your Estuary Flow dashboard and search for the Real\-time Salesforce capture connector.

![estuary_step_1.png](/_next/image?url=%2Fuploads%2Festuary_step_1_ef1861ff89.png&w=2048&q=75)

2. Provide your Salesforce credentials and necessary permissions.

![estuary_step_2.png](/_next/image?url=%2Fuploads%2Festuary_step_2_19dc6bc316.png&w=2048&q=75)

3. Choose the Salesforce objects you want to stream (e.g., Accounts, Contacts, Opportunities).

![estuary_step_3.png](/_next/image?url=%2Fuploads%2Festuary_step_3_3ccf66c2e4.png&w=2048&q=75)

4. Use Dekaf to expose your Estuary Flow collections as Kafka\-compatible topics.

Good news, there’s nothing to configure in this step – Dekaf automatically exposes the collections that are now being hydrated from Salesforce via a Kafka\-API compatible API. The connection details are the following:

- Broker Address: **`dekaf.estuary.dev`**
- Schema Registry Address: **`<https://dekaf.estuary.dev>`**
- Security Protocol: **`SASL_SSL`**
- SASL Mechanism: **`PLAIN`**
- SASL Username: **`{}`**
- SASL Password: **`Estuary Refresh Token` ([Generate](https://docs.estuary.dev/guides/how_to_generate_refresh_token/) a refresh token in the dashboard)**
- Schema Registry Username: **`{}`**
- Schema Registry Password: **`The same Estuary Refresh Token as above`**

### Set up ClickPipes in ClickHouse. \#

To configure ClickHouse to ingest data from these collections using ClickPipes:

5. Select Apache Kafka as a Data Source

![estuary_step_5.png](/_next/image?url=%2Fuploads%2Festuary_step_5_fc540360af.png&w=2048&q=75)

6. Configure access to Estuary Flow using the connection details from the previous step.

![estuary_step_6.png](/_next/image?url=%2Fuploads%2Festuary_step_6_79c43fd947.png&w=2048&q=75)

7. Make sure the incoming data is parsed properly.

![estaury_step_7.png](/_next/image?url=%2Fuploads%2Festaury_step_7_e57ea74846.png&w=2048&q=75)

8. Kick off the integration and wait until the ClickPipe is provisioned, this should only take a few seconds.

![estuary_step_8.png](/_next/image?url=%2Fuploads%2Festuary_step_8_091ad7b9a1.png&w=2048&q=75)

9. Start analyzing your real\-time data in ClickHouse! Let’s write a quick query to see if we can calculate the value of all closed deals for 2024\.

![estuary_step_9.png](/_next/image?url=%2Fuploads%2Festuary_step_9_a88c9a77e9.png&w=2048&q=75)

## Conclusion \#

The integration of ClickHouse and Estuary Flow, enabled by Dekaf, marks a significant leap forward in real\-time analytics capabilities. By combining ClickHouse's analytical prowess with Estuary Flow's extensive source support and Dekaf's seamless integration, organizations can now implement robust, scalable, and efficient real\-time analytics solutions with unprecedented ease.
