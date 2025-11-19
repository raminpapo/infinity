# Keywords Index: test_sparse_default.slt

**Source:** `test/sql/ddl/type/test_sparse_default.slt`
**Total Keywords:** 38

---


## B

### `BIT`

```
statement ok
CREATE TABLE test_sparse_default (col1 INT, col2 SPARSE(FLOAT, 30000) DEFAULT [], col3 SPARSE(BIT, 30000) DEFAULT []);

```

[↑ Back to docs](test_sparse_default_slt_docs.md)

### `bit`

```
col2 Sparse(float,int16,30000) (empty) (empty)
col3 Sparse(bit,int16,30000) (empty) (empty)

```

[↑ Back to docs](test_sparse_default_slt_docs.md)


## C

### `COLUMNS`

```
query I
SHOW TABLE test_sparse_default COLUMNS;
----
```

[↑ Back to docs](test_sparse_default_slt_docs.md)

### `COPY`

```
statement ok
COPY test_sparse_default FROM '/var/infinity/test_data/sparse_default.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_sparse_default_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE test_sparse_default (col1 INT, col2 SPARSE(FLOAT, 30000) DEFAULT [], col3 SPARSE(BIT, 30000) DEFAULT []);

```

[↑ Back to docs](test_sparse_default_slt_docs.md)

### `CSV`

```
statement ok
COPY test_sparse_default FROM '/var/infinity/test_data/sparse_default.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_sparse_default_slt_docs.md)

### `col1`

```
statement ok
CREATE TABLE test_sparse_default (col1 INT, col2 SPARSE(FLOAT, 30000) DEFAULT [], col3 SPARSE(BIT, 30000) DEFAULT []);

```

[↑ Back to docs](test_sparse_default_slt_docs.md)

### `col2`

```
statement ok
CREATE TABLE test_sparse_default (col1 INT, col2 SPARSE(FLOAT, 30000) DEFAULT [], col3 SPARSE(BIT, 30000) DEFAULT []);

```

[↑ Back to docs](test_sparse_default_slt_docs.md)

### `col3`

```
statement ok
CREATE TABLE test_sparse_default (col1 INT, col2 SPARSE(FLOAT, 30000) DEFAULT [], col3 SPARSE(BIT, 30000) DEFAULT []);

```

[↑ Back to docs](test_sparse_default_slt_docs.md)

### `csv`

```
statement ok
COPY test_sparse_default FROM '/var/infinity/test_data/sparse_default.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_sparse_default_slt_docs.md)


## D

### `DEFAULT`

```
statement ok
CREATE TABLE test_sparse_default (col1 INT, col2 SPARSE(FLOAT, 30000) DEFAULT [], col3 SPARSE(BIT, 30000) DEFAULT []);

```

[↑ Back to docs](test_sparse_default_slt_docs.md)

### `DELIMITER`

```
statement ok
COPY test_sparse_default FROM '/var/infinity/test_data/sparse_default.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_sparse_default_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS test_sparse_default;

```

