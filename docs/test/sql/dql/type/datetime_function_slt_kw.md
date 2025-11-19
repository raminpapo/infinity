# Keywords Index: datetime_function.slt

**Source:** `test/sql/dql/type/datetime_function.slt`
**Total Keywords:** 46

---


## C

### `CREATE`

```
statement ok
CREATE TABLE test_datetime (i INTEGER, d1 DATE, d2 DATETIME, t1 TIME, ts1 TIMESTAMP);

```

[↑ Back to docs](datetime_function_slt_docs.md)

### `century`

```
query XVII
SELECT century(d1) FROM test_datetime;
----
```

[↑ Back to docs](datetime_function_slt_docs.md)


## D

### `DATE`

```
statement ok
CREATE TABLE test_datetime (i INTEGER, d1 DATE, d2 DATETIME, t1 TIME, ts1 TIMESTAMP);

```

[↑ Back to docs](datetime_function_slt_docs.md)

### `DATETIME`

```
statement ok
CREATE TABLE test_datetime (i INTEGER, d1 DATE, d2 DATETIME, t1 TIME, ts1 TIMESTAMP);

```

[↑ Back to docs](datetime_function_slt_docs.md)

### `DAYOFMONTH`

```
query XIII
SELECT DAYOFMONTH(ts1) FROM test_datetime;
----
```

[↑ Back to docs](datetime_function_slt_docs.md)

### `DAYOFWEEK`

```
query XV
SELECT DAYOFWEEK(d2) FROM test_datetime;
----
```

[↑ Back to docs](datetime_function_slt_docs.md)

### `DAYOFYEAR`

```
query XIV
SELECT DAYOFYEAR(d2) FROM test_datetime;
----
```

