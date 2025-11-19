# Keywords Index: good.sql

**Source:** `test/data/hyrise/good.sql`
**Total Keywords:** 155

---


## A

### `ALTER`

```
UPDATE some_schema.students SET grade = 1.0;
-- # ALTER
-- ALTER TABLE mytable DROP COLUMN IF EXISTS mycolumn;
```

[↑ Back to docs](good_sql_docs.md)

### `AND`

```
SELECT * FROM orders;
SELECT a FROM foo WHERE a > 12 OR b > 3 AND NOT c LIMIT 10
SELECT a FROM some_schema.foo WHERE a > 12 OR b > 3 AND NOT c LIMIT 1...
```

[↑ Back to docs](good_sql_docs.md)

### `age`

```
SELECT a FROM some_schema.foo WHERE a > 12 OR b > 3 AND NOT c LIMIT 10
SELECT col1 AS myname, col2, 'test' FROM t1, foo AS t WHERE age > 12 AND zipcod...
```

[↑ Back to docs](good_sql_docs.md)

### `and`

```
SELECT a, MAX(b), MAX(c, d), CUSTOM(q, UP(r)) AS f FROM t1;
SELECT * FROM t WHERE a BETWEEN 1 and c;
-- SELECT * FROM t WHERE a = ? AND b = ?;
```

[↑ Back to docs](good_sql_docs.md)

### `another`

```
(SELECT a FROM foo WHERE a > 12 OR b > 3 AND c NOT LIKE 's%' LIMIT 10);
SELECT * FROM t1 LIMIT 10 OFFSET 10; SELECT * FROM another;
-- SELECT * FROM t...
```

[↑ Back to docs](good_sql_docs.md)

### `another_schema`

```
INSERT INTO test_table SELECT * FROM students;
INSERT INTO some_schema.test_table SELECT * FROM another_schema.students;
# DELETE
```

[↑ Back to docs](good_sql_docs.md)

### `are`

```
# This file contains a list of strings that are NOT valid SQL queries.
# Each line contains a single SQL query.
```

[↑ Back to docs](good_sql_docs.md)


## B

### `BETWEEN`

```
SELECT a, MAX(b), MAX(c, d), CUSTOM(q, UP(r)) AS f FROM t1;
SELECT * FROM t WHERE a BETWEEN 1 and c;
-- SELECT * FROM t WHERE a = ? AND b = ?;
```

[↑ Back to docs](good_sql_docs.md)

### `BIGINT`

```
-- CREATE TABLE IF NOT EXISTS "table" FROM TBL FILE 'students.tbl'
-- CREATE TABLE students (name TEXT, student_number INTEGER, city TEXT, grade DOUBL...
```

[↑ Back to docs](good_sql_docs.md)

### `BIN`

```
-- COPY students FROM 'file_path' WITH FORMAT CSV;
-- COPY students FROM 'file_path' WITH FORMAT BIN;
-- COPY students FROM 'file_path' WITH FORMAT BI...
```

[↑ Back to docs](good_sql_docs.md)

### `BINARY`

```
-- COPY students FROM 'file_path' WITH FORMAT BIN;
-- COPY students FROM 'file_path' WITH FORMAT BINARY;
-- COPY students TO 'student.tbl';
```

[↑ Back to docs](good_sql_docs.md)

### `BOOLEAN`

```
CREATE TABLE students_3 AS SELECT city, grade FROM students WHERE grade > 3.0
CREATE TABLE students (date_of_birth DATE, matriculation_date DATETIME, ...
```

[↑ Back to docs](good_sql_docs.md)

### `bar`

```
# JOIN
SELECT t1.a, t1.b, t2.c FROM t1 AS t1 JOIN (SELECT * FROM foo JOIN bar ON foo.id = bar.id) t2 ON t1.a = t2.b WHERE (t1.b OR NOT t1.a) AND t2.c ...
```

[↑ Back to docs](good_sql_docs.md)


## C

### `CAST`

```
SELECT * FROM t WHERE a BETWEEN '2000-01-01' AND DATE '2000-01-01' - 1 MONTH;
SELECT (CAST('2002-5-01' as DATE) + INTERVAL 60 days);
SELECT CAST(stude...
```

[↑ Back to docs](good_sql_docs.md)

### `CHAR`

```
-- CREATE TABLE students (name TEXT, student_number INTEGER NOT NULL, city TEXT, grade DOUBLE PRIMARY KEY UNIQUE)
CREATE TABLE teachers (name VARCHAR(...
```

[↑ Back to docs](good_sql_docs.md)

### `COLUMN`

```
-- # ALTER
-- ALTER TABLE mytable DROP COLUMN IF EXISTS mycolumn;
-- ALTER TABLE IF EXISTS mytable DROP COLUMN IF EXISTS mycolumn;
```

[↑ Back to docs](good_sql_docs.md)

### `COLUMNS`

```
SHOW TABLES;
-- SHOW COLUMNS students;
DESCRIBE students;
```

[↑ Back to docs](good_sql_docs.md)

### `COPY`

```
-- DEALLOCATE PREPARE prep;
-- # COPY
-- COPY students FROM 'student.tbl';
```

[↑ Back to docs](good_sql_docs.md)

### `CREATE`

