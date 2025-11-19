# Keywords Index: test_ivf.slt

**Source:** `test/sql/ddl/index/test_ivf.slt`
**Total Keywords:** 44

---


## C

### `COPY`

```
statement ok
COPY test_ivf FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_ivf_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE test_ivf (col1 embedding(float,128));

```

[↑ Back to docs](test_ivf_slt_docs.md)

### `col1`

```
statement ok
CREATE TABLE test_ivf (col1 embedding(float,128));

```

[↑ Back to docs](test_ivf_slt_docs.md)

### `create`

```
# name: test/sql/ddl/index/test_ivf.sql
# description: Test create ivf index
# group: [ddl, test_ivf]
```

[↑ Back to docs](test_ivf_slt_docs.md)


## D

### `DELIMITER`

```
statement ok
COPY test_ivf FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_ivf_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS test_ivf;

```

[↑ Back to docs](test_ivf_slt_docs.md)

### `data`

```

# import data from fvecs file
statement ok
```

[↑ Back to docs](test_ivf_slt_docs.md)

### `ddl`

```
# name: test/sql/ddl/index/test_ivf.sql
# description: Test create ivf index
```

[↑ Back to docs](test_ivf_slt_docs.md)

### `description`

```
# name: test/sql/ddl/index/test_ivf.sql
# description: Test create ivf index
# group: [ddl, test_ivf]
```

[↑ Back to docs](test_ivf_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS test_ivf;

```

[↑ Back to docs](test_ivf_slt_docs.md)

### `Expecting`

```

# Expecting IDENTIFIER or PRIMARY or UNIQUE
statement ok
```

[↑ Back to docs](test_ivf_slt_docs.md)

### `embedding`

```
statement ok
CREATE TABLE test_ivf (col1 embedding(float,128));

```

[↑ Back to docs](test_ivf_slt_docs.md)

### `error`

```

statement error
CREATE INDEX idx1 ON test_ivf (col1) USING IVF WITH (metric = l2);
```

[↑ Back to docs](test_ivf_slt_docs.md)


## F

### `FORMAT`

```
statement ok
COPY test_ivf FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_ivf_slt_docs.md)

### `FROM`

```
statement ok
COPY test_ivf FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_ivf_slt_docs.md)

### `file`

```

# import data from fvecs file
statement ok
```

[↑ Back to docs](test_ivf_slt_docs.md)

### `float`

```
statement ok
CREATE TABLE test_ivf (col1 embedding(float,128));

```

[↑ Back to docs](test_ivf_slt_docs.md)

### `from`

```

# import data from fvecs file
statement ok
```

[↑ Back to docs](test_ivf_slt_docs.md)

### `fvecs`

```

# import data from fvecs file
statement ok
```

[↑ Back to docs](test_ivf_slt_docs.md)


## G

### `group`

```
# description: Test create ivf index
# group: [ddl, test_ivf]

```

[↑ Back to docs](test_ivf_slt_docs.md)


## I

### `IDENTIFIER`

```

# Expecting IDENTIFIER or PRIMARY or UNIQUE
statement ok
```

[↑ Back to docs](test_ivf_slt_docs.md)

### `INDEX`

```
statement ok
CREATE INDEX idx1 ON test_ivf (col1) USING IVF WITH (metric = l2);

```

[↑ Back to docs](test_ivf_slt_docs.md)

### `IVF`

```
statement ok
CREATE INDEX idx1 ON test_ivf (col1) USING IVF WITH (metric = l2);

```

[↑ Back to docs](test_ivf_slt_docs.md)

### `idx1`

```
statement ok
CREATE INDEX idx1 ON test_ivf (col1) USING IVF WITH (metric = l2);

```

[↑ Back to docs](test_ivf_slt_docs.md)

### `idx2`

```
statement ok
CREATE INDEX idx2 ON test_ivf (col1) USING IVF WITH (metric = l2);

```

[↑ Back to docs](test_ivf_slt_docs.md)

### `import`

```

# import data from fvecs file
statement ok
```

[↑ Back to docs](test_ivf_slt_docs.md)

### `index`

```
# name: test/sql/ddl/index/test_ivf.sql
# description: Test create ivf index
```

[↑ Back to docs](test_ivf_slt_docs.md)

### `infinity`

```
statement ok
COPY test_ivf FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_ivf_slt_docs.md)

### `ivf`

```
# name: test/sql/ddl/index/test_ivf.sql
# description: Test create ivf index
```

[↑ Back to docs](test_ivf_slt_docs.md)


## M

### `metric`

```
statement ok
CREATE INDEX idx1 ON test_ivf (col1) USING IVF WITH (metric = l2);

```

[↑ Back to docs](test_ivf_slt_docs.md)


## N

### `NOT`

```
statement ok
CREATE INDEX IF NOT EXISTS idx1 ON test_ivf (col1) USING IVF WITH (metric = l2);

```

[↑ Back to docs](test_ivf_slt_docs.md)

### `name`

```
# name: test/sql/ddl/index/test_ivf.sql
# description: Test create ivf index
```

[↑ Back to docs](test_ivf_slt_docs.md)


## P

### `PRIMARY`

```

# Expecting IDENTIFIER or PRIMARY or UNIQUE
statement ok
```

[↑ Back to docs](test_ivf_slt_docs.md)


## S

### `sql`

```
# name: test/sql/ddl/index/test_ivf.sql
# description: Test create ivf index
```

[↑ Back to docs](test_ivf_slt_docs.md)

### `statement`

```

statement ok
DROP TABLE IF EXISTS test_ivf;
```

[↑ Back to docs](test_ivf_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS test_ivf;

```

[↑ Back to docs](test_ivf_slt_docs.md)

### `Test`

```
# name: test/sql/ddl/index/test_ivf.sql
# description: Test create ivf index
# group: [ddl, test_ivf]
```

[↑ Back to docs](test_ivf_slt_docs.md)

### `test`

```
# name: test/sql/ddl/index/test_ivf.sql
# description: Test create ivf index
```

[↑ Back to docs](test_ivf_slt_docs.md)

### `test_data`

```
statement ok
COPY test_ivf FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_ivf_slt_docs.md)

### `test_ivf`

```
# name: test/sql/ddl/index/test_ivf.sql
# description: Test create ivf index
```

[↑ Back to docs](test_ivf_slt_docs.md)


## U

### `UNIQUE`

```

# Expecting IDENTIFIER or PRIMARY or UNIQUE
statement ok
```

[↑ Back to docs](test_ivf_slt_docs.md)

### `USING`

```
statement ok
CREATE INDEX idx1 ON test_ivf (col1) USING IVF WITH (metric = l2);

```

[↑ Back to docs](test_ivf_slt_docs.md)


## V

### `var`

```
statement ok
COPY test_ivf FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_ivf_slt_docs.md)


## W

### `WITH`

```
statement ok
COPY test_ivf FROM '/var/infinity/test_data/test.fvecs' WITH ( DELIMITER ',', FORMAT fvecs);

```

[↑ Back to docs](test_ivf_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
