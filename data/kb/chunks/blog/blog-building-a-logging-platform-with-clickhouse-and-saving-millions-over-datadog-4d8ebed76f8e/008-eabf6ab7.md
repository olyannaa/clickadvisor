---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"How
topic: how-we-built-a-19-pib-logging-platform-with-clickhouse-and-saved-millions-clickhouse
ch_version_introduced: '28.34'
last_updated: '2026-11-30'
chunk_index: 8
total_chunks_in_doc: 24
---

minimize any in\-transit data drops as missing messages have the potential to disrupt investigations. #### Improving in\-transit data drops \# We currently have higher in\-transit drop rates than we are comfortable with. We attribute this to several factors:

1. Lack of autoscaling in our ingestion layer, which can be vulnerable to spikes of traffic when specific events are initiated in ClickHouse Cloud (e.g. an update). Despite (2\), this is a feature we intend to develop.
2. We have identified an issue in the OTEL collector where connections between the agents and gateways are not evenly distributed, causing “hotspots” to occur at the gateways where a single collector receives a higher percentage of the load. This collector becomes overwhelmed, and when combined with (1\), we experience increased rates of logs being dropped in\-transit. We are resolving this issue and intend to contribute the fix back so others can benefit.

We are not currently utilizing the auto\-scaling capabilities of ClickHouse Cloud, as instances of backpressure from ClickHouse itself are infrequent. However, as we address and resolve the preceding issues, our ClickHouse instances may experience increased traffic spikes. Up until now, existing challenges with the collector have acted as a buffer, shielding ClickHouse from such fluctuations. Moving forward, we may thus need to explore the potential benefits of implementing ClickHouse Cloud's auto\-scaler to better manage these expected increases in demand.

Despite these challenges, we do not regret our decision not to deploy Kafka. By embracing this principle, our resulting architecture is simpler, cheaper, and lower latency, and we are confident we can reduce the rates of in\-transit data drops to an acceptable level by taking the actions described above.

### Structured logging \#

We would like to say that our logs were always structured and cleanly inserted into a perfect schema. However, that is not the case. Our initial deployment sent logs as a plaintext string, with users relying on ClickHouse string functions to extract metadata. This was motivated by a preference of our users to consume the logs in their original form. While this still offered great compression, query performance suffered since every query incurred a linear scan. This was an original architectural mistake which we encourage you not to repeat.
