# Keywords Index: explain_sort.slt

**Source:** `test/sql/explain/explain_sort.slt`
**Total Keywords:** 42

---


## A

### `ASC`

```
 -> SORT (3)
    - expressions: [y (#0) ASC]
    - output columns: [y, __rowid]
```

[↑ Back to docs](explain_sort_slt_docs.md)


## B

### `BigInt`

```
   -> FILTER (3)
      - filter: CAST(y (#0) AS BigInt) > 3
      - output columns: [y, __rowid]
```

[↑ Back to docs](explain_sort_slt_docs.md)


## C

### `CAST`

```
   -> FILTER (3)
      - filter: CAST(y (#0) AS BigInt) > 3
      - output columns: [y, __rowid]
```

[↑ Back to docs](explain_sort_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE explain2 (x INTEGER, y INTEGER);

```

[↑ Back to docs](explain_sort_slt_docs.md)

### `Cleanup`

```

# Cleanup
statement ok
```

[↑ Back to docs](explain_sort_slt_docs.md)

### `columns`

```
    - expressions: [y (#0) ASC]
    - output columns: [y, __rowid]
   -> TABLE SCAN (2)
```

[↑ Back to docs](explain_sort_slt_docs.md)


## D

### `DROP`

```
statement ok
DROP TABLE IF EXISTS explain2;

```

[↑ Back to docs](explain_sort_slt_docs.md)

### `default_db`

```
   -> TABLE SCAN (2)
      - table name: explain2(default_db.explain2)
      - table index: #1
```

[↑ Back to docs](explain_sort_slt_docs.md)

### `description`

```
# name: test/sql/explain/explain_sort.slt
# description: Test explain on various statements
# group: [explain]
```

[↑ Back to docs](explain_sort_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS explain2;

```

[↑ Back to docs](explain_sort_slt_docs.md)

### `explain`

```
# name: test/sql/explain/explain_sort.slt
# description: Test explain on various statements
```

[↑ Back to docs](explain_sort_slt_docs.md)

### `explain2`

```
statement ok
DROP TABLE IF EXISTS explain2;

```

[↑ Back to docs](explain_sort_slt_docs.md)

### `explain_sort`

```
# name: test/sql/explain/explain_sort.slt
# description: Test explain on various statements
```

[↑ Back to docs](explain_sort_slt_docs.md)

### `expressions`

```
  - table index: #4
  - expressions: [x (#1)]
 -> SORT (3)
```

[↑ Back to docs](explain_sort_slt_docs.md)


## F

### `FILTER`

```
    - output columns: [y, x, __rowid]
   -> FILTER (3)
      - filter: CAST(y (#0) AS BigInt) > 3
```

[↑ Back to docs](explain_sort_slt_docs.md)

### `filter`

```
   -> FILTER (3)
      - filter: CAST(y (#0) AS BigInt) > 3
      - output columns: [y, __rowid]
```

[↑ Back to docs](explain_sort_slt_docs.md)

### `from`

```
query I
explain select x from explain2 order by y;
----
```

[↑ Back to docs](explain_sort_slt_docs.md)


## G

### `group`

```
# description: Test explain on various statements
# group: [explain]
statement ok
```

[↑ Back to docs](explain_sort_slt_docs.md)


## I

### `III`

```

query III
explain select y + x from explain2 order by x + y;
```

[↑ Back to docs](explain_sort_slt_docs.md)

### `INTEGER`

```
statement ok
CREATE TABLE explain2 (x INTEGER, y INTEGER);

```

[↑ Back to docs](explain_sort_slt_docs.md)

### `index`

```
 PROJECT (4)
  - table index: #4
  - expressions: [x (#1)]
```

[↑ Back to docs](explain_sort_slt_docs.md)


## N

### `name`

```
# name: test/sql/explain/explain_sort.slt
# description: Test explain on various statements
```

[↑ Back to docs](explain_sort_slt_docs.md)


## O

### `order`

```
query I
explain select x from explain2 order by y;
----
```

[↑ Back to docs](explain_sort_slt_docs.md)

### `output`

```
    - expressions: [y (#0) ASC]
    - output columns: [y, __rowid]
   -> TABLE SCAN (2)
```

[↑ Back to docs](explain_sort_slt_docs.md)

### `output_columns`

```
      - table index: #1
      - output_columns: [y, __rowid]

```

[↑ Back to docs](explain_sort_slt_docs.md)


## P

### `PROJECT`

```
----
 PROJECT (4)
  - table index: #4
```

[↑ Back to docs](explain_sort_slt_docs.md)


## Q

### `query`

```

query I
explain select x from explain2 order by y;
```

[↑ Back to docs](explain_sort_slt_docs.md)


## R

### `ROW_ID`

```
  - table index: #4
  - expressions: [ROW_ID (#2), x (#1)]
 -> SORT (4)
```

[↑ Back to docs](explain_sort_slt_docs.md)

### `row_id`

```
query V
explain select row_id(), x from explain2 where y > 3 order by x, row_id();
----
```

[↑ Back to docs](explain_sort_slt_docs.md)


## S

### `SCAN`

```
    - output columns: [y, __rowid]
   -> TABLE SCAN (2)
      - table name: explain2(default_db.explain2)
```

[↑ Back to docs](explain_sort_slt_docs.md)

### `SORT`

```
  - expressions: [x (#1)]
 -> SORT (3)
    - expressions: [y (#0) ASC]
```

[↑ Back to docs](explain_sort_slt_docs.md)

### `select`

```
query I
explain select x from explain2 order by y;
----
```

[↑ Back to docs](explain_sort_slt_docs.md)

### `slt`

```
# name: test/sql/explain/explain_sort.slt
# description: Test explain on various statements
```

[↑ Back to docs](explain_sort_slt_docs.md)

### `sql`

```
# name: test/sql/explain/explain_sort.slt
# description: Test explain on various statements
```

[↑ Back to docs](explain_sort_slt_docs.md)

### `statement`

```
# name: test/sql/explain/explain_sort.slt
# description: Test explain on various statements
# group: [explain]
```

[↑ Back to docs](explain_sort_slt_docs.md)

### `statements`

```
# name: test/sql/explain/explain_sort.slt
# description: Test explain on various statements
# group: [explain]
```

[↑ Back to docs](explain_sort_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS explain2;

```

[↑ Back to docs](explain_sort_slt_docs.md)

### `Test`

```
# name: test/sql/explain/explain_sort.slt
# description: Test explain on various statements
# group: [explain]
```

[↑ Back to docs](explain_sort_slt_docs.md)

### `table`

```
 PROJECT (4)
  - table index: #4
  - expressions: [x (#1)]
```

[↑ Back to docs](explain_sort_slt_docs.md)

### `test`

```
# name: test/sql/explain/explain_sort.slt
# description: Test explain on various statements
```

[↑ Back to docs](explain_sort_slt_docs.md)


## V

### `various`

```
# name: test/sql/explain/explain_sort.slt
# description: Test explain on various statements
# group: [explain]
```

[↑ Back to docs](explain_sort_slt_docs.md)


## W

### `where`

```
query V
explain select row_id(), x from explain2 where y > 3 order by x, row_id();
----
```

[↑ Back to docs](explain_sort_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
