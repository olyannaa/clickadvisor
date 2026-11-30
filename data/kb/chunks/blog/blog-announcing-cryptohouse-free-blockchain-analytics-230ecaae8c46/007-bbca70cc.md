---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Announcing
topic: announcing-cryptohouse-free-blockchain-analytics-powered-by-clickhouse-and-goldsky-clickhouse
ch_version_introduced: '1.0'
last_updated: '2026-11-30'
chunk_index: 7
total_chunks_in_doc: 10
---

to obtain statistics computed across the entire dataset. These views are incrementally updated in real time as data is inserted. As an example, consider the [following query](https://crypto.clickhouse.com?query=U0VMRUNUCiAgdG9TdGFydE9mSG91cihibG9ja190aW1lc3RhbXApIGFzIGhvdXIsCiAgYXZnKGZlZSAvIDFlOSkgQVMgYXZnX2ZlZV9zb2wsCiAgc3VtKGZlZSAvIDFlOSkgYXMgZmVlX3NvbApGUk9NCiAgc29sYW5hLnRyYW5zYWN0aW9uc19ub25fdm90aW5nCldIRVJFIGJsb2NrX3RpbWVzdGFtcCA-IHRvZGF5KCkgLSBJTlRFUlZBTCAxIE1PTlRICkdST1VQIEJZCiAgMQpPUkRFUiBCWQogIDEgQVND), which computes daily fees for every day in the last month:

```
1SELECT
2  toStartOfDay(block_timestamp) as day,
3  avg(fee / 1e9) AS avg_fee_sol,
4  sum(fee / 1e9) as fee_sol
5FROM
6  solana.transactions_non_voting
7WHERE block_timestamp > today() - INTERVAL 1 MONTH
8GROUP BY
9  1
10ORDER BY 1 DESC
11
1231 rows in set. Elapsed: 1.783 sec. Processed 2.12 billion rows, 50.98 GB (1.19 billion rows/s., 28.58 GB/s.)
13Peak memory usage: 454.44 MiB.
```
Copy command
This query scans around 2b rows and completes in 2s. Users can obtain the same result by using one of the [example queries](https://crypto.clickhouse.com?query=LS1EYWlseSBmZWVzLiBUaGlzIHVzZXMgYSBtYXRlcmlhbGl6ZWQgdmlldywgZ3JvdXBpbmcgYnkgZGF5LiBGb3IgbW9yZSBncmFudWxhciBwZXJpb2RzIHVzZSB0aGUgc29sYW5hLnRyYW5zYWN0aW9uc19ub25fdm90aW5nIHRhYmxlIGUuZy4gaHR0cHM6Ly9jcnlwdG8uY2xpY2tob3VzZS5jb20_cXVlcnk9VTBWTVJVTlVJSFJ2VTNSaGNuUlBaa2h2ZFhJb1lteHZZMnRmZEdsdFpYTjBZVzF3S1NCaGN5Qm9iM1Z5TENCaGRtY29abVZsTHpGbE9Ta2dRVk1nWVhablgyWmxaVjl6YjJ3c0lITjFiU2htWldVdk1XVTVLU0JoY3lCbVpXVmZjMjlzSUVaU1QwMGdjMjlzWVc1aExuUnlZVzV6WVdOMGFXOXVjMTl1YjI1ZmRtOTBhVzVuSUZkSVJWSkZJR0pzYjJOclgzUnBiV1Z6ZEdGdGNEbzZaR0YwWlNBOUlDQW5NakF5TkMwd055MHlOaWNnSUVkU1QxVlFJRUpaSURFZ1QxSkVSVklnUWxrZ01TQkJVME0KU0VMRUNUCiAgZGF5LAogIGF2Z01lcmdlKGF2Z19mZWVfc29sKSBhcyBhdmcsCiAgc3VtTWVyZ2UoZmVlX3NvbCkgYXMgZmVlX3NvbApGUk9NCiAgc29sYW5hLmRhaWx5X2ZlZXNfYnlfZGF5IFdIRVJFIGRheSA-IHRvZGF5KCkgLSBJTlRFUlZBTCAxIE1PTlRICkdST1VQIEJZCiAgZGF5Ck9SREVSIEJZCiAgZGF5IERFU0M) that exploits a Materialized View:

```
1SELECT day,
2	avgMerge(avg_fee_sol) AS avg,
3	sumMerge(fee_sol) AS fee_sol
4FROM solana.daily_fees_by_day
5WHERE day > today() - INTERVAL 1 MONTH
6GROUP BY day
7ORDER BY day DESC
8
931 rows in set. Elapsed: 0.007 sec. Processed 1.38 thousand rows, 60.54 KB (184.41 thousand rows/s., 8.11 MB/s.)
10Peak memory usage: 4.88 MiB.
```
Copy command
This completes in 0\.007s. Note that the view aggregates by day, so for queries that require more granular statistics, e.g., by the hour for a specific day, we suggest using the source table `solana.transactions_non_voting`.

The current views were developed in collaboration with the [Solana Foundation](https://solana.org/) and optimized during testing. If users find a query which hits quota limits that they believe the community would benefit from, simply raise an issue in the project repository [here](https://github.com/ClickHouse/CryptoHouse). We can create the view and backfill the data as required. In future, we hope to automate this process and expose a build system that allows users to simply raise a view proposal or example query as a PR.

### Deduplicating data \#

To deliver events efficiently, Goldsky offers at least one semantics. This means that while we are guaranteed to receive all data that occurs on a chain, we may, under rare circumstances, receive an event more than once. To address this, our tables use a [ReplacingMergeTree engine](https://clickhouse.com/docs/en/engines/table-engines/mergetree-family/replacingmergetree).

![replacingMergeTree.png](/_next/image?url=%2Fuploads%2Freplacing_Merge_Tree_620ff642aa.png&w=2048&q=75)
