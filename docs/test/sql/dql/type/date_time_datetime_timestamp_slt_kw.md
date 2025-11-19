# Keywords Index: date_time_datetime_timestamp.slt

**Source:** `test/sql/dql/type/date_time_datetime_timestamp.slt`
**Total Keywords:** 36

---


## A

### `AND`

```
query V
SELECT * FROM date1selectwhere WHERE i <= 22 - 11 AND d1 < DATE '1900-1-1';
----
```

[↑ Back to docs](date_time_datetime_timestamp_slt_docs.md)

### `add`

```

# add 1 month, date should remain valid
query VI
```

[↑ Back to docs](date_time_datetime_timestamp_slt_docs.md)


## C

### `CREATE`

```
statement ok
CREATE TABLE date1selectwhere (i INTEGER, d1 DATE, d2 DATE);

```

[↑ Back to docs](date_time_datetime_timestamp_slt_docs.md)


## D

### `DATE`

```
statement ok
CREATE TABLE date1selectwhere (i INTEGER, d1 DATE, d2 DATE);

```

[↑ Back to docs](date_time_datetime_timestamp_slt_docs.md)

### `DATETIME`

```
statement ok
CREATE TABLE datetimeselectwhere (t TIME, dt DATETIME, ts TIMESTAMP);

```

[↑ Back to docs](date_time_datetime_timestamp_slt_docs.md)

### `DAY`

```
query V
SELECT EXTRACT('year' FROM ts + (INTERVAL 1 DAY)) FROM datetimeselectwhere WHERE EXTRACT('hour' FROM t) = 12;
----
```

