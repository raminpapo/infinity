# Keywords Index: test_knn_hnsw_cos_lsg.slt

**Source:** `test/sql/dql/knn/embedding/test_knn_hnsw_cos_lsg.slt`
**Total Keywords:** 45

---


## A

### `ALTER`

```
statement ok
ALTER idx1 ON test_knn_hnsw_l2 WITH (compress_to_lvq);

```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)

### `alpha`

```
statement ok
CREATE INDEX idx1 ON test_knn_hnsw_l2 (c2) USING Hnsw WITH (M = 16, ef_construction = 200, metric = cos, build_type = lsg, lsg_config = '...
```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)


## B

### `build_type`

```
statement ok
CREATE INDEX idx1 ON test_knn_hnsw_l2 (c2) USING Hnsw WITH (M = 16, ef_construction = 200, metric = cos, build_type = lsg, lsg_config = '...
```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)


## C

### `COPY`

```
statement ok
COPY test_knn_hnsw_l2 FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE test_knn_hnsw_l2(c1 INT, c2 EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)

### `CSV`

```
statement ok
COPY test_knn_hnsw_l2 FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)

### `compress_to_lvq`

```
statement ok
ALTER idx1 ON test_knn_hnsw_l2 WITH (compress_to_lvq);

```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)

### `cos`

```
statement ok
CREATE INDEX idx1 ON test_knn_hnsw_l2 (c2) USING Hnsw WITH (M = 16, ef_construction = 200, metric = cos, build_type = lsg, lsg_config = '...
```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)

### `csv`

```
statement ok
COPY test_knn_hnsw_l2 FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)


## D

### `DELIMITER`

```
statement ok
COPY test_knn_hnsw_l2 FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS test_knn_hnsw_l2;

```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)


## E

### `EMBEDDING`

```
statement ok
CREATE TABLE test_knn_hnsw_l2(c1 INT, c2 EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS test_knn_hnsw_l2;

```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)

### `ef_construction`

```
statement ok
CREATE INDEX idx1 ON test_knn_hnsw_l2 (c2) USING Hnsw WITH (M = 16, ef_construction = 200, metric = cos, build_type = lsg, lsg_config = '...
```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)

### `embedding_float_dim4`

```
statement ok
COPY test_knn_hnsw_l2 FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)


## F

### `FLOAT`

```
statement ok
CREATE TABLE test_knn_hnsw_l2(c1 INT, c2 EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)

### `FORMAT`

```
statement ok
COPY test_knn_hnsw_l2 FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)

### `FROM`

```
statement ok
COPY test_knn_hnsw_l2 FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)

### `float`

```
statement ok
COPY test_knn_hnsw_l2 FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)


## H

### `Hnsw`

```
statement ok
CREATE INDEX idx1 ON test_knn_hnsw_l2 (c2) USING Hnsw WITH (M = 16, ef_construction = 200, metric = cos, build_type = lsg, lsg_config = '...
```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)


## I

### `INDEX`

```
statement ok
CREATE INDEX idx1 ON test_knn_hnsw_l2 (c2) USING Hnsw WITH (M = 16, ef_construction = 200, metric = cos, build_type = lsg, lsg_config = '...
```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)

### `INSERT`

```
statement ok
INSERT INTO test_knn_hnsw_l2 VALUES (2, [0.1, 0.2, 0.3, -0.2]);

```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)

### `INT`

```
statement ok
CREATE TABLE test_knn_hnsw_l2(c1 INT, c2 EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)

### `INTO`

```
statement ok
INSERT INTO test_knn_hnsw_l2 VALUES (2, [0.1, 0.2, 0.3, -0.2]);

```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)

### `idx1`

```
statement ok
CREATE INDEX idx1 ON test_knn_hnsw_l2 (c2) USING Hnsw WITH (M = 16, ef_construction = 200, metric = cos, build_type = lsg, lsg_config = '...
```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)

### `infinity`

```
statement ok
COPY test_knn_hnsw_l2 FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)


## L

### `ls_k`

```
statement ok
CREATE INDEX idx1 ON test_knn_hnsw_l2 (c2) USING Hnsw WITH (M = 16, ef_construction = 200, metric = cos, build_type = lsg, lsg_config = '...
```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)

### `lsg`

```
statement ok
CREATE INDEX idx1 ON test_knn_hnsw_l2 (c2) USING Hnsw WITH (M = 16, ef_construction = 200, metric = cos, build_type = lsg, lsg_config = '...
```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)

### `lsg_config`

```
statement ok
CREATE INDEX idx1 ON test_knn_hnsw_l2 (c2) USING Hnsw WITH (M = 16, ef_construction = 200, metric = cos, build_type = lsg, lsg_config = '...
```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)


## M

### `MATCH`

```
query I
SELECT c1 FROM test_knn_hnsw_l2 SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'l2', 4) WITH (ef = 8);
----
```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)

### `metric`

```
statement ok
CREATE INDEX idx1 ON test_knn_hnsw_l2 (c2) USING Hnsw WITH (M = 16, ef_construction = 200, metric = cos, build_type = lsg, lsg_config = '...
```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)


## Q

### `query`

```

query I
SELECT c1 FROM test_knn_hnsw_l2 SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'l2', 4) WITH (ef = 8);
```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)


## R

### `rerank`

```
query I
SELECT c1 FROM test_knn_hnsw_l2 SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'l2', 4) WITH (ef = 8, rerank);
----
```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)


## S

### `SEARCH`

```
query I
SELECT c1 FROM test_knn_hnsw_l2 SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'l2', 4) WITH (ef = 8);
----
```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)

### `SELECT`

```
query I
SELECT c1 FROM test_knn_hnsw_l2 SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'l2', 4) WITH (ef = 8);
----
```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)

### `sample_raito`

```
statement ok
CREATE INDEX idx1 ON test_knn_hnsw_l2 (c2) USING Hnsw WITH (M = 16, ef_construction = 200, metric = cos, build_type = lsg, lsg_config = '...
```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)

### `statement`

```
statement ok
DROP TABLE IF EXISTS test_knn_hnsw_l2;
```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS test_knn_hnsw_l2;

```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)

### `test_data`

```
statement ok
COPY test_knn_hnsw_l2 FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)

### `test_knn_hnsw_l2`

```
statement ok
DROP TABLE IF EXISTS test_knn_hnsw_l2;

```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)


## U

### `USING`

```
statement ok
CREATE INDEX idx1 ON test_knn_hnsw_l2 (c2) USING Hnsw WITH (M = 16, ef_construction = 200, metric = cos, build_type = lsg, lsg_config = '...
```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)


## V

### `VALUES`

```
statement ok
INSERT INTO test_knn_hnsw_l2 VALUES (2, [0.1, 0.2, 0.3, -0.2]);

```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)

### `VECTOR`

```
query I
SELECT c1 FROM test_knn_hnsw_l2 SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'l2', 4) WITH (ef = 8);
----
```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)

### `var`

```
statement ok
COPY test_knn_hnsw_l2 FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)


## W

### `WITH`

```
statement ok
COPY test_knn_hnsw_l2 FROM '/var/infinity/test_data/embedding_float_dim4.csv' WITH (DELIMITER ',', FORMAT CSV);

```

[↑ Back to docs](test_knn_hnsw_cos_lsg_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
