# Keywords Index: cached_knn_scan.slt

**Source:** `test/sql/dql/result_cache/cached_knn_scan.slt`
**Total Keywords:** 51

---


## C

### `CONFIG`

```
statement ok
SET CONFIG result_cache "on";

```

[↑ Back to docs](cached_knn_scan_slt_docs.md)

### `COPY`

```
statement ok
COPY cached_knn_scan FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](cached_knn_scan_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE cached_knn_scan(c1 INT, c2 EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](cached_knn_scan_slt_docs.md)

### `CSV`

```
statement ok
COPY cached_knn_scan FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](cached_knn_scan_slt_docs.md)

### `cache`

```
statement ok
DROP TABLE IF EXISTS cached_knn_scan;

```

[↑ Back to docs](cached_knn_scan_slt_docs.md)

### `cached_knn_scan`

```
statement ok
DROP TABLE IF EXISTS cached_knn_scan;

```

[↑ Back to docs](cached_knn_scan_slt_docs.md)

### `columns`

```
      - query embedding: [0.3,0.3,0.2,0.2]
    - output columns: [c1, __score, __rowid]

```

[↑ Back to docs](cached_knn_scan_slt_docs.md)

### `csv`

```
statement ok
COPY cached_knn_scan FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](cached_knn_scan_slt_docs.md)


## D

### `DELIMITER`

```
statement ok
COPY cached_knn_scan FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](cached_knn_scan_slt_docs.md)

### `DISTANCE`

```
  - table index: #4
  - expressions: [c1 (#0), DISTANCE (#1)]
 -> KNN SCAN (2)
```

[↑ Back to docs](cached_knn_scan_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS cached_knn_scan;

```

[↑ Back to docs](cached_knn_scan_slt_docs.md)

### `Distance`

```
query I
EXPLAIN SELECT c1, Distance() FROM cached_knn_scan SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'l2', 3);
----
```

[↑ Back to docs](cached_knn_scan_slt_docs.md)

### `default_db`

```
 -> KNN SCAN (2)
    - table name: cached_knn_scan(default_db.cached_knn_scan)
    - table index: #4
```

[↑ Back to docs](cached_knn_scan_slt_docs.md)

### `dimension`

```
      - element type: FLOAT32
      - dimension: 4
      - distance type: L2
```

[↑ Back to docs](cached_knn_scan_slt_docs.md)

### `distance`

```
      - dimension: 4
      - distance type: L2
      - query embedding: [0.3,0.3,0.2,0.2]
```

[↑ Back to docs](cached_knn_scan_slt_docs.md)


## E

### `EMBEDDING`

```
statement ok
CREATE TABLE cached_knn_scan(c1 INT, c2 EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](cached_knn_scan_slt_docs.md)

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS cached_knn_scan;

```

[↑ Back to docs](cached_knn_scan_slt_docs.md)

### `EXPLAIN`

```
query I
EXPLAIN SELECT c1, Distance() FROM cached_knn_scan SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'l2', 3);
----
```

[↑ Back to docs](cached_knn_scan_slt_docs.md)

### `element`

```
    - embedding info: c2
      - element type: FLOAT32
      - dimension: 4
```

[↑ Back to docs](cached_knn_scan_slt_docs.md)

### `embedding`

```
statement ok
COPY cached_knn_scan FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](cached_knn_scan_slt_docs.md)

### `embedding_float_dim4`

