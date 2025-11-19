# Keywords Index: fusion_rerank_tensorarray_maxsim.slt

**Source:** `test/sql/dql/knn/tensor/fusion_rerank_tensorarray_maxsim.slt`
**Total Keywords:** 62

---


## B

### `BIT`

```
statement ok
CREATE TABLE fusion_rerank_tensor_array_maxsim (title VARCHAR, num INT, t TENSORARRAY(BIT, 8), body VARCHAR);

```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `body`

```
statement ok
CREATE TABLE fusion_rerank_tensor_array_maxsim (title VARCHAR, num INT, t TENSORARRAY(BIT, 8), body VARCHAR);

```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)


## C

### `COPY`

```
statement ok
COPY fusion_rerank_tensor_array_maxsim FROM '/var/infinity/test_data/tensor_array_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE fusion_rerank_tensor_array_maxsim (title VARCHAR, num INT, t TENSORARRAY(BIT, 8), body VARCHAR);

```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `CSV`

```
statement ok
COPY fusion_rerank_tensor_array_maxsim FROM '/var/infinity/test_data/tensor_array_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `Cleanup`

```

# Cleanup
statement ok
```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `column_name`

```
query I
SELECT title, SCORE() FROM fusion_rerank_tensor_array_maxsim SEARCH MATCH TEXT ('body', 'off', 'topn=4'), FUSION('match_tensor', 'column_name=...
```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `csv`

```
statement ok
COPY fusion_rerank_tensor_array_maxsim FROM '/var/infinity/test_data/tensor_array_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)


## D

### `DELIMITER`

```
statement ok
COPY fusion_rerank_tensor_array_maxsim FROM '/var/infinity/test_data/tensor_array_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS fusion_rerank_tensor_array_maxsim;

```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS fusion_rerank_tensor_array_maxsim;

```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)


## F

### `FORMAT`

```
statement ok
COPY fusion_rerank_tensor_array_maxsim FROM '/var/infinity/test_data/tensor_array_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `FROM`

```
statement ok
COPY fusion_rerank_tensor_array_maxsim FROM '/var/infinity/test_data/tensor_array_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `FULLTEXT`

```
statement ok
CREATE INDEX ft_index ON fusion_rerank_tensor_array_maxsim(body) USING FULLTEXT;

```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `FUSION`

```
query I
SELECT title, SCORE() FROM fusion_rerank_tensor_array_maxsim SEARCH MATCH TEXT ('body', 'off', 'topn=4'), FUSION('match_tensor', 'column_name=...
```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `float`

```
query I
SELECT title, SCORE() FROM fusion_rerank_tensor_array_maxsim SEARCH MATCH TENSOR (t, [[10000.0, -10.0, 100.0, 1000.0, 0.0, 0.0, 0.0, 0.0], [0....
```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `ft_index`

```
statement ok
CREATE INDEX ft_index ON fusion_rerank_tensor_array_maxsim(body) USING FULLTEXT;

```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `fusion_rerank_tensor_array_maxsim`

```
statement ok
DROP TABLE IF EXISTS fusion_rerank_tensor_array_maxsim;

```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)


## I

### `INDEX`

```
statement ok
CREATE INDEX ft_index ON fusion_rerank_tensor_array_maxsim(body) USING FULLTEXT;

```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `INT`

```
statement ok
CREATE TABLE fusion_rerank_tensor_array_maxsim (title VARCHAR, num INT, t TENSORARRAY(BIT, 8), body VARCHAR);

```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `infinity`

```
statement ok
COPY fusion_rerank_tensor_array_maxsim FROM '/var/infinity/test_data/tensor_array_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)


## M

### `MATCH`

```
query I
SELECT title, SCORE() FROM fusion_rerank_tensor_array_maxsim SEARCH MATCH TENSOR (t, [[10000.0, -10.0, 100.0, 1000.0, 0.0, 0.0, 0.0, 0.0], [0....
```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `MaxSim`

```
query I
SELECT title, SCORE() FROM fusion_rerank_tensor_array_maxsim SEARCH MATCH TEXT ('body', 'off', 'topn=4'), FUSION('match_tensor', 'column_name=...
```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `match_method`

```
query I
SELECT title, SCORE() FROM fusion_rerank_tensor_array_maxsim SEARCH MATCH TEXT ('body', 'off', 'topn=4'), FUSION('match_tensor', 'column_name=...
```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `match_tensor`

```
query I
SELECT title, SCORE() FROM fusion_rerank_tensor_array_maxsim SEARCH MATCH TEXT ('body', 'off', 'topn=4'), FUSION('match_tensor', 'column_name=...
```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `maxsim`

```
statement ok
DROP TABLE IF EXISTS fusion_rerank_tensor_array_maxsim;

```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)


## N

### `now`

```
test33 8 [[[00000111]]] that
test44 12 [[[11000000]]] time off now
test55 14 [[[00000000]]] where
```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `num`

```
statement ok
CREATE TABLE fusion_rerank_tensor_array_maxsim (title VARCHAR, num INT, t TENSORARRAY(BIT, 8), body VARCHAR);

```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)


## O

### `off`

```
test11 4 [[[00010000],[00001000]],[[00000100]]] tree
test22 6 [[[00000010],[00000001]],[[00000011]]] tell off
test33 8 [[[00000111]]] that
```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)


## Q

### `query`

```

query I
SELECT * FROM fusion_rerank_tensor_array_maxsim;
```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)


## R

### `rrf`

```
query I
SELECT title, SCORE() FROM fusion_rerank_tensor_array_maxsim SEARCH MATCH TEXT ('body', 'off', 'topn=4'), MATCH TENSOR (t, [1.0, 1.0, 1.0, 0.0...
```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)


