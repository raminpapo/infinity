# Keywords Index: basic.slt

**Source:** `test/sql/basic.slt`
**Total Keywords:** 50

---


## B

### `basic`

```
# name: test/sql/basic.slt
# description: Test basic sql statement for sample
```

[↑ Back to docs](basic_slt_docs.md)


## C

### `COPY`

```
query I
COPY NATION FROM '/var/infinity/test_data/nation.csv' WITH ( DELIMITER ',', FORMAT CSV );
----
```

[↑ Back to docs](basic_slt_docs.md)

### `CREATE`

```
statement error
CREATE TABLE NATION (
    N_NATIONKEY  INT NOT NULL,
```

[↑ Back to docs](basic_slt_docs.md)

### `CSV`

```
query I
COPY NATION FROM '/var/infinity/test_data/nation.csv' WITH ( DELIMITER ',', FORMAT CSV );
----
```

[↑ Back to docs](basic_slt_docs.md)

### `Clean`

```

# Clean up
statement ok
```

[↑ Back to docs](basic_slt_docs.md)

### `commas`

```

# Parse error More commas
statement error
```

[↑ Back to docs](basic_slt_docs.md)

### `copy`

```

# copy data from csv file
query I
```

[↑ Back to docs](basic_slt_docs.md)

### `csv`

```

# copy data from csv file
query I
```

[↑ Back to docs](basic_slt_docs.md)


## D

### `DELIMITER`

```
query I
COPY NATION FROM '/var/infinity/test_data/nation.csv' WITH ( DELIMITER ',', FORMAT CSV );
----
```

[↑ Back to docs](basic_slt_docs.md)

### `DROP`

```
statement ok
DROP TABLE IF EXISTS NATION;

```

[↑ Back to docs](basic_slt_docs.md)

### `data`

```

# copy data from csv file
query I
```

[↑ Back to docs](basic_slt_docs.md)

### `description`

```
# name: test/sql/basic.slt
# description: Test basic sql statement for sample
# group: [basic]
```

[↑ Back to docs](basic_slt_docs.md)


## E

### `EXISTS`

```
statement ok
DROP TABLE IF EXISTS NATION;

```

[↑ Back to docs](basic_slt_docs.md)

### `Expecting`

```

# Expecting IDENTIFIER or PRIMARY or UNIQUE
statement error
```

[↑ Back to docs](basic_slt_docs.md)

### `error`

```
# Expecting IDENTIFIER or PRIMARY or UNIQUE
statement error
CREATE TABLE NATION (
```

[↑ Back to docs](basic_slt_docs.md)


## F

### `FORMAT`

```
query I
COPY NATION FROM '/var/infinity/test_data/nation.csv' WITH ( DELIMITER ',', FORMAT CSV );
----
```

[↑ Back to docs](basic_slt_docs.md)

### `FROM`

```
query I
COPY NATION FROM '/var/infinity/test_data/nation.csv' WITH ( DELIMITER ',', FORMAT CSV );
----
```

[↑ Back to docs](basic_slt_docs.md)

### `file`

```

# copy data from csv file
query I
```

[↑ Back to docs](basic_slt_docs.md)

### `for`

```
# name: test/sql/basic.slt
# description: Test basic sql statement for sample
# group: [basic]
```

[↑ Back to docs](basic_slt_docs.md)

### `from`

```

# copy data from csv file
query I
```

[↑ Back to docs](basic_slt_docs.md)


## G

### `group`

```
# description: Test basic sql statement for sample
# group: [basic]

```

[↑ Back to docs](basic_slt_docs.md)


## I

### `IDENTIFIER`

```

# Expecting IDENTIFIER or PRIMARY or UNIQUE
statement error
```

[↑ Back to docs](basic_slt_docs.md)

### `INT`

```
CREATE TABLE NATION (
    N_NATIONKEY  INT NOT NULL,
    N_REGIONKEY  INT NOT NULL,
```

[↑ Back to docs](basic_slt_docs.md)

### `infinity`

```
query I
COPY NATION FROM '/var/infinity/test_data/nation.csv' WITH ( DELIMITER ',', FORMAT CSV );
----
```

[↑ Back to docs](basic_slt_docs.md)


## M

### `More`

```

# Parse error More commas
statement error
```

[↑ Back to docs](basic_slt_docs.md)


## N

### `NATION`

