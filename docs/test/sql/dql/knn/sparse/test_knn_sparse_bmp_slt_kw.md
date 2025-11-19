# Keywords Index: test_knn_sparse_bmp.slt

**Source:** `test/sql/dql/knn/sparse/test_knn_sparse_bmp.slt`
**Total Keywords:** 39

---


## A

### `ALTER`

```
statement ok
ALTER idx1 ON test_knn_sparse_bmp WITH (topk = 3);

```

[↑ Back to docs](test_knn_sparse_bmp_slt_docs.md)

### `alpha`

```
query I
SELECT col1 FROM test_knn_sparse_bmp SEARCH MATCH SPARSE (col2, [0:1.0,20:2.0,80:3.0], 'ip', 3) WITH (alpha = 1.0, beta = 1.0, tail = T);
----
```

[↑ Back to docs](test_knn_sparse_bmp_slt_docs.md)


## B

### `Bmp`

```
statement ok
CREATE INDEX idx1 ON test_knn_sparse_bmp (col2) USING Bmp WITH (block_size = 8, compress_type = compress);

```

[↑ Back to docs](test_knn_sparse_bmp_slt_docs.md)

### `beta`

```
query I
SELECT col1 FROM test_knn_sparse_bmp SEARCH MATCH SPARSE (col2, [0:1.0,20:2.0,80:3.0], 'ip', 3) WITH (alpha = 1.0, beta = 1.0, tail = T);
----
```

[↑ Back to docs](test_knn_sparse_bmp_slt_docs.md)

### `block_size`

```
statement ok
CREATE INDEX idx1 ON test_knn_sparse_bmp (col2) USING Bmp WITH (block_size = 8, compress_type = compress);

```

[↑ Back to docs](test_knn_sparse_bmp_slt_docs.md)


## C

### `COPY`

```
statement ok
COPY test_knn_sparse_bmp FROM '/var/infinity/test_data/sparse_knn.csv' WITH (FORMAT CSV);

```

