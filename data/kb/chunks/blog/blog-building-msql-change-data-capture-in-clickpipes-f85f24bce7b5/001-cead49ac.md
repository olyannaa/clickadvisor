---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Under
topic: under-the-hood-building-mysql-change-data-capture-in-clickpipes-clickhouse
ch_version_introduced: '8.4'
last_updated: '2026-11-30'
chunk_index: 1
total_chunks_in_doc: 7
---

# Under the Hood: Building MySQL Change Data Capture in ClickPipes \| ClickHouse

\[{"@context":"https://schema.org","@type":"BlogPosting","headline":"Under the Hood: Building MySQL Change Data Capture in ClickPipes","description":"CDC is a critical pattern in modern data architectures that require real\-time data integration. In this deep dive, we'll explore how ClickPipes implements CDC for MySQL databases.","publisher":{"@type":"Organization","@id":"https://clickhouse.com/\#organization","name":"ClickHouse","url":"https://clickhouse.com/","logo":{"@type":"ImageObject","url":"https://clickhouse.com/\_next/static/immutable/media/icon1\.3b4swr1c2xvk2\.png"}},"datePublished":"2025\-05\-13T15:31:24\.035Z","dateModified":"2026\-03\-03T12:30:48\.101Z","image":"/uploads/442910072\_07ca34ce\_c908\_47c8\_8688\_16254fd3ab6d\_d3069a020d.png","author":{"@context":"https://schema.org","@type":"Person","name":"Kaushik Iska, Philip Dubé"}}]\-\>Scroll to top\<\-Back- [Blog](/blog)
- /
- [Engineering](/blog?category=engineering)

Copy pageCopied!More actions- ![View as Markdown](/_next/static/immutable/media/icon-markdown.2-p3ljls89_ww.svg)**View as Markdown** Open this page in Markdown
- ![Open in ChatGPT](/_next/static/immutable/media/icon-chatgpt.0aw932qxrira1.svg)**Open in ChatGPT** Ask questions about this page
- ![Open in Claude](/_next/static/immutable/media/icon-claude.42qslf9ajhpwk.svg)**Open in Claude** Ask questions about this page
- ![Open in v0](/_next/static/immutable/media/icon-v0.0mczhus58alob.svg)**Open in v0** Ask questions about this page
# Under the Hood: Building MySQL Change Data Capture in ClickPipes

Kaushik Iska, Philip DubéMay 13, 2025 · 10 minutes read## **Introduction** \#

Change Data Capture (CDC) is a critical pattern in modern data architectures that require real\-time data integration. In this technical deep dive, we'll explore how ClickPipes—the native data integration solution in ClickHouse Cloud—implements CDC for MySQL databases. This article presents the internals of our MySQL CDC implementation for engineers and architects who want to understand the mechanisms that power reliable, high\-performance database replication.

## **MySQL Replication Fundamentals** \#

Let’s start by going over the fundamentals of replication in MySQL.

### **Binary Logs: The Foundation of MySQL CDC** \#

MySQL's binary log (binlog) is the cornerstone of its replication architecture. It records all changes to database data and structure sequentially, as shown in the diagram below:

![01.png](/_next/image?url=%2Fuploads%2F01_a677bd56ca.png&w=2048&q=75)

The binary log contains events representing:

- Data manipulation (INSERT, UPDATE, DELETE)
- Data definition (CREATE, ALTER, DROP)
- Transaction boundaries (BEGIN, COMMIT, ROLLBACK)

Each binary log event has an event header with metadata (timestamp, server ID, etc.) and an event body with the actual change data.

### **Binary Log Formats** \#

MySQL offers three binlog formats:

1. **STATEMENT**: Logs SQL statements
	- Small log size
	- Non\-deterministic functions may cause replication issues
	- Not suitable for CDC
2. **ROW**: Logs changed rows
	- Records before/after images of changed rows
	- Highest fidelity but larger log size
	- **Required for CDC**
3. **MIXED**: Uses STATEMENT by default, switches to ROW when needed
	- Not suitable for CDC

**Prerequisite — binlog\_row\_image \= FULL**