[↑ Back to docs](date_time_datetime_timestamp_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS date1selectwhere;

```

[↑ Back to docs](date_time_datetime_timestamp_slt_docs.md)

### `date`

```
statement ok
DROP TABLE IF EXISTS date1selectwhere;

```

[↑ Back to docs](date_time_datetime_timestamp_slt_docs.md)

### `date1selectwhere`

```
statement ok
DROP TABLE IF EXISTS date1selectwhere;

```

[↑ Back to docs](date_time_datetime_timestamp_slt_docs.md)

### `datetimeselectwhere`

```
statement ok
DROP TABLE IF EXISTS datetimeselectwhere;

```

[↑ Back to docs](date_time_datetime_timestamp_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS date1selectwhere;

```

[↑ Back to docs](date_time_datetime_timestamp_slt_docs.md)

### `EXTRACT`

```
query IV
SELECT EXTRACT('hour' FROM t + (INTERVAL 3 HOURS)) FROM datetimeselectwhere WHERE ts - INTERVAL 12 HOURS = TIMESTAMP '6570-12-31 0:0:0';
----
```

[↑ Back to docs](date_time_datetime_timestamp_slt_docs.md)


## F

### `FROM`

```
query I
SELECT * FROM date1selectwhere;
----
```

[↑ Back to docs](date_time_datetime_timestamp_slt_docs.md)


## H

### `HOURS`

```
query IV
SELECT EXTRACT('hour' FROM t + (INTERVAL 3 HOURS)) FROM datetimeselectwhere WHERE ts - INTERVAL 12 HOURS = TIMESTAMP '6570-12-31 0:0:0';
----
```

[↑ Back to docs](date_time_datetime_timestamp_slt_docs.md)

### `hour`

```
query IV
SELECT EXTRACT('hour' FROM t + (INTERVAL 3 HOURS)) FROM datetimeselectwhere WHERE ts - INTERVAL 12 HOURS = TIMESTAMP '6570-12-31 0:0:0';
----
```

[↑ Back to docs](date_time_datetime_timestamp_slt_docs.md)


## I

### `III`

```

query III
SELECT * FROM date1selectwhere WHERE d2 >= DATE '2970-1-1';
```

[↑ Back to docs](date_time_datetime_timestamp_slt_docs.md)

### `INSERT`

```
statement ok
INSERT INTO date1selectwhere VALUES (1, DATE '1970-1-1', DATE '2970-1-1'),
 (11, DATE '1870-11-1', DATE '2570-1-1'),
```

[↑ Back to docs](date_time_datetime_timestamp_slt_docs.md)

### `INTEGER`

```
statement ok
CREATE TABLE date1selectwhere (i INTEGER, d1 DATE, d2 DATE);

```

[↑ Back to docs](date_time_datetime_timestamp_slt_docs.md)

### `INTERVAL`

```
query IV
SELECT * FROM date1selectwhere WHERE d1 = DATE '1970-1-1' + INTERVAL -100 YEAR + INTERVAL 10 MONTH;
----
```

[↑ Back to docs](date_time_datetime_timestamp_slt_docs.md)

### `INTO`

```
statement ok
INSERT INTO date1selectwhere VALUES (1, DATE '1970-1-1', DATE '2970-1-1'),
 (11, DATE '1870-11-1', DATE '2570-1-1'),
```

[↑ Back to docs](date_time_datetime_timestamp_slt_docs.md)


## M

### `MONTH`

```
query IV
SELECT * FROM date1selectwhere WHERE d1 = DATE '1970-1-1' + INTERVAL -100 YEAR + INTERVAL 10 MONTH;
----
```

[↑ Back to docs](date_time_datetime_timestamp_slt_docs.md)

### `month`

```

# add 1 month, date should remain valid
query VI
```

[↑ Back to docs](date_time_datetime_timestamp_slt_docs.md)


## Q

### `query`

```

query I
SELECT * FROM date1selectwhere;
```

[↑ Back to docs](date_time_datetime_timestamp_slt_docs.md)


## R

### `remain`

```

# add 1 month, date should remain valid
query VI
```

[↑ Back to docs](date_time_datetime_timestamp_slt_docs.md)


## S

### `SECONDS`

```
query II
SELECT dt + INTERVAL 10 SECONDS FROM datetimeselectwhere;
----
```

[↑ Back to docs](date_time_datetime_timestamp_slt_docs.md)

### `SELECT`

```
query I
SELECT * FROM date1selectwhere;
----
```

[↑ Back to docs](date_time_datetime_timestamp_slt_docs.md)

### `should`

```

# add 1 month, date should remain valid
query VI
```

[↑ Back to docs](date_time_datetime_timestamp_slt_docs.md)

### `statement`

```
statement ok
DROP TABLE IF EXISTS date1selectwhere;
```

[↑ Back to docs](date_time_datetime_timestamp_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS date1selectwhere;

```

[↑ Back to docs](date_time_datetime_timestamp_slt_docs.md)

### `TIME`

```
statement ok
CREATE TABLE datetimeselectwhere (t TIME, dt DATETIME, ts TIMESTAMP);

```

[↑ Back to docs](date_time_datetime_timestamp_slt_docs.md)

### `TIMESTAMP`

```
statement ok
CREATE TABLE datetimeselectwhere (t TIME, dt DATETIME, ts TIMESTAMP);

```

[↑ Back to docs](date_time_datetime_timestamp_slt_docs.md)


## V

### `VALUES`

```
statement ok
INSERT INTO date1selectwhere VALUES (1, DATE '1970-1-1', DATE '2970-1-1'),
 (11, DATE '1870-11-1', DATE '2570-1-1'),
```

[↑ Back to docs](date_time_datetime_timestamp_slt_docs.md)

### `valid`

```

# add 1 month, date should remain valid
query VI
```

[↑ Back to docs](date_time_datetime_timestamp_slt_docs.md)


## W

### `WHERE`

```
query II
SELECT * FROM date1selectwhere WHERE d1 < d2;
----
```

[↑ Back to docs](date_time_datetime_timestamp_slt_docs.md)


## Y

### `YEAR`

```
query IV
SELECT * FROM date1selectwhere WHERE d1 = DATE '1970-1-1' + INTERVAL -100 YEAR + INTERVAL 10 MONTH;
----
```

[↑ Back to docs](date_time_datetime_timestamp_slt_docs.md)

### `year`

```
query V
SELECT EXTRACT('year' FROM ts + (INTERVAL 1 DAY)) FROM datetimeselectwhere WHERE EXTRACT('hour' FROM t) = 12;
----
```

[↑ Back to docs](date_time_datetime_timestamp_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
