---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Global
topic: global-weather-data-from-flying-airplanes-clickhouse
ch_version_introduced: '25.7'
last_updated: '2026-11-30'
chunk_index: 5
total_chunks_in_doc: 6
---

<https://earth.nullschool.net/> and it looked exactly as expected! Visualization of the wind across Europe during 25 days starting from Jan 1, 2025\. Each frame represents a 24\-hour sliding window, and frames advance by 6 hours. ## Bottom line \#

ADS\-B is a treasure trove of data, and it really shines when it is queryable in real\-time with ClickHouse.

Bonus: how to do video visualizations. Prepare a query [as follows](https://pastila.nl/?03f73efc/6e0a10a5586f9a049a6747c36feb7373#oCbctgncESvUFSUc8eteyg==). Copy it to adsb.exposed. Open the browser console. Copy and run the following snippet: `frame = 0; const id = setInterval(() => { query_elem.value = query_elem.value.replace(/(\d+) AS frame/,` ${frame} AS frame`); updateMap(); if (frame >= 100) { clearInterval(id) }; ++frame; }, 10000)`. The first run is needed to bring the images to the cache. After it finishes, replace the update interval to one second, start `recordmydesktop` and repeat the run. The generated video can be processed with ffmpeg as follows: `ffmpeg -y -i out.ogv -ss 4.5 -to 105 -filter:v "crop=2149:1218:893:666,thumbnail=15,setpts=0.1*PTS" -qscale:v 10 -an pressure.ogv`, where the time offsets are found manually by looking at the video, and crop frame is determined by taking a screenshot and using the selection tool in the graphic editor. The ffmpeg invocation is constructed by Claude.

[Get started](https://clickhouse.cloud/signUp?loc=blog-cta-footer&utm_source=clickhouse&utm_medium=web&utm_campaign=blog) with ClickHouse Cloud today and receive $300 in credits. At the end of your 30\-day trial, continue with a pay\-as\-you\-go plan, or [contact us](/company/contact?loc=blog-cta-footer) to learn more about our volume\-based discounts. Visit our [pricing page](/pricing?loc=blog-cta-header) for details.

### Get started today

Interested in seeing how ClickHouse works on your data? Get started with ClickHouse Cloud in minutes and receive $300 in free credits.

[Sign up](https://console.clickhouse.cloud/signUp?loc=blog-global-cta&utm_blogctaid=0)

---

Share this post

- Copy URL
- [![Y Combinator icon](/_next/static/immutable/media/ycombinator.37q2g-no9bowl.svg)](https://news.ycombinator.com/submitlink?u= "Share on Y Combinator")
- [![X icon](/_next/static/immutable/media/x.3nm91lx52ia7n.svg)](https://x.com/intent/tweet?text= "Share on X")
- [![Bluesky icon](/_next/static/immutable/media/bluesky.292c8t8kns7n1.svg)](https://bsky.app/intent/compose?text= "Share on Bluesky")
- [![Facebook icon](/_next/static/immutable/media/facebook.32ysyflv7kktz.svg)](https://www.facebook.com/sharer/sharer.php?u= "Share on Facebook")
- [![LinkedIn icon](/_next/static/immutable/media/linkedin.37911rnwi-sdg.svg)](https://www.linkedin.com/sharing/share-offsite/?url= "Share on LinkedIn")
### Subscribe to our newsletter

Stay informed on feature releases, product roadmap, support, and cloud offerings!

## Recent posts

[View all Blogs](/blog)![img 6403](/_next/image?url=%2Fuploads%2FIMG_6403_61a671fbea.png&w=750&q=75)Engineering### [Hints and hazards: pg\_plan\_advice in PG19](/blog/pg-plan-advice-postgresql-19)

Colton Shepard · Nov 25, 2026![how well is clickhouse tested thumbnail](/_next/image?url=%2Fuploads%2Fhow_well_is_clickhouse_tested_thumbnail_2be6121c7f.jpg&w=750&q=75)Engineering### [How well is ClickHouse tested? A detailed view of increasing our own coverage](/blog/how-well-is-clickhouse-tested)

Alexey Bakharev and James Cunningham · Nov 25, 2026![clickhouse security nov2026 banner](/_next/image?url=%2Fuploads%2Fclickhouse_security_nov2026_banner_b561b84619.jpg&w=750&q=75)Product### [What is ClickHouse Security? A technical overview of the agentic SIEM built on ClickHouse](/blog/clickhouse-security-agentic-siem-overview)
