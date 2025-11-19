# Keywords Index: show.slt

**Source:** `test/sql/show/show.slt`
**Total Keywords:** 104

---


## A

### `ALLOCATION`

```
statement ok
SHOW MEMORY ALLOCATION;

```

[↑ Back to docs](show_slt_docs.md)

### `Alice`

```
    1,
    'Alice',
    18,
```

[↑ Back to docs](show_slt_docs.md)

### `age`

```
    name VARCHAR,
    age INT,
    score DOUBLE,
```

[↑ Back to docs](show_slt_docs.md)

### `analyzer`

```
statement ok
CREATE INDEX idx4 ON tb1 (document) USING FULLTEXT WITH (analyzer=standard);

```

[↑ Back to docs](show_slt_docs.md)

### `and`

```
    65.0,
    'Alice has a unique personality and story.',
    [0.01, 0.02, 0.03, 0.04, 0.05, 0.06, 0.07, 0.08, 0.09, 0.1, 0.11, 0.12,
```

[↑ Back to docs](show_slt_docs.md)


## B

### `BLOCK`

```
statement ok
SHOW TABLE tb1 SEGMENT 0 BLOCKS;

```

[↑ Back to docs](show_slt_docs.md)

### `BLOCKS`

```
statement ok
SHOW TABLE tb1 SEGMENT 0 BLOCKS;

```

[↑ Back to docs](show_slt_docs.md)

### `BUFFER`

```
statement ok
SHOW BUFFER;

```

[↑ Back to docs](show_slt_docs.md)

### `Bmp`

```
statement ok
CREATE INDEX idx3 ON tb1 (sparse_vector) USING Bmp WITH (block_size = 16, compress_type = compress);

```

[↑ Back to docs](show_slt_docs.md)

### `block_size`

```
statement ok
CREATE INDEX idx3 ON tb1 (sparse_vector) USING Bmp WITH (block_size = 16, compress_type = compress);

```

[↑ Back to docs](show_slt_docs.md)


## C

### `CATALOG`

```
statement ok
SHOW CATALOG;

```

[↑ Back to docs](show_slt_docs.md)

### `CHECK`

```
statement ok
SHOW CHECKPOINT

```

[↑ Back to docs](show_slt_docs.md)

### `CHECKPOINT`

```
statement ok
SHOW CHECKPOINT

```

[↑ Back to docs](show_slt_docs.md)

### `CHUNK`

```
statement ok
SHOW TABLE tb1 INDEX idx1 SEGMENT 0 CHUNKS;

```

[↑ Back to docs](show_slt_docs.md)

### `CHUNKS`

```
statement ok
SHOW TABLE tb1 INDEX idx1 SEGMENT 0 CHUNKS;

```

[↑ Back to docs](show_slt_docs.md)

### `CLEAN`

```
statement ok
CLEAN DATA;

```

[↑ Back to docs](show_slt_docs.md)

### `COLUMN`

```
statement ok
SHOW TABLE tb1 COLUMNS;

```

[↑ Back to docs](show_slt_docs.md)

### `COLUMNS`

```
statement ok
SHOW TABLE tb1 COLUMNS;

```

[↑ Back to docs](show_slt_docs.md)

### `COMPACT`

```
statement ok
SHOW COMPACT

```

[↑ Back to docs](show_slt_docs.md)

### `CONFIGS`

```
statement ok
SHOW CONFIGS;

```

[↑ Back to docs](show_slt_docs.md)

### `CREATE`

```
statement ok
CREATE database db1;

```

[↑ Back to docs](show_slt_docs.md)

### `compress`

```
statement ok
CREATE INDEX idx3 ON tb1 (sparse_vector) USING Bmp WITH (block_size = 16, compress_type = compress);

```

[↑ Back to docs](show_slt_docs.md)

### `compress_type`

```
statement ok
CREATE INDEX idx3 ON tb1 (sparse_vector) USING Bmp WITH (block_size = 16, compress_type = compress);

```

[↑ Back to docs](show_slt_docs.md)

### `connected_timestamp`

```
statement ok
SHOW SESSION VARIABLE connected_timestamp;

```

[↑ Back to docs](show_slt_docs.md)

### `cpu_usage`

```
statement ok
SHOW GLOBAL VARIABLE cpu_usage;

```

[↑ Back to docs](show_slt_docs.md)


## D

### `DATA`

```
statement ok
DROP DATABASE IF EXISTS db1;

```

