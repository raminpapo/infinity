# Keywords Index: rank_features.slt

**Source:** `test/sql/dql/fulltext/rank_features.slt`
**Total Keywords:** 46

---


## A

### `analyzer`

```
statement ok
CREATE INDEX index2 ON sqllogic_test_rankfeatures(tag) USING FULLTEXT WITH (analyzer=rankfeatures);

```

[↑ Back to docs](rank_features_slt_docs.md)


## C

### `CREATE`

```
statement ok
CREATE TABLE sqllogic_test_rankfeatures(id varchar DEFAULT '', content varchar DEFAULT '', tag varchar DEFAULT '');

```

[↑ Back to docs](rank_features_slt_docs.md)

### `Clean`

```

# Clean up
statement ok
```

[↑ Back to docs](rank_features_slt_docs.md)

### `content`

```
statement ok
CREATE TABLE sqllogic_test_rankfeatures(id varchar DEFAULT '', content varchar DEFAULT '', tag varchar DEFAULT '');

```

[↑ Back to docs](rank_features_slt_docs.md)


## D

### `DEFAULT`

```
statement ok
CREATE TABLE sqllogic_test_rankfeatures(id varchar DEFAULT '', content varchar DEFAULT '', tag varchar DEFAULT '');

```

[↑ Back to docs](rank_features_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_rankfeatures;

```

[↑ Back to docs](rank_features_slt_docs.md)

### `description`

```
# name: test/sql/dql/rankfeatures.slt
# description: Test rankfeatures search
# group: [dql]
```

[↑ Back to docs](rank_features_slt_docs.md)

### `dql`

```
# name: test/sql/dql/rankfeatures.slt
# description: Test rankfeatures search
```

[↑ Back to docs](rank_features_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_rankfeatures;

```

[↑ Back to docs](rank_features_slt_docs.md)


## F

### `FROM`

```
query TTI
SELECT id, SCORE() FROM sqllogic_test_rankfeatures SEARCH MATCH TEXT ('content', 'hello world', 'topn=10');
----
```

[↑ Back to docs](rank_features_slt_docs.md)

### `FULLTEXT`

```
statement ok
CREATE INDEX index1 ON sqllogic_test_rankfeatures(content) USING FULLTEXT;

```

[↑ Back to docs](rank_features_slt_docs.md)


## G

### `group`

```
# description: Test rankfeatures search
# group: [dql]

```

[↑ Back to docs](rank_features_slt_docs.md)


## H

### `hello`

```
query I
INSERT INTO sqllogic_test_rankfeatures VALUES ('2024','hello world','[{"Tag1":1},{"Tag2":2}]');
----
```

[↑ Back to docs](rank_features_slt_docs.md)


## I

### `INDEX`

```
statement ok
CREATE INDEX index1 ON sqllogic_test_rankfeatures(content) USING FULLTEXT;

```

[↑ Back to docs](rank_features_slt_docs.md)

### `INSERT`

```
query I
INSERT INTO sqllogic_test_rankfeatures VALUES ('2024','hello world','[{"Tag1":1},{"Tag2":2}]');
----
```

[↑ Back to docs](rank_features_slt_docs.md)

### `INTO`

```
query I
INSERT INTO sqllogic_test_rankfeatures VALUES ('2024','hello world','[{"Tag1":1},{"Tag2":2}]');
----
```

[↑ Back to docs](rank_features_slt_docs.md)

### `index1`

```
statement ok
CREATE INDEX index1 ON sqllogic_test_rankfeatures(content) USING FULLTEXT;

```

[↑ Back to docs](rank_features_slt_docs.md)

### `index2`

```
statement ok
CREATE INDEX index2 ON sqllogic_test_rankfeatures(tag) USING FULLTEXT WITH (analyzer=rankfeatures);

```

[↑ Back to docs](rank_features_slt_docs.md)


## M

### `MATCH`

```
query TTI
SELECT id, SCORE() FROM sqllogic_test_rankfeatures SEARCH MATCH TEXT ('content', 'hello world', 'topn=10');
----
```

[↑ Back to docs](rank_features_slt_docs.md)


## N

### `name`

```
# name: test/sql/dql/rankfeatures.slt
# description: Test rankfeatures search
```

[↑ Back to docs](rank_features_slt_docs.md)


## Q

### `query`

```

query I
INSERT INTO sqllogic_test_rankfeatures VALUES ('2024','hello world','[{"Tag1":1},{"Tag2":2}]');
```

[↑ Back to docs](rank_features_slt_docs.md)


## R

### `rank_features`

```
query TTI
SELECT id, SCORE() FROM sqllogic_test_rankfeatures SEARCH MATCH TEXT ('content', 'hello world', 'rank_features=tag^Tag1^1.0,tag^Tag2^2.0;top...
```

[↑ Back to docs](rank_features_slt_docs.md)

### `rankfeatures`

```
# name: test/sql/dql/rankfeatures.slt
# description: Test rankfeatures search
```

[↑ Back to docs](rank_features_slt_docs.md)


## S

### `SCORE`

```
query TTI
SELECT id, SCORE() FROM sqllogic_test_rankfeatures SEARCH MATCH TEXT ('content', 'hello world', 'topn=10');
----
```

[↑ Back to docs](rank_features_slt_docs.md)

### `SEARCH`

```
query TTI
SELECT id, SCORE() FROM sqllogic_test_rankfeatures SEARCH MATCH TEXT ('content', 'hello world', 'topn=10');
----
```

[↑ Back to docs](rank_features_slt_docs.md)

### `SELECT`

```
query TTI
SELECT id, SCORE() FROM sqllogic_test_rankfeatures SEARCH MATCH TEXT ('content', 'hello world', 'topn=10');
----
```

[↑ Back to docs](rank_features_slt_docs.md)

### `search`

```
# name: test/sql/dql/rankfeatures.slt
# description: Test rankfeatures search
# group: [dql]
```

[↑ Back to docs](rank_features_slt_docs.md)

### `slt`

```
# name: test/sql/dql/rankfeatures.slt
# description: Test rankfeatures search
```

[↑ Back to docs](rank_features_slt_docs.md)

### `sql`

```
# name: test/sql/dql/rankfeatures.slt
# description: Test rankfeatures search
```

[↑ Back to docs](rank_features_slt_docs.md)

### `sqllogic_test_rankfeatures`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_rankfeatures;

```

[↑ Back to docs](rank_features_slt_docs.md)

### `statement`

```

statement ok
DROP TABLE IF EXISTS sqllogic_test_rankfeatures;
```

[↑ Back to docs](rank_features_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS sqllogic_test_rankfeatures;

```

[↑ Back to docs](rank_features_slt_docs.md)

### `TEXT`

```
statement ok
CREATE INDEX index1 ON sqllogic_test_rankfeatures(content) USING FULLTEXT;

```

[↑ Back to docs](rank_features_slt_docs.md)

### `TTI`

```

query TTI
SELECT id, SCORE() FROM sqllogic_test_rankfeatures SEARCH MATCH TEXT ('content', 'hello world', 'topn=10');
```

[↑ Back to docs](rank_features_slt_docs.md)

### `Tag1`

```
query I
INSERT INTO sqllogic_test_rankfeatures VALUES ('2024','hello world','[{"Tag1":1},{"Tag2":2}]');
----
```

[↑ Back to docs](rank_features_slt_docs.md)

### `Tag2`

```
query I
INSERT INTO sqllogic_test_rankfeatures VALUES ('2024','hello world','[{"Tag1":1},{"Tag2":2}]');
----
```

[↑ Back to docs](rank_features_slt_docs.md)

### `Tag3`

```
query I
INSERT INTO sqllogic_test_rankfeatures VALUES ('2026','hello world','[{"Tag2":3},{"Tag3":4}]');
----
```

[↑ Back to docs](rank_features_slt_docs.md)

### `Test`

```
# name: test/sql/dql/rankfeatures.slt
# description: Test rankfeatures search
# group: [dql]
```

[↑ Back to docs](rank_features_slt_docs.md)

### `tag`

```
statement ok
CREATE TABLE sqllogic_test_rankfeatures(id varchar DEFAULT '', content varchar DEFAULT '', tag varchar DEFAULT '');

```

[↑ Back to docs](rank_features_slt_docs.md)

### `test`

```
# name: test/sql/dql/rankfeatures.slt
# description: Test rankfeatures search
```

[↑ Back to docs](rank_features_slt_docs.md)

### `topn`

```
query TTI
SELECT id, SCORE() FROM sqllogic_test_rankfeatures SEARCH MATCH TEXT ('content', 'hello world', 'topn=10');
----
```

[↑ Back to docs](rank_features_slt_docs.md)


## U

### `USING`

```
statement ok
CREATE INDEX index1 ON sqllogic_test_rankfeatures(content) USING FULLTEXT;

```

[↑ Back to docs](rank_features_slt_docs.md)


## V

### `VALUES`

```
query I
INSERT INTO sqllogic_test_rankfeatures VALUES ('2024','hello world','[{"Tag1":1},{"Tag2":2}]');
----
```

[↑ Back to docs](rank_features_slt_docs.md)

### `varchar`

```
statement ok
CREATE TABLE sqllogic_test_rankfeatures(id varchar DEFAULT '', content varchar DEFAULT '', tag varchar DEFAULT '');

```

[↑ Back to docs](rank_features_slt_docs.md)


## W

### `WITH`

```
statement ok
CREATE INDEX index2 ON sqllogic_test_rankfeatures(tag) USING FULLTEXT WITH (analyzer=rankfeatures);

```

[↑ Back to docs](rank_features_slt_docs.md)

### `world`

```
query I
INSERT INTO sqllogic_test_rankfeatures VALUES ('2024','hello world','[{"Tag1":1},{"Tag2":2}]');
----
```

[↑ Back to docs](rank_features_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
