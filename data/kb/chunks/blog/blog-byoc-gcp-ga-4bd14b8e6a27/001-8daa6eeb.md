---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"ClickHouse
topic: clickhouse-byoc-on-google-cloud-now-generally-available-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 1
total_chunks_in_doc: 3
---

# ClickHouse BYOC on Google Cloud now Generally Available \| ClickHouse

\[{"@context":"https://schema.org","@type":"BlogPosting","headline":"ClickHouse BYOC on Google Cloud now Generally Available","description":"Run ClickHouse in your own Google Cloud account : with full data sovereignty, zero\-trust networking, and a managed control plane.","publisher":{"@type":"Organization","@id":"https://clickhouse.com/\#organization","name":"ClickHouse","url":"https://clickhouse.com/","logo":{"@type":"ImageObject","url":"https://clickhouse.com/\_next/static/immutable/media/icon1\.3b4swr1c2xvk2\.png"}},"datePublished":"2026\-04\-06T04:18:10\.457Z","dateModified":"2026\-04\-06T04:18:10\.407Z","image":"/uploads/GCP\_BYOC\_GA\_Blog\_Cover\_0ef336d1fe.jpg","author":\[{"@context":"https://schema.org","@type":"Person","name":"Aashish Kohli","url":"https://clickhouse.com/authors/aashish\-kohli","@id":"https://clickhouse.com/authors/aashish\-kohli\#person","image":"/uploads/T02\_EM\_6\_F031\_P\_U05\_ARHHQT\_7\_U\_d759fe8fcc74\_512\_b2a5bc4535\.jpg"},{"@context":"https://schema.org","@type":"Person","name":"Yiyang Shao","url":"https://clickhouse.com/authors/yiyang\-shao","@id":"https://clickhouse.com/authors/yiyang\-shao\#person","image":"/uploads/Image\_512x512\_5\_330c6e9bbc.png"}]}]\-\>Scroll to top\<\-Back- [Blog](/blog)
- /
- [Product](/blog?category=product)

Copy pageCopied!More actions- ![View as Markdown](/_next/static/immutable/media/icon-markdown.2-p3ljls89_ww.svg)**View as Markdown** Open this page in Markdown
- ![Open in ChatGPT](/_next/static/immutable/media/icon-chatgpt.0aw932qxrira1.svg)**Open in ChatGPT** Ask questions about this page
- ![Open in Claude](/_next/static/immutable/media/icon-claude.42qslf9ajhpwk.svg)**Open in Claude** Ask questions about this page
- ![Open in v0](/_next/static/immutable/media/icon-v0.0mczhus58alob.svg)**Open in v0** Ask questions about this page
# ClickHouse BYOC on Google Cloud now Generally Available

![t02em6f031p u05arhhqt7u d759fe8fcc74 512](/_next/image?url=%2Fuploads%2FT02_EM_6_F031_P_U05_ARHHQT_7_U_d759fe8fcc74_512_b2a5bc4535.jpg&w=96&q=75)![image 512x512 5](/_next/image?url=%2Fuploads%2FImage_512x512_5_330c6e9bbc.png&w=96&q=75)[Aashish Kohli](/authors/aashish-kohli) and [Yiyang Shao](/authors/yiyang-shao)Mar 31, 2026 · 4 minutes readSince launching [BYOC on AWS](https://clickhouse.com/blog/announcing-general-availability-of-clickhouse-bring-your-own-cloud-on-aws), we've seen organizations adopt it because they want the operational simplicity of a fully managed ClickHouse service, but they need their data to stay inside their own cloud account. With today's announcement, Google Cloud users can now get exactly that : no waitlist, no private preview access request.

## **What is BYOC?** \#

BYOC splits the control plane and data plane into separate VPCs."

- **ClickHouse\-managed control plane**: Runs in ClickHouse's own VPC. Handles orchestration, scaling, upgrades, monitoring, and billing. It never touches your query data.
- **Your data plane**: Runs entirely inside your Google Cloud project. Your GKE cluster, ClickHouse servers, object storage (Google Cloud Storage), backups, and metrics all live within your account boundary.

The control plane communicates with your environment over a Tailscale zero\-trust tunnel \- outbound\-only, encrypted, and scoped to orchestration traffic only. ClickHouse engineers with support access are restricted to system tables, with time\-bound and audited sessions.

The result: you get a fully managed service without giving up data residency.

## **Why Google Cloud?** \#

Google Cloud is home to a significant share of enterprise data infrastructure. Organizations running BigQuery, Dataflow, and Pub/Sub pipelines naturally want their high\-performance OLAP layer in the same environment \- with the same IAM primitives, the same VPC controls, and the same compliance perimeter.

BYOC on Google Cloud makes ClickHouse native to that environment. Your service runs on GKE, stores data and backups in your GCS buckets, and connects to the rest of your Google Cloud workloads over private networking \- no data crosses account or project boundaries.