[↑ Back to docs](show_slt_docs.md)

### `DATABASE`

```
statement ok
DROP DATABASE IF EXISTS db1;

```

[↑ Back to docs](show_slt_docs.md)

### `DATABASES`

```
statement ok
SHOW DATABASES;

```

[↑ Back to docs](show_slt_docs.md)

### `DOUBLE`

```
    age INT,
    score DOUBLE,
    document VARCHAR,
```

[↑ Back to docs](show_slt_docs.md)

### `DROP`

```
statement ok
DROP DATABASE IF EXISTS db1;

```

[↑ Back to docs](show_slt_docs.md)

### `database`

```
statement ok
CREATE database db1;

```

[↑ Back to docs](show_slt_docs.md)

### `db1`

```
statement ok
DROP DATABASE IF EXISTS db1;

```

[↑ Back to docs](show_slt_docs.md)

### `default_db`

```
statement ok
USE default_db;

```

[↑ Back to docs](show_slt_docs.md)

### `description`

```
# name: test/sql/show/show.slt
# description: Test show on various statements
# group: [show]
```

[↑ Back to docs](show_slt_docs.md)

### `document`

```
    score DOUBLE,
    document VARCHAR,
    vector1 EMBEDDING(FLOAT,128),
```

[↑ Back to docs](show_slt_docs.md)


## E

### `EMBEDDING`

```
    document VARCHAR,
    vector1 EMBEDDING(FLOAT,128),
    tensor_vector TENSOR(FLOAT,128),
```

[↑ Back to docs](show_slt_docs.md)

### `EXISTS`

```
statement ok
DROP DATABASE IF EXISTS db1;

```

[↑ Back to docs](show_slt_docs.md)

### `ef_construction`

```
statement ok
CREATE INDEX idx1 ON tb1 (vector1) USING Hnsw WITH (M = 16, ef_construction = 200, metric = l2);

```

[↑ Back to docs](show_slt_docs.md)


## F

### `FILES`

```
statement ok
SHOW PROFILES;

```

[↑ Back to docs](show_slt_docs.md)

### `FLOAT`

```
    document VARCHAR,
    vector1 EMBEDDING(FLOAT,128),
    tensor_vector TENSOR(FLOAT,128),
```

[↑ Back to docs](show_slt_docs.md)

### `FLUSH`

```
statement ok
FLUSH DATA;

```

[↑ Back to docs](show_slt_docs.md)

### `FULLTEXT`

```
statement ok
CREATE INDEX idx4 ON tb1 (document) USING FULLTEXT WITH (analyzer=standard);

```

[↑ Back to docs](show_slt_docs.md)


## G

### `GLOBAL`

```
statement ok
SHOW GLOBAL VARIABLES;

```

[↑ Back to docs](show_slt_docs.md)

### `group`

```
# description: Test show on various statements
# group: [show]

```

[↑ Back to docs](show_slt_docs.md)


## H

### `HISTORY`

```
statement ok
SHOW TRANSACTION HISTORY;

```

[↑ Back to docs](show_slt_docs.md)

### `Hnsw`

```
statement ok
CREATE INDEX idx1 ON tb1 (vector1) USING Hnsw WITH (M = 16, ef_construction = 200, metric = l2);

```

[↑ Back to docs](show_slt_docs.md)

### `has`

```
    65.0,
    'Alice has a unique personality and story.',
    [0.01, 0.02, 0.03, 0.04, 0.05, 0.06, 0.07, 0.08, 0.09, 0.1, 0.11, 0.12,
```

[↑ Back to docs](show_slt_docs.md)


## I

### `IMPORT`

```
statement ok
SHOW IMPORT

```

[↑ Back to docs](show_slt_docs.md)

### `INDEX`

```
statement ok
CREATE INDEX idx1 ON tb1 (vector1) USING Hnsw WITH (M = 16, ef_construction = 200, metric = l2);

```

[↑ Back to docs](show_slt_docs.md)

### `INSERT`

```
statement ok
INSERT INTO tb1 VALUES (
    1,
```

[↑ Back to docs](show_slt_docs.md)

### `INT`

```
CREATE TABLE tb1 (
    num INT,
    name VARCHAR,
```

[↑ Back to docs](show_slt_docs.md)

### `INTO`

```
statement ok
INSERT INTO tb1 VALUES (
    1,
```

[↑ Back to docs](show_slt_docs.md)

### `IVF`

