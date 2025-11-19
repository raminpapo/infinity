# Keywords Index: test_export_deleted.slt

**Source:** `test/sql/dml/export/test_export_deleted.slt`
**Total Keywords:** 51

---


## A

### `age`

```
statement ok
CREATE TABLE sqllogic_test_export_deleted_jsonl (name VARCHAR, age INT, embedding_column EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](test_export_deleted_slt_docs.md)


## B

### `BIGINT`

```
statement ok
CREATE TABLE sqllogic_test_export_deleted_parquet (col1 Boolean, col2 TINYINT, col3 BIGINT, col4 FLOAT);

```

[↑ Back to docs](test_export_deleted_slt_docs.md)

### `Boolean`

```
statement ok
CREATE TABLE sqllogic_test_export_deleted_parquet (col1 Boolean, col2 TINYINT, col3 BIGINT, col4 FLOAT);

```

[↑ Back to docs](test_export_deleted_slt_docs.md)


## C

### `COPY`

```
statement ok
COPY sqllogic_test_export_deleted_jsonl TO '/var/infinity/test_data/tmp/test_export_deleted.jsonl' WITH (FORMAT JSONL, DELIMITER ',');

```

[↑ Back to docs](test_export_deleted_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE sqllogic_test_export_deleted_jsonl (name VARCHAR, age INT, embedding_column EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](test_export_deleted_slt_docs.md)

### `CSV`

```
statement ok
COPY sqllogic_test_export_deleted_csv TO '/var/infinity/test_data/tmp/test_export_deleted.csv' WITH (FORMAT CSV, DELIMITER ',');

```

[↑ Back to docs](test_export_deleted_slt_docs.md)

### `col1`

```
statement ok
CREATE TABLE sqllogic_test_export_deleted_parquet (col1 Boolean, col2 TINYINT, col3 BIGINT, col4 FLOAT);

```

[↑ Back to docs](test_export_deleted_slt_docs.md)

### `col2`

```
statement ok
CREATE TABLE sqllogic_test_export_deleted_parquet (col1 Boolean, col2 TINYINT, col3 BIGINT, col4 FLOAT);

```

[↑ Back to docs](test_export_deleted_slt_docs.md)

### `col3`

```
statement ok
CREATE TABLE sqllogic_test_export_deleted_parquet (col1 Boolean, col2 TINYINT, col3 BIGINT, col4 FLOAT);

```

[↑ Back to docs](test_export_deleted_slt_docs.md)

### `col4`

```
statement ok
CREATE TABLE sqllogic_test_export_deleted_parquet (col1 Boolean, col2 TINYINT, col3 BIGINT, col4 FLOAT);

```

[↑ Back to docs](test_export_deleted_slt_docs.md)

### `csv`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_export_deleted_csv;

```

[↑ Back to docs](test_export_deleted_slt_docs.md)


## D

### `DELETE`

```
statement ok
DELETE FROM sqllogic_test_export_deleted_jsonl WHERE name='3';

```

[↑ Back to docs](test_export_deleted_slt_docs.md)

### `DELIMITER`

```
statement ok
COPY sqllogic_test_export_deleted_jsonl TO '/var/infinity/test_data/tmp/test_export_deleted.jsonl' WITH (FORMAT JSONL, DELIMITER ',');

```

