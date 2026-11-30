---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Agentic
topic: agentic-coding-at-clickhouse-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 16
total_chunks_in_doc: 24
---

and then it [fixed the problem](https://github.com/ClickHouse/clickhouse-docs/pull/5326). (The question is \- why does it load 25 MB of JavaScript? If our docs were vibe\-coded, I would understand that, but they are not vibe\-coded. It is just how JavaScript is.)

Another example, a [task](https://github.com/ClickHouse/ClickHouse/issues/61563) open for two years that is a blocker for an important migration in the code \- it was not in progress during these two years, and it is, objectively, a very hard task \- just at the edge of the capabilities of current models. As I wanted to explore the limits, I asked both Claude Opus 4\.6 and GPT Codex 5\.3 to solve it. Opus 4\.6 [spent 3 days](https://github.com/ClickHouse/ClickHouse/pull/96491). Codex 5\.3 [spent one week](https://github.com/ClickHouse/ClickHouse/pull/96420). The intelligence level is very similar \- barely capable of solving. Then I asked my colleagues, what solution is better, and they said \- both are trash. Then I said that I bet they couldn't do better in one month without AI. They didn't take a bet and didn't solve it in a month either. But today we have a third solution from [Nikolai](https://github.com/ClickHouse/ClickHouse/pull/98884), combining both the engineering excellence and the power of the latest AI models.

![Screenshot_20260401_082108.png](/_next/image?url=%2Fuploads%2FScreenshot_20260401_082108_2b00f14dc9.png&w=2048&q=75)

### Accelerating feedback loops and lowering cross\-team communication \#

Cross\-team communication overhead is the main factor for slowdown in large organizations, because getting things done means getting aligned with more people, who are responsible for different parts of the problem space. What if every employee had a small team of engineers that they could magically bring on in the blink of an eye?

This is what coding agents give. Using a coding agent is equivalent to working with a team of 3 to 7 engineers, who never go on vacation, never sleep, and don't argue too much :)

Half true. Good engineers make sense, still.

## Usage recommendations \#

**AI is a tool of thought, not a replacement for thinking**. The safest way is to treat a coding agent as a tool, like your editor, or even like your keyboard. Use it to do what you want.

**AI is a multiplier \- good engineers will be good with AI, mediocre engineers will feel no difference, and bad engineers will do more harm**.
