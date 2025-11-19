# Keywords Index: generate_hnsw_with_delete.py

**Source:** `tools/generate_hnsw_with_delete.py`
**Total Keywords:** 130

---


## A

### `ArgumentParser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate top data for test")

```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `add_argument`

```

    parser.add_argument(
        "-g",
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `already`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, csv_path
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `and`

```
# generate 'test/sql/dml/delete/test_delete_with_hnsw_big.slt' and 'test/data/csv/test_delete_with_hnsw_big.csv'

```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `argparse`

```
import os
import argparse
import random
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `args`

```
    )
    args = parser.parse_args()
    generate(args.generate_if_exists, args.copy_dir)
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `assert`

```
            if v_after >= row_n:
                assert v_before >= 0
                delete_nearest[v_d] = v_before
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)


## B

### `being`

```
    diff = 0.1
    p = 2  # 1/p is the probability of a row being deleted
    embedding_len = 10
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `bool`

```

def generate(generate_if_exists: bool, copy: bool):
    row_n = 10
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)


## C

### `COPY`

```
        slt_file.write(
            "COPY {} FROM '/var/infinity/test_data/{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(
                table_na...
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `CREATE`

```
        slt_file.write(
            "CREATE TABLE {} (c1 EMBEDDING(FLOAT, {}), c2 INTEGER);\n".format(
                table_name, embedding_len
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `CSV`

```
        slt_file.write(
            "COPY {} FROM '/var/infinity/test_data/{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(
                table_na...
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `copy`

```

def generate(generate_if_exists: bool, copy: bool):
    row_n = 10
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `copy_dir`

```

    copy_dir = "/var/infinity/test_data"
    copy_path = copy_dir + "/" + csv_name
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `copy_path`

```
    copy_dir = "/var/infinity/test_data"
    copy_path = copy_dir + "/" + csv_name

```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `csv`

```
# generate 'test/sql/dml/delete/test_delete_with_hnsw_big.slt' and 'test/data/csv/test_delete_with_hnsw_big.csv'

```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `csv_dir`

```

    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dml/delete"
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `csv_file`

```

    with open(csv_path, "w") as csv_file:
        for v_x, v_y in zip(x, y):
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `csv_name`

```
    slt_dir = "./test/sql/dml/delete"
    csv_name = "{}.csv".format(table_name)
    slt_name = "{}.slt".format(table_name)
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `csv_path`

```

    csv_path = csv_dir + "/" + csv_name
    slt_path = slt_dir + "/" + slt_name
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)


## D

### `DELETE`

```
        slt_file.write("statement ok\n")
        slt_file.write("DELETE FROM {} WHERE c2 = 1;\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `DELIMITER`

```
        slt_file.write(
            "COPY {} FROM '/var/infinity/test_data/{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(
                table_na...
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `DROP`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `data`

```
# generate 'test/sql/dml/delete/test_delete_with_hnsw_big.slt' and 'test/data/csv/test_delete_with_hnsw_big.csv'

```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `def`

```

def generate(generate_if_exists: bool, copy: bool):
    row_n = 10
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `default`

```
        type=bool,
        default=False,
        dest="generate_if_exists",
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `delete`

```
# generate 'test/sql/dml/delete/test_delete_with_hnsw_big.slt' and 'test/data/csv/test_delete_with_hnsw_big.csv'

```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `delete_n_1`

```
    delete_n_all = row_n // p
    delete_n_1 = delete_n_all // 2

```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `delete_n_all`

```

    delete_n_all = row_n // p
    delete_n_1 = delete_n_all // 2
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `delete_nearest`

```
    def find_nearest(delete_set: set[int]) -> dict[int, int]:
        delete_nearest = {}
        for v_d in delete_set:
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `delete_nearest_1`

```

    delete_nearest_1 = find_nearest(delete_x_1)
    delete_nearest_all = find_nearest(delete_x_all)
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `delete_nearest_all`

```
    delete_nearest_1 = find_nearest(delete_x_1)
    delete_nearest_all = find_nearest(delete_x_all)

```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `delete_set`

```

    def find_nearest(delete_set: set[int]) -> dict[int, int]:
        delete_nearest = {}
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `delete_x_1`

```
    delete_x_all_list = random.sample(range(row_n), delete_n_all)
    delete_x_1 = {
        delete_x_all_list[i] for i in random.sample(range(delete_...
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `delete_x_all`

```

    delete_x_all_list = random.sample(range(row_n), delete_n_all)
    delete_x_1 = {
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `delete_x_all_list`

```

    delete_x_all_list = random.sample(range(row_n), delete_n_all)
    delete_x_1 = {
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `deleted`

```
    diff = 0.1
    p = 2  # 1/p is the probability of a row being deleted
    embedding_len = 10
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `description`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate top data for test")

```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `dest`

```
        default=False,
        dest="generate_if_exists",
    )
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `dict`

```

    def find_nearest(delete_set: set[int]) -> dict[int, int]:
        delete_nearest = {}
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `diff`

```
    index_name = "hnsw_index"
    diff = 0.1
    p = 2  # 1/p is the probability of a row being deleted
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `dml`

```
# generate 'test/sql/dml/delete/test_delete_with_hnsw_big.slt' and 'test/data/csv/test_delete_with_hnsw_big.csv'

```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)


## E

### `EMBEDDING`

```
        slt_file.write(
            "CREATE TABLE {} (c1 EMBEDDING(FLOAT, {}), c2 INTEGER);\n".format(
                table_name, embedding_len
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `EXISTS`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `ef_construction`

```
        slt_file.write(
            "CREATE INDEX {} ON {}(c1) USING HNSW WITH (M = 100, ef_construction = 100, metric = l2);\n".format(
             ...
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `elif`

```
                delete_nearest[v_d] = v_before
            elif v_before < 0:
                delete_nearest[v_d] = v_after
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `else`

```

    y = [1 if v in delete_x_1 else (2 if v in delete_x_all else 0) for v in x]

```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `embedding_len`

```
    p = 2  # 1/p is the probability of a row being deleted
    embedding_len = 10

```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `exist_ok`

```

    os.makedirs(csv_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `existed`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, csv_path
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `exists`

```

def generate(generate_if_exists: bool, copy: bool):
    row_n = 10
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)


## F

### `FLOAT`

```
        slt_file.write(
            "CREATE TABLE {} (c1 EMBEDDING(FLOAT, {}), c2 INTEGER);\n".format(
                table_name, embedding_len
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `FORMAT`

```
        slt_file.write(
            "COPY {} FROM '/var/infinity/test_data/{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(
                table_na...
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `FROM`

```
        slt_file.write(
            "COPY {} FROM '/var/infinity/test_data/{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(
                table_na...
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `False`

```
        type=bool,
        default=False,
        dest="generate_if_exists",
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `File`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, csv_path
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `find_nearest`

```

    def find_nearest(delete_set: set[int]) -> dict[int, int]:
        delete_nearest = {}
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `float`

```

    def to_result_embedding(v: float) -> str:
        return ",".join([str(v) for i in range(embedding_len)])
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `for`

```
    def to_result_embedding(v: float) -> str:
        return ",".join([str(v) for i in range(embedding_len)])

```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `format`

```
    slt_dir = "./test/sql/dml/delete"
    csv_name = "{}.csv".format(table_name)
    slt_name = "{}.slt".format(table_name)
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)


## G

### `Generate`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate top data for test")

```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `Generating`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, csv_path
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `generate`

```
# generate 'test/sql/dml/delete/test_delete_with_hnsw_big.slt' and 'test/data/csv/test_delete_with_hnsw_big.csv'

```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `generate_if_exists`

```

def generate(generate_if_exists: bool, copy: bool):
    row_n = 10
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)


## H

### `HNSW`

```
        slt_file.write(
            "CREATE INDEX {} ON {}(c1) USING HNSW WITH (M = 100, ef_construction = 100, metric = l2);\n".format(
             ...
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `hnsw_index`

```
    table_name = "test_delete_with_hnsw_big"
    index_name = "hnsw_index"
    diff = 0.1
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)


## I

### `INDEX`

```
        slt_file.write(
            "CREATE INDEX {} ON {}(c1) USING HNSW WITH (M = 100, ef_construction = 100, metric = l2);\n".format(
             ...
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `INTEGER`

```
        slt_file.write(
            "CREATE TABLE {} (c1 EMBEDDING(FLOAT, {}), c2 INTEGER);\n".format(
                table_name, embedding_len
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `import`

```

import os
import argparse
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `index_name`

```
    table_name = "test_delete_with_hnsw_big"
    index_name = "hnsw_index"
    diff = 0.1
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `infinity`

```

    copy_dir = "/var/infinity/test_data"
    copy_path = copy_dir + "/" + csv_name
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `int`

```
    if os.path.exists(csv_path) and os.path.exists(slt_path) and not generate_if_exists:
        print(
            "File {} and {} already existed ex...
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)


## J

### `join`

```
    def to_result_embedding(v: float) -> str:
        return ",".join([str(v) for i in range(embedding_len)])

```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)


## M

### `MATCH`

```
            slt_file.write(
                "SELECT c1 FROM {} SEARCH MATCH VECTOR (c1, {}, 'float', 'l2', 1) WITH (ef = 4);\n".format(
              ...
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `makedirs`

```

    os.makedirs(csv_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `metric`

```
        slt_file.write(
            "CREATE INDEX {} ON {}(c1) USING HNSW WITH (M = 100, ef_construction = 100, metric = l2);\n".format(
             ...
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)


## N

### `not`

```
    os.makedirs(slt_dir, exist_ok=True)
    if os.path.exists(csv_path) and os.path.exists(slt_path) and not generate_if_exists:
        print(
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)


## O

### `open`

```

    with open(csv_path, "w") as csv_file:
        for v_x, v_y in zip(x, y):
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)


## P

### `parse_args`

```
    )
    args = parser.parse_args()
    generate(args.generate_if_exists, args.copy_dir)
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `parser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate top data for test")

```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `path`

```
    copy_dir = "/var/infinity/test_data"
    copy_path = copy_dir + "/" + csv_name

```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `print`

```
    if os.path.exists(csv_path) and os.path.exists(slt_path) and not generate_if_exists:
        print(
            "File {} and {} already existed ex...
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `probability`

```
    diff = 0.1
    p = 2  # 1/p is the probability of a row being deleted
    embedding_len = 10
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)


## Q

### `query`

```

        slt_file.write("query I\n")
        slt_file.write(
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)


## R

### `random`

```
import argparse
import random

```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `range`

```
    def to_result_embedding(v: float) -> str:
        return ",".join([str(v) for i in range(embedding_len)])

```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `return`

```
    def to_result_embedding(v: float) -> str:
        return ",".join([str(v) for i in range(embedding_len)])

```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `row`

```
def generate(generate_if_exists: bool, copy: bool):
    row_n = 10
    table_name = "test_delete_with_hnsw_big"
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `row_n`

```
def generate(generate_if_exists: bool, copy: bool):
    row_n = 10
    table_name = "test_delete_with_hnsw_big"
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)


## S

### `SEARCH`

```
            slt_file.write(
                "SELECT c1 FROM {} SEARCH MATCH VECTOR (c1, {}, 'float', 'l2', 1) WITH (ef = 4);\n".format(
              ...
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `SELECT`

```
            slt_file.write(
                "SELECT c1 FROM {} SEARCH MATCH VECTOR (c1, {}, 'float', 'l2', 1) WITH (ef = 4);\n".format(
              ...
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `Skip`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, csv_path
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `sample`

```

    delete_x_all_list = random.sample(range(row_n), delete_n_all)
    delete_x_1 = {
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `set`

```
    }
    delete_x_all = set(delete_x_all_list)

```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `shuffle`

```
    x = [i for i in range(row_n)]
    random.shuffle(x)

```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `slt`

```
# generate 'test/sql/dml/delete/test_delete_with_hnsw_big.slt' and 'test/data/csv/test_delete_with_hnsw_big.csv'

```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `slt_dir`

```
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dml/delete"
    csv_name = "{}.csv".format(table_name)
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `slt_file`

```

    with open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `slt_name`

```
    csv_name = "{}.csv".format(table_name)
    slt_name = "{}.slt".format(table_name)

```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `slt_path`

```
    csv_path = csv_dir + "/" + csv_name
    slt_path = slt_dir + "/" + slt_name

```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `sql`

```
# generate 'test/sql/dml/delete/test_delete_with_hnsw_big.slt' and 'test/data/csv/test_delete_with_hnsw_big.csv'

```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `statement`

```
    with open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_na...
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `str`

```

    def to_result_embedding(v: float) -> str:
        return ",".join([str(v) for i in range(embedding_len)])
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `system`

```
        os.makedirs(copy_dir, exist_ok=True)
        os.system("cp {} {}".format(csv_path, copy_path))

```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)


## T

### `TABLE`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `True`

```

    os.makedirs(csv_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `table_name`

```
    row_n = 10
    table_name = "test_delete_with_hnsw_big"
    index_name = "hnsw_index"
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `test`

```
# generate 'test/sql/dml/delete/test_delete_with_hnsw_big.slt' and 'test/data/csv/test_delete_with_hnsw_big.csv'

```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `test_data`

```

    copy_dir = "/var/infinity/test_data"
    copy_path = copy_dir + "/" + csv_name
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `test_delete_with_hnsw_big`

```
# generate 'test/sql/dml/delete/test_delete_with_hnsw_big.slt' and 'test/data/csv/test_delete_with_hnsw_big.csv'

```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `the`

```
    diff = 0.1
    p = 2  # 1/p is the probability of a row being deleted
    embedding_len = 10
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `to_csv_embedding`

```

    def to_csv_embedding(v: float) -> str:
        return to_sql_embedding(v).join(['"', '"'])
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `to_result_embedding`

```

    def to_result_embedding(v: float) -> str:
        return ",".join([str(v) for i in range(embedding_len)])
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `to_sql_embedding`

```

    def to_sql_embedding(v: float) -> str:
        return to_result_embedding(v).join(["[", "]"])
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `top`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate top data for test")

```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `type`

```
        "--generate",
        type=bool,
        default=False,
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)


## U

### `USING`

```
        slt_file.write(
            "CREATE INDEX {} ON {}(c1) USING HNSW WITH (M = 100, ef_construction = 100, metric = l2);\n".format(
             ...
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)


## V

### `VECTOR`

```
            slt_file.write(
                "SELECT c1 FROM {} SEARCH MATCH VECTOR (c1, {}, 'float', 'l2', 1) WITH (ef = 4);\n".format(
              ...
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `v_after`

```
        for v_d in delete_set:
            v_after = v_d + 1
            while v_after in delete_set:
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `v_before`

```
                v_after += 1
            v_before = v_d - 1
            while v_before in delete_set:
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `v_d`

```

    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dml/delete"
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `v_x`

```
    with open(csv_path, "w") as csv_file:
        for v_x, v_y in zip(x, y):
            csv_file.write("{},{}\n".format(to_csv_embedding(v_x), v_y))
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `v_y`

```
    with open(csv_path, "w") as csv_file:
        for v_x, v_y in zip(x, y):
            csv_file.write("{},{}\n".format(to_csv_embedding(v_x), v_y))
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `var`

```

    copy_dir = "/var/infinity/test_data"
    copy_path = copy_dir + "/" + csv_name
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)


## W

### `WHERE`

```
        slt_file.write("statement ok\n")
        slt_file.write("DELETE FROM {} WHERE c2 = 1;\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `WITH`

```
        slt_file.write(
            "COPY {} FROM '/var/infinity/test_data/{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(
                table_na...
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `while`

```
            v_after = v_d + 1
            while v_after in delete_set:
                v_after += 1
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `with`

```
# generate 'test/sql/dml/delete/test_delete_with_hnsw_big.slt' and 'test/data/csv/test_delete_with_hnsw_big.csv'

```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)

### `write`

```
        for v_x, v_y in zip(x, y):
            csv_file.write("{},{}\n".format(to_csv_embedding(v_x), v_y))

```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)


## Z

### `zip`

```
    with open(csv_path, "w") as csv_file:
        for v_x, v_y in zip(x, y):
            csv_file.write("{},{}\n".format(to_csv_embedding(v_x), v_y))
```

[↑ Back to docs](generate_hnsw_with_delete_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