[↑ Back to docs](datetime_function_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS test_datetime;

```

[↑ Back to docs](datetime_function_slt_docs.md)

### `datepart`

```
query XVIII
SELECT datepart('year', d1) FROM test_datetime;
----
```

[↑ Back to docs](datetime_function_slt_docs.md)

### `day`

```
query III
SELECT day(d1) FROM test_datetime;
----
```

[↑ Back to docs](datetime_function_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS test_datetime;

```

[↑ Back to docs](datetime_function_slt_docs.md)

### `epoch`

```
query XIV
SELECT epoch(d1) FROM test_datetime;
----
```

[↑ Back to docs](datetime_function_slt_docs.md)

### `era`

```
query XVI
SELECT era(d1) FROM test_datetime;
----
```

[↑ Back to docs](datetime_function_slt_docs.md)


## F

### `FROM`

```
query I
SELECT year(d1) FROM test_datetime;
----
```

[↑ Back to docs](datetime_function_slt_docs.md)


## H

### `hour`

```
query IV
SELECT hour(t1) FROM test_datetime;
----
```

[↑ Back to docs](datetime_function_slt_docs.md)


## I

### `III`

```

query III
SELECT day(d1) FROM test_datetime;
```

[↑ Back to docs](datetime_function_slt_docs.md)

### `INSERT`

```
statement ok
INSERT INTO test_datetime VALUES (1, DATE '1970-1-1', DATETIME '5570-8-31 0:0:0', TIME '0:0:0', TIMESTAMP '6570-12-31 12:0:0');

```

[↑ Back to docs](datetime_function_slt_docs.md)

### `INTEGER`

```
statement ok
CREATE TABLE test_datetime (i INTEGER, d1 DATE, d2 DATETIME, t1 TIME, ts1 TIMESTAMP);

```

[↑ Back to docs](datetime_function_slt_docs.md)

### `INTO`

```
statement ok
INSERT INTO test_datetime VALUES (1, DATE '1970-1-1', DATETIME '5570-8-31 0:0:0', TIME '0:0:0', TIMESTAMP '6570-12-31 12:0:0');

```

[↑ Back to docs](datetime_function_slt_docs.md)

### `insert`

```

# insert

```

[↑ Back to docs](datetime_function_slt_docs.md)


## M

### `minute`

```
query V
SELECT minute(t1) FROM test_datetime;
----
```

[↑ Back to docs](datetime_function_slt_docs.md)

### `mon`

```
query II
SELECT month(d1) FROM test_datetime;
----
```

[↑ Back to docs](datetime_function_slt_docs.md)

### `month`

```
query II
SELECT month(d1) FROM test_datetime;
----
```

[↑ Back to docs](datetime_function_slt_docs.md)


## Q

### `quarter`

```
query XVII
SELECT quarter(d1) FROM test_datetime;
----
```

[↑ Back to docs](datetime_function_slt_docs.md)

### `query`

```

query I
SELECT year(d1) FROM test_datetime;
```

[↑ Back to docs](datetime_function_slt_docs.md)


## S

### `SELECT`

```
query I
SELECT year(d1) FROM test_datetime;
----
```

[↑ Back to docs](datetime_function_slt_docs.md)

### `second`

```
query VI
SELECT second(t1) FROM test_datetime;
----
```

[↑ Back to docs](datetime_function_slt_docs.md)

### `statement`

```
statement ok
DROP TABLE IF EXISTS test_datetime;
```

[↑ Back to docs](datetime_function_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS test_datetime;

```

[↑ Back to docs](datetime_function_slt_docs.md)

### `TIME`

```
statement ok
CREATE TABLE test_datetime (i INTEGER, d1 DATE, d2 DATETIME, t1 TIME, ts1 TIMESTAMP);

```

[↑ Back to docs](datetime_function_slt_docs.md)

### `TIMESTAMP`

```
statement ok
CREATE TABLE test_datetime (i INTEGER, d1 DATE, d2 DATETIME, t1 TIME, ts1 TIMESTAMP);

```

[↑ Back to docs](datetime_function_slt_docs.md)

### `test_datetime`

```
statement ok
DROP TABLE IF EXISTS test_datetime;

```

[↑ Back to docs](datetime_function_slt_docs.md)

### `ts1`

```
statement ok
CREATE TABLE test_datetime (i INTEGER, d1 DATE, d2 DATETIME, t1 TIME, ts1 TIMESTAMP);

```

[↑ Back to docs](datetime_function_slt_docs.md)


## V

### `VALUES`

```
statement ok
INSERT INTO test_datetime VALUES (1, DATE '1970-1-1', DATETIME '5570-8-31 0:0:0', TIME '0:0:0', TIMESTAMP '6570-12-31 12:0:0');

```

[↑ Back to docs](datetime_function_slt_docs.md)

### `VII`

```

query VII
SELECT hour(d2) FROM test_datetime;
```

[↑ Back to docs](datetime_function_slt_docs.md)

### `VIII`

```

query VIII
SELECT minute(d2) FROM test_datetime;
```

[↑ Back to docs](datetime_function_slt_docs.md)


## W

### `weekday`

```
query XV
SELECT weekday(d1) FROM test_datetime;
----
```

[↑ Back to docs](datetime_function_slt_docs.md)

### `weekofyear`

```
query XVI
SELECT weekofyear(d1) FROM test_datetime;
----
```

[↑ Back to docs](datetime_function_slt_docs.md)


## X

### `XII`

```

query XII
SELECT day(ts1) FROM test_datetime;
```

[↑ Back to docs](datetime_function_slt_docs.md)

### `XIII`

```

query XIII
SELECT DAYOFMONTH(ts1) FROM test_datetime;
```

[↑ Back to docs](datetime_function_slt_docs.md)

### `XIV`

```

query XIV
SELECT DAYOFYEAR(d2) FROM test_datetime;
```

[↑ Back to docs](datetime_function_slt_docs.md)

### `XVI`

```

query XVI
SELECT weekofyear(d1) FROM test_datetime;
```

[↑ Back to docs](datetime_function_slt_docs.md)

### `XVII`

```

query XVII
SELECT quarter(d1) FROM test_datetime;
```

[↑ Back to docs](datetime_function_slt_docs.md)

### `XVIII`

```

query XVIII
SELECT quarter(d2) FROM test_datetime;
```

[↑ Back to docs](datetime_function_slt_docs.md)

### `XVIV`

```

query XVIV
SELECT datepart('mon', d1) FROM test_datetime;
```

[↑ Back to docs](datetime_function_slt_docs.md)


## Y

### `year`

```
query I
SELECT year(d1) FROM test_datetime;
----
```

[↑ Back to docs](datetime_function_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
