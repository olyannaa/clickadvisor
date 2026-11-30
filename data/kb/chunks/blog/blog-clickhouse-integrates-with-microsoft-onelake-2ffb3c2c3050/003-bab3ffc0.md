---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"ClickHouse
topic: clickhouse-integrates-with-microsoft-onelake-table-apis-clickhouse
ch_version_introduced: '2.0'
last_updated: '2026-11-30'
chunk_index: 3
total_chunks_in_doc: 4
---

Once your service is deployed, you’ll be able to enable the OneLake integration and run the following queries to access your Iceberg tables directly. Read more in the [ClickHouse documentation for OneLake](https://clickhouse.com/docs/use-cases/data-lake/onelake-catalog). ## **Querying OneLake from ClickHouse** \#

It is very simple to start querying OneLake using ClickHouse. [Here](http://learn.microsoft.com/en-us/fabric/onelake/table-apis/table-apis-overview#prerequisites), you’ll find a step\-by\-step guide to obtaining all the information needed to connect ClickHouse to your OneLake Iceberg catalog.

Since this integration is still in beta, you’ll need to also execute the following:

```
1SET allow_database_iceberg=1
```
Copy command
### Creating a connection to OneLake \#

Once the prerequisites are met, you can create a connection to your OneLake Iceberg catalog by running the following command in ClickHouse:

```
1CREATE DATABASE onelake_catalog   
2ENGINE = DataLakeCatalog('https://onelake.table.fabric.microsoft.com/iceberg')   
3SETTINGS
4  catalog_type = 'onelake',   
5  warehouse = 'warehouse_uuid/data_item_uuid',   
6  onelake_tenant_id = '<tenant_id>',   
7  oauth_server_uri = 'https://login.microsoftonline.com/<tenant_uuid>/oauth2/v2.0/token',   
8  auth_scope = 'https://storage.azure.com/.default',   
9  onelake_client_id = '<client_id>',   
10  onelake_client_secret = '<client_secret>';
```
Copy command
### Querying OneLake tables \#

After creating the connection, you can list all the tables available in the catalog:

```
1SHOW TABLES FROM onelake_catalog;
```
Copy command
![onelake_image2.png](/_next/image?url=%2Fuploads%2Fonelake_image2_6dbbc12201.png&w=1920&q=75)

Then, you can query any table directly from ClickHouse:

```
1SELECT count(*)   
2FROM onelake_catalog.`year_2017.green_tripdata_2017`   
3WHERE VendorID = 2;
```
Copy command
![onelake_image3.png](/_next/image?url=%2Fuploads%2Fonelake_image3_9e0ea8ce49.png&w=1920&q=75)

## **What’s next** \#

The 25\.11 release is just the first step toward deeper integration with the OneLake ecosystem.

We’re already working on several enhancements that will be introduced in upcoming releases, including:

- **General Availability**: Upgrading the feature from beta to GA by improving the overall quality of life, performance, and incorporating user feedback.
- **Write support:** Adding support for writing data back to your Iceberg tables in OneLake.
- **Enhanced cloud integration:** Introducing a new user interface in ClickHouse Cloud to easily create connections to the OneLake catalog and query your data directly from the UI.

![onelake_image4.png](/_next/image?url=%2Fuploads%2Fonelake_image4_d309e8af1e.png&w=2048&q=75)

With ClickHouse and Microsoft OneLake, customers can leverage their vast data assets, integrated via OneLake native integrations, Shortcuts and Mirroring, to quickly and easily query, perform complex analytics and drive GenAI and AI Agent initiatives with ease. Get started today at [ClickHouse.com](https://clickhouse.com)

### Get started today

Interested in seeing how ClickHouse works on your data? Get started with ClickHouse Cloud in minutes and receive $300 in free credits.

[Sign up](https://console.clickhouse.cloud/signUp?loc=blog-global-cta&utm_blogctaid=0)

---

Share this post
