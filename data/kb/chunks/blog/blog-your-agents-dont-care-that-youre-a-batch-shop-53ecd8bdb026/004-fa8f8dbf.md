---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Your
topic: your-agents-don-t-care-that-you-re-a-batch-shop-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 4
total_chunks_in_doc: 9
---

a cluster or an invoice. Agents make it easy to be irresponsible with a budget you don't know you're spending. ![Agent workloads across three offices and nine functions](/_next/image?url=%2Fuploads%2Fbatch_shop_visual_04_15f0c8e3e7.png&w=2048&q=75) where agent load comes from · 3 offices, 9 functions

Now scale it the way a firm is organized. Assume 8 users in a pod, 5 pods on a desk, and 1,000 agent queries per user per day inside an eight\-hour day.

| Scale | Users | Queries a day | In flight at 12 s | In flight at 0\.4 s |
| --- | --- | --- | --- | --- |
| 1 pod | 8 | 8,000 | 3 | under 1 |
| 1 desk (5 pods) | 40 | 40,000 | 17 | under 1 |
| 10 desks | 400 | 400,000 | 167 | 6 |
| 50 desks | 2,000 | 2,000,000 | 833 | 28 |
| 125 desks | 5,000 | 5,000,000 | 2,083 | 69 |



![Illustrative queries in flight as agent usage scales](/_next/image?url=%2Fuploads%2Fbatch_shop_visual_05_66ae7e5175.png&w=2048&q=75)
illustrative · 40 users a desk, 1,000 agent queries per user per day, 8\-hour day

Both lines rise with every desk. The slope is what you pay for, and hold time sets the slope. Here is what each traditional cloud pricing model does with the steeper line.

| Pricing model | What happens as desks scale | Where it lands |
| --- | --- | --- |
| Credit\-metered warehouse | Queries queue at the concurrency limit, so clusters get added, each at the full warehouse rate | Chargeback to the desk |
| Cluster\-based lakehouse SQL | Autoscaling adds clusters as concurrency rises, billed per cluster\-hour | Run\-the\-bank budget overrun |
| Per\-query, priced on data scanned | Every exploratory query is its own charge, used or not | A line item per question |
| Real\-time engine | Cores free up in milliseconds, so the same compute absorbs far more desks | Headroom |


Hedge funds feel this faster than banks. At a multi\-manager platform, every pod is its own P\&L. Technology cost is netted against the pod or passed through to investors. An agent bill that scales with query hold time is a drag on net returns, and it grows with every pod you add.
