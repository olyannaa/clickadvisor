---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"How
topic: how-to-update-data-in-clickhouse-clickhouse
ch_version_introduced: '191.34'
last_updated: '2026-11-30'
chunk_index: 2
total_chunks_in_doc: 6
---

You can see that the partition key column is EventDate. That means that all the data will be splitted by months using this column. With this SQL we can get partitions list and some stats about current partitions:

```
1SELECT 
2    partition, 
3    count() as number_of_parts, 
4    formatReadableSize(sum(bytes)) as sum_size 
5FROM system.parts 
6WHERE 
7    active 
8    AND database = 'merge' 
9    AND table = 'hits' 
10GROUP BY partition 
11ORDER BY partition;
```
Copy command

```
1┌─partition─┬─number_of_parts─┬─sum_size───┐
2│ 201306    │               1 │ 191.34 GiB │
3│ 201307    │               4 │ 537.86 GiB │
4│ 201308    │               6 │ 608.77 GiB │
5│ 201309    │               5 │ 658.68 GiB │    
6│ 201310    │               5 │ 768.74 GiB │
7│ 201311    │               5 │ 654.61 GiB │
8└───────────┴─────────────────┴────────────┘
```
Copy command
There are 6 partitions with a few parts in each of them. Each partition is around 600 Gb of data. Partition is strictly one piece of data for partition key, here we can see that it is months. Part is one piece of data inside partition. Basically it's one node of LSMT structure, so there are not so many of them, especially for old data. If there are too many of them, they merge and form bigger ones.

## Partition Operations \#

There is a nice set of operations to work with partitions:

- `DETACH PARTITION` \- Move a partition to the 'detached' directory and forget it.
- `DROP PARTITION` \- Delete a partition.
- `ATTACH PART|PARTITION` \-\- Add a new part or partition from the 'detached' directory to the table.
- `FREEZE PARTITION` \- Create a backup of a partition.
- `FETCH PARTITION` \- Download a partition from another server.

We can do any data management operations on partitions level: move, copy and delete. Also, special DETACH and ATTACH operations are created to simplify data manipulation. DETACH detaches partition from table, moving all data to detached directory. Data is still there and you can copy it anywhere but detached data is not visible on request level. ATTACH is the opposite: attaches data from detached directory so it become visible.

This attach\-detach commands works almost in no time so you can make your updates almost transparently to database clients.

Here is the plan how to update data using partitions:
