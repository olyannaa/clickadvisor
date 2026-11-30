---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Birds
topic: birds-in-the-cloud-clickhouse
ch_version_introduced: '52.2278'
last_updated: '2026-11-30'
chunk_index: 1
total_chunks_in_doc: 6
---

# Birds in the cloud \| ClickHouse

\[{"@context":"https://schema.org","@type":"BlogPosting","headline":"Birds in the cloud","description":"ClickHouse handles 1\.5B bird observations with ease. Alexey Milovidov shows how to go from raw data to interactive maps, with full pipeline and best practices.","publisher":{"@type":"Organization","@id":"https://clickhouse.com/\#organization","name":"ClickHouse","url":"https://clickhouse.com/","logo":{"@type":"ImageObject","url":"https://clickhouse.com/\_next/static/immutable/media/icon1\.3b4swr1c2xvk2\.png"}},"datePublished":"2025\-06\-04T08:43:33\.540Z","dateModified":"2026\-03\-03T12:30:52\.305Z","image":"/uploads/Screenshot\_20250601\_183350\_1\_92693b2835\.png","author":{"@context":"https://schema.org","@type":"Person","name":"Alexey Milovidov","url":"https://clickhouse.com/authors/alexey\-milovidov","@id":"https://clickhouse.com/authors/alexey\-milovidov\#person","image":"/uploads/alexey\_milovidov\_0b4e074704\.webp"}}]\-\>Scroll to top\<\-Back- [Blog](/blog)
- /
- [Engineering](/blog?category=engineering)

Copy pageCopied!More actions- ![View as Markdown](/_next/static/immutable/media/icon-markdown.2-p3ljls89_ww.svg)**View as Markdown** Open this page in Markdown
- ![Open in ChatGPT](/_next/static/immutable/media/icon-chatgpt.0aw932qxrira1.svg)**Open in ChatGPT** Ask questions about this page
- ![Open in Claude](/_next/static/immutable/media/icon-claude.42qslf9ajhpwk.svg)**Open in Claude** Ask questions about this page
- ![Open in v0](/_next/static/immutable/media/icon-v0.0mczhus58alob.svg)**Open in v0** Ask questions about this page
# Birds in the cloud

![alexey-milovidov.webp](/_next/image?url=%2Fuploads%2Falexey_milovidov_0b4e074704.webp&w=96&q=75)[Alexey Milovidov](/authors/alexey-milovidov)Jun 4, 2025 · 9 minutes readI had never heard about birdwatching until the last day when I stumbled upon the Cornell Lab of Ornithology's [eBird project](https://science.ebird.org/en/use-ebird-data). It provides a dataset of bird observations worldwide, with 1\.5 billion records updated monthly.

I immediately loaded this dataset into my [visualization tool](https://adsb.exposed/?dataset=Birds&zoom=5&lat=52.2278&lng=5.0977). The [adsb.exposed](https://adsb.exposed/) website already contains a dataset of [air traffic](https://clickhouse.com/blog/interactive-visualization-analytics-adsb-flight-data-with-clickhouse) with over 130 billion records and a dataset of [Foursquare places](https://clickhouse.com/blog/fsq). There is certainly a larger number of birds than airplanes, but the dataset of bird observations is a hundred times smaller, so it is easy to load and analyze it.

[![Screenshot_20250510_040906.png](/_next/image?url=%2Fuploads%2FScreenshot_20250601_185629_ba64647feb.png&w=2048&q=75)](https://adsb.exposed/?dataset=Birds&zoom=5&lat=52.2278&lng=5.0977)

## Dataset \#

The dataset is located [here](https://hosted-datasets.gbif.org/eBird/2023-eBird-dwca-1.0.zip) in a zip file of 58 GB. It contains a CSV file of 440 GB in size.

### Download the dataset \#

```
1wget 'https://hosted-datasets.gbif.org/eBird/2023-eBird-dwca-1.0.zip'
```
Copy command
Analyzing local and external datasets is very convenient with [clickhouse\-local](https://clickhouse.com/blog/extracting-converting-querying-local-files-with-sql-clickhouse-local), a small command\-line tool that provides a full ClickHouse engine.

### Download clickhouse\-local \#

```
1curl https://clickhouse.com/ | sh
2sudo ./clickhouse install # or run it as ./clickhouse without installation
```
Copy command
### Let's preview the dataset structure \#

ClickHouse allows the processing of files inside archives without decompressing.

```
1DESCRIBE file('2023-eBird-dwca-1.0.zip :: *.csv');
```
Copy command