```
SELECT a, SUM(b) FROM t2 GROUP BY a HAVING SUM(b) > 100;
# CREATE statement
-- CREATE TABLE t1 FROM TBL FILE 'students.tbl'
```

[↑ Back to docs](good_sql_docs.md)

### `CSV`

```
-- COPY students FROM 'file_path' WITH FORMAT TBL;
-- COPY students FROM 'file_path' WITH FORMAT CSV;
-- COPY students FROM 'file_path' WITH FORMAT BI...
```

[↑ Back to docs](good_sql_docs.md)

### `CUSTOM`

```
SELECT * FROM t1 ORDER BY col1, col2 limit 10;
SELECT a, MAX(b), MAX(c, d), CUSTOM(q, UP(r)) AS f FROM t1;
SELECT * FROM t WHERE a BETWEEN 1 and c;
```

[↑ Back to docs](good_sql_docs.md)

### `City`

```
-- SELECT * FROM t WHERE a = ? AND b = ?;
SELECT City.name, Product.category, SUM(price) FROM fact INNER JOIN City ON fact.city_id = City.id INNER JOI...
```

[↑ Back to docs](good_sql_docs.md)

### `category`

```
-- SELECT * FROM t WHERE a = ? AND b = ?;
SELECT City.name, Product.category, SUM(price) FROM fact INNER JOIN City ON fact.city_id = City.id INNER JOI...
```

[↑ Back to docs](good_sql_docs.md)

### `character`

```
SELECT CAST(student.student_number as BIGINT) FROM student;
SELECT student.name AS character FROM student;
# ROW LOCKING
```

[↑ Back to docs](good_sql_docs.md)

### `city`

```
-- SELECT * FROM t WHERE a = ? AND b = ?;
SELECT City.name, Product.category, SUM(price) FROM fact INNER JOIN City ON fact.city_id = City.id INNER JOI...
```

[↑ Back to docs](good_sql_docs.md)

### `city_id`

```
-- SELECT * FROM t WHERE a = ? AND b = ?;
SELECT City.name, Product.category, SUM(price) FROM fact INNER JOIN City ON fact.city_id = City.id INNER JOI...
```

[↑ Back to docs](good_sql_docs.md)

### `col1`

```
SELECT a FROM some_schema.foo WHERE a > 12 OR b > 3 AND NOT c LIMIT 10
SELECT col1 AS myname, col2, 'test' FROM t1, foo AS t WHERE age > 12 AND zipcod...
```

[↑ Back to docs](good_sql_docs.md)

### `col2`

```
SELECT a FROM some_schema.foo WHERE a > 12 OR b > 3 AND NOT c LIMIT 10
SELECT col1 AS myname, col2, 'test' FROM t1, foo AS t WHERE age > 12 AND zipcod...
```

[↑ Back to docs](good_sql_docs.md)

### `contains`

```
# This file contains a list of strings that are NOT valid SQL queries.
# Each line contains a single SQL query.
```

[↑ Back to docs](good_sql_docs.md)

### `credits`

```
-- CREATE TABLE IF NOT EXISTS "table" FROM TBL FILE 'students.tbl'
-- CREATE TABLE students (name TEXT, student_number INTEGER, city TEXT, grade DOUBL...
```

[↑ Back to docs](good_sql_docs.md)


## D

### `DATE`

```
SELECT SUBSTR(a, 3, 5) FROM t;
SELECT * FROM t WHERE a = DATE '1996-12-31';
# JOIN
```

[↑ Back to docs](good_sql_docs.md)

### `DATETIME`

```
CREATE TABLE students_3 AS SELECT city, grade FROM students WHERE grade > 3.0
CREATE TABLE students (date_of_birth DATE, matriculation_date DATETIME, ...
```

[↑ Back to docs](good_sql_docs.md)

### `DAY`

```
DESCRIBE students;
SELECT * FROM t WHERE a = DATE '2000-01-01' + INTERVAL 30 DAYS;
SELECT * FROM t WHERE a = DATE '2000-01-01' + INTERVAL 10 DAY;
```

[↑ Back to docs](good_sql_docs.md)

### `DAYS`

```
DESCRIBE students;
SELECT * FROM t WHERE a = DATE '2000-01-01' + INTERVAL 30 DAYS;
SELECT * FROM t WHERE a = DATE '2000-01-01' + INTERVAL 10 DAY;
```

[↑ Back to docs](good_sql_docs.md)

### `DEALLOCATE`

```
-- EXECUTE prep;
-- DEALLOCATE PREPARE prep;
-- # COPY
```

[↑ Back to docs](good_sql_docs.md)

### `DELETE`

```
INSERT INTO some_schema.test_table SELECT * FROM another_schema.students;
# DELETE
DELETE FROM students WHERE grade > 3.0
```

[↑ Back to docs](good_sql_docs.md)

### `DESCRIBE`

```
-- SHOW COLUMNS students;
DESCRIBE students;
SELECT * FROM t WHERE a = DATE '2000-01-01' + INTERVAL 30 DAYS;
```

[↑ Back to docs](good_sql_docs.md)

### `DOUBLE`

```
-- CREATE TABLE IF NOT EXISTS "table" FROM TBL FILE 'students.tbl'
-- CREATE TABLE students (name TEXT, student_number INTEGER, city TEXT, grade DOUBL...
```

[↑ Back to docs](good_sql_docs.md)

### `DROP`