```
statement ok
CREATE INDEX idx2 ON tb1 (vector1) USING IVF WITH (metric = l2);

```

[↑ Back to docs](show_slt_docs.md)

### `idx1`

```
statement ok
CREATE INDEX idx1 ON tb1 (vector1) USING Hnsw WITH (M = 16, ef_construction = 200, metric = l2);

```

[↑ Back to docs](show_slt_docs.md)

### `idx2`

```
statement ok
CREATE INDEX idx2 ON tb1 (vector1) USING IVF WITH (metric = l2);

```

[↑ Back to docs](show_slt_docs.md)

### `idx3`

```
statement ok
CREATE INDEX idx3 ON tb1 (sparse_vector) USING Bmp WITH (block_size = 16, compress_type = compress);

```

[↑ Back to docs](show_slt_docs.md)

### `idx4`

```
statement ok
CREATE INDEX idx4 ON tb1 (document) USING FULLTEXT WITH (analyzer=standard);

```

[↑ Back to docs](show_slt_docs.md)

### `idx5`

```
statement ok
CREATE INDEX idx5 ON tb1 (age);

```

[↑ Back to docs](show_slt_docs.md)


## L

### `LOGS`

```
statement ok
SHOW LOGS;

```

[↑ Back to docs](show_slt_docs.md)


## M

### `MEMORY`

```
statement ok
SHOW MEMORY;

```

[↑ Back to docs](show_slt_docs.md)

### `metric`

```
statement ok
CREATE INDEX idx1 ON tb1 (vector1) USING Hnsw WITH (M = 16, ef_construction = 200, metric = l2);

```

[↑ Back to docs](show_slt_docs.md)


## N

### `name`

```
# name: test/sql/show/show.slt
# description: Test show on various statements
```

[↑ Back to docs](show_slt_docs.md)

### `num`

```
CREATE TABLE tb1 (
    num INT,
    name VARCHAR,
```

[↑ Back to docs](show_slt_docs.md)


## O

### `OBJECTS`

```
statement ok
SHOW PERSISTENCE OBJECTS;

```

[↑ Back to docs](show_slt_docs.md)

### `OPTIMIZE`

```
statement ok
SHOW OPTIMIZE

```

[↑ Back to docs](show_slt_docs.md)


## P

### `PERSISTENCE`

```
statement ok
SHOW PERSISTENCE FILES;

```

[↑ Back to docs](show_slt_docs.md)

### `PROFILES`

```
statement ok
SHOW PROFILES;

```

[↑ Back to docs](show_slt_docs.md)

### `personality`

```
    65.0,
    'Alice has a unique personality and story.',
    [0.01, 0.02, 0.03, 0.04, 0.05, 0.06, 0.07, 0.08, 0.09, 0.1, 0.11, 0.12,
```

[↑ Back to docs](show_slt_docs.md)


## Q

### `QUERIES`

```
statement ok
SHOW QUERIES;

```

[↑ Back to docs](show_slt_docs.md)


## S

### `SEGMENT`

```
statement ok
SHOW TABLE tb1 SEGMENTS;

```

[↑ Back to docs](show_slt_docs.md)

### `SEGMENTS`

```
statement ok
SHOW TABLE tb1 SEGMENTS;

```

[↑ Back to docs](show_slt_docs.md)

### `SESSION`

```
statement ok
SHOW SESSION VARIABLES;

```

[↑ Back to docs](show_slt_docs.md)

### `SHOW`

```
statement ok
SHOW DATABASES;

```

[↑ Back to docs](show_slt_docs.md)

### `SPARSE`

```
    tensor_vector TENSOR(FLOAT,128),
    sparse_vector SPARSE(FLOAT,30000)
);
```

[↑ Back to docs](show_slt_docs.md)

### `SYSTEM`

```
statement ok
CHECK SYSTEM;

```

[↑ Back to docs](show_slt_docs.md)

### `score`

```
    age INT,
    score DOUBLE,
    document VARCHAR,
```

[↑ Back to docs](show_slt_docs.md)

### `show`

```
# name: test/sql/show/show.slt
# description: Test show on various statements
```

[↑ Back to docs](show_slt_docs.md)

### `slt`

```
# name: test/sql/show/show.slt
# description: Test show on various statements
```

[↑ Back to docs](show_slt_docs.md)

### `sparse_vector`

```
    tensor_vector TENSOR(FLOAT,128),
    sparse_vector SPARSE(FLOAT,30000)
);
```

[↑ Back to docs](show_slt_docs.md)

