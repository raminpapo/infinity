# Keywords Index: filter_fulltext_function.slt

**Source:** `test/sql/dql/filter/filter_fulltext_function.slt`
**Total Keywords:** 74

---


## A

### `AND`

```
query I
EXPLAIN SELECT * FROM ft_in_filter WHERE filter_fulltext('doc', 'first OR second') AND (num < 2 OR num > 2);
----
```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)


## B

### `BigInt`

```
-> FILTER (3)
   - filter: (CAST(num (#0) AS BigInt) < 2) OR (CAST(num (#0) AS BigInt) > 2)
   - output columns: [num, __rowid]
```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `block_max`

```
query I
SELECT * FROM ft_in_filter WHERE filter_fulltext('doc', 'second', 'block_max=false');
----
```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)


## C

### `CAST`

```
-> FILTER (3)
   - filter: (CAST(num (#0) AS BigInt) < 2) OR (CAST(num (#0) AS BigInt) > 2)
   - output columns: [num, __rowid]
```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `CONFIG`

```
statement ok
SET CONFIG result_cache "off";

```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `COPY`

```
statement ok
COPY ft_in_filter FROM '/var/infinity/test_data/fulltext_delete.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE ft_in_filter(num int, doc varchar);

```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `CSV`

```
statement ok
COPY ft_in_filter FROM '/var/infinity/test_data/fulltext_delete.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `Clean`

```

# Clean up
statement ok
```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `columns`

```
   - filter: FILTER_FULLTEXT('doc', 'second', 'block_max=false')
   - output_columns: [__rowid]

```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `copy`

```

# copy data from csv file
statement ok
```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `csv`

```

# copy data from csv file
statement ok
```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)


## D

### `DELIMITER`

```
statement ok
COPY ft_in_filter FROM '/var/infinity/test_data/fulltext_delete.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS ft_in_filter;

```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `data`

```

# copy data from csv file
statement ok
```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `default_db`

```
-> INDEX SCAN (6)
   - table name: ft_in_filter(default_db.ft_in_filter)
   - table index: #1
```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `doc`

```
statement ok
CREATE TABLE ft_in_filter(num int, doc varchar);

```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS ft_in_filter;

```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `EXPLAIN`

```
query I
EXPLAIN SELECT * FROM ft_in_filter WHERE filter_fulltext('doc', 'second', 'block_max=false');
----
```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `error`

```

# error option: topn
statement error
```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `expressions`

```
 - table index: #4
 - expressions: [num (#0), doc (#1)]
-> INDEX SCAN (6)
```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)


## F

### `FILTER`

```
   - table index: #1
   - filter: FILTER_FULLTEXT('doc', 'second', 'block_max=false')
   - output_columns: [__rowid]
```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `FILTER_FULLTEXT`

```
   - table index: #1
   - filter: FILTER_FULLTEXT('doc', 'second', 'block_max=false')
   - output_columns: [__rowid]
```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `FORMAT`

```
statement ok
COPY ft_in_filter FROM '/var/infinity/test_data/fulltext_delete.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `FROM`

```
statement ok
COPY ft_in_filter FROM '/var/infinity/test_data/fulltext_delete.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `FULLTEXT`

```
statement ok
CREATE INDEX ft_index ON ft_in_filter(doc) USING FULLTEXT;

```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `false`

```
query I
SELECT * FROM ft_in_filter WHERE filter_fulltext('doc', 'second', 'block_max=false');
----
```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `file`

```

# copy data from csv file
statement ok
```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `filter`

```
statement ok
DROP TABLE IF EXISTS ft_in_filter;

```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `filter_fulltext`

```
statement error
SELECT * FROM ft_in_filter WHERE filter_fulltext('doc', 'text', 'topn=33');

```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `filter_text`

```
query I
SELECT * FROM ft_in_filter WHERE filter_text('doc', 'second', 'block_max=false');
----
```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `first`

```
----
1 first text
2 second text multiple
```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `from`

```

# copy data from csv file
statement ok
```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `ft_in_filter`

```
statement ok
DROP TABLE IF EXISTS ft_in_filter;

```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `ft_index`

```
statement ok
CREATE INDEX ft_index ON ft_in_filter(doc) USING FULLTEXT;

```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `fulltext_delete`

