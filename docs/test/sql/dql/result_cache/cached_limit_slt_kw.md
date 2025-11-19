# Keywords Index: cached_limit.slt

**Source:** `test/sql/dql/result_cache/cached_limit.slt`
**Total Keywords:** 54

---


## A

### `American`

```
query I
EXPLAIN SELECT ROW_ID() FROM cached_limit_fulltext SEARCH MATCH TEXT ('body^5', 'American', 'topn=10') LIMIT 3;
----
```

[↑ Back to docs](cached_limit_slt_docs.md)


## B

### `body`

```
statement ok
CREATE TABLE cached_limit_fulltext(doctitle varchar DEFAULT '', docdate varchar DEFAULT '', body varchar DEFAULT '');

```

[↑ Back to docs](cached_limit_slt_docs.md)


## C

### `COPY`

```
statement ok
COPY cached_limit_fulltext FROM '/var/infinity/test_data/enwiki_99.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](cached_limit_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE cached_limit_fulltext(doctitle varchar DEFAULT '', docdate varchar DEFAULT '', body varchar DEFAULT '');

```

[↑ Back to docs](cached_limit_slt_docs.md)

### `CSV`

```
statement ok
COPY cached_limit_fulltext FROM '/var/infinity/test_data/enwiki_99.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](cached_limit_slt_docs.md)

### `cache`

```
statement ok
DROP TABLE IF EXISTS cached_limit_fulltext;

```

[↑ Back to docs](cached_limit_slt_docs.md)

### `cached_limit_fulltext`

```
statement ok
DROP TABLE IF EXISTS cached_limit_fulltext;

```

[↑ Back to docs](cached_limit_slt_docs.md)

### `columns`

```
    - limit: 3
    - output columns: [__score, __rowid]
   -> MATCH (2)
```

[↑ Back to docs](cached_limit_slt_docs.md)

### `csv`

```
statement ok
COPY cached_limit_fulltext FROM '/var/infinity/test_data/enwiki_99.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](cached_limit_slt_docs.md)


## D

### `DEFAULT`

```
statement ok
CREATE TABLE cached_limit_fulltext(doctitle varchar DEFAULT '', docdate varchar DEFAULT '', body varchar DEFAULT '');

```

[↑ Back to docs](cached_limit_slt_docs.md)

### `DELIMITER`

```
statement ok
COPY cached_limit_fulltext FROM '/var/infinity/test_data/enwiki_99.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](cached_limit_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS cached_limit_fulltext;

```

[↑ Back to docs](cached_limit_slt_docs.md)

### `default_db`

```
   -> MATCH (2)
      - table name: cached_limit_fulltext(default_db.cached_limit_fulltext)
      - table index: #1
```

[↑ Back to docs](cached_limit_slt_docs.md)

### `docdate`

```
statement ok
CREATE TABLE cached_limit_fulltext(doctitle varchar DEFAULT '', docdate varchar DEFAULT '', body varchar DEFAULT '');

```

[↑ Back to docs](cached_limit_slt_docs.md)

### `doctitle`

```
statement ok
CREATE TABLE cached_limit_fulltext(doctitle varchar DEFAULT '', docdate varchar DEFAULT '', body varchar DEFAULT '');

```

