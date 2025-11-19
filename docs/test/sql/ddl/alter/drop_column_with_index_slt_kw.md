# Keywords Index: drop_column_with_index.slt

**Source:** `test/sql/ddl/alter/drop_column_with_index.slt`
**Total Keywords:** 38

---


## A

### `ALTER`

```
statement ok
ALTER TABLE table1 DROP COLUMN(e);

```

[↑ Back to docs](drop_column_with_index_slt_docs.md)


## B

### `BMP`

```
statement ok
CREATE INDEX idx_d ON table1 (d) USING BMP WITH (block_size = 16);

```

[↑ Back to docs](drop_column_with_index_slt_docs.md)

### `block_size`

```
statement ok
CREATE INDEX idx_d ON table1 (d) USING BMP WITH (block_size = 16);

```

[↑ Back to docs](drop_column_with_index_slt_docs.md)


## C

### `COLUMN`

```
statement ok
ALTER TABLE table1 DROP COLUMN(e);

```

[↑ Back to docs](drop_column_with_index_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE table1 (a INT, b VARCHAR, c EMBEDDING(float, 4), d SPARSE(float, 30000), e INT);

```

[↑ Back to docs](drop_column_with_index_slt_docs.md)


## D

### `DROP`

```
statement ok
DROP TABLE IF EXISTS table1;

```

[↑ Back to docs](drop_column_with_index_slt_docs.md)


## E

### `EMBEDDING`

```
statement ok
CREATE TABLE table1 (a INT, b VARCHAR, c EMBEDDING(float, 4), d SPARSE(float, 30000), e INT);

```

[↑ Back to docs](drop_column_with_index_slt_docs.md)

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS table1;

```

[↑ Back to docs](drop_column_with_index_slt_docs.md)


## F

### `FROM`

```
query I
SELECT a FROM table1 SEARCH MATCH TEXT('b', 'text', 'topn=1'), MATCH VECTOR(c, [0.1, 0.2, 0.3, 0.4], 'float', 'l2', 1), MATCH SPARSE(d, [10000...
```

[↑ Back to docs](drop_column_with_index_slt_docs.md)

### `FULLTEXT`

```
statement ok
CREATE INDEX idx_b ON table1 (b) USING FULLTEXT;

```

[↑ Back to docs](drop_column_with_index_slt_docs.md)

### `FUSION`

```
query I
SELECT a FROM table1 SEARCH MATCH TEXT('b', 'text', 'topn=1'), MATCH VECTOR(c, [0.1, 0.2, 0.3, 0.4], 'float', 'l2', 1), MATCH SPARSE(d, [10000...
```

[↑ Back to docs](drop_column_with_index_slt_docs.md)

### `float`

```
statement ok
CREATE TABLE table1 (a INT, b VARCHAR, c EMBEDDING(float, 4), d SPARSE(float, 30000), e INT);

```

[↑ Back to docs](drop_column_with_index_slt_docs.md)


## H

### `Hnsw`

```
statement ok
CREATE INDEX idx_c ON table1 (c) USING Hnsw WITH (metric = l2);

```

[↑ Back to docs](drop_column_with_index_slt_docs.md)


## I

### `INDEX`

```
statement ok
CREATE INDEX idx_b ON table1 (b) USING FULLTEXT;

```

[↑ Back to docs](drop_column_with_index_slt_docs.md)

### `INSERT`

```
statement ok
INSERT INTO table1 VALUES (1, 'text', [0.1, 0.2, 0.3, 0.4], [10000:1.0, 20000:2.0], 1);

```

[↑ Back to docs](drop_column_with_index_slt_docs.md)

### `INT`

```
statement ok
CREATE TABLE table1 (a INT, b VARCHAR, c EMBEDDING(float, 4), d SPARSE(float, 30000), e INT);

```

[↑ Back to docs](drop_column_with_index_slt_docs.md)

### `INTO`

```
statement ok
INSERT INTO table1 VALUES (1, 'text', [0.1, 0.2, 0.3, 0.4], [10000:1.0, 20000:2.0], 1);

```

[↑ Back to docs](drop_column_with_index_slt_docs.md)

### `idx_b`

```
statement ok
CREATE INDEX idx_b ON table1 (b) USING FULLTEXT;

```

[↑ Back to docs](drop_column_with_index_slt_docs.md)

### `idx_c`

```
statement ok
CREATE INDEX idx_c ON table1 (c) USING Hnsw WITH (metric = l2);

```

[↑ Back to docs](drop_column_with_index_slt_docs.md)

### `idx_d`

```
statement ok
CREATE INDEX idx_d ON table1 (d) USING BMP WITH (block_size = 16);

```

[↑ Back to docs](drop_column_with_index_slt_docs.md)


## M

### `MATCH`

```
query I
SELECT a FROM table1 SEARCH MATCH TEXT('b', 'text', 'topn=1'), MATCH VECTOR(c, [0.1, 0.2, 0.3, 0.4], 'float', 'l2', 1), MATCH SPARSE(d, [10000...
```

[↑ Back to docs](drop_column_with_index_slt_docs.md)

### `metric`

```
statement ok
CREATE INDEX idx_c ON table1 (c) USING Hnsw WITH (metric = l2);

```

[↑ Back to docs](drop_column_with_index_slt_docs.md)


## Q

### `query`

```

query I
SELECT a FROM table1 SEARCH MATCH TEXT('b', 'text', 'topn=1'), MATCH VECTOR(c, [0.1, 0.2, 0.3, 0.4], 'float', 'l2', 1), MATCH SPARSE(d, [1000...
```

[↑ Back to docs](drop_column_with_index_slt_docs.md)


## R

### `rrf`

```
query I
SELECT a FROM table1 SEARCH MATCH TEXT('b', 'text', 'topn=1'), MATCH VECTOR(c, [0.1, 0.2, 0.3, 0.4], 'float', 'l2', 1), MATCH SPARSE(d, [10000...
```

[↑ Back to docs](drop_column_with_index_slt_docs.md)


## S

### `SEARCH`

```
query I
SELECT a FROM table1 SEARCH MATCH TEXT('b', 'text', 'topn=1'), MATCH VECTOR(c, [0.1, 0.2, 0.3, 0.4], 'float', 'l2', 1), MATCH SPARSE(d, [10000...
```

[↑ Back to docs](drop_column_with_index_slt_docs.md)

### `SELECT`

```
query I
SELECT a FROM table1 SEARCH MATCH TEXT('b', 'text', 'topn=1'), MATCH VECTOR(c, [0.1, 0.2, 0.3, 0.4], 'float', 'l2', 1), MATCH SPARSE(d, [10000...
```

[↑ Back to docs](drop_column_with_index_slt_docs.md)

### `SPARSE`

```
statement ok
CREATE TABLE table1 (a INT, b VARCHAR, c EMBEDDING(float, 4), d SPARSE(float, 30000), e INT);

```

[↑ Back to docs](drop_column_with_index_slt_docs.md)

### `statement`

```
statement ok
DROP TABLE IF EXISTS table1;
```

[↑ Back to docs](drop_column_with_index_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS table1;

```

[↑ Back to docs](drop_column_with_index_slt_docs.md)

### `TEXT`

```
statement ok
CREATE INDEX idx_b ON table1 (b) USING FULLTEXT;

```

[↑ Back to docs](drop_column_with_index_slt_docs.md)

### `table1`

```
statement ok
DROP TABLE IF EXISTS table1;

```

[↑ Back to docs](drop_column_with_index_slt_docs.md)

### `text`

```
statement ok
INSERT INTO table1 VALUES (1, 'text', [0.1, 0.2, 0.3, 0.4], [10000:1.0, 20000:2.0], 1);

```

[↑ Back to docs](drop_column_with_index_slt_docs.md)

### `topn`

```
query I
SELECT a FROM table1 SEARCH MATCH TEXT('b', 'text', 'topn=1'), MATCH VECTOR(c, [0.1, 0.2, 0.3, 0.4], 'float', 'l2', 1), MATCH SPARSE(d, [10000...
```

[↑ Back to docs](drop_column_with_index_slt_docs.md)


## U

### `USING`

```
statement ok
CREATE INDEX idx_b ON table1 (b) USING FULLTEXT;

```

[↑ Back to docs](drop_column_with_index_slt_docs.md)


## V

### `VALUES`

```
statement ok
INSERT INTO table1 VALUES (1, 'text', [0.1, 0.2, 0.3, 0.4], [10000:1.0, 20000:2.0], 1);

```

[↑ Back to docs](drop_column_with_index_slt_docs.md)

### `VARCHAR`

```
statement ok
CREATE TABLE table1 (a INT, b VARCHAR, c EMBEDDING(float, 4), d SPARSE(float, 30000), e INT);

```

[↑ Back to docs](drop_column_with_index_slt_docs.md)

### `VECTOR`

```
query I
SELECT a FROM table1 SEARCH MATCH TEXT('b', 'text', 'topn=1'), MATCH VECTOR(c, [0.1, 0.2, 0.3, 0.4], 'float', 'l2', 1), MATCH SPARSE(d, [10000...
```

[↑ Back to docs](drop_column_with_index_slt_docs.md)


## W

### `WITH`

```
statement ok
CREATE INDEX idx_c ON table1 (c) USING Hnsw WITH (metric = l2);

```

[↑ Back to docs](drop_column_with_index_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
