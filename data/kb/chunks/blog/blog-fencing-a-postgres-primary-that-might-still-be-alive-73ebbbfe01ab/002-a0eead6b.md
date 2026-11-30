---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Fencing
topic: fencing-a-postgres-primary-that-might-still-be-alive-clickhouse
ch_version_introduced: '00.1'
last_updated: '2026-11-30'
chunk_index: 2
total_chunks_in_doc: 9
---

Here are the steps: 1. We promote the standby by running `SELECT pg_promote(true, 300)`. At this point, this standby stops acknowledging commits from the primary. 2. We refresh DNS records so new connections go to the new primary.

None of these steps stop the old primary from accepting writes, and that can cause a split brain scenario. The DNS part is clear: until the TTL expires, new clients can still go to the old primary, and the clients that are already connected just stay there. What about when we stop the commit acknowledgements from a standby? There are three scenarios where that doesn't help:

1. If we have a single standby, it is configured with async replication, so the primary does not wait for it. Even with two standbys, any session can turn the wait off for itself with `SET synchronous_commit = local` or `off`.
2. If we have two standbys, we configure them with quorum commit (`ANY 1`). After we promote one of them, as long as the other standby ACKs the commit, the old primary would commit.
3. Even if both standbys are totally disconnected, a client that is still connected to the old primary can send a `COMMIT`. Normally, Postgres waits for an acknowledgement, but if the client cancels the query (Ctrl\+C in psql), or the old primary crashes and restarts, every session would see the commit in the old primary, because the commit is already written in the old primary's WAL (write\-ahead log). This is [a known Postgres synchronous replication behavior](https://www.postgresql.org/docs/18/warm-standby.html#SYNCHRONOUS-REPLICATION).

Therefore, we try to stop the old primary from accepting any writes before promoting the standby.

## Minimizing downtime during fencing \#

Fencing is time\-critical because we cannot promote a standby until fencing is complete. Any time spent fencing directly extends downtime. To minimize this, we attempt multiple fencing approaches in parallel and proceed with failover as soon as the first one completes successfully.

Ubicloud's control plane supports managed PostgreSQL across three environments: bare metal, AWS, and GCP. Each environment supports common fencing methods, complemented by additional platform\-specific approaches. We combine these methods to fence the old primary as quickly as possible.
