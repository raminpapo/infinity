# Keywords Index: test_groupby_datatype.slt

**Source:** `test/sql/dql/aggregate/test_groupby_datatype.slt`
**Total Keywords:** 34

---


## A

### `abc`

```
INSERT INTO simple_groupby VALUES
(1,1.0,'abc'),
(2,2.0,'abcdef'),
```

[↑ Back to docs](test_groupby_datatype_slt_docs.md)

### `abcdef`

```
(1,1.0,'abc'),
(2,2.0,'abcdef'),
(3,3.0,'abcdefghi'),
```

[↑ Back to docs](test_groupby_datatype_slt_docs.md)

### `abcdefghi`

```
(2,2.0,'abcdef'),
(3,3.0,'abcdefghi'),
(1,4.0,'abcdefghijkl'),
```

[↑ Back to docs](test_groupby_datatype_slt_docs.md)

### `abcdefghijkl`

```
(3,3.0,'abcdefghi'),
(1,4.0,'abcdefghijkl'),
(2,5.0,'abcdefghijklmno'),
```

[↑ Back to docs](test_groupby_datatype_slt_docs.md)

### `abcdefghijklmno`

```
(1,4.0,'abcdefghijkl'),
(2,5.0,'abcdefghijklmno'),
(3,6.0,'abcdefghijklmnopqr'),
```

[↑ Back to docs](test_groupby_datatype_slt_docs.md)

### `abcdefghijklmnopqr`

```
(2,5.0,'abcdefghijklmno'),
(3,6.0,'abcdefghijklmnopqr'),
(1,1.0,'abcdefghijklmnopqrstu'),
```

[↑ Back to docs](test_groupby_datatype_slt_docs.md)

### `abcdefghijklmnopqrstu`

```
(3,6.0,'abcdefghijklmnopqr'),
(1,1.0,'abcdefghijklmnopqrstu'),
(2,2.0,'abcdefghijklmnopqrstuvwx'),
```

[↑ Back to docs](test_groupby_datatype_slt_docs.md)

### `abcdefghijklmnopqrstuvwx`

```
(1,1.0,'abcdefghijklmnopqrstu'),
(2,2.0,'abcdefghijklmnopqrstuvwx'),
(3,3.0,'abcdefghijklmnopqrstuvwxyz'),
```

[↑ Back to docs](test_groupby_datatype_slt_docs.md)

### `abcdefghijklmnopqrstuvwxyz`

```
(2,2.0,'abcdefghijklmnopqrstuvwx'),
(3,3.0,'abcdefghijklmnopqrstuvwxyz'),
(1,4.0,'abc'),
```

[↑ Back to docs](test_groupby_datatype_slt_docs.md)


## C

### `CHAR_LENGTH`

```
query TII rowsort
SELECT c3, CHAR_LENGTH(c3), SUM(c1) FROM simple_groupby GROUP BY c3;
----
```

