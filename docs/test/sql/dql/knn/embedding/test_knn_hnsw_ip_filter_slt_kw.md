# Keywords Index: test_knn_hnsw_ip_filter.slt

**Source:** `test/sql/dql/knn/embedding/test_knn_hnsw_ip_filter.slt`
**Total Keywords:** 67

---


## A

### `and`

```
# copy to create another new block
# there will has 2 knn_scan operator to scan the blocks, and one merge_knn to merge
statement ok
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `another`

```

# copy to create another new block
# there will has 2 knn_scan operator to scan the blocks, and one merge_knn to merge
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)


## B

### `block`

```

# copy to create one block
# the csv has 4 rows, the inner product to target([0.3, 0.3, 0.2, 0.2]) is:
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `blocks`

```
# copy to create another new block
# there will has 2 knn_scan operator to scan the blocks, and one merge_knn to merge
statement ok
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)


## C

### `COPY`

```
statement ok
COPY test_knn_hnsw_ip_filter FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE test_knn_hnsw_ip_filter(c1 INT, c2 EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `CSV`

```
statement ok
COPY test_knn_hnsw_ip_filter FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `copy`

```

# copy to create one block
# the csv has 4 rows, the inner product to target([0.3, 0.3, 0.2, 0.2]) is:
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `create`

```

# copy to create one block
# the csv has 4 rows, the inner product to target([0.3, 0.3, 0.2, 0.2]) is:
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `csv`

```
# copy to create one block
# the csv has 4 rows, the inner product to target([0.3, 0.3, 0.2, 0.2]) is:
# 1. 0.3*0.1 + 0.3*0.2 + 0.2*0.3 + 0.2*(-0.2) =...
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)


## D

### `DELIMITER`

```
statement ok
COPY test_knn_hnsw_ip_filter FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS test_knn_hnsw_ip_filter;

```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `descending`

```

# metric ip will be in descending order. The query will return row 4, 3, 2
query I
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)


## E

### `EMBEDDING`

```
statement ok
CREATE TABLE test_knn_hnsw_ip_filter(c1 INT, c2 EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS test_knn_hnsw_ip_filter;

```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `ef_construction`

```
statement ok
CREATE INDEX idx1 ON test_knn_hnsw_ip_filter (c2) USING Hnsw WITH (M = 16, ef_construction = 200, metric = ip);

```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `embedding_float_dim4`

```
statement ok
COPY test_knn_hnsw_ip_filter FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `existing`

```

# create hnsw index on existing 2 segments
statement ok
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)


## F

### `FLOAT`

```
statement ok
CREATE TABLE test_knn_hnsw_ip_filter(c1 INT, c2 EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `FORMAT`

```
statement ok
COPY test_knn_hnsw_ip_filter FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `FROM`

```
statement ok
COPY test_knn_hnsw_ip_filter FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `float`

```
statement ok
COPY test_knn_hnsw_ip_filter FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `from`

```

# the query will return row 4 from block 1, 2 and 3
query I
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)


## H

### `Hnsw`

```
statement ok
CREATE INDEX idx1 ON test_knn_hnsw_ip_filter (c2) USING Hnsw WITH (M = 16, ef_construction = 200, metric = ip);

```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `has`

```
# copy to create one block
# the csv has 4 rows, the inner product to target([0.3, 0.3, 0.2, 0.2]) is:
# 1. 0.3*0.1 + 0.3*0.2 + 0.2*0.3 + 0.2*(-0.2) =...
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `hnsw`

```
statement ok
DROP TABLE IF EXISTS test_knn_hnsw_ip_filter;

```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)


## I

### `INDEX`

```
statement ok
CREATE INDEX idx1 ON test_knn_hnsw_ip_filter (c2) USING Hnsw WITH (M = 16, ef_construction = 200, metric = ip);

```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `INT`

```
statement ok
CREATE TABLE test_knn_hnsw_ip_filter(c1 INT, c2 EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `idx1`

```
statement ok
CREATE INDEX idx1 ON test_knn_hnsw_ip_filter (c2) USING Hnsw WITH (M = 16, ef_construction = 200, metric = ip);

```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `index`

```

# create hnsw index on existing 2 segments
statement ok
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `infinity`

```
statement ok
COPY test_knn_hnsw_ip_filter FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `inner`

```
# copy to create one block
# the csv has 4 rows, the inner product to target([0.3, 0.3, 0.2, 0.2]) is:
# 1. 0.3*0.1 + 0.3*0.2 + 0.2*0.3 + 0.2*(-0.2) =...
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)


## K

### `knn_scan`

```
# copy to create another new block
# there will has 2 knn_scan operator to scan the blocks, and one merge_knn to merge
statement ok
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)


## M

### `MATCH`

```
query I
SELECT c1 FROM test_knn_hnsw_ip_filter SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'ip', 3);
----
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `merge`

```
# copy to create another new block
# there will has 2 knn_scan operator to scan the blocks, and one merge_knn to merge
statement ok
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `merge_knn`

```
# copy to create another new block
# there will has 2 knn_scan operator to scan the blocks, and one merge_knn to merge
statement ok
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `metric`

```

# metric ip will be in descending order. The query will return row 4, 3, 2
query I
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)


## N

### `new`

```

# copy to create another new block
# there will has 2 knn_scan operator to scan the blocks, and one merge_knn to merge
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)


## O

### `one`

```

# copy to create one block
# the csv has 4 rows, the inner product to target([0.3, 0.3, 0.2, 0.2]) is:
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `operator`

```
# copy to create another new block
# there will has 2 knn_scan operator to scan the blocks, and one merge_knn to merge
statement ok
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `order`

```

# metric ip will be in descending order. The query will return row 4, 3, 2
query I
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)


## P

### `product`

```
# copy to create one block
# the csv has 4 rows, the inner product to target([0.3, 0.3, 0.2, 0.2]) is:
# 1. 0.3*0.1 + 0.3*0.2 + 0.2*0.3 + 0.2*(-0.2) =...
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)


## Q

### `query`

```

# metric ip will be in descending order. The query will return row 4, 3, 2
query I
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)


## R

### `return`

```

# metric ip will be in descending order. The query will return row 4, 3, 2
query I
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `row`

```
# copy to create one block
# the csv has 4 rows, the inner product to target([0.3, 0.3, 0.2, 0.2]) is:
# 1. 0.3*0.1 + 0.3*0.2 + 0.2*0.3 + 0.2*(-0.2) =...
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `rows`

```
# copy to create one block
# the csv has 4 rows, the inner product to target([0.3, 0.3, 0.2, 0.2]) is:
# 1. 0.3*0.1 + 0.3*0.2 + 0.2*0.3 + 0.2*(-0.2) =...
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)


## S

### `SEARCH`

```
query I
SELECT c1 FROM test_knn_hnsw_ip_filter SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'ip', 3);
----
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `SELECT`

```
query I
SELECT c1 FROM test_knn_hnsw_ip_filter SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'ip', 3);
----
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `scan`

```
# copy to create another new block
# there will has 2 knn_scan operator to scan the blocks, and one merge_knn to merge
statement ok
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `segment`

```

# create hnsw index on existing 2 segments
statement ok
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `segments`

```

# create hnsw index on existing 2 segments
statement ok
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `select`

```
# the query will return block 1 row 4, block 2 row 4 and a row 3
# select with 2 index segment
query I
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `statement`

```
statement ok
DROP TABLE IF EXISTS test_knn_hnsw_ip_filter;
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS test_knn_hnsw_ip_filter;

```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `The`

```

# metric ip will be in descending order. The query will return row 4, 3, 2
query I
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `target`

```
# copy to create one block
# the csv has 4 rows, the inner product to target([0.3, 0.3, 0.2, 0.2]) is:
# 1. 0.3*0.1 + 0.3*0.2 + 0.2*0.3 + 0.2*(-0.2) =...
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `test_data`

```
statement ok
COPY test_knn_hnsw_ip_filter FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `test_knn_hnsw_ip_filter`

```
statement ok
DROP TABLE IF EXISTS test_knn_hnsw_ip_filter;

```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `the`

```
# copy to create one block
# the csv has 4 rows, the inner product to target([0.3, 0.3, 0.2, 0.2]) is:
# 1. 0.3*0.1 + 0.3*0.2 + 0.2*0.3 + 0.2*(-0.2) =...
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `there`

```
# copy to create another new block
# there will has 2 knn_scan operator to scan the blocks, and one merge_knn to merge
statement ok
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)


## U

### `USING`

```
statement ok
CREATE INDEX idx1 ON test_knn_hnsw_ip_filter (c2) USING Hnsw WITH (M = 16, ef_construction = 200, metric = ip);

```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)


## V

### `VECTOR`

```
query I
SELECT c1 FROM test_knn_hnsw_ip_filter SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'ip', 3);
----
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `var`

```
statement ok
COPY test_knn_hnsw_ip_filter FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)


## W

### `WHERE`

```
query I
SELECT c1 FROM test_knn_hnsw_ip_filter SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'ip', 3) WHERE c1 < 7;
----
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `WITH`

```
statement ok
COPY test_knn_hnsw_ip_filter FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `will`

```

# metric ip will be in descending order. The query will return row 4, 3, 2
query I
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)

### `with`

```
# the query will return block 1 row 4, block 2 row 4 and a row 3
# select with 2 index segment
query I
```

[↑ Back to docs](test_knn_hnsw_ip_filter_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
