---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"A
topic: a-mysql-journey-clickhouse
ch_version_introduced: '8.0'
last_updated: '2026-11-30'
chunk_index: 12
total_chunks_in_doc: 14
---

GROUP BY. More concretely, for the house price dataset, suppose we wish to find the year in which the most expensive house was sold for each district in London. In MySQL syntax, this might be written as follows:

```
1SELECT
2	uk.district,
3	ukp.date AS most_expensive_year
4FROM uk_price_paid AS ukp
5INNER JOIN
6(
7	SELECT
8    	district,
9    	MAX(price) AS max_price
10	FROM uk_price_paid
11	WHERE town = 'LONDON'
12	GROUP BY district
13) AS uk ON (ukp.district = uk.district) AND (ukp.price = uk.max_price)
14WHERE town = 'LONDON'
15ORDER BY uk.district ASC
16LIMIT 10
17
18┌─uk.district──────────┬─most_expensive_year─┐
19│ BARKING AND DAGENHAM │      	2016-12-14   │
20│ BARNET           	   │      	2017-10-31   │
21│ BEXLEY           	   │      	2014-07-17   │
22│ BRENT            	   │      	2022-03-25   │
23│ BROMLEY          	   │      	2019-08-09   │
24│ CAMDEN           	   │      	2022-04-22   │
25│ CITY OF BRISTOL  	   │      	2020-01-06   │
26│ CITY OF LONDON   	   │      	2019-04-04   │
27│ CITY OF WESTMINSTER  │      	2017-07-31   │
28│ CROYDON          	   │      	2021-03-29   │
29└──────────────────────┴─────────────────────┘
30
3110 rows in set. Elapsed: 0.098 sec. Processed 56.99 million rows, 275.41 MB (580.03 million rows/s., 2.80 GB/s.)
32Peak memory usage: 871.14 MiB.
```
Copy command
In ClickHouse, the `argMax` column simplifies this significantly avoiding our INNER JOIN:

```
1SELECT
2	district,
3	CAST(argMax(date, price), 'Date') AS most_expensive_year
4FROM uk_price_paid
5WHERE town = 'LONDON'
6GROUP BY district
7ORDER BY district ASC
8LIMIT 10
9
10┌─district─────────────┬─most_expensive_year─┐
11│ BARKING AND DAGENHAM │      	2016-12-14   │
12│ BARNET           	   │      	2017-10-31   │
13│ BEXLEY           	   │      	2014-07-17   │
14│ BRENT            	   │      	2022-03-25   │
15│ BROMLEY          	   │      	2019-08-09   │
16│ CAMDEN           	   │      	2022-04-22   │
17│ CITY OF BRISTOL  	   │      	2020-01-06   │
18│ CITY OF LONDON   	   │      	2019-04-04   │
19│ CITY OF WESTMINSTER  │        2017-07-31   │
20│ CROYDON              │        2021-03-29   │
21└──────────────────────┴─────────────────────┘
22
2310 rows in set. Elapsed: 0.047 sec. Processed 28.50 million rows, 53.30 MB (603.85 million rows/s., 1.13 GB/s.)
24Peak memory usage: 420.94 MiB.
```
Copy command
As well as making analytical queries such as this simpler to write, these functions also generally allow ClickHouse to execute queries more efficiently, as shown by the execution times and memory times.
