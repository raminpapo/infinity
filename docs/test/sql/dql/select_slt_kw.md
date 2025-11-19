# Keywords Index: select.slt

**Source:** `test/sql/dql/select.slt`
**Total Keywords:** 42

---


## A

### `ASC`

```
#query ITI
#SELECT * FROM select1 ORDER by age ASC;
#----
```

[↑ Back to docs](select_slt_docs.md)

### `abc`

```
query T
SELECT 'abc';
----
```

[↑ Back to docs](select_slt_docs.md)

### `abccccccccccccccccccccccccccccccccccccccccc`

```
query T
SELECT 'abccccccccccccccccccccccccccccccccccccccccc';
----
```

[↑ Back to docs](select_slt_docs.md)

### `age`

```
statement ok
CREATE TABLE select1 (id INTEGER PRIMARY KEY, name VARCHAR, age INTEGER);

```

[↑ Back to docs](select_slt_docs.md)


## C

### `COPY`

```
query I
COPY select2 FROM '/var/infinity/test_data/nation.csv' WITH ( DELIMITER ',', FORMAT CSV );
----
```

[↑ Back to docs](select_slt_docs.md)

### `CREATE`

```
statement ok
CREATE TABLE select1 (id INTEGER PRIMARY KEY, name VARCHAR, age INTEGER);

```

[↑ Back to docs](select_slt_docs.md)

### `CSV`

```
query I
COPY select2 FROM '/var/infinity/test_data/nation.csv' WITH ( DELIMITER ',', FORMAT CSV );
----
```

[↑ Back to docs](select_slt_docs.md)

### `copy`

```

# copy data from csv file
query I
```

[↑ Back to docs](select_slt_docs.md)

### `csv`

```

# copy data from csv file
query I
```

[↑ Back to docs](select_slt_docs.md)


## D

### `DELIMITER`

```
query I
COPY select2 FROM '/var/infinity/test_data/nation.csv' WITH ( DELIMITER ',', FORMAT CSV );
----
```

[↑ Back to docs](select_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS select1;

```

[↑ Back to docs](select_slt_docs.md)

### `data`

```

# copy data from csv file
query I
```

[↑ Back to docs](select_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS select1;

```

[↑ Back to docs](select_slt_docs.md)


## F

### `FORMAT`

```
query I
COPY select2 FROM '/var/infinity/test_data/nation.csv' WITH ( DELIMITER ',', FORMAT CSV );
----
```

[↑ Back to docs](select_slt_docs.md)

### `FROM`

```
query I
COPY select2 FROM '/var/infinity/test_data/nation.csv' WITH ( DELIMITER ',', FORMAT CSV );
----
```

[↑ Back to docs](select_slt_docs.md)

### `file`

```

# copy data from csv file
query I
```

[↑ Back to docs](select_slt_docs.md)

### `from`

```

# copy data from csv file
query I
```

[↑ Back to docs](select_slt_docs.md)


## I

### `III`

```

query III
SELECT * from select3;
```

[↑ Back to docs](select_slt_docs.md)

### `INSERT`

```
statement ok
INSERT INTO select3 VALUES(0,1,2),(3,4,5),(6,7,8);

```

[↑ Back to docs](select_slt_docs.md)

### `INTEGER`

```
statement ok
CREATE TABLE select1 (id INTEGER PRIMARY KEY, name VARCHAR, age INTEGER);

```

[↑ Back to docs](select_slt_docs.md)

### `INTO`

```
statement ok
INSERT INTO select3 VALUES(0,1,2),(3,4,5),(6,7,8);

```

[↑ Back to docs](select_slt_docs.md)

### `ITI`

```

#query ITI
#SELECT * FROM select1 ORDER by age ASC;
```

[↑ Back to docs](select_slt_docs.md)

### `infinity`

```
query I
COPY select2 FROM '/var/infinity/test_data/nation.csv' WITH ( DELIMITER ',', FORMAT CSV );
----
```

[↑ Back to docs](select_slt_docs.md)


## J

### `Jane`

```
#----
#2 Jane 25
#1 John 30
```

[↑ Back to docs](select_slt_docs.md)

### `John`

```
#2 Jane 25
#1 John 30

```

[↑ Back to docs](select_slt_docs.md)


## K

### `KEY`

```
statement ok
CREATE TABLE select1 (id INTEGER PRIMARY KEY, name VARCHAR, age INTEGER);

```

[↑ Back to docs](select_slt_docs.md)


## N

### `name`

```
statement ok
CREATE TABLE select1 (id INTEGER PRIMARY KEY, name VARCHAR, age INTEGER);

```

[↑ Back to docs](select_slt_docs.md)

### `nation`

```
query I
COPY select2 FROM '/var/infinity/test_data/nation.csv' WITH ( DELIMITER ',', FORMAT CSV );
----
```

[↑ Back to docs](select_slt_docs.md)


## O

### `ORDER`

```
#query ITI
#SELECT * FROM select1 ORDER by age ASC;
#----
```

[↑ Back to docs](select_slt_docs.md)


## P

### `PRIMARY`

```
statement ok
CREATE TABLE select1 (id INTEGER PRIMARY KEY, name VARCHAR, age INTEGER);

```

[↑ Back to docs](select_slt_docs.md)


## Q

### `query`

```
# copy data from csv file
query I
COPY select2 FROM '/var/infinity/test_data/nation.csv' WITH ( DELIMITER ',', FORMAT CSV );
```

[↑ Back to docs](select_slt_docs.md)


## S

### `SELECT`

```
#query ITI
#SELECT * FROM select1 ORDER by age ASC;
#----
```

[↑ Back to docs](select_slt_docs.md)

### `select1`

```
statement ok
DROP TABLE IF EXISTS select1;

```

[↑ Back to docs](select_slt_docs.md)

### `select2`

```
statement ok
DROP TABLE IF EXISTS select2;

```

[↑ Back to docs](select_slt_docs.md)

### `select3`

```
statement ok
DROP TABLE IF EXISTS select3;

```

[↑ Back to docs](select_slt_docs.md)

### `statement`

```
statement ok
DROP TABLE IF EXISTS select1;
```

[↑ Back to docs](select_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS select1;

```

[↑ Back to docs](select_slt_docs.md)

### `test_data`

```
query I
COPY select2 FROM '/var/infinity/test_data/nation.csv' WITH ( DELIMITER ',', FORMAT CSV );
----
```

[↑ Back to docs](select_slt_docs.md)


## V

### `VALUES`

```
statement ok
INSERT INTO select3 VALUES(0,1,2),(3,4,5),(6,7,8);

```

[↑ Back to docs](select_slt_docs.md)

### `VARCHAR`

```
statement ok
CREATE TABLE select1 (id INTEGER PRIMARY KEY, name VARCHAR, age INTEGER);

```

[↑ Back to docs](select_slt_docs.md)

### `var`

```
query I
COPY select2 FROM '/var/infinity/test_data/nation.csv' WITH ( DELIMITER ',', FORMAT CSV );
----
```

[↑ Back to docs](select_slt_docs.md)


## W

### `WITH`

```
query I
COPY select2 FROM '/var/infinity/test_data/nation.csv' WITH ( DELIMITER ',', FORMAT CSV );
----
```

[↑ Back to docs](select_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
