# Keywords Index: fulltext_delete.slt

**Source:** `test/sql/dql/fulltext/fulltext_delete.slt`
**Total Keywords:** 47

---


## C

### `COPY`

```
statement ok
COPY ft_delete FROM '/var/infinity/test_data/fulltext_delete.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](fulltext_delete_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE ft_delete(num int, doc varchar);

```

[↑ Back to docs](fulltext_delete_slt_docs.md)

### `CSV`

```
statement ok
COPY ft_delete FROM '/var/infinity/test_data/fulltext_delete.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](fulltext_delete_slt_docs.md)

### `Clean`

```

# Clean up
statement ok
```

[↑ Back to docs](fulltext_delete_slt_docs.md)

### `copy`

```

# copy data from csv file
statement ok
```

[↑ Back to docs](fulltext_delete_slt_docs.md)

### `csv`

```

# copy data from csv file
statement ok
```

[↑ Back to docs](fulltext_delete_slt_docs.md)


## D

### `DELETE`

```
statement ok
DELETE FROM ft_delete WHERE 1 = num;

```

[↑ Back to docs](fulltext_delete_slt_docs.md)

### `DELIMITER`

```
statement ok
COPY ft_delete FROM '/var/infinity/test_data/fulltext_delete.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](fulltext_delete_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS ft_delete;

```

[↑ Back to docs](fulltext_delete_slt_docs.md)

### `data`

```

# copy data from csv file
statement ok
```

[↑ Back to docs](fulltext_delete_slt_docs.md)

### `doc`

```
statement ok
CREATE TABLE ft_delete(num int, doc varchar);

```

[↑ Back to docs](fulltext_delete_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS ft_delete;

```

[↑ Back to docs](fulltext_delete_slt_docs.md)


## F

### `FORMAT`

```
statement ok
COPY ft_delete FROM '/var/infinity/test_data/fulltext_delete.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](fulltext_delete_slt_docs.md)

### `FROM`

```
statement ok
COPY ft_delete FROM '/var/infinity/test_data/fulltext_delete.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](fulltext_delete_slt_docs.md)

### `FULLTEXT`

```
statement ok
CREATE INDEX ft_index ON ft_delete(doc) USING FULLTEXT;

```

[↑ Back to docs](fulltext_delete_slt_docs.md)

### `file`

```

# copy data from csv file
statement ok
```

[↑ Back to docs](fulltext_delete_slt_docs.md)

### `first`

```
----
1 first text 0 0.167868
2 second text multiple 1 0.133531
```

[↑ Back to docs](fulltext_delete_slt_docs.md)

### `from`

```

# copy data from csv file
statement ok
```

[↑ Back to docs](fulltext_delete_slt_docs.md)

### `ft_delete`

```
statement ok
DROP TABLE IF EXISTS ft_delete;

```

[↑ Back to docs](fulltext_delete_slt_docs.md)

### `ft_index`

```
statement ok
CREATE INDEX ft_index ON ft_delete(doc) USING FULLTEXT;

```

[↑ Back to docs](fulltext_delete_slt_docs.md)

### `fulltext_delete`

```
statement ok
COPY ft_delete FROM '/var/infinity/test_data/fulltext_delete.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](fulltext_delete_slt_docs.md)


## I

### `INDEX`

```
statement ok
CREATE INDEX ft_index ON ft_delete(doc) USING FULLTEXT;

```

[↑ Back to docs](fulltext_delete_slt_docs.md)

### `infinity`

```
statement ok
COPY ft_delete FROM '/var/infinity/test_data/fulltext_delete.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](fulltext_delete_slt_docs.md)

### `int`

```
statement ok
CREATE TABLE ft_delete(num int, doc varchar);

```

[↑ Back to docs](fulltext_delete_slt_docs.md)


## M

### `MATCH`

```
query I
SELECT num, doc, ROW_ID(), SCORE() FROM ft_delete SEARCH MATCH TEXT ('doc', 'text');
----
```

[↑ Back to docs](fulltext_delete_slt_docs.md)

### `many`

```
2 second text multiple 1 0.133531
3 third text many words 2 0.110856

```

