---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"How
topic: how-to-scale-k-means-clustering-with-just-clickhouse-sql-clickhouse
ch_version_introduced: '0.6860357'
last_updated: '2026-11-30'
chunk_index: 14
total_chunks_in_doc: 18
---

\# If we select 5 as our value for K, the algorithm takes around 30 iterations and 20 seconds to converge on a 12 vCPU ClickHouse Cloud node. This approach considers all 3 million rows for each iteration.

```
1k=5
2initializing...OK
3Iteration 0
4Number changed cluster in first iteration: 421206
5Iteration 1, 2, 3, 4
6Number changed cluster in iteration 5: 87939
7Iteration 5, 6, 7, 8, 9
8Number changed cluster in iteration 10: 3610
9Iteration 10, 11, 12, 13, 14
10Number changed cluster in iteration 15: 1335
11Iteration 15, 16, 17, 18, 19
12Number changed cluster in iteration 20: 1104
13Iteration 20, 21, 22, 23, 24
14Number changed cluster in iteration 25: 390
15stopping as moved less than 1000 clusters in last iteration
16Execution time in seconds: 20.79200577735901
17D^2 error for 5: 33000373.34968858
```
Copy command
To visualize these clusters, we need to reduce the dimensionality. For this, we use [Principal Component Analysis (PCA)](https://en.wikipedia.org/wiki/Principal_component_analysis). We defer the implementation of PCA in SQL to another blog and just use Python with a sample of 10,000 random points. We can evaluate the effectiveness of PCA in capturing the essential properties of data by checking how much variance the principal components account for. 82% is less than the typically used threshold of 90%, but sufficient for an understanding of the effectiveness of our clustering:

```
1Explained variances of the 3 principal components: 0.824
```
Copy command
Using our 3 principal components, we can plot the same random 10,000 points and associate a color with each according to its cluster.

![kmeans_1.png](/_next/image?url=%2Fuploads%2Fkmeans_1_26cf9b1a0b.png&w=2048&q=75)

The PCA visualization of the clusters shows a dense plane across PC1 and PC3, neatly divided into four distinct clusters, suggesting constrained variance within these dimensions. Along the 2nd principal component (PC2\), the visualization becomes sparser, with a cluster (number 3\) that diverges from the main group and could be particularly interesting.