### `sql`

```
# name: test/sql/show/show.slt
# description: Test show on various statements
```

[↑ Back to docs](show_slt_docs.md)

### `standard`

```
statement ok
CREATE INDEX idx4 ON tb1 (document) USING FULLTEXT WITH (analyzer=standard);

```

[↑ Back to docs](show_slt_docs.md)

### `statement`

```
# name: test/sql/show/show.slt
# description: Test show on various statements
# group: [show]
```

[↑ Back to docs](show_slt_docs.md)

### `statements`

```
# name: test/sql/show/show.slt
# description: Test show on various statements
# group: [show]
```

[↑ Back to docs](show_slt_docs.md)

### `story`

```
    65.0,
    'Alice has a unique personality and story.',
    [0.01, 0.02, 0.03, 0.04, 0.05, 0.06, 0.07, 0.08, 0.09, 0.1, 0.11, 0.12,
```

[↑ Back to docs](show_slt_docs.md)


## T

### `TABLE`

```
statement ok
DROP TABLE IF EXISTS tb1;

```

[↑ Back to docs](show_slt_docs.md)

### `TABLES`

```
statement ok
SHOW TABLES;

```

[↑ Back to docs](show_slt_docs.md)

### `TASKS`

```
statement ok
SHOW TASKS

```

[↑ Back to docs](show_slt_docs.md)

### `TENSOR`

```
    vector1 EMBEDDING(FLOAT,128),
    tensor_vector TENSOR(FLOAT,128),
    sparse_vector SPARSE(FLOAT,30000)
```

[↑ Back to docs](show_slt_docs.md)

### `TRANSACTION`

```
statement ok
SHOW TRANSACTION HISTORY;

```

[↑ Back to docs](show_slt_docs.md)

### `TRANSACTIONS`

```
statement ok
SHOW TRANSACTIONS;

```

[↑ Back to docs](show_slt_docs.md)

### `Test`

```
# name: test/sql/show/show.slt
# description: Test show on various statements
# group: [show]
```

[↑ Back to docs](show_slt_docs.md)

### `tb1`

```
statement ok
DROP TABLE IF EXISTS tb1;

```

[↑ Back to docs](show_slt_docs.md)

### `tensor_vector`

```
    vector1 EMBEDDING(FLOAT,128),
    tensor_vector TENSOR(FLOAT,128),
    sparse_vector SPARSE(FLOAT,30000)
```

[↑ Back to docs](show_slt_docs.md)

### `test`

```
# name: test/sql/show/show.slt
# description: Test show on various statements
```

[↑ Back to docs](show_slt_docs.md)


## U

### `USE`

```
statement ok
USE db1;

```

[↑ Back to docs](show_slt_docs.md)

### `USING`

```
statement ok
CREATE INDEX idx1 ON tb1 (vector1) USING Hnsw WITH (M = 16, ef_construction = 200, metric = l2);

```

[↑ Back to docs](show_slt_docs.md)

### `unique`

```
    65.0,
    'Alice has a unique personality and story.',
    [0.01, 0.02, 0.03, 0.04, 0.05, 0.06, 0.07, 0.08, 0.09, 0.1, 0.11, 0.12,
```

[↑ Back to docs](show_slt_docs.md)


## V

### `VALUES`

```
statement ok
INSERT INTO tb1 VALUES (
    1,
```

[↑ Back to docs](show_slt_docs.md)

### `VARCHAR`

```
    num INT,
    name VARCHAR,
    age INT,
```

[↑ Back to docs](show_slt_docs.md)

### `VARIABLE`

```
statement ok
SHOW GLOBAL VARIABLES;

```

[↑ Back to docs](show_slt_docs.md)

### `VARIABLES`

```
statement ok
SHOW GLOBAL VARIABLES;

```

[↑ Back to docs](show_slt_docs.md)

### `various`

```
# name: test/sql/show/show.slt
# description: Test show on various statements
# group: [show]
```

[↑ Back to docs](show_slt_docs.md)

### `vector1`

```
    document VARCHAR,
    vector1 EMBEDDING(FLOAT,128),
    tensor_vector TENSOR(FLOAT,128),
```

[↑ Back to docs](show_slt_docs.md)


## W

### `WITH`

```
statement ok
CREATE INDEX idx1 ON tb1 (vector1) USING Hnsw WITH (M = 16, ef_construction = 200, metric = l2);

```

[↑ Back to docs](show_slt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
