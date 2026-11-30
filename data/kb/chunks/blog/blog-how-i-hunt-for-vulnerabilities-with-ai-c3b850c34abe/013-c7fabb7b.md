---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"How
topic: how-i-hunt-for-vulnerabilities-with-ai-clickhouse
ch_version_introduced: '3.9'
last_updated: '2026-11-30'
chunk_index: 13
total_chunks_in_doc: 19
---

and an `ioctl`. The result is a kernel-stack read primitive triggered each time userspace reads the endpoint summary for an adversary-controlled USB device — no privilege required beyond plugging in the device. ``` Copy command## Reducing noise \#

I would like to share a few tricks that helped to save time and to avoid dead ends. I learned these tricks by observing the work of the agent long enough.

### Deleting agent instructions \#

The ClickHouse source code contains markdown files like **.github/copilot\-instructions.md** and others that serve as instructions for AI. These instructions are useful if you’re developing ClickHouse, but having these files inside the worktree means our agent could potentially inherit instructions that are not relevant for our security research.

I typically delete:

- .claude
- .cursor
- .github
- AGENTS.md

### Deleting other files \#

The ClickHouse codebase contains test folders, configurations and utilities. I noticed a few times that Copilot explored these parts of the codebase and reported false positives.

Copilot suggested that I can use [clickhouse\-local](https://clickhouse.com/docs/operations/utilities/clickhouse-local) in order to run a query that will allow me later to get an RCE but this was a hallucination because **clickhouse\-local** is a program that we run from the command line where ClickHouse server is being hosted and the fact that we can run commands via clickhouse\-local means that we must have already gained control over the ClickHouse.

That’s why usually I delete the following folders:

- benchmark
- ci
- cmake
- docker
- docs
- packages
- programs
- tests
- utils

### **Temporary local patches** \#

Over time I noticed the agent finding the same things over and over again. For example the ClickHouse url() function was flagged confidently that it can be used for an SSRF attack or that a given function is vulnerable to buffer overflow but in reality this was a false positive because the function was well protected and never accepted user input.
