# Keywords Index: test_hnsw.slt

**Source:** `test/sql/ddl/index/test_hnsw.slt`
**Total Keywords:** 49

---


## C

### `COPY`

```
statement ok
COPY sqllogic_test_hnsw FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_hnsw_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE sqllogic_test_hnsw (col1 embedding(float,128));

```

[↑ Back to docs](test_hnsw_slt_docs.md)

### `col1`

```
statement ok
CREATE TABLE sqllogic_test_hnsw (col1 embedding(float,128));

```

[↑ Back to docs](test_hnsw_slt_docs.md)

### `create`

```
# name: test/sql/ddl/index/test_hnsw.sql
# description: Test create hnsw index
# group: [ddl, test_hnsw]
```

[↑ Back to docs](test_hnsw_slt_docs.md)


## D

### `DELIMITER`

```
statement ok
COPY sqllogic_test_hnsw FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_hnsw_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_hnsw;

```

[↑ Back to docs](test_hnsw_slt_docs.md)

### `data`

```

# import data from fvecs file
statement ok
```

[↑ Back to docs](test_hnsw_slt_docs.md)

### `ddl`

```
# name: test/sql/ddl/index/test_hnsw.sql
# description: Test create hnsw index
```

[↑ Back to docs](test_hnsw_slt_docs.md)

### `default`

```

# default parameters
statement ok
```

[↑ Back to docs](test_hnsw_slt_docs.md)

### `description`

```
# name: test/sql/ddl/index/test_hnsw.sql
# description: Test create hnsw index
# group: [ddl, test_hnsw]
```

[↑ Back to docs](test_hnsw_slt_docs.md)

### `duplicate`

```

# duplicate index name
statement error
```

[↑ Back to docs](test_hnsw_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_hnsw;

```

[↑ Back to docs](test_hnsw_slt_docs.md)

### `Expecting`

```

# Expecting IDENTIFIER or PRIMARY or UNIQUE
statement ok
```

[↑ Back to docs](test_hnsw_slt_docs.md)

### `ef_construction`

```
statement ok
CREATE INDEX idx1 ON sqllogic_test_hnsw (col1) USING Hnsw WITH (M = 16, ef_construction = 50, metric = l2);

```

[↑ Back to docs](test_hnsw_slt_docs.md)

### `embedding`

```
statement ok
CREATE TABLE sqllogic_test_hnsw (col1 embedding(float,128));

```

[↑ Back to docs](test_hnsw_slt_docs.md)

### `error`

```
# duplicate index name
statement error
CREATE INDEX idx2 ON sqllogic_test_hnsw (col1) USING Hnsw WITH (metric = l2);
```

[↑ Back to docs](test_hnsw_slt_docs.md)


## F

### `FORMAT`

```
statement ok
COPY sqllogic_test_hnsw FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_hnsw_slt_docs.md)

### `FROM`

```
statement ok
COPY sqllogic_test_hnsw FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_hnsw_slt_docs.md)

### `file`

```

# import data from fvecs file
statement ok
```

[↑ Back to docs](test_hnsw_slt_docs.md)

### `float`

```
statement ok
CREATE TABLE sqllogic_test_hnsw (col1 embedding(float,128));

```

[↑ Back to docs](test_hnsw_slt_docs.md)

### `from`

```

# import data from fvecs file
statement ok
```

[↑ Back to docs](test_hnsw_slt_docs.md)

### `fvecs`

```

# import data from fvecs file
statement ok
```

[↑ Back to docs](test_hnsw_slt_docs.md)


## G

### `group`

```
# description: Test create hnsw index
# group: [ddl, test_hnsw]

```

[↑ Back to docs](test_hnsw_slt_docs.md)


## H

### `Hnsw`

```
statement ok
CREATE INDEX idx1 ON sqllogic_test_hnsw (col1) USING Hnsw WITH (M = 16, ef_construction = 50, metric = l2);

```

[↑ Back to docs](test_hnsw_slt_docs.md)

### `hnsw`

```
# name: test/sql/ddl/index/test_hnsw.sql
# description: Test create hnsw index
```

[↑ Back to docs](test_hnsw_slt_docs.md)


## I

### `IDENTIFIER`

```

# Expecting IDENTIFIER or PRIMARY or UNIQUE
statement ok
```

[↑ Back to docs](test_hnsw_slt_docs.md)

### `INDEX`

```
statement ok
CREATE INDEX idx1 ON sqllogic_test_hnsw (col1) USING Hnsw WITH (M = 16, ef_construction = 50, metric = l2);

```

[↑ Back to docs](test_hnsw_slt_docs.md)

### `idx1`

```
statement ok
CREATE INDEX idx1 ON sqllogic_test_hnsw (col1) USING Hnsw WITH (M = 16, ef_construction = 50, metric = l2);

```

[↑ Back to docs](test_hnsw_slt_docs.md)

### `idx2`

```
statement ok
CREATE INDEX idx2 ON sqllogic_test_hnsw (col1) USING Hnsw WITH (metric = l2);

```

[↑ Back to docs](test_hnsw_slt_docs.md)

### `import`

```

# import data from fvecs file
statement ok
```

[↑ Back to docs](test_hnsw_slt_docs.md)

### `index`

```
# name: test/sql/ddl/index/test_hnsw.sql
# description: Test create hnsw index
```

[↑ Back to docs](test_hnsw_slt_docs.md)

### `infinity`

```
statement ok
COPY sqllogic_test_hnsw FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_hnsw_slt_docs.md)


## M

### `metric`

```
statement ok
CREATE INDEX idx1 ON sqllogic_test_hnsw (col1) USING Hnsw WITH (M = 16, ef_construction = 50, metric = l2);

```

[↑ Back to docs](test_hnsw_slt_docs.md)


## N

### `NOT`

```
statement ok
CREATE INDEX IF NOT EXISTS idx2 ON sqllogic_test_hnsw (col1) USING Hnsw WITH (metric = l2);

```

[↑ Back to docs](test_hnsw_slt_docs.md)

### `name`

```
# name: test/sql/ddl/index/test_hnsw.sql
# description: Test create hnsw index
```

[↑ Back to docs](test_hnsw_slt_docs.md)


## P

### `PRIMARY`

```

# Expecting IDENTIFIER or PRIMARY or UNIQUE
statement ok
```

[↑ Back to docs](test_hnsw_slt_docs.md)

### `parameters`

```

# default parameters
statement ok
```

[↑ Back to docs](test_hnsw_slt_docs.md)


## S

### `sql`

```
# name: test/sql/ddl/index/test_hnsw.sql
# description: Test create hnsw index
```

[↑ Back to docs](test_hnsw_slt_docs.md)

### `sqllogic_test_hnsw`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_hnsw;

```

[↑ Back to docs](test_hnsw_slt_docs.md)

### `statement`

```

statement ok
DROP TABLE IF EXISTS sqllogic_test_hnsw;
```

[↑ Back to docs](test_hnsw_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_hnsw;

```

[↑ Back to docs](test_hnsw_slt_docs.md)

### `Test`

```
# name: test/sql/ddl/index/test_hnsw.sql
# description: Test create hnsw index
# group: [ddl, test_hnsw]
```

[↑ Back to docs](test_hnsw_slt_docs.md)

### `test`

```
# name: test/sql/ddl/index/test_hnsw.sql
# description: Test create hnsw index
```

[↑ Back to docs](test_hnsw_slt_docs.md)

### `test_data`

```
statement ok
COPY sqllogic_test_hnsw FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_hnsw_slt_docs.md)

### `test_hnsw`

```
# name: test/sql/ddl/index/test_hnsw.sql
# description: Test create hnsw index
```

[↑ Back to docs](test_hnsw_slt_docs.md)


## U

### `UNIQUE`

```

# Expecting IDENTIFIER or PRIMARY or UNIQUE
statement ok
```

[↑ Back to docs](test_hnsw_slt_docs.md)

### `USING`

```
statement ok
CREATE INDEX idx1 ON sqllogic_test_hnsw (col1) USING Hnsw WITH (M = 16, ef_construction = 50, metric = l2);

```

[↑ Back to docs](test_hnsw_slt_docs.md)


## V

### `var`

```
statement ok
COPY sqllogic_test_hnsw FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_hnsw_slt_docs.md)


## W

### `WITH`

```
statement ok
COPY sqllogic_test_hnsw FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_hnsw_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
