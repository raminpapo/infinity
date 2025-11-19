# Keywords Index: varchar.slt

**Source:** `test/sql/dql/type/varchar.slt`
**Total Keywords:** 55

---


## A

### `ABCDDDDD`

```
query XV
SELECT *, upper(c1) FROM test_varchar_filter where upper(c1) = 'ABCDDDDD';
----
```

[↑ Back to docs](varchar_slt_docs.md)

### `ABCDEFGHIJKLMN`

```
statement ok
INSERT INTO test_varchar_filter VALUES ('ABCDEFGHIJKLMN', 'ABCDEFGHIJKLMN', 10);

```

[↑ Back to docs](varchar_slt_docs.md)

### `abc`

```
statement ok
INSERT INTO test_varchar_filter VALUES ('abcddddd', 'abcddddd', 1), ('abcddddc', 'abcddddd', 2),
 ('abcdddde', 'abcddddd', 3), ('abcdddde...
```

[↑ Back to docs](varchar_slt_docs.md)

### `abcd`

```
statement ok
INSERT INTO test_varchar_filter VALUES ('abcddddd', 'abcddddd', 1), ('abcddddc', 'abcddddd', 2),
 ('abcdddde', 'abcddddd', 3), ('abcdddde...
```

[↑ Back to docs](varchar_slt_docs.md)

### `abcddddc`

```
statement ok
INSERT INTO test_varchar_filter VALUES ('abcddddd', 'abcddddd', 1), ('abcddddc', 'abcddddd', 2),
 ('abcdddde', 'abcddddd', 3), ('abcdddde...
```

[↑ Back to docs](varchar_slt_docs.md)

### `abcddddd`

```
statement ok
INSERT INTO test_varchar_filter VALUES ('abcddddd', 'abcddddd', 1), ('abcddddc', 'abcddddd', 2),
 ('abcdddde', 'abcddddd', 3), ('abcdddde...
```

[↑ Back to docs](varchar_slt_docs.md)

### `abcdddde`

```
INSERT INTO test_varchar_filter VALUES ('abcddddd', 'abcddddd', 1), ('abcddddc', 'abcddddd', 2),
 ('abcdddde', 'abcddddd', 3), ('abcdddde', 'abcdddde'...
```

[↑ Back to docs](varchar_slt_docs.md)


## C

### `CREATE`

```
statement ok
CREATE TABLE test_varchar_filter (c1 varchar, c2 varchar, c3 integer);

```

[↑ Back to docs](varchar_slt_docs.md)

### `cddddcba`

```
----
abcddddc abcddddd 2 cddddcba

```

[↑ Back to docs](varchar_slt_docs.md)

### `char_length`

```
query VI
SELECT *, char_length(c1) FROM test_varchar_filter where char_length(c1) = 8;
----
```

[↑ Back to docs](varchar_slt_docs.md)

### `char_position`

```
query XX
SELECT *, char_position(c1, 'abcd') FROM test_varchar_filter where char_position(c1, 'abcd')  = 1;
----
```

[↑ Back to docs](varchar_slt_docs.md)

### `com`

```
statement ok
INSERT INTO test_varchar_filter VALUES ('regex@regex.com', 'gmail@gmail.com', 6);

```

[↑ Back to docs](varchar_slt_docs.md)


## D

### `DROP`

```
statement ok
DROP TABLE IF EXISTS test_varchar_filter;

```

[↑ Back to docs](varchar_slt_docs.md)

### `ddddc`

```
statement ok
INSERT INTO test_varchar_filter VALUES ('abcddddd', 'abcddddd', 1), ('abcddddc', 'abcddddd', 2),
 ('abcdddde', 'abcddddd', 3), ('abcdddde...
```

[↑ Back to docs](varchar_slt_docs.md)

### `desc`

```
query V
SELECT * FROM test_varchar_filter ORDER BY c1 desc, c2;
----
```

