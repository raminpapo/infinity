# Keywords Index: tensor_maxsim.slt

**Source:** `test/sql/dql/knn/tensor/tensor_maxsim.slt`
**Total Keywords:** 80

---


## B

### `BFLOAT16`

```
statement ok
CREATE TABLE sqllogic_tensor_maxsim (title VARCHAR, num INT, t TENSOR(BFLOAT16, 4), body VARCHAR);

```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `BigInt`

```
   - index filter: None
   - leftover filter: 10 > CAST(num (#0) AS BigInt)
   - output columns: [num, title, __score, __rowid]
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `bfloat16`

```
query I
SELECT title, SCORE() FROM sqllogic_tensor_maxsim SEARCH MATCH TENSOR (t, [0.0, -10.0, 0.0, 0.7, 9.2, 45.6, -55.8, 3.5], 'bfloat16', 'maxsim',...
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `blocks`

```

# two blocks
statement ok
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `body`

```
statement ok
CREATE TABLE sqllogic_tensor_maxsim (title VARCHAR, num INT, t TENSOR(FLOAT, 4), body VARCHAR);

```

[↑ Back to docs](tensor_maxsim_slt_docs.md)


## C

### `CAST`

```
   - index filter: None
   - leftover filter: 10 > CAST(num (#0) AS BigInt)
   - output columns: [num, title, __score, __rowid]
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `COPY`

```
statement ok
COPY sqllogic_tensor_maxsim FROM '/var/infinity/test_data/tensor_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE sqllogic_tensor_maxsim (title VARCHAR, num INT, t TENSOR(FLOAT, 4), body VARCHAR);

```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `CSV`

```
statement ok
COPY sqllogic_tensor_maxsim FROM '/var/infinity/test_data/tensor_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `Cleanup`

```

# Cleanup
statement ok
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `columns`

```
   - leftover filter: 10 > CAST(num (#0) AS BigInt)
   - output columns: [num, title, __score, __rowid]

```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `csv`

```
statement ok
COPY sqllogic_tensor_maxsim FROM '/var/infinity/test_data/tensor_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](tensor_maxsim_slt_docs.md)


## D

### `DELIMITER`

```
statement ok
COPY sqllogic_tensor_maxsim FROM '/var/infinity/test_data/tensor_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS sqllogic_tensor_maxsim;

```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `default`

```
-> MatchTensorScan (2)
   - table name: sqllogic_tensor_maxsim(default_db.sqllogic_tensor_maxsim)
   - table index: #1
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `default_db`

```
-> MatchTensorScan (2)
   - table name: sqllogic_tensor_maxsim(default_db.sqllogic_tensor_maxsim)
   - table index: #1
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `double`

```
query I
SELECT title, SCORE() FROM sqllogic_tensor_maxsim SEARCH MATCH TENSOR (t, [[0.0, -10.0, 0.0, 0.7], [9.2, 45.6, -55.8, 3.5]], 'double', 'maxsim...
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS sqllogic_tensor_maxsim;

```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `EXPLAIN`

```
query I
EXPLAIN SELECT title, SCORE() FROM sqllogic_tensor_maxsim SEARCH MATCH TENSOR (t, [0.0, -10.0, 0.0, 0.7, 9.2, 45.6, -55.8, 3.5], 'float', 'max...
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `expression`

```
 - table index: #4
 - expressions: [title (#1), SCORE (#2)]
-> MatchTensorScan (2)
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `expressions`

```
 - table index: #4
 - expressions: [title (#1), SCORE (#2)]
-> MatchTensorScan (2)
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)


## F

### `FLOAT`

```
statement ok
CREATE TABLE sqllogic_tensor_maxsim (title VARCHAR, num INT, t TENSOR(FLOAT, 4), body VARCHAR);

```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `FLOAT16`

```
statement ok
CREATE TABLE sqllogic_tensor_maxsim (title VARCHAR, num INT, t TENSOR(FLOAT16, 4), body VARCHAR);

```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `FORMAT`

```
statement ok
COPY sqllogic_tensor_maxsim FROM '/var/infinity/test_data/tensor_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `FROM`

```
statement ok
COPY sqllogic_tensor_maxsim FROM '/var/infinity/test_data/tensor_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `filter`

```
   - Top N: 10
   - index filter: None
   - leftover filter: 10 > CAST(num (#0) AS BigInt)
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `float`

```
query I
EXPLAIN SELECT title, SCORE() FROM sqllogic_tensor_maxsim SEARCH MATCH TENSOR (t, [0.0, -10.0, 0.0, 0.7, 9.2, 45.6, -55.8, 3.5], 'float', 'max...
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `float16`

```
query I
SELECT title, SCORE() FROM sqllogic_tensor_maxsim SEARCH MATCH TENSOR (t, [[0, -10, 0, 1], [9, 46, -56, 4]], 'float16', 'maxsim', '') WHERE 10...
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)


## I

### `INT`

```
statement ok
CREATE TABLE sqllogic_tensor_maxsim (title VARCHAR, num INT, t TENSOR(FLOAT, 4), body VARCHAR);

```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `index`

```
PROJECT (3)
 - table index: #4
 - expressions: [title (#1), SCORE (#2)]
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `infinity`

```
statement ok
COPY sqllogic_tensor_maxsim FROM '/var/infinity/test_data/tensor_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](tensor_maxsim_slt_docs.md)


## L

### `leftover`

```
   - index filter: None
   - leftover filter: 10 > CAST(num (#0) AS BigInt)
   - output columns: [num, title, __score, __rowid]
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)


## M

### `MATCH`

```
query I
EXPLAIN SELECT title, SCORE() FROM sqllogic_tensor_maxsim SEARCH MATCH TENSOR (t, [0.0, -10.0, 0.0, 0.7, 9.2, 45.6, -55.8, 3.5], 'float', 'max...
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `MAX_SIM`

```
   - table index: #1
   - MatchTensor expression: MATCH TENSOR (t, [[0,-10,0,0.7],[9.2,45.6,-55.8,3.5]], MAX_SIM)
   - Top N: 10
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `MERGE`

```
 - expressions: [title (#1), SCORE (#2)]
-> MERGE MatchTensor (5)
   - table name: sqllogic_tensor_maxsim(default_db.sqllogic_tensor_maxsim)
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `MatchTensor`

```
 - expressions: [title (#1), SCORE (#2)]
-> MatchTensorScan (2)
   - table name: sqllogic_tensor_maxsim(default_db.sqllogic_tensor_maxsim)
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `MatchTensorScan`

```
 - expressions: [title (#1), SCORE (#2)]
-> MatchTensorScan (2)
   - table name: sqllogic_tensor_maxsim(default_db.sqllogic_tensor_maxsim)
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `maxsim`

```
statement ok
DROP TABLE IF EXISTS sqllogic_tensor_maxsim;

```

[↑ Back to docs](tensor_maxsim_slt_docs.md)


## N

### `None`

```
   - Top N: 10
   - index filter: None
   - leftover filter: 10 > CAST(num (#0) AS BigInt)
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `name`

```
-> MatchTensorScan (2)
   - table name: sqllogic_tensor_maxsim(default_db.sqllogic_tensor_maxsim)
   - table index: #1
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `num`

```
statement ok
CREATE TABLE sqllogic_tensor_maxsim (title VARCHAR, num INT, t TENSOR(FLOAT, 4), body VARCHAR);

```

[↑ Back to docs](tensor_maxsim_slt_docs.md)


## O

### `off`

```
test11 4 [[0.2,0.1,0.3,0.4]] tree
test22 6 [[0.3,0.2,-11.1,0.4],[0.4,0.3,0.2,-88.5],[0.1,-0.4,9.4,0.3]] tell off
test33 8 [[0.4,0.3,0.2,0.1]] that
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `option`

```

# option top 2
query I
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `output`

```
   - leftover filter: 10 > CAST(num (#0) AS BigInt)
   - output columns: [num, title, __score, __rowid]

```

[↑ Back to docs](tensor_maxsim_slt_docs.md)


## P

### `PROJECT`

```
----
PROJECT (3)
 - table index: #4
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)


## Q

### `query`

```

query I
SELECT * FROM sqllogic_tensor_maxsim;
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)


## S

### `SCORE`

```
query I
EXPLAIN SELECT title, SCORE() FROM sqllogic_tensor_maxsim SEARCH MATCH TENSOR (t, [0.0, -10.0, 0.0, 0.7, 9.2, 45.6, -55.8, 3.5], 'float', 'max...
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `SEARCH`

```
query I
EXPLAIN SELECT title, SCORE() FROM sqllogic_tensor_maxsim SEARCH MATCH TENSOR (t, [0.0, -10.0, 0.0, 0.7, 9.2, 45.6, -55.8, 3.5], 'float', 'max...
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `SELECT`

```
query I
SELECT * FROM sqllogic_tensor_maxsim;
----
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `sqllogic_tensor_maxsim`

```
statement ok
DROP TABLE IF EXISTS sqllogic_tensor_maxsim;

```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `statement`

```

statement ok
DROP TABLE IF EXISTS sqllogic_tensor_maxsim;
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS sqllogic_tensor_maxsim;

```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `TENSOR`

```
statement ok
CREATE TABLE sqllogic_tensor_maxsim (title VARCHAR, num INT, t TENSOR(FLOAT, 4), body VARCHAR);

```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `Top`

```
   - MatchTensor expression: MATCH TENSOR (t, [[0,-10,0,0.7],[9.2,45.6,-55.8,3.5]], MAX_SIM)
   - Top N: 10
   - index filter: None
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `table`

```
PROJECT (3)
 - table index: #4
 - expressions: [title (#1), SCORE (#2)]
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `tell`

```
test11 4 [[0.2,0.1,0.3,0.4]] tree
test22 6 [[0.3,0.2,-11.1,0.4],[0.4,0.3,0.2,-88.5],[0.1,-0.4,9.4,0.3]] tell off
test33 8 [[0.4,0.3,0.2,0.1]] that
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `tensor_maxsim`

```
statement ok
DROP TABLE IF EXISTS sqllogic_tensor_maxsim;

```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `test00`

```
----
test00 2 [[0.1,0.2,0.3,-0.2],[0.3,-0.2,0.2,0.3]] this
test11 4 [[0.2,0.1,0.3,0.4]] tree
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `test11`

```
test00 2 [[0.1,0.2,0.3,-0.2],[0.3,-0.2,0.2,0.3]] this
test11 4 [[0.2,0.1,0.3,0.4]] tree
test22 6 [[0.3,0.2,-11.1,0.4],[0.4,0.3,0.2,-88.5],[0.1,-0.4,9....
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `test22`

```
test11 4 [[0.2,0.1,0.3,0.4]] tree
test22 6 [[0.3,0.2,-11.1,0.4],[0.4,0.3,0.2,-88.5],[0.1,-0.4,9.4,0.3]] tell off
test33 8 [[0.4,0.3,0.2,0.1]] that
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `test33`

```
test22 6 [[0.3,0.2,-11.1,0.4],[0.4,0.3,0.2,-88.5],[0.1,-0.4,9.4,0.3]] tell off
test33 8 [[0.4,0.3,0.2,0.1]] that
test44 12 [[0.1,0.2,0.3,-0.2],[0.3,-0...
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `test44`

```
test33 8 [[0.4,0.3,0.2,0.1]] that
test44 12 [[0.1,0.2,0.3,-0.2],[0.3,-0.2,0.2,0.3]] time off
test55 14 [[0.2,0.1,0.3,0.4],[-0.4,0.3,0.2,0.1],[0,0.2,-0...
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `test55`

```
test44 12 [[0.1,0.2,0.3,-0.2],[0.3,-0.2,0.2,0.3]] time off
test55 14 [[0.2,0.1,0.3,0.4],[-0.4,0.3,0.2,0.1],[0,0.2,-0.3,-0.2],[0.3,-0.2,0.2,0.3]] where...
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `test66`

```
test55 14 [[0.2,0.1,0.3,0.4],[-0.4,0.3,0.2,0.1],[0,0.2,-0.3,-0.2],[0.3,-0.2,0.2,0.3]] where
test66 16 [[0.3,0.2,0.1,0.4],[0.4,0.3,0.2,-88.5],[0.1,-0.4...
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `test77`

```
test66 16 [[0.3,0.2,0.1,0.4],[0.4,0.3,0.2,-88.5],[0.1,-0.4,9.4,0.3],[0.3,0.2,0.1,0.4],[0.4,0.3,0.2,-88.5],[0.1,-0.4,9.4,0.3]] on
test77 18 [[0.4,-0.3,...
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `test_data`

```
statement ok
COPY sqllogic_tensor_maxsim FROM '/var/infinity/test_data/tensor_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `that`

```
test22 6 [[0.3,0.2,-11.1,0.4],[0.4,0.3,0.2,-88.5],[0.1,-0.4,9.4,0.3]] tell off
test33 8 [[0.4,0.3,0.2,0.1]] that
test44 12 [[0.1,0.2,0.3,-0.2],[0.3,-0...
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `this`

```
----
test00 2 [[0.1,0.2,0.3,-0.2],[0.3,-0.2,0.2,0.3]] this
test11 4 [[0.2,0.1,0.3,0.4]] tree
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `threshold`

```
query I
SELECT title, SCORE() FROM sqllogic_tensor_maxsim SEARCH MATCH TENSOR (t, [0.0, -10.0, 0.0, 0.7, 9.2, 45.6, -55.8, 3.5], 'float', 'maxsim', 't...
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `time`

```
test33 8 [[0.4,0.3,0.2,0.1]] that
test44 12 [[0.1,0.2,0.3,-0.2],[0.3,-0.2,0.2,0.3]] time off
test55 14 [[0.2,0.1,0.3,0.4],[-0.4,0.3,0.2,0.1],[0,0.2,-0...
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `title`

```
statement ok
CREATE TABLE sqllogic_tensor_maxsim (title VARCHAR, num INT, t TENSOR(FLOAT, 4), body VARCHAR);

```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `top`

```

# default top 10
query I
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `topn`

```
query I
SELECT title, SCORE() FROM sqllogic_tensor_maxsim SEARCH MATCH TENSOR (t, [0.0, -10.0, 0.0, 0.7, 9.2, 45.6, -55.8, 3.5], 'float', 'maxsim', 't...
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `tree`

```
test00 2 [[0.1,0.2,0.3,-0.2],[0.3,-0.2,0.2,0.3]] this
test11 4 [[0.2,0.1,0.3,0.4]] tree
test22 6 [[0.3,0.2,-11.1,0.4],[0.4,0.3,0.2,-88.5],[0.1,-0.4,9....
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `two`

```

# two blocks
statement ok
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)


## V

### `VARCHAR`

```
statement ok
CREATE TABLE sqllogic_tensor_maxsim (title VARCHAR, num INT, t TENSOR(FLOAT, 4), body VARCHAR);

```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `var`

```
statement ok
COPY sqllogic_tensor_maxsim FROM '/var/infinity/test_data/tensor_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](tensor_maxsim_slt_docs.md)


## W

### `WHERE`

```
query I
EXPLAIN SELECT title, SCORE() FROM sqllogic_tensor_maxsim SEARCH MATCH TENSOR (t, [0.0, -10.0, 0.0, 0.7, 9.2, 45.6, -55.8, 3.5], 'float', 'max...
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `WITH`

```
statement ok
COPY sqllogic_tensor_maxsim FROM '/var/infinity/test_data/tensor_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](tensor_maxsim_slt_docs.md)

### `where`

```
test44 12 [[0.1,0.2,0.3,-0.2],[0.3,-0.2,0.2,0.3]] time off
test55 14 [[0.2,0.1,0.3,0.4],[-0.4,0.3,0.2,0.1],[0,0.2,-0.3,-0.2],[0.3,-0.2,0.2,0.3]] where...
```

[↑ Back to docs](tensor_maxsim_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