```
-- # ALTER
-- ALTER TABLE mytable DROP COLUMN IF EXISTS mycolumn;
-- ALTER TABLE IF EXISTS mytable DROP COLUMN IF EXISTS mycolumn;
```

[↑ Back to docs](good_sql_docs.md)

### `date_of_birth`

```
CREATE TABLE students_3 AS SELECT city, grade FROM students WHERE grade > 3.0
CREATE TABLE students (date_of_birth DATE, matriculation_date DATETIME, ...
```

[↑ Back to docs](good_sql_docs.md)

### `days`

```
SELECT * FROM t WHERE a BETWEEN '2000-01-01' AND DATE '2000-01-01' - 1 MONTH;
SELECT (CAST('2002-5-01' as DATE) + INTERVAL 60 days);
SELECT CAST(stude...
```

[↑ Back to docs](good_sql_docs.md)


## E

### `EXECUTE`

```
-- PREPARE prep2 FROM 'INSERT INTO test VALUES (?, 0, 0); INSERT INTO test VALUES (0, ?, 0); INSERT INTO test VALUES (0, 0, ?);';
-- EXECUTE prep_inst...
```

[↑ Back to docs](good_sql_docs.md)

### `EXISTS`

```
-- CREATE TABLE t1 FROM TBL FILE 'students.tbl'
-- CREATE TABLE IF NOT EXISTS "table" FROM TBL FILE 'students.tbl'
-- CREATE TABLE students (name TEXT...
```

[↑ Back to docs](good_sql_docs.md)

### `Each`

```
# This file contains a list of strings that are NOT valid SQL queries.
# Each line contains a single SQL query.
# SELECT statement
```

[↑ Back to docs](good_sql_docs.md)


## F

### `FILE`

```
# CREATE statement
-- CREATE TABLE t1 FROM TBL FILE 'students.tbl'
-- CREATE TABLE IF NOT EXISTS "table" FROM TBL FILE 'students.tbl'
```

[↑ Back to docs](good_sql_docs.md)

### `FLOAT`

```
-- CREATE TABLE students (name TEXT, student_number INTEGER NOT NULL, city TEXT, grade DOUBLE PRIMARY KEY UNIQUE)
CREATE TABLE teachers (name VARCHAR(...
```

[↑ Back to docs](good_sql_docs.md)

### `FOR`

```
-- COPY students FROM 'student.tbl';
-- COPY students FROM 'file_path' WITH FORMAT TBL;
-- COPY students FROM 'file_path' WITH FORMAT CSV;
```

[↑ Back to docs](good_sql_docs.md)

### `FORMAT`

```
-- COPY students FROM 'student.tbl';
-- COPY students FROM 'file_path' WITH FORMAT TBL;
-- COPY students FROM 'file_path' WITH FORMAT CSV;
```

[↑ Back to docs](good_sql_docs.md)

### `FROM`

```
# SELECT statement
SELECT * FROM orders;
SELECT a FROM foo WHERE a > 12 OR b > 3 AND NOT c LIMIT 10
```

[↑ Back to docs](good_sql_docs.md)

### `Felix`

```
UPDATE students SET grade = 1.3 WHERE name = 'Max Mustermann';
UPDATE students SET grade = 1.3, name='Felix Fürstenberg' WHERE name = 'Max Mustermann'...
```

[↑ Back to docs](good_sql_docs.md)

### `fact`

```
-- SELECT * FROM t WHERE a = ? AND b = ?;
SELECT City.name, Product.category, SUM(price) FROM fact INNER JOIN City ON fact.city_id = City.id INNER JOI...
```

[↑ Back to docs](good_sql_docs.md)

### `file`

```
# This file contains a list of strings that are NOT valid SQL queries.
# Each line contains a single SQL query.
```

[↑ Back to docs](good_sql_docs.md)

### `file_path`

```
-- COPY students FROM 'student.tbl';
-- COPY students FROM 'file_path' WITH FORMAT TBL;
-- COPY students FROM 'file_path' WITH FORMAT CSV;
```

[↑ Back to docs](good_sql_docs.md)

### `foo`

```
SELECT * FROM orders;
SELECT a FROM foo WHERE a > 12 OR b > 3 AND NOT c LIMIT 10
SELECT a FROM some_schema.foo WHERE a > 12 OR b > 3 AND NOT c LIMIT 1...
```

[↑ Back to docs](good_sql_docs.md)

### `from`

```
SELECT col1 AS myname, col2, 'test' FROM t1, foo AS t WHERE age > 12 AND zipcode = 12345 GROUP BY col1;
SELECT * from t1 JOIN table2 ON a = b WHERE (b...
```

[↑ Back to docs](good_sql_docs.md)


## G

### `GROUP`

```
SELECT a FROM some_schema.foo WHERE a > 12 OR b > 3 AND NOT c LIMIT 10
SELECT col1 AS myname, col2, 'test' FROM t1, foo AS t WHERE age > 12 AND zipcod...
```

[↑ Back to docs](good_sql_docs.md)

### `grade`

```
-- CREATE TABLE IF NOT EXISTS "table" FROM TBL FILE 'students.tbl'
-- CREATE TABLE students (name TEXT, student_number INTEGER, city TEXT, grade DOUBL...
```

[↑ Back to docs](good_sql_docs.md)

### `graduated`

