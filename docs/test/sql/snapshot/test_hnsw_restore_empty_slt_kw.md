# Keywords Index: test_hnsw_restore_empty.slt

**Source:** `test/sql/snapshot/test_hnsw_restore_empty.slt`
**Total Keywords:** 49

---


## A

### `again`

```

#drop and restore again
statement ok
```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)

### `and`

```
# name: test/sql/ddl/index/test_hnsw.sql
# description: Test create empty hnsw index and snapshot backup
# group: [ddl, test_hnsw]
```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)


## B

### `backup`

```
# name: test/sql/ddl/index/test_hnsw.sql
# description: Test create empty hnsw index and snapshot backup
# group: [ddl, test_hnsw]
```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)


## C

### `CHECKPOINT_INTERVAL`

```
statement ok
SET CONFIG CHECKPOINT_INTERVAL 0;

```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)

### `CONFIG`

```
statement ok
SET CONFIG CHECKPOINT_INTERVAL 0;

```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE sqllogic_test_hnsw (col1 embedding(float,128));

```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)

### `col1`

```
statement ok
CREATE TABLE sqllogic_test_hnsw (col1 embedding(float,128));

```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)

### `create`

```
# name: test/sql/ddl/index/test_hnsw.sql
# description: Test create empty hnsw index and snapshot backup
# group: [ddl, test_hnsw]
```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)


## D

### `DROP`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_hnsw;

```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)

### `ddl`

```
# name: test/sql/ddl/index/test_hnsw.sql
# description: Test create empty hnsw index and snapshot backup
```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)

### `description`

```
# name: test/sql/ddl/index/test_hnsw.sql
# description: Test create empty hnsw index and snapshot backup
# group: [ddl, test_hnsw]
```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)

### `drop`

```

#drop and restore again
statement ok
```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_hnsw;

```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)

### `Expecting`

```

# Expecting IDENTIFIER or PRIMARY or UNIQUE
statement ok
```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)

### `ef_construction`

```
statement ok
CREATE INDEX idx1 ON sqllogic_test_hnsw (col1) USING Hnsw WITH (M = 16, ef_construction = 50, metric = l2);

```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)

### `embedding`

```
statement ok
CREATE TABLE sqllogic_test_hnsw (col1 embedding(float,128));

```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)

### `empty`

```
# name: test/sql/ddl/index/test_hnsw.sql
# description: Test create empty hnsw index and snapshot backup
# group: [ddl, test_hnsw]
```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)

### `empty_sqllogic_test_hnsw_backup`

```
statement ok
CREATE SNAPSHOT empty_sqllogic_test_hnsw_backup ON TABLE sqllogic_test_hnsw;

```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)

### `error`

```

statement error
DROP SNAPSHOT empty_sqllogic_test_hnsw_backup;
```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)


## F

### `FROM`

```
statement ok
SELECT * FROM sqllogic_test_hnsw LIMIT 1;

```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)

### `float`

```
statement ok
CREATE TABLE sqllogic_test_hnsw (col1 embedding(float,128));

```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)


## G

### `group`

```
# description: Test create empty hnsw index and snapshot backup
# group: [ddl, test_hnsw]

```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)


## H

### `Hnsw`

```
statement ok
CREATE INDEX idx1 ON sqllogic_test_hnsw (col1) USING Hnsw WITH (M = 16, ef_construction = 50, metric = l2);

```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)

### `hnsw`

```
# name: test/sql/ddl/index/test_hnsw.sql
# description: Test create empty hnsw index and snapshot backup
```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)


## I

### `IDENTIFIER`

```

# Expecting IDENTIFIER or PRIMARY or UNIQUE
statement ok
```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)

### `INDEX`

```
statement ok
CREATE INDEX idx1 ON sqllogic_test_hnsw (col1) USING Hnsw WITH (M = 16, ef_construction = 50, metric = l2);

```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)

### `idx1`

```
statement ok
CREATE INDEX idx1 ON sqllogic_test_hnsw (col1) USING Hnsw WITH (M = 16, ef_construction = 50, metric = l2);

```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)

### `index`

```
# name: test/sql/ddl/index/test_hnsw.sql
# description: Test create empty hnsw index and snapshot backup
```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)


## L

### `LIMIT`

```
statement ok
SELECT * FROM sqllogic_test_hnsw LIMIT 1;

```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)


## M

### `metric`

```
statement ok
CREATE INDEX idx1 ON sqllogic_test_hnsw (col1) USING Hnsw WITH (M = 16, ef_construction = 50, metric = l2);

```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)


## N

### `name`

```
# name: test/sql/ddl/index/test_hnsw.sql
# description: Test create empty hnsw index and snapshot backup
```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)


## P

### `PRIMARY`

```

# Expecting IDENTIFIER or PRIMARY or UNIQUE
statement ok
```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)


## R

### `RESTORE`

```
statement ok
RESTORE TABLE SNAPSHOT empty_sqllogic_test_hnsw_backup;

```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)

### `restore`

```

#drop and restore again
statement ok
```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)


## S

### `SELECT`

```
statement ok
SELECT * FROM sqllogic_test_hnsw LIMIT 1;

```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)

### `SET`

```
statement ok
SET CONFIG CHECKPOINT_INTERVAL 0;

```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)

### `SHOW`

```
statement ok
SHOW TABLE sqllogic_test_hnsw INDEX idx1;

```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)

### `SNAPSHOT`

```
statement ok
CREATE SNAPSHOT empty_sqllogic_test_hnsw_backup ON TABLE sqllogic_test_hnsw;

```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)

### `snapshot`

```
# name: test/sql/ddl/index/test_hnsw.sql
# description: Test create empty hnsw index and snapshot backup
# group: [ddl, test_hnsw]
```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)

### `sql`

```
# name: test/sql/ddl/index/test_hnsw.sql
# description: Test create empty hnsw index and snapshot backup
```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)

### `sqllogic_test_hnsw`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_hnsw;

```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)

### `statement`

```

statement ok
SET CONFIG CHECKPOINT_INTERVAL 0;
```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_hnsw;

```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)

### `Test`

```
# name: test/sql/ddl/index/test_hnsw.sql
# description: Test create empty hnsw index and snapshot backup
# group: [ddl, test_hnsw]
```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)

### `test`

```
# name: test/sql/ddl/index/test_hnsw.sql
# description: Test create empty hnsw index and snapshot backup
```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)

### `test_hnsw`

```
# name: test/sql/ddl/index/test_hnsw.sql
# description: Test create empty hnsw index and snapshot backup
```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)


## U

### `UNIQUE`

```

# Expecting IDENTIFIER or PRIMARY or UNIQUE
statement ok
```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)

### `USING`

```
statement ok
CREATE INDEX idx1 ON sqllogic_test_hnsw (col1) USING Hnsw WITH (M = 16, ef_construction = 50, metric = l2);

```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)


## W

### `WITH`

```
statement ok
CREATE INDEX idx1 ON sqllogic_test_hnsw (col1) USING Hnsw WITH (M = 16, ef_construction = 50, metric = l2);

```

[↑ Back to docs](test_hnsw_restore_empty_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
