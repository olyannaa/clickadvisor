---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Inside
topic: inside-clickhouse-full-text-search-fast-native-and-columnar-clickhouse
ch_version_introduced: '10.1007'
last_updated: '2026-11-30'
chunk_index: 9
total_chunks_in_doc: 15
---

such as logs or CSV\-style data. Unlike the default tokenizer, which tries to identify words based on general rules, the split tokenizer **only** breaks text at specific separators you define (by default: `,`, `;`, , `\n`, and `\\`).

This makes it ideal for:

- CSV\-style input
- Log messages with consistent delimiters
- Any scenario where you want precise control over token boundaries

#### Example: CSV\-style input \#

Let’s compare the default tokenizer with the new split tokenizer for a CSV\-style string

```
SET allow_experimental_full_text_index = 1;

CREATE TABLE tab_csv_default (
  id Int64,
  str String,
  INDEX idx_str(str) TYPE text(tokenizer = 'default')
)
ENGINE = MergeTree()
ORDER BY id;

CREATE TABLE tab_csv_split (
  id Int64,
  str String,
  INDEX idx_str(str) TYPE text(tokenizer = 'split', separators = [',', ';', '$'])
)
ENGINE = MergeTree()
ORDER BY id;
```
Copy command

Insert a multi\-line CSV\-style value:

```
INSERT INTO tab_csv_default (id, str) VALUES
(1,
'Click
House,ClickHouse,JSONBench'
);

INSERT INTO tab_csv_split SELECT * FROM tab_csv_default;
```
Copy command

#### What changes with split \#

The default tokenizer sees the above value as the tokens:

```
['Click', 'House', 'ClickHouse', 'JSONBench']
```
Copy command

It ignores the newline between “Click” and “House”, so "Click\\nHouse" is not treated as one token.

The split tokenizer, however, **only** splits where separators match exactly, so it keeps "Click\\nHouse" together.

#### Searching \#

Default tokenizer **→** **no match** for the multi\-line token:

```
SELECT * FROM tab_csv_default WHERE searchAny(str, ['Click\nHouse'])

Ok.

0 rows in set. Elapsed: 0.001 sec.
```
Copy command

Split tokenizer **→** correctly finds it:

```
SELECT * FROM tab_split WHERE searchAny(str, ['Click\nHouse'])


┌─id─┬─str────────────────────────┐
│  1 │ Click                     ↴│
│    │↳House,ClickBench,JSONBench │
└────┴────────────────────────────┘

1 row in set. Elapsed: 0.003 sec.
```
Copy command

**Key takeaway:**

Use the split tokenizer when you need **exact, separator\-based tokenization** and want to preserve multi\-line or unusual token boundaries.

### 3\. Smaller index footprint \#

We made major improvements to reduce the memory and disk footprint of text indexes:
