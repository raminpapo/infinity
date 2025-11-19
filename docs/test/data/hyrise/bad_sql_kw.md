# Keywords Index: bad.sql

**Source:** `test/data/hyrise/bad.sql`
**Total Keywords:** 104

---


## A

### `AND`

```
!INSERT INTO test_table VALUESd (1, 2, 'test');
!SELECT * FROM t WHERE a = ? AND b = ?;gibberish;
!SHOW COLUMNS;
```

[↑ Back to docs](bad_sql_docs.md)

### `ANYTHING`

```
!SELECT * FROM t WHERE a = DATE '2000-01-01' + INTERVAL 'DAYS';
!SELECT * FROM t WHERE a = DATE '2000-01-01' + INTERVAL '1' ANYTHING;
!SELECT * FROM t...
```

[↑ Back to docs](bad_sql_docs.md)

### `a_column`

```
!SELECT * FROM test WHERE val = 2 NOWAIT FOR UPDATE;
!CREATE TABLE a_table (a_column INT PRIMARY KEY NULL);
!CREATE TABLE a_table (a_column INT NULL P...
```

[↑ Back to docs](bad_sql_docs.md)

### `a_table`

```
!SELECT * FROM test WHERE val = 2 NOWAIT FOR UPDATE;
!CREATE TABLE a_table (a_column INT PRIMARY KEY NULL);
!CREATE TABLE a_table (a_column INT NULL P...
```

[↑ Back to docs](bad_sql_docs.md)

### `anystring`

```
!SELECT 9223372036854775808; # Out of int64_t range
!SELECT * FROM t WHERE a = DATE 'anystring';
!SELECT * FROM t WHERE a = DATE '1996-12-310';
```

[↑ Back to docs](bad_sql_docs.md)

### `are`

```
# This file contains a list of strings that are NOT valid SQL queries.
# Each line contains a single SQL query.
```

[↑ Back to docs](bad_sql_docs.md)

### `asdf`

```
!SELECT * FROM t WHERE a = DATE '19960-12-31';
!SELECT * FROM t WHERE a = DATE 'asdf-gh-jkl';
!SELECT * FROM t WHERE a = DATE '2000-01-01' + INTERVAL ...
```

[↑ Back to docs](bad_sql_docs.md)


## B

### `BEGIN`

```
!WITH a AS (SELECT ) b AS (SELECT ) SELECT 1; # Missing comma between WITH descriptions
!BEGIN TRANSACTION transName; # Transaction naming is currentl...
```

[↑ Back to docs](bad_sql_docs.md)

### `between`

```
!WITH a AS (WITH b AS (SELECT 1) SELECT 1) SELECT 1; # We do not support nested WITH clauses
!WITH a AS (SELECT ) b AS (SELECT ) SELECT 1; # Missing c...
```

[↑ Back to docs](bad_sql_docs.md)


## C

### `COLUMNS`

```
!SELECT * FROM t WHERE a = ? AND b = ?;gibberish;
!SHOW COLUMNS;
!DESCRIBE;
```

[↑ Back to docs](bad_sql_docs.md)

### `COPY`

```
!DESCRIBE;
!COPY;
!COPY students;
```

[↑ Back to docs](bad_sql_docs.md)

### `CREATE`

```
!gibberish;
!CREATE TABLE "table" FROM TBL FILE 'students.tbl';gibberish
!CREATE TABLE "table" FROM TBL FILE 'students.tbl';1
```

[↑ Back to docs](bad_sql_docs.md)

### `char`

```
# Each line contains a single SQL query.
# Each line starts with a '!' char to indicate that parsing should fail.
!
```

[↑ Back to docs](bad_sql_docs.md)

### `clauses`

```
!WITH a AS (SELECT ) SELECT 1;
!WITH a AS (WITH b AS (SELECT 1) SELECT 1) SELECT 1; # We do not support nested WITH clauses
!WITH a AS (SELECT ) b AS ...
```

[↑ Back to docs](bad_sql_docs.md)

### `comma`

```
!WITH a AS (WITH b AS (SELECT 1) SELECT 1) SELECT 1; # We do not support nested WITH clauses
!WITH a AS (SELECT ) b AS (SELECT ) SELECT 1; # Missing c...
```

[↑ Back to docs](bad_sql_docs.md)

### `contains`

```
# This file contains a list of strings that are NOT valid SQL queries.
# Each line contains a single SQL query.
```

[↑ Back to docs](bad_sql_docs.md)

### `currently`

