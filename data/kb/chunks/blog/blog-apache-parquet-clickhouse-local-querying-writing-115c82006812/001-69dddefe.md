---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"A
topic: a-deep-dive-into-apache-parquet-with-clickhouse-part-1-clickhouse
ch_version_introduced: '0.625'
last_updated: '2026-11-30'
chunk_index: 1
total_chunks_in_doc: 10
---

# A Deep Dive into Apache Parquet with ClickHouse \- Part 1 \| ClickHouse

\[{"@context":"https://schema.org","@type":"BlogPosting","headline":"A Deep Dive into Apache Parquet with ClickHouse \- Part 1","description":"Learn out about how to query and write Apache Parquet files in the first post of our series on the popular data exchange format","publisher":{"@type":"Organization","@id":"https://clickhouse.com/\#organization","name":"ClickHouse","url":"https://clickhouse.com/","logo":{"@type":"ImageObject","url":"https://clickhouse.com/\_next/static/immutable/media/icon1\.3b4swr1c2xvk2\.png"}},"datePublished":"2023\-04\-17T16:55:22\.850Z","dateModified":"2026\-03\-03T12:37:48\.038Z","image":"/uploads/Parquet\_Intro\_e2d2a428ad.png","author":{"@context":"https://schema.org","@type":"Person","name":"Dale McDiarmid","url":"https://clickhouse.com/authors/dale\-mcdiarmid","@id":"https://clickhouse.com/authors/dale\-mcdiarmid\#person","image":"/uploads/Dale\_Mc\_Dirmid\_8016f87452\.png"}}]\-\>Scroll to top\<\-Back- [Blog](/blog)
- /
- [Engineering](/blog?category=engineering)

Copy pageCopied!More actions- ![View as Markdown](/_next/static/immutable/media/icon-markdown.2-p3ljls89_ww.svg)**View as Markdown** Open this page in Markdown
- ![Open in ChatGPT](/_next/static/immutable/media/icon-chatgpt.0aw932qxrira1.svg)**Open in ChatGPT** Ask questions about this page
- ![Open in Claude](/_next/static/immutable/media/icon-claude.42qslf9ajhpwk.svg)**Open in Claude** Ask questions about this page
- ![Open in v0](/_next/static/immutable/media/icon-v0.0mczhus58alob.svg)**Open in v0** Ask questions about this page
# A Deep Dive into Apache Parquet with ClickHouse \- Part 1

![Dale McDirmid](/_next/image?url=%2Fuploads%2FDale_Mc_Dirmid_8016f87452.png&w=96&q=75)[Dale McDiarmid](/authors/dale-mcdiarmid)Apr 18, 2023 · 16 minutes read![Parquet Intro.png](/_next/image?url=%2Fuploads%2FParquet_Intro_e2d2a428ad.png&w=2048&q=75)

## Introduction \#

Since its [release in 2013](https://blog.twitter.com/engineering/en_us/a/2013/announcing-parquet-10-columnar-storage-for-hadoop) as a columnar storage for Hadoop, Parquet has become almost ubiquitous as a file interchange format that offers efficient storage and retrieval. This adoption has led to it becoming the foundation for more recent data lake formats, e.g., [Apache Iceberg](https://iceberg.apache.org/). In this blog series, we explore how ClickHouse can be used to read and write this format before diving into the Parquet in more detail. For more experienced Parquet users, we also discuss some optimizations that users can make when writing Parquet files using ClickHouse to maximize compression, as well as some recent developments to optimize read performance using parallelization.

For our examples, we utilize the [UK house price](https://clickhouse.com/docs/en/getting-started/example-datasets/uk-price-paid) dataset. This contains data about prices paid for real estate property in England and Wales, from 1995 to the time of writing. We distribute this in Parquet format in the public s3 bucket `s3://datasets-documentation/uk-house-prices/parquet/`.

### ClickHouse Local \#