```
CREATE TABLE students_3 AS SELECT city, grade FROM students WHERE grade > 3.0
CREATE TABLE students (date_of_birth DATE, matriculation_date DATETIME, ...
```

[↑ Back to docs](good_sql_docs.md)

### `graduation_date`

```
CREATE TABLE students_3 AS SELECT city, grade FROM students WHERE grade > 3.0
CREATE TABLE students (date_of_birth DATE, matriculation_date DATETIME, ...
```

[↑ Back to docs](good_sql_docs.md)


## H

### `HAVING`

```
SELECT * FROM t1 JOIN t2 ON c1 = c2;
SELECT a, SUM(b) FROM t2 GROUP BY a HAVING SUM(b) > 100;
# CREATE statement
```

[↑ Back to docs](good_sql_docs.md)

### `HINT`

```
-- COPY students TO 'file_path' WITH FORMAT BINARY;
-- # HINTS
-- SELECT * FROM test WITH HINT(NO_CACHE);
```

[↑ Back to docs](good_sql_docs.md)

### `HINTS`

```
-- COPY students TO 'file_path' WITH FORMAT BINARY;
-- # HINTS
-- SELECT * FROM test WITH HINT(NO_CACHE);
```

[↑ Back to docs](good_sql_docs.md)


## I

### `INDEX`

```
DROP VIEW IF EXISTS students;
DROP INDEX myindex;
DROP INDEX IF EXISTS myindex;
```

[↑ Back to docs](good_sql_docs.md)

### `INNER`

```
-- SELECT * FROM t WHERE a = ? AND b = ?;
SELECT City.name, Product.category, SUM(price) FROM fact INNER JOIN City ON fact.city_id = City.id INNER JOI...
```

[↑ Back to docs](good_sql_docs.md)

### `INSERT`

```
-- CREATE TABLE "table" FROM TBL FILE 'students.tbl'; SELECT * FROM "table";
# INSERT
INSERT INTO test_table VALUES (1, 2, 'test');
```

[↑ Back to docs](good_sql_docs.md)

### `INTEGER`

```
-- CREATE TABLE IF NOT EXISTS "table" FROM TBL FILE 'students.tbl'
-- CREATE TABLE students (name TEXT, student_number INTEGER, city TEXT, grade DOUBL...
```

[↑ Back to docs](good_sql_docs.md)

### `INTERVAL`

```
DESCRIBE students;
SELECT * FROM t WHERE a = DATE '2000-01-01' + INTERVAL 30 DAYS;
SELECT * FROM t WHERE a = DATE '2000-01-01' + INTERVAL 10 DAY;
```

[↑ Back to docs](good_sql_docs.md)

### `INTO`

```
# INSERT
INSERT INTO test_table VALUES (1, 2, 'test');
INSERT INTO test_table (id, value, name) VALUES (1, 2, 'test');
```

[↑ Back to docs](good_sql_docs.md)


## J

### `JOIN`

```
SELECT col1 AS myname, col2, 'test' FROM t1, foo AS t WHERE age > 12 AND zipcode = 12345 GROUP BY col1;
SELECT * from t1 JOIN table2 ON a = b WHERE (b...
```

[↑ Back to docs](good_sql_docs.md)


## K

### `KEY`

```
-- CREATE TABLE students (name TEXT, student_number INTEGER, city TEXT, grade DOUBLE, credits BIGINT)
-- CREATE TABLE students (name TEXT, student_num...
```

[↑ Back to docs](good_sql_docs.md)


## L

### `LIKE`

```
SELECT * from t1 JOIN table2 ON a = b WHERE (b OR NOT a) AND a = 12.5
(SELECT a FROM foo WHERE a > 12 OR b > 3 AND c NOT LIKE 's%' LIMIT 10);
SELECT *...
```

[↑ Back to docs](good_sql_docs.md)

### `LIMIT`

```
SELECT * FROM orders;
SELECT a FROM foo WHERE a > 12 OR b > 3 AND NOT c LIMIT 10
SELECT a FROM some_schema.foo WHERE a > 12 OR b > 3 AND NOT c LIMIT 1...
```

[↑ Back to docs](good_sql_docs.md)

### `LOCKED`

```
-- SELECT * FROM test WHERE id = 1 FOR KEY SHARE;
-- SELECT * FROM test WHERE id = 1 FOR UPDATE SKIP LOCKED;
-- SELECT * FROM test WHERE id = 1 FOR UP...
```

[↑ Back to docs](good_sql_docs.md)

### `LOCKING`

```
SELECT student.name AS character FROM student;
# ROW LOCKING
-- SELECT * FROM test WHERE id = 1 FOR UPDATE;
```

[↑ Back to docs](good_sql_docs.md)

### `limit`

```
-- SELECT * FROM t1 UNION (SELECT * FROM t2 UNION SELECT * FROM t3) ORDER BY col1;
SELECT * FROM t1 ORDER BY col1, col2 limit 10;
SELECT a, MAX(b), MA...
```

[↑ Back to docs](good_sql_docs.md)

### `line`

```
# This file contains a list of strings that are NOT valid SQL queries.
# Each line contains a single SQL query.
# SELECT statement
```

[↑ Back to docs](good_sql_docs.md)

### `list`

```
# This file contains a list of strings that are NOT valid SQL queries.
# Each line contains a single SQL query.
```

[↑ Back to docs](good_sql_docs.md)


## M

### `MAX`

```
SELECT * FROM t1 ORDER BY col1, col2 limit 10;
SELECT a, MAX(b), MAX(c, d), CUSTOM(q, UP(r)) AS f FROM t1;
SELECT * FROM t WHERE a BETWEEN 1 and c;
```

[↑ Back to docs](good_sql_docs.md)

### `MONTH`

```
SELECT * FROM t WHERE a = DATE '2000-01-01' + INTERVAL 10 DAY;
SELECT * FROM t WHERE a BETWEEN '2000-01-01' AND DATE '2000-01-01' - 1 MONTH;
SELECT (C...
```

[↑ Back to docs](good_sql_docs.md)

### `Max`

```
-- # UPDATE
UPDATE students SET grade = 1.3 WHERE name = 'Max Mustermann';
UPDATE students SET grade = 1.3, name='Felix Fürstenberg' WHERE name = 'Max...
```

[↑ Back to docs](good_sql_docs.md)

### `Multiple`

```
CREATE TABLE students (date_of_birth DATE, matriculation_date DATETIME, graduation_date TIMESTAMP, graduated BOOLEAN);
# Multiple statements
-- CREATE...
```

[↑ Back to docs](good_sql_docs.md)

### `Mustermann`

```
-- # UPDATE
UPDATE students SET grade = 1.3 WHERE name = 'Max Mustermann';
UPDATE students SET grade = 1.3, name='Felix Fürstenberg' WHERE name = 'Max...
```

[↑ Back to docs](good_sql_docs.md)

### `matriculation_date`

```
CREATE TABLE students_3 AS SELECT city, grade FROM students WHERE grade > 3.0
CREATE TABLE students (date_of_birth DATE, matriculation_date DATETIME, ...
```

[↑ Back to docs](good_sql_docs.md)

### `mycolumn`

```
-- # ALTER
-- ALTER TABLE mytable DROP COLUMN IF EXISTS mycolumn;
-- ALTER TABLE IF EXISTS mytable DROP COLUMN IF EXISTS mycolumn;
```

[↑ Back to docs](good_sql_docs.md)

### `myindex`

```
DROP VIEW IF EXISTS students;
DROP INDEX myindex;
DROP INDEX IF EXISTS myindex;
```

[↑ Back to docs](good_sql_docs.md)

### `myname`

```
SELECT a FROM some_schema.foo WHERE a > 12 OR b > 3 AND NOT c LIMIT 10
SELECT col1 AS myname, col2, 'test' FROM t1, foo AS t WHERE age > 12 AND zipcod...
```

[↑ Back to docs](good_sql_docs.md)

### `mytable`

```
-- # ALTER
-- ALTER TABLE mytable DROP COLUMN IF EXISTS mycolumn;
-- ALTER TABLE IF EXISTS mytable DROP COLUMN IF EXISTS mycolumn;
```

[↑ Back to docs](good_sql_docs.md)


## N

### `NOT`

```
# This file contains a list of strings that are NOT valid SQL queries.
# Each line contains a single SQL query.
```

[↑ Back to docs](good_sql_docs.md)

### `NOWAIT`

```
-- SELECT * FROM test WHERE id = 1 FOR UPDATE SKIP LOCKED;
-- SELECT * FROM test WHERE id = 1 FOR UPDATE NOWAIT;
-- SELECT * FROM test1, test2 WHERE t...
```

[↑ Back to docs](good_sql_docs.md)

### `NO_CACHE`

```
-- # HINTS
-- SELECT * FROM test WITH HINT(NO_CACHE);
-- SELECT * FROM test WITH HINT(NO_CACHE, NO_SAMPLING);
```

[↑ Back to docs](good_sql_docs.md)

### `NO_SAMPLING`

```
-- SELECT * FROM test WITH HINT(NO_CACHE);
-- SELECT * FROM test WITH HINT(NO_CACHE, NO_SAMPLING);
-- SELECT * FROM test WITH HINT(NO_CACHE, SAMPLE_RA...
```

[↑ Back to docs](good_sql_docs.md)

### `NULL`

```
-- CREATE TABLE students (name TEXT, student_number INTEGER, city TEXT, grade DOUBLE, credits BIGINT)
-- CREATE TABLE students (name TEXT, student_num...
```

[↑ Back to docs](good_sql_docs.md)

### `name`

```
SELECT a FROM some_schema.foo WHERE a > 12 OR b > 3 AND NOT c LIMIT 10
SELECT col1 AS myname, col2, 'test' FROM t1, foo AS t WHERE age > 12 AND zipcod...
```

[↑ Back to docs](good_sql_docs.md)


## O

### `OFFSET`

```
(SELECT a FROM foo WHERE a > 12 OR b > 3 AND c NOT LIKE 's%' LIMIT 10);
SELECT * FROM t1 LIMIT 10 OFFSET 10; SELECT * FROM another;
-- SELECT * FROM t...
```

[↑ Back to docs](good_sql_docs.md)

### `OMW`

```
-- SELECT * FROM test WITH HINT(NO_CACHE, NO_SAMPLING);
-- SELECT * FROM test WITH HINT(NO_CACHE, SAMPLE_RATE(0.1), OMW(1.0, 'test'));
SHOW TABLES;
```

