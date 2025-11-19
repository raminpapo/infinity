# Keywords Index: explain_fusion.slt

**Source:** `test/sql/explain/explain_fusion.slt`
**Total Keywords:** 63

---


## B

### `BigInt`

```
     - index filter: None
     - leftover filter: 10 > CAST(num (#0) AS BigInt)
     - output columns: [num, __score, __rowid]
```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `body`

```
statement ok
CREATE TABLE explain_fusion (title VARCHAR, body VARCHAR, num INT, vec EMBEDDING(FLOAT, 4), t TENSOR(FLOAT, 4));

```

[↑ Back to docs](explain_fusion_slt_docs.md)


## C

### `CAST`

```
     - index filter: None
     - leftover filter: 10 > CAST(num (#0) AS BigInt)
     - output columns: [num, __score, __rowid]
```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE explain_fusion (title VARCHAR, body VARCHAR, num INT, vec EMBEDDING(FLOAT, 4), t TENSOR(FLOAT, 4));

```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `Cleanup`

```

# Cleanup
statement ok
```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `chemical`

```
query I
EXPLAIN SELECT title FROM explain_fusion SEARCH MATCH TEXT ('body^5', 'harmful chemical', 'topn=3'), MATCH VECTOR (vec, [0.0, -10.0, 0.0, 0.7]...
```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `columns`

```
   - fusion: #FUSION('rrf', '')
   - output columns: [num, __score, __rowid]
  -> MATCH (2)
```

[↑ Back to docs](explain_fusion_slt_docs.md)


## D

### `DROP`

```
statement ok
DROP TABLE IF EXISTS explain_fusion;

```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `default_db`

```
  -> MATCH (2)
     - table name: explain_fusion(default_db.explain_fusion)
     - table index: #1
```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `dimension`

```
       - element type: FLOAT32
       - dimension: 4
       - distance type: L2
```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `distance`

```
       - dimension: 4
       - distance type: L2
       - query embedding: [0,-10,0,0.7]
```

[↑ Back to docs](explain_fusion_slt_docs.md)


## E

### `EMBEDDING`

```
statement ok
CREATE TABLE explain_fusion (title VARCHAR, body VARCHAR, num INT, vec EMBEDDING(FLOAT, 4), t TENSOR(FLOAT, 4));

```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS explain_fusion;

```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `EXPLAIN`

```
query I
EXPLAIN SELECT title FROM explain_fusion SEARCH MATCH TEXT ('body^5', 'harmful chemical', 'topn=3'), MATCH VECTOR (vec, [0.0, -10.0, 0.0, 0.7]...
```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `element`

```
     - embedding info: vec
       - element type: FLOAT32
       - dimension: 4
```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `embedding`

```
     - table index: #4
     - embedding info: vec
       - element type: FLOAT32
```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `explain_fusion`

```
statement ok
DROP TABLE IF EXISTS explain_fusion;

```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `expression`

```
 - table index: #4
 - expressions: [title (#1)]
-> FUSION (4)
```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `expressions`

```
 - table index: #4
 - expressions: [title (#1)]
-> FUSION (4)
```

[↑ Back to docs](explain_fusion_slt_docs.md)


## F

### `FLOAT`

```
statement ok
CREATE TABLE explain_fusion (title VARCHAR, body VARCHAR, num INT, vec EMBEDDING(FLOAT, 4), t TENSOR(FLOAT, 4));

```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `FLOAT32`

```
     - embedding info: vec
       - element type: FLOAT32
       - dimension: 4
```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `FROM`

```
query I
EXPLAIN SELECT title FROM explain_fusion SEARCH MATCH TEXT ('body^5', 'harmful chemical', 'topn=3'), MATCH VECTOR (vec, [0.0, -10.0, 0.0, 0.7]...
```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `FUSION`

```
query I
EXPLAIN SELECT title FROM explain_fusion SEARCH MATCH TEXT ('body^5', 'harmful chemical', 'topn=3'), MATCH VECTOR (vec, [0.0, -10.0, 0.0, 0.7]...
```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `filter`

```
     - match expression: MATCH TEXT ('body^5', 'harmful chemical', 'topn=3')
     - index filter: None
     - leftover filter: 10 > CAST(num (#0) AS B...
```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `float`

```
query I
EXPLAIN SELECT title FROM explain_fusion SEARCH MATCH TEXT ('body^5', 'harmful chemical', 'topn=3'), MATCH VECTOR (vec, [0.0, -10.0, 0.0, 0.7]...
```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `fusion`

```
statement ok
DROP TABLE IF EXISTS explain_fusion;

```

[↑ Back to docs](explain_fusion_slt_docs.md)


## H

### `harmful`

```
query I
EXPLAIN SELECT title FROM explain_fusion SEARCH MATCH TEXT ('body^5', 'harmful chemical', 'topn=3'), MATCH VECTOR (vec, [0.0, -10.0, 0.0, 0.7]...
```

[↑ Back to docs](explain_fusion_slt_docs.md)


## I

### `INDEX`

```
statement ok
CREATE INDEX iiiii on explain_fusion(num);

```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `INT`

```
statement ok
CREATE TABLE explain_fusion (title VARCHAR, body VARCHAR, num INT, vec EMBEDDING(FLOAT, 4), t TENSOR(FLOAT, 4));

```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `iiiii`

```
statement ok
CREATE INDEX iiiii on explain_fusion(num);

```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `index`

```
PROJECT (5)
 - table index: #4
 - expressions: [title (#1)]
```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `info`

```
     - table index: #4
     - embedding info: vec
       - element type: FLOAT32
```

[↑ Back to docs](explain_fusion_slt_docs.md)


## K

### `KNN`

```
     - output columns: [num, __score, __rowid]
  -> KNN SCAN (3)
     - table name: explain_fusion(default_db.explain_fusion)
```

[↑ Back to docs](explain_fusion_slt_docs.md)


## L

### `leftover`

```
     - index filter: None
     - leftover filter: 10 > CAST(num (#0) AS BigInt)
     - output columns: [num, __score, __rowid]
```

[↑ Back to docs](explain_fusion_slt_docs.md)


## M

### `MATCH`

```
query I
EXPLAIN SELECT title FROM explain_fusion SEARCH MATCH TEXT ('body^5', 'harmful chemical', 'topn=3'), MATCH VECTOR (vec, [0.0, -10.0, 0.0, 0.7]...
```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `MAX_SIM`

```
   - table index: #1
   - MatchTensor expression: MATCH TENSOR (t, [[0,-10,0,0.7],[9.2,45.6,-55.8,3.5]], MAX_SIM)
   - Top N: 10
```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `MatchTensor`

```
 - expressions: [title (#1)]
-> MatchTensorScan (2)
   - table name: explain_fusion(default_db.explain_fusion)
```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `MatchTensorScan`

```
 - expressions: [title (#1)]
-> MatchTensorScan (2)
   - table name: explain_fusion(default_db.explain_fusion)
```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `match`

```
     - table index: #1
     - match expression: MATCH TEXT ('body^5', 'harmful chemical', 'topn=3')
     - index filter: None
```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `maxsim`

```
query I
EXPLAIN SELECT title FROM explain_fusion SEARCH MATCH TENSOR (t, [0.0, -10.0, 0.0, 0.7, 9.2, 45.6, -55.8, 3.5], 'float', 'maxsim', '') WHERE 1...
```

[↑ Back to docs](explain_fusion_slt_docs.md)


## N

### `None`

```
     - match expression: MATCH TEXT ('body^5', 'harmful chemical', 'topn=3')
     - index filter: None
     - leftover filter: 10 > CAST(num (#0) AS B...
```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `name`

```
  -> MATCH (2)
     - table name: explain_fusion(default_db.explain_fusion)
     - table index: #1
```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `num`

```
statement ok
CREATE TABLE explain_fusion (title VARCHAR, body VARCHAR, num INT, vec EMBEDDING(FLOAT, 4), t TENSOR(FLOAT, 4));

```

[↑ Back to docs](explain_fusion_slt_docs.md)


## O

### `output`

```
   - fusion: #FUSION('rrf', '')
   - output columns: [num, __score, __rowid]
  -> MATCH (2)
```

[↑ Back to docs](explain_fusion_slt_docs.md)


## P

### `PROJECT`

```
----
PROJECT (5)
 - table index: #4
```

[↑ Back to docs](explain_fusion_slt_docs.md)


## Q

### `query`

```

query I
EXPLAIN SELECT title FROM explain_fusion SEARCH MATCH TEXT ('body^5', 'harmful chemical', 'topn=3'), MATCH VECTOR (vec, [0.0, -10.0, 0.0, 0.7...
```

[↑ Back to docs](explain_fusion_slt_docs.md)


## R

### `rrf`

```
query I
EXPLAIN SELECT title FROM explain_fusion SEARCH MATCH TEXT ('body^5', 'harmful chemical', 'topn=3'), MATCH VECTOR (vec, [0.0, -10.0, 0.0, 0.7]...
```

[↑ Back to docs](explain_fusion_slt_docs.md)


## S

### `SCAN`

```
     - output columns: [num, __score, __rowid]
  -> KNN SCAN (3)
     - table name: explain_fusion(default_db.explain_fusion)
```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `SEARCH`

```
query I
EXPLAIN SELECT title FROM explain_fusion SEARCH MATCH TEXT ('body^5', 'harmful chemical', 'topn=3'), MATCH VECTOR (vec, [0.0, -10.0, 0.0, 0.7]...
```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `SELECT`

```
query I
EXPLAIN SELECT title FROM explain_fusion SEARCH MATCH TEXT ('body^5', 'harmful chemical', 'topn=3'), MATCH VECTOR (vec, [0.0, -10.0, 0.0, 0.7]...
```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `statement`

```

statement ok
DROP TABLE IF EXISTS explain_fusion;
```

[↑ Back to docs](explain_fusion_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS explain_fusion;

```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `TENSOR`

```
statement ok
CREATE TABLE explain_fusion (title VARCHAR, body VARCHAR, num INT, vec EMBEDDING(FLOAT, 4), t TENSOR(FLOAT, 4));

```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `TEXT`

```
query I
EXPLAIN SELECT title FROM explain_fusion SEARCH MATCH TEXT ('body^5', 'harmful chemical', 'topn=3'), MATCH VECTOR (vec, [0.0, -10.0, 0.0, 0.7]...
```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `Top`

```
   - MatchTensor expression: MATCH TENSOR (t, [[0,-10,0,0.7],[9.2,45.6,-55.8,3.5]], MAX_SIM)
   - Top N: 10
   - index filter: None
```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `table`

```
PROJECT (5)
 - table index: #4
 - expressions: [title (#1)]
```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `title`

```
statement ok
CREATE TABLE explain_fusion (title VARCHAR, body VARCHAR, num INT, vec EMBEDDING(FLOAT, 4), t TENSOR(FLOAT, 4));

```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `topn`

```
query I
EXPLAIN SELECT title FROM explain_fusion SEARCH MATCH TEXT ('body^5', 'harmful chemical', 'topn=3'), MATCH VECTOR (vec, [0.0, -10.0, 0.0, 0.7]...
```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `type`

```
     - embedding info: vec
       - element type: FLOAT32
       - dimension: 4
```

[↑ Back to docs](explain_fusion_slt_docs.md)


## V

### `VARCHAR`

```
statement ok
CREATE TABLE explain_fusion (title VARCHAR, body VARCHAR, num INT, vec EMBEDDING(FLOAT, 4), t TENSOR(FLOAT, 4));

```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `VECTOR`

```
query I
EXPLAIN SELECT title FROM explain_fusion SEARCH MATCH TEXT ('body^5', 'harmful chemical', 'topn=3'), MATCH VECTOR (vec, [0.0, -10.0, 0.0, 0.7]...
```

[↑ Back to docs](explain_fusion_slt_docs.md)

### `vec`

```
statement ok
CREATE TABLE explain_fusion (title VARCHAR, body VARCHAR, num INT, vec EMBEDDING(FLOAT, 4), t TENSOR(FLOAT, 4));

```

[↑ Back to docs](explain_fusion_slt_docs.md)


## W

### `WHERE`

```
query I
EXPLAIN SELECT title FROM explain_fusion SEARCH MATCH TEXT ('body^5', 'harmful chemical', 'topn=3'), MATCH VECTOR (vec, [0.0, -10.0, 0.0, 0.7]...
```

[↑ Back to docs](explain_fusion_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
