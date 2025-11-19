# Keywords Index: test_knn_hnsw_i8.slt

**Source:** `test/sql/dql/knn/embedding/test_knn_hnsw_i8.slt`
**Total Keywords:** 60

---


## A

### `allow`

```

# not allow lvq for i8
statement error
```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `another`

```

# copy to create another new block with no index
statement ok
```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)


## B

### `block`

```

# copy to create one block
# 1,"[2 3 4]"
```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)


## C

### `COPY`

```
statement ok
COPY test_knn_hnsw_i8 FROM '/var/infinity/test_data/embedding_int_dim3.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE test_knn_hnsw_i8(c1 INT, c2 EMBEDDING(TINYINT, 3));

```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `CSV`

```
statement ok
COPY test_knn_hnsw_i8 FROM '/var/infinity/test_data/embedding_int_dim3.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `copy`

```

# copy to create one block
# 1,"[2 3 4]"
```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `cos`

```
query I
SELECT c1, SIMILARITY() FROM test_knn_hnsw_i8 SEARCH MATCH VECTOR (c2, [-30, -20, -10], 'TINYINT', 'cosine', 10);
----
```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `cosine`

```
query I
SELECT c1, SIMILARITY() FROM test_knn_hnsw_i8 SEARCH MATCH VECTOR (c2, [-30, -20, -10], 'TINYINT', 'cosine', 10);
----
```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `create`

```

# copy to create one block
# 1,"[2 3 4]"
```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `csv`

```
statement ok
COPY test_knn_hnsw_i8 FROM '/var/infinity/test_data/embedding_int_dim3.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)


## D

### `DELIMITER`

```
statement ok
COPY test_knn_hnsw_i8 FROM '/var/infinity/test_data/embedding_int_dim3.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `DISTANCE`

```
statement error
SELECT c1, DISTANCE() FROM test_knn_hnsw_i8 SEARCH MATCH VECTOR (c2, [0, 0, 0], 'UNSIGNED TINYINT', 'l2', 10);

```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS test_knn_hnsw_i8;

```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)


## E

### `EMBEDDING`

```
statement ok
CREATE TABLE test_knn_hnsw_i8(c1 INT, c2 EMBEDDING(TINYINT, 3));

```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS test_knn_hnsw_i8;

```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `ef_construction`

```
statement error
CREATE INDEX idx1 ON test_knn_hnsw_i8 (c2) USING Hnsw WITH (M = 16, ef_construction = 200, metric = l2, encode = "lvq");

```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `embedding_int_dim3`

```
statement ok
COPY test_knn_hnsw_i8 FROM '/var/infinity/test_data/embedding_int_dim3.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `encode`

```
statement error
CREATE INDEX idx1 ON test_knn_hnsw_i8 (c2) USING Hnsw WITH (M = 16, ef_construction = 200, metric = l2, encode = "lvq");

```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `error`

```

statement error
SELECT c1, DISTANCE() FROM test_knn_hnsw_i8 SEARCH MATCH VECTOR (c2, [0, 0, 0], 'UNSIGNED TINYINT', 'l2', 10);
```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `existing`

```

# create hnsw index on existing 2 segments
statement ok
```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)


## F

### `FORMAT`

```
statement ok
COPY test_knn_hnsw_i8 FROM '/var/infinity/test_data/embedding_int_dim3.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `FROM`

```
statement ok
COPY test_knn_hnsw_i8 FROM '/var/infinity/test_data/embedding_int_dim3.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `for`

```

# not allow lvq for i8
statement error
```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)


## H

### `Hnsw`

```
statement error
CREATE INDEX idx1 ON test_knn_hnsw_i8 (c2) USING Hnsw WITH (M = 16, ef_construction = 200, metric = l2, encode = "lvq");

```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `hnsw`

```
statement ok
DROP TABLE IF EXISTS test_knn_hnsw_i8;

```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)


## I

### `INDEX`

```
statement error
CREATE INDEX idx1 ON test_knn_hnsw_i8 (c2) USING Hnsw WITH (M = 16, ef_construction = 200, metric = l2, encode = "lvq");

```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `INSERT`

```
statement ok
INSERT INTO test_knn_hnsw_i8 VALUES (11, [-3, -2, -1]), (111, [-126, -127, -128]), (1111, [125, 126, 127]);

```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `INT`

```
statement ok
CREATE TABLE test_knn_hnsw_i8(c1 INT, c2 EMBEDDING(TINYINT, 3));

```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `INTO`

