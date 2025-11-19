# Keywords Index: fulltext_keyword.slt

**Source:** `test/sql/dql/fulltext/fulltext_keyword.slt`
**Total Keywords:** 60

---


## A

### `analyzer`

```
statement ok
CREATE INDEX ft_index ON ft_keyword(doc) USING FULLTEXT WITH (analyzer = keyword);

```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `another`

```
statement ok
INSERT INTO ft_keyword VALUES (4, 'another second text xxx', 'not default'), (5, 'another multiple', 'another not');

```

[↑ Back to docs](fulltext_keyword_slt_docs.md)


## B

### `boolean`

```
query I rowsort
SELECT num, SCORE() FROM ft_keyword SEARCH MATCH TEXT ('doc2', 'second default text', 'topn=10;similarity=boolean');
----
```

[↑ Back to docs](fulltext_keyword_slt_docs.md)


## C

### `COPY`

```
statement ok
COPY ft_keyword FROM '/var/infinity/test_data/fulltext_delete.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE ft_keyword(num int, doc varchar, doc2 varchar DEFAULT 'default text');

```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `CSV`

```
statement ok
COPY ft_keyword FROM '/var/infinity/test_data/fulltext_delete.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `Clean`

```

# Clean up
statement ok
```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `copy`

```

# copy data from csv file
statement ok
```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `csv`

```

# copy data from csv file
statement ok
```

[↑ Back to docs](fulltext_keyword_slt_docs.md)


## D

### `DEFAULT`

```
statement ok
CREATE TABLE ft_keyword(num int, doc varchar, doc2 varchar DEFAULT 'default text');

```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `DELIMITER`

```
statement ok
COPY ft_keyword FROM '/var/infinity/test_data/fulltext_delete.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS ft_keyword;

```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `data`

```

# copy data from csv file
statement ok
```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `default`

```
statement ok
CREATE TABLE ft_keyword(num int, doc varchar, doc2 varchar DEFAULT 'default text');

```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `doc`

```
statement ok
CREATE TABLE ft_keyword(num int, doc varchar, doc2 varchar DEFAULT 'default text');

```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `doc2`

```
statement ok
CREATE TABLE ft_keyword(num int, doc varchar, doc2 varchar DEFAULT 'default text');

```

[↑ Back to docs](fulltext_keyword_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS ft_keyword;

```

[↑ Back to docs](fulltext_keyword_slt_docs.md)


## F

### `FORMAT`

```
statement ok
COPY ft_keyword FROM '/var/infinity/test_data/fulltext_delete.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `FROM`

```
statement ok
COPY ft_keyword FROM '/var/infinity/test_data/fulltext_delete.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `FULLTEXT`

```
statement ok
CREATE INDEX ft_index ON ft_keyword(doc) USING FULLTEXT WITH (analyzer = keyword);

```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `file`

```

# copy data from csv file
statement ok
```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `first`

```
----
1 first text default text
2 second text multiple default text
```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `from`

```

# copy data from csv file
statement ok
```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `ft_index`

```
statement ok
CREATE INDEX ft_index ON ft_keyword(doc) USING FULLTEXT WITH (analyzer = keyword);

```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `ft_index2`

```
statement ok
CREATE INDEX ft_index2 ON ft_keyword(doc2) USING FULLTEXT;

```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `ft_keyword`

```
statement ok
DROP TABLE IF EXISTS ft_keyword;

```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `fulltext_delete`

```
statement ok
COPY ft_keyword FROM '/var/infinity/test_data/fulltext_delete.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](fulltext_keyword_slt_docs.md)


## I

### `INDEX`

```
statement ok
CREATE INDEX ft_index ON ft_keyword(doc) USING FULLTEXT WITH (analyzer = keyword);

```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `INSERT`

```
statement ok
INSERT INTO ft_keyword VALUES (4, 'another second text xxx', 'not default'), (5, 'another multiple', 'another not');

```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `INTO`

```
statement ok
INSERT INTO ft_keyword VALUES (4, 'another second text xxx', 'not default'), (5, 'another multiple', 'another not');

```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `infinity`

```
statement ok
COPY ft_keyword FROM '/var/infinity/test_data/fulltext_delete.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `int`

```
statement ok
CREATE TABLE ft_keyword(num int, doc varchar, doc2 varchar DEFAULT 'default text');

```

[↑ Back to docs](fulltext_keyword_slt_docs.md)


## K

### `keyword`

```
statement ok
DROP TABLE IF EXISTS ft_keyword;

```

[↑ Back to docs](fulltext_keyword_slt_docs.md)


## M

### `MATCH`