## S

### `SCORE`

```
query I
SELECT title, SCORE() FROM fusion_rerank_tensor_array_maxsim SEARCH MATCH TENSOR (t, [[10000.0, -10.0, 100.0, 1000.0, 0.0, 0.0, 0.0, 0.0], [0....
```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `SEARCH`

```
query I
SELECT title, SCORE() FROM fusion_rerank_tensor_array_maxsim SEARCH MATCH TENSOR (t, [[10000.0, -10.0, 100.0, 1000.0, 0.0, 0.0, 0.0, 0.0], [0....
```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `SELECT`

```
query I
SELECT * FROM fusion_rerank_tensor_array_maxsim;
----
```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `search_tensor`

```
query I
SELECT title, SCORE() FROM fusion_rerank_tensor_array_maxsim SEARCH MATCH TEXT ('body', 'off', 'topn=4'), FUSION('match_tensor', 'column_name=...
```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `statement`

```

statement ok
DROP TABLE IF EXISTS fusion_rerank_tensor_array_maxsim;
```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS fusion_rerank_tensor_array_maxsim;

```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `TENSOR`

```
statement ok
CREATE TABLE fusion_rerank_tensor_array_maxsim (title VARCHAR, num INT, t TENSORARRAY(BIT, 8), body VARCHAR);

```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `TENSORARRAY`

```
statement ok
CREATE TABLE fusion_rerank_tensor_array_maxsim (title VARCHAR, num INT, t TENSORARRAY(BIT, 8), body VARCHAR);

```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `TEXT`

```
statement ok
CREATE INDEX ft_index ON fusion_rerank_tensor_array_maxsim(body) USING FULLTEXT;

```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `tell`

```
test11 4 [[[00010000],[00001000]],[[00000100]]] tree
test22 6 [[[00000010],[00000001]],[[00000011]]] tell off
test33 8 [[[00000111]]] that
```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `tensor_array_maxsim`

```
statement ok
DROP TABLE IF EXISTS fusion_rerank_tensor_array_maxsim;

```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `tensor_data_type`

```
query I
SELECT title, SCORE() FROM fusion_rerank_tensor_array_maxsim SEARCH MATCH TEXT ('body', 'off', 'topn=4'), FUSION('match_tensor', 'column_name=...
```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `test00`

```
----
test00 2 [[[10000000],[01000000]],[[00100000]]] this
test11 4 [[[00010000],[00001000]],[[00000100]]] tree
```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `test11`

```
test00 2 [[[10000000],[01000000]],[[00100000]]] this
test11 4 [[[00010000],[00001000]],[[00000100]]] tree
test22 6 [[[00000010],[00000001]],[[00000011...
```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `test22`

```
test11 4 [[[00010000],[00001000]],[[00000100]]] tree
test22 6 [[[00000010],[00000001]],[[00000011]]] tell off
test33 8 [[[00000111]]] that
```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `test33`

```
test22 6 [[[00000010],[00000001]],[[00000011]]] tell off
test33 8 [[[00000111]]] that
test44 12 [[[11000000]]] time off now
```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `test44`

```
test33 8 [[[00000111]]] that
test44 12 [[[11000000]]] time off now
test55 14 [[[00000000]]] where
```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `test55`

```
test44 12 [[[11000000]]] time off now
test55 14 [[[00000000]]] where
test77 18 [[[11111111]]] off
```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `test77`

```
test55 14 [[[00000000]]] where
test77 18 [[[11111111]]] off

```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `test_data`

```
statement ok
COPY fusion_rerank_tensor_array_maxsim FROM '/var/infinity/test_data/tensor_array_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `that`

```
test22 6 [[[00000010],[00000001]],[[00000011]]] tell off
test33 8 [[[00000111]]] that
test44 12 [[[11000000]]] time off now
```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `this`

```
----
test00 2 [[[10000000],[01000000]],[[00100000]]] this
test11 4 [[[00010000],[00001000]],[[00000100]]] tree
```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `time`

```
test33 8 [[[00000111]]] that
test44 12 [[[11000000]]] time off now
test55 14 [[[00000000]]] where
```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `title`

```
statement ok
CREATE TABLE fusion_rerank_tensor_array_maxsim (title VARCHAR, num INT, t TENSORARRAY(BIT, 8), body VARCHAR);

```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `topn`

```
query I
SELECT title, SCORE() FROM fusion_rerank_tensor_array_maxsim SEARCH MATCH TEXT ('body', 'off', 'topn=4');
----
```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `tree`

```
test00 2 [[[10000000],[01000000]],[[00100000]]] this
test11 4 [[[00010000],[00001000]],[[00000100]]] tree
test22 6 [[[00000010],[00000001]],[[00000011...
```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)


## U

### `USING`

```
statement ok
CREATE INDEX ft_index ON fusion_rerank_tensor_array_maxsim(body) USING FULLTEXT;

```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)


## V

### `VARCHAR`

```
statement ok
CREATE TABLE fusion_rerank_tensor_array_maxsim (title VARCHAR, num INT, t TENSORARRAY(BIT, 8), body VARCHAR);

```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `var`

```
statement ok
COPY fusion_rerank_tensor_array_maxsim FROM '/var/infinity/test_data/tensor_array_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)


## W

### `WITH`

```
statement ok
COPY fusion_rerank_tensor_array_maxsim FROM '/var/infinity/test_data/tensor_array_maxsim.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)

### `where`

```
test44 12 [[[11000000]]] time off now
test55 14 [[[00000000]]] where
test77 18 [[[11111111]]] off
```

[↑ Back to docs](fusion_rerank_tensorarray_maxsim_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
