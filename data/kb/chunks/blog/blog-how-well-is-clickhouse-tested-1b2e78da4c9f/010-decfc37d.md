---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"How
topic: how-well-is-clickhouse-tested-a-detailed-view-of-increasing-our-own-coverage-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 10
total_chunks_in_doc: 16
---

of them reach its first lines. Only three reach [the exception for OPTIMIZE DEDUPLICATE](https://github.com/ClickHouse/ClickHouse/blob/0d35156299d7ce2815322b55fe5193947e650bc4/src/Storages/StorageMergeTree.cpp#L3190) on a table with projections: [02968\_projection\_merge.sql](https://github.com/ClickHouse/ClickHouse/blob/0d35156299d7ce2815322b55fe5193947e650bc4/tests/queries/0_stateless/02968_projection_merge.sql), [03206\_projection\_merge\_special\_mergetree.sql](https://github.com/ClickHouse/ClickHouse/blob/0d35156299d7ce2815322b55fe5193947e650bc4/tests/queries/0_stateless/03206_projection_merge_special_mergetree.sql), and [03206\_projection\_merge\_special\_mergetree\_ignore.sql](https://github.com/ClickHouse/ClickHouse/blob/0d35156299d7ce2815322b55fe5193947e650bc4/tests/queries/0_stateless/03206_projection_merge_special_mergetree_ignore.sql). Only three reach [the per\-partition merge call of OPTIMIZE ... FINAL](https://github.com/ClickHouse/ClickHouse/blob/0d35156299d7ce2815322b55fe5193947e650bc4/src/Storages/StorageMergeTree.cpp#L3281-L3290): [00991\_system\_parts\_race\_condition\_long.sh](https://github.com/ClickHouse/ClickHouse/blob/0d35156299d7ce2815322b55fe5193947e650bc4/tests/queries/0_stateless/00991_system_parts_race_condition_long.sh), [03815\_debug\_assertion\_column\_sizes\_race.sh](https://github.com/ClickHouse/ClickHouse/blob/0d35156299d7ce2815322b55fe5193947e650bc4/tests/queries/0_stateless/03815_debug_assertion_column_sizes_race.sh), and [05259\_optimize\_final\_unmergeable\_partition.sql](https://github.com/ClickHouse/ClickHouse/blob/0d35156299d7ce2815322b55fe5193947e650bc4/tests/queries/0_stateless/05259_optimize_final_unmergeable_partition.sql).

A rare region names the tests that really exercise a piece of code. The entry of a popular function names almost everything. Test selection is built on that difference! The data tells CI which tests are worth running when a PR touches a piece of code. The dataset has over 17,000 functional tests and nearly 1,200 integration modules, and most of them never execute those lines.

Running all of them on a plain build is cheap enough that we do it every time, but running all of them under every sanitizer is not: a full suite under ThreadSanitizer or MemorySanitizer takes 3 to 10 times longer than on a plain build, and we run three sanitizers in several configurations each.

For a long time we did exactly that for every commit of every PR: the functional suites, in full, under every sanitizer until August; and the integration suites until the end of September. Most of that time went to tests, but unfortunately, tests that did not execute the changed code. Coverage per test lets us tell the difference, so now the sanitizer jobs run only the tests related to the change. The full suite does not go away, though. Every PR commit still runs it on the debug and plain builds, and master runs it under every sanitizer after every merge. The selection only decides where the expensive instrumentation is spent.

But how do pull requests utilize this table? Each targeted job builds its list of tests from three sources:

1. Every test whose file the PR touches runs.
2. Every test that failed in this PR during the last 30 days runs, except failures in runs where everything failed at once.
3. Coverage selects the rest.