```
query I rowsort
SELECT num, SCORE() FROM ft_keyword SEARCH MATCH TEXT ('doc^4.5', 'multiple another', 'topn=10');
----
```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `many`

```
2 second text multiple default text
3 third text many words default text
4 another second text xxx not default
```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `minimum_should_match`

```
query I rowsort
SELECT num, SCORE() FROM ft_keyword SEARCH MATCH TEXT ('', '(doc:"second default text")^4.5 (doc2:another doc2:not)^3', 'topn=10;simil...
```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `multiple`

```
statement ok
INSERT INTO ft_keyword VALUES (4, 'another second text xxx', 'not default'), (5, 'another multiple', 'another not');

```

[↑ Back to docs](fulltext_keyword_slt_docs.md)


## N

### `not`

```
statement ok
INSERT INTO ft_keyword VALUES (4, 'another second text xxx', 'not default'), (5, 'another multiple', 'another not');

```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `num`

```
statement ok
CREATE TABLE ft_keyword(num int, doc varchar, doc2 varchar DEFAULT 'default text');

```

[↑ Back to docs](fulltext_keyword_slt_docs.md)


## Q

### `query`

```

query I
SELECT * FROM ft_keyword;
```

[↑ Back to docs](fulltext_keyword_slt_docs.md)


## R

### `rowsort`

```

query I rowsort
SELECT num, SCORE() FROM ft_keyword SEARCH MATCH TEXT ('doc^4.5', 'multiple another', 'topn=10');
```

[↑ Back to docs](fulltext_keyword_slt_docs.md)


## S

### `SCORE`

```
query I rowsort
SELECT num, SCORE() FROM ft_keyword SEARCH MATCH TEXT ('doc^4.5', 'multiple another', 'topn=10');
----
```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `SEARCH`

```
query I rowsort
SELECT num, SCORE() FROM ft_keyword SEARCH MATCH TEXT ('doc^4.5', 'multiple another', 'topn=10');
----
```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `SELECT`

```
query I
SELECT * FROM ft_keyword;
----
```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `second`

```
statement ok
INSERT INTO ft_keyword VALUES (4, 'another second text xxx', 'not default'), (5, 'another multiple', 'another not');

```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `similarity`

```
query I rowsort
SELECT num, SCORE() FROM ft_keyword SEARCH MATCH TEXT ('doc2', 'second default text', 'topn=10;similarity=boolean');
----
```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `statement`

```

statement ok
DROP TABLE IF EXISTS ft_keyword;
```

[↑ Back to docs](fulltext_keyword_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS ft_keyword;

```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `TEXT`

```
statement ok
CREATE INDEX ft_index ON ft_keyword(doc) USING FULLTEXT WITH (analyzer = keyword);

```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `test_data`

```
statement ok
COPY ft_keyword FROM '/var/infinity/test_data/fulltext_delete.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `text`

```
statement ok
CREATE TABLE ft_keyword(num int, doc varchar, doc2 varchar DEFAULT 'default text');

```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `third`

```
2 second text multiple default text
3 third text many words default text
4 another second text xxx not default
```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `topn`

```
query I rowsort
SELECT num, SCORE() FROM ft_keyword SEARCH MATCH TEXT ('doc^4.5', 'multiple another', 'topn=10');
----
```

[↑ Back to docs](fulltext_keyword_slt_docs.md)


## U

### `USING`

```
statement ok
CREATE INDEX ft_index ON ft_keyword(doc) USING FULLTEXT WITH (analyzer = keyword);

```

[↑ Back to docs](fulltext_keyword_slt_docs.md)


## V

### `VALUES`

```
statement ok
INSERT INTO ft_keyword VALUES (4, 'another second text xxx', 'not default'), (5, 'another multiple', 'another not');

```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `var`

```
statement ok
CREATE TABLE ft_keyword(num int, doc varchar, doc2 varchar DEFAULT 'default text');

```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `varchar`

```
statement ok
CREATE TABLE ft_keyword(num int, doc varchar, doc2 varchar DEFAULT 'default text');

```

[↑ Back to docs](fulltext_keyword_slt_docs.md)


## W

### `WITH`

```
statement ok
COPY ft_keyword FROM '/var/infinity/test_data/fulltext_delete.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](fulltext_keyword_slt_docs.md)

### `words`

```
2 second text multiple default text
3 third text many words default text
4 another second text xxx not default
```

[↑ Back to docs](fulltext_keyword_slt_docs.md)


## X

### `xxx`

```
statement ok
INSERT INTO ft_keyword VALUES (4, 'another second text xxx', 'not default'), (5, 'another multiple', 'another not');

```

[↑ Back to docs](fulltext_keyword_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
