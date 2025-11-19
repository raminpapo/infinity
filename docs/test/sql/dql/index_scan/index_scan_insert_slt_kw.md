# Keywords Index: index_scan_insert.slt

**Source:** `test/sql/dql/index_scan/index_scan_insert.slt`
**Total Keywords:** 39

---


## C

### `CREATE`

```
statement ok
CREATE TABLE date_index_scan_insert (i INTEGER, d1 DATE, d2 DATE);

```

[↑ Back to docs](index_scan_insert_slt_docs.md)

### `create`

```
statement ok
create table one_line_secondary_index(c1 int, c2 varchar);

```

[↑ Back to docs](index_scan_insert_slt_docs.md)


## D

### `DATE`

```
statement ok
CREATE TABLE date_index_scan_insert (i INTEGER, d1 DATE, d2 DATE);

```

[↑ Back to docs](index_scan_insert_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS date_index_scan_insert;

```

[↑ Back to docs](index_scan_insert_slt_docs.md)

### `date_index_scan_insert`

```
statement ok
DROP TABLE IF EXISTS date_index_scan_insert;

```

[↑ Back to docs](index_scan_insert_slt_docs.md)

### `date_index_scan_insert_d1`

```
statement ok
CREATE INDEX date_index_scan_insert_d1 ON date_index_scan_insert(d1);

```

[↑ Back to docs](index_scan_insert_slt_docs.md)

### `default_db`

```
 -> INDEX SCAN (6)
    - table name: date_index_scan_insert(default_db.date_index_scan_insert)
    - table index: #1
```

[↑ Back to docs](index_scan_insert_slt_docs.md)

### `drop`

```
statement ok
drop table one_line_secondary_index;

```

[↑ Back to docs](index_scan_insert_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS date_index_scan_insert;

```

[↑ Back to docs](index_scan_insert_slt_docs.md)

### `EXPLAIN`

```
query I
EXPLAIN SELECT * FROM date_index_scan_insert WHERE d1 >= DATE '1970-1-1';
----
```

[↑ Back to docs](index_scan_insert_slt_docs.md)

### `expressions`

```
  - table index: #4
  - expressions: [i (#0), d1 (#1), d2 (#2)]
 -> INDEX SCAN (6)
```

[↑ Back to docs](index_scan_insert_slt_docs.md)


## F

### `FROM`

```
query I
EXPLAIN SELECT * FROM date_index_scan_insert WHERE d1 >= DATE '1970-1-1';
----
```

[↑ Back to docs](index_scan_insert_slt_docs.md)

### `filter`

```
    - table index: #1
    - filter: d1 (#1.1) >= 1970-01-01
    - output_columns: [__rowid]
```

[↑ Back to docs](index_scan_insert_slt_docs.md)

### `from`

```
query I
select * from one_line_secondary_index where c1 = 1;
----
```

[↑ Back to docs](index_scan_insert_slt_docs.md)


## I

### `INDEX`

```
statement ok
CREATE INDEX date_index_scan_insert_d1 ON date_index_scan_insert(d1);

```

[↑ Back to docs](index_scan_insert_slt_docs.md)

### `INSERT`

```
statement ok
INSERT INTO date_index_scan_insert VALUES
 (2222, DATE '2022-1-31', DATE '2023-1-31'),
```

[↑ Back to docs](index_scan_insert_slt_docs.md)

### `INTEGER`

```
statement ok
CREATE TABLE date_index_scan_insert (i INTEGER, d1 DATE, d2 DATE);

```

[↑ Back to docs](index_scan_insert_slt_docs.md)

### `INTO`

```
statement ok
INSERT INTO date_index_scan_insert VALUES
 (2222, DATE '2022-1-31', DATE '2023-1-31'),
```

[↑ Back to docs](index_scan_insert_slt_docs.md)

### `index`

```
statement ok
DROP TABLE IF EXISTS date_index_scan_insert;

```

[↑ Back to docs](index_scan_insert_slt_docs.md)

### `insert`

```
statement ok
DROP TABLE IF EXISTS date_index_scan_insert;

```

[↑ Back to docs](index_scan_insert_slt_docs.md)

### `int`

```
statement ok
create table one_line_secondary_index(c1 int, c2 varchar);

```

[↑ Back to docs](index_scan_insert_slt_docs.md)

### `into`

```
statement ok
insert into one_line_secondary_index values(1, 'aa');

```

[↑ Back to docs](index_scan_insert_slt_docs.md)


## N

### `name`

```
 -> INDEX SCAN (6)
    - table name: date_index_scan_insert(default_db.date_index_scan_insert)
    - table index: #1
```

[↑ Back to docs](index_scan_insert_slt_docs.md)


## O

### `one_line_secondary_index`

```
statement ok
create table one_line_secondary_index(c1 int, c2 varchar);

```

[↑ Back to docs](index_scan_insert_slt_docs.md)

### `one_line_secondary_index_idx`

```
statement ok
create index one_line_secondary_index_idx on one_line_secondary_index(c1);

```

[↑ Back to docs](index_scan_insert_slt_docs.md)

### `output_columns`

```
    - filter: d1 (#1.1) >= 1970-01-01
    - output_columns: [__rowid]

```

[↑ Back to docs](index_scan_insert_slt_docs.md)


## P

### `PROJECT`

```
----
 PROJECT (4)
  - table index: #4
```

[↑ Back to docs](index_scan_insert_slt_docs.md)


## Q

### `query`

```

query I
EXPLAIN SELECT * FROM date_index_scan_insert WHERE d1 >= DATE '1970-1-1';
```

[↑ Back to docs](index_scan_insert_slt_docs.md)


## S

### `SCAN`

```
  - expressions: [i (#0), d1 (#1), d2 (#2)]
 -> INDEX SCAN (6)
    - table name: date_index_scan_insert(default_db.date_index_scan_insert)
```

[↑ Back to docs](index_scan_insert_slt_docs.md)

### `SELECT`

```
query I
EXPLAIN SELECT * FROM date_index_scan_insert WHERE d1 >= DATE '1970-1-1';
----
```

[↑ Back to docs](index_scan_insert_slt_docs.md)

### `select`

```
query I
select * from one_line_secondary_index where c1 = 1;
----
```

[↑ Back to docs](index_scan_insert_slt_docs.md)

### `statement`

```
statement ok
DROP TABLE IF EXISTS date_index_scan_insert;
```

[↑ Back to docs](index_scan_insert_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS date_index_scan_insert;

```

[↑ Back to docs](index_scan_insert_slt_docs.md)

### `table`

```
 PROJECT (4)
  - table index: #4
  - expressions: [i (#0), d1 (#1), d2 (#2)]
```

[↑ Back to docs](index_scan_insert_slt_docs.md)


## V

### `VALUES`

```
statement ok
INSERT INTO date_index_scan_insert VALUES
 (2222, DATE '2022-1-31', DATE '2023-1-31'),
```

[↑ Back to docs](index_scan_insert_slt_docs.md)

### `values`

```
statement ok
insert into one_line_secondary_index values(1, 'aa');

```

[↑ Back to docs](index_scan_insert_slt_docs.md)

### `varchar`

```
statement ok
create table one_line_secondary_index(c1 int, c2 varchar);

```

[↑ Back to docs](index_scan_insert_slt_docs.md)


## W

### `WHERE`

```
query I
EXPLAIN SELECT * FROM date_index_scan_insert WHERE d1 >= DATE '1970-1-1';
----
```

[↑ Back to docs](index_scan_insert_slt_docs.md)

### `where`

```
query I
select * from one_line_secondary_index where c1 = 1;
----
```

[↑ Back to docs](index_scan_insert_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
