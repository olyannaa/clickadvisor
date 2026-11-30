---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"ClickHouse
topic: clickhouse-is-data-lake-ready-clickhouse
ch_version_introduced: '0.5'
last_updated: '2026-11-30'
chunk_index: 9
total_chunks_in_doc: 12
---

then, we can write some queries against it: ``` 1SELECT 2 toHour(pickup_datetime) AS hour, 3 avg(trip_distance) AS avg_distance, 4 avg(total_amount) AS avg_fare, 5 count() AS trips 6FROM nyc_taxi 7GROUP BY hour 8ORDER BY hour ASC; ``` Copy command

```
1┌─hour─┬───────avg_distance─┬───────────avg_fare─┬────trips─┐
2│    0 │  8.111754213915164 │ 15.526378625225163 │ 47880888 │ -- 47.88 million
3│    1 │  6.785222437788446 │ 15.052749704027802 │ 34934869 │ -- 34.93 million
4│    2 │  7.407750625736156 │  14.76697933689647 │ 25650987 │ -- 25.65 million
5│    3 │  7.657523650630094 │ 15.283234402593072 │ 18652780 │ -- 18.65 million
6│    4 │   9.31540622346101 │ 17.573114561330925 │ 13776900 │ -- 13.78 million
7│    5 │ 11.588025098571462 │ 19.706420763167998 │ 12637532 │ -- 12.64 million
8│    6 │  9.745398309303608 │  15.61424064665526 │ 27208315 │ -- 27.21 million
9│    7 │  5.029114605823485 │ 14.334673041209152 │ 46858474 │ -- 46.86 million
10│    8 │  5.997686015180531 │ 14.345667705243487 │ 58135645 │ -- 58.14 million
11│    9 │ 6.3355125177348155 │ 14.340152953723262 │ 60083794 │ -- 60.08 million
12│   10 │  4.418390507581312 │ 14.416366144054908 │ 59271469 │ -- 59.27 million
13│   11 │  5.419518100945745 │  14.62377920076008 │ 61551480 │ -- 61.55 million
14│   12 │  6.216885853896169 │ 14.697381827240532 │ 64966072 │ -- 64.97 million
15│   13 │  5.475978455895815 │ 15.154941814778102 │ 64817919 │ -- 64.82 million
16│   14 │  6.652825409842271 │ 15.684872166503094 │ 67360670 │ -- 67.36 million
17│   15 │  6.423309499236642 │ 15.801439058909274 │ 64772331 │ -- 64.77 million
18│   16 │  6.299770010900412 │  16.67369163194398 │ 56957482 │ -- 56.96 million
19│   17 │   4.95315626472069 │ 16.038749112293292 │ 67184352 │ -- 67.18 million
20│   18 │  4.456214572757751 │ 15.188949293837657 │ 79296851 │ -- 79.30 million
21│   19 │  5.145068671830865 │ 14.685932167610192 │ 80469021 │ -- 80.47 million
22│   20 │  4.601634515827461 │   14.8398186781247 │ 75007166 │ -- 75.01 million
23│   21 │  5.646558343981034 │ 15.039326033758444 │ 73539351 │ -- 73.54 million
24│   22 │   6.50326126765614 │ 15.357166060024737 │ 70622385 │ -- 70.62 million
25│   23 │ 6.2432607112900405 │ 15.618929242378396 │ 61432633 │ -- 61.43 million
26└──────┴────────────────────┴────────────────────┴──────────┘
27
2824 rows in set. Elapsed: 13.578 sec. Processed 1.29 billion rows, 31.03 GB (95.23 million rows/s., 2.29 GB/s.)
29Peak memory usage: 26.40 MiB.
```
Copy command
If you want to run through this comparison yourself, head over to our [getting started guide](https://clickhouse.com/docs/use-cases/data-lake/getting-started) to run through this yourself.
