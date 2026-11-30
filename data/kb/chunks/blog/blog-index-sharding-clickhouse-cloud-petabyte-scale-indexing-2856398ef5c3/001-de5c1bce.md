---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Index
topic: index-sharding-in-clickhouse-cloud-petabyte-scale-data-needs-petabyte-scale-indexing-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 1
total_chunks_in_doc: 14
---

# Index sharding in ClickHouse Cloud: Petabyte\-scale data needs petabyte\-scale indexing \| ClickHouse

\[{"@context":"https://schema.org","@type":"BlogPosting","headline":"Index sharding in ClickHouse Cloud: Petabyte\-scale data needs petabyte\-scale indexing","description":" ClickHouse Cloud now shards indexes across replicas, turning a fixed per\-node memory cost into a shared distributed resource. The result: lower memory usage, faster index analysis, and better performance for petabyte\-scale workloads. ","publisher":{"@type":"Organization","@id":"https://clickhouse.com/\#organization","name":"ClickHouse","url":"https://clickhouse.com/","logo":{"@type":"ImageObject","url":"https://clickhouse.com/\_next/static/immutable/media/icon1\.3b4swr1c2xvk2\.png"}},"datePublished":"2026\-04\-21T13:31:26\.465Z","dateModified":"2026\-04\-21T13:31:26\.347Z","image":"/uploads/Index\_sharding\_in\_Click\_House\_Cloud\_1608\_dcc456351a.jpg","author":{"@context":"https://schema.org","@type":"Person","name":"James Cunningham","url":"https://clickhouse.com/authors/jtcunning","@id":"https://clickhouse.com/authors/jtcunning\#person","image":"/uploads/IMG\_1444\_a6d52d269d.png","jobTitle":"Senior Product Manager"}}]\-\>Scroll to top\<\-Back- [Blog](/blog)
- /
- [Engineering](/blog?category=engineering)

Copy pageCopied!More actions- ![View as Markdown](/_next/static/immutable/media/icon-markdown.2-p3ljls89_ww.svg)**View as Markdown** Open this page in Markdown
- ![Open in ChatGPT](/_next/static/immutable/media/icon-chatgpt.0aw932qxrira1.svg)**Open in ChatGPT** Ask questions about this page
- ![Open in Claude](/_next/static/immutable/media/icon-claude.42qslf9ajhpwk.svg)**Open in Claude** Ask questions about this page
- ![Open in v0](/_next/static/immutable/media/icon-v0.0mczhus58alob.svg)**Open in v0** Ask questions about this page
# Index sharding in ClickHouse Cloud: Petabyte\-scale data needs petabyte\-scale indexing

![img 1444](/_next/image?url=%2Fuploads%2FIMG_1444_a6d52d269d.png&w=96&q=75)[James Cunningham](/authors/jtcunning)Apr 21, 2026 · 21 minutes read
/\* Expandable metric boxes \*/
details.metric\-box {
 background: \#2B2B2B;
 border\-radius: 12px;
 margin: 28px 0;
 padding: 0;
 color: \#E2E8F0;
 box\-shadow: 0 0 0 1px rgba(255,255,255,0\.05\), 0 4px 12px rgba(0,0,0,0\.2\);
 border\-left: 5px solid rgba(255, 255, 255, 0\.1\);
}

/\* Summary bar \*/
details.metric\-box summary {
 cursor: pointer;
 list\-style: none;
 padding: 16px 24px;
 font\-weight: 600;
 font\-size: 14px;
 letter\-spacing: 0\.3px;
 text\-transform: uppercase;
 color: \#E2E8F0;
 position: relative;
 transition: background 0\.2s;
}

details.metric\-box summary:hover {
 background: rgba(255,255,255,0\.05\);
}

/\* Rotating arrow \*/
details.metric\-box summary::after {
 content: "▶";
 position: absolute;
 right: 20px;
 transition: transform 0\.2s;
 font\-size: 12px;
 color: \#A0AEC0;
}

details.metric\-box\[open] summary::after {
 transform: rotate(90deg);
}

/\* Inner content \*/
details.metric\-box p {
 padding: 0 24px 12px 24px;
 margin: 0;
 font\-size: 15px;
 line\-height: 1\.55;
}

details.metric\-box .notes {
 margin: 12px 24px 16px 24px;
 padding: 10px 12px;
 background: rgba(255,255,255,0\.05\);
 border\-radius: 6px;
 font\-size: 14px;
}

details.metric\-box a { color: inherit; text\-decoration: none; }
details.metric\-box code {
 background: rgba(255,255,255,0\.06\);
 padding: 2px 5px;
 border\-radius: 4px;
 font\-family: ui\-monospace, SFMono\-Regular, monospace;
}

/\* Metrics table inside expandable boxes \*/
details.metric\-box.metrics .metric\-row {
 display: flex;
 padding: 6px 0;
 border\-bottom: 1px solid rgba(255,255,255,0\.05\);
 font\-size: 14px;
 margin: 0 24px;
}
details.metric\-box.metrics .metric\-row:last\-child { border\-bottom: none; }

details.metric\-box.metrics .metric\-label {
 width: 180px;
 text\-align: right;
 padding\-right: 16px;
 color: \#A0AEC0;
 flex\-shrink: 0;
}
details.metric\-box.metrics .metric\-value { flex: 1; }

> **TL;DR**  
> Index sharding distributes the analysis of primary and secondary indexes across replicas, freeing working memory for query execution and accelerating index analysis by up to 7\.7× in our tests on a 50 billion row table.
