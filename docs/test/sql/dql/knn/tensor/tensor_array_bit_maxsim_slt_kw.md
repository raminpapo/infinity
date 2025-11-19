# Keywords Index: tensor_array_bit_maxsim.slt

**Source:** `test/sql/dql/knn/tensor/tensor_array_bit_maxsim.slt`
**Total Keywords:** 35

---


## B

### `bfloat16`

```
query I
SELECT c1, SCORE() FROM tensor_array_bit_maxsim SEARCH MATCH TENSOR (c2, [1, 1, 1, 0, 1, 0, 1, 1], 'bfloat16', 'maxsim', '');
----
```

[↑ Back to docs](tensor_array_bit_maxsim_slt_docs.md)

### `bit`

```
statement ok
DROP TABLE IF EXISTS tensor_array_bit_maxsim;

```

[↑ Back to docs](tensor_array_bit_maxsim_slt_docs.md)


## C

### `COPY`

```
statement ok
COPY tensor_array_bit_maxsim FROM '/var/infinity/test_data/tensor_array_bit_dim8.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](tensor_array_bit_maxsim_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE tensor_array_bit_maxsim (c1 int, c2 TensorArray(bit,8));

```

[↑ Back to docs](tensor_array_bit_maxsim_slt_docs.md)

### `CSV`

```
statement ok
COPY tensor_array_bit_maxsim FROM '/var/infinity/test_data/tensor_array_bit_dim8.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](tensor_array_bit_maxsim_slt_docs.md)

### `Cleanup`

```

# Cleanup
statement ok
```

[↑ Back to docs](tensor_array_bit_maxsim_slt_docs.md)

### `csv`

```
statement ok
COPY tensor_array_bit_maxsim FROM '/var/infinity/test_data/tensor_array_bit_dim8.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](tensor_array_bit_maxsim_slt_docs.md)


## D

### `DELIMITER`

```
statement ok
COPY tensor_array_bit_maxsim FROM '/var/infinity/test_data/tensor_array_bit_dim8.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](tensor_array_bit_maxsim_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS tensor_array_bit_maxsim;

```

[↑ Back to docs](tensor_array_bit_maxsim_slt_docs.md)

### `default`

```

# default top 10
query I
```

[↑ Back to docs](tensor_array_bit_maxsim_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS tensor_array_bit_maxsim;

```

[↑ Back to docs](tensor_array_bit_maxsim_slt_docs.md)


## F

### `FORMAT`

```
statement ok
COPY tensor_array_bit_maxsim FROM '/var/infinity/test_data/tensor_array_bit_dim8.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](tensor_array_bit_maxsim_slt_docs.md)

### `FROM`

```
statement ok
COPY tensor_array_bit_maxsim FROM '/var/infinity/test_data/tensor_array_bit_dim8.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](tensor_array_bit_maxsim_slt_docs.md)

### `float`

```
query I
SELECT c1, SCORE() FROM tensor_array_bit_maxsim SEARCH MATCH TENSOR (c2, [0.0, -10.0, 0.0, 0.7, 9.2, 45.6, -55.8, 3.5], 'float', 'maxsim', '')...
```

[↑ Back to docs](tensor_array_bit_maxsim_slt_docs.md)

### `float16`

```
query I
SELECT c1, SCORE() FROM tensor_array_bit_maxsim SEARCH MATCH TENSOR (c2, [5, -10, 0, 0, 0, 0, 11, 0], 'float16', 'maxsim', '');
----
```

[↑ Back to docs](tensor_array_bit_maxsim_slt_docs.md)


## I

### `infinity`

```
statement ok
COPY tensor_array_bit_maxsim FROM '/var/infinity/test_data/tensor_array_bit_dim8.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](tensor_array_bit_maxsim_slt_docs.md)

### `int`

```
statement ok
CREATE TABLE tensor_array_bit_maxsim (c1 int, c2 TensorArray(bit,8));

```

[↑ Back to docs](tensor_array_bit_maxsim_slt_docs.md)


## M

### `MATCH`

```
query I
SELECT c1, SCORE() FROM tensor_array_bit_maxsim SEARCH MATCH TENSOR (c2, [0.0, -10.0, 0.0, 0.7, 9.2, 45.6, -55.8, 3.5], 'float', 'maxsim', '')...
```

[↑ Back to docs](tensor_array_bit_maxsim_slt_docs.md)

### `maxsim`

```
statement ok
DROP TABLE IF EXISTS tensor_array_bit_maxsim;

```

[↑ Back to docs](tensor_array_bit_maxsim_slt_docs.md)


## O

### `option`

```

# option top 2
query I
```

[↑ Back to docs](tensor_array_bit_maxsim_slt_docs.md)


## Q

### `query`

```
# default top 10
query I
SELECT c1, SCORE() FROM tensor_array_bit_maxsim SEARCH MATCH TENSOR (c2, [0.0, -10.0, 0.0, 0.7, 9.2, 45.6, -55.8, 3.5], 'floa...
```

[↑ Back to docs](tensor_array_bit_maxsim_slt_docs.md)


## S

### `SCORE`

```
query I
SELECT c1, SCORE() FROM tensor_array_bit_maxsim SEARCH MATCH TENSOR (c2, [0.0, -10.0, 0.0, 0.7, 9.2, 45.6, -55.8, 3.5], 'float', 'maxsim', '')...
```

[↑ Back to docs](tensor_array_bit_maxsim_slt_docs.md)

### `SEARCH`

```
query I
SELECT c1, SCORE() FROM tensor_array_bit_maxsim SEARCH MATCH TENSOR (c2, [0.0, -10.0, 0.0, 0.7, 9.2, 45.6, -55.8, 3.5], 'float', 'maxsim', '')...
```

[↑ Back to docs](tensor_array_bit_maxsim_slt_docs.md)

### `SELECT`

```
query I
SELECT c1, SCORE() FROM tensor_array_bit_maxsim SEARCH MATCH TENSOR (c2, [0.0, -10.0, 0.0, 0.7, 9.2, 45.6, -55.8, 3.5], 'float', 'maxsim', '')...
```

[↑ Back to docs](tensor_array_bit_maxsim_slt_docs.md)

### `statement`

```

statement ok
DROP TABLE IF EXISTS tensor_array_bit_maxsim;
```

[↑ Back to docs](tensor_array_bit_maxsim_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS tensor_array_bit_maxsim;

```

[↑ Back to docs](tensor_array_bit_maxsim_slt_docs.md)

### `TENSOR`

```
query I
SELECT c1, SCORE() FROM tensor_array_bit_maxsim SEARCH MATCH TENSOR (c2, [0.0, -10.0, 0.0, 0.7, 9.2, 45.6, -55.8, 3.5], 'float', 'maxsim', '')...
```

[↑ Back to docs](tensor_array_bit_maxsim_slt_docs.md)

### `TensorArray`

```
statement ok
CREATE TABLE tensor_array_bit_maxsim (c1 int, c2 TensorArray(bit,8));

```

[↑ Back to docs](tensor_array_bit_maxsim_slt_docs.md)

### `tensor_array_bit_dim8`

```
statement ok
COPY tensor_array_bit_maxsim FROM '/var/infinity/test_data/tensor_array_bit_dim8.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](tensor_array_bit_maxsim_slt_docs.md)

### `tensor_array_bit_maxsim`

```
statement ok
DROP TABLE IF EXISTS tensor_array_bit_maxsim;

```

[↑ Back to docs](tensor_array_bit_maxsim_slt_docs.md)

### `test_data`

```
statement ok
COPY tensor_array_bit_maxsim FROM '/var/infinity/test_data/tensor_array_bit_dim8.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](tensor_array_bit_maxsim_slt_docs.md)

### `top`

```

# default top 10
query I
```

[↑ Back to docs](tensor_array_bit_maxsim_slt_docs.md)

### `topn`

```
query I
SELECT c1, SCORE() FROM tensor_array_bit_maxsim SEARCH MATCH TENSOR (c2, [1, 1, 1, 0, 1, 0, 1, 1], 'float16', 'maxsim', 'topn=2');
----
```

[↑ Back to docs](tensor_array_bit_maxsim_slt_docs.md)


## V

### `var`

```
statement ok
COPY tensor_array_bit_maxsim FROM '/var/infinity/test_data/tensor_array_bit_dim8.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](tensor_array_bit_maxsim_slt_docs.md)


## W

### `WITH`

```
statement ok
COPY tensor_array_bit_maxsim FROM '/var/infinity/test_data/tensor_array_bit_dim8.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](tensor_array_bit_maxsim_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
