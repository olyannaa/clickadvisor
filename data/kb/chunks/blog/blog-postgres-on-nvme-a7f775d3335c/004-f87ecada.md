---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Postgres
topic: postgres-on-nvme-performance-and-the-convergence-of-transactions-and-analytics-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 4
total_chunks_in_doc: 7
---

network storage with local NVMe everywhere. Instance\-store NVMe is tied to the lifetime of the instance. Lose the instance or its underlying hardware, and the local volume is gone. You cannot detach it and attach it somewhere else.

You also don't get the block\-storage snapshot model that many teams are accustomed to, and capacity is determined by the instance type.

So the interesting question isn't simply whether local NVMe is faster. It is whether we can get its latency while designing durability somewhere else.

### Quorum HA with streaming replication \#

One building block is synchronous streaming replication across availability zones. A topology can use a primary plus two standbys, each with local NVMe, distributed across AZs. PostgreSQL's quorum synchronous replication can be configured with `synchronous_standby_names = 'ANY 1 (standby1, standby2)'.`

A commit waits for the *fastest* standby to acknowledge, never the slowest, and you can lose a node or an entire AZ without losing acknowledged transactions. Failover is a solved problem with tools such as Patroni or repmgr.

You are moving replication out of the storage layer and into Postgres, which understands LSNs and transactions and does the job better.

### Continuous WAL archival \#

The second building block is continuous WAL archival.

Periodic base backups plus every WAL segment shipped to S3 in real time with WAL\-G. RPO in seconds, eleven nines of durability, and an archive that lives outside your compute fleet and survives node, AZ and even region loss. The NVMe volume becomes a cache of state that is always recoverable: lose the node, replay the archive. The same archive gives you PITR, read replicas that never touch the primary, and branches from any LSN.

## Faster disks raise the ceiling. They don't change the shape. \#

If local NVMe removes so much I/O wait, why not simply run everything on a very fast Postgres? Because storage latency is only one part of the problem. NVMe makes random access dramatically cheaper. It doesn't turn a row store into a column store. Transactional and analytical workloads ask fundamentally different things of a storage engine.
