---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Optimizing
topic: optimizing-analytical-workloads-comparing-redshift-vs-clickhouse-clickhouse
ch_version_introduced: '0.0005'
last_updated: '2026-11-30'
chunk_index: 32
total_chunks_in_doc: 33
---

191.48 million rows, 2.30 GB (59.47 million rows/s., 713.69 MB/s.) ``` Copy command This value is consistent with that [computed by dune.com](https://dune.com/queries/662981/1231386). A full set of example queries can be found [here](https://github.com/ClickHouse/examples/tree/main/ethereum/queries). We welcome contributions! ## Conclusion \#

In this blog post, we have explored how data can be moved to ClickHouse from Redshift to accelerate queries for real\-time analytics. We have shown a number of approaches to loading data and keeping it in sync, and how to leverage ClickHouse for real\-time analytics on top of this data. In later posts, we’ll explore this Ethereum dataset in more detail.

In the meantime, we have made this dataset available in a public ClickHouse deployment for exploration ([sql.clickhouse.com](https://crypto.clickhouse.com?query=U0hPVyBUYWJsZXMgZnJvbSBldGhlcmV1bQ&)) and gcs bucket `gs://clickhouse_public_datasets/ethereum`. You are welcome to try it by [downloading a free open\-source version](https://clickhouse.com/clickhouse#getting_started) of ClickHouse and deploying it yourself or spinning up a [ClickHouse Cloud free trial](https://clickhouse.cloud/signUp). ClickHouse Cloud is a fully\-managed serverless offering based on ClickHouse, where you can start building real\-time applications with ease without having to worry about deploying and managing infrastructure.

## Resources \#

We recommend the following resources with respect to Ethereum and querying this dataset.

- [How to replay time series data from Google BigQuery to Pub/Sub](https://medium.com/google-cloud/how-to-replay-time-series-data-from-google-bigquery-to-pub-sub-c0a80095124b)
- [Evgeny Medvedev series on the blockchain analysis](https://evgemedvedev.medium.com/)
- [Ethereum in BigQuery: a Public Dataset for smart contract analytics](https://cloud.google.com/blog/products/data-analytics/ethereum-bigquery-public-dataset-smart-contract-analytics)
- [Awesome BigQuery Views for Crypto](https://github.com/blockchain-etl/awesome-bigquery-views)
- [How to Query Balances for all Ethereum Addresses in BigQuery](https://medium.com/google-cloud/how-to-query-balances-for-all-ethereum-addresses-in-bigquery-fb594e4034a7)
- [Visualizing Average Ether Costs Over Time](https://www.kaggle.com/code/mrisdal/visualizing-average-ether-costs-over-time)
- [Plotting Ethereum Address Growth Chart in BigQuery](https://medium.com/google-cloud/plotting-ethereum-address-growth-chart-55cc0e7207b2)
- [Comparing Transaction Throughputs for 8 blockchains in Google BigQuery with Google Data Studio](https://evgemedvedev.medium.com/comparing-transaction-throughputs-for-8-blockchains-in-google-bigquery-with-google-data-studio-edbabb75b7f1)
- [Introducing six new cryptocurrencies in BigQuery Public Datasets—and how to analyze them](https://cloud.google.com/blog/products/data-analytics/introducing-six-new-cryptocurrencies-in-bigquery-public-datasets-and-how-to-analyze-them)
- [dune.com for query inspirations](https://dune.com/hildobby/ethereum)
### Get started today

Interested in seeing how ClickHouse works on your data? Get started with ClickHouse Cloud in minutes and receive $300 in free credits.

[Sign up](https://console.clickhouse.cloud/signUp?loc=blog-global-cta&utm_blogctaid=0)

---

Share this post

- Copy URL
- [![Y Combinator icon](/_next/static/immutable/media/ycombinator.37q2g-no9bowl.svg)](https://news.ycombinator.com/submitlink?u= "Share on Y Combinator")
- [![X icon](/_next/static/immutable/media/x.3nm91lx52ia7n.svg)](https://x.com/intent/tweet?text= "Share on X")
- [![Bluesky icon](/_next/static/immutable/media/bluesky.292c8t8kns7n1.svg)](https://bsky.app/intent/compose?text= "Share on Bluesky")
- [![Facebook icon](/_next/static/immutable/media/facebook.32ysyflv7kktz.svg)](https://www.facebook.com/sharer/sharer.php?u= "Share on Facebook")
- [![LinkedIn icon](/_next/static/immutable/media/linkedin.37911rnwi-sdg.svg)](https://www.linkedin.com/sharing/share-offsite/?url= "Share on LinkedIn")
### Subscribe to our newsletter

Stay informed on feature releases, product roadmap, support, and cloud offerings!

## Recent posts

[View all Blogs](/blog)![img 6403](/_next/image?url=%2Fuploads%2FIMG_6403_61a671fbea.png&w=750&q=75)Engineering### [Hints and hazards: pg\_plan\_advice in PG19](/blog/pg-plan-advice-postgresql-19)
