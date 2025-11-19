# Keywords Index: fusion_rerank_maxsim.slt

**Source:** `test/sql/dql/knn/tensor/fusion_rerank_maxsim.slt`
**Total Keywords:** 91

---


## B

### `body`

```
statement ok
CREATE TABLE sqllogic_fusion_rerank_maxsim (title VARCHAR, num INT, t TENSOR(FLOAT, 4), body VARCHAR);

```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)


## C

### `CONFIG`

```
statement ok
SET CONFIG result_cache "off";

```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `COPY`

```
statement ok
COPY sqllogic_fusion_rerank_maxsim FROM '/var/infinity/test_data/tensor_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE sqllogic_fusion_rerank_maxsim (title VARCHAR, num INT, t TENSOR(FLOAT, 4), body VARCHAR);

```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `CSV`

```
statement ok
COPY sqllogic_fusion_rerank_maxsim FROM '/var/infinity/test_data/tensor_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `Cleanup`

```

# Cleanup
statement ok
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `column_name`

```
query I
EXPLAIN SELECT title, SCORE() FROM sqllogic_fusion_rerank_maxsim SEARCH MATCH TEXT ('body', 'off', 'topn=4'), FUSION('match_tensor', 'column_n...
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `columns`

```
   - fusion: #FUSION('match_tensor', 'column_name=t,match_method=MaxSim,search_tensor=[[0.0, -10.0, 0.0, 0.7], [9.2, 45.6, -55.8, 3.5]],tensor_data_ty...
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `csv`

```
statement ok
COPY sqllogic_fusion_rerank_maxsim FROM '/var/infinity/test_data/tensor_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)


## D

### `DELIMITER`

```
statement ok
COPY sqllogic_fusion_rerank_maxsim FROM '/var/infinity/test_data/tensor_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS sqllogic_fusion_rerank_maxsim;

```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `default_db`

```
  -> MATCH (2)
     - table name: sqllogic_fusion_rerank_maxsim(default_db.sqllogic_fusion_rerank_maxsim)
     - table index: #1
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS sqllogic_fusion_rerank_maxsim;

