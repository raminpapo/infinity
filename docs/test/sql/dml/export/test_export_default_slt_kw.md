# Keywords Index: test_export_default.slt

**Source:** `test/sql/dml/export/test_export_default.slt`
**Total Keywords:** 52

---


## A

### `abcdef`

```
query I
INSERT INTO products VALUES (3, 4, 'abcdef'), (5, 6, 'abcdefghijklmnopqrstuvwxyz');
----
```

[↑ Back to docs](test_export_default_slt_docs.md)

### `abcdefghijklmnopqrstuvwxyz`

```
query I
INSERT INTO products VALUES (3, 4, 'abcdef'), (5, 6, 'abcdefghijklmnopqrstuvwxyz');
----
```

[↑ Back to docs](test_export_default_slt_docs.md)


## C

### `COPY`

```
query I
COPY products TO '/var/infinity/test_data/tmp/test_export_default_full.jsonl' WITH (FORMAT JSONL, DELIMITER ',');

```

[↑ Back to docs](test_export_default_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE products (product_no integer, price integer, description varchar);

```

[↑ Back to docs](test_export_default_slt_docs.md)

### `CSV`

```
query I
COPY products TO '/var/infinity/test_data/tmp/test_export_default_full.csv' WITH (FORMAT CSV, DELIMITER ',');

```

[↑ Back to docs](test_export_default_slt_docs.md)

### `count`

```
query II
SELECT count(*) FROM products;
----
```

[↑ Back to docs](test_export_default_slt_docs.md)

### `csv`

```
query I
COPY products TO '/var/infinity/test_data/tmp/test_export_default_full.csv' WITH (FORMAT CSV, DELIMITER ',');

```

[↑ Back to docs](test_export_default_slt_docs.md)


## D

### `DELIMITER`

```
query I
COPY products TO '/var/infinity/test_data/tmp/test_export_default_full.jsonl' WITH (FORMAT JSONL, DELIMITER ',');

```

[↑ Back to docs](test_export_default_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS products;

```

[↑ Back to docs](test_export_default_slt_docs.md)

### `data`

```

# insert data
query I
```

[↑ Back to docs](test_export_default_slt_docs.md)

### `default`

```
# name: test/sql/dml/export/test_export_default.slt
# description: Test export default
```

[↑ Back to docs](test_export_default_slt_docs.md)

### `description`

```
# name: test/sql/dml/export/test_export_default.slt
# description: Test export default
# group: [dml, export]
```

[↑ Back to docs](test_export_default_slt_docs.md)

### `dml`

```
# name: test/sql/dml/export/test_export_default.slt
# description: Test export default
```

[↑ Back to docs](test_export_default_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS products;

```

[↑ Back to docs](test_export_default_slt_docs.md)

### `export`

```
# name: test/sql/dml/export/test_export_default.slt
# description: Test export default
```

[↑ Back to docs](test_export_default_slt_docs.md)


## F

### `FORMAT`

```
query I
COPY products TO '/var/infinity/test_data/tmp/test_export_default_full.jsonl' WITH (FORMAT JSONL, DELIMITER ',');

```

[↑ Back to docs](test_export_default_slt_docs.md)

### `FROM`

```
query II rowsort
SELECT * FROM products;
----
```

[↑ Back to docs](test_export_default_slt_docs.md)


## G

### `group`

```
# description: Test export default
# group: [dml, export]

```

[↑ Back to docs](test_export_default_slt_docs.md)


## I

### `III`

```

query III
SELECT * FROM products_jsonl;
```

[↑ Back to docs](test_export_default_slt_docs.md)

### `INSERT`

```
query I
INSERT INTO products VALUES (1, 2, 'a');
----
```

[↑ Back to docs](test_export_default_slt_docs.md)

### `INTO`

```
query I
INSERT INTO products VALUES (1, 2, 'a');
----
```

[↑ Back to docs](test_export_default_slt_docs.md)

### `infinity`

```
query I
COPY products TO '/var/infinity/test_data/tmp/test_export_default_full.jsonl' WITH (FORMAT JSONL, DELIMITER ',');

```

[↑ Back to docs](test_export_default_slt_docs.md)

### `insert`

```

# insert data
query I
```

[↑ Back to docs](test_export_default_slt_docs.md)

### `integer`

```
statement ok
CREATE TABLE products (product_no integer, price integer, description varchar);

```

[↑ Back to docs](test_export_default_slt_docs.md)


## J

### `JSONL`

```
query I
COPY products TO '/var/infinity/test_data/tmp/test_export_default_full.jsonl' WITH (FORMAT JSONL, DELIMITER ',');

```

[↑ Back to docs](test_export_default_slt_docs.md)

### `jsonl`

```
query I
COPY products TO '/var/infinity/test_data/tmp/test_export_default_full.jsonl' WITH (FORMAT JSONL, DELIMITER ',');

```

[↑ Back to docs](test_export_default_slt_docs.md)


## L

### `LIMIT`

```
query I
COPY products TO '/var/infinity/test_data/tmp/test_export_default_full.jsonl' WITH (FORMAT JSONL, DELIMITER ',');

```

[↑ Back to docs](test_export_default_slt_docs.md)


## N

### `name`

```
# name: test/sql/dml/export/test_export_default.slt
# description: Test export default
```

[↑ Back to docs](test_export_default_slt_docs.md)


## O

### `OFFSET`

```
query I
COPY products TO '/var/infinity/test_data/tmp/test_export_default_part.jsonl' WITH (FORMAT JSONL, DELIMITER ',', OFFSET 1, LIMIT 1);

```

[↑ Back to docs](test_export_default_slt_docs.md)


## P

### `price`

```
statement ok
CREATE TABLE products (product_no integer, price integer, description varchar);

```

[↑ Back to docs](test_export_default_slt_docs.md)

### `product_no`

```
statement ok
CREATE TABLE products (product_no integer, price integer, description varchar);

```

[↑ Back to docs](test_export_default_slt_docs.md)

### `products`

```
statement ok
DROP TABLE IF EXISTS products;

```

[↑ Back to docs](test_export_default_slt_docs.md)

### `products_csv`

```
statement ok
DROP TABLE IF EXISTS products_csv;

```

[↑ Back to docs](test_export_default_slt_docs.md)

### `products_jsonl`

```
statement ok
DROP TABLE IF EXISTS products_jsonl;

```

[↑ Back to docs](test_export_default_slt_docs.md)


## Q

### `query`

```
# insert data
query I
INSERT INTO products VALUES (1, 2, 'a');
```

[↑ Back to docs](test_export_default_slt_docs.md)


## R

### `rowsort`

```

query II rowsort
SELECT * FROM products;
```

[↑ Back to docs](test_export_default_slt_docs.md)


## S

### `SELECT`

```
query II rowsort
SELECT * FROM products;
----
```

[↑ Back to docs](test_export_default_slt_docs.md)

### `slt`

```
# name: test/sql/dml/export/test_export_default.slt
# description: Test export default
```

[↑ Back to docs](test_export_default_slt_docs.md)

### `sql`

```
# name: test/sql/dml/export/test_export_default.slt
# description: Test export default
```

[↑ Back to docs](test_export_default_slt_docs.md)

### `statement`

```

statement ok
DROP TABLE IF EXISTS products;
```

[↑ Back to docs](test_export_default_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS products;

```

[↑ Back to docs](test_export_default_slt_docs.md)

### `Test`

```
# name: test/sql/dml/export/test_export_default.slt
# description: Test export default
# group: [dml, export]
```

[↑ Back to docs](test_export_default_slt_docs.md)

### `test`

```
# name: test/sql/dml/export/test_export_default.slt
# description: Test export default
```

[↑ Back to docs](test_export_default_slt_docs.md)

### `test_data`

```
query I
COPY products TO '/var/infinity/test_data/tmp/test_export_default_full.jsonl' WITH (FORMAT JSONL, DELIMITER ',');

```

[↑ Back to docs](test_export_default_slt_docs.md)

### `test_export_default`

```
# name: test/sql/dml/export/test_export_default.slt
# description: Test export default
```

[↑ Back to docs](test_export_default_slt_docs.md)

### `test_export_default_full`

```
query I
COPY products TO '/var/infinity/test_data/tmp/test_export_default_full.jsonl' WITH (FORMAT JSONL, DELIMITER ',');

```

[↑ Back to docs](test_export_default_slt_docs.md)

### `test_export_default_part`

```
query I
COPY products TO '/var/infinity/test_data/tmp/test_export_default_part.jsonl' WITH (FORMAT JSONL, DELIMITER ',', OFFSET 1, LIMIT 1);

```

[↑ Back to docs](test_export_default_slt_docs.md)

### `tmp`

```
query I
COPY products TO '/var/infinity/test_data/tmp/test_export_default_full.jsonl' WITH (FORMAT JSONL, DELIMITER ',');

```

[↑ Back to docs](test_export_default_slt_docs.md)


## V

### `VALUES`

```
query I
INSERT INTO products VALUES (1, 2, 'a');
----
```

[↑ Back to docs](test_export_default_slt_docs.md)

### `var`

```
statement ok
CREATE TABLE products (product_no integer, price integer, description varchar);

```

[↑ Back to docs](test_export_default_slt_docs.md)

### `varchar`

```
statement ok
CREATE TABLE products (product_no integer, price integer, description varchar);

```

[↑ Back to docs](test_export_default_slt_docs.md)


## W

### `WITH`

```
query I
COPY products TO '/var/infinity/test_data/tmp/test_export_default_full.jsonl' WITH (FORMAT JSONL, DELIMITER ',');

```

[↑ Back to docs](test_export_default_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
