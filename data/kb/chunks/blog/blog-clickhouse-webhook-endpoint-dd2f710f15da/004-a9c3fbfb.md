---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Using
topic: using-clickhouse-as-a-webhook-endpoint-with-hmac-verification-clickhouse
ch_version_introduced: '0.001'
last_updated: '2026-11-30'
chunk_index: 4
total_chunks_in_doc: 5
---

"user_login", 6 "user_id": 456 7} 8 91 row in set. Elapsed: 0.004 sec. ``` Copy command `webhook_staging` gets a new row, `webhook_logs` doesn't \- the signatures didn't match so the materialized view dropped it. ## GitHub webhook \#

With the pattern established locally, let's wire it up to a real GitHub repository using ClickHouse Cloud. The structure is almost identical, with just one difference \- the staging table picks up an extra `event_type` column (from the `X-GitHub-Event` header GitHub sends) and `webhook_logs` picks an `event_type` column as well.

The queries below create our tables and materialized view.

```
1CREATE TABLE webhook_staging (
2    received_at DateTime DEFAULT now(),
3    raw_payload String,
4    event_type String DEFAULT getClientHTTPHeader('X-GitHub-Event'),
5    signature String DEFAULT getClientHTTPHeader('X-Hub-Signature-256')
6) ENGINE = MergeTree()
7ORDER BY received_at
8SETTINGS allow_get_client_http_header=1;
```
Copy command

```
1CREATE TABLE webhook_logs (
2    received_at DateTime,
3    event_type String,
4    payload JSON
5) ENGINE = MergeTree()
6ORDER BY received_at;
```
Copy command

```
1CREATE MATERIALIZED VIEW webhook_validator TO webhook_logs AS
2SELECT
3    received_at,
4    event_type,
5    raw_payload::JSON as payload
6FROM webhook_staging
7WHERE signature = 'sha256=' || lower(hex(HMAC('SHA256', raw_payload, 'my_secret_key')));
```
Copy command
In ClickHouse Cloud, click **Connect** to get your cluster URL, then build the webhook URL the same way \- just swap `localhost:8123` for your Cloud host and add `allow_get_client_http_header=1`:

```
1https://<host>:8443/?user=webhook_receiver&allow_get_client_http_header=1&query=INSERT+INTO+webhook_staging+(raw_payload)+FORMAT+RawBLOB
```
Copy command
### Configure the GitHub webhook \#

In your GitHub repository, go to **Settings → Webhooks → Add webhook**:

1. Paste your ClickHouse URL into **Payload URL**
2. Set **Content type** to `application/json`
3. Enter your secret key in the **Secret** field \-this must match `my_secret_key` from the materialized view
4. Choose which events to send (push events are fine to start)
5. Click **Add webhook**

![2026-02-20_15-48-01.png](/_next/image?url=%2Fuploads%2F2026_02_20_15_48_01_9837c2f742.png&w=2048&q=75)

GitHub will immediately send a `ping` event. Refresh the webhook page and you should see "Last delivery was successful".

![2026-02-20_15-48-31.png](/_next/image?url=%2Fuploads%2F2026_02_20_15_48_31_e808d6d9c3.png&w=2048&q=75)

### Verify it's working \#

We can then explore the contents of each table by clicking their name.

You should see the `ping` event in both, which confirms the HMAC validation passed. Now make a change to your repository \-commit to a branch, open a PR, merge it \-and push events will appear in both tables.

![2026-02-20_16-11-08.png](/_next/image?url=%2Fuploads%2F2026_02_20_16_11_08_fbcc3df256.png&w=2048&q=75)

### Testing signature validation \#