```
!WITH a AS (SELECT ) b AS (SELECT ) SELECT 1; # Missing comma between WITH descriptions
!BEGIN TRANSACTION transName; # Transaction naming is currentl...
```

[↑ Back to docs](bad_sql_docs.md)


## D

### `DATE`

```
!SELECT 9223372036854775808; # Out of int64_t range
!SELECT * FROM t WHERE a = DATE 'anystring';
!SELECT * FROM t WHERE a = DATE '1996-12-310';
```

[↑ Back to docs](bad_sql_docs.md)

### `DAY`

```
!SELECT * FROM t WHERE a = DATE '2000-01-01' + INTERVAL 30;
!SELECT * FROM t WHERE a = DATE '2000-01-01' + INTERVAL 30 DAYS;
!SELECT * FROM t WHERE a ...
```

[↑ Back to docs](bad_sql_docs.md)

### `DAYS`

```
!SELECT * FROM t WHERE a = DATE '2000-01-01' + INTERVAL 30;
!SELECT * FROM t WHERE a = DATE '2000-01-01' + INTERVAL 30 DAYS;
!SELECT * FROM t WHERE a ...
```

[↑ Back to docs](bad_sql_docs.md)

### `DESCRIBE`

```
!SHOW COLUMNS;
!DESCRIBE;
!COPY;
```

[↑ Back to docs](bad_sql_docs.md)

### `DROP`

```
# implementation details.
!DROP INDEX myindex ON mytable;
!SELECT * FROM test WHERE val = 2 FOR KEY UPDATE;
```

[↑ Back to docs](bad_sql_docs.md)

### `descriptions`

```
!WITH a AS (WITH b AS (SELECT 1) SELECT 1) SELECT 1; # We do not support nested WITH clauses
!WITH a AS (SELECT ) b AS (SELECT ) SELECT 1; # Missing c...
```

[↑ Back to docs](bad_sql_docs.md)

### `details`

```
# ON is not supported by postgres. We follow postgres here since the sql-92 standard does not specify index
# implementation details.
!DROP INDEX myin...
```

[↑ Back to docs](bad_sql_docs.md)

### `does`

```
!SELECT * FROM t WHERE a = DATE '2000-01-01' + INTERVAL '3.3 DAYS';
# ON is not supported by postgres. We follow postgres here since the sql-92 standa...
```

[↑ Back to docs](bad_sql_docs.md)


## E

### `Each`

```
# This file contains a list of strings that are NOT valid SQL queries.
# Each line contains a single SQL query.
# Each line starts with a '!' char to ...
```

[↑ Back to docs](bad_sql_docs.md)

### `eggs`

```
!COPY students TO 'students_file' WITH FORMAT XYZ;
!select a + 2 as b(spam, eggs) from B;
!WITH a AS SELECT 1 SELECT 1;
```

[↑ Back to docs](bad_sql_docs.md)


## F

### `FILE`

```
!gibberish;
!CREATE TABLE "table" FROM TBL FILE 'students.tbl';gibberish
!CREATE TABLE "table" FROM TBL FILE 'students.tbl';1
```

[↑ Back to docs](bad_sql_docs.md)

### `FOR`

```
!COPY students;
!COPY students FROM 'students_file' WITH FORMAT XYZ;
!COPY students TO 'students_file' WITH FORMAT XYZ;
```

[↑ Back to docs](bad_sql_docs.md)

### `FORMAT`

```
!COPY students;
!COPY students FROM 'students_file' WITH FORMAT XYZ;
!COPY students TO 'students_file' WITH FORMAT XYZ;
```

[↑ Back to docs](bad_sql_docs.md)

### `FROM`

```
!gibberish;
!CREATE TABLE "table" FROM TBL FILE 'students.tbl';gibberish
!CREATE TABLE "table" FROM TBL FILE 'students.tbl';1
```

[↑ Back to docs](bad_sql_docs.md)

### `fail`

```
# Each line contains a single SQL query.
# Each line starts with a '!' char to indicate that parsing should fail.
!
```

[↑ Back to docs](bad_sql_docs.md)

### `file`

```
# This file contains a list of strings that are NOT valid SQL queries.
# Each line contains a single SQL query.
```

[↑ Back to docs](bad_sql_docs.md)

### `follow`

```
!SELECT * FROM t WHERE a = DATE '2000-01-01' + INTERVAL '3.3 DAYS';
# ON is not supported by postgres. We follow postgres here since the sql-92 standa...
```

[↑ Back to docs](bad_sql_docs.md)

### `from`

```
!COPY students TO 'students_file' WITH FORMAT XYZ;
!select a + 2 as b(spam, eggs) from B;
!WITH a AS SELECT 1 SELECT 1;
```

[↑ Back to docs](bad_sql_docs.md)


## G

### `gibberish`

```
!1
!gibberish;
!CREATE TABLE "table" FROM TBL FILE 'students.tbl';gibberish
```

[↑ Back to docs](bad_sql_docs.md)


## H

### `here`

```
!SELECT * FROM t WHERE a = DATE '2000-01-01' + INTERVAL '3.3 DAYS';
# ON is not supported by postgres. We follow postgres here since the sql-92 standa...
```

[↑ Back to docs](bad_sql_docs.md)


## I

### `INDEX`

```
# implementation details.
!DROP INDEX myindex ON mytable;
!SELECT * FROM test WHERE val = 2 FOR KEY UPDATE;
```

[↑ Back to docs](bad_sql_docs.md)

### `INSERT`

```
!CREATE TABLE "table" FROM TBL FILE 'students.tbl';1
!INSERT INTO test_table VALUESd (1, 2, 'test');
!SELECT * FROM t WHERE a = ? AND b = ?;gibberish;
```

[↑ Back to docs](bad_sql_docs.md)

### `INT`

```
!CREATE TABLE "table" FROM TBL FILE 'students.tbl';1
!INSERT INTO test_table VALUESd (1, 2, 'test');
!SELECT * FROM t WHERE a = ? AND b = ?;gibberish;
```

[↑ Back to docs](bad_sql_docs.md)

### `INTERVAL`

```
!SELECT * FROM t WHERE a = DATE 'asdf-gh-jkl';
!SELECT * FROM t WHERE a = DATE '2000-01-01' + INTERVAL 30;
!SELECT * FROM t WHERE a = DATE '2000-01-01...
```

[↑ Back to docs](bad_sql_docs.md)

### `INTO`

```
!CREATE TABLE "table" FROM TBL FILE 'students.tbl';1
!INSERT INTO test_table VALUESd (1, 2, 'test');
!SELECT * FROM t WHERE a = ? AND b = ?;gibberish;
```

[↑ Back to docs](bad_sql_docs.md)

### `implementation`

```
# ON is not supported by postgres. We follow postgres here since the sql-92 standard does not specify index
# implementation details.
!DROP INDEX myin...
```

[↑ Back to docs](bad_sql_docs.md)

### `index`

```
!SELECT * FROM t WHERE a = DATE '2000-01-01' + INTERVAL '3.3 DAYS';
# ON is not supported by postgres. We follow postgres here since the sql-92 standa...
```

[↑ Back to docs](bad_sql_docs.md)

### `indicate`

```
# Each line contains a single SQL query.
# Each line starts with a '!' char to indicate that parsing should fail.
!
```

[↑ Back to docs](bad_sql_docs.md)

### `int64_t`

```
!BEGIN TRANSACTION transName; # Transaction naming is currently not supported
!SELECT -9223372036854775809; # Out of int64_t range
!SELECT 92233720368...
```

[↑ Back to docs](bad_sql_docs.md)


## J

### `jkl`

```
!SELECT * FROM t WHERE a = DATE '19960-12-31';
!SELECT * FROM t WHERE a = DATE 'asdf-gh-jkl';
!SELECT * FROM t WHERE a = DATE '2000-01-01' + INTERVAL ...
```

[↑ Back to docs](bad_sql_docs.md)


## K

### `KEY`

```
!DROP INDEX myindex ON mytable;
!SELECT * FROM test WHERE val = 2 FOR KEY UPDATE;
!SELECT * FROM test WHERE val = 2 FOR SHARE test1;
```

[↑ Back to docs](bad_sql_docs.md)


## L

### `line`

```
# This file contains a list of strings that are NOT valid SQL queries.
# Each line contains a single SQL query.
# Each line starts with a '!' char to ...
```

[↑ Back to docs](bad_sql_docs.md)

### `list`

```
# This file contains a list of strings that are NOT valid SQL queries.
# Each line contains a single SQL query.
```

[↑ Back to docs](bad_sql_docs.md)


## M

### `Missing`

```
!WITH a AS (WITH b AS (SELECT 1) SELECT 1) SELECT 1; # We do not support nested WITH clauses
!WITH a AS (SELECT ) b AS (SELECT ) SELECT 1; # Missing c...
```

