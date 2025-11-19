# Keywords Index: cache_config.slt

**Source:** `test/sql/config/cache_config.slt`
**Total Keywords:** 58

---


## A

### `AND`

```
query I
EXPLAIN SELECT * FROM cache_config_test WHERE (c1 < 5) OR (c1 > 10000 AND c1 < 10005) OR c1 = 19990 ORDER BY c1;
----
```

[↑ Back to docs](cache_config_slt_docs.md)

### `ASC`

```
 -> SORT (4)
    - expressions: [c1 (#0) ASC]
    - output columns: [c1, __rowid]
```

[↑ Back to docs](cache_config_slt_docs.md)


## B

### `BigInt`

```
      - table index: #1
      - filter: ((CAST(c1 (#1.0) AS BigInt) < 5) OR ((CAST(c1 (#1.0) AS BigInt) > 10000) AND (CAST(c1 (#1.0) AS BigInt) < 1000...
```

[↑ Back to docs](cache_config_slt_docs.md)


## C

### `CAST`

```
      - table index: #1
      - filter: ((CAST(c1 (#1.0) AS BigInt) < 5) OR ((CAST(c1 (#1.0) AS BigInt) > 10000) AND (CAST(c1 (#1.0) AS BigInt) < 1000...
```

[↑ Back to docs](cache_config_slt_docs.md)

### `CONFIG`

```
statement ok
SET CONFIG result_cache "on";

```

[↑ Back to docs](cache_config_slt_docs.md)

### `COPY`

```
statement ok
COPY cache_config_test FROM '/var/infinity/test_data/test_big_index_scan.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](cache_config_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE cache_config_test (c1 integer, mod_256_min_128 tinyint, mod_7 tinyint);

```

[↑ Back to docs](cache_config_slt_docs.md)

### `CSV`

```
statement ok
COPY cache_config_test FROM '/var/infinity/test_data/test_big_index_scan.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](cache_config_slt_docs.md)

### `cache`

```
statement ok
DROP TABLE IF EXISTS cache_config_test;

```

[↑ Back to docs](cache_config_slt_docs.md)

### `cache_config_test`

```
statement ok
DROP TABLE IF EXISTS cache_config_test;

```

[↑ Back to docs](cache_config_slt_docs.md)

### `cache_result_capacity`

```
statement ok
SET CONFIG cache_result_capacity 5000;

```

[↑ Back to docs](cache_config_slt_docs.md)

### `cache_result_num`

```
query I
SHOW GLOBAL VARIABLE cache_result_num;
----
```

[↑ Back to docs](cache_config_slt_docs.md)

### `clear`

```
statement ok
SET CONFIG result_cache "clear";

