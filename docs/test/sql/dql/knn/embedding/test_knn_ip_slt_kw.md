# Keywords Index: test_knn_ip.slt

**Source:** `test/sql/dql/knn/embedding/test_knn_ip.slt`
**Total Keywords:** 66

---


## A

### `and`

```
# copy to create another new block
# there will has 2 knn_scan operator to scan the blocks, and one merge_knn to merge
statement ok
```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `another`

```

# copy to create another new block
# there will has 2 knn_scan operator to scan the blocks, and one merge_knn to merge
```

[↑ Back to docs](test_knn_ip_slt_docs.md)


## B

### `block`

```

# copy to create one block
# the csv has 4 rows, the inner product to target([0.3, 0.3, 0.2, 0.2]) is:
```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `blocks`

```
# copy to create another new block
# there will has 2 knn_scan operator to scan the blocks, and one merge_knn to merge
statement ok
```

[↑ Back to docs](test_knn_ip_slt_docs.md)


## C

### `COPY`

```
statement ok
COPY test_knn_ip FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE test_knn_ip(c1 INT, c2 EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `CSV`

```
statement ok
COPY test_knn_ip FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `copy`

```

# copy to create one block
# the csv has 4 rows, the inner product to target([0.3, 0.3, 0.2, 0.2]) is:
```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `count`

```

# query shall work when topn exceeds the row count
query I
```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `create`

```

# copy to create one block
# the csv has 4 rows, the inner product to target([0.3, 0.3, 0.2, 0.2]) is:
```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `csv`

```
# copy to create one block
# the csv has 4 rows, the inner product to target([0.3, 0.3, 0.2, 0.2]) is:
# 1. 0.3*0.1 + 0.3*0.2 + 0.2*0.3 + 0.2*(-0.2) =...
```

[↑ Back to docs](test_knn_ip_slt_docs.md)


## D

### `DELIMITER`

```
statement ok
COPY test_knn_ip FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `DISTANCE`

```
statement error
SELECT c1, ROW_ID(), DISTANCE() FROM test_knn_l2 SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'ip', 3);

```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS test_knn_ip;

```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `descending`

```

# metric ip will be in descending order. The query will return row 4, 3, 2
query I
```

[↑ Back to docs](test_knn_ip_slt_docs.md)


## E

### `EMBEDDING`

```
statement ok
CREATE TABLE test_knn_ip(c1 INT, c2 EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS test_knn_ip;

```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `embedding_float_dim4`

```
statement ok
COPY test_knn_ip FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `error`

```

statement error
SELECT c1, ROW_ID(), DISTANCE() FROM test_knn_l2 SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'ip', 3);
```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `exceeds`

```

# query shall work when topn exceeds the row count
query I
```

[↑ Back to docs](test_knn_ip_slt_docs.md)


## F

### `FLOAT`

```
statement ok
CREATE TABLE test_knn_ip(c1 INT, c2 EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `FORMAT`

```
statement ok
COPY test_knn_ip FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `FROM`

```
statement ok
COPY test_knn_ip FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `float`

```
statement ok
COPY test_knn_ip FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `from`

```

# the query will return row 4 from block 1, 2 and 3
query I
```

[↑ Back to docs](test_knn_ip_slt_docs.md)


## H

### `has`

```
# copy to create one block
# the csv has 4 rows, the inner product to target([0.3, 0.3, 0.2, 0.2]) is:
# 1. 0.3*0.1 + 0.3*0.2 + 0.2*0.3 + 0.2*(-0.2) =...
```

[↑ Back to docs](test_knn_ip_slt_docs.md)


## I

### `INT`

```
statement ok
CREATE TABLE test_knn_ip(c1 INT, c2 EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `infinity`

```
statement ok
COPY test_knn_ip FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `inner`

```
# copy to create one block
# the csv has 4 rows, the inner product to target([0.3, 0.3, 0.2, 0.2]) is:
# 1. 0.3*0.1 + 0.3*0.2 + 0.2*0.3 + 0.2*(-0.2) =...
```

[↑ Back to docs](test_knn_ip_slt_docs.md)


## K

### `knn_scan`

```
# copy to create another new block
# there will has 2 knn_scan operator to scan the blocks, and one merge_knn to merge
statement ok
```

[↑ Back to docs](test_knn_ip_slt_docs.md)


## M

### `MATCH`

```
query I
SELECT c1 FROM test_knn_ip SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'ip', 3);
----
```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `merge`

```
# copy to create another new block
# there will has 2 knn_scan operator to scan the blocks, and one merge_knn to merge
statement ok
```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `merge_knn`

```
# copy to create another new block
# there will has 2 knn_scan operator to scan the blocks, and one merge_knn to merge
statement ok
```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `metric`

```

# metric ip will be in descending order. The query will return row 4, 3, 2
query I
```

[↑ Back to docs](test_knn_ip_slt_docs.md)


## N

### `new`

```

# copy to create another new block
# there will has 2 knn_scan operator to scan the blocks, and one merge_knn to merge
```

[↑ Back to docs](test_knn_ip_slt_docs.md)


## O

### `one`

```

# copy to create one block
# the csv has 4 rows, the inner product to target([0.3, 0.3, 0.2, 0.2]) is:
```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `operator`

```
# copy to create another new block
# there will has 2 knn_scan operator to scan the blocks, and one merge_knn to merge
statement ok
```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `order`

```

# metric ip will be in descending order. The query will return row 4, 3, 2
query I
```

[↑ Back to docs](test_knn_ip_slt_docs.md)


## P

### `product`

```
# copy to create one block
# the csv has 4 rows, the inner product to target([0.3, 0.3, 0.2, 0.2]) is:
# 1. 0.3*0.1 + 0.3*0.2 + 0.2*0.3 + 0.2*(-0.2) =...
```

[↑ Back to docs](test_knn_ip_slt_docs.md)


## Q

### `query`

```

# metric ip will be in descending order. The query will return row 4, 3, 2
query I
```

[↑ Back to docs](test_knn_ip_slt_docs.md)


## R

### `ROW_ID`

```
query II
SELECT c1, ROW_ID(), SIMILARITY() FROM test_knn_ip SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'ip', 3);
----
```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `return`

```

