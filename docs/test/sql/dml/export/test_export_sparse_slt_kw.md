# Keywords Index: test_export_sparse.slt

**Source:** `test/sql/dml/export/test_export_sparse.slt`
**Total Keywords:** 30

---


## C

### `COPY`

```
statement ok
COPY sqllogic_test_export_jsonl TO '/var/infinity/test_data/tmp/test_export_sparse.jsonl' WITH (FORMAT JSONL);

```

[↑ Back to docs](test_export_sparse_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE sqllogic_test_export_jsonl (c1 INT, c2 SPARSE(FLOAT, 30000) WITH (SORTED));

```

[↑ Back to docs](test_export_sparse_slt_docs.md)

### `CSV`

```
statement ok
COPY sqllogic_test_export_csv TO '/var/infinity/test_data/tmp/test_export_sparse.csv' WITH (FORMAT CSV);

```

[↑ Back to docs](test_export_sparse_slt_docs.md)

### `csv`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_export_csv;

```

[↑ Back to docs](test_export_sparse_slt_docs.md)


## D

### `DROP`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_export_jsonl;

```

[↑ Back to docs](test_export_sparse_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_export_jsonl;

```

[↑ Back to docs](test_export_sparse_slt_docs.md)


## F

### `FLOAT`

```
statement ok
CREATE TABLE sqllogic_test_export_jsonl (c1 INT, c2 SPARSE(FLOAT, 30000) WITH (SORTED));

```

[↑ Back to docs](test_export_sparse_slt_docs.md)

### `FORMAT`

```
statement ok
COPY sqllogic_test_export_jsonl TO '/var/infinity/test_data/tmp/test_export_sparse.jsonl' WITH (FORMAT JSONL);

```

[↑ Back to docs](test_export_sparse_slt_docs.md)

### `FROM`

```
query I
SELECT * FROM sqllogic_test_export_jsonl;
----
```

[↑ Back to docs](test_export_sparse_slt_docs.md)


## I

### `III`

```

query III
SELECT * FROM sqllogic_test_export_jsonl;
```

[↑ Back to docs](test_export_sparse_slt_docs.md)

### `INSERT`

```
statement ok
INSERT INTO sqllogic_test_export_jsonl VALUES (1, [10000:1.0,20000:2.0]), (3, [3000:3.0]);

```

[↑ Back to docs](test_export_sparse_slt_docs.md)

### `INT`

```
statement ok
CREATE TABLE sqllogic_test_export_jsonl (c1 INT, c2 SPARSE(FLOAT, 30000) WITH (SORTED));

```

[↑ Back to docs](test_export_sparse_slt_docs.md)

### `INTO`

```
statement ok
INSERT INTO sqllogic_test_export_jsonl VALUES (1, [10000:1.0,20000:2.0]), (3, [3000:3.0]);

```

[↑ Back to docs](test_export_sparse_slt_docs.md)

### `infinity`

```
statement ok
COPY sqllogic_test_export_jsonl TO '/var/infinity/test_data/tmp/test_export_sparse.jsonl' WITH (FORMAT JSONL);

```

[↑ Back to docs](test_export_sparse_slt_docs.md)


## J

### `JSONL`

```
statement ok
COPY sqllogic_test_export_jsonl TO '/var/infinity/test_data/tmp/test_export_sparse.jsonl' WITH (FORMAT JSONL);

```

[↑ Back to docs](test_export_sparse_slt_docs.md)

### `jsonl`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_export_jsonl;

```

[↑ Back to docs](test_export_sparse_slt_docs.md)


## Q

### `query`

```

query I
SELECT * FROM sqllogic_test_export_jsonl;
```

[↑ Back to docs](test_export_sparse_slt_docs.md)


## S

### `SELECT`

```
query I
SELECT * FROM sqllogic_test_export_jsonl;
----
```

[↑ Back to docs](test_export_sparse_slt_docs.md)

### `SORTED`

```
statement ok
CREATE TABLE sqllogic_test_export_jsonl (c1 INT, c2 SPARSE(FLOAT, 30000) WITH (SORTED));

```

[↑ Back to docs](test_export_sparse_slt_docs.md)

### `SPARSE`

```
statement ok
CREATE TABLE sqllogic_test_export_jsonl (c1 INT, c2 SPARSE(FLOAT, 30000) WITH (SORTED));

```

[↑ Back to docs](test_export_sparse_slt_docs.md)

### `sqllogic_test_export_csv`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_export_csv;

```

[↑ Back to docs](test_export_sparse_slt_docs.md)

### `sqllogic_test_export_jsonl`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_export_jsonl;

```

[↑ Back to docs](test_export_sparse_slt_docs.md)

### `statement`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_export_jsonl;
```

[↑ Back to docs](test_export_sparse_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_export_jsonl;

```

[↑ Back to docs](test_export_sparse_slt_docs.md)

### `test_data`

```
statement ok
COPY sqllogic_test_export_jsonl TO '/var/infinity/test_data/tmp/test_export_sparse.jsonl' WITH (FORMAT JSONL);

```

[↑ Back to docs](test_export_sparse_slt_docs.md)

### `test_export_sparse`

```
statement ok
COPY sqllogic_test_export_jsonl TO '/var/infinity/test_data/tmp/test_export_sparse.jsonl' WITH (FORMAT JSONL);

```

[↑ Back to docs](test_export_sparse_slt_docs.md)

### `tmp`

```
statement ok
COPY sqllogic_test_export_jsonl TO '/var/infinity/test_data/tmp/test_export_sparse.jsonl' WITH (FORMAT JSONL);

```

[↑ Back to docs](test_export_sparse_slt_docs.md)


## V

### `VALUES`

```
statement ok
INSERT INTO sqllogic_test_export_jsonl VALUES (1, [10000:1.0,20000:2.0]), (3, [3000:3.0]);

```

[↑ Back to docs](test_export_sparse_slt_docs.md)

### `var`

```
statement ok
COPY sqllogic_test_export_jsonl TO '/var/infinity/test_data/tmp/test_export_sparse.jsonl' WITH (FORMAT JSONL);

```

[↑ Back to docs](test_export_sparse_slt_docs.md)


## W

### `WITH`

```
statement ok
CREATE TABLE sqllogic_test_export_jsonl (c1 INT, c2 SPARSE(FLOAT, 30000) WITH (SORTED));

```

[↑ Back to docs](test_export_sparse_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
