# Keywords Index: test_knn_sparse_bmp_realtime.slt

**Source:** `test/sql/dql/knn/sparse/test_knn_sparse_bmp_realtime.slt`
**Total Keywords:** 29

---


## A

### `ALTER`

```
statement ok
ALTER idx1 ON test_knn_sparse_bmp WITH (topk = 3);

```

[↑ Back to docs](test_knn_sparse_bmp_realtime_slt_docs.md)


## B

### `Bmp`

```
statement ok
CREATE INDEX idx1 ON test_knn_sparse_bmp (col2) USING Bmp WITH (block_size = 8, compress_type = compress);

```

[↑ Back to docs](test_knn_sparse_bmp_realtime_slt_docs.md)

### `block_size`

```
statement ok
CREATE INDEX idx1 ON test_knn_sparse_bmp (col2) USING Bmp WITH (block_size = 8, compress_type = compress);

```

[↑ Back to docs](test_knn_sparse_bmp_realtime_slt_docs.md)


## C

### `CREATE`

```
statement ok
CREATE TABLE test_knn_sparse_bmp (col1 INT, col2 SPARSE(FLOAT,100));

```

[↑ Back to docs](test_knn_sparse_bmp_realtime_slt_docs.md)

### `col1`

```
statement ok
CREATE TABLE test_knn_sparse_bmp (col1 INT, col2 SPARSE(FLOAT,100));

```

[↑ Back to docs](test_knn_sparse_bmp_realtime_slt_docs.md)

### `col2`

```
statement ok
CREATE TABLE test_knn_sparse_bmp (col1 INT, col2 SPARSE(FLOAT,100));

```

[↑ Back to docs](test_knn_sparse_bmp_realtime_slt_docs.md)

### `compress`

```
statement ok
CREATE INDEX idx1 ON test_knn_sparse_bmp (col2) USING Bmp WITH (block_size = 8, compress_type = compress);

```

[↑ Back to docs](test_knn_sparse_bmp_realtime_slt_docs.md)

### `compress_type`

```
statement ok
CREATE INDEX idx1 ON test_knn_sparse_bmp (col2) USING Bmp WITH (block_size = 8, compress_type = compress);

```

[↑ Back to docs](test_knn_sparse_bmp_realtime_slt_docs.md)


## D

### `DROP`

```
statement ok
DROP TABLE IF EXISTS test_knn_sparse_bmp;

```

