# Keywords Index: test_compact_many_index.slt

**Source:** `test/sql/dml/compact/test_compact_many_index.slt`
**Total Keywords:** 37

---


## C

### `COMPACT`

```
statement ok
COMPACT TABLE tbl1;

```

[↑ Back to docs](test_compact_many_index_slt_docs.md)

### `COPY`

```
statement ok
COPY tbl1 FROM '/var/infinity/test_data/embedding_2.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_compact_many_index_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE tbl1(c1 EMBEDDING(FLOAT,2), c2 EMBEDDING(FLOAT, 4), c3 EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](test_compact_many_index_slt_docs.md)

### `CSV`

```
statement ok
COPY tbl1 FROM '/var/infinity/test_data/embedding_2.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_compact_many_index_slt_docs.md)

### `csv`

```
statement ok
COPY tbl1 FROM '/var/infinity/test_data/embedding_2.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_compact_many_index_slt_docs.md)


## D

### `DELIMITER`

```
statement ok
COPY tbl1 FROM '/var/infinity/test_data/embedding_2.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_compact_many_index_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS tbl1;

```

[↑ Back to docs](test_compact_many_index_slt_docs.md)


## E

### `EMBEDDING`

```
statement ok
CREATE TABLE tbl1(c1 EMBEDDING(FLOAT,2), c2 EMBEDDING(FLOAT, 4), c3 EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](test_compact_many_index_slt_docs.md)

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS tbl1;

```

[↑ Back to docs](test_compact_many_index_slt_docs.md)

### `ef_construction`

```
statement ok
CREATE INDEX idx1 ON tbl1 (c1) USING Hnsw WITH (M = 16, ef_construction = 200, metric = l2);

```

[↑ Back to docs](test_compact_many_index_slt_docs.md)

### `embedding_2`

```
statement ok
COPY tbl1 FROM '/var/infinity/test_data/embedding_2.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_compact_many_index_slt_docs.md)

### `embedding_3`

```
statement ok
COPY tbl2 FROM '/var/infinity/test_data/embedding_3.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_compact_many_index_slt_docs.md)


## F

### `FLOAT`

```
statement ok
CREATE TABLE tbl1(c1 EMBEDDING(FLOAT,2), c2 EMBEDDING(FLOAT, 4), c3 EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](test_compact_many_index_slt_docs.md)

### `FORMAT`

```
statement ok
COPY tbl1 FROM '/var/infinity/test_data/embedding_2.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_compact_many_index_slt_docs.md)

### `FROM`

```
statement ok
COPY tbl1 FROM '/var/infinity/test_data/embedding_2.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_compact_many_index_slt_docs.md)

### `float`

```
query I
SELECT c1 FROM tbl1 SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'l2', 3);
----
```

[↑ Back to docs](test_compact_many_index_slt_docs.md)


## H

### `Hnsw`

```
statement ok
CREATE INDEX idx1 ON tbl1 (c1) USING Hnsw WITH (M = 16, ef_construction = 200, metric = l2);

```

[↑ Back to docs](test_compact_many_index_slt_docs.md)


## I

### `INDEX`

```
statement ok
CREATE INDEX idx1 ON tbl1 (c1) USING Hnsw WITH (M = 16, ef_construction = 200, metric = l2);

```

[↑ Back to docs](test_compact_many_index_slt_docs.md)

### `INT`

```
statement ok
CREATE TABLE tbl2(c1 INT, c2 EMBEDDING(FLOAT, 4), c3 EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](test_compact_many_index_slt_docs.md)

### `idx1`

```
statement ok
CREATE INDEX idx1 ON tbl1 (c1) USING Hnsw WITH (M = 16, ef_construction = 200, metric = l2);

```

[↑ Back to docs](test_compact_many_index_slt_docs.md)

### `idx2`

```
statement ok
CREATE INDEX idx2 ON tbl1 (c2) USING Hnsw WITH (M = 16, ef_construction = 200, metric = l2);

```

[↑ Back to docs](test_compact_many_index_slt_docs.md)

### `idx3`

```
statement ok
CREATE INDEX idx3 ON tbl1 (c3) USING Hnsw WITH (M = 16, ef_construction = 200, metric = l2);

```

[↑ Back to docs](test_compact_many_index_slt_docs.md)

### `infinity`

```
statement ok
COPY tbl1 FROM '/var/infinity/test_data/embedding_2.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_compact_many_index_slt_docs.md)


## M

### `MATCH`

```
query I
SELECT c1 FROM tbl1 SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'l2', 3);
----
```

[↑ Back to docs](test_compact_many_index_slt_docs.md)

### `metric`

```
statement ok
CREATE INDEX idx1 ON tbl1 (c1) USING Hnsw WITH (M = 16, ef_construction = 200, metric = l2);

```

[↑ Back to docs](test_compact_many_index_slt_docs.md)


## Q

### `query`

```

query I
SELECT c1 FROM tbl1 SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'l2', 3);
```

[↑ Back to docs](test_compact_many_index_slt_docs.md)


## S

### `SEARCH`

```
query I
SELECT c1 FROM tbl1 SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'l2', 3);
----
```

[↑ Back to docs](test_compact_many_index_slt_docs.md)

### `SELECT`

```
query I
SELECT c1 FROM tbl1 SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'l2', 3);
----
```

[↑ Back to docs](test_compact_many_index_slt_docs.md)

### `statement`

```
statement ok
DROP TABLE IF EXISTS tbl1;
```

[↑ Back to docs](test_compact_many_index_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS tbl1;

```

[↑ Back to docs](test_compact_many_index_slt_docs.md)

### `tbl1`

```
statement ok
DROP TABLE IF EXISTS tbl1;

```

[↑ Back to docs](test_compact_many_index_slt_docs.md)

### `tbl2`

```
statement ok
DROP TABLE IF EXISTS tbl2;

```

[↑ Back to docs](test_compact_many_index_slt_docs.md)

### `test_data`

```
statement ok
COPY tbl1 FROM '/var/infinity/test_data/embedding_2.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_compact_many_index_slt_docs.md)


## U

### `USING`

```
statement ok
CREATE INDEX idx1 ON tbl1 (c1) USING Hnsw WITH (M = 16, ef_construction = 200, metric = l2);

```

[↑ Back to docs](test_compact_many_index_slt_docs.md)


## V

### `VECTOR`

```
query I
SELECT c1 FROM tbl1 SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'l2', 3);
----
```

[↑ Back to docs](test_compact_many_index_slt_docs.md)

### `var`

```
statement ok
COPY tbl1 FROM '/var/infinity/test_data/embedding_2.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_compact_many_index_slt_docs.md)


## W

### `WITH`

```
statement ok
COPY tbl1 FROM '/var/infinity/test_data/embedding_2.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_compact_many_index_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
