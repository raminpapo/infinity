# Keywords Index: test_embedding.slt

**Source:** `test/sql/dml/import/test_embedding.slt`
**Total Keywords:** 49

---


## C

### `COPY`

```
query I
COPY test_embedding_type FROM '/var/infinity/test_data/embedding_int_dim3.csv' WITH ( DELIMITER ',', FORMAT CSV );
----
```

[↑ Back to docs](test_embedding_slt_docs.md)

### `CREATE`

```
statement error
CREATE TABLE test_embedding_type ( c1 int, c2 embedding(int,0));

```

[↑ Back to docs](test_embedding_slt_docs.md)

### `CSV`

```
query I
COPY test_embedding_type FROM '/var/infinity/test_data/embedding_int_dim3.csv' WITH ( DELIMITER ',', FORMAT CSV );
----
```

[↑ Back to docs](test_embedding_slt_docs.md)

### `Clean`

```

# Clean up
statement ok
```

[↑ Back to docs](test_embedding_slt_docs.md)

### `column_type`

```

# Invalid command: Embedding dimension column_type.width is 0, shall be positive
statement error
```

[↑ Back to docs](test_embedding_slt_docs.md)

### `command`

```

# Invalid command: Embedding dimension column_type.width is 0, shall be positive
statement error
```

[↑ Back to docs](test_embedding_slt_docs.md)

### `copy`

```

# copy data from tbl file
query I
```

[↑ Back to docs](test_embedding_slt_docs.md)

### `count`

```
query II
SELECT count(*) FROM test_embedding_type;
----
```

[↑ Back to docs](test_embedding_slt_docs.md)

### `csv`

```
query I
COPY test_embedding_type FROM '/var/infinity/test_data/embedding_int_dim3.csv' WITH ( DELIMITER ',', FORMAT CSV );
----
```

[↑ Back to docs](test_embedding_slt_docs.md)


## D

### `DELIMITER`

```
query I
COPY test_embedding_type FROM '/var/infinity/test_data/embedding_int_dim3.csv' WITH ( DELIMITER ',', FORMAT CSV );
----
```