[↑ Back to docs](fulltext_delete_slt_docs.md)

### `multiple`

```
1 first text 0 0.167868
2 second text multiple 1 0.133531
3 third text many words 2 0.110856
```

[↑ Back to docs](fulltext_delete_slt_docs.md)


## N

### `num`

```
statement ok
CREATE TABLE ft_delete(num int, doc varchar);

```

[↑ Back to docs](fulltext_delete_slt_docs.md)


## Q

### `query`

```

query I
SELECT num, doc, ROW_ID(), SCORE() FROM ft_delete SEARCH MATCH TEXT ('doc', 'text');
```

[↑ Back to docs](fulltext_delete_slt_docs.md)


## R

### `ROW_ID`

```
query I
SELECT num, doc, ROW_ID(), SCORE() FROM ft_delete SEARCH MATCH TEXT ('doc', 'text');
----
```

[↑ Back to docs](fulltext_delete_slt_docs.md)


## S

### `SCORE`

```
query I
SELECT num, doc, ROW_ID(), SCORE() FROM ft_delete SEARCH MATCH TEXT ('doc', 'text');
----
```

[↑ Back to docs](fulltext_delete_slt_docs.md)

### `SEARCH`

```
query I
SELECT num, doc, ROW_ID(), SCORE() FROM ft_delete SEARCH MATCH TEXT ('doc', 'text');
----
```

[↑ Back to docs](fulltext_delete_slt_docs.md)

### `SELECT`

```
query I
SELECT num, doc, ROW_ID(), SCORE() FROM ft_delete SEARCH MATCH TEXT ('doc', 'text');
----
```

[↑ Back to docs](fulltext_delete_slt_docs.md)

### `second`

```
1 first text 0 0.167868
2 second text multiple 1 0.133531
3 third text many words 2 0.110856
```

[↑ Back to docs](fulltext_delete_slt_docs.md)

### `statement`

```

statement ok
DROP TABLE IF EXISTS ft_delete;
```

[↑ Back to docs](fulltext_delete_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS ft_delete;

```

[↑ Back to docs](fulltext_delete_slt_docs.md)

### `TEXT`

```
statement ok
CREATE INDEX ft_index ON ft_delete(doc) USING FULLTEXT;

```

[↑ Back to docs](fulltext_delete_slt_docs.md)

### `test_data`

```
statement ok
COPY ft_delete FROM '/var/infinity/test_data/fulltext_delete.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](fulltext_delete_slt_docs.md)

### `text`

```
statement ok
COPY ft_delete FROM '/var/infinity/test_data/fulltext_delete.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](fulltext_delete_slt_docs.md)

### `third`

```
2 second text multiple 1 0.133531
3 third text many words 2 0.110856

```

[↑ Back to docs](fulltext_delete_slt_docs.md)

### `topn`

```
query I
SELECT num, doc, ROW_ID(), SCORE() FROM ft_delete SEARCH MATCH TEXT ('doc', 'text', 'topn=3', WHERE num > 2);
----
```

[↑ Back to docs](fulltext_delete_slt_docs.md)


## U

### `USING`

```
statement ok
CREATE INDEX ft_index ON ft_delete(doc) USING FULLTEXT;

```

[↑ Back to docs](fulltext_delete_slt_docs.md)


## V

### `var`

```
statement ok
CREATE TABLE ft_delete(num int, doc varchar);

```

[↑ Back to docs](fulltext_delete_slt_docs.md)

### `varchar`

```
statement ok
CREATE TABLE ft_delete(num int, doc varchar);

```

[↑ Back to docs](fulltext_delete_slt_docs.md)


## W

### `WHERE`

```
query I
SELECT num, doc, ROW_ID(), SCORE() FROM ft_delete SEARCH MATCH TEXT ('doc', 'text') WHERE num != 1;
----
```

[↑ Back to docs](fulltext_delete_slt_docs.md)

### `WITH`

```
statement ok
COPY ft_delete FROM '/var/infinity/test_data/fulltext_delete.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](fulltext_delete_slt_docs.md)

### `words`

```
2 second text multiple 1 0.133531
3 third text many words 2 0.110856

```

[↑ Back to docs](fulltext_delete_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
