---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Building
topic: building-high-performance-full-text-search-for-object-storage-clickhouse
ch_version_introduced: '13.501'
last_updated: '2026-11-30'
chunk_index: 12
total_chunks_in_doc: 25
---

conditions are evaluated, meaning that only matching rows are passed to the next processing step (WHERE). Unmatched rows are eliminated as early as possible, reducing both I/O and the number of rows processed by subsequent operators. **Multiple tokens**

When a query involves multiple tokens — for example, multiple `hasToken` conditions or a multi\-token `hasAnyTokens/hasAllTokens` call — each token goes through the same lookup process independently, producing its own posting list. The virtual column is then filled using bitwise operations across these posting lists: `AND` for conjunctive conditions (all tokens must match), `OR` for disjunctive conditions (any token must match). This keeps the row filtering fast and avoids per\-row string evaluation.

**Why this is called direct read mode**

What we just described is called “direct read” mode internally within ClickHouse. It is the most natural and most efficient way to utilize the text index.

> The indexed text column is not read at all because the query is answered solely using the row\-level information stored in the text index.

**Limitations and supported functions**

Direct read is only safe when the index tokens correspond exactly to the searched values and no false positives are possible.This is the case for SQL functions `hasToken`, `hasAnyTokens`, and `hasAllTokens`.

### Step 2B — Direct read with hint \#

For certain predicates, normal direct read is not possible. For example, consider the query

```
SELECT col1, col2 FROM table WHERE col3 LIKE '%clickhouse performance%'
```
Copy command

**Using the index as a hint**

To use the text index here, ClickHouse tokenizes the search pattern and looks up the tokens clickhouse and performance in the index. But a row containing both tokens is not guaranteed to match the full pattern. The words might appear far apart (`clickhouse has great performance`) or in a different order (`the performance of clickhouse`). In other words, relying just on the index alone can produce false positives. We can however use the index as a “hint” to rule out rows that don’t contain both tokens `clickhouse` and `performance`.

> If most rows in a part do not contain both tokens, the index can eliminate the majority of candidates before the expensive LIKE evaluation runs on the column.

**Direct read with hint mode**
