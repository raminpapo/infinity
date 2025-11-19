# Keywords Index: generate_mem_hnsw.py

**Source:** `tools/generate_mem_hnsw.py`
**Total Keywords:** 108

---


## A

### `ArgumentParser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate mem hnsw data for test")

```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `add_argument`

```

    parser.add_argument(
        "-g",
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `already`

```
    if os.path.exists(slt_path) and not generate_if_exist:
        print("File {}  already existed. Skip Generating.".format(slt_path))
        return
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `and`

```
# generate 'test/sql/dml/mem_index/insert_with_hnsw_index_big.slt' and 'test/data/csv/insert_with_hnsw_index_big.csv'

```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `are`

```

        slt_file.write("# Wait HNSW index chunk creation done since the chunk rows are invisiable during dumping.\n")
        slt_file.write("system ...
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `argparse`

```
import os
import argparse
import random
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `args`

```
    )
    args = parser.parse_args()
    generate(args.generate_if_exists, args.copy_dir)
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)


## B

### `batch_n`

```
def generate(generate_if_exist: bool, copy_dir: str):
    batch_n = 1000
    insert_n = 10
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `bool`

```

def generate(generate_if_exist: bool, copy_dir: str):
    batch_n = 1000
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)


## C

### `CREATE`

```
        slt_file.write(
            "CREATE TABLE {} (c1 INTEGER, c2 EMBEDDING(FLOAT, {}));\n".format(
                table_name, dim
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `chunk`

```

        slt_file.write("# Wait HNSW index chunk creation done since the chunk rows are invisiable during dumping.\n")
        slt_file.write("system ...
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `copy`

```

def generate(generate_if_exist: bool, copy_dir: str):
    batch_n = 1000
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `copy_dir`

```

def generate(generate_if_exist: bool, copy_dir: str):
    batch_n = 1000
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `creation`

```

        slt_file.write("# Wait HNSW index chunk creation done since the chunk rows are invisiable during dumping.\n")
        slt_file.write("system ...
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `csv`

```
# generate 'test/sql/dml/mem_index/insert_with_hnsw_index_big.slt' and 'test/data/csv/insert_with_hnsw_index_big.csv'

```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `csv_dir`

```

    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dml/mem_index"
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)


## D

### `DROP`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `data`

```
# generate 'test/sql/dml/mem_index/insert_with_hnsw_index_big.slt' and 'test/data/csv/insert_with_hnsw_index_big.csv'

```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `def`

```

def generate(generate_if_exist: bool, copy_dir: str):
    batch_n = 1000
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `default`

```
        type=bool,
        default=False,
        dest="generate_if_exists",
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `description`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate mem hnsw data for test")

```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `dest`

```
        default=False,
        dest="generate_if_exists",
    )
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `dim`

```
    insert_n = 10
    dim = 16
    table_name = "insert_with_hnsw_index_big"
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `dml`

```
# generate 'test/sql/dml/mem_index/insert_with_hnsw_index_big.slt' and 'test/data/csv/insert_with_hnsw_index_big.csv'

