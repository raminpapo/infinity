# Keywords Index: cached_tensor_scan.slt

**Source:** `test/sql/dql/result_cache/cached_tensor_scan.slt`
**Total Keywords:** 62

---


## B

### `BigInt`

```
    - index filter: None
    - leftover filter: 10 > CAST(num (#0) AS BigInt)
    - output columns: [num, title, __score, __rowid]
```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `body`

```
statement ok
CREATE TABLE cached_tensor_scan (title VARCHAR, num INT, t TENSOR(FLOAT, 4), body VARCHAR);

```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)


## C

### `CAST`

```
    - index filter: None
    - leftover filter: 10 > CAST(num (#0) AS BigInt)
    - output columns: [num, title, __score, __rowid]
```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `COPY`

```
statement ok
COPY cached_tensor_scan FROM '/var/infinity/test_data/tensor_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE cached_tensor_scan (title VARCHAR, num INT, t TENSOR(FLOAT, 4), body VARCHAR);

```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `CSV`

```
statement ok
COPY cached_tensor_scan FROM '/var/infinity/test_data/tensor_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `cache`

```
statement ok
DROP TABLE IF EXISTS cached_tensor_scan;

```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `cached_tensor_scan`

```
statement ok
DROP TABLE IF EXISTS cached_tensor_scan;

```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `columns`

```
    - leftover filter: None
    - output columns: [title, __score, __rowid]

```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `csv`

```
statement ok
COPY cached_tensor_scan FROM '/var/infinity/test_data/tensor_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)


## D

### `DELIMITER`

```
statement ok
COPY cached_tensor_scan FROM '/var/infinity/test_data/tensor_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS cached_tensor_scan;

```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `default_db`

```
 -> MatchTensorScan (2)
    - table name: cached_tensor_scan(default_db.cached_tensor_scan)
    - table index: #1
```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS cached_tensor_scan;

