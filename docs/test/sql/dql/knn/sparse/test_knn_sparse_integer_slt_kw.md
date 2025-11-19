# Keywords Index: test_knn_sparse_integer.slt

**Source:** `test/sql/dql/knn/sparse/test_knn_sparse_integer.slt`
**Total Keywords:** 60

---


## A

### `all`

```

# empty sparse vec denotes all zero
query I
```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)

### `and`

```
# copy to create another new block
# there will has 2 knn_scan operator to scan the blocks, and one merge_knn to merge
statement ok
```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)

### `another`

```

# copy to create another new block
# there will has 2 knn_scan operator to scan the blocks, and one merge_knn to merge
```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)


## B

### `block`

```

# copy to create one block
# the csv has 4 rows, the ip distance to target([0:1.0,20:2.0,80:3.0]) is:
```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)

### `blocks`

```
# copy to create another new block
# there will has 2 knn_scan operator to scan the blocks, and one merge_knn to merge
statement ok
```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)


## C

### `COPY`

```
statement ok
COPY test_knn_sparse_integer FROM '/var/infinity/test_data/sparse_knn_integer.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE test_knn_sparse_integer(c1 INT, c2 SPARSE(INT, 100));

```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)

### `CSV`

```
statement ok
COPY test_knn_sparse_integer FROM '/var/infinity/test_data/sparse_knn_integer.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)

### `copy`

```

# copy to create one block
# the csv has 4 rows, the ip distance to target([0:1.0,20:2.0,80:3.0]) is:
```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)

### `create`

```

# copy to create one block
# the csv has 4 rows, the ip distance to target([0:1.0,20:2.0,80:3.0]) is:
```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)

### `csv`

```
# copy to create one block
# the csv has 4 rows, the ip distance to target([0:1.0,20:2.0,80:3.0]) is:
# 1. 1.0*1.0 + 1.0*2.0 + 1.0*3.0 = 6.0
```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)


## D

### `DELIMITER`

```
statement ok
COPY test_knn_sparse_integer FROM '/var/infinity/test_data/sparse_knn_integer.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)

### `DISTANCE`

```
statement error
SELECT c1, ROW_ID(), DISTANCE() FROM test_knn_sparse_integer SEARCH MATCH SPARSE (c2, [0:1.0,20:2.0,80:3.0], 'ip', 3);

```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS test_knn_sparse_integer;

```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)

### `denotes`

```

# empty sparse vec denotes all zero
query I
```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)

### `descending`

```

# metric ip will be in descending order. The query will return row 4, 2, 1
query I
```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)

### `distance`

```
# copy to create one block
# the csv has 4 rows, the ip distance to target([0:1.0,20:2.0,80:3.0]) is:
# 1. 1.0*1.0 + 1.0*2.0 + 1.0*3.0 = 6.0
```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS test_knn_sparse_integer;

```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)

### `empty`

```

# empty sparse vec denotes all zero
query I
```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)

### `error`

```

statement error
SELECT c1, ROW_ID(), DISTANCE() FROM test_knn_sparse_integer SEARCH MATCH SPARSE (c2, [0:1.0,20:2.0,80:3.0], 'ip', 3);
```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)


## F

### `FORMAT`

```
statement ok
COPY test_knn_sparse_integer FROM '/var/infinity/test_data/sparse_knn_integer.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)

### `FROM`

```
statement ok
COPY test_knn_sparse_integer FROM '/var/infinity/test_data/sparse_knn_integer.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)

### `from`

```

# the query will return row 4 from block 1, 2 and 3
query I
```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)


## H

### `has`

```
# copy to create one block
# the csv has 4 rows, the ip distance to target([0:1.0,20:2.0,80:3.0]) is:
# 1. 1.0*1.0 + 1.0*2.0 + 1.0*3.0 = 6.0
```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)


## I

### `INT`

```
statement ok
CREATE TABLE test_knn_sparse_integer(c1 INT, c2 SPARSE(INT, 100));

```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)

### `infinity`

```
statement ok
COPY test_knn_sparse_integer FROM '/var/infinity/test_data/sparse_knn_integer.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)


## K

### `knn_scan`

```
# copy to create another new block
# there will has 2 knn_scan operator to scan the blocks, and one merge_knn to merge
statement ok
```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)


## M

### `MATCH`

```
query I
SELECT c1 FROM test_knn_sparse_integer SEARCH MATCH SPARSE (c2, [0:1.0,20:2.0,80:3.0], 'ip', 3);
----
```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)

### `merge`

```
# copy to create another new block
# there will has 2 knn_scan operator to scan the blocks, and one merge_knn to merge
statement ok
```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)

### `merge_knn`

```
# copy to create another new block
# there will has 2 knn_scan operator to scan the blocks, and one merge_knn to merge
statement ok
```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)

### `metric`

```