```

[↑ Back to docs](cache_config_slt_docs.md)

### `columns`

```
    - expressions: [c1 (#0) ASC]
    - output columns: [c1, __rowid]
   -> INDEX SCAN (7)
```

[↑ Back to docs](cache_config_slt_docs.md)

### `csv`

```
statement ok
COPY cache_config_test FROM '/var/infinity/test_data/test_big_index_scan.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](cache_config_slt_docs.md)


## D

### `DELIMITER`

```
statement ok
COPY cache_config_test FROM '/var/infinity/test_data/test_big_index_scan.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](cache_config_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS cache_config_test;

```

[↑ Back to docs](cache_config_slt_docs.md)

### `default_db`

```
   -> INDEX SCAN (7)
      - table name: cache_config_test(default_db.cache_config_test)
      - table index: #1
```

[↑ Back to docs](cache_config_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS cache_config_test;

```

[↑ Back to docs](cache_config_slt_docs.md)

### `EXPLAIN`

```
query I
EXPLAIN SELECT * FROM cache_config_test WHERE (c1 < 5) OR (c1 > 10000 AND c1 < 10005) OR c1 = 19990 ORDER BY c1;
----
```

[↑ Back to docs](cache_config_slt_docs.md)

### `error`

```

statement error
SHOW GLOBAL VARIABLE cache_result_num;
```

[↑ Back to docs](cache_config_slt_docs.md)

### `expressions`

```
  - table index: #4
  - expressions: [c1 (#0), mod_256_min_128 (#1), mod_7 (#2)]
 -> SORT (4)
```

[↑ Back to docs](cache_config_slt_docs.md)


## F

### `FORMAT`

```
statement ok
COPY cache_config_test FROM '/var/infinity/test_data/test_big_index_scan.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](cache_config_slt_docs.md)

### `FROM`

```
statement ok
COPY cache_config_test FROM '/var/infinity/test_data/test_big_index_scan.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](cache_config_slt_docs.md)

### `filter`

```
      - table index: #1
      - filter: ((CAST(c1 (#1.0) AS BigInt) < 5) OR ((CAST(c1 (#1.0) AS BigInt) > 10000) AND (CAST(c1 (#1.0) AS BigInt) < 1000...
```

[↑ Back to docs](cache_config_slt_docs.md)


## G

### `GLOBAL`

```
query I
SHOW GLOBAL VARIABLE cache_result_capacity;
----
```

[↑ Back to docs](cache_config_slt_docs.md)


## I

### `INDEX`

```
statement ok
CREATE INDEX idx_c1 on cache_config_test(c1);

```

[↑ Back to docs](cache_config_slt_docs.md)

### `idx_c1`

```
statement ok
CREATE INDEX idx_c1 on cache_config_test(c1);

```

[↑ Back to docs](cache_config_slt_docs.md)

### `index`

```
statement ok
COPY cache_config_test FROM '/var/infinity/test_data/test_big_index_scan.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](cache_config_slt_docs.md)

### `infinity`

```
statement ok
COPY cache_config_test FROM '/var/infinity/test_data/test_big_index_scan.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](cache_config_slt_docs.md)

### `integer`

```
statement ok
CREATE TABLE cache_config_test (c1 integer, mod_256_min_128 tinyint, mod_7 tinyint);

```

[↑ Back to docs](cache_config_slt_docs.md)


## M

### `mod_256_min_128`

```
statement ok
CREATE TABLE cache_config_test (c1 integer, mod_256_min_128 tinyint, mod_7 tinyint);

```

[↑ Back to docs](cache_config_slt_docs.md)

### `mod_7`

```
statement ok
CREATE TABLE cache_config_test (c1 integer, mod_256_min_128 tinyint, mod_7 tinyint);

```

[↑ Back to docs](cache_config_slt_docs.md)


## N

### `name`

```
   -> INDEX SCAN (7)
      - table name: cache_config_test(default_db.cache_config_test)
      - table index: #1
```

[↑ Back to docs](cache_config_slt_docs.md)


## O

### `ORDER`

```
query I
EXPLAIN SELECT * FROM cache_config_test WHERE (c1 < 5) OR (c1 > 10000 AND c1 < 10005) OR c1 = 19990 ORDER BY c1;
----
```

[↑ Back to docs](cache_config_slt_docs.md)

### `off`

```
statement ok
SET CONFIG result_cache "off";

```

[↑ Back to docs](cache_config_slt_docs.md)

### `output`

```
    - expressions: [c1 (#0) ASC]
    - output columns: [c1, __rowid]
   -> INDEX SCAN (7)
```

[↑ Back to docs](cache_config_slt_docs.md)

### `output_columns`

```
      - filter: ((CAST(c1 (#1.0) AS BigInt) < 5) OR ((CAST(c1 (#1.0) AS BigInt) > 10000) AND (CAST(c1 (#1.0) AS BigInt) < 10005))) OR (CAST(c1 (#1.0) ...
```

[↑ Back to docs](cache_config_slt_docs.md)


## P

### `PROJECT`

```
----
 PROJECT (5)
  - table index: #4
```

[↑ Back to docs](cache_config_slt_docs.md)


## Q

### `query`

```

query I
SHOW GLOBAL VARIABLE cache_result_capacity;
```

[↑ Back to docs](cache_config_slt_docs.md)


## R

### `Read`

```
    - output columns: [c1, __rowid]
   -> Read cache (7)
      - table name: (default_db.cache_config_test)
```

[↑ Back to docs](cache_config_slt_docs.md)

### `result_cache`

```
statement ok
SET CONFIG result_cache "on";

```

[↑ Back to docs](cache_config_slt_docs.md)


## S

### `SCAN`

```
    - output columns: [c1, __rowid]
   -> INDEX SCAN (7)
      - table name: cache_config_test(default_db.cache_config_test)
```

[↑ Back to docs](cache_config_slt_docs.md)

### `SELECT`

```
query I
EXPLAIN SELECT * FROM cache_config_test WHERE (c1 < 5) OR (c1 > 10000 AND c1 < 10005) OR c1 = 19990 ORDER BY c1;
----
```

[↑ Back to docs](cache_config_slt_docs.md)

### `SET`

```
statement ok
SET CONFIG result_cache "on";

```

[↑ Back to docs](cache_config_slt_docs.md)

### `SHOW`

```
query I
SHOW GLOBAL VARIABLE cache_result_capacity;
----
```

[↑ Back to docs](cache_config_slt_docs.md)

### `SORT`

```
  - expressions: [c1 (#0), mod_256_min_128 (#1), mod_7 (#2)]
 -> SORT (4)
    - expressions: [c1 (#0) ASC]
```

[↑ Back to docs](cache_config_slt_docs.md)

### `statement`

```
statement ok
DROP TABLE IF EXISTS cache_config_test;
```

[↑ Back to docs](cache_config_slt_docs.md)

### `suspend`

```
statement ok
SET CONFIG result_cache "suspend";

```

[↑ Back to docs](cache_config_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS cache_config_test;

```

[↑ Back to docs](cache_config_slt_docs.md)

### `table`

```
 PROJECT (5)
  - table index: #4
  - expressions: [c1 (#0), mod_256_min_128 (#1), mod_7 (#2)]
```

[↑ Back to docs](cache_config_slt_docs.md)

### `test_big_index_scan`

```
statement ok
COPY cache_config_test FROM '/var/infinity/test_data/test_big_index_scan.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](cache_config_slt_docs.md)

### `test_data`

```
statement ok
COPY cache_config_test FROM '/var/infinity/test_data/test_big_index_scan.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](cache_config_slt_docs.md)

### `tinyint`

```
statement ok
CREATE TABLE cache_config_test (c1 integer, mod_256_min_128 tinyint, mod_7 tinyint);

```

[↑ Back to docs](cache_config_slt_docs.md)


## V

### `VARIABLE`

```
query I
SHOW GLOBAL VARIABLE cache_result_capacity;
----
```

[↑ Back to docs](cache_config_slt_docs.md)

### `var`

```
statement ok
COPY cache_config_test FROM '/var/infinity/test_data/test_big_index_scan.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](cache_config_slt_docs.md)


## W

### `WHERE`

```
query I
EXPLAIN SELECT * FROM cache_config_test WHERE (c1 < 5) OR (c1 > 10000 AND c1 < 10005) OR c1 = 19990 ORDER BY c1;
----
```

[↑ Back to docs](cache_config_slt_docs.md)

### `WITH`

```
statement ok
COPY cache_config_test FROM '/var/infinity/test_data/test_big_index_scan.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](cache_config_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
