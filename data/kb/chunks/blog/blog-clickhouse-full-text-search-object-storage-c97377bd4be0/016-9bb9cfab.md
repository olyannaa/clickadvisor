---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Building
topic: building-high-performance-full-text-search-for-object-storage-clickhouse
ch_version_introduced: '13.501'
last_updated: '2026-11-30'
chunk_index: 16
total_chunks_in_doc: 25
---

run on the same indexed column): [hasToken](https://clickhouse.com/docs/sql-reference/functions/string-search-functions#hasToken), [hasAllTokens](https://clickhouse.com/docs/sql-reference/functions/string-search-functions#hasAllTokens), and [hasAnyTokens](https://clickhouse.com/docs/sql-reference/functions/string-search-functions#hasAnyTokens). When combined with ClickHouse’s [extensive list of string functions](https://clickhouse.com/docs/sql-reference/functions/string-functions) we get a powerful preprocessing pipeline that can [lowercase text](https://clickhouse.com/docs/sql-reference/functions/string-functions#lower), [remove accents](https://clickhouse.com/docs/sql-reference/functions/string-functions#removeDiacriticsUTF8), [process HTML](https://clickhouse.com/docs/sql-reference/functions/string-functions#extractTextFromHTML), [apply UTF8 normalization](https://clickhouse.com/docs/sql-reference/functions/string-functions#normalizeUTF8NFC), and more!

The syntax for the pre\-processor is as follows:

```
preprocessor = expression(<column-name>)
```
Copy command

Some notes:

- `expression()` can be as simple or complex as desired, it can contain any number of nested functions (although keep in mind that they will be run on each inserted row).
- The expression functions \*\*must \*\*be deterministic.
- `<column-name>` must match the index definition, aka if your index was defined with `INDEX <idx-name>(lower(col1))` then the preprocessor expression must also be called on `lower(col1)`, this is enforced.

###### Examples \#

Scenario 1: Input data is human\-generated text, containing mixed\-case characters and punctuation. The index lowercases the text, allowing for case\-insensitive matching during search.

```
preprocessor = lower(col)

Input:       'Hello World! My_Name IS John123'
Preprocessed: 'hello world! my_name is john123'
```
Copy command

Scenario 2: Input data contains multi\-line strings, but only the first string is relevant for search.

```
preprocessor = substringIndex(col, '\n', 1)

Input:       'Hello World\nSecond Line\nThird Line'
Preprocessed: 'Hello World'
```
Copy command

Scenario 3: Input data consists of HTML strings, the preprocessor is used to first remove HTML elements (replacing them with whitespace), then the result is lowercased.

```
preprocessor = lower(extractTextFromHTML(col))

Input: 'Hello WorldMy ,[object Object], IS Sarah456'
Preprocessed: 'hello world my name is sarah456'
```
Copy command

Scenario 4: Input data contains mixed\-case, accented text (e.g. French, German, etc.). First [case folding](https://unicode-org.github.io/icu/userguide/transforms/casemappings.html#case-folding) is applied to the text, then the resulting text is stripped of diacritics (accents).

```
preprocessor = removeDiacriticsUTF8(caseFoldUTF8(col))

Input:       'Héllo Wörld ÑOÑO Ångström'
Preprocessed: 'hello world nono angstrom'
```
Copy command

With preprocessing in place, we now look at tokenization, which defines how the input text is split into tokens for indexing.

#### Tokenization \#
