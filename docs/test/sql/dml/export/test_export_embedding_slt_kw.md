# Keywords Index: test_export_embedding.slt

**Source:** `test/sql/dml/export/test_export_embedding.slt`
**Total Keywords:** 35

---


## A

### `age`

```
statement ok
CREATE TABLE sqllogic_test_export_jsonl (name VARCHAR, age INT, embedding_column EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](test_export_embedding_slt_docs.md)


## C

### `COPY`

```
query I
COPY sqllogic_test_export_jsonl TO '/var/infinity/test_data/tmp/test_export_embedding.jsonl' WITH (FORMAT JSONL, DELIMITER ',');

```

[↑ Back to docs](test_export_embedding_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE sqllogic_test_export_jsonl (name VARCHAR, age INT, embedding_column EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](test_export_embedding_slt_docs.md)

### `CSV`

```
query I
COPY sqllogic_test_export_jsonl TO '/var/infinity/test_data/tmp/test_export_embedding.csv' WITH (FORMAT CSV, DELIMITER ',');

```

[↑ Back to docs](test_export_embedding_slt_docs.md)

### `count`

```
query III
SELECT count(*) FROM sqllogic_test_export_jsonl;
----
```

[↑ Back to docs](test_export_embedding_slt_docs.md)

### `csv`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_export_csv;

```

[↑ Back to docs](test_export_embedding_slt_docs.md)


## D

### `DELIMITER`

```
query I
COPY sqllogic_test_export_jsonl TO '/var/infinity/test_data/tmp/test_export_embedding.jsonl' WITH (FORMAT JSONL, DELIMITER ',');

```

[↑ Back to docs](test_export_embedding_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_export_jsonl;

```

[↑ Back to docs](test_export_embedding_slt_docs.md)


## E

### `EMBEDDING`

```
statement ok
CREATE TABLE sqllogic_test_export_jsonl (name VARCHAR, age INT, embedding_column EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](test_export_embedding_slt_docs.md)

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_export_jsonl;

```

[↑ Back to docs](test_export_embedding_slt_docs.md)

### `embedding_column`

```
statement ok
CREATE TABLE sqllogic_test_export_jsonl (name VARCHAR, age INT, embedding_column EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](test_export_embedding_slt_docs.md)


## F

### `FLOAT`

```
statement ok
CREATE TABLE sqllogic_test_export_jsonl (name VARCHAR, age INT, embedding_column EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](test_export_embedding_slt_docs.md)

### `FORMAT`

```
query I
COPY sqllogic_test_export_jsonl TO '/var/infinity/test_data/tmp/test_export_embedding.jsonl' WITH (FORMAT JSONL, DELIMITER ',');

```

[↑ Back to docs](test_export_embedding_slt_docs.md)

### `FROM`

```
query III
SELECT * FROM sqllogic_test_export_jsonl;
----
```

[↑ Back to docs](test_export_embedding_slt_docs.md)


## I

### `III`

```

query III
SELECT * FROM sqllogic_test_export_jsonl;
```

[↑ Back to docs](test_export_embedding_slt_docs.md)

### `INSERT`

```
statement ok
INSERT INTO sqllogic_test_export_jsonl VALUES(3, '4433252', [1.1, 2.03, 3.04, 4.0]);

```

[↑ Back to docs](test_export_embedding_slt_docs.md)

### `INT`

```
statement ok
CREATE TABLE sqllogic_test_export_jsonl (name VARCHAR, age INT, embedding_column EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](test_export_embedding_slt_docs.md)

### `INTO`

```
statement ok
INSERT INTO sqllogic_test_export_jsonl VALUES(3, '4433252', [1.1, 2.03, 3.04, 4.0]);

```

[↑ Back to docs](test_export_embedding_slt_docs.md)

### `infinity`

```
query I
COPY sqllogic_test_export_jsonl TO '/var/infinity/test_data/tmp/test_export_embedding.jsonl' WITH (FORMAT JSONL, DELIMITER ',');

```

[↑ Back to docs](test_export_embedding_slt_docs.md)


## J

### `JSONL`

```
query I
COPY sqllogic_test_export_jsonl TO '/var/infinity/test_data/tmp/test_export_embedding.jsonl' WITH (FORMAT JSONL, DELIMITER ',');

```

[↑ Back to docs](test_export_embedding_slt_docs.md)

### `jsonl`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_export_jsonl;

```

[↑ Back to docs](test_export_embedding_slt_docs.md)


## N

### `name`

```
statement ok
CREATE TABLE sqllogic_test_export_jsonl (name VARCHAR, age INT, embedding_column EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](test_export_embedding_slt_docs.md)


## Q

### `query`

```

query III
SELECT * FROM sqllogic_test_export_jsonl;
```

[↑ Back to docs](test_export_embedding_slt_docs.md)


## S

### `SELECT`

```
query III
SELECT * FROM sqllogic_test_export_jsonl;
----
```

[↑ Back to docs](test_export_embedding_slt_docs.md)

### `sqllogic_test_export_csv`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_export_csv;

```

[↑ Back to docs](test_export_embedding_slt_docs.md)

### `sqllogic_test_export_jsonl`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_export_jsonl;

```

[↑ Back to docs](test_export_embedding_slt_docs.md)

### `statement`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_export_jsonl;
```

[↑ Back to docs](test_export_embedding_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_export_jsonl;

```

[↑ Back to docs](test_export_embedding_slt_docs.md)

### `test_data`

```
query I
COPY sqllogic_test_export_jsonl TO '/var/infinity/test_data/tmp/test_export_embedding.jsonl' WITH (FORMAT JSONL, DELIMITER ',');

```

[↑ Back to docs](test_export_embedding_slt_docs.md)

### `test_export_embedding`

```
query I
COPY sqllogic_test_export_jsonl TO '/var/infinity/test_data/tmp/test_export_embedding.jsonl' WITH (FORMAT JSONL, DELIMITER ',');

```

[↑ Back to docs](test_export_embedding_slt_docs.md)

### `tmp`

```
query I
COPY sqllogic_test_export_jsonl TO '/var/infinity/test_data/tmp/test_export_embedding.jsonl' WITH (FORMAT JSONL, DELIMITER ',');

```

[↑ Back to docs](test_export_embedding_slt_docs.md)


## V

### `VALUES`

```
statement ok
INSERT INTO sqllogic_test_export_jsonl VALUES(3, '4433252', [1.1, 2.03, 3.04, 4.0]);

```

[↑ Back to docs](test_export_embedding_slt_docs.md)

### `VARCHAR`

```
statement ok
CREATE TABLE sqllogic_test_export_jsonl (name VARCHAR, age INT, embedding_column EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](test_export_embedding_slt_docs.md)

### `var`

```
query I
COPY sqllogic_test_export_jsonl TO '/var/infinity/test_data/tmp/test_export_embedding.jsonl' WITH (FORMAT JSONL, DELIMITER ',');

```

[↑ Back to docs](test_export_embedding_slt_docs.md)


## W

### `WITH`

```
query I
COPY sqllogic_test_export_jsonl TO '/var/infinity/test_data/tmp/test_export_embedding.jsonl' WITH (FORMAT JSONL, DELIMITER ',');

```

[↑ Back to docs](test_export_embedding_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
