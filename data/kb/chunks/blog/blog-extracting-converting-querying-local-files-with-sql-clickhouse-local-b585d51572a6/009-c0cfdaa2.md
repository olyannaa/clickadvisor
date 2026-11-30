---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Extracting
topic: extracting-converting-and-querying-data-in-local-files-using-clickhouse-local-clickhouse
ch_version_introduced: '22.13'
last_updated: '2026-11-30'
chunk_index: 9
total_chunks_in_doc: 11
---

file, not executing the query. To understand the performance of each query, we should first load our large file into a temporary table and then query it. This can be done by using the interactive mode of clickhouse\-local:

```

clickhouse@clickhouse-mac ~ % ./clickhouse local
ClickHouse local version 22.13.1.160 (official build).

clickhouse-mac :)


```

This will open a console in which we can execute SQL queries. First, let’s load our file into [MergeTree](https://clickhouse.com/docs/en/engines/table-engines/mergetree-family/mergetree/) table:

```

CREATE TABLE tmp
ENGINE = MergeTree
ORDER BY tuple() AS
SELECT *
FROM file('hackernews.csv.gz', CSVWithNames)

0 rows in set. Elapsed: 68.233 sec. Processed 20.30 million rows, 12.05 GB (297.50 thousand rows/s., 176.66 MB/s.)


```

We’ve used the [CREATE…SELECT](https://clickhouse.com/docs/en/sql-reference/statements/create/table/#from-select-query) feature to create a table with structure and data based on a given SELECT query. Once the data is loaded, we can execute the same queries to check performance:

| **Query** | **Time** |
| --- | --- |
| ```  SELECT count(*) FROM tmp WHERE by = 'pg'   ``` | 0\.184 seconds |
| ```  SELECT * FROM tmp WHERE by = 'pg' AND text LIKE '%elon%' AND text NOT LIKE '%tesla%' ORDER BY time DESC LIMIT 10   ``` | 2\.625 seconds |
| ```  SELECT by, AVG(score) s FROM tmp WHERE text LIKE '%clickhouse%' GROUP BY by ORDER BY s DESC LIMIT 10  ``` | 5\.844 seconds |


We could further improve the performance of queries by leveraging a relevant [primary key](https://clickhouse.com/docs/en/engines/table-engines/mergetree-family/mergetree/#primary-keys-and-indexes-in-queries). When we exit the clickhouse\-local console (with `exit;` command) all created tables are automatically deleted:

```

clickhouse-mac :) exit
Happy new year.


```

## Generating files with random data for tests \#

Another benefit of using clickhouse\-local, is that it has support for the same powerful [random functions](https://clickhouse.com/blog/generating-random-test-distribution-data-for-clickhouse) as ClickHouse. These can be used to generate close\-to\-real\-world data for tests. Let’s generate CSV with 1 million records and multiple columns of different types:

```

./clickhouse local -q "SELECT number, now() - randUniform(1, 60*60*24), randBinomial(100, .7), randomPrintableASCII(10) FROM numbers(1000000) INTO OUTFILE 'test.csv' FORMAT CSV"


```

And in less than a second, we have a `test.csv` file that can be used for testing:

```

clickhouse@clickhouse-mac ~ % head test.csv
0,"2023-01-04 16:21:09",59,"h--BAEr#Uk"
1,"2023-01-04 03:23:09",68,"Z*}D+B$O {"
2,"2023-01-03 23:36:32",62,"$9}4_8u?1^"
3,"2023-01-04 10:15:53",62,"sN=h\K3'X/"
4,"2023-01-04 15:28:47",69,"l9gFX4J8qZ"
5,"2023-01-04 06:23:25",67,"UPm5,?.LU."
6,"2023-01-04 10:49:37",78,"Wxx\7m-UVG"
7,"2023-01-03 19:07:32",66,"sV/I9:MPLV"
8,"2023-01-03 23:25:08",66,"/%zy\|,9/^"
9,"2023-01-04 06:13:43",81,"3axy9 \M]E"


```
