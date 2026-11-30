---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"ClickHouse
topic: clickhouse-release-24-2-clickhouse
ch_version_introduced: '0.003'
last_updated: '2026-11-30'
chunk_index: 2
total_chunks_in_doc: 11
---

"age": 25, "city": "Los Angeles"} 5{"name": "Jim Beam", "age": 35, "city": "Chicago"} 6{"name": "Jill Hill", "age": 28, "city": "Houston"} 7{"name": "Jack Black", "age": 40, "city": "Philadelphia"} ``` Copy command Let’s try processing that file using the `file` function:

```
1SELECT *
2FROM file('foo')
3
4┌─name───────┬─age─┬─city─────────┐
5│ John Doe   │  30 │ New York     │
6│ Jane Doe   │  25 │ Los Angeles  │
7│ Jim Beam   │  35 │ Chicago      │
8│ Jill Hill  │  28 │ Houston      │
9│ Jack Black │  40 │ Philadelphia │
10└────────────┴─────┴──────────────┘
11
125 rows in set. Elapsed: 0.003 sec.
```
Copy command
Pretty cool. Let’s now write the content to say Parquet format:

```
1SELECT *
2FROM file('foo')
3INTO OUTFILE 'bar'
4FORMAT Parquet
```
Copy command
And can we read that without telling ClickHouse the format?

```
1SELECT *
2FROM file('bar')
3
4┌─name───────┬─age─┬─city─────────┐
5│ John Doe   │  30 │ New York     │
6│ Jane Doe   │  25 │ Los Angeles  │
7│ Jim Beam   │  35 │ Chicago      │
8│ Jill Hill  │  28 │ Houston      │
9│ Jack Black │  40 │ Philadelphia │
10└────────────┴─────┴──────────────┘
11
125 rows in set. Elapsed: 0.003 sec.
```
Copy command
Of course, we can! The auto\-detection also works when reading from URLs as well. So if we start up a local HTTP server around the above files:

```
1python -m http.server
```
Copy command
We can then read them like this:

```
1SELECT *
2FROM url('http://localhost:8000/bar')
3
4┌─name───────┬─age─┬─city─────────┐
5│ John Doe   │  30 │ New York     │
6│ Jane Doe   │  25 │ Los Angeles  │
7│ Jim Beam   │  35 │ Chicago      │
8│ Jill Hill  │  28 │ Houston      │
9│ Jack Black │  40 │ Philadelphia │
10└────────────┴─────┴──────────────┘
```
Copy command
That’s enough examples for now, but you can also use this functionality with the [`s3`](https://clickhouse.com/docs/en/sql-reference/table-functions/s3), [`hdfs`](https://clickhouse.com/docs/en/sql-reference/table-functions/hdfs), and [`azureBlobStorage`](https://clickhouse.com/docs/en/sql-reference/table-functions/azureBlobStorage) table functions.

## Pretty Format Is Even Prettier \#

### Contributed by RogerYK \#

If you've ever had to quickly interpret a large number in a query result, this feature is for you.
When you return a single numerical column, if the value in that column is bigger than 1 million, the readable quantity will be displayed as a comment alongside the value itself.
