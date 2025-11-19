# Keywords Index: explain.slt

**Source:** `test/sql/explain/explain.slt`
**Total Keywords:** 47

---


## C

### `COPY`

```
query I
COPY explain1 FROM '/var/infinity/test_data/one.csv' WITH ( DELIMITER ',', FORMAT CSV);
----
```

[↑ Back to docs](explain_slt_docs.md)

### `CREATE`

```
query I
explain CREATE TABLE explain1 (i INTEGER);
----
```

[↑ Back to docs](explain_slt_docs.md)

### `CSV`

```
query I
COPY explain1 FROM '/var/infinity/test_data/one.csv' WITH ( DELIMITER ',', FORMAT CSV);
----
```

[↑ Back to docs](explain_slt_docs.md)

### `Cleanup`

```

# Cleanup
statement ok
```

[↑ Back to docs](explain_slt_docs.md)

### `columns`

```
  - table name: explain1
  - columns: [i Integer default Null]
  - conflict type: Issue error
```

[↑ Back to docs](explain_slt_docs.md)

### `conflict`

```
  - columns: [i Integer default Null]
  - conflict type: Issue error
  - output columns: [OK]
```

[↑ Back to docs](explain_slt_docs.md)

### `csv`

```
query I
COPY explain1 FROM '/var/infinity/test_data/one.csv' WITH ( DELIMITER ',', FORMAT CSV);
----
```

[↑ Back to docs](explain_slt_docs.md)


## D

### `DELIMITER`

```
query I
COPY explain1 FROM '/var/infinity/test_data/one.csv' WITH ( DELIMITER ',', FORMAT CSV);
----
```