```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `EXPLAIN`

```
query I
EXPLAIN SELECT title, SCORE() FROM cached_tensor_scan SEARCH MATCH TENSOR (t, [0.0, -10.0, 0.0, 0.7, 9.2, 45.6, -55.8, 3.5], 'float', 'maxsim'...
```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `expression`

```
  - table index: #4
  - expressions: [title (#0), SCORE (#1)]
 -> MatchTensorScan (2)
```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `expressions`

```
  - table index: #4
  - expressions: [title (#0), SCORE (#1)]
 -> MatchTensorScan (2)
```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)


## F

### `FLOAT`

```
statement ok
CREATE TABLE cached_tensor_scan (title VARCHAR, num INT, t TENSOR(FLOAT, 4), body VARCHAR);

```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `FORMAT`

```
statement ok
COPY cached_tensor_scan FROM '/var/infinity/test_data/tensor_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `FROM`

```
statement ok
COPY cached_tensor_scan FROM '/var/infinity/test_data/tensor_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `filter`

```
    - Top N: 10
    - index filter: None
    - leftover filter: None
```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `float`

```
query I
EXPLAIN SELECT title, SCORE() FROM cached_tensor_scan SEARCH MATCH TENSOR (t, [0.0, -10.0, 0.0, 0.7, 9.2, 45.6, -55.8, 3.5], 'float', 'maxsim'...
```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)


## I

### `INT`

```
statement ok
CREATE TABLE cached_tensor_scan (title VARCHAR, num INT, t TENSOR(FLOAT, 4), body VARCHAR);

```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `index`

```
 PROJECT (3)
  - table index: #4
  - expressions: [title (#0), SCORE (#1)]
```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `infinity`

```
statement ok
COPY cached_tensor_scan FROM '/var/infinity/test_data/tensor_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)


## L

### `leftover`

```
    - index filter: None
    - leftover filter: None
    - output columns: [title, __score, __rowid]
```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)


## M

### `MATCH`

```
query I
EXPLAIN SELECT title, SCORE() FROM cached_tensor_scan SEARCH MATCH TENSOR (t, [0.0, -10.0, 0.0, 0.7, 9.2, 45.6, -55.8, 3.5], 'float', 'maxsim'...
```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `MAX_SIM`

```
    - table index: #1
    - MatchTensor expression: MATCH TENSOR (t, [[0,-10,0,0.7],[9.2,45.6,-55.8,3.5]], MAX_SIM)
    - Top N: 10
```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `MERGE`

```
  - expressions: [title (#0), SCORE (#1)]
 -> MERGE MatchTensor (5)
    - table name: cached_tensor_scan(default_db.cached_tensor_scan)
```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `MatchTensor`

```
  - expressions: [title (#0), SCORE (#1)]
 -> MatchTensorScan (2)
    - table name: cached_tensor_scan(default_db.cached_tensor_scan)
```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `MatchTensorScan`

```
  - expressions: [title (#0), SCORE (#1)]
 -> MatchTensorScan (2)
    - table name: cached_tensor_scan(default_db.cached_tensor_scan)
```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `maxsim`

```
statement ok
COPY cached_tensor_scan FROM '/var/infinity/test_data/tensor_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)


## N

### `None`

```
    - Top N: 10
    - index filter: None
    - leftover filter: None
```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `name`

```
 -> MatchTensorScan (2)
    - table name: cached_tensor_scan(default_db.cached_tensor_scan)
    - table index: #1
```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `num`

```
statement ok
CREATE TABLE cached_tensor_scan (title VARCHAR, num INT, t TENSOR(FLOAT, 4), body VARCHAR);

```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)


## O

### `output`

```
    - leftover filter: None
    - output columns: [title, __score, __rowid]

```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)


## P

### `PROJECT`

```
----
 PROJECT (3)
  - table index: #4
```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)


## Q

### `query`

```

query I
EXPLAIN SELECT title, SCORE() FROM cached_tensor_scan SEARCH MATCH TENSOR (t, [0.0, -10.0, 0.0, 0.7, 9.2, 45.6, -55.8, 3.5], 'float', 'maxsim...
```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)


## R

### `Read`

```
  - expressions: [title (#0), SCORE (#1)]
 -> Read cache (2)
    - table name: (default_db.cached_tensor_scan)
```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)


## S

### `SCORE`

```
query I
EXPLAIN SELECT title, SCORE() FROM cached_tensor_scan SEARCH MATCH TENSOR (t, [0.0, -10.0, 0.0, 0.7, 9.2, 45.6, -55.8, 3.5], 'float', 'maxsim'...
```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `SEARCH`

```
query I
EXPLAIN SELECT title, SCORE() FROM cached_tensor_scan SEARCH MATCH TENSOR (t, [0.0, -10.0, 0.0, 0.7, 9.2, 45.6, -55.8, 3.5], 'float', 'maxsim'...
```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `SELECT`

```
query I
EXPLAIN SELECT title, SCORE() FROM cached_tensor_scan SEARCH MATCH TENSOR (t, [0.0, -10.0, 0.0, 0.7, 9.2, 45.6, -55.8, 3.5], 'float', 'maxsim'...
```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `statement`

```
statement ok
DROP TABLE IF EXISTS cached_tensor_scan;
```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS cached_tensor_scan;

```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `TENSOR`

```
statement ok
CREATE TABLE cached_tensor_scan (title VARCHAR, num INT, t TENSOR(FLOAT, 4), body VARCHAR);

```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `Top`

```
    - MatchTensor expression: MATCH TENSOR (t, [[0,-10,0,0.7],[9.2,45.6,-55.8,3.5]], MAX_SIM)
    - Top N: 10
    - index filter: None
```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `table`

```
 PROJECT (3)
  - table index: #4
  - expressions: [title (#0), SCORE (#1)]
```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `tensor_maxsim`

```
statement ok
COPY cached_tensor_scan FROM '/var/infinity/test_data/tensor_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `test00`

```
test77 2.260000
test00 -5.190000
test44 -5.190000
```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `test11`

```
test44 -5.190000
test11 -9.660001

```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `test22`

```
----
test22 636.870056
test55 27.369999
```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `test33`

```
test66 11.910000
test33 3.620001
test77 2.260000
```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `test44`

```
test00 -5.190000
test44 -5.190000
test11 -9.660001
```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `test55`

```
test22 636.870056
test55 27.369999
test66 11.910000
```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `test66`

```
test55 27.369999
test66 11.910000
test33 3.620001
```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `test77`

```
test33 3.620001
test77 2.260000
test00 -5.190000
```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `test_data`

```
statement ok
COPY cached_tensor_scan FROM '/var/infinity/test_data/tensor_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `title`

```
statement ok
CREATE TABLE cached_tensor_scan (title VARCHAR, num INT, t TENSOR(FLOAT, 4), body VARCHAR);

```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)


## V

### `VARCHAR`

```
statement ok
CREATE TABLE cached_tensor_scan (title VARCHAR, num INT, t TENSOR(FLOAT, 4), body VARCHAR);

```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `var`

```
statement ok
COPY cached_tensor_scan FROM '/var/infinity/test_data/tensor_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)


## W

### `WHERE`

```
query I
EXPLAIN SELECT title, SCORE() FROM cached_tensor_scan SEARCH MATCH TENSOR (t, [0.0, -10.0, 0.0, 0.7, 9.2, 45.6, -55.8, 3.0], 'float', 'maxsim'...
```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)

### `WITH`

```
statement ok
COPY cached_tensor_scan FROM '/var/infinity/test_data/tensor_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](cached_tensor_scan_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