[↑ Back to docs](test_sparse_default_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS test_sparse_default;

```

[↑ Back to docs](test_sparse_default_slt_docs.md)

### `empty`

```
----
col1 Integer Null (empty)
col2 Sparse(float,int16,30000) (empty) (empty)
```

[↑ Back to docs](test_sparse_default_slt_docs.md)


## F

### `FLOAT`

```
statement ok
CREATE TABLE test_sparse_default (col1 INT, col2 SPARSE(FLOAT, 30000) DEFAULT [], col3 SPARSE(BIT, 30000) DEFAULT []);

```

[↑ Back to docs](test_sparse_default_slt_docs.md)

### `FORMAT`

```
statement ok
COPY test_sparse_default FROM '/var/infinity/test_data/sparse_default.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_sparse_default_slt_docs.md)

### `FROM`

```
statement ok
COPY test_sparse_default FROM '/var/infinity/test_data/sparse_default.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_sparse_default_slt_docs.md)

### `float`

```
col1 Integer Null (empty)
col2 Sparse(float,int16,30000) (empty) (empty)
col3 Sparse(bit,int16,30000) (empty) (empty)
```

[↑ Back to docs](test_sparse_default_slt_docs.md)


## I

### `INT`

```
statement ok
CREATE TABLE test_sparse_default (col1 INT, col2 SPARSE(FLOAT, 30000) DEFAULT [], col3 SPARSE(BIT, 30000) DEFAULT []);

```

[↑ Back to docs](test_sparse_default_slt_docs.md)

### `Integer`

```
----
col1 Integer Null (empty)
col2 Sparse(float,int16,30000) (empty) (empty)
```

[↑ Back to docs](test_sparse_default_slt_docs.md)

### `infinity`

```
statement ok
COPY test_sparse_default FROM '/var/infinity/test_data/sparse_default.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_sparse_default_slt_docs.md)

### `int16`

```
col1 Integer Null (empty)
col2 Sparse(float,int16,30000) (empty) (empty)
col3 Sparse(bit,int16,30000) (empty) (empty)
```

[↑ Back to docs](test_sparse_default_slt_docs.md)


## J

### `JSONL`

```
statement ok
COPY test_sparse_default FROM '/var/infinity/test_data/sparse_default.jsonl' WITH ( DELIMITER ',', FORMAT JSONL);

```

[↑ Back to docs](test_sparse_default_slt_docs.md)

### `jsonl`

```
statement ok
COPY test_sparse_default FROM '/var/infinity/test_data/sparse_default.jsonl' WITH ( DELIMITER ',', FORMAT JSONL);

```

[↑ Back to docs](test_sparse_default_slt_docs.md)


## N

### `Null`

```
----
col1 Integer Null (empty)
col2 Sparse(float,int16,30000) (empty) (empty)
```

[↑ Back to docs](test_sparse_default_slt_docs.md)


## Q

### `query`

```

query I
SHOW TABLE test_sparse_default COLUMNS;
```

[↑ Back to docs](test_sparse_default_slt_docs.md)


## S

### `SELECT`

```
query I
SELECT * FROM test_sparse_default;
----
```

[↑ Back to docs](test_sparse_default_slt_docs.md)

### `SHOW`

```
query I
SHOW TABLE test_sparse_default COLUMNS;
----
```

[↑ Back to docs](test_sparse_default_slt_docs.md)

### `SPARSE`

```
statement ok
CREATE TABLE test_sparse_default (col1 INT, col2 SPARSE(FLOAT, 30000) DEFAULT [], col3 SPARSE(BIT, 30000) DEFAULT []);

```

[↑ Back to docs](test_sparse_default_slt_docs.md)

### `Sparse`

```
col1 Integer Null (empty)
col2 Sparse(float,int16,30000) (empty) (empty)
col3 Sparse(bit,int16,30000) (empty) (empty)
```

[↑ Back to docs](test_sparse_default_slt_docs.md)

### `sparse_default`

```
statement ok
DROP TABLE IF EXISTS test_sparse_default;

```

[↑ Back to docs](test_sparse_default_slt_docs.md)

### `statement`

```
statement ok
DROP TABLE IF EXISTS test_sparse_default;
```

[↑ Back to docs](test_sparse_default_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS test_sparse_default;

```

[↑ Back to docs](test_sparse_default_slt_docs.md)

### `test_data`

```
statement ok
COPY test_sparse_default FROM '/var/infinity/test_data/sparse_default.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_sparse_default_slt_docs.md)

### `test_sparse_default`

```
statement ok
DROP TABLE IF EXISTS test_sparse_default;

```

[↑ Back to docs](test_sparse_default_slt_docs.md)


## V

### `var`

```
statement ok
COPY test_sparse_default FROM '/var/infinity/test_data/sparse_default.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_sparse_default_slt_docs.md)


## W

### `WITH`

```
statement ok
COPY test_sparse_default FROM '/var/infinity/test_data/sparse_default.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_sparse_default_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