[↑ Back to docs](good_sql_docs.md)

### `ORDER`

```
SELECT * FROM t1 LIMIT 10 OFFSET 10; SELECT * FROM another;
-- SELECT * FROM t1 UNION SELECT * FROM t2 ORDER BY col1;
SELECT * FROM (SELECT * FROM t1)...
```

[↑ Back to docs](good_sql_docs.md)

### `orders`

```
# SELECT statement
SELECT * FROM orders;
SELECT a FROM foo WHERE a > 12 OR b > 3 AND NOT c LIMIT 10
```

[↑ Back to docs](good_sql_docs.md)


## P

### `PREPARE`

```
DROP INDEX IF EXISTS myindex;
-- # PREPARE
-- PREPARE prep_inst FROM 'INSERT INTO test VALUES (?, ?, ?)';
```

[↑ Back to docs](good_sql_docs.md)

### `PRIMARY`

```
-- CREATE TABLE students (name TEXT, student_number INTEGER, city TEXT, grade DOUBLE, credits BIGINT)
-- CREATE TABLE students (name TEXT, student_num...
```

[↑ Back to docs](good_sql_docs.md)

### `Product`

```
-- SELECT * FROM t WHERE a = ? AND b = ?;
SELECT City.name, Product.category, SUM(price) FROM fact INNER JOIN City ON fact.city_id = City.id INNER JOI...
```

[↑ Back to docs](good_sql_docs.md)

### `prep`

```
-- # PREPARE
-- PREPARE prep_inst FROM 'INSERT INTO test VALUES (?, ?, ?)';
-- PREPARE prep2 FROM 'INSERT INTO test VALUES (?, 0, 0); INSERT INTO test...
```

[↑ Back to docs](good_sql_docs.md)

### `prep2`

```
-- PREPARE prep_inst FROM 'INSERT INTO test VALUES (?, ?, ?)';
-- PREPARE prep2 FROM 'INSERT INTO test VALUES (?, 0, 0); INSERT INTO test VALUES (0, ?...
```

[↑ Back to docs](good_sql_docs.md)

### `prep_inst`

```
-- # PREPARE
-- PREPARE prep_inst FROM 'INSERT INTO test VALUES (?, ?, ?)';
-- PREPARE prep2 FROM 'INSERT INTO test VALUES (?, 0, 0); INSERT INTO test...
```

[↑ Back to docs](good_sql_docs.md)

### `price`

```
-- SELECT * FROM t WHERE a = ? AND b = ?;
SELECT City.name, Product.category, SUM(price) FROM fact INNER JOIN City ON fact.city_id = City.id INNER JOI...
```

[↑ Back to docs](good_sql_docs.md)

### `product_id`

```
-- SELECT * FROM t WHERE a = ? AND b = ?;
SELECT City.name, Product.category, SUM(price) FROM fact INNER JOIN City ON fact.city_id = City.id INNER JOI...
```

[↑ Back to docs](good_sql_docs.md)


## Q

### `queries`

```
# This file contains a list of strings that are NOT valid SQL queries.
# Each line contains a single SQL query.
```

[↑ Back to docs](good_sql_docs.md)

### `query`

```
# This file contains a list of strings that are NOT valid SQL queries.
# Each line contains a single SQL query.
# SELECT statement
```

[↑ Back to docs](good_sql_docs.md)


## R

### `ROW`

```
SELECT student.name AS character FROM student;
# ROW LOCKING
-- SELECT * FROM test WHERE id = 1 FOR UPDATE;
```

[↑ Back to docs](good_sql_docs.md)


## S

### `SAMPLE_RATE`

```
-- SELECT * FROM test WITH HINT(NO_CACHE, NO_SAMPLING);
-- SELECT * FROM test WITH HINT(NO_CACHE, SAMPLE_RATE(0.1), OMW(1.0, 'test'));
SHOW TABLES;
```

[↑ Back to docs](good_sql_docs.md)

### `SELECT`

```
# Each line contains a single SQL query.
# SELECT statement
SELECT * FROM orders;
```

[↑ Back to docs](good_sql_docs.md)

### `SET`

```
(SELECT a FROM foo WHERE a > 12 OR b > 3 AND c NOT LIKE 's%' LIMIT 10);
SELECT * FROM t1 LIMIT 10 OFFSET 10; SELECT * FROM another;
-- SELECT * FROM t...
```

[↑ Back to docs](good_sql_docs.md)

### `SHARE`

```
-- SELECT * FROM test WHERE id = 1 FOR UPDATE;
-- SELECT * FROM test WHERE id = 1 FOR SHARE;
-- SELECT * FROM test WHERE id = 1 FOR NO KEY UPDATE;
```

[↑ Back to docs](good_sql_docs.md)

### `SHOW`

```
-- SELECT * FROM test WITH HINT(NO_CACHE, SAMPLE_RATE(0.1), OMW(1.0, 'test'));
SHOW TABLES;
-- SHOW COLUMNS students;
```

[↑ Back to docs](good_sql_docs.md)

### `SKIP`

```
-- SELECT * FROM test WHERE id = 1 FOR KEY SHARE;
-- SELECT * FROM test WHERE id = 1 FOR UPDATE SKIP LOCKED;
-- SELECT * FROM test WHERE id = 1 FOR UP...
```

[↑ Back to docs](good_sql_docs.md)

