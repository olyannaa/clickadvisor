---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"ClickHouse
topic: clickhouse-release-25-9-clickhouse
ch_version_introduced: '25.9'
last_updated: '2026-11-30'
chunk_index: 7
total_chunks_in_doc: 8
---

rows, 9.47 GB (17.99 million rows/s., 6.13 GB/s.) 2Peak memory usage: 172.15 MiB. ``` Copy command We could also write the following query to find the users who posted the most messages that include both OpenAI and Google:

```
1select by, count()
2FROM hackernews
3WHERE searchAll(text, ['OpenAI', 'Google'])
4GROUP BY ALL
5ORDER BY count() DESC
6LIMIT 10;
```
Copy command

```
1┌─by──────────────┬─count()─┐
2│ thejash         │      17 │
3│ boulos          │       8 │
4│ p1esk           │       6 │
5│ sillysaurusx    │       5 │
6│ colah3          │       5 │
7│ nl              │       5 │
8│ rvz             │       4 │
9│ Voloskaya       │       4 │
10│ visarga         │       4 │
11│ YeGoblynQueenne │       4 │
12└─────────────────┴─────────┘
13
1410 rows in set. Elapsed: 0.012 sec.
```
Copy command
## Data lake improvements \#

### Contributed by Konstantin Vedernikov, Smita Kulkarni \#

ClickHouse 25\.9 sees further support for data lakes, including:

- Support for the `ALTER UPDATE` and `DROP TABLE` clauses for Apache Iceberg
- A new `iceberg_metadata_log` system table
- ORC and Avro for Apache Iceberg data files
- Unity catalog on Azure
- Distributed `INSERT SELECT` for data lakes

## arrayExcept \#

### Contributed by Joanna Hulboj \#

ClickHouse 25\.9 introduces the `arrayExcept` function, which enables you to determine the difference between two arrays. An example is shown below:

```
1SELECT arrayExcept([1, 2, 3, 4], [1, 3, 5]) AS res;
```
Copy command

```
1┌─res───┐
2│ [2,4] │
3└───────┘
```
Copy command
## Boolean settings \#

### Contributed by Thraeka \#

ClickHouse 25\.9 also allows you to define boolean settings without specifying an argument. This means that we can make `DESCRIBE` output compact, like this:

```
1SET describe_compact_output;
```
Copy command
And no longer need to explicitly specify that it’s `true`, as we did before 25\.9:

```
1SET describe_compact_output = true;
```
Copy command
To disable a setting, we still need to provide the argument as `false`.

## Storage Class specification for S3 \#

### Contributed by Alexander Sapin \#

ClickHouse 25\.9 allows you to specify the [AWS S3 storage class](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html) when using the S3 table engine or table function.

For example, we could use [intelligent tiering](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html) if we want AWS to optimize storage costs by automatically moving data to the most cost\-effective access tier.