[↑ Back to docs](test_knn_sparse_bmp_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE test_knn_sparse_bmp (col1 INT, col2 SPARSE(FLOAT,100));

```

[↑ Back to docs](test_knn_sparse_bmp_slt_docs.md)

### `CSV`

```
statement ok
COPY test_knn_sparse_bmp FROM '/var/infinity/test_data/sparse_knn.csv' WITH (FORMAT CSV);

```

[↑ Back to docs](test_knn_sparse_bmp_slt_docs.md)

### `col1`

```
statement ok
CREATE TABLE test_knn_sparse_bmp (col1 INT, col2 SPARSE(FLOAT,100));

```

[↑ Back to docs](test_knn_sparse_bmp_slt_docs.md)

### `col2`

```
statement ok
CREATE TABLE test_knn_sparse_bmp (col1 INT, col2 SPARSE(FLOAT,100));

```

[↑ Back to docs](test_knn_sparse_bmp_slt_docs.md)

### `compress`

```
statement ok
CREATE INDEX idx1 ON test_knn_sparse_bmp (col2) USING Bmp WITH (block_size = 8, compress_type = compress);

```

[↑ Back to docs](test_knn_sparse_bmp_slt_docs.md)

### `compress_type`

```
statement ok
CREATE INDEX idx1 ON test_knn_sparse_bmp (col2) USING Bmp WITH (block_size = 8, compress_type = compress);

```

[↑ Back to docs](test_knn_sparse_bmp_slt_docs.md)

### `csv`

```
statement ok
COPY test_knn_sparse_bmp FROM '/var/infinity/test_data/sparse_knn.csv' WITH (FORMAT CSV);

```

[↑ Back to docs](test_knn_sparse_bmp_slt_docs.md)


## D

### `DROP`

```
statement ok
DROP TABLE IF EXISTS test_knn_sparse_bmp;

```

[↑ Back to docs](test_knn_sparse_bmp_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS test_knn_sparse_bmp;

```

[↑ Back to docs](test_knn_sparse_bmp_slt_docs.md)


## F

### `FLOAT`

```
statement ok
CREATE TABLE test_knn_sparse_bmp (col1 INT, col2 SPARSE(FLOAT,100));

```

[↑ Back to docs](test_knn_sparse_bmp_slt_docs.md)

### `FORMAT`

```
statement ok
COPY test_knn_sparse_bmp FROM '/var/infinity/test_data/sparse_knn.csv' WITH (FORMAT CSV);

```

[↑ Back to docs](test_knn_sparse_bmp_slt_docs.md)

### `FROM`

```
statement ok
COPY test_knn_sparse_bmp FROM '/var/infinity/test_data/sparse_knn.csv' WITH (FORMAT CSV);

```

[↑ Back to docs](test_knn_sparse_bmp_slt_docs.md)


## I

### `INDEX`

```
statement ok
CREATE INDEX idx1 ON test_knn_sparse_bmp (col2) USING Bmp WITH (block_size = 8, compress_type = compress);

```

[↑ Back to docs](test_knn_sparse_bmp_slt_docs.md)

### `INT`

```
statement ok
CREATE TABLE test_knn_sparse_bmp (col1 INT, col2 SPARSE(FLOAT,100));

```

[↑ Back to docs](test_knn_sparse_bmp_slt_docs.md)

### `idx1`

```
statement ok
CREATE INDEX idx1 ON test_knn_sparse_bmp (col2) USING Bmp WITH (block_size = 8, compress_type = compress);

```

[↑ Back to docs](test_knn_sparse_bmp_slt_docs.md)

### `idx2`

```
statement ok
CREATE INDEX idx2 ON test_knn_sparse_bmp (col2) USING Bmp WITH (block_size = 16, compress_type = raww);

```

[↑ Back to docs](test_knn_sparse_bmp_slt_docs.md)

### `infinity`

```
statement ok
COPY test_knn_sparse_bmp FROM '/var/infinity/test_data/sparse_knn.csv' WITH (FORMAT CSV);

```

[↑ Back to docs](test_knn_sparse_bmp_slt_docs.md)


## M

### `MATCH`

```
query I
SELECT col1 FROM test_knn_sparse_bmp SEARCH MATCH SPARSE (col2, [0:1.0,20:2.0,80:3.0], 'ip', 3) USING INDEX(idx1);
----
```

[↑ Back to docs](test_knn_sparse_bmp_slt_docs.md)


## Q

### `query`

```

query I
SELECT col1 FROM test_knn_sparse_bmp SEARCH MATCH SPARSE (col2, [0:1.0,20:2.0,80:3.0], 'ip', 3) USING INDEX(idx1);
```

[↑ Back to docs](test_knn_sparse_bmp_slt_docs.md)


## R

### `raww`

```
statement ok
CREATE INDEX idx2 ON test_knn_sparse_bmp (col2) USING Bmp WITH (block_size = 16, compress_type = raww);

```

[↑ Back to docs](test_knn_sparse_bmp_slt_docs.md)


## S

### `SEARCH`

```
query I
SELECT col1 FROM test_knn_sparse_bmp SEARCH MATCH SPARSE (col2, [0:1.0,20:2.0,80:3.0], 'ip', 3) USING INDEX(idx1);
----
```

[↑ Back to docs](test_knn_sparse_bmp_slt_docs.md)

### `SELECT`

```
query I
SELECT col1 FROM test_knn_sparse_bmp SEARCH MATCH SPARSE (col2, [0:1.0,20:2.0,80:3.0], 'ip', 3) USING INDEX(idx1);
----
```

[↑ Back to docs](test_knn_sparse_bmp_slt_docs.md)

### `SPARSE`

```
statement ok
CREATE TABLE test_knn_sparse_bmp (col1 INT, col2 SPARSE(FLOAT,100));

```

[↑ Back to docs](test_knn_sparse_bmp_slt_docs.md)

### `sparse_knn`

```
statement ok
COPY test_knn_sparse_bmp FROM '/var/infinity/test_data/sparse_knn.csv' WITH (FORMAT CSV);

```

[↑ Back to docs](test_knn_sparse_bmp_slt_docs.md)

### `statement`

```
statement ok
DROP TABLE IF EXISTS test_knn_sparse_bmp;
```

[↑ Back to docs](test_knn_sparse_bmp_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS test_knn_sparse_bmp;

```

[↑ Back to docs](test_knn_sparse_bmp_slt_docs.md)

### `tail`

```
query I
SELECT col1 FROM test_knn_sparse_bmp SEARCH MATCH SPARSE (col2, [0:1.0,20:2.0,80:3.0], 'ip', 3) WITH (alpha = 1.0, beta = 1.0, tail = T);
----
```

[↑ Back to docs](test_knn_sparse_bmp_slt_docs.md)

### `test_data`

```
statement ok
COPY test_knn_sparse_bmp FROM '/var/infinity/test_data/sparse_knn.csv' WITH (FORMAT CSV);

```

[↑ Back to docs](test_knn_sparse_bmp_slt_docs.md)

### `test_knn_sparse_bmp`

```
statement ok
DROP TABLE IF EXISTS test_knn_sparse_bmp;

```

[↑ Back to docs](test_knn_sparse_bmp_slt_docs.md)

### `topk`

```
statement ok
ALTER idx1 ON test_knn_sparse_bmp WITH (topk = 3);

```

[↑ Back to docs](test_knn_sparse_bmp_slt_docs.md)


## U

### `USING`

```
statement ok
CREATE INDEX idx1 ON test_knn_sparse_bmp (col2) USING Bmp WITH (block_size = 8, compress_type = compress);

```

[↑ Back to docs](test_knn_sparse_bmp_slt_docs.md)


## V

### `var`

```
statement ok
COPY test_knn_sparse_bmp FROM '/var/infinity/test_data/sparse_knn.csv' WITH (FORMAT CSV);

```

[↑ Back to docs](test_knn_sparse_bmp_slt_docs.md)


## W

### `WITH`

```
statement ok
COPY test_knn_sparse_bmp FROM '/var/infinity/test_data/sparse_knn.csv' WITH (FORMAT CSV);

```

[↑ Back to docs](test_knn_sparse_bmp_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
