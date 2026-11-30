---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Can
topic: can-llms-replace-on-call-sres-today-clickhouse
ch_version_introduced: '34.118'
last_updated: '2026-11-30'
chunk_index: 38
total_chunks_in_doc: 51
---

issue immediately from the first, simple prompt \- identifying that orders failed with a specific product, and shared the correct product code. Expand below to see the full interaction. Gemini 2\.5 Pro anomaly 3 full interaction Prompt 1:

```
You're  an  Observability  agent  and  have  access  to  OpenTelemetry  data  from  a  demo  application.  Users  have  reported  issues  using  the  application,  can  you  identify  what  is  the  issue,  the  root  cause  and  suggest  potential  solutions?

```

LLM response 1 (snippet):

```
Root Cause

My analysis of the OpenTelemetry data points to two primary issues, both originating from the frontend service:
	1. “Product Catalog Fail” Feature Flag:
The most frequent error message is:
Error: Product Catalog Fail Feature Flag Enabled.
This indicates that a feature flag is intentionally causing the product catalog to fail.
This is the most likely cause of the widespread issues users are experiencing.
	2. Order Preparation Failure:
The second most common error is:
failed to prepare order: failed to get product #"OLJCESPC7Z".
This error indicates the system is unable to retrieve a specific product, preventing users from successfully placing orders.

```

#### LLM investigation summary \#

| Model | Resolution | \# of MCP calls | Duration | Input tokens | Output tokens | Cost |
| --- | --- | --- | --- | --- | --- | --- |
| Claude 4 sonnet | Yes, with minor guidance | 27 | 9 minutes | 1032902 | 6928 | $3\.20 |
| OpenAI o3 | Yes, with minor guidance | 22 | 9 minutes | 99557 | 5733 | $0\.31 |
| OpenAI GPT4\.1 | Yes, with major guidance | 11 | 3 minutes | 41823 | 2232 | $0\.10 |
| Gemini Pro | Yes | 6 | 1m15s | 99992 | 3376 | $0\.30 |


### Demo anomaly : Payment service cache leak \#

Users experience issues during the checkout process. The payment does not go through. 

#### Manual investigation \#

The detailed walkthrough of the issue investigation using ClickStack is already described in the [documentation](https://clickhouse.com/docs/use-cases/observability/clickstack/getting-started/remote-demo-data#demo-steps).

#### LLM investigation \#

##### Claude Sonnet 4 model \#

The model found the issue after the first prompt, it found out that the issue is due to the payment service cache getting full that causes issues at checkout time.
