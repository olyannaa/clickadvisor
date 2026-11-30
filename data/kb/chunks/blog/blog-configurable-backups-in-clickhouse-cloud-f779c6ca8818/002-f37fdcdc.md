---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Configurable
topic: configurable-backups-in-clickhouse-cloud-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 2
total_chunks_in_doc: 4
---

unforeseen reason, the service can be restored to the last successful backup. Backups are a combination of full and incremental backups that constitute a sequence of backups utilized together to restore data to a new service if needed.

ClickHouse Cloud default backups (with a 24\-hour backup frequency, and 48\-hour retention) satisfy the business needs for some customers. However, certain customers need the additional ability to take backups more frequently and retain them for a longer duration to meet their Business Continuity, or in some cases, compliance requirements.

Additionally, some customers prefer that backups happen at a certain time during the day. This prevents the backup process from competing with compute resources allocated to the service during critical hours, and importantly, it gives customers control over the backups being taken at a time when most of their daily data changes have been committed.

To address these needs, we are making our backup process more flexible by giving customers the ability to configure the start time, retention, and frequency for backups of their Production and Dedicated tier services. We will continue to provide the two default backups at no cost. However, changes to the backups schedule that require retention for a longer duration, or more frequent backups that require additional copies of the data to be retained, may incur additional charges.

## Let’s walk through an example \#

To configure backups for your service and set the schedule to be different from the default, go to the service settings page and navigate to the **Backups** section. Click the “Change backup configuration.”

![1conf.png](/_next/image?url=%2Fuploads%2F1conf_634d82f134.png&w=1920&q=75)

The **Backup configuration** page lets you modify the retention, frequency, or start time of the backups for your service. You can choose any start time over a 24\-hour window, and backups will start within an hour of the scheduled time. Backups can be set up to happen as frequently as every 6 hours, and as infrequently as every 24 hours, with several intermediate values supported within that range. Retention ranges from 1 day and goes up to 30 days, which refers to the ability to roll back to a certain point in time.

![2conf.png](/_next/image?url=%2Fuploads%2F2conf_d03c87f980.png&w=828&q=75)