# metric ip will be in descending order. The query will return row 4, 3, 2
query I
```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `row`

```
# copy to create one block
# the csv has 4 rows, the inner product to target([0.3, 0.3, 0.2, 0.2]) is:
# 1. 0.3*0.1 + 0.3*0.2 + 0.2*0.3 + 0.2*(-0.2) =...
```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `rows`

```
# copy to create one block
# the csv has 4 rows, the inner product to target([0.3, 0.3, 0.2, 0.2]) is:
# 1. 0.3*0.1 + 0.3*0.2 + 0.2*0.3 + 0.2*(-0.2) =...
```

[↑ Back to docs](test_knn_ip_slt_docs.md)


## S

### `SEARCH`

```
query I
SELECT c1 FROM test_knn_ip SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'ip', 3);
----
```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `SELECT`

```
query I
SELECT c1 FROM test_knn_ip SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'ip', 3);
----
```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `SIMILARITY`

```
query II
SELECT c1, ROW_ID(), SIMILARITY() FROM test_knn_ip SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'ip', 3);
----
```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `scan`

```
# copy to create another new block
# there will has 2 knn_scan operator to scan the blocks, and one merge_knn to merge
statement ok
```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `shall`

```

# query shall work when topn exceeds the row count
query I
```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `statement`

```
statement ok
DROP TABLE IF EXISTS test_knn_ip;
```

[↑ Back to docs](test_knn_ip_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS test_knn_ip;

```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `The`

```

# metric ip will be in descending order. The query will return row 4, 3, 2
query I
```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `target`

```
# copy to create one block
# the csv has 4 rows, the inner product to target([0.3, 0.3, 0.2, 0.2]) is:
# 1. 0.3*0.1 + 0.3*0.2 + 0.2*0.3 + 0.2*(-0.2) =...
```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `test_data`

```
statement ok
COPY test_knn_ip FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `test_knn_ip`

```
statement ok
DROP TABLE IF EXISTS test_knn_ip;

```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `test_knn_l2`

```
statement error
SELECT c1, ROW_ID(), DISTANCE() FROM test_knn_l2 SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'ip', 3);

```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `the`

```
# copy to create one block
# the csv has 4 rows, the inner product to target([0.3, 0.3, 0.2, 0.2]) is:
# 1. 0.3*0.1 + 0.3*0.2 + 0.2*0.3 + 0.2*(-0.2) =...
```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `there`

```
# copy to create another new block
# there will has 2 knn_scan operator to scan the blocks, and one merge_knn to merge
statement ok
```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `threshold`

```
query II
SELECT c1, ROW_ID(), SIMILARITY() FROM test_knn_ip SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'ip', 3) WITH (threshold = 0.24);
...
```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `topn`

```

# query shall work when topn exceeds the row count
query I
```

[↑ Back to docs](test_knn_ip_slt_docs.md)


## V

### `VECTOR`

```
query I
SELECT c1 FROM test_knn_ip SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'ip', 3);
----
```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `var`

```
statement ok
COPY test_knn_ip FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_ip_slt_docs.md)


## W

### `WITH`

```
statement ok
COPY test_knn_ip FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `when`

```

# query shall work when topn exceeds the row count
query I
```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `will`

```

# metric ip will be in descending order. The query will return row 4, 3, 2
query I
```

[↑ Back to docs](test_knn_ip_slt_docs.md)

### `work`

```

# query shall work when topn exceeds the row count
query I
```

[↑ Back to docs](test_knn_ip_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