```
statement ok
INSERT INTO test_knn_hnsw_i8 VALUES (11, [-3, -2, -1]), (111, [-126, -127, -128]), (1111, [125, 126, 127]);

```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `idx1`

```
statement error
CREATE INDEX idx1 ON test_knn_hnsw_i8 (c2) USING Hnsw WITH (M = 16, ef_construction = 200, metric = l2, encode = "lvq");

```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `idx2`

```
statement ok
CREATE INDEX idx2 ON test_knn_hnsw_i8 (c2) USING Hnsw WITH (M = 16, ef_construction = 200, metric = ip);

```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `idx3`

```
statement ok
CREATE INDEX idx3 ON test_knn_hnsw_i8 (c2) USING Hnsw WITH (M = 16, ef_construction = 200, metric = cos);

```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `index`

```

# create hnsw index on existing 2 segments
statement ok
```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `infinity`

```
statement ok
COPY test_knn_hnsw_i8 FROM '/var/infinity/test_data/embedding_int_dim3.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)


## L

### `lvq`

```

# not allow lvq for i8
statement error
```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)


## M

### `MATCH`

```
statement error
SELECT c1, DISTANCE() FROM test_knn_hnsw_i8 SEARCH MATCH VECTOR (c2, [0, 0, 0], 'UNSIGNED TINYINT', 'l2', 10);

```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `metric`

```
statement error
CREATE INDEX idx1 ON test_knn_hnsw_i8 (c2) USING Hnsw WITH (M = 16, ef_construction = 200, metric = l2, encode = "lvq");

```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)


## N

### `new`

```

# copy to create another new block with no index
statement ok
```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `not`

```

# not allow lvq for i8
statement error
```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)


## O

### `one`

```

# copy to create one block
# 1,"[2 3 4]"
```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)


## Q

### `query`

```

query I
SELECT * FROM test_knn_hnsw_i8;
```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)


## S

### `SEARCH`

```
statement error
SELECT c1, DISTANCE() FROM test_knn_hnsw_i8 SEARCH MATCH VECTOR (c2, [0, 0, 0], 'UNSIGNED TINYINT', 'l2', 10);

```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `SELECT`

```
query I
SELECT * FROM test_knn_hnsw_i8;
----
```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `SIMILARITY`

```
query I
SELECT c1, SIMILARITY() FROM test_knn_hnsw_i8 SEARCH MATCH VECTOR (c2, [3, 2, 1], 'TINYINT', 'ip', 10);
----
```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `segment`

```

# create hnsw index on existing 2 segments
statement ok
```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `segments`

```

# create hnsw index on existing 2 segments
statement ok
```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `select`

```

# select with 2 index segment
query I
```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `statement`

```
statement ok
DROP TABLE IF EXISTS test_knn_hnsw_i8;
```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS test_knn_hnsw_i8;

```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `TINYINT`

```
statement ok
CREATE TABLE test_knn_hnsw_i8(c1 INT, c2 EMBEDDING(TINYINT, 3));

```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `test_data`

```
statement ok
COPY test_knn_hnsw_i8 FROM '/var/infinity/test_data/embedding_int_dim3.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `test_knn_hnsw_i8`

```
statement ok
DROP TABLE IF EXISTS test_knn_hnsw_i8;

```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)


## U

### `UNSIGNED`

```
statement error
SELECT c1, DISTANCE() FROM test_knn_hnsw_i8 SEARCH MATCH VECTOR (c2, [0, 0, 0], 'UNSIGNED TINYINT', 'l2', 10);

```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `USING`

```
statement error
CREATE INDEX idx1 ON test_knn_hnsw_i8 (c2) USING Hnsw WITH (M = 16, ef_construction = 200, metric = l2, encode = "lvq");

```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)


## V

### `VALUES`

```
statement ok
INSERT INTO test_knn_hnsw_i8 VALUES (11, [-3, -2, -1]), (111, [-126, -127, -128]), (1111, [125, 126, 127]);

```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `VECTOR`

```
statement error
SELECT c1, DISTANCE() FROM test_knn_hnsw_i8 SEARCH MATCH VECTOR (c2, [0, 0, 0], 'UNSIGNED TINYINT', 'l2', 10);

```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `var`

```
statement ok
COPY test_knn_hnsw_i8 FROM '/var/infinity/test_data/embedding_int_dim3.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)


## W

### `WITH`

```
statement ok
COPY test_knn_hnsw_i8 FROM '/var/infinity/test_data/embedding_int_dim3.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)

### `with`

```

# select with 2 index segment
query I
```

[↑ Back to docs](test_knn_hnsw_i8_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
