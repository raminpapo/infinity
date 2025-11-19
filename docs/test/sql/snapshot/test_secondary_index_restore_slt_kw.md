# Keywords Index: test_secondary_index_restore.slt

**Source:** `test/sql/snapshot/test_secondary_index_restore.slt`
**Total Keywords:** 35

---


## A

### `again`

```

#drop and restore again
statement ok
```

[↑ Back to docs](test_secondary_index_restore_slt_docs.md)

### `and`

```

#drop and restore again
statement ok
```

[↑ Back to docs](test_secondary_index_restore_slt_docs.md)


## B

### `boolean`

```
statement ok
CREATE TABLE test_secondary_index (c1 integer, c2 boolean);

```

[↑ Back to docs](test_secondary_index_restore_slt_docs.md)


## C

### `CHECKPOINT_INTERVAL`

```
statement ok
SET CONFIG CHECKPOINT_INTERVAL 0;

```

[↑ Back to docs](test_secondary_index_restore_slt_docs.md)

### `CONFIG`

```
statement ok
SET CONFIG CHECKPOINT_INTERVAL 0;

```

[↑ Back to docs](test_secondary_index_restore_slt_docs.md)

### `COPY`

```
statement ok
COPY test_secondary_index FROM '/var/infinity/test_data/test_big_top.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_secondary_index_restore_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE test_secondary_index (c1 integer, c2 boolean);

```

[↑ Back to docs](test_secondary_index_restore_slt_docs.md)

### `CSV`

```
statement ok
COPY test_secondary_index FROM '/var/infinity/test_data/test_big_top.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_secondary_index_restore_slt_docs.md)

### `csv`

```
statement ok
COPY test_secondary_index FROM '/var/infinity/test_data/test_big_top.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_secondary_index_restore_slt_docs.md)


## D

### `DELIMITER`

```
statement ok
COPY test_secondary_index FROM '/var/infinity/test_data/test_big_top.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_secondary_index_restore_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS test_secondary_index;

```

[↑ Back to docs](test_secondary_index_restore_slt_docs.md)

### `drop`

```

#drop and restore again
statement ok
```

[↑ Back to docs](test_secondary_index_restore_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS test_secondary_index;

```

[↑ Back to docs](test_secondary_index_restore_slt_docs.md)

### `error`

```

statement error
DROP SNAPSHOT secondary_index_backup;
```

[↑ Back to docs](test_secondary_index_restore_slt_docs.md)


## F

### `FORMAT`

```
statement ok
COPY test_secondary_index FROM '/var/infinity/test_data/test_big_top.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_secondary_index_restore_slt_docs.md)

### `FROM`

```
statement ok
COPY test_secondary_index FROM '/var/infinity/test_data/test_big_top.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_secondary_index_restore_slt_docs.md)


## I

### `INDEX`

```
statement ok
CREATE INDEX idx_c1 ON test_secondary_index (c1);

```

[↑ Back to docs](test_secondary_index_restore_slt_docs.md)

### `idx_c1`

```
statement ok
CREATE INDEX idx_c1 ON test_secondary_index (c1);

```

[↑ Back to docs](test_secondary_index_restore_slt_docs.md)

### `infinity`

```
statement ok
COPY test_secondary_index FROM '/var/infinity/test_data/test_big_top.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_secondary_index_restore_slt_docs.md)

### `integer`

```
statement ok
CREATE TABLE test_secondary_index (c1 integer, c2 boolean);

```

[↑ Back to docs](test_secondary_index_restore_slt_docs.md)


## L

### `LIMIT`

```
statement ok
COPY test_secondary_index FROM '/var/infinity/test_data/test_big_top.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_secondary_index_restore_slt_docs.md)


## R

### `RESTORE`

```
statement ok
RESTORE TABLE SNAPSHOT secondary_index_backup;

```

[↑ Back to docs](test_secondary_index_restore_slt_docs.md)

### `restore`

```

#drop and restore again
statement ok
```

[↑ Back to docs](test_secondary_index_restore_slt_docs.md)


## S

### `SELECT`

```
statement ok
SELECT * FROM test_secondary_index LIMIT 1;

```

[↑ Back to docs](test_secondary_index_restore_slt_docs.md)

### `SET`

```
statement ok
SET CONFIG CHECKPOINT_INTERVAL 0;

```

[↑ Back to docs](test_secondary_index_restore_slt_docs.md)

### `SHOW`

```
statement ok
SHOW TABLE test_secondary_index INDEX idx_c1;

```

[↑ Back to docs](test_secondary_index_restore_slt_docs.md)

### `SNAPSHOT`

```
statement ok
CREATE SNAPSHOT secondary_index_backup ON TABLE test_secondary_index;

```

[↑ Back to docs](test_secondary_index_restore_slt_docs.md)

### `secondary_index_backup`

```
statement ok
CREATE SNAPSHOT secondary_index_backup ON TABLE test_secondary_index;

```

[↑ Back to docs](test_secondary_index_restore_slt_docs.md)

### `statement`

```
statement ok
SET CONFIG CHECKPOINT_INTERVAL 0;
```

[↑ Back to docs](test_secondary_index_restore_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS test_secondary_index;

```

[↑ Back to docs](test_secondary_index_restore_slt_docs.md)

### `test_big_top`

```
statement ok
COPY test_secondary_index FROM '/var/infinity/test_data/test_big_top.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_secondary_index_restore_slt_docs.md)

### `test_data`

```
statement ok
COPY test_secondary_index FROM '/var/infinity/test_data/test_big_top.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_secondary_index_restore_slt_docs.md)

### `test_secondary_index`

```
statement ok
DROP TABLE IF EXISTS test_secondary_index;

```

[↑ Back to docs](test_secondary_index_restore_slt_docs.md)


## V

### `var`

```
statement ok
COPY test_secondary_index FROM '/var/infinity/test_data/test_big_top.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_secondary_index_restore_slt_docs.md)


## W

### `WITH`

```
statement ok
COPY test_secondary_index FROM '/var/infinity/test_data/test_big_top.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_secondary_index_restore_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