[↑ Back to docs](test_embedding_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS test_embedding_type;

```

[↑ Back to docs](test_embedding_slt_docs.md)

### `data`

```

# copy data from tbl file
query I
```

[↑ Back to docs](test_embedding_slt_docs.md)

### `description`

```
# name: test/sql/types/embedding/test_embedding.sql
# description: Test embedding sql
# group: [types, embedding]
```

[↑ Back to docs](test_embedding_slt_docs.md)

### `dimension`

```

# Invalid command: Embedding dimension column_type.width is 0, shall be positive
statement error
```

[↑ Back to docs](test_embedding_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS test_embedding_type;

```

[↑ Back to docs](test_embedding_slt_docs.md)

### `Embedding`

```

# Invalid command: Embedding dimension column_type.width is 0, shall be positive
statement error
```

[↑ Back to docs](test_embedding_slt_docs.md)

### `Expecting`

```

# Expecting IDENTIFIER or PRIMARY or UNIQUE
statement ok
```

[↑ Back to docs](test_embedding_slt_docs.md)

### `embedding`

```
# name: test/sql/types/embedding/test_embedding.sql
# description: Test embedding sql
```

[↑ Back to docs](test_embedding_slt_docs.md)

### `embedding_int_dim3`

```
query I
COPY test_embedding_type FROM '/var/infinity/test_data/embedding_int_dim3.csv' WITH ( DELIMITER ',', FORMAT CSV );
----
```

[↑ Back to docs](test_embedding_slt_docs.md)

### `error`

```
# Invalid command: Embedding dimension column_type.width is 0, shall be positive
statement error
CREATE TABLE test_embedding_type ( c1 int, c2 embeddi...
```

[↑ Back to docs](test_embedding_slt_docs.md)


## F

### `FORMAT`

```
query I
COPY test_embedding_type FROM '/var/infinity/test_data/embedding_int_dim3.csv' WITH ( DELIMITER ',', FORMAT CSV );
----
```

[↑ Back to docs](test_embedding_slt_docs.md)

### `FROM`

```
query I
COPY test_embedding_type FROM '/var/infinity/test_data/embedding_int_dim3.csv' WITH ( DELIMITER ',', FORMAT CSV );
----
```

[↑ Back to docs](test_embedding_slt_docs.md)

### `file`

```

# copy data from tbl file
query I
```

[↑ Back to docs](test_embedding_slt_docs.md)

### `from`

```

# copy data from tbl file
query I
```

[↑ Back to docs](test_embedding_slt_docs.md)


## G

### `group`

```
# description: Test embedding sql
# group: [types, embedding]

```

[↑ Back to docs](test_embedding_slt_docs.md)


## I

### `IDENTIFIER`

```

# Expecting IDENTIFIER or PRIMARY or UNIQUE
statement ok
```

[↑ Back to docs](test_embedding_slt_docs.md)

### `Invalid`

```

# Invalid command: Embedding dimension column_type.width is 0, shall be positive
statement error
```

[↑ Back to docs](test_embedding_slt_docs.md)

### `infinity`

```
query I
COPY test_embedding_type FROM '/var/infinity/test_data/embedding_int_dim3.csv' WITH ( DELIMITER ',', FORMAT CSV );
----
```

[↑ Back to docs](test_embedding_slt_docs.md)

### `int`

```
statement error
CREATE TABLE test_embedding_type ( c1 int, c2 embedding(int,0));

```

[↑ Back to docs](test_embedding_slt_docs.md)


## N

### `name`

```
# name: test/sql/types/embedding/test_embedding.sql
# description: Test embedding sql
```

[↑ Back to docs](test_embedding_slt_docs.md)


## P

### `PRIMARY`

```

# Expecting IDENTIFIER or PRIMARY or UNIQUE
statement ok
```

[↑ Back to docs](test_embedding_slt_docs.md)

### `positive`

```

# Invalid command: Embedding dimension column_type.width is 0, shall be positive
statement error
```

[↑ Back to docs](test_embedding_slt_docs.md)


## Q

### `query`

```
# copy data from tbl file
query I
COPY test_embedding_type FROM '/var/infinity/test_data/embedding_int_dim3.csv' WITH ( DELIMITER ',', FORMAT CSV );
```

[↑ Back to docs](test_embedding_slt_docs.md)


## S

### `SELECT`

```
query II
SELECT c1, c2 FROM test_embedding_type;
----
```

[↑ Back to docs](test_embedding_slt_docs.md)

### `shall`

```

# Invalid command: Embedding dimension column_type.width is 0, shall be positive
statement error
```

[↑ Back to docs](test_embedding_slt_docs.md)

### `sql`

```
# name: test/sql/types/embedding/test_embedding.sql
# description: Test embedding sql
```

[↑ Back to docs](test_embedding_slt_docs.md)

### `statement`

```

statement ok
DROP TABLE IF EXISTS test_embedding_type;
```

[↑ Back to docs](test_embedding_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS test_embedding_type;

```

[↑ Back to docs](test_embedding_slt_docs.md)

### `Test`

```
# name: test/sql/types/embedding/test_embedding.sql
# description: Test embedding sql
# group: [types, embedding]
```

[↑ Back to docs](test_embedding_slt_docs.md)

### `tbl`

```

# copy data from tbl file
query I
```

[↑ Back to docs](test_embedding_slt_docs.md)

### `test`

```
# name: test/sql/types/embedding/test_embedding.sql
# description: Test embedding sql
```

[↑ Back to docs](test_embedding_slt_docs.md)

### `test_data`

```
query I
COPY test_embedding_type FROM '/var/infinity/test_data/embedding_int_dim3.csv' WITH ( DELIMITER ',', FORMAT CSV );
----
```

[↑ Back to docs](test_embedding_slt_docs.md)

### `test_embedding`

```
# name: test/sql/types/embedding/test_embedding.sql
# description: Test embedding sql
```

[↑ Back to docs](test_embedding_slt_docs.md)

### `test_embedding_type`

```
statement ok
DROP TABLE IF EXISTS test_embedding_type;

```

[↑ Back to docs](test_embedding_slt_docs.md)

### `types`

```
# name: test/sql/types/embedding/test_embedding.sql
# description: Test embedding sql
```

[↑ Back to docs](test_embedding_slt_docs.md)


## U

### `UNIQUE`

```

# Expecting IDENTIFIER or PRIMARY or UNIQUE
statement ok
```

[↑ Back to docs](test_embedding_slt_docs.md)


## V

### `var`

```
query I
COPY test_embedding_type FROM '/var/infinity/test_data/embedding_int_dim3.csv' WITH ( DELIMITER ',', FORMAT CSV );
----
```

[↑ Back to docs](test_embedding_slt_docs.md)


## W

### `WITH`

```
query I
COPY test_embedding_type FROM '/var/infinity/test_data/embedding_int_dim3.csv' WITH ( DELIMITER ',', FORMAT CSV );
----
```

[↑ Back to docs](test_embedding_slt_docs.md)

### `width`

```

# Invalid command: Embedding dimension column_type.width is 0, shall be positive
statement error
```

[↑ Back to docs](test_embedding_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
