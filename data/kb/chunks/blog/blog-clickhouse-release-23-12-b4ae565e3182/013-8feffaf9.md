---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"ClickHouse
topic: clickhouse-release-23-12-clickhouse
ch_version_introduced: '5.7884792542982515'
last_updated: '2026-11-30'
chunk_index: 13
total_chunks_in_doc: 14
---

│ 800000 │ 11│ 9 │ 949999.5 │ 999999 │ 900000 │ 12└───┴──────────┴────────┴────────┘ 13 1410 rows in set. Elapsed: 1.050 sec. Processed 908.92 million rows, 7.27 GB (865.66 million rows/s., 6.93 GB/s.) ``` Copy command And in 23\.12:

```
1┌─k─┬──────avg─┬────max─┬────min─┐
2│ 0 │  49999.5 │  99999 │      0 │
3│ 1 │ 149999.5 │ 199999 │ 100000 │
4│ 2 │ 249999.5 │ 299999 │ 200000 │
5│ 3 │ 349999.5 │ 399999 │ 300000 │
6│ 4 │ 449999.5 │ 499999 │ 400000 │
7│ 5 │ 549999.5 │ 599999 │ 500000 │
8│ 6 │ 649999.5 │ 699999 │ 600000 │
9│ 7 │ 749999.5 │ 799999 │ 700000 │
10│ 8 │ 849999.5 │ 899999 │ 800000 │
11│ 9 │ 949999.5 │ 999999 │ 900000 │
12└───┴──────────┴────────┴────────┘
13
1410 rows in set. Elapsed: 0.649 sec. Processed 966.48 million rows, 7.73 GB (1.49 billion rows/s., 11.91 GB/s.)
```
Copy command
## PASTE JOIN \#

### Contributed by Yarik Briukhovetskyi \#

The PASTE JOIN is useful for joining multiple datasets where equivalent rows in each dataset refer to the same item. i.e. row n in the first dataset should join with row n in the second. We can then join the datasets by row number rather than specifying a joining key.

Let’s give it a try using the Quora Question Pairs2 dataset from the [GLUE benchmark](https://huggingface.co/datasets/glue) on Hugging Face. We split the training Parquet file into two:

questions.parquet which contains question1, question2, and idx
labels.parquet which contains label and idx

We can then join the columns back together using the PASTE JOIN.

```
1INSERT INTO FUNCTION file('/tmp/qn_labels.parquet') SELECT *
2FROM
3(
4    SELECT *
5    FROM `questions.parquet`
6    ORDER BY idx ASC
7) AS qn
8PASTE JOIN
9(
10    SELECT *
11    FROM `labels.parquet`
12    ORDER BY idx ASC
13) AS lab
14
15Ok.
16
170 rows in set. Elapsed: 0.221 sec. Processed 727.69 thousand rows, 34.89 MB (3.30 million rows/s., 158.15 MB/s.)
18Peak memory usage: 140.47 MiB.
```
Copy command[Get started](https://clickhouse.cloud/signUp?loc=blog-cta-footer&utm_source=clickhouse&utm_medium=web&utm_campaign=blog) with ClickHouse Cloud today and receive $300 in credits. At the end of your 30\-day trial, continue with a pay\-as\-you\-go plan, or [contact us](/company/contact?loc=blog-cta-footer) to learn more about our volume\-based discounts. Visit our [pricing page](/pricing?loc=blog-cta-header) for details.

### Get started today
