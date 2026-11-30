---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Index\-based
topic: index-based-pruning-in-clickhouse-clickhouse
ch_version_introduced: '5.366'
last_updated: '2026-11-30'
chunk_index: 13
total_chunks_in_doc: 17
---

by_date; ``` Copy command We’ll now run our previous query that finds properties sold in Manchester in January 2023 against each table. We’ll run it against each table three times, recording the lowest time and the rows processed:

| Table | Query time (ms) | Rows processed |
| --- | --- | --- |
| `uk_price_paid` | 52 | 2\.24 million |
| `uk_price_paid_by_district` | 67 | 8\.03 million |
| `uk_price_paid_by_date` | 347 | 243\.46 million |


We don't really see much improvement with just the `by_date` lightweight projection. Even though the projection has narrowed down the matching rows to around 500,000 (properties sold in January 2023\), those rows are scattered across all 243 million rows in the base table, so the query engine still has to visit most of the data to retrieve them and then filter the district to Manchester.

We can confirm what we’re seeing above by writing the following query to work out how many granules need to be scanned to find all the matching rows for properties sold in January 2023:

```
1SELECT
2    uniqExact((_part, intDiv(_part_offset, 8192))) AS granulesWithMatchingRows,
3    (
4        SELECT sum(marks)
5        FROM system.parts
6        WHERE (`table` = 'uk_price_paid_by_date') AND active
7    ) AS totalGranules,
8    round((granulesWithMatchingRows / totalGranules) * 100, 2) AS pct
9FROM uk_price_paid_by_date
10WHERE (date >= '2023-01-01') AND (date <= '2023-01-31');
```
Copy command

```
1┌─granulesWithMatchingRows─┬─totalGranules─┬──pct─┐
2│                    29724 │         29755 │ 99.9 │
3└──────────────────────────┴───────────────┴──────┘
```
Copy command
We’re scanning 29,724 granules, or around 243,499,008 rows (29,724\*8,192\), to find the matching rows.

Let’s have a look at another example where we’re filtering more specifically by date and more liberally by district. The following query finds property sales on 1st February 2023 in Manchester, Birmingham, Sutton, and Wirral:

```
1SELECT town,
2       count(),
3       round(avg(price)) AS avgPrice,
4       argAndMax(date, price)
5FROM uk_price_paid
6WHERE (district IN ('MANCHESTER', 'BIRMINGHAM', 'SUTTON', 'WIRRAL'))
7AND (date = '2023-02-01')
8GROUP BY ALL
9ORDER BY count() DESC
10LIMIT 10
11SETTINGS
12    use_query_condition_cache = 0,
13    optimize_use_projections = 1;
```
Copy command
And again, we’ll run it against each table three times, recording the lowest time and the rows processed:
