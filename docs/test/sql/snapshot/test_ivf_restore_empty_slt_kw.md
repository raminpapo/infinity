# Keywords Index: test_ivf_restore_empty.slt

**Source:** `test/sql/snapshot/test_ivf_restore_empty.slt`
**Total Keywords:** 46

---


## A

### `again`

```

#drop and restore again
statement ok
```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)

### `and`

```
# name: test/sql/ddl/index/test_ivf.sql
# description: Test create empty ivf index and backup
# group: [ddl, test_ivf]
```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)


## B

### `backup`

```
# name: test/sql/ddl/index/test_ivf.sql
# description: Test create empty ivf index and backup
# group: [ddl, test_ivf]
```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)


## C

### `CHECKPOINT_INTERVAL`

```
statement ok
SET CONFIG CHECKPOINT_INTERVAL 0;

```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)

### `CONFIG`

```
statement ok
SET CONFIG CHECKPOINT_INTERVAL 0;

```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE test_ivf (col1 embedding(float,128));

```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)

### `col1`

```
statement ok
CREATE TABLE test_ivf (col1 embedding(float,128));

```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)

### `create`

```
# name: test/sql/ddl/index/test_ivf.sql
# description: Test create empty ivf index and backup
# group: [ddl, test_ivf]
```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)


## D

### `DROP`

```
statement ok
DROP TABLE IF EXISTS test_ivf;

```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)

### `ddl`

```
# name: test/sql/ddl/index/test_ivf.sql
# description: Test create empty ivf index and backup
```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)

### `description`

```
# name: test/sql/ddl/index/test_ivf.sql
# description: Test create empty ivf index and backup
# group: [ddl, test_ivf]
```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)

### `drop`

```

#drop and restore again
statement ok
```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS test_ivf;

```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)

### `Expecting`

```

# Expecting IDENTIFIER or PRIMARY or UNIQUE
statement ok
```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)

### `embedding`

```
statement ok
CREATE TABLE test_ivf (col1 embedding(float,128));

```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)

### `empty`

```
# name: test/sql/ddl/index/test_ivf.sql
# description: Test create empty ivf index and backup
# group: [ddl, test_ivf]
```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)

### `empty_test_ivf_backup`

```
statement ok
CREATE SNAPSHOT empty_test_ivf_backup ON TABLE test_ivf;

```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)

### `error`

```

statement error
DROP SNAPSHOT empty_test_ivf_backup;
```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)


## F

### `FROM`

```
statement ok
SELECT * FROM test_ivf LIMIT 1;

```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)

### `float`

```
statement ok
CREATE TABLE test_ivf (col1 embedding(float,128));

```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)


## G

### `group`

```
# description: Test create empty ivf index and backup
# group: [ddl, test_ivf]

```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)


## I

### `IDENTIFIER`

```

# Expecting IDENTIFIER or PRIMARY or UNIQUE
statement ok
```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)

### `INDEX`

```
statement ok
CREATE INDEX idx1 ON test_ivf (col1) USING IVF WITH (metric = l2);

```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)

### `IVF`

```
statement ok
CREATE INDEX idx1 ON test_ivf (col1) USING IVF WITH (metric = l2);

```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)

### `idx1`

```
statement ok
CREATE INDEX idx1 ON test_ivf (col1) USING IVF WITH (metric = l2);

```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)

### `index`

```
# name: test/sql/ddl/index/test_ivf.sql
# description: Test create empty ivf index and backup
```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)

### `ivf`

```
# name: test/sql/ddl/index/test_ivf.sql
# description: Test create empty ivf index and backup
```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)


## L

### `LIMIT`

```
statement ok
SELECT * FROM test_ivf LIMIT 1;

```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)


## M

### `metric`

```
statement ok
CREATE INDEX idx1 ON test_ivf (col1) USING IVF WITH (metric = l2);

```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)


## N

### `name`

```
# name: test/sql/ddl/index/test_ivf.sql
# description: Test create empty ivf index and backup
```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)


## P

### `PRIMARY`

```

# Expecting IDENTIFIER or PRIMARY or UNIQUE
statement ok
```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)


## R

### `RESTORE`

```
statement ok
RESTORE TABLE SNAPSHOT empty_test_ivf_backup;

```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)

### `restore`

```

#drop and restore again
statement ok
```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)


## S

### `SELECT`

```
statement ok
SELECT * FROM test_ivf LIMIT 1;

```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)

### `SET`

```
statement ok
SET CONFIG CHECKPOINT_INTERVAL 0;

```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)

### `SHOW`

```
statement ok
SHOW TABLE test_ivf INDEX idx1;

```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)

### `SNAPSHOT`

```
statement ok
CREATE SNAPSHOT empty_test_ivf_backup ON TABLE test_ivf;

```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)

### `sql`

```
# name: test/sql/ddl/index/test_ivf.sql
# description: Test create empty ivf index and backup
```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)

### `statement`

```

statement ok
SET CONFIG CHECKPOINT_INTERVAL 0;
```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS test_ivf;

```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)

### `Test`

```
# name: test/sql/ddl/index/test_ivf.sql
# description: Test create empty ivf index and backup
# group: [ddl, test_ivf]
```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)

### `test`

```
# name: test/sql/ddl/index/test_ivf.sql
# description: Test create empty ivf index and backup
```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)

### `test_ivf`

```
# name: test/sql/ddl/index/test_ivf.sql
# description: Test create empty ivf index and backup
```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)


## U

### `UNIQUE`

```

# Expecting IDENTIFIER or PRIMARY or UNIQUE
statement ok
```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)

### `USING`

```
statement ok
CREATE INDEX idx1 ON test_ivf (col1) USING IVF WITH (metric = l2);

```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)


## W

### `WITH`

```
statement ok
CREATE INDEX idx1 ON test_ivf (col1) USING IVF WITH (metric = l2);

```

[↑ Back to docs](test_ivf_restore_empty_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
