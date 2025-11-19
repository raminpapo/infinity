# Keywords Index: column_pruner.slt

**Source:** `test/sql/dql/rbo_rule/column_pruner.slt`
**Total Keywords:** 45

---


## A

### `AGGREGATE`

```
  - expressions: [min((c1 + 1)) (#0), sum(c2) (#1) / count(c2) (#2)]
 -> AGGREGATE (3)
    - aggregate table index: #3
```

[↑ Back to docs](column_pruner_slt_docs.md)

### `AVG`

```
query I
EXPLAIN LOGICAL SELECT MIN(c1 + 1), AVG(c2) FROM t1;
----
```

[↑ Back to docs](column_pruner_slt_docs.md)

### `aggregate`

```
 -> AGGREGATE (3)
    - aggregate table index: #3
    - aggregate: [MIN(CAST(c1 (#0) AS BigInt) + 1), SUM(c2 (#1)), COUNT(c2 (#1))]
```

[↑ Back to docs](column_pruner_slt_docs.md)


## B

### `BigInt`

```
  - table index: #4
  - expressions: [CAST(c1 (#0) AS BigInt) + 1]
 -> TABLE SCAN (2)
```

[↑ Back to docs](column_pruner_slt_docs.md)


## C

### `CAST`

```
  - table index: #4
  - expressions: [CAST(c1 (#0) AS BigInt) + 1]
 -> TABLE SCAN (2)
```

[↑ Back to docs](column_pruner_slt_docs.md)

### `COUNT`

```
    - aggregate table index: #3
    - aggregate: [MIN(CAST(c1 (#0) AS BigInt) + 1), SUM(c2 (#1)), COUNT(c2 (#1))]
   -> TABLE SCAN (2)
```