# metric ip will be in descending order. The query will return row 4, 2, 1
query I
```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)


## N

### `new`

```

# copy to create another new block
# there will has 2 knn_scan operator to scan the blocks, and one merge_knn to merge
```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)


## O

### `one`

```

# copy to create one block
# the csv has 4 rows, the ip distance to target([0:1.0,20:2.0,80:3.0]) is:
```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)

### `operator`

```
# copy to create another new block
# there will has 2 knn_scan operator to scan the blocks, and one merge_knn to merge
statement ok
```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)

### `order`

```

# metric ip will be in descending order. The query will return row 4, 2, 1
query I
```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)


## Q

### `query`

```

# metric ip will be in descending order. The query will return row 4, 2, 1
query I
```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)


## R

### `ROW_ID`

```
query II
SELECT c1, ROW_ID(), SIMILARITY() FROM test_knn_sparse_integer SEARCH MATCH SPARSE (c2, [0:1.0,20:2.0,80:3.0], 'ip', 5);
----
```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)

### `return`

```

# metric ip will be in descending order. The query will return row 4, 2, 1
query I
```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)

### `row`

```
# copy to create one block
# the csv has 4 rows, the ip distance to target([0:1.0,20:2.0,80:3.0]) is:
# 1. 1.0*1.0 + 1.0*2.0 + 1.0*3.0 = 6.0
```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)

### `rows`

```
# copy to create one block
# the csv has 4 rows, the ip distance to target([0:1.0,20:2.0,80:3.0]) is:
# 1. 1.0*1.0 + 1.0*2.0 + 1.0*3.0 = 6.0
```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)


## S

### `SEARCH`

```
query I
SELECT c1 FROM test_knn_sparse_integer SEARCH MATCH SPARSE (c2, [0:1.0,20:2.0,80:3.0], 'ip', 3);
----
```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)

### `SELECT`

```
query I
SELECT c1 FROM test_knn_sparse_integer SEARCH MATCH SPARSE (c2, [0:1.0,20:2.0,80:3.0], 'ip', 3);
----
```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)

### `SIMILARITY`

```
query I
SELECT SIMILARITY() FROM test_knn_sparse_integer SEARCH MATCH SPARSE (c2, [], 'ip', 3);
----
```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)

### `SPARSE`

```
statement ok
CREATE TABLE test_knn_sparse_integer(c1 INT, c2 SPARSE(INT, 100));

```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)

### `scan`

```
# copy to create another new block
# there will has 2 knn_scan operator to scan the blocks, and one merge_knn to merge
statement ok
```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)

### `sparse`

```
statement ok
DROP TABLE IF EXISTS test_knn_sparse_integer;

```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)

### `sparse_knn_integer`

```
statement ok
COPY test_knn_sparse_integer FROM '/var/infinity/test_data/sparse_knn_integer.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)

### `statement`

```
statement ok
DROP TABLE IF EXISTS test_knn_sparse_integer;
```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS test_knn_sparse_integer;

```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)

### `The`

```

# metric ip will be in descending order. The query will return row 4, 2, 1
query I
```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)

### `target`

```
# copy to create one block
# the csv has 4 rows, the ip distance to target([0:1.0,20:2.0,80:3.0]) is:
# 1. 1.0*1.0 + 1.0*2.0 + 1.0*3.0 = 6.0
```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)

### `test_data`

```
statement ok
COPY test_knn_sparse_integer FROM '/var/infinity/test_data/sparse_knn_integer.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)

### `test_knn_sparse_integer`

```
statement ok
DROP TABLE IF EXISTS test_knn_sparse_integer;

```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)

### `the`

```
# copy to create one block
# the csv has 4 rows, the ip distance to target([0:1.0,20:2.0,80:3.0]) is:
# 1. 1.0*1.0 + 1.0*2.0 + 1.0*3.0 = 6.0
```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)

### `there`

```
# copy to create another new block
# there will has 2 knn_scan operator to scan the blocks, and one merge_knn to merge
statement ok
```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)


## V

### `var`

```
statement ok
COPY test_knn_sparse_integer FROM '/var/infinity/test_data/sparse_knn_integer.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)

### `vec`

```

# empty sparse vec denotes all zero
query I
```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)


## W

### `WITH`

```
statement ok
COPY test_knn_sparse_integer FROM '/var/infinity/test_data/sparse_knn_integer.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)

### `will`

```

# metric ip will be in descending order. The query will return row 4, 2, 1
query I
```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)


## Z

### `zero`

```

# empty sparse vec denotes all zero
query I
```

[↑ Back to docs](test_knn_sparse_integer_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