```
statement ok
COPY ft_in_filter FROM '/var/infinity/test_data/fulltext_delete.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)


## I

### `INDEX`

```
statement ok
CREATE INDEX ft_index ON ft_in_filter(doc) USING FULLTEXT;

```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `iii`

```
statement ok
CREATE INDEX iii ON ft_in_filter(num);

```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `index`

```
statement ok
CREATE INDEX ft_index ON ft_in_filter(doc) USING FULLTEXT;

```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `indexes`

```
query I
SELECT * FROM ft_in_filter SEARCH MATCH TEXT('doc', 'first second third', WHERE filter_text('doc', 'second', 'indexes=ft_index') OR num > 2);
...
```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `infinity`

```
statement ok
COPY ft_in_filter FROM '/var/infinity/test_data/fulltext_delete.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `int`

```
statement ok
CREATE TABLE ft_in_filter(num int, doc varchar);

```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)


## M

### `MATCH`

```
query I
SELECT * FROM ft_in_filter SEARCH MATCH TEXT('doc', 'first second third', WHERE filter_text('doc', 'second') OR num > 2);
----
```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `many`

```
2 second text multiple
3 third text many words

```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `multiple`

```
1 first text
2 second text multiple
3 third text many words
```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)


## N

### `name`

```
-> INDEX SCAN (6)
   - table name: ft_in_filter(default_db.ft_in_filter)
   - table index: #1
```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `num`

```
statement ok
CREATE TABLE ft_in_filter(num int, doc varchar);

```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)


## O

### `off`

```
statement ok
SET CONFIG result_cache "off";

```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `option`

```

# error option: topn
statement error
```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `output`

```
   - filter: FILTER_FULLTEXT('doc', 'second', 'block_max=false')
   - output_columns: [__rowid]

```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `output_columns`

```
   - filter: FILTER_FULLTEXT('doc', 'second', 'block_max=false')
   - output_columns: [__rowid]

```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)


## P

### `PROJECT`

```
----
PROJECT (4)
 - table index: #4
```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)


## Q

### `query`

```

query I
SELECT * FROM ft_in_filter;
```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)


## R

### `result_cache`

```
statement ok
SET CONFIG result_cache "off";

```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)


## S

### `SCAN`

```
 - expressions: [num (#0), doc (#1)]
-> INDEX SCAN (6)
   - table name: ft_in_filter(default_db.ft_in_filter)
```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `SEARCH`

```
query I
SELECT * FROM ft_in_filter SEARCH MATCH TEXT('doc', 'first second third', WHERE filter_text('doc', 'second') OR num > 2);
----
```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `SELECT`

```
query I
SELECT * FROM ft_in_filter;
----
```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `SET`

```
statement ok
SET CONFIG result_cache "off";

```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `second`

```
1 first text
2 second text multiple
3 third text many words
```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `statement`

```
statement ok
SET CONFIG result_cache "off";
```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS ft_in_filter;

```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `TEXT`

```
statement ok
CREATE INDEX ft_index ON ft_in_filter(doc) USING FULLTEXT;

```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `table`

```
PROJECT (4)
 - table index: #4
 - expressions: [num (#0), doc (#1)]
```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `test_data`

```
statement ok
COPY ft_in_filter FROM '/var/infinity/test_data/fulltext_delete.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `text`

```
statement ok
COPY ft_in_filter FROM '/var/infinity/test_data/fulltext_delete.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `third`

```
2 second text multiple
3 third text many words

```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `topn`

```

# error option: topn
statement error
```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `true`

```
false false
true true
false true
```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)


## U

### `USING`

```
statement ok
CREATE INDEX ft_index ON ft_in_filter(doc) USING FULLTEXT;

```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)


## V

### `var`

```
statement ok
CREATE TABLE ft_in_filter(num int, doc varchar);

```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `varchar`

```
statement ok
CREATE TABLE ft_in_filter(num int, doc varchar);

```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)


## W

### `WHERE`

```
statement error
SELECT * FROM ft_in_filter WHERE filter_fulltext('doc', 'text', 'topn=33');

```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `WITH`

```
statement ok
COPY ft_in_filter FROM '/var/infinity/test_data/fulltext_delete.csv' WITH ( DELIMITER '\t', FORMAT CSV );

```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)

### `words`

```
2 second text multiple
3 third text many words

```

[↑ Back to docs](filter_fulltext_function_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
