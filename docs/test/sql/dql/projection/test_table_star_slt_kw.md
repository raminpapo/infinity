# Keywords Index: test_table_star.slt

**Source:** `test/sql/dql/projection/test_table_star.slt`
**Total Keywords:** 39

---


## C

### `COPY`

```
statement ok
COPY test_table_star FROM '/var/infinity/test_data/integer.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_table_star_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE test_table_star(a INTEGER, b INTEGER, c INTEGER);

```

[↑ Back to docs](test_table_star_slt_docs.md)

### `CSV`

```
statement ok
COPY test_table_star FROM '/var/infinity/test_data/integer.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_table_star_slt_docs.md)

### `cite`

```
# group: [projection]
# cite: duckdb

```

[↑ Back to docs](test_table_star_slt_docs.md)

### `copy`

```

# copy data from tbl file
statement ok
```

[↑ Back to docs](test_table_star_slt_docs.md)

### `csv`

```
statement ok
COPY test_table_star FROM '/var/infinity/test_data/integer.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_table_star_slt_docs.md)


## D

### `DELIMITER`

```
statement ok
COPY test_table_star FROM '/var/infinity/test_data/integer.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_table_star_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE test_table_star;

```

[↑ Back to docs](test_table_star_slt_docs.md)

### `data`

```

# copy data from tbl file
statement ok
```

[↑ Back to docs](test_table_star_slt_docs.md)

### `description`

```
# name: test/sql/dql/projection/test_table_star.slt
# description: Test table star expressions
# group: [projection]
```

[↑ Back to docs](test_table_star_slt_docs.md)

### `dql`

```
# name: test/sql/dql/projection/test_table_star.slt
# description: Test table star expressions
```

[↑ Back to docs](test_table_star_slt_docs.md)

### `duckdb`

```
# group: [projection]
# cite: duckdb

```

[↑ Back to docs](test_table_star_slt_docs.md)


## E

### `error`

```

statement error
SELECT test_table_star.* FROM test;
```

[↑ Back to docs](test_table_star_slt_docs.md)

### `expressions`

```
# name: test/sql/dql/projection/test_table_star.slt
# description: Test table star expressions
# group: [projection]
```

[↑ Back to docs](test_table_star_slt_docs.md)


## F

### `FORMAT`

```
statement ok
COPY test_table_star FROM '/var/infinity/test_data/integer.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_table_star_slt_docs.md)

### `FROM`

```
statement ok
COPY test_table_star FROM '/var/infinity/test_data/integer.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_table_star_slt_docs.md)

### `file`

```

# copy data from tbl file
statement ok
```

[↑ Back to docs](test_table_star_slt_docs.md)

### `from`

```

# copy data from tbl file
statement ok
```

[↑ Back to docs](test_table_star_slt_docs.md)


## G

### `group`

```
# description: Test table star expressions
# group: [projection]
# cite: duckdb
```

[↑ Back to docs](test_table_star_slt_docs.md)


## I

### `INTEGER`

```
statement ok
CREATE TABLE test_table_star(a INTEGER, b INTEGER, c INTEGER);

```

[↑ Back to docs](test_table_star_slt_docs.md)

### `infinity`

```
statement ok
COPY test_table_star FROM '/var/infinity/test_data/integer.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_table_star_slt_docs.md)

### `integer`

```
statement ok
COPY test_table_star FROM '/var/infinity/test_data/integer.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_table_star_slt_docs.md)


## N

### `name`

```
# name: test/sql/dql/projection/test_table_star.slt
# description: Test table star expressions
```

[↑ Back to docs](test_table_star_slt_docs.md)


## P

### `projection`

```
# name: test/sql/dql/projection/test_table_star.slt
# description: Test table star expressions
```

[↑ Back to docs](test_table_star_slt_docs.md)


## Q

### `query`

```

query I
SELECT * FROM test_table_star;
```

[↑ Back to docs](test_table_star_slt_docs.md)


## S

### `SELECT`

```
query I
SELECT * FROM test_table_star;
----
```

[↑ Back to docs](test_table_star_slt_docs.md)

### `slt`

```
# name: test/sql/dql/projection/test_table_star.slt
# description: Test table star expressions
```

[↑ Back to docs](test_table_star_slt_docs.md)

### `sql`

```
# name: test/sql/dql/projection/test_table_star.slt
# description: Test table star expressions
```

[↑ Back to docs](test_table_star_slt_docs.md)

### `star`

```
# name: test/sql/dql/projection/test_table_star.slt
# description: Test table star expressions
```

[↑ Back to docs](test_table_star_slt_docs.md)

### `statement`

```

statement ok
CREATE TABLE test_table_star(a INTEGER, b INTEGER, c INTEGER);
```

[↑ Back to docs](test_table_star_slt_docs.md)


## T

### `TABLE`

```
statement ok
CREATE TABLE test_table_star(a INTEGER, b INTEGER, c INTEGER);

```

[↑ Back to docs](test_table_star_slt_docs.md)

### `Test`

```
# name: test/sql/dql/projection/test_table_star.slt
# description: Test table star expressions
# group: [projection]
```

[↑ Back to docs](test_table_star_slt_docs.md)

### `table`

```
# name: test/sql/dql/projection/test_table_star.slt
# description: Test table star expressions
```

[↑ Back to docs](test_table_star_slt_docs.md)

### `tbl`

```

# copy data from tbl file
statement ok
```

[↑ Back to docs](test_table_star_slt_docs.md)

### `test`

```
# name: test/sql/dql/projection/test_table_star.slt
# description: Test table star expressions
```

[↑ Back to docs](test_table_star_slt_docs.md)

### `test_data`

```
statement ok
COPY test_table_star FROM '/var/infinity/test_data/integer.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_table_star_slt_docs.md)

### `test_table_star`

```
# name: test/sql/dql/projection/test_table_star.slt
# description: Test table star expressions
```

[↑ Back to docs](test_table_star_slt_docs.md)


## V

### `var`

```
statement ok
COPY test_table_star FROM '/var/infinity/test_data/integer.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_table_star_slt_docs.md)


## W

### `WITH`

```
statement ok
COPY test_table_star FROM '/var/infinity/test_data/integer.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_table_star_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
