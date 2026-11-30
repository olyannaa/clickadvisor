---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"A
topic: a-mysql-journey-clickhouse
ch_version_introduced: '8.0'
last_updated: '2026-11-30'
chunk_index: 6
total_chunks_in_doc: 14
---

MAKEDATE(most_expensive_year, cheapest_month) 18 19┌─round(avg(price))─┐ 20│ 499902 │ 21└───────────────────┘ 22 231 row in set. Elapsed: 0.173 sec. Processed 85.49 million rows, 409.36 MB (493.15 million rows/s., 2.36 GB/s.) 24Peak memory usage: 264.63 MiB ``` Copy command ### STR\_TO\_DATE \#

When using calculated columns that convert strings and dates, QuickSight issues queries with MySQL's [STR\_TO\_DATE function](https://dev.mysql.com/doc/refman/8.0/en/date-and-time-functions.html#function_str-to-date). This function’s equivalent in ClickHouse parseDateTime was added in 23\.3 and allows users to specify a date pattern when parsing a string. While an alias [has been added](https://github.com/ClickHouse/ClickHouse/issues/43755) for STR\_TO\_DATE, users should note the ClickHouse implementation does [differ a little](https://github.com/ClickHouse/ClickHouse/issues/43755#issuecomment-1482894628). As an example, consider the modified statement below for loading the UK price\-paid dataset (the [original documented](https://clickhouse.com/docs/en/getting-started/example-datasets/uk-price-paid#preprocess-import-data) insert uses [parseDateTimeBestEffortUS](https://clickhouse.com/docs/en/sql-reference/functions/type-conversion-functions#parsedatetimebesteffortus)).

```
1INSERT INTO uk_price_paid
2WITH
3  splitByChar(' ', postcode) AS p
4SELECT
5   toUInt32(price_string) AS price,
6   STR_TO_DATE(time, '%Y-%m-%d 00:00') AS date,
7   --parseDateTimeBestEffortUS(time) AS date,
8   p[1] AS postcode1,
9   p[2] AS postcode2,
10   transform(a, ['T', 'S', 'D', 'F', 'O'], ['terraced', 'semi-detached', 'detached', 'flat', 'other']) AS type,
11   b = 'Y' AS is_new,
12   transform(c, ['F', 'L', 'U'], ['freehold', 'leasehold', 'unknown']) AS duration, addr1, addr2, street, locality, town, district, county
13FROM url('http://prod.publicdata.landregistry.gov.uk.s3-website-eu-west-1.amazonaws.com/pp-complete.csv', 'CSV', 'uuid_string String, price_string String, time String, postcode String, a String, b String, c String, addr1 String, addr2 String, street String, locality String, town String, district String, county String, d String, e String'
14) SETTINGS max_http_get_redirects=10;
```
Copy command
### String functions \- REGEXP \& INSTR(str,substr) \#

The MySQL [REGEXP function](https://dev.mysql.com/doc/refman/8.0/en/regexp.html), required by Looker Studio, provides string matching capabilities with regular expressions. This is comparable to the existing match operator in ClickHouse, with some [key differences](https://github.com/ClickHouse/ClickHouse/issues/47530#issuecomment-1478462064) \- principally ClickHouse uses the [re2 library](https://github.com/google/re2/wiki/Syntax) instead of [MySQL’s ICU](https://dev.mysql.com/doc/refman/8.0/en/regexp.html#regexp-syntax), which results in differences in syntax support.

The INSTR function provides the ability to return the index of the first occurrence of substring. Implementing this in ClickHouse required a [simple alias to the equivalent positionCaseInsensitive function](https://github.com/ClickHouse/ClickHouse/pull/47535).

For an example of these functions, consider the following, which computes the most popular lane names in the UK.
