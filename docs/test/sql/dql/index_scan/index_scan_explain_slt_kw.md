# Keywords Index: index_scan_explain.slt

**Source:** `test/sql/dql/index_scan/index_scan_explain.slt`
**Total Keywords:** 60

---


## A

### `AND`

```
query I
EXPLAIN SELECT * FROM test_explain_index_scan WHERE (c1 < 5) OR (c1 > 10000 AND c1 < 10005) OR c1 = 19990 ORDER BY c1;
----
```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `ASC`

```
 -> SORT (4)
    - expressions: [c1 (#0) ASC]
    - output columns: [c1, __rowid]
```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `and`

```

# both index scan and ordinary filter
query II
```

[↑ Back to docs](index_scan_explain_slt_docs.md)


## B

### `BigInt`

```
      - table index: #1
      - filter: ((CAST(c1 (#1.0) AS BigInt) < 5) OR ((CAST(c1 (#1.0) AS BigInt) > 10000) AND (CAST(c1 (#1.0) AS BigInt) < 1000...
```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `both`

```

# both index scan and ordinary filter
query II
```

[↑ Back to docs](index_scan_explain_slt_docs.md)


## C

### `CAST`

```
      - table index: #1
      - filter: ((CAST(c1 (#1.0) AS BigInt) < 5) OR ((CAST(c1 (#1.0) AS BigInt) > 10000) AND (CAST(c1 (#1.0) AS BigInt) < 1000...
```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `COPY`

```
statement ok
COPY test_explain_index_scan FROM '/var/infinity/test_data/test_big_index_scan.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE test_explain_index_scan (c1 integer, mod_256_min_128 tinyint, mod_7 tinyint);

```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `CSV`