```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `done`

```

        slt_file.write("# Wait HNSW index chunk creation done since the chunk rows are invisiable during dumping.\n")
        slt_file.write("system ...
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `dumping`

```

        slt_file.write("# Wait HNSW index chunk creation done since the chunk rows are invisiable during dumping.\n")
        slt_file.write("system ...
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `during`

```

        slt_file.write("# Wait HNSW index chunk creation done since the chunk rows are invisiable during dumping.\n")
        slt_file.write("system ...
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)


## E

### `EMBEDDING`

```
        slt_file.write(
            "CREATE TABLE {} (c1 INTEGER, c2 EMBEDDING(FLOAT, {}));\n".format(
                table_name, dim
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `EXISTS`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `ef_construction`

```
    M = 16
    ef_construction = 200
    metric = "l2"
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `exist_ok`

```

    os.makedirs(csv_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `existed`

```
    if os.path.exists(slt_path) and not generate_if_exist:
        print("File {}  already existed. Skip Generating.".format(slt_path))
        return
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `exists`

```

    if os.path.exists(slt_path) and not generate_if_exist:
        print("File {}  already existed. Skip Generating.".format(slt_path))
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)


## F

### `FLOAT`

```
        slt_file.write(
            "CREATE TABLE {} (c1 INTEGER, c2 EMBEDDING(FLOAT, {}));\n".format(
                table_name, dim
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `FROM`

```
            slt_file.write(
                "SELECT c1 FROM {} SEARCH MATCH VECTOR (c2, [{}], 'float', '{}', 1) WITH (ef = {});\n".format(
           ...
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `False`

```
        type=bool,
        default=False,
        dest="generate_if_exists",
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `File`

```
    if os.path.exists(slt_path) and not generate_if_exist:
        print("File {}  already existed. Skip Generating.".format(slt_path))
        return
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `float`

```
            slt_file.write(
                "SELECT c1 FROM {} SEARCH MATCH VECTOR (c2, [{}], 'float', '{}', 1) WITH (ef = {});\n".format(
           ...
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `for`

```
    slt_dir = "./test/sql/dml/mem_index"
    slt_name = "/{}.slt".format(table_name)

```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `format`

```
    slt_dir = "./test/sql/dml/mem_index"
    slt_name = "/{}.slt".format(table_name)

```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)


## G

### `Generate`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate mem hnsw data for test")

```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `Generating`

```
    if os.path.exists(slt_path) and not generate_if_exist:
        print("File {}  already existed. Skip Generating.".format(slt_path))
        return
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `generate`

```
# generate 'test/sql/dml/mem_index/insert_with_hnsw_index_big.slt' and 'test/data/csv/insert_with_hnsw_index_big.csv'

```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `generate_if_exist`

```

def generate(generate_if_exist: bool, copy_dir: str):
    batch_n = 1000
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `generate_if_exists`

```
        default=False,
        dest="generate_if_exists",
    )
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)


## H

### `HNSW`

```

        slt_file.write("# Wait HNSW index chunk creation done since the chunk rows are invisiable during dumping.\n")
        slt_file.write("system ...
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `Hnsw`

```
        slt_file.write(
            "CREATE INDEX {} ON {}(c2) USING Hnsw WITH (M = {}, ef_construction = {}, metric = {});\n".format(
               ...
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `hnsw`

```
# generate 'test/sql/dml/mem_index/insert_with_hnsw_index_big.slt' and 'test/data/csv/insert_with_hnsw_index_big.csv'

```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)


## I

### `INDEX`

```
        slt_file.write(
            "CREATE INDEX {} ON {}(c2) USING Hnsw WITH (M = {}, ef_construction = {}, metric = {});\n".format(
               ...
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `INSERT`

```
            slt_file.write("statement ok\n")
            slt_file.write("INSERT INTO {} VALUES".format(table_name))
            for j in range(batch_n...
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `INTEGER`

```
        slt_file.write(
            "CREATE TABLE {} (c1 INTEGER, c2 EMBEDDING(FLOAT, {}));\n".format(
                table_name, dim
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `INTO`

```
            slt_file.write("statement ok\n")
            slt_file.write("INSERT INTO {} VALUES".format(table_name))
            for j in range(batch_n...
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `idx1`

```
    table_name = "insert_with_hnsw_index_big"
    index_name = "idx1"
    M = 16
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `import`

```

import os
import argparse
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `index`

```
# generate 'test/sql/dml/mem_index/insert_with_hnsw_index_big.slt' and 'test/data/csv/insert_with_hnsw_index_big.csv'

```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `index_name`

```
    table_name = "insert_with_hnsw_index_big"
    index_name = "idx1"
    M = 16
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `infinity`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `insert_n`

```
    batch_n = 1000
    insert_n = 10
    dim = 16
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `insert_with_hnsw_index_big`

```
# generate 'test/sql/dml/mem_index/insert_with_hnsw_index_big.slt' and 'test/data/csv/insert_with_hnsw_index_big.csv'

```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `invisiable`

```

        slt_file.write("# Wait HNSW index chunk creation done since the chunk rows are invisiable during dumping.\n")
        slt_file.write("system ...
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)


## J

### `join`

```
                    " ({}, [{}])".format(
                        row_id, ",".join([str(row_id) for _ in range(dim)])
                    )
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)


## M

### `MATCH`

```
            slt_file.write(
                "SELECT c1 FROM {} SEARCH MATCH VECTOR (c2, [{}], 'float', '{}', 1) WITH (ef = {});\n".format(
           ...
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `makedirs`

```

    os.makedirs(csv_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `mem`

```
# generate 'test/sql/dml/mem_index/insert_with_hnsw_index_big.slt' and 'test/data/csv/insert_with_hnsw_index_big.csv'

```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `mem_index`

```
# generate 'test/sql/dml/mem_index/insert_with_hnsw_index_big.slt' and 'test/data/csv/insert_with_hnsw_index_big.csv'

```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `metric`

```
    ef_construction = 200
    metric = "l2"
    ef = 8
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)


## N

### `not`

```

    if os.path.exists(slt_path) and not generate_if_exist:
        print("File {}  already existed. Skip Generating.".format(slt_path))
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)


## O

### `open`

```

    with open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)


## P

### `parse_args`

```
    )
    args = parser.parse_args()
    generate(args.generate_if_exists, args.copy_dir)
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `parser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate mem hnsw data for test")

```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `path`

```

    slt_path = slt_dir + slt_name

```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `print`

```
    if os.path.exists(slt_path) and not generate_if_exist:
        print("File {}  already existed. Skip Generating.".format(slt_path))
        return
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)


## Q

### `query`

```
            row_id = i * batch_n + random.randint(0, batch_n - 1)
            slt_file.write("query I\n")
            slt_file.write(
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)


## R

### `randint`

```
        for i in range(insert_n):
            row_id = i * batch_n + random.randint(0, batch_n - 1)
            slt_file.write("query I\n")
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `random`

```
import argparse
import random

```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `range`

```
        row_id = 0
        for i in range(insert_n):
            slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `return`

```
        print("File {}  already existed. Skip Generating.".format(slt_path))
        return

```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `row_id`

```

        row_id = 0
        for i in range(insert_n):
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `rows`

```

        slt_file.write("# Wait HNSW index chunk creation done since the chunk rows are invisiable during dumping.\n")
        slt_file.write("system ...
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)


## S

### `SEARCH`

```
            slt_file.write(
                "SELECT c1 FROM {} SEARCH MATCH VECTOR (c2, [{}], 'float', '{}', 1) WITH (ef = {});\n".format(
           ...
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `SELECT`

```
            slt_file.write(
                "SELECT c1 FROM {} SEARCH MATCH VECTOR (c2, [{}], 'float', '{}', 1) WITH (ef = {});\n".format(
           ...
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `Skip`

```
    if os.path.exists(slt_path) and not generate_if_exist:
        print("File {}  already existed. Skip Generating.".format(slt_path))
        return
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `since`

```

        slt_file.write("# Wait HNSW index chunk creation done since the chunk rows are invisiable during dumping.\n")
        slt_file.write("system ...
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `sleep`

```
        slt_file.write("system ok\n")
        slt_file.write("sleep 1\n")
        slt_file.write("\n")
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `slt`

```
# generate 'test/sql/dml/mem_index/insert_with_hnsw_index_big.slt' and 'test/data/csv/insert_with_hnsw_index_big.csv'

```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `slt_dir`

```
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dml/mem_index"
    slt_name = "/{}.slt".format(table_name)
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `slt_file`

```

    with open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `slt_name`

```
    slt_dir = "./test/sql/dml/mem_index"
    slt_name = "/{}.slt".format(table_name)

```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `slt_path`

```

    slt_path = slt_dir + slt_name

```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `sql`

```
# generate 'test/sql/dml/mem_index/insert_with_hnsw_index_big.slt' and 'test/data/csv/insert_with_hnsw_index_big.csv'

```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `statement`

```
    with open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_na...
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `str`

```

def generate(generate_if_exist: bool, copy_dir: str):
    batch_n = 1000
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `system`

```
        slt_file.write("# Wait HNSW index chunk creation done since the chunk rows are invisiable during dumping.\n")
        slt_file.write("system o...
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)


## T

### `TABLE`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `True`

```

    os.makedirs(csv_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `table_name`

```
    dim = 16
    table_name = "insert_with_hnsw_index_big"
    index_name = "idx1"
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `test`

```
# generate 'test/sql/dml/mem_index/insert_with_hnsw_index_big.slt' and 'test/data/csv/insert_with_hnsw_index_big.csv'

```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `test_data`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `the`

```

        slt_file.write("# Wait HNSW index chunk creation done since the chunk rows are invisiable during dumping.\n")
        slt_file.write("system ...
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `type`

```
        "--generate",
        type=bool,
        default=False,
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)


## U

### `USING`

```
        slt_file.write(
            "CREATE INDEX {} ON {}(c2) USING Hnsw WITH (M = {}, ef_construction = {}, metric = {});\n".format(
               ...
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)


## V

### `VALUES`

```
            slt_file.write("statement ok\n")
            slt_file.write("INSERT INTO {} VALUES".format(table_name))
            for j in range(batch_n...
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `VECTOR`

```
            slt_file.write(
                "SELECT c1 FROM {} SEARCH MATCH VECTOR (c2, [{}], 'float', '{}', 1) WITH (ef = {});\n".format(
           ...
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `var`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)


## W

### `WITH`

```
        slt_file.write(
            "CREATE INDEX {} ON {}(c2) USING Hnsw WITH (M = {}, ef_construction = {}, metric = {});\n".format(
               ...
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `Wait`

```

        slt_file.write("# Wait HNSW index chunk creation done since the chunk rows are invisiable during dumping.\n")
        slt_file.write("system ...
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `with`

```
# generate 'test/sql/dml/mem_index/insert_with_hnsw_index_big.slt' and 'test/data/csv/insert_with_hnsw_index_big.csv'

```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)

### `write`

```
    with open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_na...
```

[↑ Back to docs](generate_mem_hnsw_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
