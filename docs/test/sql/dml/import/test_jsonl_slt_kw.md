# Keywords Index: test_jsonl.slt

**Source:** `test/sql/dml/import/test_jsonl.slt`
**Total Keywords:** 39

---


## A

### `Amy`

```
Peter 45 [1,2,3,4,5]
Amy 25 [1,2,3,4,5]
Hannah 28 [1,2,3,4,5]
```

[↑ Back to docs](test_jsonl_slt_docs.md)

### `age`

```
statement ok
CREATE TABLE test_jsonl (name VARCHAR, age INT, embedding_column EMBEDDING(INT, 5));

```

[↑ Back to docs](test_jsonl_slt_docs.md)


## B

### `Ben`

```
Vicky 22 [1,2,3,4,5]
Ben 33 [1,2,3,4,5]
William 28 [1,2,3,4,5]
```

[↑ Back to docs](test_jsonl_slt_docs.md)

### `Betty`

```
Sandy 23 [1,2,3,4,5]
Betty 20 [1,2,3,4,5]
Richard 38 [1,2,3,4,5]
```

[↑ Back to docs](test_jsonl_slt_docs.md)


## C

### `COPY`

```
query I
COPY test_jsonl FROM '/var/infinity/test_data/test_jsonl.jsonl' WITH (FORMAT JSONL);
----
```