[↑ Back to docs](test_knn_sparse_bmp_realtime_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS test_knn_sparse_bmp;

```

[↑ Back to docs](test_knn_sparse_bmp_realtime_slt_docs.md)


## F

### `FLOAT`

```
statement ok
CREATE TABLE test_knn_sparse_bmp (col1 INT, col2 SPARSE(FLOAT,100));

```

[↑ Back to docs](test_knn_sparse_bmp_realtime_slt_docs.md)

### `FROM`

```
query I
SELECT col1 FROM test_knn_sparse_bmp SEARCH MATCH SPARSE (col2, [0:1.0,20:2.0,80:3.0], 'ip', 3);
----
```

[↑ Back to docs](test_knn_sparse_bmp_realtime_slt_docs.md)


## I

### `INDEX`

```
statement ok
CREATE INDEX idx1 ON test_knn_sparse_bmp (col2) USING Bmp WITH (block_size = 8, compress_type = compress);

```

[↑ Back to docs](test_knn_sparse_bmp_realtime_slt_docs.md)

### `INSERT`

```
statement ok
INSERT INTO test_knn_sparse_bmp VALUES (1,[0:1.0,10:1.0,20:1.0,30:1.0,40:1.0,50:1.0,60:1.0,70:1.0,80:1.0,90:1.0]);

```

[↑ Back to docs](test_knn_sparse_bmp_realtime_slt_docs.md)

### `INT`

```
statement ok
CREATE TABLE test_knn_sparse_bmp (col1 INT, col2 SPARSE(FLOAT,100));

```

[↑ Back to docs](test_knn_sparse_bmp_realtime_slt_docs.md)

### `INTO`

```
statement ok
INSERT INTO test_knn_sparse_bmp VALUES (1,[0:1.0,10:1.0,20:1.0,30:1.0,40:1.0,50:1.0,60:1.0,70:1.0,80:1.0,90:1.0]);

```

[↑ Back to docs](test_knn_sparse_bmp_realtime_slt_docs.md)

### `idx1`

```
statement ok
CREATE INDEX idx1 ON test_knn_sparse_bmp (col2) USING Bmp WITH (block_size = 8, compress_type = compress);

```

[↑ Back to docs](test_knn_sparse_bmp_realtime_slt_docs.md)


## M

### `MATCH`

```
query I
SELECT col1 FROM test_knn_sparse_bmp SEARCH MATCH SPARSE (col2, [0:1.0,20:2.0,80:3.0], 'ip', 3);
----
```

[↑ Back to docs](test_knn_sparse_bmp_realtime_slt_docs.md)


## Q

### `query`

```

query I
SELECT col1 FROM test_knn_sparse_bmp SEARCH MATCH SPARSE (col2, [0:1.0,20:2.0,80:3.0], 'ip', 3);
```

[↑ Back to docs](test_knn_sparse_bmp_realtime_slt_docs.md)


## S

### `SEARCH`

```
query I
SELECT col1 FROM test_knn_sparse_bmp SEARCH MATCH SPARSE (col2, [0:1.0,20:2.0,80:3.0], 'ip', 3);
----
```

[↑ Back to docs](test_knn_sparse_bmp_realtime_slt_docs.md)

### `SELECT`

```
query I
SELECT col1 FROM test_knn_sparse_bmp SEARCH MATCH SPARSE (col2, [0:1.0,20:2.0,80:3.0], 'ip', 3);
----
```

[↑ Back to docs](test_knn_sparse_bmp_realtime_slt_docs.md)

### `SPARSE`

```
statement ok
CREATE TABLE test_knn_sparse_bmp (col1 INT, col2 SPARSE(FLOAT,100));

```

[↑ Back to docs](test_knn_sparse_bmp_realtime_slt_docs.md)

### `statement`

```
statement ok
DROP TABLE IF EXISTS test_knn_sparse_bmp;
```

[↑ Back to docs](test_knn_sparse_bmp_realtime_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS test_knn_sparse_bmp;

```

[↑ Back to docs](test_knn_sparse_bmp_realtime_slt_docs.md)

### `test_knn_sparse_bmp`

```
statement ok
DROP TABLE IF EXISTS test_knn_sparse_bmp;

```

[↑ Back to docs](test_knn_sparse_bmp_realtime_slt_docs.md)

### `topk`

```
statement ok
ALTER idx1 ON test_knn_sparse_bmp WITH (topk = 3);

```

[↑ Back to docs](test_knn_sparse_bmp_realtime_slt_docs.md)


## U

### `USING`

```
statement ok
CREATE INDEX idx1 ON test_knn_sparse_bmp (col2) USING Bmp WITH (block_size = 8, compress_type = compress);

```

[↑ Back to docs](test_knn_sparse_bmp_realtime_slt_docs.md)


## V

### `VALUES`

```
statement ok
INSERT INTO test_knn_sparse_bmp VALUES (1,[0:1.0,10:1.0,20:1.0,30:1.0,40:1.0,50:1.0,60:1.0,70:1.0,80:1.0,90:1.0]);

```

[↑ Back to docs](test_knn_sparse_bmp_realtime_slt_docs.md)


## W

### `WITH`

```
statement ok
CREATE INDEX idx1 ON test_knn_sparse_bmp (col2) USING Bmp WITH (block_size = 8, compress_type = compress);

```

[↑ Back to docs](test_knn_sparse_bmp_realtime_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
