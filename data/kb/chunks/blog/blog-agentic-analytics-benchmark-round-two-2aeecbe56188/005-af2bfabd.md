---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"The
topic: the-agentic-analytics-benchmark-round-two-gpt-6-claude-opus-5-5-claude-sonnet-5-5-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 5
total_chunks_in_doc: 8
---

moves a number, and GPT\-6 supports an "xhigh" effort that no model on the board has been run with. Until that sweep runs, "GPT\-6 at default effort" is the label for these rows. ### Claude Opus 5\.5 \#

Opus 5\.5 enters at 69\.7%, 2\.0 points above Opus 5 and within noise of it, level with Kimi K2\.6 and GPT\-6 Sol. Like Opus 5 it concluded on every question, with a slightly shorter loop: a median of 4 turns and 6 queries against 5 and 7\.

### Claude Sonnet 5\.5 \#

Sonnet 5\.5 is the most interesting of the five: accuracy moves a little and everything else moves a lot.

**Accuracy.** 68\.7% (138 of 201\) against 62\.2% for Sonnet 5\. Paired on the same questions it wins 31 and loses 18, a net of 13 at p of about 0\.09: directional, not significant. It ties GLM\-5\.2 and GPT\-6 Astra, one point above Opus 5 and one below Opus 5\.5\.

**Where the gain is.** On the 83 questions that need the dimensional CRM layer (dbt\_dds), Sonnet 5 scored 62\.7% and Sonnet 5\.5 scores 73\.5%; on the rest, 61\.9% against 65\.3%. The gain is on the multi\-hop questions, and not from finding the tables more often: both models discover the dimensional layer on about 89% of the questions that need it. It uses them better.

![](/_next/image?url=%2Fuploads%2Faab_followup_oct2026_image4_8e4a43abd1.png&w=2048&q=75)

*Pass rate at 60 turns on the 83 dimensional (dbt\_dds) questions against the 118 others, 34 models, with how often each model's SQL touched the dimensional layer at all. Every new row holds or gains on the dimensional questions except Opus 5\.5, which is 2 points lower there than on the rest.*

**Efficiency.** This is where we see the biggest improvement. Sonnet 5 hit the 60\-turn cap on 16 of 201 runs, so its pass rate sat 5 points below its rate on the runs it did conclude. Sonnet 5\.5 hit the cap zero times, at a mean of 3\.5 turns per question against 9\.1, a median of 13\.7 seconds per answer against 26, and $10\.39 for the full run at list price against $14\.40: about 5 cents a question against 7\.

![](/_next/image?url=%2Fuploads%2Faab_followup_oct2026_image3_32cff4638e.png&w=2048&q=75)
