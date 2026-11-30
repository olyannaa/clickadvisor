---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Building
topic: building-single-page-applications-with-clickhouse-clickhouse
ch_version_introduced: '1.1'
last_updated: '2026-11-30'
chunk_index: 2
total_chunks_in_doc: 16
---

overwhelmed with requests. This requires us to exploit several simple but powerful features and reuse a few configuration recipes that can be used to add analytics safely to an existing application in minutes with just a little Javascript.

> We use this very same "client only" approach successfully for many of our public demos, including [ClickPy](https://clickpy.clickhouse.com/), [CryptoHouse](https://crypto.clickhouse.com/), and [adsb.exposed](https://adsb.exposed/) which are also single page applications. However, we also appreciate that some users need an additional level of security and wish to minimize their attack surface by adding an API layer. For this, ClickHouse Cloud provides Query Endpoints.

## Background \#

Traditionally, web applications followed a traditional client\-server architecture. In this model, the frontend communicated with a backend server through APIs, and the server handled database interactions.

![server-only.png](/_next/image?url=%2Fuploads%2Fserver_only_4b59ce9d30.png&w=2048&q=75)

This setup required developers to build and maintain complex backend infrastructure, adding layers of complexity to the development process and slowing down iteration cycles. This architecture was primarily prominent due to security concerns about providing direct database access from the front end and exposing a database to the public internet, thus necessitating secure API communication. This architecture has inherent complexities, however, and poses additional scalability challenges \- backend servers need careful management and manual tuning to handle growth effectively. In summary, this made developing and maintaining web apps resource\-intensive and less efficient.

![client-only.png](/_next/image?url=%2Fuploads%2Fclient_only_9ed567ede1.png&w=1920&q=75)
In recent years, we've seen increased adoption of allowing database access directly from the client\-side code in the browser. This approach to building web applications was popularized by Firebase, particularly through its Firebase Realtime Database, which introduced the concept of browser\-based access with security rules that could be managed via tokens, including anonymous authentication tokens.

Firebase's popularity in the frontend\-driven development community established this practice, which other services like Supabase have adopted and adapted for PostgreSQL\-based databases. This has simplified development and enabled faster iteration by reducing the need for complex backend infrastructure and simplified scalability by delegating it to the database.

These database services are, however, typically optimized for transactional workloads \- perfect for handling your application state, but less suited to provide analytics and rich visuals over large datasets. Fortunately, ClickHouse can be deployed in this architecture with a little configuration.
