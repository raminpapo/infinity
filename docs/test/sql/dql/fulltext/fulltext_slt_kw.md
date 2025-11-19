# Keywords Index: fulltext.slt

**Source:** `test/sql/dql/fulltext/fulltext.slt`
**Total Keywords:** 82

---


## A

### `APR`

```
----
Anarchism 30-APR-2012 03:25:17.000 0 22.299635

```

[↑ Back to docs](fulltext_slt_docs.md)

### `Anarchism`

```
----
Anarchism 30-APR-2012 03:25:17.000 0 22.299635

```

[↑ Back to docs](fulltext_slt_docs.md)

### `analyzer`

```
statement error
CREATE INDEX ft_index ON sqllogic_test_enwiki(body) USING FULLTEXT WITH (analyzer=jieba);

```

[↑ Back to docs](fulltext_slt_docs.md)

### `anarchism`

```
query TTIR rowsort
SELECT doctitle, docdate, ROW_ID(), SCORE() FROM sqllogic_test_enwiki SEARCH MATCH TEXT ('body^5', 'harmful chemical anarchism', 't...
```

[↑ Back to docs](fulltext_slt_docs.md)

### `and`

```

# phrase and term
query TTIR rowsort
```

[↑ Back to docs](fulltext_slt_docs.md)


## B

### `block_max`

```
query TTI
SELECT doctitle, docdate, ROW_ID(), SCORE() FROM sqllogic_test_enwiki SEARCH MATCH TEXT ('body^5', 'harmful chemical', 'topn=3;block_max=com...
```

[↑ Back to docs](fulltext_slt_docs.md)

### `bm25_param_delta`

```
query TTIR rowsort
SELECT doctitle, docdate, ROW_ID(), SCORE() FROM sqllogic_test_enwiki SEARCH MATCH TEXT ('body^5', '"social customs"', 'topn=3;bloc...
```

[↑ Back to docs](fulltext_slt_docs.md)

### `bm25_param_delta_phrase`

```
query TTIR rowsort
SELECT doctitle, docdate, ROW_ID(), SCORE() FROM sqllogic_test_enwiki SEARCH MATCH TEXT ('body^5', '"social customs"', 'topn=3;bloc...
```

[↑ Back to docs](fulltext_slt_docs.md)

### `bm25_param_delta_term`

```
query TTIR rowsort
SELECT doctitle, docdate, ROW_ID(), SCORE() FROM sqllogic_test_enwiki SEARCH MATCH TEXT ('body^5', '"social customs"', 'topn=3;bloc...
```

[↑ Back to docs](fulltext_slt_docs.md)

### `body`

```
statement ok
CREATE TABLE sqllogic_test_enwiki(doctitle varchar DEFAULT '', docdate varchar DEFAULT '', body varchar DEFAULT '');

```

[↑ Back to docs](fulltext_slt_docs.md)


## C

### `COPY`

```
query I
COPY sqllogic_test_enwiki FROM '/var/infinity/test_data/enwiki_99.csv' WITH ( DELIMITER '\t', FORMAT CSV );
----
```

