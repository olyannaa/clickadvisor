---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Visualizing
topic: visualizing-data-with-clickhouse-part-1-grafana-clickhouse
ch_version_introduced: '2.0'
last_updated: '2026-11-30'
chunk_index: 1
total_chunks_in_doc: 5
---

# Visualizing Data with ClickHouse \- Part 1 \- Grafana \| ClickHouse

\[{"@context":"https://schema.org","@type":"BlogPosting","headline":"Visualizing Data with ClickHouse \- Part 1 \- Grafana","description":"Visualizing data in ClickHouse with Grafana","publisher":{"@type":"Organization","@id":"https://clickhouse.com/\#organization","name":"ClickHouse","url":"https://clickhouse.com/","logo":{"@type":"ImageObject","url":"https://clickhouse.com/\_next/static/immutable/media/icon1\.3b4swr1c2xvk2\.png"}},"datePublished":"2022\-10\-05T21:51:08\.426Z","dateModified":"2026\-03\-03T12:29:57\.979Z","image":"/uploads/map\_clickhouse\_4f4fcfa940\.png","author":{"@context":"https://schema.org","@type":"Person","name":"Dale McDiarmid","url":"https://clickhouse.com/authors/dale\-mcdiarmid","@id":"https://clickhouse.com/authors/dale\-mcdiarmid\#person","image":"/uploads/Dale\_Mc\_Dirmid\_8016f87452\.png"}}]\-\>Scroll to top\<\-Back- [Blog](/blog)
- /
- [Engineering](/blog?category=engineering)

Copy pageCopied!More actions- ![View as Markdown](/_next/static/immutable/media/icon-markdown.2-p3ljls89_ww.svg)**View as Markdown** Open this page in Markdown
- ![Open in ChatGPT](/_next/static/immutable/media/icon-chatgpt.0aw932qxrira1.svg)**Open in ChatGPT** Ask questions about this page
- ![Open in Claude](/_next/static/immutable/media/icon-claude.42qslf9ajhpwk.svg)**Open in Claude** Ask questions about this page
- ![Open in v0](/_next/static/immutable/media/icon-v0.0mczhus58alob.svg)**Open in v0** Ask questions about this page
# Visualizing Data with ClickHouse \- Part 1 \- Grafana

![Dale McDirmid](/_next/image?url=%2Fuploads%2FDale_Mc_Dirmid_8016f87452.png&w=96&q=75)[Dale McDiarmid](/authors/dale-mcdiarmid)Oct 7, 2022 · 9 minutes readThis blog post is part of a series:

- [Visualizing Data with ClickHouse \- Part 2 \- Superset](https://clickhouse.com/blog/visualizing-data-with-superset)
- [Visualizing Data with ClickHouse \- Part 3 \- Metabase](https://clickhouse.com/blog/visualizing-data-with-metabase)

## Introduction \#

At ClickHouse, we are passionate about supporting our ecosystem. This includes providing users with the widest possible range of choices when it comes to visualizing data. Each part of this blog series will explore an option for visualizing your data in ClickHouse: Grafana, Superset, and Metabase.

While each of these can be used with almost any type of data inserted into ClickHouse, they each have their respective strengths. We touch on when these might be appropriate, and each demonstrates features we find impressive.

Often a decision on visualization tooling comes down to a specific feature set applicable to your data type or simply a personal preference of your users. While we hope this post assists in any selection process you need to make, we encourage our users to try them! All of these tools are free to use, and trivial to get started with.

This post references datasets from our "Getting Data into ClickHouse" blog series[\[1]](https://clickhouse.com/blog/getting-data-into-clickhouse-part-1)[\[2]](https://clickhouse.com/blog/getting-data-into-clickhouse-part-2-json)[\[3]](https://clickhouse.com/blog/getting-data-into-clickhouse-part-3-s3) These datasets are available in our [play.clickhouse.com](https://play.clickhouse.com/play?user=play) environment in the `blogs` database. Users should be able to reproduce all examples using the `explorer` user (no password required).

## Grafana \#