[↑ Back to docs](varchar_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS test_varchar_filter;

```

[↑ Back to docs](varchar_slt_docs.md)


## F

### `FROM`

```
query I
SELECT * FROM test_varchar_filter where c1 = c2;
----
```

[↑ Back to docs](varchar_slt_docs.md)


## G

### `gmail`

```
statement ok
INSERT INTO test_varchar_filter VALUES ('regex@regex.com', 'gmail@gmail.com', 6);

```

[↑ Back to docs](varchar_slt_docs.md)


## I

### `III`

```

query III
SELECT * FROM test_varchar_filter where c1 < c2;
```

[↑ Back to docs](varchar_slt_docs.md)

### `INSERT`

```
statement ok
INSERT INTO test_varchar_filter VALUES ('abcddddd', 'abcddddd', 1), ('abcddddc', 'abcddddd', 2),
 ('abcdddde', 'abcddddd', 3), ('abcdddde...
```

[↑ Back to docs](varchar_slt_docs.md)

### `INTO`

```
statement ok
INSERT INTO test_varchar_filter VALUES ('abcddddd', 'abcddddd', 1), ('abcddddc', 'abcddddd', 2),
 ('abcdddde', 'abcddddd', 3), ('abcdddde...
```

[↑ Back to docs](varchar_slt_docs.md)

### `integer`

```
statement ok
CREATE TABLE test_varchar_filter (c1 varchar, c2 varchar, c3 integer);

```

[↑ Back to docs](varchar_slt_docs.md)


## L

### `lower`

```
query XVI
SELECT *, lower(c1) FROM test_varchar_filter where lower('ABCDDDDD') = c1;
----
```

[↑ Back to docs](varchar_slt_docs.md)

### `ltrim`

```
query XVII
SELECT *, ltrim(c1) FROM test_varchar_filter where ltrim(c1) = 'a b c';
----
```

[↑ Back to docs](varchar_slt_docs.md)


## M

### `md5`

```
query VIII
SELECT * FROM test_varchar_filter where md5(c1) = md5(c2);
----
```

[↑ Back to docs](varchar_slt_docs.md)

### `moc`

```
----
regex@regex.com gmail@gmail.com 6 moc.xeger@xeger
ABCDEFGHIJKLMN ABCDEFGHIJKLMN 10 NMLKJIHGFEDCBA
```

[↑ Back to docs](varchar_slt_docs.md)


## N

### `NMLKJIHGFEDCBA`

```
regex@regex.com gmail@gmail.com 6 moc.xeger@xeger
ABCDEFGHIJKLMN ABCDEFGHIJKLMN 10 NMLKJIHGFEDCBA

```

[↑ Back to docs](varchar_slt_docs.md)


## O

### `ORDER`

```
query V
SELECT * FROM test_varchar_filter ORDER BY c1 desc, c2;
----
```

[↑ Back to docs](varchar_slt_docs.md)


## Q

### `query`

```

query I
SELECT * FROM test_varchar_filter where c1 = c2;
```

[↑ Back to docs](varchar_slt_docs.md)


## R

### `regex`

```
statement ok
INSERT INTO test_varchar_filter VALUES ('regex@regex.com', 'gmail@gmail.com', 6);

```

[↑ Back to docs](varchar_slt_docs.md)

### `reverse`

```
query XXI
SELECT *, reverse(c1) FROM test_varchar_filter where c1 = 'abcddddc';
----
```

[↑ Back to docs](varchar_slt_docs.md)

### `rtrim`

```
query XVIII
SELECT *, rtrim(c1) FROM test_varchar_filter where rtrim(c1) = 'a b c';
----
```

[↑ Back to docs](varchar_slt_docs.md)


## S

### `SELECT`

```
query I
SELECT * FROM test_varchar_filter where c1 = c2;
----
```

[↑ Back to docs](varchar_slt_docs.md)

### `statement`

```
statement ok
DROP TABLE IF EXISTS test_varchar_filter;
```

[↑ Back to docs](varchar_slt_docs.md)

### `substring`

```
query XIII
SELECT *, substring(c1, 0, 4) FROM test_varchar_filter where substring(c1, 0, 4) = 'abcd';
----
```

[↑ Back to docs](varchar_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS test_varchar_filter;

```

[↑ Back to docs](varchar_slt_docs.md)

### `test_varchar_filter`

```
statement ok
DROP TABLE IF EXISTS test_varchar_filter;

```

[↑ Back to docs](varchar_slt_docs.md)

### `trim`

```
query XVII
SELECT *, ltrim(c1) FROM test_varchar_filter where ltrim(c1) = 'a b c';
----
```

[↑ Back to docs](varchar_slt_docs.md)

### `true`

```
----
abcdddde abcddddd 3 true
abcdddde abcdddde 4 true
```

[↑ Back to docs](varchar_slt_docs.md)


## U

### `upper`

```
query XV
SELECT *, upper(c1) FROM test_varchar_filter where upper(c1) = 'ABCDDDDD';
----
```

[↑ Back to docs](varchar_slt_docs.md)


## V

### `VALUES`

```
statement ok
INSERT INTO test_varchar_filter VALUES ('abcddddd', 'abcddddd', 1), ('abcddddc', 'abcddddd', 2),
 ('abcdddde', 'abcddddd', 3), ('abcdddde...
```

[↑ Back to docs](varchar_slt_docs.md)

### `VII`

```

query VII
SELECT * FROM test_varchar_filter where char_length(c1) = 3;
```

[↑ Back to docs](varchar_slt_docs.md)

### `VIII`

```

query VIII
SELECT * FROM test_varchar_filter where md5(c1) = md5(c2);
```

[↑ Back to docs](varchar_slt_docs.md)

### `varchar`

```
statement ok
DROP TABLE IF EXISTS test_varchar_filter;

```

[↑ Back to docs](varchar_slt_docs.md)


## W

### `where`

```
query I
SELECT * FROM test_varchar_filter where c1 = c2;
----
```

[↑ Back to docs](varchar_slt_docs.md)


## X

### `XII`

```

query XII
SELECT * FROM test_varchar_filter where regex(c1, '(\w+([-+.]\w+)*)@(\w+([-.]\w+)*)\.(\w+([-.]\w+)*)');
```

[↑ Back to docs](varchar_slt_docs.md)

### `XIII`

```

query XIII
SELECT *, substring(c1, 0, 4) FROM test_varchar_filter where substring(c1, 0, 4) = 'abcd';
```

[↑ Back to docs](varchar_slt_docs.md)

### `XIV`

```

query XIV
SELECT * FROM test_varchar_filter where substring(c1, 0, 0) = '';
```

[↑ Back to docs](varchar_slt_docs.md)

### `XIX`

```

query XIX
SELECT *, trim(c1) FROM test_varchar_filter where trim(c1) = 'a b c';
```

[↑ Back to docs](varchar_slt_docs.md)

### `XVI`

```

query XVI
SELECT *, lower(c1) FROM test_varchar_filter where lower('ABCDDDDD') = c1;
```

[↑ Back to docs](varchar_slt_docs.md)

### `XVII`

```

query XVII
SELECT *, ltrim(c1) FROM test_varchar_filter where ltrim(c1) = 'a b c';
```

[↑ Back to docs](varchar_slt_docs.md)

### `XVIII`

```

query XVIII
SELECT *, rtrim(c1) FROM test_varchar_filter where rtrim(c1) = 'a b c';
```

[↑ Back to docs](varchar_slt_docs.md)

### `XXI`

```

query XXI
SELECT *, reverse(c1) FROM test_varchar_filter where c1 = 'abcddddc';
```

[↑ Back to docs](varchar_slt_docs.md)

### `XXII`

```

query XXII
SELECT *, reverse(c1) FROM test_varchar_filter where char_length(c1) > 13;
```

[↑ Back to docs](varchar_slt_docs.md)

### `xeger`

```
----
regex@regex.com gmail@gmail.com 6 moc.xeger@xeger
ABCDEFGHIJKLMN ABCDEFGHIJKLMN 10 NMLKJIHGFEDCBA
```

[↑ Back to docs](varchar_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
