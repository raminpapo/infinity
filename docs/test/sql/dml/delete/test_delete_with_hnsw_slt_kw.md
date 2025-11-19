# Keywords Index: test_delete_with_hnsw.slt

**Source:** `test/sql/dml/delete/test_delete_with_hnsw.slt`
**Total Keywords:** 35

---


## C

### `COPY`

```
query I
COPY test_delete_with_hnsw FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);
----
```

[↑ Back to docs](test_delete_with_hnsw_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE test_delete_with_hnsw (c1 INT, c2 EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](test_delete_with_hnsw_slt_docs.md)

### `CSV`

```
query I
COPY test_delete_with_hnsw FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);
----
```

[↑ Back to docs](test_delete_with_hnsw_slt_docs.md)

### `csv`

```
query I
COPY test_delete_with_hnsw FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);
----
```

[↑ Back to docs](test_delete_with_hnsw_slt_docs.md)


## D

### `DELETE`

```
statement ok
DELETE FROM test_delete_with_hnsw WHERE c1 = 8;

```

[↑ Back to docs](test_delete_with_hnsw_slt_docs.md)

### `DELIMITER`

```
query I
COPY test_delete_with_hnsw FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);
----
```

[↑ Back to docs](test_delete_with_hnsw_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS test_delete_with_hnsw;

```

[↑ Back to docs](test_delete_with_hnsw_slt_docs.md)

### `dist`

```

# 2, dist: 0.22
# 4, dist: 0.1
```

[↑ Back to docs](test_delete_with_hnsw_slt_docs.md)


## E

### `EMBEDDING`

```
statement ok
CREATE TABLE test_delete_with_hnsw (c1 INT, c2 EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](test_delete_with_hnsw_slt_docs.md)

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS test_delete_with_hnsw;

```

[↑ Back to docs](test_delete_with_hnsw_slt_docs.md)

### `ef_construction`

```
statement ok
CREATE INDEX idx1 ON test_delete_with_hnsw (c2) USING Hnsw WITH (M = 16, ef_construction = 200, metric = l2);

```

[↑ Back to docs](test_delete_with_hnsw_slt_docs.md)

### `embedding_float_dim4`

```
query I
COPY test_delete_with_hnsw FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);
----
```

[↑ Back to docs](test_delete_with_hnsw_slt_docs.md)


## F

### `FLOAT`

```
statement ok
CREATE TABLE test_delete_with_hnsw (c1 INT, c2 EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](test_delete_with_hnsw_slt_docs.md)

### `FORMAT`

```
query I
COPY test_delete_with_hnsw FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);
----
```

[↑ Back to docs](test_delete_with_hnsw_slt_docs.md)

### `FROM`

```
query I
COPY test_delete_with_hnsw FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);
----
```

[↑ Back to docs](test_delete_with_hnsw_slt_docs.md)

### `float`

```
query I
COPY test_delete_with_hnsw FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);
----
```

[↑ Back to docs](test_delete_with_hnsw_slt_docs.md)


## H

### `Hnsw`

```
statement ok
CREATE INDEX idx1 ON test_delete_with_hnsw (c2) USING Hnsw WITH (M = 16, ef_construction = 200, metric = l2);

```

[↑ Back to docs](test_delete_with_hnsw_slt_docs.md)


## I

### `INDEX`

```
statement ok
CREATE INDEX idx1 ON test_delete_with_hnsw (c2) USING Hnsw WITH (M = 16, ef_construction = 200, metric = l2);

```

[↑ Back to docs](test_delete_with_hnsw_slt_docs.md)

### `INT`

```
statement ok
CREATE TABLE test_delete_with_hnsw (c1 INT, c2 EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](test_delete_with_hnsw_slt_docs.md)

### `idx1`

```
statement ok
CREATE INDEX idx1 ON test_delete_with_hnsw (c2) USING Hnsw WITH (M = 16, ef_construction = 200, metric = l2);

```

[↑ Back to docs](test_delete_with_hnsw_slt_docs.md)

### `infinity`

```
query I
COPY test_delete_with_hnsw FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);
----
```

[↑ Back to docs](test_delete_with_hnsw_slt_docs.md)


## M

### `MATCH`

```
query I
SELECT c1 FROM test_delete_with_hnsw SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'l2', 3) WITH (ef = 4);
----
```

[↑ Back to docs](test_delete_with_hnsw_slt_docs.md)

### `metric`

```
statement ok
CREATE INDEX idx1 ON test_delete_with_hnsw (c2) USING Hnsw WITH (M = 16, ef_construction = 200, metric = l2);

```

[↑ Back to docs](test_delete_with_hnsw_slt_docs.md)


## Q

### `query`

```
# 8, dist: 0.02
query I
COPY test_delete_with_hnsw FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);
```

[↑ Back to docs](test_delete_with_hnsw_slt_docs.md)


## S

### `SEARCH`

```
query I
SELECT c1 FROM test_delete_with_hnsw SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'l2', 3) WITH (ef = 4);
----
```

[↑ Back to docs](test_delete_with_hnsw_slt_docs.md)

### `SELECT`

```
query I
SELECT c1 FROM test_delete_with_hnsw SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'l2', 3) WITH (ef = 4);
----
```

[↑ Back to docs](test_delete_with_hnsw_slt_docs.md)

### `statement`

```
statement ok
DROP TABLE IF EXISTS test_delete_with_hnsw;
```

[↑ Back to docs](test_delete_with_hnsw_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS test_delete_with_hnsw;

```

[↑ Back to docs](test_delete_with_hnsw_slt_docs.md)

### `test_data`

```
query I
COPY test_delete_with_hnsw FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);
----
```

[↑ Back to docs](test_delete_with_hnsw_slt_docs.md)

### `test_delete_with_hnsw`

```
statement ok
DROP TABLE IF EXISTS test_delete_with_hnsw;

```

[↑ Back to docs](test_delete_with_hnsw_slt_docs.md)


## U

### `USING`

```
statement ok
CREATE INDEX idx1 ON test_delete_with_hnsw (c2) USING Hnsw WITH (M = 16, ef_construction = 200, metric = l2);

```

[↑ Back to docs](test_delete_with_hnsw_slt_docs.md)


## V

### `VECTOR`

```
query I
SELECT c1 FROM test_delete_with_hnsw SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'l2', 3) WITH (ef = 4);
----
```

[↑ Back to docs](test_delete_with_hnsw_slt_docs.md)

### `var`

```
query I
COPY test_delete_with_hnsw FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);
----
```

[↑ Back to docs](test_delete_with_hnsw_slt_docs.md)


## W

### `WHERE`

```
statement ok
DELETE FROM test_delete_with_hnsw WHERE c1 = 8;

```

[↑ Back to docs](test_delete_with_hnsw_slt_docs.md)

### `WITH`

```
query I
COPY test_delete_with_hnsw FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);
----
```

[↑ Back to docs](test_delete_with_hnsw_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