```
statement ok
COPY cached_knn_scan FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](cached_knn_scan_slt_docs.md)

### `expressions`

```
  - table index: #4
  - expressions: [c1 (#0), DISTANCE (#1)]
 -> KNN SCAN (2)
```

[↑ Back to docs](cached_knn_scan_slt_docs.md)


## F

### `FLOAT`

```
statement ok
CREATE TABLE cached_knn_scan(c1 INT, c2 EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](cached_knn_scan_slt_docs.md)

### `FLOAT32`

```
    - embedding info: c2
      - element type: FLOAT32
      - dimension: 4
```

[↑ Back to docs](cached_knn_scan_slt_docs.md)

### `FORMAT`

```
statement ok
COPY cached_knn_scan FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](cached_knn_scan_slt_docs.md)

### `FROM`

```
statement ok
COPY cached_knn_scan FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](cached_knn_scan_slt_docs.md)

### `float`

```
statement ok
COPY cached_knn_scan FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](cached_knn_scan_slt_docs.md)


## I

### `INT`

```
statement ok
CREATE TABLE cached_knn_scan(c1 INT, c2 EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](cached_knn_scan_slt_docs.md)

### `index`

```
 PROJECT (3)
  - table index: #4
  - expressions: [c1 (#0), DISTANCE (#1)]
```

[↑ Back to docs](cached_knn_scan_slt_docs.md)

### `infinity`

```
statement ok
COPY cached_knn_scan FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](cached_knn_scan_slt_docs.md)

### `info`

```
    - table index: #4
    - embedding info: c2
      - element type: FLOAT32
```

[↑ Back to docs](cached_knn_scan_slt_docs.md)


## K

### `KNN`

```
  - expressions: [c1 (#0), DISTANCE (#1)]
 -> KNN SCAN (2)
    - table name: cached_knn_scan(default_db.cached_knn_scan)
```

[↑ Back to docs](cached_knn_scan_slt_docs.md)


## M

### `MATCH`

```
query I
EXPLAIN SELECT c1, Distance() FROM cached_knn_scan SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'l2', 3);
----
```

[↑ Back to docs](cached_knn_scan_slt_docs.md)


## N

### `name`

```
 -> KNN SCAN (2)
    - table name: cached_knn_scan(default_db.cached_knn_scan)
    - table index: #4
```

[↑ Back to docs](cached_knn_scan_slt_docs.md)


## O

### `output`

```
      - query embedding: [0.3,0.3,0.2,0.2]
    - output columns: [c1, __score, __rowid]

```

[↑ Back to docs](cached_knn_scan_slt_docs.md)


## P

### `PROJECT`

```
----
 PROJECT (3)
  - table index: #4
```

[↑ Back to docs](cached_knn_scan_slt_docs.md)


## Q

### `query`

```

query I
EXPLAIN SELECT c1, Distance() FROM cached_knn_scan SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'l2', 3);
```

[↑ Back to docs](cached_knn_scan_slt_docs.md)


## R

### `Read`

```
  - expressions: [c1 (#0), DISTANCE (#1)]
 -> Read cache (2)
    - table name: (default_db.cached_knn_scan)
```

[↑ Back to docs](cached_knn_scan_slt_docs.md)

### `result_cache`

```
statement ok
SET CONFIG result_cache "on";

```

[↑ Back to docs](cached_knn_scan_slt_docs.md)


## S

### `SCAN`

```
  - expressions: [c1 (#0), DISTANCE (#1)]
 -> KNN SCAN (2)
    - table name: cached_knn_scan(default_db.cached_knn_scan)
```

[↑ Back to docs](cached_knn_scan_slt_docs.md)

### `SEARCH`

```
query I
EXPLAIN SELECT c1, Distance() FROM cached_knn_scan SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'l2', 3);
----
```

[↑ Back to docs](cached_knn_scan_slt_docs.md)

### `SELECT`

```
query I
EXPLAIN SELECT c1, Distance() FROM cached_knn_scan SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'l2', 3);
----
```

[↑ Back to docs](cached_knn_scan_slt_docs.md)

### `SET`

```
statement ok
SET CONFIG result_cache "on";

```

[↑ Back to docs](cached_knn_scan_slt_docs.md)

### `statement`

```
statement ok
DROP TABLE IF EXISTS cached_knn_scan;
```

[↑ Back to docs](cached_knn_scan_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS cached_knn_scan;

```

[↑ Back to docs](cached_knn_scan_slt_docs.md)

### `table`

```
 PROJECT (3)
  - table index: #4
  - expressions: [c1 (#0), DISTANCE (#1)]
```

[↑ Back to docs](cached_knn_scan_slt_docs.md)

### `test_data`

```
statement ok
COPY cached_knn_scan FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](cached_knn_scan_slt_docs.md)

### `type`

```
    - embedding info: c2
      - element type: FLOAT32
      - dimension: 4
```

[↑ Back to docs](cached_knn_scan_slt_docs.md)


## V

### `VECTOR`

```
query I
EXPLAIN SELECT c1, Distance() FROM cached_knn_scan SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'l2', 3);
----
```

[↑ Back to docs](cached_knn_scan_slt_docs.md)

### `var`

```
statement ok
COPY cached_knn_scan FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](cached_knn_scan_slt_docs.md)


## W

### `WITH`

```
statement ok
COPY cached_knn_scan FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](cached_knn_scan_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
