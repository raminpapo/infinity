# Keywords Index: test_hnsw_restore.slt

**Source:** `test/sql/snapshot/test_hnsw_restore.slt`
**Total Keywords:** 63

---


## A

### `again`

```

#drop and restore again
statement ok
```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `and`

```

#drop and restore again
statement ok
```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)


## C

### `CHECKPOINT_INTERVAL`

```
statement ok
SET CONFIG CHECKPOINT_INTERVAL 0;

```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `CONFIG`

```
statement ok
SET CONFIG CHECKPOINT_INTERVAL 0;

```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `COPY`

```
statement ok
COPY sqllogic_test_hnsw FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE sqllogic_test_hnsw (col1 embedding(float,128));

```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `col1`

```
statement ok
CREATE TABLE sqllogic_test_hnsw (col1 embedding(float,128));

```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `create`

```
# name: test/sql/ddl/index/test_hnsw.sql
# description: Test create hnsw index
# group: [ddl, test_hnsw]
```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)


## D

### `DELIMITER`

```
statement ok
COPY sqllogic_test_hnsw FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_hnsw;

```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `data`

```

# import data from fvecs file
statement ok
```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `ddl`

```
# name: test/sql/ddl/index/test_hnsw.sql
# description: Test create hnsw index
```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `description`

```
# name: test/sql/ddl/index/test_hnsw.sql
# description: Test create hnsw index
# group: [ddl, test_hnsw]
```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `drop`

```

#drop and restore again
statement ok
```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_hnsw;

```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `Expecting`

```

# Expecting IDENTIFIER or PRIMARY or UNIQUE
statement ok
```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `ef_construction`

```
statement ok
CREATE INDEX idx1 ON sqllogic_test_hnsw (col1) USING Hnsw WITH (M = 16, ef_construction = 50, metric = l2);

```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `embedding`

```
statement ok
CREATE TABLE sqllogic_test_hnsw (col1 embedding(float,128));

```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)


## F

### `FORMAT`

```
statement ok
COPY sqllogic_test_hnsw FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `FROM`

```
statement ok
COPY sqllogic_test_hnsw FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `file`

```

# import data from fvecs file
statement ok
```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `float`

```
statement ok
CREATE TABLE sqllogic_test_hnsw (col1 embedding(float,128));

```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `from`

```

# import data from fvecs file
statement ok
```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `fvecs`

```

# import data from fvecs file
statement ok
```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)


## G

### `group`

```
# description: Test create hnsw index
# group: [ddl, test_hnsw]

```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)


## H

### `Hnsw`

```
statement ok
CREATE INDEX idx1 ON sqllogic_test_hnsw (col1) USING Hnsw WITH (M = 16, ef_construction = 50, metric = l2);

```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `hnsw`

```
# name: test/sql/ddl/index/test_hnsw.sql
# description: Test create hnsw index
```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)


## I

### `IDENTIFIER`

```

# Expecting IDENTIFIER or PRIMARY or UNIQUE
statement ok
```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `INDEX`

```
statement ok
CREATE INDEX idx1 ON sqllogic_test_hnsw (col1) USING Hnsw WITH (M = 16, ef_construction = 50, metric = l2);

```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `INSERT`

```
statement ok
INSERT INTO sqllogic_test_hnsw VALUES ([0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 1.0, 0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 1....
```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `INTO`

```
statement ok
INSERT INTO sqllogic_test_hnsw VALUES ([0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 1.0, 0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 1....
```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `idx1`

```
statement ok
CREATE INDEX idx1 ON sqllogic_test_hnsw (col1) USING Hnsw WITH (M = 16, ef_construction = 50, metric = l2);

```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `idx2`

```
statement ok
CREATE INDEX idx2 ON sqllogic_test_hnsw (col1) USING Hnsw WITH (M = 16, ef_construction = 50, metric = l2);

```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `import`

```

# import data from fvecs file
statement ok
```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `index`

```
# name: test/sql/ddl/index/test_hnsw.sql
# description: Test create hnsw index
```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `infinity`

```
statement ok
COPY sqllogic_test_hnsw FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)


## L

### `LIMIT`

```
statement ok
COPY sqllogic_test_hnsw FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)


## M

### `MATCH`

```
statement ok
SELECT col1 FROM sqllogic_test_hnsw SEARCH MATCH VECTOR (col1, [0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 1.0, 0.1, 0.2, 0.3, 0.4, 0.5...
```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `metric`

```
statement ok
CREATE INDEX idx1 ON sqllogic_test_hnsw (col1) USING Hnsw WITH (M = 16, ef_construction = 50, metric = l2);

```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)


## N

### `name`

```
# name: test/sql/ddl/index/test_hnsw.sql
# description: Test create hnsw index
```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)


## P

### `PRIMARY`

```

# Expecting IDENTIFIER or PRIMARY or UNIQUE
statement ok
```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)


## R

### `RESTORE`

```
statement ok
RESTORE TABLE SNAPSHOT sqllogic_test_hnsw_backup;

```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `restore`

```

#drop and restore again
statement ok
```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)


## S

### `SEARCH`

```
statement ok
SELECT col1 FROM sqllogic_test_hnsw SEARCH MATCH VECTOR (col1, [0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 1.0, 0.1, 0.2, 0.3, 0.4, 0.5...
```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `SELECT`

```
statement ok
SELECT * FROM sqllogic_test_hnsw LIMIT 1;

```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `SET`

```
statement ok
SET CONFIG CHECKPOINT_INTERVAL 0;

```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `SHOW`

```
statement ok
SHOW TABLE sqllogic_test_hnsw INDEX idx1;

```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `SNAPSHOT`

```
statement ok
CREATE SNAPSHOT sqllogic_test_hnsw_backup ON TABLE sqllogic_test_hnsw;

```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `sql`

```
# name: test/sql/ddl/index/test_hnsw.sql
# description: Test create hnsw index
```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `sqllogic_test_hnsw`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_hnsw;

```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `sqllogic_test_hnsw_backup`

```
statement ok
CREATE SNAPSHOT sqllogic_test_hnsw_backup ON TABLE sqllogic_test_hnsw;

```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `statement`

```

statement ok
SET CONFIG CHECKPOINT_INTERVAL 0;
```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_hnsw;

```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `Test`

```
# name: test/sql/ddl/index/test_hnsw.sql
# description: Test create hnsw index
# group: [ddl, test_hnsw]
```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `test`

```
# name: test/sql/ddl/index/test_hnsw.sql
# description: Test create hnsw index
```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `test_data`

```
statement ok
COPY sqllogic_test_hnsw FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `test_hnsw`

```
# name: test/sql/ddl/index/test_hnsw.sql
# description: Test create hnsw index
```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)


## U

### `UNIQUE`

```

# Expecting IDENTIFIER or PRIMARY or UNIQUE
statement ok
```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `USING`

```
statement ok
CREATE INDEX idx1 ON sqllogic_test_hnsw (col1) USING Hnsw WITH (M = 16, ef_construction = 50, metric = l2);

```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)


## V

### `VALUES`

```
statement ok
INSERT INTO sqllogic_test_hnsw VALUES ([0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 1.0, 0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 1....
```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `VECTOR`

```
statement ok
SELECT col1 FROM sqllogic_test_hnsw SEARCH MATCH VECTOR (col1, [0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 1.0, 0.1, 0.2, 0.3, 0.4, 0.5...
```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)

### `var`

```
statement ok
COPY sqllogic_test_hnsw FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)


## W

### `WITH`

```
statement ok
COPY sqllogic_test_hnsw FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_hnsw_restore_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
