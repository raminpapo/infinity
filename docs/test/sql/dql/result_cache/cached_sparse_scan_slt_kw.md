# Keywords Index: cached_sparse_scan.slt

**Source:** `test/sql/dql/result_cache/cached_sparse_scan.slt`
**Total Keywords:** 49

---


## C

### `COPY`

```
statement ok
COPY cached_sparse_scan FROM '/var/infinity/test_data/sparse_knn.csv' WITH (FORMAT CSV);

```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE cached_sparse_scan(col1 INT, col2 SPARSE(FLOAT,100));

```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)

### `CSV`

```
statement ok
COPY cached_sparse_scan FROM '/var/infinity/test_data/sparse_knn.csv' WITH (FORMAT CSV);

```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)

### `Cast`

```
    - table index: #1
    - MatchSparse expression: MATCH SPARSE (col2, [Cast([0:1.000000,20:2.000000,80:3.000000] AS Sparse(float,int8,100))], INNER_...
```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)

### `cache`

```
statement ok
DROP TABLE IF EXISTS cached_sparse_scan;

```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)

### `cached_sparse_scan`

```
statement ok
DROP TABLE IF EXISTS cached_sparse_scan;

```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)

### `col1`

```
statement ok
CREATE TABLE cached_sparse_scan(col1 INT, col2 SPARSE(FLOAT,100));

```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)

### `col2`

```
statement ok
CREATE TABLE cached_sparse_scan(col1 INT, col2 SPARSE(FLOAT,100));

```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)

### `columns`

```
    - table index: #1
    - output columns: [col1, __score, __rowid]

```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)

### `csv`

```
statement ok
COPY cached_sparse_scan FROM '/var/infinity/test_data/sparse_knn.csv' WITH (FORMAT CSV);

```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)


## D

### `DROP`

```
statement ok
DROP TABLE IF EXISTS cached_sparse_scan;

```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)

### `default_db`

```
 -> Read cache (2)
    - table name: (default_db.cached_sparse_scan)
    - output columns: [col1, __score, __rowid]
```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS cached_sparse_scan;

```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)

### `EXPLAIN`

```
query I
EXPLAIN SELECT col1 FROM cached_sparse_scan SEARCH MATCH SPARSE (col2, [0:1.0,20:2.0,80:3.0], 'ip', 3);
----
```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)

### `expression`

```
  - table index: #4
  - expressions: [col1 (#0)]
 -> MatchSparseScan (2)
```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)

### `expressions`

```
  - table index: #4
  - expressions: [col1 (#0)]
 -> MatchSparseScan (2)
```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)


## F

### `FLOAT`

```
statement ok
CREATE TABLE cached_sparse_scan(col1 INT, col2 SPARSE(FLOAT,100));

```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)

### `FORMAT`

```
statement ok
COPY cached_sparse_scan FROM '/var/infinity/test_data/sparse_knn.csv' WITH (FORMAT CSV);

```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)

### `FROM`

```
statement ok
COPY cached_sparse_scan FROM '/var/infinity/test_data/sparse_knn.csv' WITH (FORMAT CSV);

```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)

### `float`

```
    - table index: #1
    - MatchSparse expression: MATCH SPARSE (col2, [Cast([0:1.000000,20:2.000000,80:3.000000] AS Sparse(float,int8,100))], INNER_...
```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)


## I

### `INDEX`

```
    - table index: #1
    - MatchSparse expression: MATCH SPARSE (col2, [Cast([0:1.000000,20:2.000000,80:3.000000] AS Sparse(float,int8,100))], INNER_...
```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)

### `INNER_PRODUCT`

```
    - table index: #1
    - MatchSparse expression: MATCH SPARSE (col2, [Cast([0:1.000000,20:2.000000,80:3.000000] AS Sparse(float,int8,100))], INNER_...
```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)

### `INT`

```
statement ok
CREATE TABLE cached_sparse_scan(col1 INT, col2 SPARSE(FLOAT,100));

```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)

### `index`

```
 PROJECT (3)
  - table index: #4
  - expressions: [col1 (#0)]
```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)

### `infinity`

```
statement ok
COPY cached_sparse_scan FROM '/var/infinity/test_data/sparse_knn.csv' WITH (FORMAT CSV);

```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)

