# Keywords Index: test_dump_index.slt

**Source:** `test/sql/dml/mem_index/test_dump_index.slt`
**Total Keywords:** 27

---


## C

### `CREATE`

```
statement ok
CREATE TABLE test_dump_hnsw_index (c1 INTEGER, c2 EMBEDDING(FLOAT, 16));

```

[↑ Back to docs](test_dump_index_slt_docs.md)


## D

### `DROP`

```
statement ok
DROP TABLE IF EXISTS test_dump_hnsw_index;

```

[↑ Back to docs](test_dump_index_slt_docs.md)

### `DUMP`

```
statement ok
DUMP INDEX idx1 ON test_dump_hnsw_index;

```

[↑ Back to docs](test_dump_index_slt_docs.md)


## E

### `EMBEDDING`

```
statement ok
CREATE TABLE test_dump_hnsw_index (c1 INTEGER, c2 EMBEDDING(FLOAT, 16));

```

[↑ Back to docs](test_dump_index_slt_docs.md)

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS test_dump_hnsw_index;

```

[↑ Back to docs](test_dump_index_slt_docs.md)

### `ef_construction`

```
statement ok
CREATE INDEX idx1 ON test_dump_hnsw_index(c2) USING Hnsw WITH (M = 16, ef_construction = 200, metric = l2);

```

[↑ Back to docs](test_dump_index_slt_docs.md)


## F

### `FLOAT`

```
statement ok
CREATE TABLE test_dump_hnsw_index (c1 INTEGER, c2 EMBEDDING(FLOAT, 16));

```

[↑ Back to docs](test_dump_index_slt_docs.md)

### `FROM`

```
query I
SELECT c1 FROM test_dump_hnsw_index SEARCH MATCH VECTOR (c2, [10,10,10,10,10,10,10,10,10,10,10,10,10,10,10,10], 'float', 'l2', 1) WITH (ef = 8...
```

[↑ Back to docs](test_dump_index_slt_docs.md)

### `float`

```
query I
SELECT c1 FROM test_dump_hnsw_index SEARCH MATCH VECTOR (c2, [10,10,10,10,10,10,10,10,10,10,10,10,10,10,10,10], 'float', 'l2', 1) WITH (ef = 8...
```

[↑ Back to docs](test_dump_index_slt_docs.md)


## H

### `Hnsw`

```
statement ok
CREATE INDEX idx1 ON test_dump_hnsw_index(c2) USING Hnsw WITH (M = 16, ef_construction = 200, metric = l2);

```

[↑ Back to docs](test_dump_index_slt_docs.md)


## I

### `INDEX`

```
statement ok
CREATE INDEX idx1 ON test_dump_hnsw_index(c2) USING Hnsw WITH (M = 16, ef_construction = 200, metric = l2);

```

[↑ Back to docs](test_dump_index_slt_docs.md)

### `INSERT`

```
statement ok
INSERT INTO test_dump_hnsw_index VALUES (0, [0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0]), (1, [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1]), (2, [2,2,2,2,2,2,...
```

[↑ Back to docs](test_dump_index_slt_docs.md)

### `INTEGER`

```
statement ok
CREATE TABLE test_dump_hnsw_index (c1 INTEGER, c2 EMBEDDING(FLOAT, 16));

```

[↑ Back to docs](test_dump_index_slt_docs.md)

### `INTO`

```
statement ok
INSERT INTO test_dump_hnsw_index VALUES (0, [0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0]), (1, [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1]), (2, [2,2,2,2,2,2,...
```

[↑ Back to docs](test_dump_index_slt_docs.md)

### `idx1`

```
statement ok
CREATE INDEX idx1 ON test_dump_hnsw_index(c2) USING Hnsw WITH (M = 16, ef_construction = 200, metric = l2);

```

[↑ Back to docs](test_dump_index_slt_docs.md)


## M

### `MATCH`

```
query I
SELECT c1 FROM test_dump_hnsw_index SEARCH MATCH VECTOR (c2, [10,10,10,10,10,10,10,10,10,10,10,10,10,10,10,10], 'float', 'l2', 1) WITH (ef = 8...
```

[↑ Back to docs](test_dump_index_slt_docs.md)

### `metric`

```
statement ok
CREATE INDEX idx1 ON test_dump_hnsw_index(c2) USING Hnsw WITH (M = 16, ef_construction = 200, metric = l2);

```

[↑ Back to docs](test_dump_index_slt_docs.md)


## Q

### `query`

```

query I
SELECT c1 FROM test_dump_hnsw_index SEARCH MATCH VECTOR (c2, [10,10,10,10,10,10,10,10,10,10,10,10,10,10,10,10], 'float', 'l2', 1) WITH (ef = ...
```

[↑ Back to docs](test_dump_index_slt_docs.md)


## S

### `SEARCH`

```
query I
SELECT c1 FROM test_dump_hnsw_index SEARCH MATCH VECTOR (c2, [10,10,10,10,10,10,10,10,10,10,10,10,10,10,10,10], 'float', 'l2', 1) WITH (ef = 8...
```

[↑ Back to docs](test_dump_index_slt_docs.md)

### `SELECT`

```
query I
SELECT c1 FROM test_dump_hnsw_index SEARCH MATCH VECTOR (c2, [10,10,10,10,10,10,10,10,10,10,10,10,10,10,10,10], 'float', 'l2', 1) WITH (ef = 8...
```

[↑ Back to docs](test_dump_index_slt_docs.md)

### `statement`

```
statement ok
DROP TABLE IF EXISTS test_dump_hnsw_index;
```

[↑ Back to docs](test_dump_index_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS test_dump_hnsw_index;

```

[↑ Back to docs](test_dump_index_slt_docs.md)

### `test_dump_hnsw_index`

```
statement ok
DROP TABLE IF EXISTS test_dump_hnsw_index;

```

[↑ Back to docs](test_dump_index_slt_docs.md)


## U

### `USING`

```
statement ok
CREATE INDEX idx1 ON test_dump_hnsw_index(c2) USING Hnsw WITH (M = 16, ef_construction = 200, metric = l2);

```

[↑ Back to docs](test_dump_index_slt_docs.md)


## V

### `VALUES`

```
statement ok
INSERT INTO test_dump_hnsw_index VALUES (0, [0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0]), (1, [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1]), (2, [2,2,2,2,2,2,...
```

[↑ Back to docs](test_dump_index_slt_docs.md)

### `VECTOR`

```
query I
SELECT c1 FROM test_dump_hnsw_index SEARCH MATCH VECTOR (c2, [10,10,10,10,10,10,10,10,10,10,10,10,10,10,10,10], 'float', 'l2', 1) WITH (ef = 8...
```

[↑ Back to docs](test_dump_index_slt_docs.md)


## W

### `WITH`

```
statement ok
CREATE INDEX idx1 ON test_dump_hnsw_index(c2) USING Hnsw WITH (M = 16, ef_construction = 200, metric = l2);

```

[↑ Back to docs](test_dump_index_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
