---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"ClickStack
topic: clickstack-and-hud-bring-runtime-intelligence-to-ai-powered-development-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 1
total_chunks_in_doc: 5
---

# ClickStack and Hud bring runtime intelligence to AI\-powered development \| ClickHouse

\[{"@context":"https://schema.org","@type":"BlogPosting","headline":"ClickStack and Hud bring runtime intelligence to AI\-powered development","description":"ClickStack and Hud now share trace IDs, pairing service\-level observability with function\-level runtime forensics so coding agents can assess risky changes before they ship, catch regressions right after deploy, and fix them with real production context.","publisher":{"@type":"Organization","@id":"https://clickhouse.com/\#organization","name":"ClickHouse","url":"https://clickhouse.com/","logo":{"@type":"ImageObject","url":"https://clickhouse.com/\_next/static/immutable/media/icon1\.3b4swr1c2xvk2\.png"}},"datePublished":"2026\-08\-13T12:53:04\.085Z","dateModified":"2026\-08\-13T12:53:03\.955Z","image":"/uploads/Blog\_Click\_House\_and\_Hud\_partner\_to\_bring\_runtime\_intelligence\_to\_the\_AI\_powered\_development\_68dfd64e46\.jpg","author":{"@context":"https://schema.org","@type":"Person","name":"May Walter, Hud.io"}}]\-\>Scroll to top\<\-Back- [Blog](/blog)
- /
- [Engineering](/blog?category=engineering)

Copy pageCopied!More actions- ![View as Markdown](/_next/static/immutable/media/icon-markdown.2-p3ljls89_ww.svg)**View as Markdown** Open this page in Markdown
- ![Open in ChatGPT](/_next/static/immutable/media/icon-chatgpt.0aw932qxrira1.svg)**Open in ChatGPT** Ask questions about this page
- ![Open in Claude](/_next/static/immutable/media/icon-claude.42qslf9ajhpwk.svg)**Open in Claude** Ask questions about this page
- ![Open in v0](/_next/static/immutable/media/icon-v0.0mczhus58alob.svg)**Open in v0** Ask questions about this page
# ClickStack and Hud bring runtime intelligence to AI\-powered development

![may walter](/_next/image?url=%2Fuploads%2FMay_Walter_936804637e.jpg&w=96&q=75)May Walter, Hud.ioAug 13, 2026 · 8 minutes readAI now generates or assists with [42% of the code developers ship, and that share is expected to reach 65% by 2027](https://www.sonarsource.com/blog/state-of-code-developer-survey-report-the-current-reality-of-ai-coding/). ClickHouse, via its open source observability stack ClickStack, tells teams when and where something broke. Hud’s runtime code sensor tells them why, how to fix it, and whether a risky change should be allowed into production in the first place.

Today, ClickHouse and Hud are announcing an integration that closes the loop across the AI software development lifecycle. Coding agents can generate changes in minutes, but human review and traditional testing cannot always determine how those changes will behave in the real world.

The hard problem has moved: not producing code, but knowing which changes are safe to ship, detecting problems once they are live, and giving both engineers and agents enough context to resolve them quickly. Together, ClickStack and Hud provide the stack modern engineering teams need to build and ship with AI confidently, with ClickStack providing service\-level observability and Hud complementing it with the function\-level runtime context needed to identify issues in code before they reach production.

This post covers how AI\-forward engineering teams can implement this approach by connecting the ClickStack and Hud MCP servers to a single coding agent and using shared trace IDs to correlate service\-level observability with function\-level runtime context across pre\-deployment checks, release monitoring, and incident response.

## Two layers, stronger together \#

ClickStack and Hud operate at different layers, which is exactly why they work well together.
