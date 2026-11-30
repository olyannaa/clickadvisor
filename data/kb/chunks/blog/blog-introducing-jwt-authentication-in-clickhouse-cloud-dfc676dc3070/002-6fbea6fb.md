---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Introducing
topic: introducing-jwt-authentication-in-clickhouse-cloud-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 2
total_chunks_in_doc: 7
---

was issued and when it expires - `clickhouse:roles`, an optional list of existing role names to activate If your identity provider uses a different claim name for roles (eg. `groups`), you can tell ClickHouse which one to read.

```
1{
2  "iss": "https://your-tenant.okta.com",
3  "sub": "jane.doe",
4  "aud": "my-clickhouse-service",
5  "exp": 1719504000,
6  "iat": 1719500400,
7  "clickhouse:roles": ["analyst", "reader"]
8}
```
Copy command
When a valid token arrives, ClickHouse creates an ephemeral user in memory, gives it the access the token asked for, and runs the query. Usernames follow a fixed pattern, where the hash covers the issuer, subject, audience, and the roles claim:

```
1JWT::<subject>::<claims_hash>
```
Copy command
Two tokens for the same person with different roles produce two different users, so you can tell the sessions apart in `system.users` even though they belong to the same identity. In a multi\-replica service, the token travels with forwarded queries and each node verifies it independently.

## No more user provisioning \#

Ephemeral users change what managing users means on the database side. With password or certificate users, someone runs `CREATE USER` and a set of `GRANT` statements for every new hire, keeps that in sync with the identity provider, and remembers to `DROP USER` when they leave. Most teams end up scripting it, and the scripts drift.

With JWT authentication there is nothing to script. A user appears in memory the first time a valid token is presented, carries the roles from that token, and is removed by a background task after the token's `exp` passes. The user itself is never written to disk. There is no `CREATE USER` step, and `CREATE USER ... IDENTIFIED WITH jwt` raises an exception on purpose, because the token lifecycle is the user lifecycle. `ALTER USER` and `DROP USER` do not apply either, and JWT users are not included in backups, since there is nothing to restore.

What you manage in ClickHouse is the roles. Create `analyst`, `pipeline_writer`, or whatever your team needs once, and let the identity provider decide who gets them by putting role names in the token. Onboarding is a group assignment in your provider. Offboarding is removing it. And `system.users` shows who is active right now rather than everyone who has ever been granted access.

## Bring your own identity provider \#
