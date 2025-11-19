# Keywords Index: test_compact_import_insert.slt

**Source:** `test/sql/dml/compact/test_compact_import_insert.slt`
**Total Keywords:** 27

---


## C

### `COMPACT`

```
query I
COMPACT TABLE test_compact_import_delete;
----
```

[↑ Back to docs](test_compact_import_insert_slt_docs.md)

### `COPY`

```
query I
COPY test_compact_import_delete FROM '/var/infinity/test_data/embedding_int_dim3.csv' WITH (DELIMITER ',', FORMAT CSV);
----
```

[↑ Back to docs](test_compact_import_insert_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE test_compact_import_delete (c1 INT, c2 EMBEDDING(int, 3));

```

[↑ Back to docs](test_compact_import_insert_slt_docs.md)

### `CSV`

```
query I
COPY test_compact_import_delete FROM '/var/infinity/test_data/embedding_int_dim3.csv' WITH (DELIMITER ',', FORMAT CSV);
----
```

[↑ Back to docs](test_compact_import_insert_slt_docs.md)

### `csv`

```
query I
COPY test_compact_import_delete FROM '/var/infinity/test_data/embedding_int_dim3.csv' WITH (DELIMITER ',', FORMAT CSV);
----
```

[↑ Back to docs](test_compact_import_insert_slt_docs.md)


## D

### `DELIMITER`

```
query I
COPY test_compact_import_delete FROM '/var/infinity/test_data/embedding_int_dim3.csv' WITH (DELIMITER ',', FORMAT CSV);
----
```

[↑ Back to docs](test_compact_import_insert_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS test_compact_import_delete;

```

[↑ Back to docs](test_compact_import_insert_slt_docs.md)


## E

### `EMBEDDING`

```
statement ok
CREATE TABLE test_compact_import_delete (c1 INT, c2 EMBEDDING(int, 3));

```

[↑ Back to docs](test_compact_import_insert_slt_docs.md)

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS test_compact_import_delete;

```

[↑ Back to docs](test_compact_import_insert_slt_docs.md)

### `embedding_int_dim3`

```
query I
COPY test_compact_import_delete FROM '/var/infinity/test_data/embedding_int_dim3.csv' WITH (DELIMITER ',', FORMAT CSV);
----
```

[↑ Back to docs](test_compact_import_insert_slt_docs.md)


## F

### `FORMAT`

```
query I
COPY test_compact_import_delete FROM '/var/infinity/test_data/embedding_int_dim3.csv' WITH (DELIMITER ',', FORMAT CSV);
----
```

[↑ Back to docs](test_compact_import_insert_slt_docs.md)

### `FROM`

```
query I
COPY test_compact_import_delete FROM '/var/infinity/test_data/embedding_int_dim3.csv' WITH (DELIMITER ',', FORMAT CSV);
----
```

[↑ Back to docs](test_compact_import_insert_slt_docs.md)


## I

### `INSERT`

```
query I
INSERT INTO test_compact_import_delete VALUES (13, [14,15,16]), (17, [18,19,20]);
----
```

[↑ Back to docs](test_compact_import_insert_slt_docs.md)

### `INT`

```
statement ok
CREATE TABLE test_compact_import_delete (c1 INT, c2 EMBEDDING(int, 3));

```

[↑ Back to docs](test_compact_import_insert_slt_docs.md)

### `INTO`

```
query I
INSERT INTO test_compact_import_delete VALUES (13, [14,15,16]), (17, [18,19,20]);
----
```

[↑ Back to docs](test_compact_import_insert_slt_docs.md)

### `infinity`

```
query I
COPY test_compact_import_delete FROM '/var/infinity/test_data/embedding_int_dim3.csv' WITH (DELIMITER ',', FORMAT CSV);
----
```

[↑ Back to docs](test_compact_import_insert_slt_docs.md)

### `int`

```
statement ok
CREATE TABLE test_compact_import_delete (c1 INT, c2 EMBEDDING(int, 3));

```

[↑ Back to docs](test_compact_import_insert_slt_docs.md)


## Q

### `query`

```

query I
COPY test_compact_import_delete FROM '/var/infinity/test_data/embedding_int_dim3.csv' WITH (DELIMITER ',', FORMAT CSV);
```

[↑ Back to docs](test_compact_import_insert_slt_docs.md)


## R

### `rowsort`

```

query II rowsort
SELECT * FROM test_compact_import_delete;
```

[↑ Back to docs](test_compact_import_insert_slt_docs.md)


## S

### `SELECT`

```
query II rowsort
SELECT * FROM test_compact_import_delete;
----
```

[↑ Back to docs](test_compact_import_insert_slt_docs.md)

### `statement`

```
statement ok
DROP TABLE IF EXISTS test_compact_import_delete;
```

[↑ Back to docs](test_compact_import_insert_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS test_compact_import_delete;

```

[↑ Back to docs](test_compact_import_insert_slt_docs.md)

### `test_compact_import_delete`

```
statement ok
DROP TABLE IF EXISTS test_compact_import_delete;

```

[↑ Back to docs](test_compact_import_insert_slt_docs.md)

### `test_data`

```
query I
COPY test_compact_import_delete FROM '/var/infinity/test_data/embedding_int_dim3.csv' WITH (DELIMITER ',', FORMAT CSV);
----
```

[↑ Back to docs](test_compact_import_insert_slt_docs.md)


## V

### `VALUES`

```
query I
INSERT INTO test_compact_import_delete VALUES (13, [14,15,16]), (17, [18,19,20]);
----
```

[↑ Back to docs](test_compact_import_insert_slt_docs.md)

### `var`

```
query I
COPY test_compact_import_delete FROM '/var/infinity/test_data/embedding_int_dim3.csv' WITH (DELIMITER ',', FORMAT CSV);
----
```

[↑ Back to docs](test_compact_import_insert_slt_docs.md)


## W

### `WITH`

```
query I
COPY test_compact_import_delete FROM '/var/infinity/test_data/embedding_int_dim3.csv' WITH (DELIMITER ',', FORMAT CSV);
----
```

[↑ Back to docs](test_compact_import_insert_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