[↑ Back to docs](test_export_deleted_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_export_deleted_jsonl;

```

[↑ Back to docs](test_export_deleted_slt_docs.md)


## E

### `EMBEDDING`

```
statement ok
CREATE TABLE sqllogic_test_export_deleted_jsonl (name VARCHAR, age INT, embedding_column EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](test_export_deleted_slt_docs.md)

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_export_deleted_jsonl;

```

[↑ Back to docs](test_export_deleted_slt_docs.md)

### `embedding_column`

```
statement ok
CREATE TABLE sqllogic_test_export_deleted_jsonl (name VARCHAR, age INT, embedding_column EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](test_export_deleted_slt_docs.md)


## F

### `FLOAT`

```
statement ok
CREATE TABLE sqllogic_test_export_deleted_jsonl (name VARCHAR, age INT, embedding_column EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](test_export_deleted_slt_docs.md)

### `FORMAT`

```
statement ok
COPY sqllogic_test_export_deleted_jsonl TO '/var/infinity/test_data/tmp/test_export_deleted.jsonl' WITH (FORMAT JSONL, DELIMITER ',');

```

[↑ Back to docs](test_export_deleted_slt_docs.md)

### `FROM`

```
statement ok
DELETE FROM sqllogic_test_export_deleted_jsonl WHERE name='3';

```

[↑ Back to docs](test_export_deleted_slt_docs.md)

### `false`

```
statement ok
INSERT INTO sqllogic_test_export_deleted_parquet VALUES(false, 1, 1, 1.000000);

```

[↑ Back to docs](test_export_deleted_slt_docs.md)

### `from`

```
query I
select * from sqllogic_test_export_deleted_jsonl;
----
```

[↑ Back to docs](test_export_deleted_slt_docs.md)


## I

### `INSERT`

```
statement ok
INSERT INTO sqllogic_test_export_deleted_jsonl VALUES(3, '4433252', [1.1, 2.03, 3.04, 4.0]);

```

[↑ Back to docs](test_export_deleted_slt_docs.md)

### `INT`

```
statement ok
CREATE TABLE sqllogic_test_export_deleted_jsonl (name VARCHAR, age INT, embedding_column EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](test_export_deleted_slt_docs.md)

### `INTO`

```
statement ok
INSERT INTO sqllogic_test_export_deleted_jsonl VALUES(3, '4433252', [1.1, 2.03, 3.04, 4.0]);

```

[↑ Back to docs](test_export_deleted_slt_docs.md)

### `infinity`

```
statement ok
COPY sqllogic_test_export_deleted_jsonl TO '/var/infinity/test_data/tmp/test_export_deleted.jsonl' WITH (FORMAT JSONL, DELIMITER ',');

```

[↑ Back to docs](test_export_deleted_slt_docs.md)


## J

### `JSONL`

```
statement ok
COPY sqllogic_test_export_deleted_jsonl TO '/var/infinity/test_data/tmp/test_export_deleted.jsonl' WITH (FORMAT JSONL, DELIMITER ',');

```

[↑ Back to docs](test_export_deleted_slt_docs.md)

### `jsonl`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_export_deleted_jsonl;

```

[↑ Back to docs](test_export_deleted_slt_docs.md)


## N

### `name`

```
statement ok
CREATE TABLE sqllogic_test_export_deleted_jsonl (name VARCHAR, age INT, embedding_column EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](test_export_deleted_slt_docs.md)


## P

### `PARQUET`

```
statement ok
COPY sqllogic_test_export_deleted_parquet TO '/var/infinity/test_data/tmp/test_export_deleted.parquet' WITH (FORMAT PARQUET);

```

[↑ Back to docs](test_export_deleted_slt_docs.md)

### `parquet`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_export_deleted_parquet;

```

[↑ Back to docs](test_export_deleted_slt_docs.md)


## Q

### `query`

```

query I
select * from sqllogic_test_export_deleted_jsonl;
```

[↑ Back to docs](test_export_deleted_slt_docs.md)


## S

### `select`

```
query I
select * from sqllogic_test_export_deleted_jsonl;
----
```

[↑ Back to docs](test_export_deleted_slt_docs.md)

### `sqllogic_test_export_deleted_csv`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_export_deleted_csv;

```

[↑ Back to docs](test_export_deleted_slt_docs.md)

### `sqllogic_test_export_deleted_jsonl`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_export_deleted_jsonl;

```

[↑ Back to docs](test_export_deleted_slt_docs.md)

### `sqllogic_test_export_deleted_parquet`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_export_deleted_parquet;

```

[↑ Back to docs](test_export_deleted_slt_docs.md)

### `statement`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_export_deleted_jsonl;
```

[↑ Back to docs](test_export_deleted_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_export_deleted_jsonl;

```

[↑ Back to docs](test_export_deleted_slt_docs.md)

### `TINYINT`

```
statement ok
CREATE TABLE sqllogic_test_export_deleted_parquet (col1 Boolean, col2 TINYINT, col3 BIGINT, col4 FLOAT);

```

[↑ Back to docs](test_export_deleted_slt_docs.md)

### `test_data`

```
statement ok
COPY sqllogic_test_export_deleted_jsonl TO '/var/infinity/test_data/tmp/test_export_deleted.jsonl' WITH (FORMAT JSONL, DELIMITER ',');

```

[↑ Back to docs](test_export_deleted_slt_docs.md)

### `test_export_deleted`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_export_deleted_jsonl;

```

[↑ Back to docs](test_export_deleted_slt_docs.md)

### `test_import_deleted_csv`

```
statement ok
DROP TABLE IF EXISTS test_import_deleted_csv;

```

[↑ Back to docs](test_export_deleted_slt_docs.md)

### `test_import_deleted_jsonl`

```
statement ok
DROP TABLE IF EXISTS test_import_deleted_jsonl;

```

[↑ Back to docs](test_export_deleted_slt_docs.md)

### `test_import_deleted_parquet`

```
statement ok
DROP TABLE IF EXISTS test_import_deleted_parquet;

```

[↑ Back to docs](test_export_deleted_slt_docs.md)

### `tmp`

```
statement ok
COPY sqllogic_test_export_deleted_jsonl TO '/var/infinity/test_data/tmp/test_export_deleted.jsonl' WITH (FORMAT JSONL, DELIMITER ',');

```

[↑ Back to docs](test_export_deleted_slt_docs.md)

### `true`

```
statement ok
INSERT INTO sqllogic_test_export_deleted_parquet VALUES(true, 0, 0, 0.000000);

```

[↑ Back to docs](test_export_deleted_slt_docs.md)


## V

### `VALUES`

```
statement ok
INSERT INTO sqllogic_test_export_deleted_jsonl VALUES(3, '4433252', [1.1, 2.03, 3.04, 4.0]);

```

[↑ Back to docs](test_export_deleted_slt_docs.md)

### `VARCHAR`

```
statement ok
CREATE TABLE sqllogic_test_export_deleted_jsonl (name VARCHAR, age INT, embedding_column EMBEDDING(FLOAT, 4));

```

[↑ Back to docs](test_export_deleted_slt_docs.md)

### `var`

```
statement ok
COPY sqllogic_test_export_deleted_jsonl TO '/var/infinity/test_data/tmp/test_export_deleted.jsonl' WITH (FORMAT JSONL, DELIMITER ',');

```

[↑ Back to docs](test_export_deleted_slt_docs.md)


## W

### `WHERE`

```
statement ok
DELETE FROM sqllogic_test_export_deleted_jsonl WHERE name='3';

```

[↑ Back to docs](test_export_deleted_slt_docs.md)

### `WITH`

```
statement ok
COPY sqllogic_test_export_deleted_jsonl TO '/var/infinity/test_data/tmp/test_export_deleted.jsonl' WITH (FORMAT JSONL, DELIMITER ',');

```

[↑ Back to docs](test_export_deleted_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
