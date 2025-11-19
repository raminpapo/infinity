# Keywords Index: test_varchar.slt

**Source:** `test/sql/dml/import/test_varchar.slt`
**Total Keywords:** 44

---


## A

### `abcd`

```
----
1 abcd
2 abcdefghijklmnopqrstuvwxyz
```

[↑ Back to docs](test_varchar_slt_docs.md)

### `abcdefghijklmnopqrstuvwxyz`

```
1 abcd
2 abcdefghijklmnopqrstuvwxyz
3 hello world
```

[↑ Back to docs](test_varchar_slt_docs.md)


## C

### `COPY`

```
query I
COPY test_varchar_type FROM '/var/infinity/test_data/varchar.csv' WITH ( DELIMITER ',', FORMAT CSV );
----
```

[↑ Back to docs](test_varchar_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE test_varchar_type (c1 int, c2 varchar);

```

[↑ Back to docs](test_varchar_slt_docs.md)

### `CSV`

```
query I
COPY test_varchar_type FROM '/var/infinity/test_data/varchar.csv' WITH ( DELIMITER ',', FORMAT CSV );
----
```

[↑ Back to docs](test_varchar_slt_docs.md)

### `Clean`

```

# Clean up
statement ok
```

[↑ Back to docs](test_varchar_slt_docs.md)

### `copy`

```

# copy data from tbl file
query I
```

[↑ Back to docs](test_varchar_slt_docs.md)

### `count`

```
query III
SELECT count(*) FROM test_varchar_type;
----
```

[↑ Back to docs](test_varchar_slt_docs.md)

### `csv`

```
query I
COPY test_varchar_type FROM '/var/infinity/test_data/varchar.csv' WITH ( DELIMITER ',', FORMAT CSV );
----
```

[↑ Back to docs](test_varchar_slt_docs.md)


## D

### `DELIMITER`

```
query I
COPY test_varchar_type FROM '/var/infinity/test_data/varchar.csv' WITH ( DELIMITER ',', FORMAT CSV );
----
```

[↑ Back to docs](test_varchar_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS test_varchar_type;

```

[↑ Back to docs](test_varchar_slt_docs.md)

### `data`

```

# copy data from tbl file
query I
```

[↑ Back to docs](test_varchar_slt_docs.md)

### `description`

```
# name: test/sql/types/varchar/test_varchar.sql
# description: Test varchar sql
# group: [types, varchar]
```

[↑ Back to docs](test_varchar_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS test_varchar_type;

```

[↑ Back to docs](test_varchar_slt_docs.md)

### `Expecting`

```

# Expecting IDENTIFIER or PRIMARY or UNIQUE
statement ok
```

[↑ Back to docs](test_varchar_slt_docs.md)


## F

### `FORMAT`

```
query I
COPY test_varchar_type FROM '/var/infinity/test_data/varchar.csv' WITH ( DELIMITER ',', FORMAT CSV );
----
```

[↑ Back to docs](test_varchar_slt_docs.md)

### `FROM`

```
query I
COPY test_varchar_type FROM '/var/infinity/test_data/varchar.csv' WITH ( DELIMITER ',', FORMAT CSV );
----
```

[↑ Back to docs](test_varchar_slt_docs.md)

### `file`

```

# copy data from tbl file
query I
```

[↑ Back to docs](test_varchar_slt_docs.md)

### `from`

```

# copy data from tbl file
query I
```

[↑ Back to docs](test_varchar_slt_docs.md)


## G

### `group`

```
# description: Test varchar sql
# group: [types, varchar]

```

[↑ Back to docs](test_varchar_slt_docs.md)


## H

### `hello`

```
2 abcdefghijklmnopqrstuvwxyz
3 hello world
4 hello hello hello hello hello
```

[↑ Back to docs](test_varchar_slt_docs.md)


## I

### `IDENTIFIER`

```

# Expecting IDENTIFIER or PRIMARY or UNIQUE
statement ok
```

[↑ Back to docs](test_varchar_slt_docs.md)

### `III`

```

query III
SELECT count(*) FROM test_varchar_type;
```

[↑ Back to docs](test_varchar_slt_docs.md)

### `infinity`

```
query I
COPY test_varchar_type FROM '/var/infinity/test_data/varchar.csv' WITH ( DELIMITER ',', FORMAT CSV );
----
```

[↑ Back to docs](test_varchar_slt_docs.md)

### `int`

```
statement ok
CREATE TABLE test_varchar_type (c1 int, c2 varchar);

```

[↑ Back to docs](test_varchar_slt_docs.md)


## N

### `name`

```
# name: test/sql/types/varchar/test_varchar.sql
# description: Test varchar sql
```

[↑ Back to docs](test_varchar_slt_docs.md)


## P

### `PRIMARY`

```

# Expecting IDENTIFIER or PRIMARY or UNIQUE
statement ok
```

[↑ Back to docs](test_varchar_slt_docs.md)


## Q

### `query`

```
# copy data from tbl file
query I
COPY test_varchar_type FROM '/var/infinity/test_data/varchar.csv' WITH ( DELIMITER ',', FORMAT CSV );
```

[↑ Back to docs](test_varchar_slt_docs.md)


## S

### `SELECT`

```
query II
SELECT c1, c2 FROM test_varchar_type;
----
```

[↑ Back to docs](test_varchar_slt_docs.md)

### `sql`

```
# name: test/sql/types/varchar/test_varchar.sql
# description: Test varchar sql
```

[↑ Back to docs](test_varchar_slt_docs.md)

### `statement`

```

statement ok
DROP TABLE IF EXISTS test_varchar_type;
```

[↑ Back to docs](test_varchar_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS test_varchar_type;

```

[↑ Back to docs](test_varchar_slt_docs.md)

### `Test`

```
# name: test/sql/types/varchar/test_varchar.sql
# description: Test varchar sql
# group: [types, varchar]
```

[↑ Back to docs](test_varchar_slt_docs.md)

### `tbl`

```

# copy data from tbl file
query I
```

[↑ Back to docs](test_varchar_slt_docs.md)

### `test`

```
# name: test/sql/types/varchar/test_varchar.sql
# description: Test varchar sql
```

[↑ Back to docs](test_varchar_slt_docs.md)

### `test_data`

```
query I
COPY test_varchar_type FROM '/var/infinity/test_data/varchar.csv' WITH ( DELIMITER ',', FORMAT CSV );
----
```

[↑ Back to docs](test_varchar_slt_docs.md)

### `test_varchar`

```
# name: test/sql/types/varchar/test_varchar.sql
# description: Test varchar sql
```

[↑ Back to docs](test_varchar_slt_docs.md)

### `test_varchar_type`

```
statement ok
DROP TABLE IF EXISTS test_varchar_type;

```

[↑ Back to docs](test_varchar_slt_docs.md)

### `types`

```
# name: test/sql/types/varchar/test_varchar.sql
# description: Test varchar sql
```

[↑ Back to docs](test_varchar_slt_docs.md)


## U

### `UNIQUE`

```

# Expecting IDENTIFIER or PRIMARY or UNIQUE
statement ok
```

[↑ Back to docs](test_varchar_slt_docs.md)


## V

### `var`

```
# name: test/sql/types/varchar/test_varchar.sql
# description: Test varchar sql
```

[↑ Back to docs](test_varchar_slt_docs.md)

### `varchar`

```
# name: test/sql/types/varchar/test_varchar.sql
# description: Test varchar sql
```

[↑ Back to docs](test_varchar_slt_docs.md)


## W

### `WITH`

```
query I
COPY test_varchar_type FROM '/var/infinity/test_data/varchar.csv' WITH ( DELIMITER ',', FORMAT CSV );
----
```

[↑ Back to docs](test_varchar_slt_docs.md)

### `world`

```
2 abcdefghijklmnopqrstuvwxyz
3 hello world
4 hello hello hello hello hello
```

[↑ Back to docs](test_varchar_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