[↑ Back to docs](bad_sql_docs.md)

### `myindex`

```
# implementation details.
!DROP INDEX myindex ON mytable;
!SELECT * FROM test WHERE val = 2 FOR KEY UPDATE;
```

[↑ Back to docs](bad_sql_docs.md)

### `mytable`

```
# implementation details.
!DROP INDEX myindex ON mytable;
!SELECT * FROM test WHERE val = 2 FOR KEY UPDATE;
```

[↑ Back to docs](bad_sql_docs.md)


## N

### `NOT`

```
# This file contains a list of strings that are NOT valid SQL queries.
# Each line contains a single SQL query.
```

[↑ Back to docs](bad_sql_docs.md)

### `NOWAIT`

```
!SELECT * FROM test WHERE val = 2 FOR NO KEY SHARE;
!SELECT * FROM test WHERE val = 2 NOWAIT FOR UPDATE;
!CREATE TABLE a_table (a_column INT PRIMARY K...
```

[↑ Back to docs](bad_sql_docs.md)

### `NULL`

```
!SELECT * FROM test WHERE val = 2 NOWAIT FOR UPDATE;
!CREATE TABLE a_table (a_column INT PRIMARY KEY NULL);
!CREATE TABLE a_table (a_column INT NULL P...
```

[↑ Back to docs](bad_sql_docs.md)

### `naming`

```
!WITH a AS (SELECT ) b AS (SELECT ) SELECT 1; # Missing comma between WITH descriptions
!BEGIN TRANSACTION transName; # Transaction naming is currentl...
```

[↑ Back to docs](bad_sql_docs.md)

### `nested`

```
!WITH a AS (SELECT ) SELECT 1;
!WITH a AS (WITH b AS (SELECT 1) SELECT 1) SELECT 1; # We do not support nested WITH clauses
!WITH a AS (SELECT ) b AS ...
```

[↑ Back to docs](bad_sql_docs.md)

### `not`

```
!WITH a AS (SELECT ) SELECT 1;
!WITH a AS (WITH b AS (SELECT 1) SELECT 1) SELECT 1; # We do not support nested WITH clauses
!WITH a AS (SELECT ) b AS ...
```

[↑ Back to docs](bad_sql_docs.md)


## O

### `Out`

```
!BEGIN TRANSACTION transName; # Transaction naming is currently not supported
!SELECT -9223372036854775809; # Out of int64_t range
!SELECT 92233720368...
```

[↑ Back to docs](bad_sql_docs.md)


## P

### `PRIMARY`

```
!SELECT * FROM test WHERE val = 2 NOWAIT FOR UPDATE;
!CREATE TABLE a_table (a_column INT PRIMARY KEY NULL);
!CREATE TABLE a_table (a_column INT NULL P...
```

[↑ Back to docs](bad_sql_docs.md)

### `parsing`

```
# Each line contains a single SQL query.
# Each line starts with a '!' char to indicate that parsing should fail.
!
```

[↑ Back to docs](bad_sql_docs.md)

### `postgres`

```
!SELECT * FROM t WHERE a = DATE '2000-01-01' + INTERVAL '3.3 DAYS';
# ON is not supported by postgres. We follow postgres here since the sql-92 standa...
```

[↑ Back to docs](bad_sql_docs.md)


## Q

### `queries`

```
# This file contains a list of strings that are NOT valid SQL queries.
# Each line contains a single SQL query.
```

[↑ Back to docs](bad_sql_docs.md)

### `query`

```
# This file contains a list of strings that are NOT valid SQL queries.
# Each line contains a single SQL query.
# Each line starts with a '!' char to ...
```

[↑ Back to docs](bad_sql_docs.md)


## R

### `range`

```
!BEGIN TRANSACTION transName; # Transaction naming is currently not supported
!SELECT -9223372036854775809; # Out of int64_t range
!SELECT 92233720368...
```

[↑ Back to docs](bad_sql_docs.md)


## S

### `SELECT`

```
!INSERT INTO test_table VALUESd (1, 2, 'test');
!SELECT * FROM t WHERE a = ? AND b = ?;gibberish;
!SHOW COLUMNS;
```

[↑ Back to docs](bad_sql_docs.md)

### `SHARE`

```
!SELECT * FROM test WHERE val = 2 FOR KEY UPDATE;
!SELECT * FROM test WHERE val = 2 FOR SHARE test1;
!SELECT * FROM test WHERE val = 2 FOR NO KEY SHAR...
```

