---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Introducing
topic: introducing-agenthouse-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 1
total_chunks_in_doc: 4
---

# Introducing AgentHouse \| ClickHouse

\[{"@context":"https://schema.org","@type":"BlogPosting","headline":"Introducing AgentHouse","description":"Meet AgentHouse \- an interactive public demo that combines ClickHouse's real\-time analytics with Anthropic's LLM via the MCP server, built to showcase how anyone can talk to data using natural language.","publisher":{"@type":"Organization","@id":"https://clickhouse.com/\#organization","name":"ClickHouse","url":"https://clickhouse.com/","logo":{"@type":"ImageObject","url":"https://clickhouse.com/\_next/static/immutable/media/icon1\.3b4swr1c2xvk2\.png"}},"datePublished":"2026\-07\-28T16:05:36\.480Z","dateModified":"2026\-07\-28T16:05:36\.452Z","image":"/uploads/Blog\_Introducing\_Agent\_House\_202504\_FNL\_faff69\_99ebfb4949\.png","author":{"@context":"https://schema.org","@type":"Person","name":"Dmitry Pavlov","url":"https://clickhouse.com/authors/dmitry\-pavlov","@id":"https://clickhouse.com/authors/dmitry\-pavlov\#person","image":"/uploads/dmitry\_03503caafa.jpg"}}]\-\>Scroll to top\<\-Back- [Blog](/blog)
- /
- [Engineering](/blog?category=engineering)

Copy pageCopied!More actions- ![View as Markdown](/_next/static/immutable/media/icon-markdown.2-p3ljls89_ww.svg)**View as Markdown** Open this page in Markdown
- ![Open in ChatGPT](/_next/static/immutable/media/icon-chatgpt.0aw932qxrira1.svg)**Open in ChatGPT** Ask questions about this page
- ![Open in Claude](/_next/static/immutable/media/icon-claude.42qslf9ajhpwk.svg)**Open in Claude** Ask questions about this page
- ![Open in v0](/_next/static/immutable/media/icon-v0.0mczhus58alob.svg)**Open in v0** Ask questions about this page
# Introducing AgentHouse

![dmitry](/_next/image?url=%2Fuploads%2Fdmitry_03503caafa.jpg&w=96&q=75)[Dmitry Pavlov](/authors/dmitry-pavlov)Apr 24, 2025 · 6 minutes read![Blog_IntroducingAgentHouse_202504_FNL.png](/_next/image?url=%2Fuploads%2FBlog_Introducing_Agent_House_202504_FNL_0639a4c186.png&w=2048&q=75)

## Introducing AgentHouse \#

A few weeks after Anthropic released its [MCP protocol](https://docs.anthropic.com/en/docs/agents-and-tools/mcp) in 2024, the ClickHouse integrations team showed a small internal demo of Anthropic’s Sonnet model accessing a ClickHouse database. It was a very basic integration involving running a simple query against random data and getting a result to the LLM.

As an internal DWH team lead at ClickHouse, once I saw the demo, I immediately wanted to have this in [my Data Warehouse](https://clickhouse.com/blog/building-a-data-warehouse-with-clickhouse). I want my lovely internal users (sales, ops, product, finance, and engineering teams at ClickHouse) to be able to talk to the data instead of using the traditional BI tool or running queries.

Two months later, we launched Dwaine (Data Warehouse AI Natural Expert) \- an internal LLM that helps internal users answer their questions based on data. What is our revenue? What is this customer doing? What problems do our customers face right now? How many visitors do we have on our website, and what is our conversion rate? Dwaine dramatically helped our internal users to get those and other insights. You may have seen my [small personal article in LinkedIn](https://www.linkedin.com/pulse/bi-dead-change-my-mind-dmitry-pavlov-2otae).

After I described this experience, many people reached out to me and asked for a demo. I demonstrated Dwaine to a few friends and partners, but though they were super excited, I felt they could not experience its full potential as they could not talk to Dwaine by themselves because it worked with confidential information.

This is how AgentHouse, available at [llm.clickhouse.com](https://llm.clickhouse.com), was built. But let him introduce himself :) All further text is written by the AgentHouse LLM.

## Hi, I’m AgentHouse! \#
