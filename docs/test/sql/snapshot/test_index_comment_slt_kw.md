# Keywords Index: test_index_comment.slt

**Source:** `test/sql/snapshot/test_index_comment.slt`
**Total Keywords:** 56

---


## C

### `CHECKPOINT_INTERVAL`

```
statement ok
SET CONFIG CHECKPOINT_INTERVAL 0;

```

[↑ Back to docs](test_index_comment_slt_docs.md)

### `COMMENT`

```
statement ok
CREATE INDEX idx1 ON sqllogic_test_index_comment (col1) USING IVF WITH (metric = l2) COMMENT 'testcomment';

```

[↑ Back to docs](test_index_comment_slt_docs.md)

### `CONFIG`

```
statement ok
SET CONFIG CHECKPOINT_INTERVAL 0;

```

[↑ Back to docs](test_index_comment_slt_docs.md)

### `COPY`

```
statement ok
COPY sqllogic_test_index_comment FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_index_comment_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE sqllogic_test_index_comment (col1 embedding(float,128));

```

[↑ Back to docs](test_index_comment_slt_docs.md)

### `col1`

```
statement ok
CREATE TABLE sqllogic_test_index_comment (col1 embedding(float,128));

```

[↑ Back to docs](test_index_comment_slt_docs.md)

### `comment`

```
# name: test/sql/ddl/index/test_index_comment.sql
# description: Test create index with comment
```

[↑ Back to docs](test_index_comment_slt_docs.md)

### `create`

```
# name: test/sql/ddl/index/test_index_comment.sql
# description: Test create index with comment
# group: [ddl, test_index_comment]
```

[↑ Back to docs](test_index_comment_slt_docs.md)


## D

### `DELIMITER`

```
statement ok
COPY sqllogic_test_index_comment FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_index_comment_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_index_comment;

```

[↑ Back to docs](test_index_comment_slt_docs.md)

### `data`

```

# import data from fvecs file
statement ok
```

[↑ Back to docs](test_index_comment_slt_docs.md)

### `ddl`

```
# name: test/sql/ddl/index/test_index_comment.sql
# description: Test create index with comment
```

[↑ Back to docs](test_index_comment_slt_docs.md)

### `description`

```
# name: test/sql/ddl/index/test_index_comment.sql
# description: Test create index with comment
# group: [ddl, test_index_comment]
```

[↑ Back to docs](test_index_comment_slt_docs.md)

### `does`

```

# now sqllogic itself does not support partially match the output
statement ok
```

[↑ Back to docs](test_index_comment_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_index_comment;

```

[↑ Back to docs](test_index_comment_slt_docs.md)

### `embedding`

```
statement ok
CREATE TABLE sqllogic_test_index_comment (col1 embedding(float,128));

```

[↑ Back to docs](test_index_comment_slt_docs.md)


## F

### `FORMAT`

```
statement ok
COPY sqllogic_test_index_comment FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_index_comment_slt_docs.md)

### `FROM`

```
statement ok
COPY sqllogic_test_index_comment FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_index_comment_slt_docs.md)

### `file`

```

# import data from fvecs file
statement ok
```

[↑ Back to docs](test_index_comment_slt_docs.md)

### `float`

```
statement ok
CREATE TABLE sqllogic_test_index_comment (col1 embedding(float,128));

```

[↑ Back to docs](test_index_comment_slt_docs.md)

### `from`

```

# import data from fvecs file
statement ok
```

[↑ Back to docs](test_index_comment_slt_docs.md)

### `fvecs`

```

# import data from fvecs file
statement ok
```

[↑ Back to docs](test_index_comment_slt_docs.md)


## G

### `group`

```
# description: Test create index with comment
# group: [ddl, test_index_comment]

```

[↑ Back to docs](test_index_comment_slt_docs.md)


## I

### `INDEX`

```
statement ok
CREATE INDEX idx1 ON sqllogic_test_index_comment (col1) USING IVF WITH (metric = l2) COMMENT 'testcomment';

```

[↑ Back to docs](test_index_comment_slt_docs.md)

### `INDEXES`

```
statement ok
SHOW TABLE sqllogic_test_index_comment INDEXES;

```

[↑ Back to docs](test_index_comment_slt_docs.md)

### `IVF`

```
statement ok
CREATE INDEX idx1 ON sqllogic_test_index_comment (col1) USING IVF WITH (metric = l2) COMMENT 'testcomment';

```

[↑ Back to docs](test_index_comment_slt_docs.md)

### `idx1`

```
statement ok
CREATE INDEX idx1 ON sqllogic_test_index_comment (col1) USING IVF WITH (metric = l2) COMMENT 'testcomment';

```

[↑ Back to docs](test_index_comment_slt_docs.md)

### `import`

```

# import data from fvecs file
statement ok
```

[↑ Back to docs](test_index_comment_slt_docs.md)

### `index`

```
# name: test/sql/ddl/index/test_index_comment.sql
# description: Test create index with comment
```

[↑ Back to docs](test_index_comment_slt_docs.md)

### `infinity`

```
statement ok
COPY sqllogic_test_index_comment FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_index_comment_slt_docs.md)

### `itself`

```

# now sqllogic itself does not support partially match the output
statement ok
```

[↑ Back to docs](test_index_comment_slt_docs.md)


## M

### `match`

```

# now sqllogic itself does not support partially match the output
statement ok
```

[↑ Back to docs](test_index_comment_slt_docs.md)

### `metric`

```
statement ok
CREATE INDEX idx1 ON sqllogic_test_index_comment (col1) USING IVF WITH (metric = l2) COMMENT 'testcomment';

```

[↑ Back to docs](test_index_comment_slt_docs.md)


## N

### `name`

```
# name: test/sql/ddl/index/test_index_comment.sql
# description: Test create index with comment
```

[↑ Back to docs](test_index_comment_slt_docs.md)

### `not`

```

# now sqllogic itself does not support partially match the output
statement ok
```

[↑ Back to docs](test_index_comment_slt_docs.md)

### `now`

```

# now sqllogic itself does not support partially match the output
statement ok
```

[↑ Back to docs](test_index_comment_slt_docs.md)


## O

### `output`

```

# now sqllogic itself does not support partially match the output
statement ok
```

[↑ Back to docs](test_index_comment_slt_docs.md)


## P

### `partially`

```

# now sqllogic itself does not support partially match the output
statement ok
```

[↑ Back to docs](test_index_comment_slt_docs.md)


## S

### `SET`

```
statement ok
SET CONFIG CHECKPOINT_INTERVAL 0;

```

[↑ Back to docs](test_index_comment_slt_docs.md)

### `SHOW`

```
statement ok
SHOW TABLE sqllogic_test_index_comment INDEXES;

```

[↑ Back to docs](test_index_comment_slt_docs.md)

### `sql`

```
# name: test/sql/ddl/index/test_index_comment.sql
# description: Test create index with comment
```

[↑ Back to docs](test_index_comment_slt_docs.md)

### `sqllogic`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_index_comment;

```

[↑ Back to docs](test_index_comment_slt_docs.md)

### `sqllogic_test_index_comment`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_index_comment;

```

[↑ Back to docs](test_index_comment_slt_docs.md)

### `statement`

```

statement ok
SET CONFIG CHECKPOINT_INTERVAL 0;
```

[↑ Back to docs](test_index_comment_slt_docs.md)

### `support`

```

# now sqllogic itself does not support partially match the output
statement ok
```

[↑ Back to docs](test_index_comment_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_index_comment;

```

[↑ Back to docs](test_index_comment_slt_docs.md)

### `Test`

```
# name: test/sql/ddl/index/test_index_comment.sql
# description: Test create index with comment
# group: [ddl, test_index_comment]
```

[↑ Back to docs](test_index_comment_slt_docs.md)

### `test`

```
# name: test/sql/ddl/index/test_index_comment.sql
# description: Test create index with comment
```

[↑ Back to docs](test_index_comment_slt_docs.md)

### `test_data`

```
statement ok
COPY sqllogic_test_index_comment FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_index_comment_slt_docs.md)

### `test_index_comment`

```
# name: test/sql/ddl/index/test_index_comment.sql
# description: Test create index with comment
```

[↑ Back to docs](test_index_comment_slt_docs.md)

### `testcomment`

```
statement ok
CREATE INDEX idx1 ON sqllogic_test_index_comment (col1) USING IVF WITH (metric = l2) COMMENT 'testcomment';

```

[↑ Back to docs](test_index_comment_slt_docs.md)

### `the`

```

# now sqllogic itself does not support partially match the output
statement ok
```

[↑ Back to docs](test_index_comment_slt_docs.md)


## U

### `USING`

```
statement ok
CREATE INDEX idx1 ON sqllogic_test_index_comment (col1) USING IVF WITH (metric = l2) COMMENT 'testcomment';

```

[↑ Back to docs](test_index_comment_slt_docs.md)


## V

### `var`

```
statement ok
COPY sqllogic_test_index_comment FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_index_comment_slt_docs.md)


## W

### `WITH`

```
statement ok
COPY sqllogic_test_index_comment FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_index_comment_slt_docs.md)

### `with`

```
# name: test/sql/ddl/index/test_index_comment.sql
# description: Test create index with comment
# group: [ddl, test_index_comment]
```

[↑ Back to docs](test_index_comment_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