[↑ Back to docs](cached_limit_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS cached_limit_fulltext;

```

[↑ Back to docs](cached_limit_slt_docs.md)

### `EXPLAIN`

```
query I
EXPLAIN SELECT ROW_ID() FROM cached_limit_fulltext SEARCH MATCH TEXT ('body^5', 'American', 'topn=10') LIMIT 3;
----
```

[↑ Back to docs](cached_limit_slt_docs.md)

### `enwiki_99`

```
statement ok
COPY cached_limit_fulltext FROM '/var/infinity/test_data/enwiki_99.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](cached_limit_slt_docs.md)

### `expression`

```
  - table index: #4
  - expressions: [ROW_ID (#1)]
 -> LIMIT (3)
```

[↑ Back to docs](cached_limit_slt_docs.md)

### `expressions`

```
  - table index: #4
  - expressions: [ROW_ID (#1)]
 -> LIMIT (3)
```

[↑ Back to docs](cached_limit_slt_docs.md)


## F

### `FORMAT`

```
statement ok
COPY cached_limit_fulltext FROM '/var/infinity/test_data/enwiki_99.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](cached_limit_slt_docs.md)

### `FROM`

```
statement ok
COPY cached_limit_fulltext FROM '/var/infinity/test_data/enwiki_99.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](cached_limit_slt_docs.md)

### `FULLTEXT`

```
statement ok
CREATE INDEX ft_index ON cached_limit_fulltext(body) USING FULLTEXT;

```

[↑ Back to docs](cached_limit_slt_docs.md)

### `filter`

```
      - match expression: MATCH TEXT ('body^5', 'American', 'topn=10')
      - index filter: None
      - leftover filter: None
```

[↑ Back to docs](cached_limit_slt_docs.md)

### `ft_index`

```
statement ok
CREATE INDEX ft_index ON cached_limit_fulltext(body) USING FULLTEXT;

```

[↑ Back to docs](cached_limit_slt_docs.md)


## I

### `INDEX`

```
statement ok
CREATE INDEX ft_index ON cached_limit_fulltext(body) USING FULLTEXT;

```

[↑ Back to docs](cached_limit_slt_docs.md)

### `index`

```
statement ok
CREATE INDEX ft_index ON cached_limit_fulltext(body) USING FULLTEXT;

```

[↑ Back to docs](cached_limit_slt_docs.md)

### `infinity`

```
statement ok
COPY cached_limit_fulltext FROM '/var/infinity/test_data/enwiki_99.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](cached_limit_slt_docs.md)


## L

### `LIMIT`

```
statement ok
COPY cached_limit_fulltext FROM '/var/infinity/test_data/enwiki_99.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](cached_limit_slt_docs.md)

### `leftover`

```
      - index filter: None
      - leftover filter: None
      - output columns: [__score, __rowid]
```

[↑ Back to docs](cached_limit_slt_docs.md)

### `limit`

```
statement ok
DROP TABLE IF EXISTS cached_limit_fulltext;

```

[↑ Back to docs](cached_limit_slt_docs.md)


## M

### `MATCH`

```
query I
EXPLAIN SELECT ROW_ID() FROM cached_limit_fulltext SEARCH MATCH TEXT ('body^5', 'American', 'topn=10') LIMIT 3;
----
```

[↑ Back to docs](cached_limit_slt_docs.md)

### `match`

```
      - table index: #1
      - match expression: MATCH TEXT ('body^5', 'American', 'topn=10')
      - index filter: None
```

[↑ Back to docs](cached_limit_slt_docs.md)


## N

### `None`

```
      - match expression: MATCH TEXT ('body^5', 'American', 'topn=10')
      - index filter: None
      - leftover filter: None
```

[↑ Back to docs](cached_limit_slt_docs.md)

### `name`

```
   -> MATCH (2)
      - table name: cached_limit_fulltext(default_db.cached_limit_fulltext)
      - table index: #1
```

[↑ Back to docs](cached_limit_slt_docs.md)


## O

### `OFFSET`

```
query I
EXPLAIN SELECT ROW_ID() FROM cached_limit_fulltext SEARCH MATCH TEXT ('body^5', 'American', 'topn=10') LIMIT 3 OFFSET 3;
----
```

[↑ Back to docs](cached_limit_slt_docs.md)

### `offset`

```
    - limit: 3
    - offset: 3
    - output columns: [__score, __rowid]
```

[↑ Back to docs](cached_limit_slt_docs.md)

### `output`

```
    - limit: 3
    - output columns: [__score, __rowid]
   -> MATCH (2)
```

[↑ Back to docs](cached_limit_slt_docs.md)


## P

### `PROJECT`

```
----
 PROJECT (4)
  - table index: #4
```

[↑ Back to docs](cached_limit_slt_docs.md)


## Q

### `query`

```

query I
EXPLAIN SELECT ROW_ID() FROM cached_limit_fulltext SEARCH MATCH TEXT ('body^5', 'American', 'topn=10') LIMIT 3;
```

[↑ Back to docs](cached_limit_slt_docs.md)


## R

### `ROW_ID`

```
query I
EXPLAIN SELECT ROW_ID() FROM cached_limit_fulltext SEARCH MATCH TEXT ('body^5', 'American', 'topn=10') LIMIT 3;
----
```

[↑ Back to docs](cached_limit_slt_docs.md)

### `Read`

```
    - output columns: [__score, __rowid]
   -> Read cache (2)
      - table name: (default_db.cached_limit_fulltext)
```

[↑ Back to docs](cached_limit_slt_docs.md)


## S

### `SEARCH`

```
query I
EXPLAIN SELECT ROW_ID() FROM cached_limit_fulltext SEARCH MATCH TEXT ('body^5', 'American', 'topn=10') LIMIT 3;
----
```

[↑ Back to docs](cached_limit_slt_docs.md)

### `SELECT`

```
query I
EXPLAIN SELECT ROW_ID() FROM cached_limit_fulltext SEARCH MATCH TEXT ('body^5', 'American', 'topn=10') LIMIT 3;
----
```

[↑ Back to docs](cached_limit_slt_docs.md)

### `statement`

```
statement ok
DROP TABLE IF EXISTS cached_limit_fulltext;
```

[↑ Back to docs](cached_limit_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS cached_limit_fulltext;

```

[↑ Back to docs](cached_limit_slt_docs.md)

### `TEXT`

```
statement ok
CREATE INDEX ft_index ON cached_limit_fulltext(body) USING FULLTEXT;

```

[↑ Back to docs](cached_limit_slt_docs.md)

### `table`

```
 PROJECT (4)
  - table index: #4
  - expressions: [ROW_ID (#1)]
```

[↑ Back to docs](cached_limit_slt_docs.md)

### `test_data`

```
statement ok
COPY cached_limit_fulltext FROM '/var/infinity/test_data/enwiki_99.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](cached_limit_slt_docs.md)

### `topn`

```
query I
EXPLAIN SELECT ROW_ID() FROM cached_limit_fulltext SEARCH MATCH TEXT ('body^5', 'American', 'topn=10') LIMIT 3;
----
```

[↑ Back to docs](cached_limit_slt_docs.md)


## U

### `USING`

```
statement ok
CREATE INDEX ft_index ON cached_limit_fulltext(body) USING FULLTEXT;

```

[↑ Back to docs](cached_limit_slt_docs.md)


## V

### `var`

```
statement ok
CREATE TABLE cached_limit_fulltext(doctitle varchar DEFAULT '', docdate varchar DEFAULT '', body varchar DEFAULT '');

```

[↑ Back to docs](cached_limit_slt_docs.md)

### `varchar`

```
statement ok
CREATE TABLE cached_limit_fulltext(doctitle varchar DEFAULT '', docdate varchar DEFAULT '', body varchar DEFAULT '');

```

[↑ Back to docs](cached_limit_slt_docs.md)


## W

### `WITH`

```
statement ok
COPY cached_limit_fulltext FROM '/var/infinity/test_data/enwiki_99.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](cached_limit_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
