---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Solving
topic: solving-the-impossible-in-clickhouse-advent-of-code-2025-clickhouse
ch_version_introduced: '0.01'
last_updated: '2026-11-30'
chunk_index: 21
total_chunks_in_doc: 28
---

solution AS area -- 4739623064 with my input 124FROM part1_solution 125 126UNION ALL 127 128SELECT 129 'Part 2' AS part, 130 solution AS area -- 1654141440 with my input 131FROM part2_solution; ``` Copy commandRun query[View full puzzle description](https://adventofcode.com/2025/day/9)

---

## Day 10: The Factory \#

**The Puzzle**: You need to configure factory machines by pressing buttons.

- **Part 1** involves toggling lights (XOR logic) to match a pattern.
- **Part 2** involves incrementing "joltage" counters to reach large target integers using the fewest button presses.

**How we solved this in ClickHouse SQL**: For Part 1, the search space was small enough that we could use brute\-force enumeration. We generated every possible button combination and checked it using bitmasks. Part 2 required a smarter approach. We implemented a custom recursive halving algorithm in SQL. We iteratively subtracted button effects and "halved" the remaining target values, reducing the large target numbers down to zero step\-by\-step.

**Implementation details**:

1. [`bitTest`](https://clickhouse.com/docs/sql-reference/functions/bit-functions#bitTest) and [`bitCount`](https://clickhouse.com/docs/sql-reference/functions/bit-functions#bitCount): We treated button combinations as binary integers. `bitTest` allowed us to check if a specific button was pressed in a combination, and `bitCount` gave us the total number of presses (the cost).
2. [`ARRAY JOIN`](https://clickhouse.com/docs/en/sql-reference/statements/select/array-join): To generate the search space for Part 1, we created a range of integers (0 to 2^N) and used `ARRAY JOIN` to explode them into rows. This created a row for every possible permutation of button presses.

```
1ARRAY JOIN range(0, toUInt32(pow(2, num_buttons)))
```
Copy command
**Full Solution:**