[↑ Back to docs](fulltext_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE sqllogic_test_enwiki(doctitle varchar DEFAULT '', docdate varchar DEFAULT '', body varchar DEFAULT '');

```

[↑ Back to docs](fulltext_slt_docs.md)

### `CSV`

```
query I
COPY sqllogic_test_enwiki FROM '/var/infinity/test_data/enwiki_99.csv' WITH ( DELIMITER '\t', FORMAT CSV );
----
```

[↑ Back to docs](fulltext_slt_docs.md)

### `Clean`

```

# Clean up
statement ok
```

[↑ Back to docs](fulltext_slt_docs.md)

### `chemical`

```
query TTI
SELECT doctitle, docdate, ROW_ID(), SCORE() FROM sqllogic_test_enwiki SEARCH MATCH TEXT ('body^5', 'harmful chemical', 'topn=3;block_max=com...
```

[↑ Back to docs](fulltext_slt_docs.md)

### `compare`

```
query TTI
SELECT doctitle, docdate, ROW_ID(), SCORE() FROM sqllogic_test_enwiki SEARCH MATCH TEXT ('body^5', 'harmful chemical', 'topn=3;block_max=com...
```

[↑ Back to docs](fulltext_slt_docs.md)

### `copy`

```

# copy data from csv file
query I
```

[↑ Back to docs](fulltext_slt_docs.md)

### `csv`

```

# copy data from csv file
query I
```

[↑ Back to docs](fulltext_slt_docs.md)

### `customs`

```
query TTIR rowsort
SELECT doctitle, docdate, ROW_ID(), SCORE() FROM sqllogic_test_enwiki SEARCH MATCH TEXT ('body^5', '"social customs"', 'topn=3;bloc...
```

[↑ Back to docs](fulltext_slt_docs.md)


## D

### `DEFAULT`

```
statement ok
CREATE TABLE sqllogic_test_enwiki(doctitle varchar DEFAULT '', docdate varchar DEFAULT '', body varchar DEFAULT '');

```

[↑ Back to docs](fulltext_slt_docs.md)

### `DELIMITER`

```
query I
COPY sqllogic_test_enwiki FROM '/var/infinity/test_data/enwiki_99.csv' WITH ( DELIMITER '\t', FORMAT CSV );
----
```

[↑ Back to docs](fulltext_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_enwiki;

```

[↑ Back to docs](fulltext_slt_docs.md)

### `data`

```

# copy data from csv file
query I
```

[↑ Back to docs](fulltext_slt_docs.md)

### `description`

```
# name: test/sql/dql/fulltext.slt
# description: Test fulltext search
# group: [dql]
```

[↑ Back to docs](fulltext_slt_docs.md)

### `docdate`

```
statement ok
CREATE TABLE sqllogic_test_enwiki(doctitle varchar DEFAULT '', docdate varchar DEFAULT '', body varchar DEFAULT '');

```

[↑ Back to docs](fulltext_slt_docs.md)

### `doctitle`

```
statement ok
CREATE TABLE sqllogic_test_enwiki(doctitle varchar DEFAULT '', docdate varchar DEFAULT '', body varchar DEFAULT '');

```

[↑ Back to docs](fulltext_slt_docs.md)

### `dql`

```
# name: test/sql/dql/fulltext.slt
# description: Test fulltext search
```

[↑ Back to docs](fulltext_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_enwiki;

```

[↑ Back to docs](fulltext_slt_docs.md)

### `enwiki_99`

```
query I
COPY sqllogic_test_enwiki FROM '/var/infinity/test_data/enwiki_99.csv' WITH ( DELIMITER '\t', FORMAT CSV );
----
```

[↑ Back to docs](fulltext_slt_docs.md)

### `error`

```

statement error
CREATE INDEX ft_index ON sqllogic_test_enwiki(body) USING FULLTEXT WITH (analyzer=jieba);
```

[↑ Back to docs](fulltext_slt_docs.md)


## F

### `FORMAT`

```
query I
COPY sqllogic_test_enwiki FROM '/var/infinity/test_data/enwiki_99.csv' WITH ( DELIMITER '\t', FORMAT CSV );
----
```

[↑ Back to docs](fulltext_slt_docs.md)

### `FROM`

```
query I
COPY sqllogic_test_enwiki FROM '/var/infinity/test_data/enwiki_99.csv' WITH ( DELIMITER '\t', FORMAT CSV );
----
```

[↑ Back to docs](fulltext_slt_docs.md)

### `FULLTEXT`

```
statement error
CREATE INDEX ft_index ON sqllogic_test_enwiki(body) USING FULLTEXT WITH (analyzer=jieba);

```

[↑ Back to docs](fulltext_slt_docs.md)

### `field`

```

# New syntax: per-field index selection via field@index_name
query TTIR rowsort
```

[↑ Back to docs](fulltext_slt_docs.md)

### `file`

```

# copy data from csv file
query I
```

[↑ Back to docs](fulltext_slt_docs.md)

### `from`

```

# copy data from csv file
query I
```

[↑ Back to docs](fulltext_slt_docs.md)

### `ft_index`

```
statement error
CREATE INDEX ft_index ON sqllogic_test_enwiki(body) USING FULLTEXT WITH (analyzer=jieba);

```

[↑ Back to docs](fulltext_slt_docs.md)

### `ft_index2`

```
statement ok
CREATE INDEX ft_index2 ON sqllogic_test_enwiki(doctitle) USING FULLTEXT;

```

[↑ Back to docs](fulltext_slt_docs.md)

### `fulltext`

```
# name: test/sql/dql/fulltext.slt
# description: Test fulltext search
```

[↑ Back to docs](fulltext_slt_docs.md)


## G

### `group`

```
# description: Test fulltext search
# group: [dql]

```

[↑ Back to docs](fulltext_slt_docs.md)


## H

### `harmful`

```
query TTI
SELECT doctitle, docdate, ROW_ID(), SCORE() FROM sqllogic_test_enwiki SEARCH MATCH TEXT ('body^5', 'harmful chemical', 'topn=3;block_max=com...
```

[↑ Back to docs](fulltext_slt_docs.md)


## I

### `INDEX`

```
statement error
CREATE INDEX ft_index ON sqllogic_test_enwiki(body) USING FULLTEXT WITH (analyzer=jieba);

```

[↑ Back to docs](fulltext_slt_docs.md)

### `index`

```
statement error
CREATE INDEX ft_index ON sqllogic_test_enwiki(body) USING FULLTEXT WITH (analyzer=jieba);

```

[↑ Back to docs](fulltext_slt_docs.md)

### `index_name`

```

# New syntax: per-field index selection via field@index_name
query TTIR rowsort
```

[↑ Back to docs](fulltext_slt_docs.md)

### `infinity`

```
query I
COPY sqllogic_test_enwiki FROM '/var/infinity/test_data/enwiki_99.csv' WITH ( DELIMITER '\t', FORMAT CSV );
----
```

[↑ Back to docs](fulltext_slt_docs.md)


## J

### `jieba`

```
statement error
CREATE INDEX ft_index ON sqllogic_test_enwiki(body) USING FULLTEXT WITH (analyzer=jieba);

```

[↑ Back to docs](fulltext_slt_docs.md)


## M

### `MATCH`

```
query TTI
SELECT doctitle, docdate, ROW_ID(), SCORE() FROM sqllogic_test_enwiki SEARCH MATCH TEXT ('body^5', 'harmful chemical', 'topn=3;block_max=com...
```

[↑ Back to docs](fulltext_slt_docs.md)


## N

### `New`

```

# New syntax: per-field index selection via field@index_name
query TTIR rowsort
```

[↑ Back to docs](fulltext_slt_docs.md)

### `name`

```
# name: test/sql/dql/fulltext.slt
# description: Test fulltext search
```

[↑ Back to docs](fulltext_slt_docs.md)

### `ngram`

```
statement error
CREATE INDEX ft_index ON sqllogic_test_enwiki(body) USING FULLTEXT WITH (analyzer=ngram);

```

[↑ Back to docs](fulltext_slt_docs.md)


## O

### `only`

```

# only phrase
query TTIR rowsort
```

[↑ Back to docs](fulltext_slt_docs.md)


## P

### `per`

```

# New syntax: per-field index selection via field@index_name
query TTIR rowsort
```

[↑ Back to docs](fulltext_slt_docs.md)

### `phrase`

```

# only phrase
query TTIR rowsort
```

[↑ Back to docs](fulltext_slt_docs.md)


## Q

### `query`

```
# copy data from csv file
query I
COPY sqllogic_test_enwiki FROM '/var/infinity/test_data/enwiki_99.csv' WITH ( DELIMITER '\t', FORMAT CSV );
```

[↑ Back to docs](fulltext_slt_docs.md)


## R

### `ROW_ID`

```
query TTI
SELECT doctitle, docdate, ROW_ID(), SCORE() FROM sqllogic_test_enwiki SEARCH MATCH TEXT ('body^5', 'harmful chemical', 'topn=3;block_max=com...
```

[↑ Back to docs](fulltext_slt_docs.md)

### `rowsort`

```
# only phrase
query TTIR rowsort
SELECT doctitle, docdate, ROW_ID(), SCORE() FROM sqllogic_test_enwiki SEARCH MATCH TEXT ('body^5', '"social customs"'...
```

[↑ Back to docs](fulltext_slt_docs.md)


## S

### `SCORE`

```
query TTI
SELECT doctitle, docdate, ROW_ID(), SCORE() FROM sqllogic_test_enwiki SEARCH MATCH TEXT ('body^5', 'harmful chemical', 'topn=3;block_max=com...
```

[↑ Back to docs](fulltext_slt_docs.md)

### `SEARCH`

```
query TTI
SELECT doctitle, docdate, ROW_ID(), SCORE() FROM sqllogic_test_enwiki SEARCH MATCH TEXT ('body^5', 'harmful chemical', 'topn=3;block_max=com...
```

[↑ Back to docs](fulltext_slt_docs.md)

### `SELECT`

```
query TTI
SELECT doctitle, docdate, ROW_ID(), SCORE() FROM sqllogic_test_enwiki SEARCH MATCH TEXT ('body^5', 'harmful chemical', 'topn=3;block_max=com...
```

[↑ Back to docs](fulltext_slt_docs.md)

### `search`

```
# name: test/sql/dql/fulltext.slt
# description: Test fulltext search
# group: [dql]
```

[↑ Back to docs](fulltext_slt_docs.md)

### `selection`

```

# New syntax: per-field index selection via field@index_name
query TTIR rowsort
```

[↑ Back to docs](fulltext_slt_docs.md)

### `slt`

```
# name: test/sql/dql/fulltext.slt
# description: Test fulltext search
```

[↑ Back to docs](fulltext_slt_docs.md)

### `social`

```
query TTIR rowsort
SELECT doctitle, docdate, ROW_ID(), SCORE() FROM sqllogic_test_enwiki SEARCH MATCH TEXT ('body^5', '"social customs"', 'topn=3;bloc...
```

[↑ Back to docs](fulltext_slt_docs.md)

### `sql`

```
# name: test/sql/dql/fulltext.slt
# description: Test fulltext search
```

[↑ Back to docs](fulltext_slt_docs.md)

### `sqllogic_test_enwiki`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_enwiki;

```

[↑ Back to docs](fulltext_slt_docs.md)

### `statement`

```

statement ok
DROP TABLE IF EXISTS sqllogic_test_enwiki;
```

[↑ Back to docs](fulltext_slt_docs.md)

### `syntax`

```

# New syntax: per-field index selection via field@index_name
query TTIR rowsort
```

[↑ Back to docs](fulltext_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_enwiki;

```

[↑ Back to docs](fulltext_slt_docs.md)

### `TEXT`

```
statement error
CREATE INDEX ft_index ON sqllogic_test_enwiki(body) USING FULLTEXT WITH (analyzer=jieba);

```

[↑ Back to docs](fulltext_slt_docs.md)

### `TTI`

```

query TTI
SELECT doctitle, docdate, ROW_ID(), SCORE() FROM sqllogic_test_enwiki SEARCH MATCH TEXT ('body^5', 'harmful chemical', 'topn=3;block_max=co...
```

[↑ Back to docs](fulltext_slt_docs.md)

### `TTIR`

```
# only phrase
query TTIR rowsort
SELECT doctitle, docdate, ROW_ID(), SCORE() FROM sqllogic_test_enwiki SEARCH MATCH TEXT ('body^5', '"social customs"'...
```

[↑ Back to docs](fulltext_slt_docs.md)

### `Test`

```
# name: test/sql/dql/fulltext.slt
# description: Test fulltext search
# group: [dql]
```

[↑ Back to docs](fulltext_slt_docs.md)

### `term`

```
query TTIR rowsort
SELECT doctitle, docdate, ROW_ID(), SCORE() FROM sqllogic_test_enwiki SEARCH MATCH TEXT ('body^5', '"social customs"', 'topn=3;bloc...
```

[↑ Back to docs](fulltext_slt_docs.md)

### `test`

```
# name: test/sql/dql/fulltext.slt
# description: Test fulltext search
```

[↑ Back to docs](fulltext_slt_docs.md)

### `test_data`

```
query I
COPY sqllogic_test_enwiki FROM '/var/infinity/test_data/enwiki_99.csv' WITH ( DELIMITER '\t', FORMAT CSV );
----
```

[↑ Back to docs](fulltext_slt_docs.md)

### `threshold`

```
query TTIR rowsort
SELECT doctitle, docdate, ROW_ID(), SCORE() FROM sqllogic_test_enwiki SEARCH MATCH TEXT ('body^5', '"social customs" harmful', 'top...
```

[↑ Back to docs](fulltext_slt_docs.md)

### `topn`

```
query TTI
SELECT doctitle, docdate, ROW_ID(), SCORE() FROM sqllogic_test_enwiki SEARCH MATCH TEXT ('body^5', 'harmful chemical', 'topn=3;block_max=com...
```

[↑ Back to docs](fulltext_slt_docs.md)


## U

### `USING`

```
statement error
CREATE INDEX ft_index ON sqllogic_test_enwiki(body) USING FULLTEXT WITH (analyzer=jieba);

```

[↑ Back to docs](fulltext_slt_docs.md)


## V

### `var`

```
statement ok
CREATE TABLE sqllogic_test_enwiki(doctitle varchar DEFAULT '', docdate varchar DEFAULT '', body varchar DEFAULT '');

```

[↑ Back to docs](fulltext_slt_docs.md)

### `varchar`

```
statement ok
CREATE TABLE sqllogic_test_enwiki(doctitle varchar DEFAULT '', docdate varchar DEFAULT '', body varchar DEFAULT '');

```

[↑ Back to docs](fulltext_slt_docs.md)

### `via`

```

# New syntax: per-field index selection via field@index_name
query TTIR rowsort
```

[↑ Back to docs](fulltext_slt_docs.md)


## W

### `WITH`

```
query I
COPY sqllogic_test_enwiki FROM '/var/infinity/test_data/enwiki_99.csv' WITH ( DELIMITER '\t', FORMAT CSV );
----
```

[↑ Back to docs](fulltext_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