[↑ Back to docs](test_groupby_datatype_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE simple_groupby (c1 INTEGER, c2 FLOAT, c3 VARCHAR);

```

[↑ Back to docs](test_groupby_datatype_slt_docs.md)


## D

### `DATE`

```
statement ok
CREATE TABLE simple_groupby (c1 INTEGER, d DATE, dt DATETIME, t TIME, ts TIMESTAMP);

```

[↑ Back to docs](test_groupby_datatype_slt_docs.md)

### `DATETIME`

```
statement ok
CREATE TABLE simple_groupby (c1 INTEGER, d DATE, dt DATETIME, t TIME, ts TIMESTAMP);

```

[↑ Back to docs](test_groupby_datatype_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS simple_groupby;

```

[↑ Back to docs](test_groupby_datatype_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS simple_groupby;

```

[↑ Back to docs](test_groupby_datatype_slt_docs.md)


## F

### `FLOAT`

```
statement ok
CREATE TABLE simple_groupby (c1 INTEGER, c2 FLOAT, c3 VARCHAR);

```

[↑ Back to docs](test_groupby_datatype_slt_docs.md)

### `FROM`

```
query TIR rowsort
SELECT c3, SUM(c1), SUM(c2) FROM simple_groupby GROUP BY c3;
----
```

[↑ Back to docs](test_groupby_datatype_slt_docs.md)


## G

### `GROUP`

```
query TIR rowsort
SELECT c3, SUM(c1), SUM(c2) FROM simple_groupby GROUP BY c3;
----
```

[↑ Back to docs](test_groupby_datatype_slt_docs.md)


## I

### `INSERT`

```
statement ok
INSERT INTO simple_groupby VALUES
(1,1.0,'abc'),
```

[↑ Back to docs](test_groupby_datatype_slt_docs.md)

### `INTEGER`

```
statement ok
CREATE TABLE simple_groupby (c1 INTEGER, c2 FLOAT, c3 VARCHAR);

```

[↑ Back to docs](test_groupby_datatype_slt_docs.md)

### `INTO`

```
statement ok
INSERT INTO simple_groupby VALUES
(1,1.0,'abc'),
```

[↑ Back to docs](test_groupby_datatype_slt_docs.md)


## Q

### `query`

```

query TIR rowsort
SELECT c3, SUM(c1), SUM(c2) FROM simple_groupby GROUP BY c3;
```

[↑ Back to docs](test_groupby_datatype_slt_docs.md)


## R

### `rowsort`

```

query TIR rowsort
SELECT c3, SUM(c1), SUM(c2) FROM simple_groupby GROUP BY c3;
```

[↑ Back to docs](test_groupby_datatype_slt_docs.md)


## S

### `SELECT`

```
query TIR rowsort
SELECT c3, SUM(c1), SUM(c2) FROM simple_groupby GROUP BY c3;
----
```

[↑ Back to docs](test_groupby_datatype_slt_docs.md)

### `SUM`

```
query TIR rowsort
SELECT c3, SUM(c1), SUM(c2) FROM simple_groupby GROUP BY c3;
----
```

[↑ Back to docs](test_groupby_datatype_slt_docs.md)

### `simple_groupby`

```
statement ok
DROP TABLE IF EXISTS simple_groupby;

```

[↑ Back to docs](test_groupby_datatype_slt_docs.md)

### `statement`

```
statement ok
DROP TABLE IF EXISTS simple_groupby;
```

[↑ Back to docs](test_groupby_datatype_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS simple_groupby;

```

[↑ Back to docs](test_groupby_datatype_slt_docs.md)

### `TII`

```

query TII rowsort
SELECT c3, CHAR_LENGTH(c3), SUM(c1) FROM simple_groupby GROUP BY c3;
```

[↑ Back to docs](test_groupby_datatype_slt_docs.md)

### `TIME`

```
statement ok
CREATE TABLE simple_groupby (c1 INTEGER, d DATE, dt DATETIME, t TIME, ts TIMESTAMP);

```

[↑ Back to docs](test_groupby_datatype_slt_docs.md)

### `TIMESTAMP`

```
statement ok
CREATE TABLE simple_groupby (c1 INTEGER, d DATE, dt DATETIME, t TIME, ts TIMESTAMP);

```

[↑ Back to docs](test_groupby_datatype_slt_docs.md)

### `TIR`

```

query TIR rowsort
SELECT c3, SUM(c1), SUM(c2) FROM simple_groupby GROUP BY c3;
```

[↑ Back to docs](test_groupby_datatype_slt_docs.md)


## V

### `VALUES`

```
statement ok
INSERT INTO simple_groupby VALUES
(1,1.0,'abc'),
```

[↑ Back to docs](test_groupby_datatype_slt_docs.md)

### `VARCHAR`

```
statement ok
CREATE TABLE simple_groupby (c1 INTEGER, c2 FLOAT, c3 VARCHAR);

```

[↑ Back to docs](test_groupby_datatype_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
