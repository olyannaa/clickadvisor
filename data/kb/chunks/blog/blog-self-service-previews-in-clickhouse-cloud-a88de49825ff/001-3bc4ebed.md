---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"SET
topic: set-allow-preview-features-1-self-service-previews-in-clickhouse-cloud-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 1
total_chunks_in_doc: 4
---

# SET allow\_preview\_features \= 1: Self\-service previews in ClickHouse Cloud \| ClickHouse

\[{"@context":"https://schema.org","@type":"BlogPosting","headline":"SET allow\_preview\_features \= 1: Self\-service previews in ClickHouse Cloud","description":"ClickHouse Cloud now has a Previews page where anyone can discover preview features, enable some themselves, join waitlists for others, and send feedback, with API support for automation.","publisher":{"@type":"Organization","@id":"https://clickhouse.com/\#organization","name":"ClickHouse","url":"https://clickhouse.com/","logo":{"@type":"ImageObject","url":"https://clickhouse.com/\_next/static/immutable/media/icon1\.3b4swr1c2xvk2\.png"}},"datePublished":"2026\-11\-13T09:32:01\.993Z","dateModified":"2026\-11\-13T09:32:01\.896Z","image":"/uploads/preview\_features\_nov2026\_banner\_0f14a41e64\.jpg","author":{"@context":"https://schema.org","@type":"Person","name":"Amy Chen","url":"https://clickhouse.com/authors/amy\-chen","@id":"https://clickhouse.com/authors/amy\-chen\#person","image":"/uploads/T02\_EM\_6\_F031\_P\_U0\_A0\_NDKA\_733\_20c6d25c254b\_512\_4fefb1f6af.png","jobTitle":"Senior Product Manager"}}]\-\>Scroll to top\<\-Back- [Blog](/blog)
- /
- [Product](/blog?category=product)

Copy pageCopied!More actions- ![View as Markdown](/_next/static/immutable/media/icon-markdown.2-p3ljls89_ww.svg)**View as Markdown** Open this page in Markdown
- ![Open in ChatGPT](/_next/static/immutable/media/icon-chatgpt.0aw932qxrira1.svg)**Open in ChatGPT** Ask questions about this page
- ![Open in Claude](/_next/static/immutable/media/icon-claude.42qslf9ajhpwk.svg)**Open in Claude** Ask questions about this page
- ![Open in v0](/_next/static/immutable/media/icon-v0.0mczhus58alob.svg)**Open in v0** Ask questions about this page
# SET allow\_preview\_features \= 1: Self\-service previews in ClickHouse Cloud

![t02em6f031p u0a0ndka733 20c6d25c254b 512](/_next/image?url=%2Fuploads%2FT02_EM_6_F031_P_U0_A0_NDKA_733_20c6d25c254b_512_4fefb1f6af.png&w=96&q=75)[Amy Chen](/authors/amy-chen)Nov 13, 2026 · 6 minutes readIf you've been around the ClickHouse community for a while, you know that we ship fast. But all that speed comes with a side effect. It can be easy to miss things. And often the newest stuff is the easiest to miss. Historically, our preview Cloud features have lived behind a velvet rope, and to get in, you had to know a guy. Maybe your account team mentioned it on a call. Maybe you said the magic words in a support ticket. Whatever it may be, it caused unnecessary friction. And as a product manager, user feedback is priceless, so the more we can get, the better.

We also know that you, as a ClickHouse user, want to be the most innovative AND want access to all the toys. So today, we are democratizing access.

We're rolling out **Self\-Service Previews** in ClickHouse Cloud: one page in the console where *everyone* can see what's in preview. This will be your place to see what previews are available and ready for either self\-service enablement or need a waitlist signup. No guy required.

## Previews \#

Longtime ClickHouse users know that we have these magical settings that start with `allow_experimental_*` that give you access to new features that are usable but might need some more finesse.

Previews are the same idea for ClickHouse Cloud: features that are built and ready for feedback but not quite ready to be enabled by default.

On the Previews page, every preview comes in one of two flavors:
