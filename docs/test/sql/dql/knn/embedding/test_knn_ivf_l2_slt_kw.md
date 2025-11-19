# Keywords Index: test_knn_ivf_l2.slt

**Source:** `test/sql/dql/knn/embedding/test_knn_ivf_l2.slt`
**Total Keywords:** 66

---


## A

### `and`

```
# copy to create another new block
# there will has 2 knn_scan operator to scan the blocks, and one merge_knn to merge
statement ok
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `another`

```

# copy to create another new block
# there will has 2 knn_scan operator to scan the blocks, and one merge_knn to merge
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)


## B

### `block`

```

# copy to create one block
# the csv has 4 rows, the l2 distance to target([0.3, 0.3, 0.2, 0.2]) is:
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `blocks`

```
# copy to create another new block
# there will has 2 knn_scan operator to scan the blocks, and one merge_knn to merge
statement ok
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)


## C

### `COPY`

```
statement ok
COPY test_knn_ivf_l2 FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE test_knn_ivf_l2(c1 INT, c2 EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `CSV`

```
statement ok
COPY test_knn_ivf_l2 FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `copy`

```

# copy to create one block
# the csv has 4 rows, the l2 distance to target([0.3, 0.3, 0.2, 0.2]) is:
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `create`

```

# copy to create one block
# the csv has 4 rows, the l2 distance to target([0.3, 0.3, 0.2, 0.2]) is:
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `csv`

```
# copy to create one block
# the csv has 4 rows, the l2 distance to target([0.3, 0.3, 0.2, 0.2]) is:
# 1. 0.2^2 + 0.1^2 + 0.1^2 + 0.4^2 = 0.22
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)


## D

### `DELIMITER`

```
statement ok
COPY test_knn_ivf_l2 FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS test_knn_ivf_l2;

```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `descending`

```

# metric l2 will be in descending order. The query will return row 4, 3, 2
query I
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `distance`

```
# copy to create one block
# the csv has 4 rows, the l2 distance to target([0.3, 0.3, 0.2, 0.2]) is:
# 1. 0.2^2 + 0.1^2 + 0.1^2 + 0.4^2 = 0.22
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)


## E

### `EMBEDDING`

```
statement ok
CREATE TABLE test_knn_ivf_l2(c1 INT, c2 EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS test_knn_ivf_l2;

```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `embedding_float_dim4`

```
statement ok
COPY test_knn_ivf_l2 FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)


## F

### `FLOAT`

```
statement ok
CREATE TABLE test_knn_ivf_l2(c1 INT, c2 EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `FORMAT`

```
statement ok
COPY test_knn_ivf_l2 FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `FROM`

```
statement ok
COPY test_knn_ivf_l2 FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `float`

```
statement ok
COPY test_knn_ivf_l2 FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `from`

```

# the query will return row 4 from block 1, 2 and 3
query I
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)


## H

### `has`

```
# copy to create one block
# the csv has 4 rows, the l2 distance to target([0.3, 0.3, 0.2, 0.2]) is:
# 1. 0.2^2 + 0.1^2 + 0.1^2 + 0.4^2 = 0.22
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)


## I

### `INDEX`

```
statement ok
CREATE INDEX idx_ivf__l2 ON test_knn_ivf_l2 (c2) USING IVF WITH (metric = l2);

```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `INT`

```
statement ok
CREATE TABLE test_knn_ivf_l2(c1 INT, c2 EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `IVF`

```
statement ok
CREATE INDEX idx_ivf__l2 ON test_knn_ivf_l2 (c2) USING IVF WITH (metric = l2);

```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `idx_ivf__l2`

```
statement ok
CREATE INDEX idx_ivf__l2 ON test_knn_ivf_l2 (c2) USING IVF WITH (metric = l2);

```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `idx_ivf_l2_pq`

```
statement ok
CREATE INDEX idx_ivf_l2_pq ON test_knn_ivf_l2 (c2) USING IVF WITH (metric = l2, storage_type = product_quantization, product_quantization...
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `idx_ivf_l2_sq`

```
statement ok
CREATE INDEX idx_ivf_l2_sq ON test_knn_ivf_l2 (c2) USING IVF WITH (metric = l2, storage_type = scalar_quantization, scalar_quantization_b...
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `infinity`

```
statement ok
COPY test_knn_ivf_l2 FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)


## K

### `knn_scan`

```
# copy to create another new block
# there will has 2 knn_scan operator to scan the blocks, and one merge_knn to merge
statement ok
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)


## M

### `MATCH`

```
query I
SELECT c1 FROM test_knn_ivf_l2 SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'l2', 3);
----
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `merge`

```
# copy to create another new block
# there will has 2 knn_scan operator to scan the blocks, and one merge_knn to merge
statement ok
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `merge_knn`

```
# copy to create another new block
# there will has 2 knn_scan operator to scan the blocks, and one merge_knn to merge
statement ok
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `metric`

```

# metric l2 will be in descending order. The query will return row 4, 3, 2
query I
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)


## N

### `new`

```

# copy to create another new block
# there will has 2 knn_scan operator to scan the blocks, and one merge_knn to merge
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `nprobe`

```
query I
SELECT c1 FROM test_knn_ivf_l2 SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'l2', 3) WITH (nprobe = 10);
----
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)


## O

### `one`

```

# copy to create one block
# the csv has 4 rows, the l2 distance to target([0.3, 0.3, 0.2, 0.2]) is:
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `operator`

```
# copy to create another new block
# there will has 2 knn_scan operator to scan the blocks, and one merge_knn to merge
statement ok
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `order`

```

# metric l2 will be in descending order. The query will return row 4, 3, 2
query I
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)


## P

### `product_quantization`

```
statement ok
CREATE INDEX idx_ivf_l2_pq ON test_knn_ivf_l2 (c2) USING IVF WITH (metric = l2, storage_type = product_quantization, product_quantization...
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `product_quantization_subspace_bits`

```
statement ok
CREATE INDEX idx_ivf_l2_pq ON test_knn_ivf_l2 (c2) USING IVF WITH (metric = l2, storage_type = product_quantization, product_quantization...
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `product_quantization_subspace_num`

```
statement ok
CREATE INDEX idx_ivf_l2_pq ON test_knn_ivf_l2 (c2) USING IVF WITH (metric = l2, storage_type = product_quantization, product_quantization...
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)


## Q

### `query`

```

# metric l2 will be in descending order. The query will return row 4, 3, 2
query I
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)


## R

### `return`

```

# metric l2 will be in descending order. The query will return row 4, 3, 2
query I
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `row`

```
# copy to create one block
# the csv has 4 rows, the l2 distance to target([0.3, 0.3, 0.2, 0.2]) is:
# 1. 0.2^2 + 0.1^2 + 0.1^2 + 0.4^2 = 0.22
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `rows`

```
# copy to create one block
# the csv has 4 rows, the l2 distance to target([0.3, 0.3, 0.2, 0.2]) is:
# 1. 0.2^2 + 0.1^2 + 0.1^2 + 0.4^2 = 0.22
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)


## S

### `SEARCH`

```
query I
SELECT c1 FROM test_knn_ivf_l2 SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'l2', 3);
----
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `SELECT`

```
query I
SELECT c1 FROM test_knn_ivf_l2 SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'l2', 3);
----
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `scalar_quantization`

```
statement ok
CREATE INDEX idx_ivf_l2_sq ON test_knn_ivf_l2 (c2) USING IVF WITH (metric = l2, storage_type = scalar_quantization, scalar_quantization_b...
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `scalar_quantization_bits`

```
statement ok
CREATE INDEX idx_ivf_l2_sq ON test_knn_ivf_l2 (c2) USING IVF WITH (metric = l2, storage_type = scalar_quantization, scalar_quantization_b...
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `scan`

```
# copy to create another new block
# there will has 2 knn_scan operator to scan the blocks, and one merge_knn to merge
statement ok
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `statement`

```
statement ok
DROP TABLE IF EXISTS test_knn_ivf_l2;
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `storage_type`

```
statement ok
CREATE INDEX idx_ivf_l2_pq ON test_knn_ivf_l2 (c2) USING IVF WITH (metric = l2, storage_type = product_quantization, product_quantization...
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS test_knn_ivf_l2;

```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `The`

```

# metric l2 will be in descending order. The query will return row 4, 3, 2
query I
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `target`

```
# copy to create one block
# the csv has 4 rows, the l2 distance to target([0.3, 0.3, 0.2, 0.2]) is:
# 1. 0.2^2 + 0.1^2 + 0.1^2 + 0.4^2 = 0.22
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `test_data`

```
statement ok
COPY test_knn_ivf_l2 FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `test_knn_ivf_l2`

```
statement ok
DROP TABLE IF EXISTS test_knn_ivf_l2;

```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `the`

```
# copy to create one block
# the csv has 4 rows, the l2 distance to target([0.3, 0.3, 0.2, 0.2]) is:
# 1. 0.2^2 + 0.1^2 + 0.1^2 + 0.4^2 = 0.22
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `there`

```
# copy to create another new block
# there will has 2 knn_scan operator to scan the blocks, and one merge_knn to merge
statement ok
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)


## U

### `USING`

```
statement ok
CREATE INDEX idx_ivf__l2 ON test_knn_ivf_l2 (c2) USING IVF WITH (metric = l2);

```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)


## V

### `VECTOR`

```
query I
SELECT c1 FROM test_knn_ivf_l2 SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'l2', 3);
----
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `var`

```
statement ok
COPY test_knn_ivf_l2 FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)


## W

### `WITH`

```
statement ok
COPY test_knn_ivf_l2 FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)

### `will`

```

# metric l2 will be in descending order. The query will return row 4, 3, 2
query I
```

[↑ Back to docs](test_knn_ivf_l2_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