### `SQL`

```
# This file contains a list of strings that are NOT valid SQL queries.
# Each line contains a single SQL query.
```

[↑ Back to docs](good_sql_docs.md)

### `SUBSTR`

```
SELECT City.name, Product.category, SUM(price) FROM fact INNER JOIN City ON fact.city_id = City.id INNER JOIN Product ON fact.product_id = Product.id ...
```

[↑ Back to docs](good_sql_docs.md)

### `SUM`

```
-- SELECT * FROM t WHERE a = ? AND b = ?;
SELECT City.name, Product.category, SUM(price) FROM fact INNER JOIN City ON fact.city_id = City.id INNER JOI...
```

[↑ Back to docs](good_sql_docs.md)

### `single`

```
# This file contains a list of strings that are NOT valid SQL queries.
# Each line contains a single SQL query.
# SELECT statement
```

[↑ Back to docs](good_sql_docs.md)

### `some_schema`

```
SELECT a FROM foo WHERE a > 12 OR b > 3 AND NOT c LIMIT 10
SELECT a FROM some_schema.foo WHERE a > 12 OR b > 3 AND NOT c LIMIT 10
SELECT col1 AS mynam...
```

[↑ Back to docs](good_sql_docs.md)

### `statement`

```
# Each line contains a single SQL query.
# SELECT statement
SELECT * FROM orders;
```

[↑ Back to docs](good_sql_docs.md)

### `statements`

```
CREATE TABLE students (date_of_birth DATE, matriculation_date DATETIME, graduation_date TIMESTAMP, graduated BOOLEAN);
# Multiple statements
-- CREATE...
```

[↑ Back to docs](good_sql_docs.md)

### `strings`

```
# This file contains a list of strings that are NOT valid SQL queries.
# Each line contains a single SQL query.
```

[↑ Back to docs](good_sql_docs.md)

### `student`

```
# CREATE statement
-- CREATE TABLE t1 FROM TBL FILE 'students.tbl'
-- CREATE TABLE IF NOT EXISTS "table" FROM TBL FILE 'students.tbl'
```

[↑ Back to docs](good_sql_docs.md)

### `student_number`

```
-- CREATE TABLE IF NOT EXISTS "table" FROM TBL FILE 'students.tbl'
-- CREATE TABLE students (name TEXT, student_number INTEGER, city TEXT, grade DOUBL...
```

[↑ Back to docs](good_sql_docs.md)

### `students`

```
# CREATE statement
-- CREATE TABLE t1 FROM TBL FILE 'students.tbl'
-- CREATE TABLE IF NOT EXISTS "table" FROM TBL FILE 'students.tbl'
```

[↑ Back to docs](good_sql_docs.md)

### `students_2`

```
CREATE TABLE teachers (name VARCHAR(30));
CREATE TABLE students_2 AS SELECT * FROM students
CREATE TABLE students_3 AS SELECT city, grade FROM student...
```

[↑ Back to docs](good_sql_docs.md)

### `students_3`

```
CREATE TABLE students_2 AS SELECT * FROM students
CREATE TABLE students_3 AS SELECT city, grade FROM students WHERE grade > 3.0
CREATE TABLE students ...
```

[↑ Back to docs](good_sql_docs.md)


## T

### `TABLE`

```
# CREATE statement
-- CREATE TABLE t1 FROM TBL FILE 'students.tbl'
-- CREATE TABLE IF NOT EXISTS "table" FROM TBL FILE 'students.tbl'
```

[↑ Back to docs](good_sql_docs.md)

### `TABLES`

```
-- SELECT * FROM test WITH HINT(NO_CACHE, SAMPLE_RATE(0.1), OMW(1.0, 'test'));
SHOW TABLES;
-- SHOW COLUMNS students;
```

[↑ Back to docs](good_sql_docs.md)

### `TBL`

```
# CREATE statement
-- CREATE TABLE t1 FROM TBL FILE 'students.tbl'
-- CREATE TABLE IF NOT EXISTS "table" FROM TBL FILE 'students.tbl'
```

[↑ Back to docs](good_sql_docs.md)

### `TEXT`

```
-- CREATE TABLE IF NOT EXISTS "table" FROM TBL FILE 'students.tbl'
-- CREATE TABLE students (name TEXT, student_number INTEGER, city TEXT, grade DOUBL...
```

[↑ Back to docs](good_sql_docs.md)

### `TIMESTAMP`

```
CREATE TABLE students_3 AS SELECT city, grade FROM students WHERE grade > 3.0
CREATE TABLE students (date_of_birth DATE, matriculation_date DATETIME, ...
```

[↑ Back to docs](good_sql_docs.md)

### `TRUNCATE`

```
DELETE FROM students
-- TRUNCATE students
-- # UPDATE
```

[↑ Back to docs](good_sql_docs.md)

### `This`

```
# This file contains a list of strings that are NOT valid SQL queries.
# Each line contains a single SQL query.
```

[↑ Back to docs](good_sql_docs.md)

### `table`

```
SELECT col1 AS myname, col2, 'test' FROM t1, foo AS t WHERE age > 12 AND zipcode = 12345 GROUP BY col1;
SELECT * from t1 JOIN table2 ON a = b WHERE (b...
```

[↑ Back to docs](good_sql_docs.md)

### `table2`