```
statement ok
DROP TABLE IF EXISTS NATION;

```

[↑ Back to docs](basic_slt_docs.md)

### `NOT`

```
CREATE TABLE NATION (
    N_NATIONKEY  INT NOT NULL,
    N_REGIONKEY  INT NOT NULL,
```

[↑ Back to docs](basic_slt_docs.md)

### `NULL`

```
CREATE TABLE NATION (
    N_NATIONKEY  INT NOT NULL,
    N_REGIONKEY  INT NOT NULL,
```

[↑ Back to docs](basic_slt_docs.md)

### `N_NATIONKEY`

```
CREATE TABLE NATION (
    N_NATIONKEY  INT NOT NULL,
    N_REGIONKEY  INT NOT NULL,
```

[↑ Back to docs](basic_slt_docs.md)

### `N_REGIONKEY`

```
    N_NATIONKEY  INT NOT NULL,
    N_REGIONKEY  INT NOT NULL,
);
```

[↑ Back to docs](basic_slt_docs.md)

### `name`

```
# name: test/sql/basic.slt
# description: Test basic sql statement for sample
```

[↑ Back to docs](basic_slt_docs.md)

### `nation`

```
query I
COPY NATION FROM '/var/infinity/test_data/nation.csv' WITH ( DELIMITER ',', FORMAT CSV );
----
```

[↑ Back to docs](basic_slt_docs.md)


## O

### `only`

```

# Parse only support
statement ok
```

[↑ Back to docs](basic_slt_docs.md)


## P

### `PRIMARY`

```

# Expecting IDENTIFIER or PRIMARY or UNIQUE
statement error
```

[↑ Back to docs](basic_slt_docs.md)

### `Parse`

```

# Parse error More commas
statement error
```

[↑ Back to docs](basic_slt_docs.md)


## Q

### `query`

```
# copy data from csv file
query I
COPY NATION FROM '/var/infinity/test_data/nation.csv' WITH ( DELIMITER ',', FORMAT CSV );
```

[↑ Back to docs](basic_slt_docs.md)


## R

### `ROW_ID`

```
query I
SELECT N_NATIONKEY, ROW_ID() FROM NATION;
----
```

[↑ Back to docs](basic_slt_docs.md)


## S

### `SELECT`

```
query I
SELECT N_NATIONKEY FROM NATION;
----
```

[↑ Back to docs](basic_slt_docs.md)

### `sample`

```
# name: test/sql/basic.slt
# description: Test basic sql statement for sample
# group: [basic]
```

[↑ Back to docs](basic_slt_docs.md)

### `slt`

```
# name: test/sql/basic.slt
# description: Test basic sql statement for sample
```

[↑ Back to docs](basic_slt_docs.md)

### `sql`

```
# name: test/sql/basic.slt
# description: Test basic sql statement for sample
```

[↑ Back to docs](basic_slt_docs.md)

### `statement`

```
# name: test/sql/basic.slt
# description: Test basic sql statement for sample
# group: [basic]
```

[↑ Back to docs](basic_slt_docs.md)

### `support`

```

# Parse only support
statement ok
```

[↑ Back to docs](basic_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS NATION;

```

[↑ Back to docs](basic_slt_docs.md)

### `Test`

```
# name: test/sql/basic.slt
# description: Test basic sql statement for sample
# group: [basic]
```

[↑ Back to docs](basic_slt_docs.md)

### `test`

```
# name: test/sql/basic.slt
# description: Test basic sql statement for sample
```

[↑ Back to docs](basic_slt_docs.md)

### `test_data`

```
query I
COPY NATION FROM '/var/infinity/test_data/nation.csv' WITH ( DELIMITER ',', FORMAT CSV );
----
```

[↑ Back to docs](basic_slt_docs.md)


## U

### `UNIQUE`

```

# Expecting IDENTIFIER or PRIMARY or UNIQUE
statement error
```

[↑ Back to docs](basic_slt_docs.md)


## V

### `var`

```
query I
COPY NATION FROM '/var/infinity/test_data/nation.csv' WITH ( DELIMITER ',', FORMAT CSV );
----
```

[↑ Back to docs](basic_slt_docs.md)


## W

### `WITH`

```
query I
COPY NATION FROM '/var/infinity/test_data/nation.csv' WITH ( DELIMITER ',', FORMAT CSV );
----
```

[↑ Back to docs](basic_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
