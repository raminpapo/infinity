# Keywords Index: index_scan_str.slt

**Source:** `test/sql/dql/index_scan/index_scan_str.slt`
**Total Keywords:** 38

---


## C

### `CONFIG`

```
statement ok
SET CONFIG result_cache "off";

```

[↑ Back to docs](index_scan_str_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE str_index_scan_insert (i INTEGER, d1 DATE, d2 DATE, name VARCHAR);

```

[↑ Back to docs](index_scan_str_slt_docs.md)

### `columns`

```
   - filter: name (#0) = hello infinity
   - output columns: [name, __rowid]
   -> TABLE SCAN (2)
```

[↑ Back to docs](index_scan_str_slt_docs.md)


## D

### `DATE`

```
statement ok
CREATE TABLE str_index_scan_insert (i INTEGER, d1 DATE, d2 DATE, name VARCHAR);

```

[↑ Back to docs](index_scan_str_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS str_index_scan_insert;

```

[↑ Back to docs](index_scan_str_slt_docs.md)

### `default_db`

```
   -> TABLE SCAN (2)
   - table name: str_index_scan_insert(default_db.str_index_scan_insert)
   - table index: #1
```

[↑ Back to docs](index_scan_str_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS str_index_scan_insert;

```

[↑ Back to docs](index_scan_str_slt_docs.md)

### `EXPLAIN`

```
query II
EXPLAIN SELECT * FROM str_index_scan_insert WHERE name = 'hello infinity';
----
```

[↑ Back to docs](index_scan_str_slt_docs.md)

### `expressions`

```
 - table index: #4
 - expressions: [i (#1), d1 (#2), d2 (#3), name (#0)]
-> FILTER (3)
```

[↑ Back to docs](index_scan_str_slt_docs.md)


## F

### `FILTER`

```
 - expressions: [i (#1), d1 (#2), d2 (#3), name (#0)]
-> FILTER (3)
   - filter: name (#0) = hello infinity
```

[↑ Back to docs](index_scan_str_slt_docs.md)

### `FROM`

```
query I
SELECT * FROM str_index_scan_insert WHERE name = 'hello infinity';
----
```

[↑ Back to docs](index_scan_str_slt_docs.md)

### `filter`

```
-> FILTER (3)
   - filter: name (#0) = hello infinity
   - output columns: [name, __rowid]
```

[↑ Back to docs](index_scan_str_slt_docs.md)


## H

### `hello`

```
INSERT INTO str_index_scan_insert VALUES
 (2222, DATE '2022-1-31', DATE '2023-1-31', 'hello infinity'),
 (1, DATE '1970-1-1', DATE '2970-1-1', 'hello ...
```

[↑ Back to docs](index_scan_str_slt_docs.md)


## I

### `III`

```

query III
SELECT * FROM str_index_scan_insert WHERE name = 'hello infinity';
```

[↑ Back to docs](index_scan_str_slt_docs.md)

### `INDEX`

```
statement ok
CREATE INDEX str_index_scan_insert_name ON str_index_scan_insert(name);

```

[↑ Back to docs](index_scan_str_slt_docs.md)

### `INSERT`

```
statement ok
INSERT INTO str_index_scan_insert VALUES
 (2222, DATE '2022-1-31', DATE '2023-1-31', 'hello infinity'),
```

[↑ Back to docs](index_scan_str_slt_docs.md)

### `INTEGER`

```
statement ok
CREATE TABLE str_index_scan_insert (i INTEGER, d1 DATE, d2 DATE, name VARCHAR);

```

[↑ Back to docs](index_scan_str_slt_docs.md)

### `INTO`

```
statement ok
INSERT INTO str_index_scan_insert VALUES
 (2222, DATE '2022-1-31', DATE '2023-1-31', 'hello infinity'),
```

[↑ Back to docs](index_scan_str_slt_docs.md)

### `index`

```
statement ok
DROP TABLE IF EXISTS str_index_scan_insert;

```

[↑ Back to docs](index_scan_str_slt_docs.md)

### `infinity`

```
INSERT INTO str_index_scan_insert VALUES
 (2222, DATE '2022-1-31', DATE '2023-1-31', 'hello infinity'),
 (1, DATE '1970-1-1', DATE '2970-1-1', 'hello ...
```

[↑ Back to docs](index_scan_str_slt_docs.md)


## N

### `name`

```
statement ok
CREATE TABLE str_index_scan_insert (i INTEGER, d1 DATE, d2 DATE, name VARCHAR);

```

[↑ Back to docs](index_scan_str_slt_docs.md)


## O

### `off`

```
statement ok
SET CONFIG result_cache "off";

```

[↑ Back to docs](index_scan_str_slt_docs.md)

### `output`

```
   - filter: name (#0) = hello infinity
   - output columns: [name, __rowid]
   -> TABLE SCAN (2)
```

[↑ Back to docs](index_scan_str_slt_docs.md)

### `output_columns`

```
   - table index: #1
   - output_columns: [name, __rowid]

```

[↑ Back to docs](index_scan_str_slt_docs.md)


## P

### `PROJECT`

```
----
PROJECT (4)
 - table index: #4
```

[↑ Back to docs](index_scan_str_slt_docs.md)


## Q

### `query`

```

query I
SELECT * FROM str_index_scan_insert WHERE name = 'hello infinity';
```

[↑ Back to docs](index_scan_str_slt_docs.md)


## R

### `result_cache`

```
statement ok
SET CONFIG result_cache "off";

```

[↑ Back to docs](index_scan_str_slt_docs.md)


## S

### `SCAN`

```
   - output columns: [name, __rowid]
   -> TABLE SCAN (2)
   - table name: str_index_scan_insert(default_db.str_index_scan_insert)
```

[↑ Back to docs](index_scan_str_slt_docs.md)

### `SELECT`

```
query I
SELECT * FROM str_index_scan_insert WHERE name = 'hello infinity';
----
```

[↑ Back to docs](index_scan_str_slt_docs.md)

### `SET`

```
statement ok
SET CONFIG result_cache "off";

```

[↑ Back to docs](index_scan_str_slt_docs.md)

### `statement`

```
statement ok
SET CONFIG result_cache "off";
```

[↑ Back to docs](index_scan_str_slt_docs.md)

### `str_index_scan_insert`

```
statement ok
DROP TABLE IF EXISTS str_index_scan_insert;

```

[↑ Back to docs](index_scan_str_slt_docs.md)

### `str_index_scan_insert_name`

```
statement ok
CREATE INDEX str_index_scan_insert_name ON str_index_scan_insert(name);

```

[↑ Back to docs](index_scan_str_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS str_index_scan_insert;

```

[↑ Back to docs](index_scan_str_slt_docs.md)

### `table`

```
PROJECT (4)
 - table index: #4
 - expressions: [i (#1), d1 (#2), d2 (#3), name (#0)]
```

[↑ Back to docs](index_scan_str_slt_docs.md)


## V

### `VALUES`

```
statement ok
INSERT INTO str_index_scan_insert VALUES
 (2222, DATE '2022-1-31', DATE '2023-1-31', 'hello infinity'),
```

[↑ Back to docs](index_scan_str_slt_docs.md)

### `VARCHAR`

```
statement ok
CREATE TABLE str_index_scan_insert (i INTEGER, d1 DATE, d2 DATE, name VARCHAR);

```

[↑ Back to docs](index_scan_str_slt_docs.md)


## W

### `WHERE`

```
query I
SELECT * FROM str_index_scan_insert WHERE name = 'hello infinity';
----
```

[↑ Back to docs](index_scan_str_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
