# Keywords Index: cached_fulltext.slt

**Source:** `test/sql/dql/result_cache/cached_fulltext.slt`
**Total Keywords:** 89

---


## A

### `APR`

```
----
Anarchism 30-APR-2012 03:25:17.000 0 22.299635

```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `Anarchism`

```
----
Anarchism 30-APR-2012 03:25:17.000 0 22.299635

```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `advocates`

```
statement ok
INSERT INTO cached_fulltext VALUES('Anarchism', '30-APR-2012 03:25:17.000', 'Anarchism is a political philosophy that advocates self-gove...
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `although`

```
statement ok
INSERT INTO cached_fulltext VALUES('Anarchism', '30-APR-2012 03:25:17.000', 'Anarchism is a political philosophy that advocates self-gove...
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `and`

```
statement ok
INSERT INTO cached_fulltext VALUES('Anarchism', '30-APR-2012 03:25:17.000', 'Anarchism is a political philosophy that advocates self-gove...
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `are`

```
statement ok
INSERT INTO cached_fulltext VALUES('Anarchism', '30-APR-2012 03:25:17.000', 'Anarchism is a political philosophy that advocates self-gove...
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `associations`

```
statement ok
INSERT INTO cached_fulltext VALUES('Anarchism', '30-APR-2012 03:25:17.000', 'Anarchism is a political philosophy that advocates self-gove...
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `authors`

```
statement ok
INSERT INTO cached_fulltext VALUES('Anarchism', '30-APR-2012 03:25:17.000', 'Anarchism is a political philosophy that advocates self-gove...
```

[↑ Back to docs](cached_fulltext_slt_docs.md)


## B

### `based`

```
statement ok
INSERT INTO cached_fulltext VALUES('Anarchism', '30-APR-2012 03:25:17.000', 'Anarchism is a political philosophy that advocates self-gove...
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `body`

```
statement ok
CREATE TABLE cached_fulltext(doctitle varchar DEFAULT '', docdate varchar DEFAULT '', body varchar DEFAULT '');

```

[↑ Back to docs](cached_fulltext_slt_docs.md)


## C

### `COPY`

```
statement ok
COPY cached_fulltext FROM '/var/infinity/test_data/enwiki_99.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE cached_fulltext(doctitle varchar DEFAULT '', docdate varchar DEFAULT '', body varchar DEFAULT '');

```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `CSV`

```
statement ok
COPY cached_fulltext FROM '/var/infinity/test_data/enwiki_99.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `cache`

```
statement ok
DROP TABLE IF EXISTS cached_fulltext;

```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `cached_fulltext`

```
statement ok
DROP TABLE IF EXISTS cached_fulltext;

```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `chemical`

```
query I
EXPLAIN SELECT doctitle, docdate, ROW_ID(), SCORE() FROM cached_fulltext SEARCH MATCH TEXT ('body^5', 'harmful chemical');
----
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `columns`

```
    - leftover filter: None
    - output columns: [doctitle, docdate, __score, __rowid]

```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `csv`

```
statement ok
COPY cached_fulltext FROM '/var/infinity/test_data/enwiki_99.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](cached_fulltext_slt_docs.md)


## D

### `DEFAULT`

```
statement ok
CREATE TABLE cached_fulltext(doctitle varchar DEFAULT '', docdate varchar DEFAULT '', body varchar DEFAULT '');

```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `DELIMITER`

```
statement ok
COPY cached_fulltext FROM '/var/infinity/test_data/enwiki_99.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS cached_fulltext;

```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `default_db`

```
 -> MATCH (2)
    - table name: cached_fulltext(default_db.cached_fulltext)
    - table index: #1
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `defined`

```
statement ok
INSERT INTO cached_fulltext VALUES('Anarchism', '30-APR-2012 03:25:17.000', 'Anarchism is a political philosophy that advocates self-gove...
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `described`

```
statement ok
INSERT INTO cached_fulltext VALUES('Anarchism', '30-APR-2012 03:25:17.000', 'Anarchism is a political philosophy that advocates self-gove...
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `docdate`

```
statement ok
CREATE TABLE cached_fulltext(doctitle varchar DEFAULT '', docdate varchar DEFAULT '', body varchar DEFAULT '');

```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `doctitle`

```
statement ok
CREATE TABLE cached_fulltext(doctitle varchar DEFAULT '', docdate varchar DEFAULT '', body varchar DEFAULT '');

```

[↑ Back to docs](cached_fulltext_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS cached_fulltext;

```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `EXPLAIN`

```
query I
EXPLAIN SELECT doctitle, docdate, ROW_ID(), SCORE() FROM cached_fulltext SEARCH MATCH TEXT ('body^5', 'harmful chemical');
----
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `enwiki_99`

```
statement ok
COPY cached_fulltext FROM '/var/infinity/test_data/enwiki_99.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `expression`

```
  - table index: #4
  - expressions: [doctitle (#0), docdate (#1), ROW_ID (#3), SCORE (#2)]
 -> MATCH (2)
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `expressions`

```
  - table index: #4
  - expressions: [doctitle (#0), docdate (#1), ROW_ID (#3), SCORE (#2)]
 -> MATCH (2)
```

[↑ Back to docs](cached_fulltext_slt_docs.md)


## F

### `FORMAT`

```
statement ok
COPY cached_fulltext FROM '/var/infinity/test_data/enwiki_99.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `FROM`

```
statement ok
COPY cached_fulltext FROM '/var/infinity/test_data/enwiki_99.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `FULLTEXT`

```
statement ok
CREATE INDEX ft_index ON cached_fulltext(body) USING FULLTEXT;

```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `filter`

```
    - match expression: MATCH TEXT ('body^5', 'harmful chemical', '')
    - index filter: None
    - leftover filter: None
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `free`

```
statement ok
INSERT INTO cached_fulltext VALUES('Anarchism', '30-APR-2012 03:25:17.000', 'Anarchism is a political philosophy that advocates self-gove...
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `ft_index`

```
statement ok
CREATE INDEX ft_index ON cached_fulltext(body) USING FULLTEXT;

```

[↑ Back to docs](cached_fulltext_slt_docs.md)


## G

### `governed`

```
statement ok
INSERT INTO cached_fulltext VALUES('Anarchism', '30-APR-2012 03:25:17.000', 'Anarchism is a political philosophy that advocates self-gove...
```

[↑ Back to docs](cached_fulltext_slt_docs.md)


## H

### `harmful`

```
query I
EXPLAIN SELECT doctitle, docdate, ROW_ID(), SCORE() FROM cached_fulltext SEARCH MATCH TEXT ('body^5', 'harmful chemical');
----
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `have`

```
statement ok
INSERT INTO cached_fulltext VALUES('Anarchism', '30-APR-2012 03:25:17.000', 'Anarchism is a political philosophy that advocates self-gove...
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `hierarchical`

```
statement ok
INSERT INTO cached_fulltext VALUES('Anarchism', '30-APR-2012 03:25:17.000', 'Anarchism is a political philosophy that advocates self-gove...
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `holds`

```
statement ok
INSERT INTO cached_fulltext VALUES('Anarchism', '30-APR-2012 03:25:17.000', 'Anarchism is a political philosophy that advocates self-gove...
```

[↑ Back to docs](cached_fulltext_slt_docs.md)


## I

### `INDEX`

```
statement ok
CREATE INDEX ft_index ON cached_fulltext(body) USING FULLTEXT;

```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `INSERT`

```
statement ok
INSERT INTO cached_fulltext VALUES('Anarchism', '30-APR-2012 03:25:17.000', 'Anarchism is a political philosophy that advocates self-gove...
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `INTO`

```
statement ok
INSERT INTO cached_fulltext VALUES('Anarchism', '30-APR-2012 03:25:17.000', 'Anarchism is a political philosophy that advocates self-gove...
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `index`

```
statement ok
CREATE INDEX ft_index ON cached_fulltext(body) USING FULLTEXT;

```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `infinity`

```
statement ok
COPY cached_fulltext FROM '/var/infinity/test_data/enwiki_99.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `institutions`

```
statement ok
INSERT INTO cached_fulltext VALUES('Anarchism', '30-APR-2012 03:25:17.000', 'Anarchism is a political philosophy that advocates self-gove...
```

[↑ Back to docs](cached_fulltext_slt_docs.md)


## L

### `leftover`

```
    - index filter: None
    - leftover filter: None
    - output columns: [doctitle, docdate, __score, __rowid]
```

[↑ Back to docs](cached_fulltext_slt_docs.md)


## M

### `MATCH`

```
query I
EXPLAIN SELECT doctitle, docdate, ROW_ID(), SCORE() FROM cached_fulltext SEARCH MATCH TEXT ('body^5', 'harmful chemical');
----
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `match`

```
    - table index: #1
    - match expression: MATCH TEXT ('body^5', 'harmful chemical', '')
    - index filter: None
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `more`

```
statement ok
INSERT INTO cached_fulltext VALUES('Anarchism', '30-APR-2012 03:25:17.000', 'Anarchism is a political philosophy that advocates self-gove...
```

[↑ Back to docs](cached_fulltext_slt_docs.md)


## N

### `None`

```
    - match expression: MATCH TEXT ('body^5', 'harmful chemical', '')
    - index filter: None
    - leftover filter: None
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `name`

```
 -> MATCH (2)
    - table name: cached_fulltext(default_db.cached_fulltext)
    - table index: #1
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `non`

```
statement ok
INSERT INTO cached_fulltext VALUES('Anarchism', '30-APR-2012 03:25:17.000', 'Anarchism is a political philosophy that advocates self-gove...
```

[↑ Back to docs](cached_fulltext_slt_docs.md)


## O

### `often`

```
statement ok
INSERT INTO cached_fulltext VALUES('Anarchism', '30-APR-2012 03:25:17.000', 'Anarchism is a political philosophy that advocates self-gove...
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `output`

```
    - leftover filter: None
    - output columns: [doctitle, docdate, __score, __rowid]

```

[↑ Back to docs](cached_fulltext_slt_docs.md)


## P

### `PROJECT`

```
----
 PROJECT (3)
  - table index: #4
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `philosophy`

```
statement ok
INSERT INTO cached_fulltext VALUES('Anarchism', '30-APR-2012 03:25:17.000', 'Anarchism is a political philosophy that advocates self-gove...
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `political`

```
statement ok
INSERT INTO cached_fulltext VALUES('Anarchism', '30-APR-2012 03:25:17.000', 'Anarchism is a political philosophy that advocates self-gove...
```

[↑ Back to docs](cached_fulltext_slt_docs.md)


## Q

### `query`

```

query I
EXPLAIN SELECT doctitle, docdate, ROW_ID(), SCORE() FROM cached_fulltext SEARCH MATCH TEXT ('body^5', 'harmful chemical');
```

[↑ Back to docs](cached_fulltext_slt_docs.md)


## R

### `ROW_ID`

```
query I
EXPLAIN SELECT doctitle, docdate, ROW_ID(), SCORE() FROM cached_fulltext SEARCH MATCH TEXT ('body^5', 'harmful chemical');
----
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `Read`

```
  - expressions: [doctitle (#0), docdate (#1), ROW_ID (#3), SCORE (#2)]
 -> Read cache (2)
    - table name: (default_db.cached_fulltext)
```

[↑ Back to docs](cached_fulltext_slt_docs.md)


## S

### `SCORE`

```
query I
EXPLAIN SELECT doctitle, docdate, ROW_ID(), SCORE() FROM cached_fulltext SEARCH MATCH TEXT ('body^5', 'harmful chemical');
----
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `SEARCH`

```
query I
EXPLAIN SELECT doctitle, docdate, ROW_ID(), SCORE() FROM cached_fulltext SEARCH MATCH TEXT ('body^5', 'harmful chemical');
----
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `SELECT`

```
query I
EXPLAIN SELECT doctitle, docdate, ROW_ID(), SCORE() FROM cached_fulltext SEARCH MATCH TEXT ('body^5', 'harmful chemical');
----
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `self`

```
statement ok
INSERT INTO cached_fulltext VALUES('Anarchism', '30-APR-2012 03:25:17.000', 'Anarchism is a political philosophy that advocates self-gove...
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `several`

```
statement ok
INSERT INTO cached_fulltext VALUES('Anarchism', '30-APR-2012 03:25:17.000', 'Anarchism is a political philosophy that advocates self-gove...
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `societies`

```
statement ok
INSERT INTO cached_fulltext VALUES('Anarchism', '30-APR-2012 03:25:17.000', 'Anarchism is a political philosophy that advocates self-gove...
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `specifically`

```
statement ok
INSERT INTO cached_fulltext VALUES('Anarchism', '30-APR-2012 03:25:17.000', 'Anarchism is a political philosophy that advocates self-gove...
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `state`

```
statement ok
DROP TABLE IF EXISTS cached_fulltext;
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `stateless`

```
statement ok
INSERT INTO cached_fulltext VALUES('Anarchism', '30-APR-2012 03:25:17.000', 'Anarchism is a political philosophy that advocates self-gove...
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `statement`

```
statement ok
DROP TABLE IF EXISTS cached_fulltext;
```

[↑ Back to docs](cached_fulltext_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS cached_fulltext;

```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `TEXT`

```
statement ok
CREATE INDEX ft_index ON cached_fulltext(body) USING FULLTEXT;

```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `These`

```
statement ok
INSERT INTO cached_fulltext VALUES('Anarchism', '30-APR-2012 03:25:17.000', 'Anarchism is a political philosophy that advocates self-gove...
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `table`

```
 PROJECT (3)
  - table index: #4
  - expressions: [doctitle (#0), docdate (#1), ROW_ID (#3), SCORE (#2)]
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `test_data`

```
statement ok
COPY cached_fulltext FROM '/var/infinity/test_data/enwiki_99.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `that`

```
statement ok
INSERT INTO cached_fulltext VALUES('Anarchism', '30-APR-2012 03:25:17.000', 'Anarchism is a political philosophy that advocates self-gove...
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `the`

```
statement ok
INSERT INTO cached_fulltext VALUES('Anarchism', '30-APR-2012 03:25:17.000', 'Anarchism is a political philosophy that advocates self-gove...
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `them`

```
statement ok
INSERT INTO cached_fulltext VALUES('Anarchism', '30-APR-2012 03:25:17.000', 'Anarchism is a political philosophy that advocates self-gove...
```

[↑ Back to docs](cached_fulltext_slt_docs.md)


## U

### `USING`

```
statement ok
CREATE INDEX ft_index ON cached_fulltext(body) USING FULLTEXT;

```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `undesirable`

```
statement ok
INSERT INTO cached_fulltext VALUES('Anarchism', '30-APR-2012 03:25:17.000', 'Anarchism is a political philosophy that advocates self-gove...
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `unnecessary`

```
statement ok
INSERT INTO cached_fulltext VALUES('Anarchism', '30-APR-2012 03:25:17.000', 'Anarchism is a political philosophy that advocates self-gove...
```

[↑ Back to docs](cached_fulltext_slt_docs.md)


## V

### `VALUES`

```
statement ok
INSERT INTO cached_fulltext VALUES('Anarchism', '30-APR-2012 03:25:17.000', 'Anarchism is a political philosophy that advocates self-gove...
```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `var`

```
statement ok
CREATE TABLE cached_fulltext(doctitle varchar DEFAULT '', docdate varchar DEFAULT '', body varchar DEFAULT '');

```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `varchar`

```
statement ok
CREATE TABLE cached_fulltext(doctitle varchar DEFAULT '', docdate varchar DEFAULT '', body varchar DEFAULT '');

```

[↑ Back to docs](cached_fulltext_slt_docs.md)

### `voluntary`

```
statement ok
INSERT INTO cached_fulltext VALUES('Anarchism', '30-APR-2012 03:25:17.000', 'Anarchism is a political philosophy that advocates self-gove...
```

[↑ Back to docs](cached_fulltext_slt_docs.md)


## W

### `WITH`

```
statement ok
COPY cached_fulltext FROM '/var/infinity/test_data/enwiki_99.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](cached_fulltext_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