[↑ Back to docs](bad_sql_docs.md)

### `SHOW`

```
!SELECT * FROM t WHERE a = ? AND b = ?;gibberish;
!SHOW COLUMNS;
!DESCRIBE;
```

[↑ Back to docs](bad_sql_docs.md)

### `SQL`

```
# This file contains a list of strings that are NOT valid SQL queries.
# Each line contains a single SQL query.
```

[↑ Back to docs](bad_sql_docs.md)

### `select`

```
!COPY students TO 'students_file' WITH FORMAT XYZ;
!select a + 2 as b(spam, eggs) from B;
!WITH a AS SELECT 1 SELECT 1;
```

[↑ Back to docs](bad_sql_docs.md)

### `should`

```
# Each line contains a single SQL query.
# Each line starts with a '!' char to indicate that parsing should fail.
!
```

[↑ Back to docs](bad_sql_docs.md)

### `since`

```
!SELECT * FROM t WHERE a = DATE '2000-01-01' + INTERVAL '3.3 DAYS';
# ON is not supported by postgres. We follow postgres here since the sql-92 standa...
```

[↑ Back to docs](bad_sql_docs.md)

### `single`

```
# This file contains a list of strings that are NOT valid SQL queries.
# Each line contains a single SQL query.
# Each line starts with a '!' char to ...
```

[↑ Back to docs](bad_sql_docs.md)

### `spam`

```
!COPY students TO 'students_file' WITH FORMAT XYZ;
!select a + 2 as b(spam, eggs) from B;
!WITH a AS SELECT 1 SELECT 1;
```

[↑ Back to docs](bad_sql_docs.md)

### `specify`

```
!SELECT * FROM t WHERE a = DATE '2000-01-01' + INTERVAL '3.3 DAYS';
# ON is not supported by postgres. We follow postgres here since the sql-92 standa...
```

[↑ Back to docs](bad_sql_docs.md)

### `sql`

```
!SELECT * FROM t WHERE a = DATE '2000-01-01' + INTERVAL '3.3 DAYS';
# ON is not supported by postgres. We follow postgres here since the sql-92 standa...
```

[↑ Back to docs](bad_sql_docs.md)

### `standard`

```
!SELECT * FROM t WHERE a = DATE '2000-01-01' + INTERVAL '3.3 DAYS';
# ON is not supported by postgres. We follow postgres here since the sql-92 standa...
```

[↑ Back to docs](bad_sql_docs.md)

### `starts`

```
# Each line contains a single SQL query.
# Each line starts with a '!' char to indicate that parsing should fail.
!
```

[↑ Back to docs](bad_sql_docs.md)

### `strings`

```
# This file contains a list of strings that are NOT valid SQL queries.
# Each line contains a single SQL query.
```

[↑ Back to docs](bad_sql_docs.md)

### `students`

```
!gibberish;
!CREATE TABLE "table" FROM TBL FILE 'students.tbl';gibberish
!CREATE TABLE "table" FROM TBL FILE 'students.tbl';1
```

[↑ Back to docs](bad_sql_docs.md)

### `students_file`

```
!COPY students;
!COPY students FROM 'students_file' WITH FORMAT XYZ;
!COPY students TO 'students_file' WITH FORMAT XYZ;
```

[↑ Back to docs](bad_sql_docs.md)

### `support`

```
!WITH a AS (SELECT ) SELECT 1;
!WITH a AS (WITH b AS (SELECT 1) SELECT 1) SELECT 1; # We do not support nested WITH clauses
!WITH a AS (SELECT ) b AS ...
```

[↑ Back to docs](bad_sql_docs.md)

### `supported`

```
!WITH a AS (SELECT ) b AS (SELECT ) SELECT 1; # Missing comma between WITH descriptions
!BEGIN TRANSACTION transName; # Transaction naming is currentl...
```

[↑ Back to docs](bad_sql_docs.md)


## T

### `TABLE`

```
!gibberish;
!CREATE TABLE "table" FROM TBL FILE 'students.tbl';gibberish
!CREATE TABLE "table" FROM TBL FILE 'students.tbl';1
```

[↑ Back to docs](bad_sql_docs.md)

### `TBL`

```
!gibberish;
!CREATE TABLE "table" FROM TBL FILE 'students.tbl';gibberish
!CREATE TABLE "table" FROM TBL FILE 'students.tbl';1
```

[↑ Back to docs](bad_sql_docs.md)

### `TRANSACTION`

