# Keywords Index: test_groupby_complex.slt

**Source:** `test/sql/dql/aggregate/test_groupby_complex.slt`
**Total Keywords:** 31

---


## A

### `abs`

```
query IIR rowsort
SELECT abs(c1-c2), c1+c2, SUM(c3) FROM simple_groupby GROUP BY abs(c1-c2), c1+c2;
----
```

[↑ Back to docs](test_groupby_complex_slt_docs.md)

### `and`

```
query RII rowsort
SELECT c3, SUM(c1), SUM(c2) FROM simple_groupby GROUP BY c3 HAVING SUM(c1) >= 2 and c3 > 3;
----
```

[↑ Back to docs](test_groupby_complex_slt_docs.md)


## C

### `COUNT`

```
query RIII rowsort
SELECT c3, COUNT(c3), SUM(c1), SUM(c2) FROM simple_groupby GROUP BY c3;
----
```

[↑ Back to docs](test_groupby_complex_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE simple_groupby (c1 INTEGER, c2 INTEGER, c3 FLOAT);

```

[↑ Back to docs](test_groupby_complex_slt_docs.md)


## D

### `DELETE`

```
statement ok
DELETE FROM simple_groupby WHERE c1 <= 1;

```

[↑ Back to docs](test_groupby_complex_slt_docs.md)

### `DESC`

```
query RII
SELECT c3, SUM(c1), SUM(c2) FROM simple_groupby GROUP BY c3 ORDER BY c3 DESC;
----
```

[↑ Back to docs](test_groupby_complex_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS simple_groupby;

```

[↑ Back to docs](test_groupby_complex_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS simple_groupby;

```

[↑ Back to docs](test_groupby_complex_slt_docs.md)


## F

### `FLOAT`

```
statement ok
CREATE TABLE simple_groupby (c1 INTEGER, c2 INTEGER, c3 FLOAT);

```

[↑ Back to docs](test_groupby_complex_slt_docs.md)

### `FROM`

```
query IIR rowsort
SELECT c1, c2, SUM(c3) FROM simple_groupby GROUP BY c1, c2;
----
```

[↑ Back to docs](test_groupby_complex_slt_docs.md)


## G

### `GROUP`

```
query IIR rowsort
SELECT c1, c2, SUM(c3) FROM simple_groupby GROUP BY c1, c2;
----
```

[↑ Back to docs](test_groupby_complex_slt_docs.md)


## H

### `HAVING`

```
query RII rowsort
SELECT c3, SUM(c1), SUM(c2) FROM simple_groupby GROUP BY c3 HAVING SUM(c1) >= 2;
----
```

[↑ Back to docs](test_groupby_complex_slt_docs.md)


## I

### `IIR`

```

query IIR rowsort
SELECT c1, c2, SUM(c3) FROM simple_groupby GROUP BY c1, c2;
```

[↑ Back to docs](test_groupby_complex_slt_docs.md)

### `INSERT`

```
statement ok
INSERT INTO simple_groupby VALUES
(1,1,1.0),
```

[↑ Back to docs](test_groupby_complex_slt_docs.md)

### `INTEGER`

```
statement ok
CREATE TABLE simple_groupby (c1 INTEGER, c2 INTEGER, c3 FLOAT);

```

[↑ Back to docs](test_groupby_complex_slt_docs.md)

### `INTO`

```
statement ok
INSERT INTO simple_groupby VALUES
(1,1,1.0),
```

[↑ Back to docs](test_groupby_complex_slt_docs.md)

### `IRI`

```

query IRI rowsort
SELECT c1, c3, SUM(c2) FROM simple_groupby GROUP BY c1, c3;
```

[↑ Back to docs](test_groupby_complex_slt_docs.md)


## O

### `ORDER`

```
query RII
SELECT c3, SUM(c1), SUM(c2) FROM simple_groupby GROUP BY c3 ORDER BY c3 DESC;
----
```

[↑ Back to docs](test_groupby_complex_slt_docs.md)


## Q

### `query`

```

query IIR rowsort
SELECT c1, c2, SUM(c3) FROM simple_groupby GROUP BY c1, c2;
```

[↑ Back to docs](test_groupby_complex_slt_docs.md)


## R

### `RII`

```

query RII rowsort
SELECT c3, SUM(c1), SUM(c2) FROM simple_groupby GROUP BY c3;
```

[↑ Back to docs](test_groupby_complex_slt_docs.md)

### `RIII`

```

query RIII rowsort
SELECT c3, COUNT(c3), SUM(c1), SUM(c2) FROM simple_groupby GROUP BY c3;
```

[↑ Back to docs](test_groupby_complex_slt_docs.md)

### `rowsort`

```

query IIR rowsort
SELECT c1, c2, SUM(c3) FROM simple_groupby GROUP BY c1, c2;
```

[↑ Back to docs](test_groupby_complex_slt_docs.md)


## S

### `SELECT`

```
query IIR rowsort
SELECT c1, c2, SUM(c3) FROM simple_groupby GROUP BY c1, c2;
----
```

[↑ Back to docs](test_groupby_complex_slt_docs.md)

### `SUM`

```
query IIR rowsort
SELECT c1, c2, SUM(c3) FROM simple_groupby GROUP BY c1, c2;
----
```

[↑ Back to docs](test_groupby_complex_slt_docs.md)

### `simple_groupby`

```
statement ok
DROP TABLE IF EXISTS simple_groupby;

```

[↑ Back to docs](test_groupby_complex_slt_docs.md)

### `statement`

```
statement ok
DROP TABLE IF EXISTS simple_groupby;
```

[↑ Back to docs](test_groupby_complex_slt_docs.md)

### `sum1`

```
query RII
SELECT c3, SUM(c1) AS sum1, SUM(c2) AS sum2 FROM simple_groupby GROUP BY c3 ORDER BY sum1, sum2;
----
```

[↑ Back to docs](test_groupby_complex_slt_docs.md)

### `sum2`

```
query RII
SELECT c3, SUM(c1) AS sum1, SUM(c2) AS sum2 FROM simple_groupby GROUP BY c3 ORDER BY sum1, sum2;
----
```

[↑ Back to docs](test_groupby_complex_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS simple_groupby;

```

[↑ Back to docs](test_groupby_complex_slt_docs.md)


## V

### `VALUES`

```
statement ok
INSERT INTO simple_groupby VALUES
(1,1,1.0),
```

[↑ Back to docs](test_groupby_complex_slt_docs.md)


## W

### `WHERE`

```
query IIR rowsort
SELECT c1, c2, SUM(c3) FROM simple_groupby WHERE c1 > 1 GROUP BY c1, c2;
----
```

[↑ Back to docs](test_groupby_complex_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
