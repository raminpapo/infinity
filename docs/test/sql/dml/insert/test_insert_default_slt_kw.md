# Keywords Index: test_insert_default.slt

**Source:** `test/sql/dml/insert/test_insert_default.slt`
**Total Keywords:** 51

---


## A

### `abcdefghijklmnopqrstuvwxyz`

```
query I
INSERT INTO test_default1 VALUES (5, 6, 'abcdefghijklmnopqrstuvwxyz');
----
```

[↑ Back to docs](test_insert_default_slt_docs.md)


## C

### `CREATE`

```
statement ok
CREATE TABLE test_default1 (product_no integer, price integer default 9, description varchar default 'test_str');

```

[↑ Back to docs](test_insert_default_slt_docs.md)

### `Clean`

```

# Clean up
statement ok
```

[↑ Back to docs](test_insert_default_slt_docs.md)

### `col1`

```
statement ok
CREATE TABLE test_default2 (col1 int, col2 int, col3 int default 8);

```

[↑ Back to docs](test_insert_default_slt_docs.md)

### `col2`

```
statement ok
CREATE TABLE test_default2 (col1 int, col2 int, col3 int default 8);

```

[↑ Back to docs](test_insert_default_slt_docs.md)

### `col3`

```
statement ok
CREATE TABLE test_default2 (col1 int, col2 int, col3 int default 8);

```

[↑ Back to docs](test_insert_default_slt_docs.md)

### `count`

```
query II
SELECT count(*) FROM test_default1;
----
```

[↑ Back to docs](test_insert_default_slt_docs.md)


## D

### `DEFAULT`

```
statement ok
CREATE TABLE test_default_embedding (col1 INT, col2 EMBEDDING(FLOAT,16) DEFAULT [0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15]);

```

[↑ Back to docs](test_insert_default_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS test_default1;

```

[↑ Back to docs](test_insert_default_slt_docs.md)

### `data`

```

# insert data
query I
```

[↑ Back to docs](test_insert_default_slt_docs.md)

### `default`

```
# name: test/sql/dml/insert/test_insert_default.slt
# description: Test insert
```

[↑ Back to docs](test_insert_default_slt_docs.md)

### `description`

```
# name: test/sql/dml/insert/test_insert_default.slt
# description: Test insert
# group: [dml, insert]
```

[↑ Back to docs](test_insert_default_slt_docs.md)

### `dimension`

```

# insert embedding with error dimension
statement error
```

[↑ Back to docs](test_insert_default_slt_docs.md)

### `dml`

```
# name: test/sql/dml/insert/test_insert_default.slt
# description: Test insert
```

[↑ Back to docs](test_insert_default_slt_docs.md)


## E

### `EMBEDDING`

```
statement ok
CREATE TABLE test_default_embedding (col1 INT, col2 EMBEDDING(FLOAT,16) DEFAULT [0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15]);

```

[↑ Back to docs](test_insert_default_slt_docs.md)

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS test_default1;

```

[↑ Back to docs](test_insert_default_slt_docs.md)

### `embedding`

```

# Test embedding type
statement ok
```

[↑ Back to docs](test_insert_default_slt_docs.md)

### `error`

```

statement error
INSERT INTO test_default1(price) VALUES (7);
```

[↑ Back to docs](test_insert_default_slt_docs.md)


## F

### `FLOAT`

```
statement ok
CREATE TABLE test_default_embedding (col1 INT, col2 EMBEDDING(FLOAT,16) DEFAULT [0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15]);

```

[↑ Back to docs](test_insert_default_slt_docs.md)

### `FROM`

```
query II
SELECT * FROM test_default1;
----
```

[↑ Back to docs](test_insert_default_slt_docs.md)


## G

### `group`

```
# description: Test insert
# group: [dml, insert]

```

[↑ Back to docs](test_insert_default_slt_docs.md)


## I

### `INSERT`

```
query I
INSERT INTO test_default1 VALUES (1);
----
```

[↑ Back to docs](test_insert_default_slt_docs.md)

### `INT`

```
query I
INSERT INTO test_default1 VALUES (1);
----
```

[↑ Back to docs](test_insert_default_slt_docs.md)

### `INTO`

```
query I
INSERT INTO test_default1 VALUES (1);
----
```

[↑ Back to docs](test_insert_default_slt_docs.md)

### `insert`

```
# name: test/sql/dml/insert/test_insert_default.slt
# description: Test insert
```

[↑ Back to docs](test_insert_default_slt_docs.md)

### `int`

```
statement ok
CREATE TABLE test_default1 (product_no integer, price integer default 9, description varchar default 'test_str');

```

[↑ Back to docs](test_insert_default_slt_docs.md)

### `integer`

```
statement ok
CREATE TABLE test_default1 (product_no integer, price integer default 9, description varchar default 'test_str');

```

[↑ Back to docs](test_insert_default_slt_docs.md)


## N

### `name`

```
# name: test/sql/dml/insert/test_insert_default.slt
# description: Test insert
```

[↑ Back to docs](test_insert_default_slt_docs.md)


## O

### `only`

```

# Parse only support
statement ok
```

[↑ Back to docs](test_insert_default_slt_docs.md)


## P

### `Parse`

```

# Parse only support
statement ok
```

[↑ Back to docs](test_insert_default_slt_docs.md)

### `price`

```
statement ok
CREATE TABLE test_default1 (product_no integer, price integer default 9, description varchar default 'test_str');

```

[↑ Back to docs](test_insert_default_slt_docs.md)

### `product_no`

```
statement ok
CREATE TABLE test_default1 (product_no integer, price integer default 9, description varchar default 'test_str');

```

[↑ Back to docs](test_insert_default_slt_docs.md)


## Q

### `query`

```
# insert data
query I
INSERT INTO test_default1 VALUES (1);
```

[↑ Back to docs](test_insert_default_slt_docs.md)


## R

### `rowsort`

```

query II rowsort
SELECT * FROM test_default1;
```

[↑ Back to docs](test_insert_default_slt_docs.md)


## S

### `SELECT`

```
query II
SELECT * FROM test_default1;
----
```

[↑ Back to docs](test_insert_default_slt_docs.md)

### `slt`

```
# name: test/sql/dml/insert/test_insert_default.slt
# description: Test insert
```

[↑ Back to docs](test_insert_default_slt_docs.md)

### `sql`

```
# name: test/sql/dml/insert/test_insert_default.slt
# description: Test insert
```

[↑ Back to docs](test_insert_default_slt_docs.md)

### `statement`

```

statement ok
DROP TABLE IF EXISTS test_default1;
```

[↑ Back to docs](test_insert_default_slt_docs.md)

### `support`

```

# Parse only support
statement ok
```

[↑ Back to docs](test_insert_default_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS test_default1;

```

[↑ Back to docs](test_insert_default_slt_docs.md)

### `Test`

```
# name: test/sql/dml/insert/test_insert_default.slt
# description: Test insert
# group: [dml, insert]
```

[↑ Back to docs](test_insert_default_slt_docs.md)

### `test`

```
# name: test/sql/dml/insert/test_insert_default.slt
# description: Test insert
```

[↑ Back to docs](test_insert_default_slt_docs.md)

### `test_default1`

```
statement ok
DROP TABLE IF EXISTS test_default1;

```

[↑ Back to docs](test_insert_default_slt_docs.md)

### `test_default2`

```
statement ok
DROP TABLE IF EXISTS test_default2;

```

[↑ Back to docs](test_insert_default_slt_docs.md)

### `test_default_embedding`

```
statement ok
DROP TABLE IF EXISTS test_default_embedding;

```

[↑ Back to docs](test_insert_default_slt_docs.md)

### `test_insert_default`

```
# name: test/sql/dml/insert/test_insert_default.slt
# description: Test insert
```

[↑ Back to docs](test_insert_default_slt_docs.md)

### `test_str`

```
statement ok
CREATE TABLE test_default1 (product_no integer, price integer default 9, description varchar default 'test_str');

```

[↑ Back to docs](test_insert_default_slt_docs.md)

### `type`

```

# Test embedding type
statement ok
```

[↑ Back to docs](test_insert_default_slt_docs.md)


## V

### `VALUES`

```
query I
INSERT INTO test_default1 VALUES (1);
----
```

[↑ Back to docs](test_insert_default_slt_docs.md)

### `varchar`

```
statement ok
CREATE TABLE test_default1 (product_no integer, price integer default 9, description varchar default 'test_str');

```

[↑ Back to docs](test_insert_default_slt_docs.md)


## W

### `with`

```

# insert embedding with error dimension
statement error
```

[↑ Back to docs](test_insert_default_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
