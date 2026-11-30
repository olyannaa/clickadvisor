---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"What's
topic: what-s-new-in-clickhousectl-v0-6-0-clickhouse
ch_version_introduced: '203.0'
last_updated: '2026-11-30'
chunk_index: 1
total_chunks_in_doc: 17
---

# What's new in clickhousectl v0\.6\.0 \| ClickHouse

\[{"@context":"https://schema.org","@type":"BlogPosting","headline":"What's new in clickhousectl v0\.6\.0","description":"clickhousectl v0\.6\.0 finds projects the way Git does, connects to Cloud without a password, adds search, shell completions and feedback, and verifies every install.","publisher":{"@type":"Organization","@id":"https://clickhouse.com/\#organization","name":"ClickHouse","url":"https://clickhouse.com/","logo":{"@type":"ImageObject","url":"https://clickhouse.com/\_next/static/immutable/media/icon1\.3b4swr1c2xvk2\.png"}},"datePublished":"2026\-11\-19T19:41:35\.286Z","dateModified":"2026\-11\-19T19:41:35\.255Z","image":"/uploads/What\_s\_new\_in\_clickhousectl\_v0\_6\_0\_e73baf28fa.jpg","author":{"@context":"https://schema.org","@type":"Person","name":"Al Brown","url":"https://clickhouse.com/authors/al\-brown","@id":"https://clickhouse.com/authors/al\-brown\#person","image":"/uploads/al\_brown\_headshot\_09ae0cbce6\.jpg","jobTitle":"Product Manager at ClickHouse"}}]\-\>Scroll to top\<\-Back- [Blog](/blog)
- /
- [Product](/blog?category=product)

Copy pageCopied!More actions- ![View as Markdown](/_next/static/immutable/media/icon-markdown.2-p3ljls89_ww.svg)**View as Markdown** Open this page in Markdown
- ![Open in ChatGPT](/_next/static/immutable/media/icon-chatgpt.0aw932qxrira1.svg)**Open in ChatGPT** Ask questions about this page
- ![Open in Claude](/_next/static/immutable/media/icon-claude.42qslf9ajhpwk.svg)**Open in Claude** Ask questions about this page
- ![Open in v0](/_next/static/immutable/media/icon-v0.0mczhus58alob.svg)**Open in v0** Ask questions about this page
# What's new in clickhousectl v0\.6\.0

![Al Brown](/_next/image?url=%2Fuploads%2Fal_brown_headshot_09ae0cbce6.jpg&w=96&q=75)[Al Brown](/authors/al-brown)Nov 19, 2026 · 27 minutes read[`clickhousectl`](https://github.com/ClickHouse/clickhousectl) (`chctl`) is one CLI for ClickHouse and Postgres, both on your laptop and in ClickHouse Cloud. Locally it installs and switches ClickHouse versions, runs project\-scoped ClickHouse servers and Docker\-backed Postgres, and connects clients. In Cloud it covers the whole lifecycle of ClickHouse, ClickHouse Managed Postgres, ClickPipes, ClickStack, backups, keys and members.

[v0\.5\.0](https://clickhouse.com/blog/clickhousectl-v0-5-0) took UDFs from local to Cloud, added ClickHouse Managed Postgres observability and standardised the command surface. The highlights in v0\.6\.0:

- **Projects that work like Git**: run commands from any subdirectory of a project, pin the project root with an environment variable, and check server config into the repo.
- **Cloud connections without a password**: `cloud clickhouse client` signs you in through the browser, and `create --dotenv` writes the one\-time password to `.env` and keeps it out of the terminal.
- **`search`, shell completions and `feedback`**: find a command or flag by keyword, complete it with Tab, and tell us what the CLI couldn't do.
- **ClickHouse Managed Postgres**: the service is now GA, and the CLI adds Postgres 19, AWS PrivateLink endpoints, standby counts and deletion protection.
- **ClickPipes from discovery output**: `--columns-from` turns `schema-discover` output into a pipe's destination columns.
- **Verified installs**: the install script, `update`, and npm, check every download against the release's checksums. Install no longer relies on the GitHub API.

A few of these change existing behaviour, and OAuth logins saved by 0\.5\.x need one fresh login. See [the upgrade notes](#upgrade-notes).

If you already have it installed, update in place:

```
1clickhousectl update
```
Copy command
If not, install it using your favorite method below:
