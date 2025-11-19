# Keywords Index: test_ivf_restore.slt

**Source:** `test/sql/snapshot/test_ivf_restore.slt`
**Total Keywords:** 56

---


## A

### `again`

```

#drop and restore again
statement ok
```

[↑ Back to docs](test_ivf_restore_slt_docs.md)

### `and`

```

#drop and restore again
statement ok
```

[↑ Back to docs](test_ivf_restore_slt_docs.md)


## C

### `CHECKPOINT_INTERVAL`

```
statement ok
SET CONFIG CHECKPOINT_INTERVAL 0;

```

[↑ Back to docs](test_ivf_restore_slt_docs.md)

### `CONFIG`

```
statement ok
SET CONFIG CHECKPOINT_INTERVAL 0;

```

[↑ Back to docs](test_ivf_restore_slt_docs.md)

### `COPY`

```
statement ok
COPY test_ivf FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_ivf_restore_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE test_ivf (col1 embedding(float,128));

```

[↑ Back to docs](test_ivf_restore_slt_docs.md)

### `col1`

```
statement ok
CREATE TABLE test_ivf (col1 embedding(float,128));

```

[↑ Back to docs](test_ivf_restore_slt_docs.md)

### `create`

```
# name: test/sql/ddl/index/test_ivf.sql
# description: Test create ivf index
# group: [ddl, test_ivf]
```

[↑ Back to docs](test_ivf_restore_slt_docs.md)


## D

### `DELIMITER`

```
statement ok
COPY test_ivf FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_ivf_restore_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS test_ivf;

```

[↑ Back to docs](test_ivf_restore_slt_docs.md)

### `data`

```

# import data from fvecs file
statement ok
```

[↑ Back to docs](test_ivf_restore_slt_docs.md)

### `ddl`

```
# name: test/sql/ddl/index/test_ivf.sql
# description: Test create ivf index
```

[↑ Back to docs](test_ivf_restore_slt_docs.md)

### `description`

```
# name: test/sql/ddl/index/test_ivf.sql
# description: Test create ivf index
# group: [ddl, test_ivf]
```

[↑ Back to docs](test_ivf_restore_slt_docs.md)

### `drop`

```

#drop and restore again
statement ok
```

[↑ Back to docs](test_ivf_restore_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS test_ivf;

```

[↑ Back to docs](test_ivf_restore_slt_docs.md)

### `Expecting`

```

# Expecting IDENTIFIER or PRIMARY or UNIQUE
statement ok
```

[↑ Back to docs](test_ivf_restore_slt_docs.md)

### `embedding`

```
statement ok
CREATE TABLE test_ivf (col1 embedding(float,128));

```

[↑ Back to docs](test_ivf_restore_slt_docs.md)

### `error`

```

statement error
DROP SNAPSHOT test_ivf_backup;
```

[↑ Back to docs](test_ivf_restore_slt_docs.md)


## F

### `FORMAT`

```
statement ok
COPY test_ivf FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_ivf_restore_slt_docs.md)

### `FROM`

```
statement ok
COPY test_ivf FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_ivf_restore_slt_docs.md)

### `file`

```

# import data from fvecs file
statement ok
```

[↑ Back to docs](test_ivf_restore_slt_docs.md)

### `float`

```
statement ok
CREATE TABLE test_ivf (col1 embedding(float,128));

```

[↑ Back to docs](test_ivf_restore_slt_docs.md)

### `from`

```

# import data from fvecs file
statement ok
```

[↑ Back to docs](test_ivf_restore_slt_docs.md)

### `fvecs`

```

# import data from fvecs file
statement ok
```

[↑ Back to docs](test_ivf_restore_slt_docs.md)


## G

### `group`

```
# description: Test create ivf index
# group: [ddl, test_ivf]

```

[↑ Back to docs](test_ivf_restore_slt_docs.md)


## I

### `IDENTIFIER`

```

# Expecting IDENTIFIER or PRIMARY or UNIQUE
statement ok
```

[↑ Back to docs](test_ivf_restore_slt_docs.md)

### `INDEX`

```
statement ok
CREATE INDEX idx1 ON test_ivf (col1) USING IVF WITH (metric = l2);

```

[↑ Back to docs](test_ivf_restore_slt_docs.md)

### `IVF`

```
statement ok
CREATE INDEX idx1 ON test_ivf (col1) USING IVF WITH (metric = l2);

```

[↑ Back to docs](test_ivf_restore_slt_docs.md)

### `idx1`

```
statement ok
CREATE INDEX idx1 ON test_ivf (col1) USING IVF WITH (metric = l2);

```

[↑ Back to docs](test_ivf_restore_slt_docs.md)

### `import`

```

# import data from fvecs file
statement ok
```

[↑ Back to docs](test_ivf_restore_slt_docs.md)

### `index`

```
# name: test/sql/ddl/index/test_ivf.sql
# description: Test create ivf index
```

[↑ Back to docs](test_ivf_restore_slt_docs.md)

### `infinity`

```
statement ok
COPY test_ivf FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_ivf_restore_slt_docs.md)

### `ivf`

```
# name: test/sql/ddl/index/test_ivf.sql
# description: Test create ivf index
```

[↑ Back to docs](test_ivf_restore_slt_docs.md)


## L

### `LIMIT`

```
statement ok
COPY test_ivf FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_ivf_restore_slt_docs.md)


## M

### `metric`

```
statement ok
CREATE INDEX idx1 ON test_ivf (col1) USING IVF WITH (metric = l2);

```

[↑ Back to docs](test_ivf_restore_slt_docs.md)


## N

### `name`

```
# name: test/sql/ddl/index/test_ivf.sql
# description: Test create ivf index
```

[↑ Back to docs](test_ivf_restore_slt_docs.md)


## P

### `PRIMARY`

```

# Expecting IDENTIFIER or PRIMARY or UNIQUE
statement ok
```

[↑ Back to docs](test_ivf_restore_slt_docs.md)


## R

### `RESTORE`

```
statement ok
RESTORE TABLE SNAPSHOT test_ivf_backup;

```

[↑ Back to docs](test_ivf_restore_slt_docs.md)

### `restore`

```

#drop and restore again
statement ok
```

[↑ Back to docs](test_ivf_restore_slt_docs.md)


## S

### `SELECT`

```
statement ok
SELECT * FROM test_ivf LIMIT 1;

```

[↑ Back to docs](test_ivf_restore_slt_docs.md)

### `SET`

```
statement ok
SET CONFIG CHECKPOINT_INTERVAL 0;

```

[↑ Back to docs](test_ivf_restore_slt_docs.md)

### `SHOW`

```
statement ok
SHOW TABLE test_ivf INDEX idx1;

```

[↑ Back to docs](test_ivf_restore_slt_docs.md)

### `SNAPSHOT`

```
statement ok
CREATE SNAPSHOT test_ivf_backup ON TABLE test_ivf;

```

[↑ Back to docs](test_ivf_restore_slt_docs.md)

### `SNAPSHOTS`

```
statement ok
SHOW SNAPSHOTS

```

[↑ Back to docs](test_ivf_restore_slt_docs.md)

### `sql`

```
# name: test/sql/ddl/index/test_ivf.sql
# description: Test create ivf index
```

[↑ Back to docs](test_ivf_restore_slt_docs.md)

### `statement`

```

statement ok
SET CONFIG CHECKPOINT_INTERVAL 0;
```

[↑ Back to docs](test_ivf_restore_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS test_ivf;

```

[↑ Back to docs](test_ivf_restore_slt_docs.md)

### `Test`

```
# name: test/sql/ddl/index/test_ivf.sql
# description: Test create ivf index
# group: [ddl, test_ivf]
```

[↑ Back to docs](test_ivf_restore_slt_docs.md)

### `test`

```
# name: test/sql/ddl/index/test_ivf.sql
# description: Test create ivf index
```

[↑ Back to docs](test_ivf_restore_slt_docs.md)

### `test_data`

```
statement ok
COPY test_ivf FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_ivf_restore_slt_docs.md)

### `test_ivf`

```
# name: test/sql/ddl/index/test_ivf.sql
# description: Test create ivf index
```

[↑ Back to docs](test_ivf_restore_slt_docs.md)

### `test_ivf_backup`

```
statement ok
CREATE SNAPSHOT test_ivf_backup ON TABLE test_ivf;

```

[↑ Back to docs](test_ivf_restore_slt_docs.md)


## U

### `UNIQUE`

```

# Expecting IDENTIFIER or PRIMARY or UNIQUE
statement ok
```

[↑ Back to docs](test_ivf_restore_slt_docs.md)

### `USING`

```
statement ok
CREATE INDEX idx1 ON test_ivf (col1) USING IVF WITH (metric = l2);

```

[↑ Back to docs](test_ivf_restore_slt_docs.md)


## V

### `var`

```
statement ok
COPY test_ivf FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_ivf_restore_slt_docs.md)


## W

### `WITH`

```
statement ok
COPY test_ivf FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_ivf_restore_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