[↑ Back to docs](column_pruner_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE t1 (c1 INTEGER PRIMARY KEY, c2 INTEGER, c3 INTEGER, c4 INTEGER);

```

[↑ Back to docs](column_pruner_slt_docs.md)

### `columns`

```
   - table index: #1
   - output columns: [c1, c2, c3, c4, __rowid]

```

[↑ Back to docs](column_pruner_slt_docs.md)

### `count`

```
  - table index: #4
  - expressions: [min((c1 + 1)) (#0), sum(c2) (#1) / count(c2) (#2)]
 -> AGGREGATE (3)
```

[↑ Back to docs](column_pruner_slt_docs.md)


## D

### `DELETE`

```
query I
EXPLAIN LOGICAL DELETE FROM t1 WHERE c1=1;
----
```

[↑ Back to docs](column_pruner_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS t1;

```

[↑ Back to docs](column_pruner_slt_docs.md)

### `default_db`

```
-> TABLE SCAN (2)
   - table name: t1(default_db.t1)
   - table index: #1
```

[↑ Back to docs](column_pruner_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS t1;

```

[↑ Back to docs](column_pruner_slt_docs.md)

### `EXPLAIN`

```
query I
EXPLAIN LOGICAL SELECT * FROM t1;
----
```

[↑ Back to docs](column_pruner_slt_docs.md)

### `expressions`

```
 - table index: #4
 - expressions: [c1 (#0), c2 (#1), c3 (#2), c4 (#3)]
-> TABLE SCAN (2)
```

[↑ Back to docs](column_pruner_slt_docs.md)


## F

### `FILTER`

```
 - expressions: [c1 (#1) + c2 (#2)]
-> FILTER (3)
   - filter: CAST(c4 (#0) AS BigInt) > 1
```

[↑ Back to docs](column_pruner_slt_docs.md)

### `FROM`

```
query I
EXPLAIN LOGICAL SELECT * FROM t1;
----
```

[↑ Back to docs](column_pruner_slt_docs.md)

### `filter`

```
-> FILTER (3)
   - filter: CAST(c4 (#0) AS BigInt) > 1
   - output columns: [c4, __rowid]
```

[↑ Back to docs](column_pruner_slt_docs.md)

### `filters`

```
-> INNER JOIN(4)
   - filters: [c1 (#0) = c2 (#1)
   - output columns: [c1, __rowid, c2, __rowid]
```

[↑ Back to docs](column_pruner_slt_docs.md)


## G

### `GROUP`

```
query I
EXPLAIN LOGICAL SELECT Min(c1 + 1), AVG(c2) FROM t1 GROUP BY c1;
----
```

[↑ Back to docs](column_pruner_slt_docs.md)

### `group`

```
    - aggregate: [MIN(CAST(c1 (#0) AS BigInt) + 1), SUM(c2 (#1)), COUNT(c2 (#1))]
    - group by table index: #2
    - group by: [c1 (#0)]
```

[↑ Back to docs](column_pruner_slt_docs.md)


## I

### `INNER`

```
query I
EXPLAIN LOGICAL SELECT t1.c1, t2.c2 FROM t1 INNER JOIN t2 ON t1.c1 = t2.c2;
----
```

[↑ Back to docs](column_pruner_slt_docs.md)

### `INTEGER`

```
statement ok
CREATE TABLE t1 (c1 INTEGER PRIMARY KEY, c2 INTEGER, c3 INTEGER, c4 INTEGER);

```

[↑ Back to docs](column_pruner_slt_docs.md)

### `index`

```
PROJECT (3)
 - table index: #4
 - expressions: [c1 (#0), c2 (#1), c3 (#2), c4 (#3)]
```

[↑ Back to docs](column_pruner_slt_docs.md)


## J

### `JOIN`

```
query I
EXPLAIN LOGICAL SELECT t1.c1, t2.c2 FROM t1 INNER JOIN t2 ON t1.c1 = t2.c2;
----
```

[↑ Back to docs](column_pruner_slt_docs.md)


## K

### `KEY`

```
statement ok
CREATE TABLE t1 (c1 INTEGER PRIMARY KEY, c2 INTEGER, c3 INTEGER, c4 INTEGER);

```

[↑ Back to docs](column_pruner_slt_docs.md)


## L

### `LEFT`

```
query I
EXPLAIN LOGICAL SELECT t1.c1, t2.c2 FROM t1 LEFT JOIN t2 ON t1.c1 = t2.c2 where t1.c4 > 1;
----
```

[↑ Back to docs](column_pruner_slt_docs.md)

### `LOGICAL`

```
query I
EXPLAIN LOGICAL SELECT * FROM t1;
----
```

[↑ Back to docs](column_pruner_slt_docs.md)


## M

### `MIN`

```
query I
EXPLAIN LOGICAL SELECT MIN(c1 + 1), AVG(c2) FROM t1;
----
```

[↑ Back to docs](column_pruner_slt_docs.md)

### `Min`

```
query I
EXPLAIN LOGICAL SELECT Min(c1 + 1), AVG(c2) FROM t1 GROUP BY c1;
----
```

[↑ Back to docs](column_pruner_slt_docs.md)

### `min`

```
  - table index: #4
  - expressions: [min((c1 + 1)) (#0), sum(c2) (#1) / count(c2) (#2)]
 -> AGGREGATE (3)
```

[↑ Back to docs](column_pruner_slt_docs.md)


## N

### `name`

```
-> TABLE SCAN (2)
   - table name: t1(default_db.t1)
   - table index: #1
```

[↑ Back to docs](column_pruner_slt_docs.md)


## O

### `output`

```
   - table index: #1
   - output columns: [c1, c2, c3, c4, __rowid]

```

[↑ Back to docs](column_pruner_slt_docs.md)


## P

### `PRIMARY`

```
statement ok
CREATE TABLE t1 (c1 INTEGER PRIMARY KEY, c2 INTEGER, c3 INTEGER, c4 INTEGER);

```

[↑ Back to docs](column_pruner_slt_docs.md)

### `PROJECT`

```
----
PROJECT (3)
 - table index: #4
```

[↑ Back to docs](column_pruner_slt_docs.md)


## Q

### `query`

```

query I
EXPLAIN LOGICAL SELECT * FROM t1;
```

[↑ Back to docs](column_pruner_slt_docs.md)


## S

### `SCAN`

```
 - expressions: [c1 (#0), c2 (#1), c3 (#2), c4 (#3)]
-> TABLE SCAN (2)
   - table name: t1(default_db.t1)
```

[↑ Back to docs](column_pruner_slt_docs.md)

### `SELECT`

```
query I
EXPLAIN LOGICAL SELECT * FROM t1;
----
```

[↑ Back to docs](column_pruner_slt_docs.md)

### `SUM`

```
    - aggregate table index: #3
    - aggregate: [MIN(CAST(c1 (#0) AS BigInt) + 1), SUM(c2 (#1)), COUNT(c2 (#1))]
   -> TABLE SCAN (2)
```

[↑ Back to docs](column_pruner_slt_docs.md)

### `statement`

```
statement ok
DROP TABLE IF EXISTS t1;
```

[↑ Back to docs](column_pruner_slt_docs.md)

### `sum`

```
  - table index: #4
  - expressions: [min((c1 + 1)) (#0), sum(c2) (#1) / count(c2) (#2)]
 -> AGGREGATE (3)
```

[↑ Back to docs](column_pruner_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS t1;

```

[↑ Back to docs](column_pruner_slt_docs.md)

### `table`

```
PROJECT (3)
 - table index: #4
 - expressions: [c1 (#0), c2 (#1), c3 (#2), c4 (#3)]
```

[↑ Back to docs](column_pruner_slt_docs.md)


## W

### `WHERE`

```
query I
EXPLAIN LOGICAL DELETE FROM t1 WHERE c1=1;
----
```

[↑ Back to docs](column_pruner_slt_docs.md)

### `where`

```
query I
EXPLAIN LOGICAL SELECT c1 + c2 FROM t1 where c4 > 1;
----
```

[↑ Back to docs](column_pruner_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
