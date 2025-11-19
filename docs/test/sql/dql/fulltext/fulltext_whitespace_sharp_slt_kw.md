# Keywords Index: fulltext_whitespace_sharp.slt

**Source:** `test/sql/dql/fulltext/fulltext_whitespace_sharp.slt`
**Total Keywords:** 33

---


## A

### `analyzer`

```
statement ok
CREATE INDEX ft_index ON ft_whitespace_sharp(doc) USING FULLTEXT WITH (analyzer = 'whitespace-#@$');

```

[↑ Back to docs](fulltext_whitespace_sharp_slt_docs.md)


## C

### `CREATE`

```
statement ok
CREATE TABLE ft_whitespace_sharp(num int, doc varchar DEFAULT 'default text');

```

[↑ Back to docs](fulltext_whitespace_sharp_slt_docs.md)

### `Clean`

```

# Clean up
statement ok
```

[↑ Back to docs](fulltext_whitespace_sharp_slt_docs.md)


## D

### `DEFAULT`

```
statement ok
CREATE TABLE ft_whitespace_sharp(num int, doc varchar DEFAULT 'default text');

```

[↑ Back to docs](fulltext_whitespace_sharp_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS ft_whitespace_sharp;

```

[↑ Back to docs](fulltext_whitespace_sharp_slt_docs.md)

### `default`

```
statement ok
CREATE TABLE ft_whitespace_sharp(num int, doc varchar DEFAULT 'default text');

```

[↑ Back to docs](fulltext_whitespace_sharp_slt_docs.md)

### `doc`

```
statement ok
CREATE TABLE ft_whitespace_sharp(num int, doc varchar DEFAULT 'default text');

```

[↑ Back to docs](fulltext_whitespace_sharp_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS ft_whitespace_sharp;

```

[↑ Back to docs](fulltext_whitespace_sharp_slt_docs.md)


## F

### `FROM`

```
query I
SELECT * FROM ft_whitespace_sharp;
----
```

[↑ Back to docs](fulltext_whitespace_sharp_slt_docs.md)

### `FULLTEXT`

```
statement ok
CREATE INDEX ft_index ON ft_whitespace_sharp(doc) USING FULLTEXT WITH (analyzer = 'whitespace-#@$');

```

[↑ Back to docs](fulltext_whitespace_sharp_slt_docs.md)

### `ft_index`

```
statement ok
CREATE INDEX ft_index ON ft_whitespace_sharp(doc) USING FULLTEXT WITH (analyzer = 'whitespace-#@$');

```

[↑ Back to docs](fulltext_whitespace_sharp_slt_docs.md)

### `ft_whitespace_sharp`

```
statement ok
DROP TABLE IF EXISTS ft_whitespace_sharp;

```

[↑ Back to docs](fulltext_whitespace_sharp_slt_docs.md)


## I

### `III`

```

query III
SELECT * FROM ft_whitespace_sharp SEARCH MATCH TEXT ('doc^4.5', '"01#01"^3.3', 'topn=10');
```

[↑ Back to docs](fulltext_whitespace_sharp_slt_docs.md)

### `INDEX`

```
statement ok
CREATE INDEX ft_index ON ft_whitespace_sharp(doc) USING FULLTEXT WITH (analyzer = 'whitespace-#@$');

```

[↑ Back to docs](fulltext_whitespace_sharp_slt_docs.md)

### `INSERT`

```
statement ok
INSERT INTO ft_whitespace_sharp VALUES (1, '2020-01-01#2023-01-01'), (2, '2023@01$01'), (3, '01 01#@2023'), (4);

```

[↑ Back to docs](fulltext_whitespace_sharp_slt_docs.md)

### `INTO`

```
statement ok
INSERT INTO ft_whitespace_sharp VALUES (1, '2020-01-01#2023-01-01'), (2, '2023@01$01'), (3, '01 01#@2023'), (4);

```

[↑ Back to docs](fulltext_whitespace_sharp_slt_docs.md)

### `int`

```
statement ok
CREATE TABLE ft_whitespace_sharp(num int, doc varchar DEFAULT 'default text');

```

[↑ Back to docs](fulltext_whitespace_sharp_slt_docs.md)


## M

### `MATCH`

```
query I
SELECT * FROM ft_whitespace_sharp SEARCH MATCH TEXT ('doc^4.5', '2023-01-01^5.0', 'topn=10');
----
```

[↑ Back to docs](fulltext_whitespace_sharp_slt_docs.md)


## N

### `num`

```
statement ok
CREATE TABLE ft_whitespace_sharp(num int, doc varchar DEFAULT 'default text');

```

[↑ Back to docs](fulltext_whitespace_sharp_slt_docs.md)


## Q

### `query`

```

query I
SELECT * FROM ft_whitespace_sharp;
```

[↑ Back to docs](fulltext_whitespace_sharp_slt_docs.md)


## R

### `rowsort`

```

query IV rowsort
SELECT * FROM ft_whitespace_sharp SEARCH MATCH TEXT ('doc^4.5', '2023^3.3', 'topn=10');
```

[↑ Back to docs](fulltext_whitespace_sharp_slt_docs.md)


## S

### `SEARCH`

```
query I
SELECT * FROM ft_whitespace_sharp SEARCH MATCH TEXT ('doc^4.5', '2023-01-01^5.0', 'topn=10');
----
```

[↑ Back to docs](fulltext_whitespace_sharp_slt_docs.md)

### `SELECT`

```
query I
SELECT * FROM ft_whitespace_sharp;
----
```

[↑ Back to docs](fulltext_whitespace_sharp_slt_docs.md)

### `statement`

```

statement ok
DROP TABLE IF EXISTS ft_whitespace_sharp;
```

[↑ Back to docs](fulltext_whitespace_sharp_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS ft_whitespace_sharp;

```

[↑ Back to docs](fulltext_whitespace_sharp_slt_docs.md)

### `TEXT`

```
statement ok
CREATE INDEX ft_index ON ft_whitespace_sharp(doc) USING FULLTEXT WITH (analyzer = 'whitespace-#@$');

```

[↑ Back to docs](fulltext_whitespace_sharp_slt_docs.md)

### `text`

```
statement ok
CREATE TABLE ft_whitespace_sharp(num int, doc varchar DEFAULT 'default text');

```

[↑ Back to docs](fulltext_whitespace_sharp_slt_docs.md)

### `topn`

```
query I
SELECT * FROM ft_whitespace_sharp SEARCH MATCH TEXT ('doc^4.5', '2023-01-01^5.0', 'topn=10');
----
```

[↑ Back to docs](fulltext_whitespace_sharp_slt_docs.md)


## U

### `USING`

```
statement ok
CREATE INDEX ft_index ON ft_whitespace_sharp(doc) USING FULLTEXT WITH (analyzer = 'whitespace-#@$');

```

[↑ Back to docs](fulltext_whitespace_sharp_slt_docs.md)


## V

### `VALUES`

```
statement ok
INSERT INTO ft_whitespace_sharp VALUES (1, '2020-01-01#2023-01-01'), (2, '2023@01$01'), (3, '01 01#@2023'), (4);

```

[↑ Back to docs](fulltext_whitespace_sharp_slt_docs.md)

### `varchar`

```
statement ok
CREATE TABLE ft_whitespace_sharp(num int, doc varchar DEFAULT 'default text');

```

[↑ Back to docs](fulltext_whitespace_sharp_slt_docs.md)


## W

### `WITH`

```
statement ok
CREATE INDEX ft_index ON ft_whitespace_sharp(doc) USING FULLTEXT WITH (analyzer = 'whitespace-#@$');

```

[↑ Back to docs](fulltext_whitespace_sharp_slt_docs.md)

### `whitespace`

```
statement ok
DROP TABLE IF EXISTS ft_whitespace_sharp;

```

[↑ Back to docs](fulltext_whitespace_sharp_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
