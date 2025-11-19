# Keywords Index: test_agg_load_meta.slt

**Source:** `test/sql/dql/aggregate/test_agg_load_meta.slt`
**Total Keywords:** 43

---


## A

### `AGGREGATE`

```
 - expressions: [count(star) (#0)]
-> AGGREGATE (4)
   - aggregate table index: #3
```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)

### `aggregate`

```
-> AGGREGATE (4)
   - aggregate table index: #3
   - aggregate: [COUNT(c1 (#1))]
```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)


## B

### `BigInt`

```
  -> FILTER (3)
     - filter: CAST(c2 (#0) AS BigInt) = 5
     - output columns: [c2, __rowid]
```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)

### `basic`

```
statement ok
COPY test_agg_load_meta FROM '/var/infinity/test_data/basic.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)


## C

### `CAST`

```
  -> FILTER (3)
     - filter: CAST(c2 (#0) AS BigInt) = 5
     - output columns: [c2, __rowid]
```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)

### `COPY`

```
statement ok
COPY test_agg_load_meta FROM '/var/infinity/test_data/basic.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)

### `COUNT`

```
query I
EXPLAIN SELECT COUNT(*) FROM test_agg_load_meta WHERE c2 = 5;
----
```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE test_agg_load_meta (c1 INTEGER, c2 INTEGER, c3 INTEGER);

```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)

### `CSV`

```
statement ok
COPY test_agg_load_meta FROM '/var/infinity/test_data/basic.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)

### `columns`

```
     - filter: CAST(c2 (#0) AS BigInt) = 5
     - output columns: [c2, __rowid]
    -> TABLE SCAN (2)
```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)

### `count`

```
 - table index: #4
 - expressions: [count(star) (#0)]
-> AGGREGATE (4)
```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)

### `csv`

```
statement ok
COPY test_agg_load_meta FROM '/var/infinity/test_data/basic.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)


## D

### `DELETE`

```
statement ok
DELETE FROM test_agg_load_meta WHERE c2 = 5;

```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)

### `DELIMITER`

```
statement ok
COPY test_agg_load_meta FROM '/var/infinity/test_data/basic.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS test_agg_load_meta;

```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)

### `default_db`

```
    -> TABLE SCAN (2)
       - table name: test_agg_load_meta(default_db.test_agg_load_meta)
       - table index: #1
```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS test_agg_load_meta;

```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)

### `EXPLAIN`

```
query I
EXPLAIN SELECT COUNT(*) FROM test_agg_load_meta WHERE c2 = 5;
----
```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)

### `expressions`

```
 - table index: #4
 - expressions: [count(star) (#0)]
-> AGGREGATE (4)
```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)


## F

### `FILTER`

```
   - aggregate: [COUNT(c1 (#1))]
  -> FILTER (3)
     - filter: CAST(c2 (#0) AS BigInt) = 5
```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)

### `FORMAT`

```
statement ok
COPY test_agg_load_meta FROM '/var/infinity/test_data/basic.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)

### `FROM`

```
query I
EXPLAIN SELECT COUNT(*) FROM test_agg_load_meta WHERE c2 = 5;
----
```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)

### `filter`

```
  -> FILTER (3)
     - filter: CAST(c2 (#0) AS BigInt) = 5
     - output columns: [c2, __rowid]
```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)


## I

### `INTEGER`

```
statement ok
CREATE TABLE test_agg_load_meta (c1 INTEGER, c2 INTEGER, c3 INTEGER);

```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)

### `index`

```
PROJECT (5)
 - table index: #4
 - expressions: [count(star) (#0)]
```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)

### `infinity`

```
statement ok
COPY test_agg_load_meta FROM '/var/infinity/test_data/basic.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)


## M

### `Merge`

```
 - expressions: [count(star) (#0)]
-> Merge aggregate (7)
   - output columns: [COUNT(c1)]
```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)


## N

### `name`

```
    -> TABLE SCAN (2)
       - table name: test_agg_load_meta(default_db.test_agg_load_meta)
       - table index: #1
```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)


## O

### `output`

```
     - filter: CAST(c2 (#0) AS BigInt) = 5
     - output columns: [c2, __rowid]
    -> TABLE SCAN (2)
```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)

### `output_columns`

```
       - table index: #1
       - output_columns: [c2, __rowid]

```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)


## P

### `PROJECT`

```
----
PROJECT (5)
 - table index: #4
```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)


## Q

### `query`

```

query I
EXPLAIN SELECT COUNT(*) FROM test_agg_load_meta WHERE c2 = 5;
```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)


## S

### `SCAN`

```
     - output columns: [c2, __rowid]
    -> TABLE SCAN (2)
       - table name: test_agg_load_meta(default_db.test_agg_load_meta)
```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)

### `SELECT`

```
query I
EXPLAIN SELECT COUNT(*) FROM test_agg_load_meta WHERE c2 = 5;
----
```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)

### `star`

```
 - table index: #4
 - expressions: [count(star) (#0)]
-> AGGREGATE (4)
```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)

### `statement`

```
statement ok
DROP TABLE IF EXISTS test_agg_load_meta;
```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS test_agg_load_meta;

```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)

### `table`

```
PROJECT (5)
 - table index: #4
 - expressions: [count(star) (#0)]
```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)

### `test_agg_load_meta`

```
statement ok
DROP TABLE IF EXISTS test_agg_load_meta;

```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)

### `test_data`

```
statement ok
COPY test_agg_load_meta FROM '/var/infinity/test_data/basic.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)


## V

### `var`

```
statement ok
COPY test_agg_load_meta FROM '/var/infinity/test_data/basic.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)


## W

### `WHERE`

```
query I
EXPLAIN SELECT COUNT(*) FROM test_agg_load_meta WHERE c2 = 5;
----
```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)

### `WITH`

```
statement ok
COPY test_agg_load_meta FROM '/var/infinity/test_data/basic.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_agg_load_meta_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
