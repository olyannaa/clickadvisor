---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"State
topic: state-of-geospatial-in-clickhouse-in-march-2026-clickhouse
ch_version_introduced: '20.1'
last_updated: '2026-11-30'
chunk_index: 4
total_chunks_in_doc: 23
---

You can cast any concrete type to `Geometry` and extract it back using dot notation: ``` 1SELECT 2 (51.5, -0.12)::Point AS point, toTypeName(point), 3 point::Geometry AS geom, toTypeName(geom), 4 geom.Point AS point2, toTypeName(point2) 5FORMAT Vertical; ``` Copy command

```
1Row 1:
2──────
3point:              (51.5,-0.12)
4toTypeName(point):  Point
5geom:               (51.5,-0.12)
6toTypeName(geom):   Geometry
7point2:             (51.5,-0.12)
8toTypeName(point2): Nullable(Point)
```
Copy command
Dot notation returns `Nullable(T)` rather than `T` \- because in a real table, a given row might hold a `Polygon` or `LineString` instead of a `Point`, in which case `geom.Point` would be `NULL`. If we need a plain `Point`, we can cast with `::Point` to strip the `Nullable`:

```
1SELECT
2    (51.5, -0.12)::Point AS point, toTypeName(point),
3    point::Geometry AS geom, toTypeName(geom),
4    geom.Point::Point AS point2, toTypeName(point2)
5FORMAT Vertical;
```
Copy command

```
1Row 1:
2──────
3point:              (51.5,-0.12)
4toTypeName(point):  Point
5geom:               (51.5,-0.12)
6toTypeName(geom):   Geometry
7point2:             (51.5,-0.12)
8toTypeName(point2): Point
```
Copy command
Let's have a look at an example. The following table has a `Geometry` column:

```
1CREATE TABLE geo (
2    id UInt32, 
3    geom Geometry
4)
5ORDER BY id;
```
Copy command
We can ingest various geospatial values into the table using their underlying primitive representations \- a tuple for a `Point`, an array of tuples for a `LineString`, an array of rings for a `Polygon`:

```
1-- a Point
2INSERT INTO geo VALUES (1, (51.5, -0.12));
3
4-- a LineString
5INSERT INTO geo VALUES (3, [(0,0),(1,1),(2,0)]);
6
7-- a Polygon
8INSERT INTO geo VALUES (2, [[(0,0),(1,0),(1,1),(0,1),(0,0)]]);
```
Copy command
Because `Geometry` is a [`Variant`](https://clickhouse.com/docs/sql-reference/data-types/variant), you can inspect and extract the underlying type at query time. [`variantType`](https://clickhouse.com/docs/sql-reference/data-types/variant) returns the concrete type of each row, and dot notation (e.g. `geom.Polygon`, `geom.LineString`) extracts the value as that specific subtype \- returning an empty value if the row holds a different type:

```
1SELECT geom, toTypeName(geom), variantType(geom), 
2       geom.Polygon, geom.LineString, geom.Point
3FROM geo;
```
Copy command

```
1Row 1:
2──────
3geom:              [[(0,0),(1,0),(1,1),(0,1),(0,0)]]
4toTypeName(geom):  Geometry
5variantType(geom): Polygon
6geom.Polygon:      [[(0,0),(1,0),(1,1),(0,1),(0,0)]]
7geom.LineString:   []
8geom.Point:        ᴺᵁᴸᴸ
9
10Row 2:
11──────
12geom:              (51.5,-0.12)
13toTypeName(geom):  Geometry
14variantType(geom): Point
15geom.Polygon:      []
16geom.LineString:   []
17geom.Point:        (51.5,-0.12)
18
19Row 3:
20──────
21geom:              [(0,0),(1,1),(2,0)]
22toTypeName(geom):  Geometry
23variantType(geom): LineString
24geom.Polygon:      []
25geom.LineString:   [(0,0),(1,1),(2,0)]
26geom.Point:        ᴺᵁᴸᴸ
```
Copy command
## Ingesting geospatial data via WKT \#
