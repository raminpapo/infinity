# Keywords Index: test_import_tensor_array.slt

**Source:** `test/sql/dml/import/test_import_tensor_array.slt`
**Total Keywords:** 29

---


## B

### `bit`

```
statement ok
CREATE TABLE test_import_tensor_array (c1 int, c2 tensorarray(bit,8));

```

[↑ Back to docs](test_import_tensor_array_slt_docs.md)


## C

### `COPY`

```
statement ok
COPY test_import_tensor_array FROM '/var/infinity/test_data/tensor_array_float_dim4.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_import_tensor_array_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE test_import_tensor_array (c1 int, c2 TensorArray(float,4));

```

[↑ Back to docs](test_import_tensor_array_slt_docs.md)

### `CSV`

```
statement ok
COPY test_import_tensor_array FROM '/var/infinity/test_data/tensor_array_float_dim4.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_import_tensor_array_slt_docs.md)

### `Clean`

```

# Clean up
statement ok
```

[↑ Back to docs](test_import_tensor_array_slt_docs.md)

### `count`

```
query II
SELECT count(*) FROM test_import_tensor_array;
----
```

[↑ Back to docs](test_import_tensor_array_slt_docs.md)

### `csv`

```
statement ok
COPY test_import_tensor_array FROM '/var/infinity/test_data/tensor_array_float_dim4.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_import_tensor_array_slt_docs.md)


## D

### `DELIMITER`

```
statement ok
COPY test_import_tensor_array FROM '/var/infinity/test_data/tensor_array_float_dim4.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_import_tensor_array_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS test_import_tensor_array;

```

[↑ Back to docs](test_import_tensor_array_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS test_import_tensor_array;

```

[↑ Back to docs](test_import_tensor_array_slt_docs.md)

### `error`

```

statement error
COPY test_import_tensor_array FROM '/var/infinity/test_data/tensor_array_float_dim4_invalid.csv' WITH ( DELIMITER ',', FORMAT CSV );
```

[↑ Back to docs](test_import_tensor_array_slt_docs.md)


## F

### `FORMAT`

```
statement ok
COPY test_import_tensor_array FROM '/var/infinity/test_data/tensor_array_float_dim4.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_import_tensor_array_slt_docs.md)

### `FROM`

```
statement ok
COPY test_import_tensor_array FROM '/var/infinity/test_data/tensor_array_float_dim4.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_import_tensor_array_slt_docs.md)

### `float`

```
statement ok
CREATE TABLE test_import_tensor_array (c1 int, c2 TensorArray(float,4));

```

[↑ Back to docs](test_import_tensor_array_slt_docs.md)


## I

### `infinity`

```
statement ok
COPY test_import_tensor_array FROM '/var/infinity/test_data/tensor_array_float_dim4.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_import_tensor_array_slt_docs.md)

### `int`

```
statement ok
CREATE TABLE test_import_tensor_array (c1 int, c2 TensorArray(float,4));

```

[↑ Back to docs](test_import_tensor_array_slt_docs.md)


## Q

### `query`

```

query II
SELECT c1, c2 FROM test_import_tensor_array;
```

[↑ Back to docs](test_import_tensor_array_slt_docs.md)


## S

### `SELECT`

```
query II
SELECT c1, c2 FROM test_import_tensor_array;
----
```

[↑ Back to docs](test_import_tensor_array_slt_docs.md)

### `statement`

```
statement ok
DROP TABLE IF EXISTS test_import_tensor_array;
```

[↑ Back to docs](test_import_tensor_array_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS test_import_tensor_array;

```

[↑ Back to docs](test_import_tensor_array_slt_docs.md)

### `TensorArray`

```
statement ok
CREATE TABLE test_import_tensor_array (c1 int, c2 TensorArray(float,4));

```

[↑ Back to docs](test_import_tensor_array_slt_docs.md)

### `tensor_array_float_dim4`

```
statement ok
COPY test_import_tensor_array FROM '/var/infinity/test_data/tensor_array_float_dim4.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_import_tensor_array_slt_docs.md)

### `tensor_array_float_dim4_invalid`

```
statement error
COPY test_import_tensor_array FROM '/var/infinity/test_data/tensor_array_float_dim4_invalid.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_import_tensor_array_slt_docs.md)

### `tensor_array_float_dim8`

```
statement ok
COPY test_import_tensor_array FROM '/var/infinity/test_data/tensor_array_float_dim8.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_import_tensor_array_slt_docs.md)

### `tensorarray`

```
statement ok
CREATE TABLE test_import_tensor_array (c1 int, c2 tensorarray(bit,8));

```

[↑ Back to docs](test_import_tensor_array_slt_docs.md)

### `test_data`

```
statement ok
COPY test_import_tensor_array FROM '/var/infinity/test_data/tensor_array_float_dim4.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_import_tensor_array_slt_docs.md)

### `test_import_tensor_array`

```
statement ok
DROP TABLE IF EXISTS test_import_tensor_array;

```

[↑ Back to docs](test_import_tensor_array_slt_docs.md)


## V

### `var`

```
statement ok
COPY test_import_tensor_array FROM '/var/infinity/test_data/tensor_array_float_dim4.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_import_tensor_array_slt_docs.md)


## W

### `WITH`

```
statement ok
COPY test_import_tensor_array FROM '/var/infinity/test_data/tensor_array_float_dim4.csv' WITH ( DELIMITER ',', FORMAT CSV );

```

[↑ Back to docs](test_import_tensor_array_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
