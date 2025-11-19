# Keywords Index: filter_fulltext_function_minimum_should_match.slt

**Source:** `test/sql/dql/filter/filter_fulltext_function_minimum_should_match.slt`
**Total Keywords:** 47

---


## A

### `another`

```
statement ok
INSERT INTO ft_in_filter_minimum_should_match VALUES (4, 'another second text'), (5, 'another multiple');

```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)


## C

### `COPY`

```
statement ok
COPY ft_in_filter_minimum_should_match FROM '/var/infinity/test_data/fulltext_delete.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE ft_in_filter_minimum_should_match(num int, doc varchar);

```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)

### `CSV`

```
statement ok
COPY ft_in_filter_minimum_should_match FROM '/var/infinity/test_data/fulltext_delete.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)

### `Clean`

```

# Clean up
statement ok
```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)

### `copy`

```

# copy data from csv file
statement ok
```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)

### `csv`

```

# copy data from csv file
statement ok
```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)


## D

### `DELIMITER`

```
statement ok
COPY ft_in_filter_minimum_should_match FROM '/var/infinity/test_data/fulltext_delete.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS ft_in_filter_minimum_should_match;

```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)

### `data`

```

# copy data from csv file
statement ok
```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)

### `doc`

```
statement ok
CREATE TABLE ft_in_filter_minimum_should_match(num int, doc varchar);

```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS ft_in_filter_minimum_should_match;

```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)

### `error`

```

statement error
SELECT * FROM ft_in_filter_minimum_should_match WHERE filter_fulltext('doc', 'second text multiple', 'minimum_should_match=101%');
```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)


## F

### `FORMAT`

```
statement ok
COPY ft_in_filter_minimum_should_match FROM '/var/infinity/test_data/fulltext_delete.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)

### `FROM`

```
statement ok
COPY ft_in_filter_minimum_should_match FROM '/var/infinity/test_data/fulltext_delete.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)

### `FULLTEXT`

```
statement ok
CREATE INDEX ft_index ON ft_in_filter_minimum_should_match(doc) USING FULLTEXT;

```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)

### `file`

```

# copy data from csv file
statement ok
```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)

### `filter_fulltext`

```
query I
SELECT * FROM ft_in_filter_minimum_should_match WHERE filter_fulltext('doc', 'second text');
----
```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)

### `first`

```
----
1 first text
2 second text multiple
```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)

### `from`

```

# copy data from csv file
statement ok
```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)

### `ft_in_filter_minimum_should_match`

```
statement ok
DROP TABLE IF EXISTS ft_in_filter_minimum_should_match;

```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)

### `ft_index`

```
statement ok
CREATE INDEX ft_index ON ft_in_filter_minimum_should_match(doc) USING FULLTEXT;

```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)

### `fulltext_delete`

```
statement ok
COPY ft_in_filter_minimum_should_match FROM '/var/infinity/test_data/fulltext_delete.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)


## I

### `INDEX`

```
statement ok
CREATE INDEX ft_index ON ft_in_filter_minimum_should_match(doc) USING FULLTEXT;

```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)

### `INSERT`

```
statement ok
INSERT INTO ft_in_filter_minimum_should_match VALUES (4, 'another second text'), (5, 'another multiple');

```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)

### `INTO`

```
statement ok
INSERT INTO ft_in_filter_minimum_should_match VALUES (4, 'another second text'), (5, 'another multiple');

```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)

### `infinity`

```
statement ok
COPY ft_in_filter_minimum_should_match FROM '/var/infinity/test_data/fulltext_delete.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)

### `int`

```
statement ok
CREATE TABLE ft_in_filter_minimum_should_match(num int, doc varchar);

```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)


## M

### `many`

```
2 second text multiple
3 third text many words
4 another second text
```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)

### `minimum_should_match`

```
statement ok
DROP TABLE IF EXISTS ft_in_filter_minimum_should_match;

```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)

### `multiple`

```
statement ok
INSERT INTO ft_in_filter_minimum_should_match VALUES (4, 'another second text'), (5, 'another multiple');

```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)


## N

### `num`

```
statement ok
CREATE TABLE ft_in_filter_minimum_should_match(num int, doc varchar);

```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)


## Q

### `query`

```

query I
SELECT * FROM ft_in_filter_minimum_should_match;
```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)


## S

### `SELECT`

```
query I
SELECT * FROM ft_in_filter_minimum_should_match;
----
```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)

### `second`

```
statement ok
INSERT INTO ft_in_filter_minimum_should_match VALUES (4, 'another second text'), (5, 'another multiple');

```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)

### `statement`

```

statement ok
DROP TABLE IF EXISTS ft_in_filter_minimum_should_match;
```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS ft_in_filter_minimum_should_match;

```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)

### `test_data`

```
statement ok
COPY ft_in_filter_minimum_should_match FROM '/var/infinity/test_data/fulltext_delete.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)

### `text`

```
statement ok
COPY ft_in_filter_minimum_should_match FROM '/var/infinity/test_data/fulltext_delete.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)

### `third`

```
2 second text multiple
3 third text many words
4 another second text
```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)


## U

### `USING`

```
statement ok
CREATE INDEX ft_index ON ft_in_filter_minimum_should_match(doc) USING FULLTEXT;

```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)


## V

### `VALUES`

```
statement ok
INSERT INTO ft_in_filter_minimum_should_match VALUES (4, 'another second text'), (5, 'another multiple');

```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)

### `var`

```
statement ok
CREATE TABLE ft_in_filter_minimum_should_match(num int, doc varchar);

```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)

### `varchar`

```
statement ok
CREATE TABLE ft_in_filter_minimum_should_match(num int, doc varchar);

```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)


## W

### `WHERE`

```
query I
SELECT * FROM ft_in_filter_minimum_should_match WHERE filter_fulltext('doc', 'second text');
----
```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)

### `WITH`

```
statement ok
COPY ft_in_filter_minimum_should_match FROM '/var/infinity/test_data/fulltext_delete.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)

### `words`

```
2 second text multiple
3 third text many words
4 another second text
```

[↑ Back to docs](filter_fulltext_function_minimum_should_match_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
