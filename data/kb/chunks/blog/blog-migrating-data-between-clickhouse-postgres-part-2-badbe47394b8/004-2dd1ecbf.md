---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"ClickHouse
topic: clickhouse-and-postgresql-a-match-made-in-data-heaven-part-2-clickhouse
ch_version_introduced: '0.5'
last_updated: '2026-11-30'
chunk_index: 4
total_chunks_in_doc: 7
---

subject to [reasonably frequent changes](https://www.centralmailing.co.uk/blog/royal-mail-is-celebrating-40-years-since-the-introduction-of-post-codes/). If performing the join in ClickHouse, this produces the following query. Note how we create a `uk_postcode_to_iso` using the [PostgreSQL table](https://clickhouse.com/docs/en/engines/table-engines/integrations/postgresql) engine to simplify the query syntax vs. using the [postgres function](https://clickhouse.com/docs/en/sql-reference/table-functions/postgresql). ![postgres_table_join.png](/_next/image?url=%2Fuploads%2Fpostgres_table_join_5668fc2fb7.png&w=1080&q=75)

```

CREATE TABLE uk_postcode_to_iso AS postgresql('db.zcxfcrchxescrtxsnxuc.supabase.co', 'postgres', 'uk_postcode_to_iso', 'postgres', '')

SELECT
	iso_code,
	round(avg(percent_change)) AS avg_percent_change
FROM
(
	SELECT
    	postcode,
    	medianIf(price, toYear(date) = 2002) AS median_2002,
    	medianIf(price, toYear(date) = 2022) AS median_2022,
    	((median_2022 - median_2002) / median_2002) * 100 AS percent_change
	FROM uk_price_paid
	GROUP BY concat(postcode1, ' ', postcode2) AS postcode
	HAVING isNaN(percent_change) = 0
) AS med_by_postcode
INNER JOIN uk_postcode_to_iso ON uk_postcode_to_iso.postcode = med_by_postcode.postcode
GROUP BY iso_code
ORDER BY avg_percent_change DESC
LIMIT 10

┌─iso_code─┬─avg_percent_change─┐
│ GB-TOF   │            	403 │
│ GB-KEC   │            	380 │
│ GB-MAN   │            	360 │
│ GB-SLF   │            	330 │
│ GB-BGW   │            	321 │
│ GB-HCK   │            	313 │
│ GB-MTY   │            	306 │
│ GB-AGY   │            	302 │
│ GB-RCT   │            	293 │
│ GB-BOL   │            	292 │
└──────────┴────────────────────┘

10 rows in set. Elapsed: 4.131 sec. Processed 29.01 million rows, 305.27 MB (7.02 million rows/s., 73.90 MB/s.)


```

This isn't delivering the performance we would like. Instead of creating a ClickHouse table for the mapping, we can create a PostgreSQL\-backed dictionary as shown below:

```

CREATE DICTIONARY uk_postcode_to_iso_dict
(
`postcode` String,
`iso_code` String
)
PRIMARY KEY postcode
SOURCE(POSTGRESQL(
   port 5432
   host 'db.ebsmckuuiwnvyiniuvdt.supabase.co'
   user 'postgres'
   password ''
   db 'postgres'
   table 'uk_postcode_to_iso'
   invalidate_query 'SELECT max(id) as mid FROM uk_postcode_to_iso'
))
LIFETIME(300)
LAYOUT(complex_key_hashed())

//force loading of dictionary
SELECT dictGet('uk_postcode_to_iso_dict', 'iso_code', 'BA5 1PD')

┌─dictGet('uk_postcode_to_iso_dict', 'iso_code', 'BA5 1PD')─┐
│ GB-SOM                                                	│
└───────────────────────────────────────────────────────────┘

1 row in set. Elapsed: 0.885 sec.


```

This dictionary will periodically update based on the LIFETIME clause, automatically syncing any changes. In this case, we also define an [`invalidate_query`](https://clickhouse.com/docs/en/sql-reference/dictionaries/external-dictionaries/external-dicts-dict-sources#postgresql) clause which controls when the dataset needs to be reloaded from the source by returning a single value. If this changes, the dictionary is reloaded \- in this case, when the max id changes. In a production scenario, we would probably want a query capable of detecting updates via a modified time field.

![postgres_dictionary.png](/_next/image?url=%2Fuploads%2Fpostgres_dictionary_7319d09577.png&w=1080&q=75)

Using this dictionary, we can now modify our query and exploit the fact that this table is held locally in memory for fast lookups. Note how we can also avoid the join:
