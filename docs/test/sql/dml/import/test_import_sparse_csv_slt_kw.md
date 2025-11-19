# Keywords Index: test_import_sparse_csv.slt

**Source:** `test/sql/dml/import/test_import_sparse_csv.slt`
**Total Keywords:** 33

---


## B

### `BIT`

```
statement ok
CREATE TABLE test_import_sparse (col1 INT, col2 SPARSE(BIT, 30000));

```

[↑ Back to docs](test_import_sparse_csv_slt_docs.md)


## C

### `COPY`

```
statement ok
COPY test_import_sparse FROM '/var/infinity/test_data/sparse_float.csv' WITH (FORMAT CSV);

```

[↑ Back to docs](test_import_sparse_csv_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE test_import_sparse (col1 INT, col2 SPARSE(DOUBLE, 30000));

```

[↑ Back to docs](test_import_sparse_csv_slt_docs.md)

### `CSV`

```
statement ok
COPY test_import_sparse FROM '/var/infinity/test_data/sparse_float.csv' WITH (FORMAT CSV);

```

[↑ Back to docs](test_import_sparse_csv_slt_docs.md)

### `col1`

```
statement ok
CREATE TABLE test_import_sparse (col1 INT, col2 SPARSE(DOUBLE, 30000));

```

[↑ Back to docs](test_import_sparse_csv_slt_docs.md)

### `col2`

```
statement ok
CREATE TABLE test_import_sparse (col1 INT, col2 SPARSE(DOUBLE, 30000));

```

[↑ Back to docs](test_import_sparse_csv_slt_docs.md)

### `csv`

```
statement ok
COPY test_import_sparse FROM '/var/infinity/test_data/sparse_float.csv' WITH (FORMAT CSV);

```

[↑ Back to docs](test_import_sparse_csv_slt_docs.md)


## D

### `DOUBLE`

```
statement ok
CREATE TABLE test_import_sparse (col1 INT, col2 SPARSE(DOUBLE, 30000));

```

[↑ Back to docs](test_import_sparse_csv_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS test_import_sparse;

```

[↑ Back to docs](test_import_sparse_csv_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS test_import_sparse;

```

[↑ Back to docs](test_import_sparse_csv_slt_docs.md)

### `empty`

```
3 [3000:3.000000]
0 (empty)

```

[↑ Back to docs](test_import_sparse_csv_slt_docs.md)

### `error`

```

statement error
COPY test_import_sparse FROM '/var/infinity/test_data/invalid_sparse_float.csv' WITH (FORMAT CSV);
```

[↑ Back to docs](test_import_sparse_csv_slt_docs.md)


## F

### `FLOAT`

```
statement ok
CREATE TABLE test_import_sparse (col1 INT, col2 SPARSE(FLOAT, 30000));

```

[↑ Back to docs](test_import_sparse_csv_slt_docs.md)

### `FORMAT`

```
statement ok
COPY test_import_sparse FROM '/var/infinity/test_data/sparse_float.csv' WITH (FORMAT CSV);

```

[↑ Back to docs](test_import_sparse_csv_slt_docs.md)

### `FROM`

```
statement ok
COPY test_import_sparse FROM '/var/infinity/test_data/sparse_float.csv' WITH (FORMAT CSV);

```

[↑ Back to docs](test_import_sparse_csv_slt_docs.md)


## I

### `INT`

```
statement ok
CREATE TABLE test_import_sparse (col1 INT, col2 SPARSE(DOUBLE, 30000));

```

[↑ Back to docs](test_import_sparse_csv_slt_docs.md)

### `infinity`

```
statement ok
COPY test_import_sparse FROM '/var/infinity/test_data/sparse_float.csv' WITH (FORMAT CSV);

```

[↑ Back to docs](test_import_sparse_csv_slt_docs.md)

### `invalid_sparse_bit`

```
statement error
COPY test_import_sparse FROM '/var/infinity/test_data/invalid_sparse_bit.csv' WITH (FORMAT CSV);

```

[↑ Back to docs](test_import_sparse_csv_slt_docs.md)

### `invalid_sparse_bit2`

```
statement error
COPY test_import_sparse FROM '/var/infinity/test_data/invalid_sparse_bit2.csv' WITH (FORMAT CSV);

```

[↑ Back to docs](test_import_sparse_csv_slt_docs.md)

### `invalid_sparse_float`

```
statement error
COPY test_import_sparse FROM '/var/infinity/test_data/invalid_sparse_float.csv' WITH (FORMAT CSV);

```

[↑ Back to docs](test_import_sparse_csv_slt_docs.md)

### `invalid_sparse_float2`

```
statement error
COPY test_import_sparse FROM '/var/infinity/test_data/invalid_sparse_float2.csv' WITH (FORMAT CSV);

```

[↑ Back to docs](test_import_sparse_csv_slt_docs.md)


## Q

### `query`

```

query I
SELECT * FROM test_import_sparse;
```

[↑ Back to docs](test_import_sparse_csv_slt_docs.md)


## S

### `SELECT`

```
query I
SELECT * FROM test_import_sparse;
----
```

[↑ Back to docs](test_import_sparse_csv_slt_docs.md)

### `SPARSE`

```
statement ok
CREATE TABLE test_import_sparse (col1 INT, col2 SPARSE(DOUBLE, 30000));

```

[↑ Back to docs](test_import_sparse_csv_slt_docs.md)

### `sparse_bit`

```
statement ok
COPY test_import_sparse FROM '/var/infinity/test_data/sparse_bit.csv' WITH (FORMAT CSV);

```

[↑ Back to docs](test_import_sparse_csv_slt_docs.md)

### `sparse_float`

```
statement ok
COPY test_import_sparse FROM '/var/infinity/test_data/sparse_float.csv' WITH (FORMAT CSV);

```

[↑ Back to docs](test_import_sparse_csv_slt_docs.md)

### `sparse_integer`

```
statement ok
COPY test_import_sparse FROM '/var/infinity/test_data/sparse_integer.csv' WITH (FORMAT CSV);

```

[↑ Back to docs](test_import_sparse_csv_slt_docs.md)

### `statement`

```
statement ok
DROP TABLE IF EXISTS test_import_sparse;
```

[↑ Back to docs](test_import_sparse_csv_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS test_import_sparse;

```

[↑ Back to docs](test_import_sparse_csv_slt_docs.md)

### `test_data`

```
statement ok
COPY test_import_sparse FROM '/var/infinity/test_data/sparse_float.csv' WITH (FORMAT CSV);

```

[↑ Back to docs](test_import_sparse_csv_slt_docs.md)

### `test_import_sparse`

```
statement ok
DROP TABLE IF EXISTS test_import_sparse;

```

[↑ Back to docs](test_import_sparse_csv_slt_docs.md)


## V

### `var`

```
statement ok
COPY test_import_sparse FROM '/var/infinity/test_data/sparse_float.csv' WITH (FORMAT CSV);

```

[↑ Back to docs](test_import_sparse_csv_slt_docs.md)


## W

### `WITH`

```
statement ok
COPY test_import_sparse FROM '/var/infinity/test_data/sparse_float.csv' WITH (FORMAT CSV);

```

[↑ Back to docs](test_import_sparse_csv_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