```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `EXPLAIN`

```
query I
EXPLAIN SELECT title, SCORE() FROM sqllogic_fusion_rerank_maxsim SEARCH MATCH TEXT ('body', 'off', 'topn=4'), FUSION('match_tensor', 'column_n...
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `empty`

```
-> SOURCE (10) LocalQueue: FRAGMENT #2, SerialMaterialize, FRAGMENT #3, SerialMaterialize
(empty)
FRAGMENT (2, SerialMaterialize)
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `expression`

```
 - table index: #4
 - expressions: [title (#0), SCORE (#1)]
-> FUSION (3)
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `expressions`

```
 - table index: #4
 - expressions: [title (#0), SCORE (#1)]
-> FUSION (3)
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)


## F

### `FLOAT`

```
statement ok
CREATE TABLE sqllogic_fusion_rerank_maxsim (title VARCHAR, num INT, t TENSOR(FLOAT, 4), body VARCHAR);

```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `FORMAT`

```
statement ok
COPY sqllogic_fusion_rerank_maxsim FROM '/var/infinity/test_data/tensor_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `FRAGMENT`

```
query I
EXPLAIN FRAGMENT SELECT title, SCORE() FROM sqllogic_fusion_rerank_maxsim SEARCH MATCH TEXT ('body', 'off', 'topn=4'), MATCH TENSOR (t, [1.0, ...
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `FROM`

```
statement ok
COPY sqllogic_fusion_rerank_maxsim FROM '/var/infinity/test_data/tensor_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `FULLTEXT`

```
statement ok
CREATE INDEX ft_index ON sqllogic_fusion_rerank_maxsim(body) USING FULLTEXT;

```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `FUSION`

```
query I
EXPLAIN SELECT title, SCORE() FROM sqllogic_fusion_rerank_maxsim SEARCH MATCH TEXT ('body', 'off', 'topn=4'), FUSION('match_tensor', 'column_n...
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `filter`

```
     - match expression: MATCH TEXT ('body', 'off', 'topn=4')
     - index filter: None
     - leftover filter: None
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `float`

```
query I
SELECT title, SCORE() FROM sqllogic_fusion_rerank_maxsim SEARCH MATCH TENSOR (t, [[0.0, -10.0, 0.0, 0.7], [9.2, 45.6, -55.8, 3.5]], 'float', '...
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `ft_index`

```
statement ok
CREATE INDEX ft_index ON sqllogic_fusion_rerank_maxsim(body) USING FULLTEXT;

```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `fusion`

```
statement ok
DROP TABLE IF EXISTS sqllogic_fusion_rerank_maxsim;

```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)


## I

### `INDEX`

```
statement ok
CREATE INDEX ft_index ON sqllogic_fusion_rerank_maxsim(body) USING FULLTEXT;

```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `INT`

```
statement ok
CREATE TABLE sqllogic_fusion_rerank_maxsim (title VARCHAR, num INT, t TENSOR(FLOAT, 4), body VARCHAR);

```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `index`

```
statement ok
CREATE INDEX ft_index ON sqllogic_fusion_rerank_maxsim(body) USING FULLTEXT;

```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `infinity`

```
statement ok
COPY sqllogic_fusion_rerank_maxsim FROM '/var/infinity/test_data/tensor_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)


## L

### `LocalQueue`

```
   - output columns: [__score, __rowid]
-> SOURCE (10) LocalQueue: FRAGMENT #2, SerialMaterialize, FRAGMENT #3, SerialMaterialize
(empty)
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `leftover`

```
     - index filter: None
     - leftover filter: None
     - output columns: [__score, __rowid]
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)


## M

### `MATCH`

```
query I
SELECT title, SCORE() FROM sqllogic_fusion_rerank_maxsim SEARCH MATCH TENSOR (t, [[0.0, -10.0, 0.0, 0.7], [9.2, 45.6, -55.8, 3.5]], 'float', '...
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `MAX_SIM`

```
     - table index: #1
     - MatchTensor expression: MATCH TENSOR (t, [[1,0,0,0]], MAX_SIM, 'topn=2')
     - Top N: 2
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `MatchTensor`

```
     - output columns: [__score, __rowid]
  -> MatchTensorScan (3)
     - table name: sqllogic_fusion_rerank_maxsim(default_db.sqllogic_fusion_rerank_...
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `MatchTensorScan`

```
     - output columns: [__score, __rowid]
  -> MatchTensorScan (3)
     - table name: sqllogic_fusion_rerank_maxsim(default_db.sqllogic_fusion_rerank_...
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `MaxSim`

```
query I
EXPLAIN SELECT title, SCORE() FROM sqllogic_fusion_rerank_maxsim SEARCH MATCH TEXT ('body', 'off', 'topn=4'), FUSION('match_tensor', 'column_n...
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `match`

```
query I
EXPLAIN SELECT title, SCORE() FROM sqllogic_fusion_rerank_maxsim SEARCH MATCH TEXT ('body', 'off', 'topn=4'), FUSION('match_tensor', 'column_n...
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `match_method`

```
query I
EXPLAIN SELECT title, SCORE() FROM sqllogic_fusion_rerank_maxsim SEARCH MATCH TEXT ('body', 'off', 'topn=4'), FUSION('match_tensor', 'column_n...
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `match_tensor`

```
query I
EXPLAIN SELECT title, SCORE() FROM sqllogic_fusion_rerank_maxsim SEARCH MATCH TEXT ('body', 'off', 'topn=4'), FUSION('match_tensor', 'column_n...
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `maxsim`

```
statement ok
DROP TABLE IF EXISTS sqllogic_fusion_rerank_maxsim;

```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)


## N

### `None`

```
     - match expression: MATCH TEXT ('body', 'off', 'topn=4')
     - index filter: None
     - leftover filter: None
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `name`

```
query I
EXPLAIN SELECT title, SCORE() FROM sqllogic_fusion_rerank_maxsim SEARCH MATCH TEXT ('body', 'off', 'topn=4'), FUSION('match_tensor', 'column_n...
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `num`

```
statement ok
CREATE TABLE sqllogic_fusion_rerank_maxsim (title VARCHAR, num INT, t TENSOR(FLOAT, 4), body VARCHAR);

```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)


## O

### `off`

```
statement ok
SET CONFIG result_cache "off";

```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `output`

```
   - fusion: #FUSION('match_tensor', 'column_name=t,match_method=MaxSim,search_tensor=[[0.0, -10.0, 0.0, 0.7], [9.2, 45.6, -55.8, 3.5]],tensor_data_ty...
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)


## P

### `PROJECT`

```
----
PROJECT (4)
 - table index: #4
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)


## Q

### `query`

```

query I
SELECT * FROM sqllogic_fusion_rerank_maxsim;
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)


## R

### `Result`

```
FRAGMENT (1, SerialMaterialize)
-> SINK (9) Result
-> PROJECT (6)
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `result_cache`

```
statement ok
SET CONFIG result_cache "off";

```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `rrf`

```
query I
EXPLAIN FRAGMENT SELECT title, SCORE() FROM sqllogic_fusion_rerank_maxsim SEARCH MATCH TEXT ('body', 'off', 'topn=4'), MATCH TENSOR (t, [1.0, ...
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)


## S

### `SCORE`

```
query I
SELECT title, SCORE() FROM sqllogic_fusion_rerank_maxsim SEARCH MATCH TENSOR (t, [[0.0, -10.0, 0.0, 0.7], [9.2, 45.6, -55.8, 3.5]], 'float', '...
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `SEARCH`

```
query I
SELECT title, SCORE() FROM sqllogic_fusion_rerank_maxsim SEARCH MATCH TENSOR (t, [[0.0, -10.0, 0.0, 0.7], [9.2, 45.6, -55.8, 3.5]], 'float', '...
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `SELECT`

```
query I
SELECT * FROM sqllogic_fusion_rerank_maxsim;
----
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `SET`

```
statement ok
SET CONFIG result_cache "off";

```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `SINK`

```
FRAGMENT (1, SerialMaterialize)
-> SINK (9) Result
-> PROJECT (6)
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `SOURCE`

```
   - output columns: [__score, __rowid]
-> SOURCE (10) LocalQueue: FRAGMENT #2, SerialMaterialize, FRAGMENT #3, SerialMaterialize
(empty)
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `SerialMaterialize`

```
----
FRAGMENT (1, SerialMaterialize)
-> SINK (9) Result
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `search_tensor`

```
query I
EXPLAIN SELECT title, SCORE() FROM sqllogic_fusion_rerank_maxsim SEARCH MATCH TEXT ('body', 'off', 'topn=4'), FUSION('match_tensor', 'column_n...
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `sqllogic_fusion_rerank_maxsim`

```
statement ok
DROP TABLE IF EXISTS sqllogic_fusion_rerank_maxsim;

```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `statement`

```
statement ok
SET CONFIG result_cache "off";
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS sqllogic_fusion_rerank_maxsim;

```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `TENSOR`

```
statement ok
CREATE TABLE sqllogic_fusion_rerank_maxsim (title VARCHAR, num INT, t TENSOR(FLOAT, 4), body VARCHAR);

```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `TEXT`

```
statement ok
CREATE INDEX ft_index ON sqllogic_fusion_rerank_maxsim(body) USING FULLTEXT;

```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `Table`

```
   - output columns: [__score, __rowid]
-> SOURCE (12) Table
(empty)
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `Top`

```
     - MatchTensor expression: MATCH TENSOR (t, [[1,0,0,0]], MAX_SIM, 'topn=2')
     - Top N: 2
     - index filter: None
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `table`

```
PROJECT (4)
 - table index: #4
 - expressions: [title (#0), SCORE (#1)]
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `tell`

```
test11 4 [[0.2,0.1,0.3,0.4]] tree
test22 6 [[0.3,0.2,-11.1,0.4],[0.4,0.3,0.2,-88.5],[0.1,-0.4,9.4,0.3]] tell off
test33 8 [[0.4,0.3,0.2,0.1]] that
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `tensor_data_type`

```
query I
EXPLAIN SELECT title, SCORE() FROM sqllogic_fusion_rerank_maxsim SEARCH MATCH TEXT ('body', 'off', 'topn=4'), FUSION('match_tensor', 'column_n...
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `tensor_maxsim`

```
statement ok
COPY sqllogic_fusion_rerank_maxsim FROM '/var/infinity/test_data/tensor_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `test00`

```
----
test00 2 [[0.1,0.2,0.3,-0.2],[0.3,-0.2,0.2,0.3]] this
test11 4 [[0.2,0.1,0.3,0.4]] tree
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `test11`

```
test00 2 [[0.1,0.2,0.3,-0.2],[0.3,-0.2,0.2,0.3]] this
test11 4 [[0.2,0.1,0.3,0.4]] tree
test22 6 [[0.3,0.2,-11.1,0.4],[0.4,0.3,0.2,-88.5],[0.1,-0.4,9....
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `test22`

```
test11 4 [[0.2,0.1,0.3,0.4]] tree
test22 6 [[0.3,0.2,-11.1,0.4],[0.4,0.3,0.2,-88.5],[0.1,-0.4,9.4,0.3]] tell off
test33 8 [[0.4,0.3,0.2,0.1]] that
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `test33`

```
test22 6 [[0.3,0.2,-11.1,0.4],[0.4,0.3,0.2,-88.5],[0.1,-0.4,9.4,0.3]] tell off
test33 8 [[0.4,0.3,0.2,0.1]] that
test44 12 [[0.1,0.2,0.3,-0.2],[0.3,-0...
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `test44`

```
test33 8 [[0.4,0.3,0.2,0.1]] that
test44 12 [[0.1,0.2,0.3,-0.2],[0.3,-0.2,0.2,0.3]] time off
test55 14 [[0.2,0.1,0.3,0.4],[-0.4,0.3,0.2,0.1],[0,0.2,-0...
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `test55`

```
test44 12 [[0.1,0.2,0.3,-0.2],[0.3,-0.2,0.2,0.3]] time off
test55 14 [[0.2,0.1,0.3,0.4],[-0.4,0.3,0.2,0.1],[0,0.2,-0.3,-0.2],[0.3,-0.2,0.2,0.3]] where...
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `test66`

```
test55 14 [[0.2,0.1,0.3,0.4],[-0.4,0.3,0.2,0.1],[0,0.2,-0.3,-0.2],[0.3,-0.2,0.2,0.3]] where
test66 16 [[0.3,0.2,0.1,0.4],[0.4,0.3,0.2,-88.5],[0.1,-0.4...
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `test77`

```
test66 16 [[0.3,0.2,0.1,0.4],[0.4,0.3,0.2,-88.5],[0.1,-0.4,9.4,0.3],[0.3,0.2,0.1,0.4],[0.4,0.3,0.2,-88.5],[0.1,-0.4,9.4,0.3]] on
test77 18 [[0.4,-0.3,...
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `test_data`

```
statement ok
COPY sqllogic_fusion_rerank_maxsim FROM '/var/infinity/test_data/tensor_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `that`

```
test22 6 [[0.3,0.2,-11.1,0.4],[0.4,0.3,0.2,-88.5],[0.1,-0.4,9.4,0.3]] tell off
test33 8 [[0.4,0.3,0.2,0.1]] that
test44 12 [[0.1,0.2,0.3,-0.2],[0.3,-0...
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `this`

```
----
test00 2 [[0.1,0.2,0.3,-0.2],[0.3,-0.2,0.2,0.3]] this
test11 4 [[0.2,0.1,0.3,0.4]] tree
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `time`

```
test33 8 [[0.4,0.3,0.2,0.1]] that
test44 12 [[0.1,0.2,0.3,-0.2],[0.3,-0.2,0.2,0.3]] time off
test55 14 [[0.2,0.1,0.3,0.4],[-0.4,0.3,0.2,0.1],[0,0.2,-0...
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `title`

```
statement ok
CREATE TABLE sqllogic_fusion_rerank_maxsim (title VARCHAR, num INT, t TENSOR(FLOAT, 4), body VARCHAR);

```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `topn`

```
query I
SELECT title, SCORE() FROM sqllogic_fusion_rerank_maxsim SEARCH MATCH TEXT ('body', 'off', 'topn=4');
----
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `tree`

```
test00 2 [[0.1,0.2,0.3,-0.2],[0.3,-0.2,0.2,0.3]] this
test11 4 [[0.2,0.1,0.3,0.4]] tree
test22 6 [[0.3,0.2,-11.1,0.4],[0.4,0.3,0.2,-88.5],[0.1,-0.4,9....
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)


## U

### `USING`

```
statement ok
CREATE INDEX ft_index ON sqllogic_fusion_rerank_maxsim(body) USING FULLTEXT;

```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)


## V

### `VARCHAR`

```
statement ok
CREATE TABLE sqllogic_fusion_rerank_maxsim (title VARCHAR, num INT, t TENSOR(FLOAT, 4), body VARCHAR);

```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `var`

```
statement ok
COPY sqllogic_fusion_rerank_maxsim FROM '/var/infinity/test_data/tensor_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)


## W

### `WITH`

```
statement ok
COPY sqllogic_fusion_rerank_maxsim FROM '/var/infinity/test_data/tensor_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)

### `where`

```
test44 12 [[0.1,0.2,0.3,-0.2],[0.3,-0.2,0.2,0.3]] time off
test55 14 [[0.2,0.1,0.3,0.4],[-0.4,0.3,0.2,0.1],[0,0.2,-0.3,-0.2],[0.3,-0.2,0.2,0.3]] where...
```

[↑ Back to docs](fusion_rerank_maxsim_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