```
SELECT col1 AS myname, col2, 'test' FROM t1, foo AS t WHERE age > 12 AND zipcode = 12345 GROUP BY col1;
SELECT * from t1 JOIN table2 ON a = b WHERE (b...
```

[↑ Back to docs](good_sql_docs.md)

### `tbl`

```
# CREATE statement
-- CREATE TABLE t1 FROM TBL FILE 'students.tbl'
-- CREATE TABLE IF NOT EXISTS "table" FROM TBL FILE 'students.tbl'
```

[↑ Back to docs](good_sql_docs.md)

### `teachers`

```
-- CREATE TABLE students (name TEXT, student_number INTEGER NOT NULL, city TEXT, grade DOUBLE PRIMARY KEY UNIQUE)
CREATE TABLE teachers (name VARCHAR(...
```

[↑ Back to docs](good_sql_docs.md)

### `test`

```
SELECT a FROM some_schema.foo WHERE a > 12 OR b > 3 AND NOT c LIMIT 10
SELECT col1 AS myname, col2, 'test' FROM t1, foo AS t WHERE age > 12 AND zipcod...
```

[↑ Back to docs](good_sql_docs.md)

### `test1`

```
-- SELECT * FROM test WHERE id = 1 FOR UPDATE NOWAIT;
-- SELECT * FROM test1, test2 WHERE test1.id = 10 FOR UPDATE OF test1;
-- SELECT * FROM test1, t...
```

[↑ Back to docs](good_sql_docs.md)

### `test2`

```
-- SELECT * FROM test WHERE id = 1 FOR UPDATE NOWAIT;
-- SELECT * FROM test1, test2 WHERE test1.id = 10 FOR UPDATE OF test1;
-- SELECT * FROM test1, t...
```

[↑ Back to docs](good_sql_docs.md)

### `test_table`

```
# INSERT
INSERT INTO test_table VALUES (1, 2, 'test');
INSERT INTO test_table (id, value, name) VALUES (1, 2, 'test');
```

[↑ Back to docs](good_sql_docs.md)

### `that`

```
# This file contains a list of strings that are NOT valid SQL queries.
# Each line contains a single SQL query.
```

[↑ Back to docs](good_sql_docs.md)


## U

### `UNION`

```
SELECT * FROM t1 LIMIT 10 OFFSET 10; SELECT * FROM another;
-- SELECT * FROM t1 UNION SELECT * FROM t2 ORDER BY col1;
SELECT * FROM (SELECT * FROM t1)...
```

[↑ Back to docs](good_sql_docs.md)

### `UNIQUE`

```
-- CREATE TABLE students (name TEXT, student_number INTEGER, city TEXT, grade DOUBLE, credits BIGINT)
-- CREATE TABLE students (name TEXT, student_num...
```

[↑ Back to docs](good_sql_docs.md)

### `UPDATE`

```
-- TRUNCATE students
-- # UPDATE
UPDATE students SET grade = 1.3 WHERE name = 'Max Mustermann';
```

[↑ Back to docs](good_sql_docs.md)


## V

### `VALUES`

```
# INSERT
INSERT INTO test_table VALUES (1, 2, 'test');
INSERT INTO test_table (id, value, name) VALUES (1, 2, 'test');
```

[↑ Back to docs](good_sql_docs.md)

### `VARCHAR`

```
-- CREATE TABLE students (name TEXT, student_number INTEGER NOT NULL, city TEXT, grade DOUBLE PRIMARY KEY UNIQUE)
CREATE TABLE teachers (name VARCHAR(...
```

[↑ Back to docs](good_sql_docs.md)

### `VIEW`

```
DROP TABLE IF EXISTS students;
DROP VIEW IF EXISTS students;
DROP INDEX myindex;
```

[↑ Back to docs](good_sql_docs.md)

### `val`

```
# This file contains a list of strings that are NOT valid SQL queries.
# Each line contains a single SQL query.
```

[↑ Back to docs](good_sql_docs.md)

### `valid`

```
# This file contains a list of strings that are NOT valid SQL queries.
# Each line contains a single SQL query.
```

[↑ Back to docs](good_sql_docs.md)

### `value`

```
INSERT INTO test_table VALUES (1, 2, 'test');
INSERT INTO test_table (id, value, name) VALUES (1, 2, 'test');
INSERT INTO test_table SELECT * FROM stu...
```

[↑ Back to docs](good_sql_docs.md)


## W

### `WHERE`

```
SELECT * FROM orders;
SELECT a FROM foo WHERE a > 12 OR b > 3 AND NOT c LIMIT 10
SELECT a FROM some_schema.foo WHERE a > 12 OR b > 3 AND NOT c LIMIT 1...
```

[↑ Back to docs](good_sql_docs.md)

### `WITH`

```
-- COPY students FROM 'student.tbl';
-- COPY students FROM 'file_path' WITH FORMAT TBL;
-- COPY students FROM 'file_path' WITH FORMAT CSV;
```

[↑ Back to docs](good_sql_docs.md)


## Z

### `zipcode`

```
SELECT a FROM some_schema.foo WHERE a > 12 OR b > 3 AND NOT c LIMIT 10
SELECT col1 AS myname, col2, 'test' FROM t1, foo AS t WHERE age > 12 AND zipcod...
```

[↑ Back to docs](good_sql_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