[↑ Back to docs](test_jsonl_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE test_jsonl (name VARCHAR, age INT, embedding_column EMBEDDING(INT, 5));

```

[↑ Back to docs](test_jsonl_slt_docs.md)

### `Chuck`

```
William 28 [1,2,3,4,5]
Chuck 29 [1,2,3,4,5]
Viola 35 [1,2,3,4,5]
```

[↑ Back to docs](test_jsonl_slt_docs.md)

### `count`

```
query III
SELECT count(*) FROM test_jsonl;
----
```

[↑ Back to docs](test_jsonl_slt_docs.md)


## D

### `DROP`

```
statement ok
DROP TABLE IF EXISTS test_jsonl;

```

[↑ Back to docs](test_jsonl_slt_docs.md)


## E

### `EMBEDDING`

```
statement ok
CREATE TABLE test_jsonl (name VARCHAR, age INT, embedding_column EMBEDDING(INT, 5));

```

[↑ Back to docs](test_jsonl_slt_docs.md)

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS test_jsonl;

```

[↑ Back to docs](test_jsonl_slt_docs.md)

### `embedding_column`

```
statement ok
CREATE TABLE test_jsonl (name VARCHAR, age INT, embedding_column EMBEDDING(INT, 5));

```

[↑ Back to docs](test_jsonl_slt_docs.md)


## F

### `FORMAT`

```
query I
COPY test_jsonl FROM '/var/infinity/test_data/test_jsonl.jsonl' WITH (FORMAT JSONL);
----
```

[↑ Back to docs](test_jsonl_slt_docs.md)

### `FROM`

```
query I
COPY test_jsonl FROM '/var/infinity/test_data/test_jsonl.jsonl' WITH (FORMAT JSONL);
----
```

[↑ Back to docs](test_jsonl_slt_docs.md)


## H

### `Hannah`

```
Amy 25 [1,2,3,4,5]
Hannah 28 [1,2,3,4,5]
Michael 32 [1,2,3,4,5]
```

[↑ Back to docs](test_jsonl_slt_docs.md)


## I

### `III`

```

query III
SELECT * FROM test_jsonl;
```

[↑ Back to docs](test_jsonl_slt_docs.md)

### `INT`

```
statement ok
CREATE TABLE test_jsonl (name VARCHAR, age INT, embedding_column EMBEDDING(INT, 5));

```

[↑ Back to docs](test_jsonl_slt_docs.md)

### `infinity`

```
query I
COPY test_jsonl FROM '/var/infinity/test_data/test_jsonl.jsonl' WITH (FORMAT JSONL);
----
```

[↑ Back to docs](test_jsonl_slt_docs.md)


## J

### `JSONL`

```
query I
COPY test_jsonl FROM '/var/infinity/test_data/test_jsonl.jsonl' WITH (FORMAT JSONL);
----
```

[↑ Back to docs](test_jsonl_slt_docs.md)

### `John`

```
----
John 30 [1,2,3,4,5]
Peter 45 [1,2,3,4,5]
```

[↑ Back to docs](test_jsonl_slt_docs.md)

### `jsonl`

```
statement ok
DROP TABLE IF EXISTS test_jsonl;

```

[↑ Back to docs](test_jsonl_slt_docs.md)


## M

### `Michael`

```
Hannah 28 [1,2,3,4,5]
Michael 32 [1,2,3,4,5]
Sandy 23 [1,2,3,4,5]
```

[↑ Back to docs](test_jsonl_slt_docs.md)


## N

### `name`

```
statement ok
CREATE TABLE test_jsonl (name VARCHAR, age INT, embedding_column EMBEDDING(INT, 5));

```

[↑ Back to docs](test_jsonl_slt_docs.md)


## P

### `Peter`

```
John 30 [1,2,3,4,5]
Peter 45 [1,2,3,4,5]
Amy 25 [1,2,3,4,5]
```

[↑ Back to docs](test_jsonl_slt_docs.md)


## Q

### `query`

```

query I
COPY test_jsonl FROM '/var/infinity/test_data/test_jsonl.jsonl' WITH (FORMAT JSONL);
```

[↑ Back to docs](test_jsonl_slt_docs.md)


## R

### `Richard`

```
Betty 20 [1,2,3,4,5]
Richard 38 [1,2,3,4,5]
Susan 27 [1,2,3,4,5]
```

[↑ Back to docs](test_jsonl_slt_docs.md)


## S

### `SELECT`

```
query III
SELECT * FROM test_jsonl;
----
```

[↑ Back to docs](test_jsonl_slt_docs.md)

### `Sandy`

```
Michael 32 [1,2,3,4,5]
Sandy 23 [1,2,3,4,5]
Betty 20 [1,2,3,4,5]
```

[↑ Back to docs](test_jsonl_slt_docs.md)

### `Susan`

```
Richard 38 [1,2,3,4,5]
Susan 27 [1,2,3,4,5]
Vicky 22 [1,2,3,4,5]
```

[↑ Back to docs](test_jsonl_slt_docs.md)

### `statement`

```
statement ok
DROP TABLE IF EXISTS test_jsonl;
```

[↑ Back to docs](test_jsonl_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS test_jsonl;

```

[↑ Back to docs](test_jsonl_slt_docs.md)

### `test_data`

```
query I
COPY test_jsonl FROM '/var/infinity/test_data/test_jsonl.jsonl' WITH (FORMAT JSONL);
----
```

[↑ Back to docs](test_jsonl_slt_docs.md)

### `test_jsonl`

```
statement ok
DROP TABLE IF EXISTS test_jsonl;

```

[↑ Back to docs](test_jsonl_slt_docs.md)


## V

### `VARCHAR`

```
statement ok
CREATE TABLE test_jsonl (name VARCHAR, age INT, embedding_column EMBEDDING(INT, 5));

```

[↑ Back to docs](test_jsonl_slt_docs.md)

### `Vicky`

```
Susan 27 [1,2,3,4,5]
Vicky 22 [1,2,3,4,5]
Ben 33 [1,2,3,4,5]
```

[↑ Back to docs](test_jsonl_slt_docs.md)

### `Viola`

```
Chuck 29 [1,2,3,4,5]
Viola 35 [1,2,3,4,5]

```

[↑ Back to docs](test_jsonl_slt_docs.md)

### `var`

```
query I
COPY test_jsonl FROM '/var/infinity/test_data/test_jsonl.jsonl' WITH (FORMAT JSONL);
----
```

[↑ Back to docs](test_jsonl_slt_docs.md)


## W

### `WITH`

```
query I
COPY test_jsonl FROM '/var/infinity/test_data/test_jsonl.jsonl' WITH (FORMAT JSONL);
----
```

[↑ Back to docs](test_jsonl_slt_docs.md)

### `William`

```
Ben 33 [1,2,3,4,5]
William 28 [1,2,3,4,5]
Chuck 29 [1,2,3,4,5]
```

[↑ Back to docs](test_jsonl_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
