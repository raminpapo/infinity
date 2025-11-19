# Keywords Index: generate_emvb_test_data_2.py

**Source:** `tools/generate_emvb_test_data_2.py`
**Total Keywords:** 113

---


## A

### `ArgumentParser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate test data for emvb")

```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `add_argument`

```

    parser.add_argument("-g", "--generate", type=bool, default=False, dest="generate_if_exists", )
    parser.add_argument("-c", "--copy", type=str, ...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `already`

```
    if os.path.exists(csv_path) and os.path.exists(slt_path) and not generate_if_exists:
        print("File {} and {} already existed exists. Skip Ge...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `and`

```
import argparse
import random

```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `append`

```
                tt = [random.uniform(-1, 1) for _ in range(fix_dim)]
                t.append(tt)
            if i in expect_find_row:
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `argparse`

```
import os
import argparse
import random
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `args`

```
    parser.add_argument("-c", "--copy", type=str, default="/var/infinity/test_data", dest="copy_dir", )
    args = parser.parse_args()
    generate(ar...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)


## B

### `bool`

```

def generate(generate_if_exists: bool, copy_dir: str):
    fix_embedding_num_in_tensor = 32
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)


## C

### `COPY`

```
        top_slt_file.write("statement ok\n")
        top_slt_file.write("COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(table_name, c...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `CREATE`

```
        top_slt_file.write("statement ok\n")
        top_slt_file.write("CREATE TABLE {} (c1 integer, c2 TENSOR(FLOAT, {}));\n".format(table_name, fix...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `CSV`

```
        top_slt_file.write("statement ok\n")
        top_slt_file.write("COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(table_name, c...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `copy`

```

def generate(generate_if_exists: bool, copy_dir: str):
    fix_embedding_num_in_tensor = 32
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `copy_dir`

```

def generate(generate_if_exists: bool, copy_dir: str):
    fix_embedding_num_in_tensor = 32
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `copy_path`

```
    slt_path = slt_dir + slt_name
    copy_path = copy_dir + csv_name

```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `csv`

```
    expect_find_row = [666, 1024, 2048]
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/knn/tensor"
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `csv_dir`

```
    expect_find_row = [666, 1024, 2048]
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/knn/tensor"
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `csv_name`

```
    slt_dir = "./test/sql/dql/knn/tensor"
    csv_name = "/test_emvb_index_big_2.csv"
    slt_name = "/test_emvb_index_big_2.slt"
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `csv_path`

```

    csv_path = csv_dir + csv_name
    slt_path = slt_dir + slt_name
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)


## D

### `DELIMITER`

```
        top_slt_file.write("statement ok\n")
        top_slt_file.write("COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(table_name, c...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `DROP`

```
        top_slt_file.write("statement ok\n")
        top_slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        top_slt_file.write("\...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `data`

```
    expect_find_row = [666, 1024, 2048]
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/knn/tensor"
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `def`

```

def generate(generate_if_exists: bool, copy_dir: str):
    fix_embedding_num_in_tensor = 32
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `default`

```

    parser.add_argument("-g", "--generate", type=bool, default=False, dest="generate_if_exists", )
    parser.add_argument("-c", "--copy", type=str, ...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `description`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate test data for emvb")

```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `dest`

```

    parser.add_argument("-g", "--generate", type=bool, default=False, dest="generate_if_exists", )
    parser.add_argument("-c", "--copy", type=str, ...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `dql`

```
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/knn/tensor"
    csv_name = "/test_emvb_index_big_2.csv"
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)


## E

### `EMVB`

```
        top_slt_file.write(
            "CREATE INDEX idx1 ON {} (c2) USING EMVB WITH (pq_subspace_num = {}, pq_subspace_bits = {});\n".format(
      ...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `EXISTS`

```
        top_slt_file.write("statement ok\n")
        top_slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        top_slt_file.write("\...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `emvb`

```
    slt_dir = "./test/sql/dql/knn/tensor"
    csv_name = "/test_emvb_index_big_2.csv"
    slt_name = "/test_emvb_index_big_2.slt"
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `exhaustive`

```

        top_slt_file.write("\n# test small mem index of exhaustive scan")
        insert_vec = [0] * fix_dim
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `exist_ok`

```

    os.makedirs(csv_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `existed`

```
    if os.path.exists(csv_path) and os.path.exists(slt_path) and not generate_if_exists:
        print("File {} and {} already existed exists. Skip Ge...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `exists`

```

def generate(generate_if_exists: bool, copy_dir: str):
    fix_embedding_num_in_tensor = 32
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `expect_find_row`

```
    pq_subspace_bits = 8
    expect_find_row = [666, 1024, 2048]
    csv_dir = "./test/data/csv"
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)


## F

### `FLOAT`

```
        top_slt_file.write("statement ok\n")
        top_slt_file.write("CREATE TABLE {} (c1 integer, c2 TENSOR(FLOAT, {}));\n".format(table_name, fix...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `FORMAT`

```
        top_slt_file.write("statement ok\n")
        top_slt_file.write("COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(table_name, c...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `FROM`

```
        top_slt_file.write("statement ok\n")
        top_slt_file.write("COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(table_name, c...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `False`

```

    parser.add_argument("-g", "--generate", type=bool, default=False, dest="generate_if_exists", )
    parser.add_argument("-c", "--copy", type=str, ...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `File`

```
    if os.path.exists(csv_path) and os.path.exists(slt_path) and not generate_if_exists:
        print("File {} and {} already existed exists. Skip Ge...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `fix_dim`

```
    fix_embedding_num_in_tensor = 32
    fix_dim = 128
    row_n = 8192
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `fix_embedding_num_in_tensor`

```
def generate(generate_if_exists: bool, copy_dir: str):
    fix_embedding_num_in_tensor = 32
    fix_dim = 128
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `float`

```
        top_slt_file.write(
            "SELECT c1 FROM {} SEARCH MATCH TENSOR (c2, {}, 'float', 'maxsim', 'topn={}');\n".format(table_name,
         ...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `for`

```
    if os.path.exists(csv_path) and os.path.exists(slt_path) and not generate_if_exists:
        print("File {} and {} already existed exists. Skip Ge...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `format`

```
    if os.path.exists(csv_path) and os.path.exists(slt_path) and not generate_if_exists:
        print("File {} and {} already existed exists. Skip Ge...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)


## G

### `Generate`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate test data for emvb")

```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `Generating`

```
    if os.path.exists(csv_path) and os.path.exists(slt_path) and not generate_if_exists:
        print("File {} and {} already existed exists. Skip Ge...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `generate`

```

def generate(generate_if_exists: bool, copy_dir: str):
    fix_embedding_num_in_tensor = 32
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `generate_if_exists`

```

def generate(generate_if_exists: bool, copy_dir: str):
    fix_embedding_num_in_tensor = 32
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)


## I

### `INDEX`

```
        top_slt_file.write(
            "CREATE INDEX idx1 ON {} (c2) USING EMVB WITH (pq_subspace_num = {}, pq_subspace_bits = {});\n".format(
      ...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `INSERT`

```
        top_slt_file.write("\nstatement ok\n")
        top_slt_file.write("INSERT INTO {} VALUES ({}, {});\n".format(table_name, row_n, insert_vec))
 ...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `INTO`

```
        top_slt_file.write("\nstatement ok\n")
        top_slt_file.write("INSERT INTO {} VALUES ({}, {});\n".format(table_name, row_n, insert_vec))
 ...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `idx1`

```
        top_slt_file.write(
            "CREATE INDEX idx1 ON {} (c2) USING EMVB WITH (pq_subspace_num = {}, pq_subspace_bits = {});\n".format(
      ...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `import`

```
import os
import argparse
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `index`

```
    slt_dir = "./test/sql/dql/knn/tensor"
    csv_name = "/test_emvb_index_big_2.csv"
    slt_name = "/test_emvb_index_big_2.slt"
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `infinity`

```
    parser.add_argument("-g", "--generate", type=bool, default=False, dest="generate_if_exists", )
    parser.add_argument("-c", "--copy", type=str, d...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `insert_vec`

```
        top_slt_file.write("\n# test small mem index of exhaustive scan")
        insert_vec = [0] * fix_dim
        insert_vec[0] = row_n
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `integer`

```
        top_slt_file.write("statement ok\n")
        top_slt_file.write("CREATE TABLE {} (c1 integer, c2 TENSOR(FLOAT, {}));\n".format(table_name, fix...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)


## K

### `knn`

```
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/knn/tensor"
    csv_name = "/test_emvb_index_big_2.csv"
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)


## L

### `len`

```
                                                                                                     query_vec,
                                      ...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)


## M

### `MATCH`

```
        top_slt_file.write(
            "SELECT c1 FROM {} SEARCH MATCH TENSOR (c2, {}, 'float', 'maxsim', 'topn={}');\n".format(table_name,
         ...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `makedirs`

```

    os.makedirs(csv_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `maxsim`

```
        top_slt_file.write(
            "SELECT c1 FROM {} SEARCH MATCH TENSOR (c2, {}, 'float', 'maxsim', 'topn={}');\n".format(table_name,
         ...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `mem`

```

        top_slt_file.write("\n# test small mem index of exhaustive scan")
        insert_vec = [0] * fix_dim
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)


## N

### `not`

```
    os.makedirs(slt_dir, exist_ok=True)
    if os.path.exists(csv_path) and os.path.exists(slt_path) and not generate_if_exists:
        print("File {...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `nquery`

```
        top_slt_file.write("INSERT INTO {} VALUES ({}, {});\n".format(table_name, row_n, insert_vec))
        top_slt_file.write("\nquery I\n")
      ...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `nstatement`

```
        top_slt_file.write("COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(table_name, copy_path))
        top_slt_file.write("\nstat...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)


## O

### `open`

```
        return
    with (open(csv_path, "w") as top_csv_file, open(slt_path, "w") as top_slt_file):
        for i in range(row_n):
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)


## P

### `parse_args`

```
    parser.add_argument("-c", "--copy", type=str, default="/var/infinity/test_data", dest="copy_dir", )
    args = parser.parse_args()
    generate(ar...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `parser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate test data for emvb")

```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `path`

```

    csv_path = csv_dir + csv_name
    slt_path = slt_dir + slt_name
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `pq_subspace_bits`

```
    pq_subspace_num = 64
    pq_subspace_bits = 8
    expect_find_row = [666, 1024, 2048]
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `pq_subspace_num`

```
    row_n = 8192
    pq_subspace_num = 64
    pq_subspace_bits = 8
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `print`

```
    if os.path.exists(csv_path) and os.path.exists(slt_path) and not generate_if_exists:
        print("File {} and {} already existed exists. Skip Ge...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)


## Q

### `query_vec`

```
                table_name, pq_subspace_num, pq_subspace_bits))
        query_vec = [0] * fix_dim
        query_vec[0] = 1
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)


## R

### `random`

```
import argparse
import random

```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `range`

```
    with (open(csv_path, "w") as top_csv_file, open(slt_path, "w") as top_slt_file):
        for i in range(row_n):
            t = []
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `return`

```
        print("File {} and {} already existed exists. Skip Generating.".format(slt_path, csv_path))
        return
    with (open(csv_path, "w") as to...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `reverse`

```
        # top_slt_file.write("----\n")
        # for i in sorted(expect_find_row, reverse=True):
        #     top_slt_file.write("{}\n".format(i))
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `row_n`

```
    fix_dim = 128
    row_n = 8192
    pq_subspace_num = 64
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)


## S

### `SEARCH`

```
        top_slt_file.write(
            "SELECT c1 FROM {} SEARCH MATCH TENSOR (c2, {}, 'float', 'maxsim', 'topn={}');\n".format(table_name,
         ...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `SELECT`

```
        top_slt_file.write(
            "SELECT c1 FROM {} SEARCH MATCH TENSOR (c2, {}, 'float', 'maxsim', 'topn={}');\n".format(table_name,
         ...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `Skip`

```
    if os.path.exists(csv_path) and os.path.exists(slt_path) and not generate_if_exists:
        print("File {} and {} already existed exists. Skip Ge...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `scan`

```

        top_slt_file.write("\n# test small mem index of exhaustive scan")
        insert_vec = [0] * fix_dim
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `search`

```
        query_vec[1] = 1
        top_slt_file.write("\n# test index search")
        top_slt_file.write("\nstatement ok\n")
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `slt`

```
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/knn/tensor"
    csv_name = "/test_emvb_index_big_2.csv"
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `slt_dir`

```
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/knn/tensor"
    csv_name = "/test_emvb_index_big_2.csv"
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `slt_name`

```
    csv_name = "/test_emvb_index_big_2.csv"
    slt_name = "/test_emvb_index_big_2.slt"
    table_name = "test_emvb_index_big_2"
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `slt_path`

```
    csv_path = csv_dir + csv_name
    slt_path = slt_dir + slt_name
    copy_path = copy_dir + csv_name
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `small`

```

        top_slt_file.write("\n# test small mem index of exhaustive scan")
        insert_vec = [0] * fix_dim
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `sorted`

```
        # top_slt_file.write("----\n")
        # for i in sorted(expect_find_row, reverse=True):
        #     top_slt_file.write("{}\n".format(i))
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `sql`

```
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/knn/tensor"
    csv_name = "/test_emvb_index_big_2.csv"
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `statement`

```

        top_slt_file.write("statement ok\n")
        top_slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `str`

```

def generate(generate_if_exists: bool, copy_dir: str):
    fix_embedding_num_in_tensor = 32
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)


## T

### `TABLE`

```
        top_slt_file.write("statement ok\n")
        top_slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        top_slt_file.write("\...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `TENSOR`

```
        top_slt_file.write("statement ok\n")
        top_slt_file.write("CREATE TABLE {} (c1 integer, c2 TENSOR(FLOAT, {}));\n".format(table_name, fix...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `True`

```

    os.makedirs(csv_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `table_name`

```
    slt_name = "/test_emvb_index_big_2.slt"
    table_name = "test_emvb_index_big_2"

```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `tensor`

```
def generate(generate_if_exists: bool, copy_dir: str):
    fix_embedding_num_in_tensor = 32
    fix_dim = 128
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `test`

```
    expect_find_row = [666, 1024, 2048]
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/knn/tensor"
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `test_data`

```
    parser.add_argument("-g", "--generate", type=bool, default=False, dest="generate_if_exists", )
    parser.add_argument("-c", "--copy", type=str, d...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `test_emvb_index_big_2`

```
    slt_dir = "./test/sql/dql/knn/tensor"
    csv_name = "/test_emvb_index_big_2.csv"
    slt_name = "/test_emvb_index_big_2.slt"
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `top_csv_file`

```
        return
    with (open(csv_path, "w") as top_csv_file, open(slt_path, "w") as top_slt_file):
        for i in range(row_n):
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `top_slt_file`

```
        return
    with (open(csv_path, "w") as top_csv_file, open(slt_path, "w") as top_slt_file):
        for i in range(row_n):
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `topn`

```
        top_slt_file.write(
            "SELECT c1 FROM {} SEARCH MATCH TENSOR (c2, {}, 'float', 'maxsim', 'topn={}');\n".format(table_name,
         ...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `ttt`

```
            if i in expect_find_row:
                ttt = [0] * fix_dim
                ttt[0] = i
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `type`

```

    parser.add_argument("-g", "--generate", type=bool, default=False, dest="generate_if_exists", )
    parser.add_argument("-c", "--copy", type=str, ...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)


## U

### `USING`

```
        top_slt_file.write(
            "CREATE INDEX idx1 ON {} (c2) USING EMVB WITH (pq_subspace_num = {}, pq_subspace_bits = {});\n".format(
      ...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `uniform`

```
            for j in range(fix_embedding_num_in_tensor):
                tt = [random.uniform(-1, 1) for _ in range(fix_dim)]
                t.append...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)


## V

### `VALUES`

```
        top_slt_file.write("\nstatement ok\n")
        top_slt_file.write("INSERT INTO {} VALUES ({}, {});\n".format(table_name, row_n, insert_vec))
 ...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `var`

```
    parser.add_argument("-g", "--generate", type=bool, default=False, dest="generate_if_exists", )
    parser.add_argument("-c", "--copy", type=str, d...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)


## W

### `WITH`

```
        top_slt_file.write("statement ok\n")
        top_slt_file.write("COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(table_name, c...
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `with`

```
        return
    with (open(csv_path, "w") as top_csv_file, open(slt_path, "w") as top_slt_file):
        for i in range(row_n):
```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)

### `write`

```
                t.append(ttt)
            top_csv_file.write('{},"{}"\n'.format(i, t))

```

[↑ Back to docs](generate_emvb_test_data_2_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