### `int8`

```
    - table index: #1
    - MatchSparse expression: MATCH SPARSE (col2, [Cast([0:1.000000,20:2.000000,80:3.000000] AS Sparse(float,int8,100))], INNER_...
```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)


## M

### `MATCH`

```
query I
EXPLAIN SELECT col1 FROM cached_sparse_scan SEARCH MATCH SPARSE (col2, [0:1.0,20:2.0,80:3.0], 'ip', 3);
----
```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)

### `MERGE`

```
  - expressions: [col1 (#0)]
 -> MERGE MatchSparse (5)
    - table name: cached_sparse_scan(default_db.cached_sparse_scan)
```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)

### `MatchSparse`

```
  - expressions: [col1 (#0)]
 -> MatchSparseScan (2)
    - table index: #1
```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)

### `MatchSparseScan`

```
  - expressions: [col1 (#0)]
 -> MatchSparseScan (2)
    - table index: #1
```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)


## N

### `name`

```
 -> Read cache (2)
    - table name: (default_db.cached_sparse_scan)
    - output columns: [col1, __score, __rowid]
```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)


## O

### `output`

```
    - table index: #1
    - output columns: [col1, __score, __rowid]

```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)


## P

### `PROJECT`

```
----
 PROJECT (3)
  - table index: #4
```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)


## Q

### `query`

```

query I
EXPLAIN SELECT col1 FROM cached_sparse_scan SEARCH MATCH SPARSE (col2, [0:1.0,20:2.0,80:3.0], 'ip', 3);
```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)


## R

### `Read`

```
  - expressions: [col1 (#0)]
 -> Read cache (2)
    - table name: (default_db.cached_sparse_scan)
```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)


## S

### `SEARCH`

```
query I
EXPLAIN SELECT col1 FROM cached_sparse_scan SEARCH MATCH SPARSE (col2, [0:1.0,20:2.0,80:3.0], 'ip', 3);
----
```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)

### `SELECT`

```
query I
EXPLAIN SELECT col1 FROM cached_sparse_scan SEARCH MATCH SPARSE (col2, [0:1.0,20:2.0,80:3.0], 'ip', 3);
----
```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)

### `SPARSE`

```
statement ok
CREATE TABLE cached_sparse_scan(col1 INT, col2 SPARSE(FLOAT,100));

```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)

### `Sparse`

```
  - expressions: [col1 (#0)]
 -> MatchSparseScan (2)
    - table index: #1
```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)

### `sparse_knn`

```
statement ok
COPY cached_sparse_scan FROM '/var/infinity/test_data/sparse_knn.csv' WITH (FORMAT CSV);

```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)

### `statement`

```
statement ok
DROP TABLE IF EXISTS cached_sparse_scan;
```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS cached_sparse_scan;

```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)

### `Top`

```
    - MatchSparse expression: MATCH SPARSE (col2, [Cast([0:1.000000,20:2.000000,80:3.000000] AS Sparse(float,int8,100))], INNER_PRODUCT, 3) WITH () US...
```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)

### `table`

```
 PROJECT (3)
  - table index: #4
  - expressions: [col1 (#0)]
```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)

### `test_data`

```
statement ok
COPY cached_sparse_scan FROM '/var/infinity/test_data/sparse_knn.csv' WITH (FORMAT CSV);

```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)


## U

### `USING`

```
    - table index: #1
    - MatchSparse expression: MATCH SPARSE (col2, [Cast([0:1.000000,20:2.000000,80:3.000000] AS Sparse(float,int8,100))], INNER_...
```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)


## V

### `var`

```
statement ok
COPY cached_sparse_scan FROM '/var/infinity/test_data/sparse_knn.csv' WITH (FORMAT CSV);

```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)


## W

### `WHERE`

```
query I
EXPLAIN SELECT col1 FROM cached_sparse_scan SEARCH MATCH SPARSE (col2, [0:1.0,20:2.0,80:3.0], 'ip', 3) WHERE col1 < 4;
----
```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)

### `WITH`

```
statement ok
COPY cached_sparse_scan FROM '/var/infinity/test_data/sparse_knn.csv' WITH (FORMAT CSV);

```

[↑ Back to docs](cached_sparse_scan_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
