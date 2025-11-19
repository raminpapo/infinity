# Keywords Index: index_scan_delete.slt

**Source:** `test/sql/dql/index_scan/index_scan_delete.slt`
**Total Keywords:** 35

---


## A

### `AND`

```
query I
SELECT * FROM test_index_scan_delete WHERE (c1 < 5) OR (c1 > 10000 AND c1 < 10005) OR c1 = 19990 ORDER BY c1;
----
```

[↑ Back to docs](index_scan_delete_slt_docs.md)

### `again`

```

# delete again
statement ok
```

[↑ Back to docs](index_scan_delete_slt_docs.md)


## C

### `COPY`

```
statement ok
COPY test_index_scan_delete FROM '/var/infinity/test_data/test_big_index_scan.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](index_scan_delete_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE test_index_scan_delete (c1 integer, mod_256_min_128 tinyint, mod_7 tinyint);

```

[↑ Back to docs](index_scan_delete_slt_docs.md)

### `CSV`

```
statement ok
COPY test_index_scan_delete FROM '/var/infinity/test_data/test_big_index_scan.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](index_scan_delete_slt_docs.md)

### `csv`

```
statement ok
COPY test_index_scan_delete FROM '/var/infinity/test_data/test_big_index_scan.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](index_scan_delete_slt_docs.md)


## D

### `DELETE`

```
statement ok
DELETE FROM test_index_scan_delete WHERE mod_7 = 1;

```

[↑ Back to docs](index_scan_delete_slt_docs.md)

### `DELIMITER`

```
statement ok
COPY test_index_scan_delete FROM '/var/infinity/test_data/test_big_index_scan.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](index_scan_delete_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS test_index_scan_delete;

```

[↑ Back to docs](index_scan_delete_slt_docs.md)

### `delete`

```
statement ok
DROP TABLE IF EXISTS test_index_scan_delete;

```

[↑ Back to docs](index_scan_delete_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS test_index_scan_delete;

```

[↑ Back to docs](index_scan_delete_slt_docs.md)


## F

### `FORMAT`

```
statement ok
COPY test_index_scan_delete FROM '/var/infinity/test_data/test_big_index_scan.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](index_scan_delete_slt_docs.md)

### `FROM`

```
statement ok
COPY test_index_scan_delete FROM '/var/infinity/test_data/test_big_index_scan.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](index_scan_delete_slt_docs.md)

### `filter`

```

# index scan with delete filter
query II
```

[↑ Back to docs](index_scan_delete_slt_docs.md)


## I

### `INDEX`

```
statement ok
CREATE INDEX idx_c1 on test_index_scan_delete(c1);

```

[↑ Back to docs](index_scan_delete_slt_docs.md)

### `idx_c1`

```
statement ok
CREATE INDEX idx_c1 on test_index_scan_delete(c1);

```

[↑ Back to docs](index_scan_delete_slt_docs.md)

### `index`

```
statement ok
DROP TABLE IF EXISTS test_index_scan_delete;

```

[↑ Back to docs](index_scan_delete_slt_docs.md)

### `infinity`

```
statement ok
COPY test_index_scan_delete FROM '/var/infinity/test_data/test_big_index_scan.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](index_scan_delete_slt_docs.md)

### `integer`

```
statement ok
CREATE TABLE test_index_scan_delete (c1 integer, mod_256_min_128 tinyint, mod_7 tinyint);

```

[↑ Back to docs](index_scan_delete_slt_docs.md)


## M

### `mod_256_min_128`

```
statement ok
CREATE TABLE test_index_scan_delete (c1 integer, mod_256_min_128 tinyint, mod_7 tinyint);

```

[↑ Back to docs](index_scan_delete_slt_docs.md)

### `mod_7`

```
statement ok
CREATE TABLE test_index_scan_delete (c1 integer, mod_256_min_128 tinyint, mod_7 tinyint);

```

[↑ Back to docs](index_scan_delete_slt_docs.md)


## O

### `ORDER`

```
query I
SELECT * FROM test_index_scan_delete WHERE (c1 < 5) OR (c1 > 10000 AND c1 < 10005) OR c1 = 19990 ORDER BY c1;
----
```

[↑ Back to docs](index_scan_delete_slt_docs.md)


## Q

### `query`

```
# index scan
query I
SELECT * FROM test_index_scan_delete WHERE (c1 < 5) OR (c1 > 10000 AND c1 < 10005) OR c1 = 19990 ORDER BY c1;
```

[↑ Back to docs](index_scan_delete_slt_docs.md)


## S

### `SELECT`

```
query I
SELECT * FROM test_index_scan_delete WHERE (c1 < 5) OR (c1 > 10000 AND c1 < 10005) OR c1 = 19990 ORDER BY c1;
----
```

[↑ Back to docs](index_scan_delete_slt_docs.md)

### `scan`

```
statement ok
DROP TABLE IF EXISTS test_index_scan_delete;

```

[↑ Back to docs](index_scan_delete_slt_docs.md)

### `statement`

```
statement ok
DROP TABLE IF EXISTS test_index_scan_delete;
```

[↑ Back to docs](index_scan_delete_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS test_index_scan_delete;

```

[↑ Back to docs](index_scan_delete_slt_docs.md)

### `test_big_index_scan`

```
statement ok
COPY test_index_scan_delete FROM '/var/infinity/test_data/test_big_index_scan.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](index_scan_delete_slt_docs.md)

### `test_data`

```
statement ok
COPY test_index_scan_delete FROM '/var/infinity/test_data/test_big_index_scan.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](index_scan_delete_slt_docs.md)

### `test_index_scan_delete`

```
statement ok
DROP TABLE IF EXISTS test_index_scan_delete;

```

[↑ Back to docs](index_scan_delete_slt_docs.md)

### `tinyint`

```
statement ok
CREATE TABLE test_index_scan_delete (c1 integer, mod_256_min_128 tinyint, mod_7 tinyint);

```

[↑ Back to docs](index_scan_delete_slt_docs.md)


## V

### `var`

```
statement ok
COPY test_index_scan_delete FROM '/var/infinity/test_data/test_big_index_scan.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](index_scan_delete_slt_docs.md)


## W

### `WHERE`

```
statement ok
DELETE FROM test_index_scan_delete WHERE mod_7 = 1;

```

[↑ Back to docs](index_scan_delete_slt_docs.md)

### `WITH`

```
statement ok
COPY test_index_scan_delete FROM '/var/infinity/test_data/test_big_index_scan.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](index_scan_delete_slt_docs.md)

### `with`

```

# index scan with delete filter
query II
```

[↑ Back to docs](index_scan_delete_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