```
!WITH a AS (SELECT ) b AS (SELECT ) SELECT 1; # Missing comma between WITH descriptions
!BEGIN TRANSACTION transName; # Transaction naming is currentl...
```

[↑ Back to docs](bad_sql_docs.md)

### `This`

```
# This file contains a list of strings that are NOT valid SQL queries.
# Each line contains a single SQL query.
```

[↑ Back to docs](bad_sql_docs.md)

### `Transaction`

```
!WITH a AS (SELECT ) b AS (SELECT ) SELECT 1; # Missing comma between WITH descriptions
!BEGIN TRANSACTION transName; # Transaction naming is currentl...
```

[↑ Back to docs](bad_sql_docs.md)

### `table`

```
!gibberish;
!CREATE TABLE "table" FROM TBL FILE 'students.tbl';gibberish
!CREATE TABLE "table" FROM TBL FILE 'students.tbl';1
```

[↑ Back to docs](bad_sql_docs.md)

### `tbl`

```
!gibberish;
!CREATE TABLE "table" FROM TBL FILE 'students.tbl';gibberish
!CREATE TABLE "table" FROM TBL FILE 'students.tbl';1
```

[↑ Back to docs](bad_sql_docs.md)

### `test`

```
!CREATE TABLE "table" FROM TBL FILE 'students.tbl';1
!INSERT INTO test_table VALUESd (1, 2, 'test');
!SELECT * FROM t WHERE a = ? AND b = ?;gibberish;
```

[↑ Back to docs](bad_sql_docs.md)

### `test1`

```
!SELECT * FROM test WHERE val = 2 FOR KEY UPDATE;
!SELECT * FROM test WHERE val = 2 FOR SHARE test1;
!SELECT * FROM test WHERE val = 2 FOR NO KEY SHAR...
```

[↑ Back to docs](bad_sql_docs.md)

### `test_table`

```
!CREATE TABLE "table" FROM TBL FILE 'students.tbl';1
!INSERT INTO test_table VALUESd (1, 2, 'test');
!SELECT * FROM t WHERE a = ? AND b = ?;gibberish;
```

[↑ Back to docs](bad_sql_docs.md)

### `that`

```
# This file contains a list of strings that are NOT valid SQL queries.
# Each line contains a single SQL query.
```

[↑ Back to docs](bad_sql_docs.md)

### `the`

```
!SELECT * FROM t WHERE a = DATE '2000-01-01' + INTERVAL '3.3 DAYS';
# ON is not supported by postgres. We follow postgres here since the sql-92 standa...
```

[↑ Back to docs](bad_sql_docs.md)


## U

### `UPDATE`

```
!DROP INDEX myindex ON mytable;
!SELECT * FROM test WHERE val = 2 FOR KEY UPDATE;
!SELECT * FROM test WHERE val = 2 FOR SHARE test1;
```

[↑ Back to docs](bad_sql_docs.md)


## V

### `VALUESd`

```
!CREATE TABLE "table" FROM TBL FILE 'students.tbl';1
!INSERT INTO test_table VALUESd (1, 2, 'test');
!SELECT * FROM t WHERE a = ? AND b = ?;gibberish;
```

[↑ Back to docs](bad_sql_docs.md)

### `val`

```
# This file contains a list of strings that are NOT valid SQL queries.
# Each line contains a single SQL query.
```

[↑ Back to docs](bad_sql_docs.md)

### `valid`

```
# This file contains a list of strings that are NOT valid SQL queries.
# Each line contains a single SQL query.
```

[↑ Back to docs](bad_sql_docs.md)


## W

### `WHERE`

```
!INSERT INTO test_table VALUESd (1, 2, 'test');
!SELECT * FROM t WHERE a = ? AND b = ?;gibberish;
!SHOW COLUMNS;
```

[↑ Back to docs](bad_sql_docs.md)

### `WITH`

```
!COPY students;
!COPY students FROM 'students_file' WITH FORMAT XYZ;
!COPY students TO 'students_file' WITH FORMAT XYZ;
```

[↑ Back to docs](bad_sql_docs.md)

### `with`

```
# Each line contains a single SQL query.
# Each line starts with a '!' char to indicate that parsing should fail.
!
```

[↑ Back to docs](bad_sql_docs.md)


## X

### `XYZ`

```
!COPY students;
!COPY students FROM 'students_file' WITH FORMAT XYZ;
!COPY students TO 'students_file' WITH FORMAT XYZ;
```

[↑ Back to docs](bad_sql_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