```
statement ok
COPY test_explain_index_scan FROM '/var/infinity/test_data/test_big_index_scan.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `columns`

```
    - expressions: [c1 (#0) ASC]
    - output columns: [c1, __rowid]
   -> INDEX SCAN (7)
```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `create`

```

# create index on c1
statement ok
```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `csv`

```
statement ok
COPY test_explain_index_scan FROM '/var/infinity/test_data/test_big_index_scan.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](index_scan_explain_slt_docs.md)


## D

### `DELIMITER`

```
statement ok
COPY test_explain_index_scan FROM '/var/infinity/test_data/test_big_index_scan.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS test_explain_index_scan;

```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `default_db`

```
   -> INDEX SCAN (7)
      - table name: test_explain_index_scan(default_db.test_explain_index_scan)
      - table index: #1
```

[↑ Back to docs](index_scan_explain_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS test_explain_index_scan;

```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `EXPLAIN`

```
query I
EXPLAIN SELECT * FROM test_explain_index_scan WHERE (c1 < 5) OR (c1 > 10000 AND c1 < 10005) OR c1 = 19990 ORDER BY c1;
----
```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `expressions`

```
  - table index: #4
  - expressions: [c1 (#0), mod_256_min_128 (#1), mod_7 (#2)]
 -> SORT (4)
```

[↑ Back to docs](index_scan_explain_slt_docs.md)


## F

### `FILTER`

```
    - output columns: [mod_7, c1, __rowid]
   -> FILTER (3)
      - filter: NOT(CAST(mod_7 (#0) AS BigInt) = 1)
```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `FORMAT`

```
statement ok
COPY test_explain_index_scan FROM '/var/infinity/test_data/test_big_index_scan.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `FROM`

```
statement ok
COPY test_explain_index_scan FROM '/var/infinity/test_data/test_big_index_scan.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `filter`

```
      - table index: #1
      - filter: ((CAST(c1 (#1.0) AS BigInt) < 5) OR ((CAST(c1 (#1.0) AS BigInt) > 10000) AND (CAST(c1 (#1.0) AS BigInt) < 1000...
```

[↑ Back to docs](index_scan_explain_slt_docs.md)


## I

### `III`

```
# filter with "NOT" or "!=" is not supported in index scan
query III
EXPLAIN SELECT * FROM test_explain_index_scan where (NOT (c1 < 5)) AND ((c1 > 100...
```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `INDEX`

```
statement ok
CREATE INDEX idx_c1_explain on test_explain_index_scan(c1);

```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `idx_c1_explain`

```
statement ok
CREATE INDEX idx_c1_explain on test_explain_index_scan(c1);

```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `idx_mod_7_explain`

```
statement ok
CREATE INDEX idx_mod_7_explain on test_explain_index_scan(mod_7);

```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `index`

```
statement ok
DROP TABLE IF EXISTS test_explain_index_scan;

```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `indexes`

```

# index scan use two indexes on two columns
query IV
```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `infinity`

```
statement ok
COPY test_explain_index_scan FROM '/var/infinity/test_data/test_big_index_scan.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `integer`

```
statement ok
CREATE TABLE test_explain_index_scan (c1 integer, mod_256_min_128 tinyint, mod_7 tinyint);

```

[↑ Back to docs](index_scan_explain_slt_docs.md)


## M

### `mod_256_min_128`

```
statement ok
CREATE TABLE test_explain_index_scan (c1 integer, mod_256_min_128 tinyint, mod_7 tinyint);

```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `mod_7`

```
statement ok
CREATE TABLE test_explain_index_scan (c1 integer, mod_256_min_128 tinyint, mod_7 tinyint);

```

[↑ Back to docs](index_scan_explain_slt_docs.md)


## N

### `NOT`

```
query II
EXPLAIN SELECT * FROM test_explain_index_scan where ((c1 < 5) OR (c1 > 10000 AND c1 < 10005) OR c1 = 19990) AND NOT mod_7 = 1 ORDER BY c1;
--...
```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `name`

```
   -> INDEX SCAN (7)
      - table name: test_explain_index_scan(default_db.test_explain_index_scan)
      - table index: #1
```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `not`

```

# filter with "NOT" or "!=" is not supported in index scan
query III
```

[↑ Back to docs](index_scan_explain_slt_docs.md)


## O

### `ORDER`

```
query I
EXPLAIN SELECT * FROM test_explain_index_scan WHERE (c1 < 5) OR (c1 > 10000 AND c1 < 10005) OR c1 = 19990 ORDER BY c1;
----
```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `ordinary`

```

# both index scan and ordinary filter
query II
```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `output`

```
    - expressions: [c1 (#0) ASC]
    - output columns: [c1, __rowid]
   -> INDEX SCAN (7)
```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `output_columns`

```
      - filter: ((CAST(c1 (#1.0) AS BigInt) < 5) OR ((CAST(c1 (#1.0) AS BigInt) > 10000) AND (CAST(c1 (#1.0) AS BigInt) < 10005))) OR (CAST(c1 (#1.0) ...
```

[↑ Back to docs](index_scan_explain_slt_docs.md)


## P

### `PROJECT`

```
----
 PROJECT (5)
  - table index: #4
```

[↑ Back to docs](index_scan_explain_slt_docs.md)


## Q

### `query`

```
## index scan
query I
EXPLAIN SELECT * FROM test_explain_index_scan WHERE (c1 < 5) OR (c1 > 10000 AND c1 < 10005) OR c1 = 19990 ORDER BY c1;
```

[↑ Back to docs](index_scan_explain_slt_docs.md)


## S

### `SCAN`

```
    - output columns: [c1, __rowid]
   -> INDEX SCAN (7)
      - table name: test_explain_index_scan(default_db.test_explain_index_scan)
```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `SELECT`

```
query I
EXPLAIN SELECT * FROM test_explain_index_scan WHERE (c1 < 5) OR (c1 > 10000 AND c1 < 10005) OR c1 = 19990 ORDER BY c1;
----
```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `SORT`

```
  - expressions: [c1 (#0), mod_256_min_128 (#1), mod_7 (#2)]
 -> SORT (4)
    - expressions: [c1 (#0) ASC]
```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `scan`

```
statement ok
DROP TABLE IF EXISTS test_explain_index_scan;

```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `statement`

```
statement ok
DROP TABLE IF EXISTS test_explain_index_scan;
```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `supported`

```

# filter with "NOT" or "!=" is not supported in index scan
query III
```

[↑ Back to docs](index_scan_explain_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS test_explain_index_scan;

```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `table`

```
 PROJECT (5)
  - table index: #4
  - expressions: [c1 (#0), mod_256_min_128 (#1), mod_7 (#2)]
```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `test_big_index_scan`

```
statement ok
COPY test_explain_index_scan FROM '/var/infinity/test_data/test_big_index_scan.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `test_data`

```
statement ok
COPY test_explain_index_scan FROM '/var/infinity/test_data/test_big_index_scan.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `test_explain_index_scan`

```
statement ok
DROP TABLE IF EXISTS test_explain_index_scan;

```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `tinyint`

```
statement ok
CREATE TABLE test_explain_index_scan (c1 integer, mod_256_min_128 tinyint, mod_7 tinyint);

```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `two`

```

# index scan use two indexes on two columns
query IV
```

[↑ Back to docs](index_scan_explain_slt_docs.md)


## U

### `use`

```

# index scan use two indexes on two columns
query IV
```

[↑ Back to docs](index_scan_explain_slt_docs.md)


## V

### `var`

```
statement ok
COPY test_explain_index_scan FROM '/var/infinity/test_data/test_big_index_scan.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](index_scan_explain_slt_docs.md)


## W

### `WHERE`

```
query I
EXPLAIN SELECT * FROM test_explain_index_scan WHERE (c1 < 5) OR (c1 > 10000 AND c1 < 10005) OR c1 = 19990 ORDER BY c1;
----
```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `WITH`

```
statement ok
COPY test_explain_index_scan FROM '/var/infinity/test_data/test_big_index_scan.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `where`

```
query II
EXPLAIN SELECT * FROM test_explain_index_scan where ((c1 < 5) OR (c1 > 10000 AND c1 < 10005) OR c1 = 19990) AND NOT mod_7 = 1 ORDER BY c1;
--...
```

[↑ Back to docs](index_scan_explain_slt_docs.md)

### `with`

```

# filter with "NOT" or "!=" is not supported in index scan
query III
```

[↑ Back to docs](index_scan_explain_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