[↑ Back to docs](explain_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE explain1;

```

[↑ Back to docs](explain_slt_docs.md)

### `database`

```
 CREATE TABLE (2)
  - database name: default_db
  - table name: explain1
```

[↑ Back to docs](explain_slt_docs.md)

### `default`

```
 CREATE TABLE (2)
  - database name: default_db
  - table name: explain1
```

[↑ Back to docs](explain_slt_docs.md)

### `default_db`

```
 CREATE TABLE (2)
  - database name: default_db
  - table name: explain1
```

[↑ Back to docs](explain_slt_docs.md)

### `description`

```
# name: test/sql/explain/explain.slt
# description: Test explain on various statements
# group: [explain]
```

[↑ Back to docs](explain_slt_docs.md)


## E

### `error`

```
  - columns: [i Integer default Null]
  - conflict type: Issue error
  - output columns: [OK]
```

[↑ Back to docs](explain_slt_docs.md)

### `explain`

```
# name: test/sql/explain/explain.slt
# description: Test explain on various statements
```

[↑ Back to docs](explain_slt_docs.md)

### `explain1`

```
query I
explain CREATE TABLE explain1 (i INTEGER);
----
```

[↑ Back to docs](explain_slt_docs.md)

### `expressions`

```
  - table index: #4
  - expressions: [i (#0)]
 -> TABLE SCAN (2)
```

[↑ Back to docs](explain_slt_docs.md)


## F

### `FORMAT`

```
query I
COPY explain1 FROM '/var/infinity/test_data/one.csv' WITH ( DELIMITER ',', FORMAT CSV);
----
```

[↑ Back to docs](explain_slt_docs.md)

### `FROM`

```
statement error
explain SELECT * FROM explain1;

```

[↑ Back to docs](explain_slt_docs.md)


## G

### `group`

```
# description: Test explain on various statements
# group: [explain]

```

[↑ Back to docs](explain_slt_docs.md)


## I

### `INTEGER`

```
query I
explain CREATE TABLE explain1 (i INTEGER);
----
```

[↑ Back to docs](explain_slt_docs.md)

### `Integer`

```
  - table name: explain1
  - columns: [i Integer default Null]
  - conflict type: Issue error
```

[↑ Back to docs](explain_slt_docs.md)

### `Issue`

```
  - columns: [i Integer default Null]
  - conflict type: Issue error
  - output columns: [OK]
```

[↑ Back to docs](explain_slt_docs.md)

### `index`

```
 PROJECT (3)
  - table index: #4
  - expressions: [i (#0)]
```

[↑ Back to docs](explain_slt_docs.md)

### `infinity`

```
query I
COPY explain1 FROM '/var/infinity/test_data/one.csv' WITH ( DELIMITER ',', FORMAT CSV);
----
```

[↑ Back to docs](explain_slt_docs.md)


## N

### `Null`

```
  - table name: explain1
  - columns: [i Integer default Null]
  - conflict type: Issue error
```

[↑ Back to docs](explain_slt_docs.md)

### `name`

```
# name: test/sql/explain/explain.slt
# description: Test explain on various statements
```

[↑ Back to docs](explain_slt_docs.md)


## O

### `one`

```
query I
COPY explain1 FROM '/var/infinity/test_data/one.csv' WITH ( DELIMITER ',', FORMAT CSV);
----
```

[↑ Back to docs](explain_slt_docs.md)

### `output`

```
  - conflict type: Issue error
  - output columns: [OK]

```

[↑ Back to docs](explain_slt_docs.md)

### `output_columns`

```
    - table index: #1
    - output_columns: [i, __rowid]

```

[↑ Back to docs](explain_slt_docs.md)


## P

### `PROJECT`

```
----
 PROJECT (3)
  - table index: #4
```

[↑ Back to docs](explain_slt_docs.md)


## Q

### `query`

```

query I
explain CREATE TABLE explain1 (i INTEGER);
```

[↑ Back to docs](explain_slt_docs.md)


## S

### `SCAN`

```
  - expressions: [i (#0)]
 -> TABLE SCAN (2)
    - table name: explain1(default_db.explain1)
```

[↑ Back to docs](explain_slt_docs.md)

### `SELECT`

```
statement error
explain SELECT * FROM explain1;

```

[↑ Back to docs](explain_slt_docs.md)

### `slt`

```
# name: test/sql/explain/explain.slt
# description: Test explain on various statements
```

[↑ Back to docs](explain_slt_docs.md)

### `sql`

```
# name: test/sql/explain/explain.slt
# description: Test explain on various statements
```

[↑ Back to docs](explain_slt_docs.md)

### `statement`

```
# name: test/sql/explain/explain.slt
# description: Test explain on various statements
# group: [explain]
```

[↑ Back to docs](explain_slt_docs.md)

### `statements`

```
# name: test/sql/explain/explain.slt
# description: Test explain on various statements
# group: [explain]
```

[↑ Back to docs](explain_slt_docs.md)


## T

### `TABLE`

```
query I
explain CREATE TABLE explain1 (i INTEGER);
----
```

[↑ Back to docs](explain_slt_docs.md)

### `Test`

```
# name: test/sql/explain/explain.slt
# description: Test explain on various statements
# group: [explain]
```

[↑ Back to docs](explain_slt_docs.md)

### `table`

```
  - database name: default_db
  - table name: explain1
  - columns: [i Integer default Null]
```

[↑ Back to docs](explain_slt_docs.md)

### `test`

```
# name: test/sql/explain/explain.slt
# description: Test explain on various statements
```

[↑ Back to docs](explain_slt_docs.md)

### `test_data`

```
query I
COPY explain1 FROM '/var/infinity/test_data/one.csv' WITH ( DELIMITER ',', FORMAT CSV);
----
```

[↑ Back to docs](explain_slt_docs.md)

### `type`

```
  - columns: [i Integer default Null]
  - conflict type: Issue error
  - output columns: [OK]
```

[↑ Back to docs](explain_slt_docs.md)


## V

### `var`

```
# name: test/sql/explain/explain.slt
# description: Test explain on various statements
# group: [explain]
```

[↑ Back to docs](explain_slt_docs.md)

### `various`

```
# name: test/sql/explain/explain.slt
# description: Test explain on various statements
# group: [explain]
```

[↑ Back to docs](explain_slt_docs.md)


## W

### `WITH`

```
query I
COPY explain1 FROM '/var/infinity/test_data/one.csv' WITH ( DELIMITER ',', FORMAT CSV);
----
```

[↑ Back to docs](explain_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
