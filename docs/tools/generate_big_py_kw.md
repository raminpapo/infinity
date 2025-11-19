# Keywords Index: generate_big.py

**Source:** `tools/generate_big.py`
**Total Keywords:** 105

---


## A

### `ArgumentParser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate big data for test")

```

[↑ Back to docs](generate_big_py_docs.md)

### `add_argument`

```

    parser.add_argument(
        "-g",
```

[↑ Back to docs](generate_big_py_docs.md)

### `already`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, csv_path
```

[↑ Back to docs](generate_big_py_docs.md)

### `and`

```
import os
import random
import argparse
```

[↑ Back to docs](generate_big_py_docs.md)

### `argparse`

```
import random
import argparse

```

[↑ Back to docs](generate_big_py_docs.md)

### `args`

```
    )
    args = parser.parse_args()
    generate(args.generate_if_exists, args.copy_dir)
```

[↑ Back to docs](generate_big_py_docs.md)


## B

### `big`

```
    low, high = 0, 100
    table_name = "big_varchar_table"
    with open(slt_path, "w") as slt_file, open(csv_path, "w") as csv_file:
```

[↑ Back to docs](generate_big_py_docs.md)

### `big_embedding`

```
    low, high = 0, 1000
    table_name = "big_embedding_table"
    with open(slt_path, "w") as slt_file, open(csv_path, "w") as csv_file:
```

[↑ Back to docs](generate_big_py_docs.md)

### `big_embedding_table`

```
    low, high = 0, 1000
    table_name = "big_embedding_table"
    with open(slt_path, "w") as slt_file, open(csv_path, "w") as csv_file:
```

[↑ Back to docs](generate_big_py_docs.md)

### `big_varchar`

```
    low, high = 0, 100
    table_name = "big_varchar_table"
    with open(slt_path, "w") as slt_file, open(csv_path, "w") as csv_file:
```

[↑ Back to docs](generate_big_py_docs.md)

### `big_varchar_table`

```
    low, high = 0, 100
    table_name = "big_varchar_table"
    with open(slt_path, "w") as slt_file, open(csv_path, "w") as csv_file:
```

[↑ Back to docs](generate_big_py_docs.md)

### `bool`

```
    dim: int,
    generate_if_exists: bool,
):
```

[↑ Back to docs](generate_big_py_docs.md)


## C

### `COPY`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(
                table_name, copy_path)
```

[↑ Back to docs](generate_big_py_docs.md)

### `CREATE`

```
        slt_file.write(
            "CREATE TABLE {} ( c1 int, c2 varchar);\n".format(table_name)
        )
```

[↑ Back to docs](generate_big_py_docs.md)

### `CSV`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(
                table_name, copy_path)
```

[↑ Back to docs](generate_big_py_docs.md)

### `chr`

```
            varchar = "".join(
                [chr(random.randint(ord("A"), ord("Z"))) for _ in range(col_n)]
            )
```

[↑ Back to docs](generate_big_py_docs.md)

### `col_n`

```
            integer = random.randint(low, high)
            col_n = random.randint(dim // 2, dim)
            varchar = "".join(
```

[↑ Back to docs](generate_big_py_docs.md)

### `copy`

```
    csv_path: str,
    copy_path: str,
    num: int,
```

[↑ Back to docs](generate_big_py_docs.md)

### `copy_dir`

```

def generate(generate_if_exists, copy_dir: str):
    print("Note: this script must be run under root directory of the project.")
```

[↑ Back to docs](generate_big_py_docs.md)

### `copy_path`

```
    csv_path: str,
    copy_path: str,
    num: int,
```

[↑ Back to docs](generate_big_py_docs.md)

### `csv`

```
    slt_path: str,
    csv_path: str,
    copy_path: str,
```

[↑ Back to docs](generate_big_py_docs.md)

### `csv_dir`

```
    slt_dir = "./test/sql/dml/import"
    csv_dir = "./test/data/csv"

```

[↑ Back to docs](generate_big_py_docs.md)

### `csv_file`

```
    table_name = "big_varchar_table"
    with open(slt_path, "w") as slt_file, open(csv_path, "w") as csv_file:
        slt_file.write("statement ok\n...
```

[↑ Back to docs](generate_big_py_docs.md)

### `csv_path`

```
    slt_path: str,
    csv_path: str,
    copy_path: str,
```

[↑ Back to docs](generate_big_py_docs.md)


## D

### `DELIMITER`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(
                table_name, copy_path)
```

[↑ Back to docs](generate_big_py_docs.md)

### `DROP`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_big_py_docs.md)

### `data`

```
    slt_dir = "./test/sql/dml/import"
    csv_dir = "./test/data/csv"

```

[↑ Back to docs](generate_big_py_docs.md)

### `def`

```

def generate_test_varchar(
    slt_path: str,
```

[↑ Back to docs](generate_big_py_docs.md)

### `default`

```
        type=bool,
        default=False,
        dest="generate_if_exists",
```

[↑ Back to docs](generate_big_py_docs.md)

### `description`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate big data for test")

```

[↑ Back to docs](generate_big_py_docs.md)

### `dest`

```
        default=False,
        dest="generate_if_exists",
    )
```

[↑ Back to docs](generate_big_py_docs.md)

### `dim`

```
    num: int,
    dim: int,
    generate_if_exists: bool,
```

[↑ Back to docs](generate_big_py_docs.md)

### `directory`

```
def generate(generate_if_exists, copy_dir: str):
    print("Note: this script must be run under root directory of the project.")
    row_n = 1000
```

[↑ Back to docs](generate_big_py_docs.md)

### `dml`

```
    dim = 128
    slt_dir = "./test/sql/dml/import"
    csv_dir = "./test/data/csv"
```

[↑ Back to docs](generate_big_py_docs.md)


## E

### `EXISTS`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_big_py_docs.md)

### `embedding`

```

def generate_test_embedding(
    slt_path: str,
```

[↑ Back to docs](generate_big_py_docs.md)

### `exist_ok`

```

    os.makedirs(slt_dir, exist_ok=True)
    os.makedirs(csv_dir, exist_ok=True)
```

[↑ Back to docs](generate_big_py_docs.md)

### `existed`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, csv_path
```

[↑ Back to docs](generate_big_py_docs.md)

### `exists`

```
    dim: int,
    generate_if_exists: bool,
):
```

[↑ Back to docs](generate_big_py_docs.md)

### `extend`

```
            )
            embedding.extend([0] * (dim - col_n))
            slt_file.write(
```

[↑ Back to docs](generate_big_py_docs.md)


## F

### `FORMAT`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(
                table_name, copy_path)
```

[↑ Back to docs](generate_big_py_docs.md)

### `FROM`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(
                table_name, copy_path)
```

[↑ Back to docs](generate_big_py_docs.md)

### `False`

```
        type=bool,
        default=False,
        dest="generate_if_exists",
```

[↑ Back to docs](generate_big_py_docs.md)

### `File`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, csv_path
```

[↑ Back to docs](generate_big_py_docs.md)

### `for`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, csv_path
```

[↑ Back to docs](generate_big_py_docs.md)

### `format`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, csv_path
```

[↑ Back to docs](generate_big_py_docs.md)


## G

### `Generate`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate big data for test")

```

[↑ Back to docs](generate_big_py_docs.md)

### `Generating`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, csv_path
```

[↑ Back to docs](generate_big_py_docs.md)

### `generate`

```

def generate_test_varchar(
    slt_path: str,
```

[↑ Back to docs](generate_big_py_docs.md)

### `generate_if_exists`

```
    dim: int,
    generate_if_exists: bool,
):
```

[↑ Back to docs](generate_big_py_docs.md)

### `generate_test_embedding`

```

def generate_test_embedding(
    slt_path: str,
```

[↑ Back to docs](generate_big_py_docs.md)

### `generate_test_varchar`

```

def generate_test_varchar(
    slt_path: str,
```

[↑ Back to docs](generate_big_py_docs.md)


## H

### `high`

```
        return
    low, high = 0, 100
    table_name = "big_varchar_table"
```

[↑ Back to docs](generate_big_py_docs.md)


## I

### `import`

```
import os
import random
```

[↑ Back to docs](generate_big_py_docs.md)

### `infinity`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_big_py_docs.md)

### `int`

```
    copy_path: str,
    num: int,
    dim: int,
```

[↑ Back to docs](generate_big_py_docs.md)

### `integer`

```
        for _i in range(num):
            integer = random.randint(low, high)
            col_n = random.randint(dim // 2, dim)
```

[↑ Back to docs](generate_big_py_docs.md)


## J

### `join`

```
            col_n = random.randint(dim // 2, dim)
            varchar = "".join(
                [chr(random.randint(ord("A"), ord("Z"))) for _ in ran...
```

[↑ Back to docs](generate_big_py_docs.md)


## L

### `low`

```
        return
    low, high = 0, 100
    table_name = "big_varchar_table"
```

[↑ Back to docs](generate_big_py_docs.md)


## M

### `makedirs`

```

    os.makedirs(slt_dir, exist_ok=True)
    os.makedirs(csv_dir, exist_ok=True)
```

[↑ Back to docs](generate_big_py_docs.md)

### `must`

```
def generate(generate_if_exists, copy_dir: str):
    print("Note: this script must be run under root directory of the project.")
    row_n = 1000
```

[↑ Back to docs](generate_big_py_docs.md)


## N

### `Note`

```
def generate(generate_if_exists, copy_dir: str):
    print("Note: this script must be run under root directory of the project.")
    row_n = 1000
```

[↑ Back to docs](generate_big_py_docs.md)

### `not`

```
):
    if os.path.exists(slt_path) and os.path.exists(csv_path) and not generate_if_exists:
        print(
```

[↑ Back to docs](generate_big_py_docs.md)

### `num`

```
    copy_path: str,
    num: int,
    dim: int,
```

[↑ Back to docs](generate_big_py_docs.md)


## O

### `open`

```
    table_name = "big_varchar_table"
    with open(slt_path, "w") as slt_file, open(csv_path, "w") as csv_file:
        slt_file.write("statement ok\n...
```

[↑ Back to docs](generate_big_py_docs.md)

### `ord`

```
            varchar = "".join(
                [chr(random.randint(ord("A"), ord("Z"))) for _ in range(col_n)]
            )
```

[↑ Back to docs](generate_big_py_docs.md)


## P

### `parse_args`

```
    )
    args = parser.parse_args()
    generate(args.generate_if_exists, args.copy_dir)
```

[↑ Back to docs](generate_big_py_docs.md)

### `parser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate big data for test")

```

[↑ Back to docs](generate_big_py_docs.md)

### `path`

```
def generate_test_varchar(
    slt_path: str,
    csv_path: str,
```

[↑ Back to docs](generate_big_py_docs.md)

### `print`

```
    if os.path.exists(slt_path) and os.path.exists(csv_path) and not generate_if_exists:
        print(
            "File {} and {} already existed ex...
```

[↑ Back to docs](generate_big_py_docs.md)

### `project`

```
def generate(generate_if_exists, copy_dir: str):
    print("Note: this script must be run under root directory of the project.")
    row_n = 1000
```

[↑ Back to docs](generate_big_py_docs.md)


## Q

### `query`

```

        slt_file.write("query I\n")
        slt_file.write(
```

[↑ Back to docs](generate_big_py_docs.md)


## R

### `randint`

```
        for _i in range(num):
            integer = random.randint(low, high)
            col_n = random.randint(dim // 2, dim)
```

[↑ Back to docs](generate_big_py_docs.md)

### `random`

```
import os
import random
import argparse
```

[↑ Back to docs](generate_big_py_docs.md)

### `range`

```
        slt_file.write("----\n")
        for _i in range(num):
            integer = random.randint(low, high)
```

[↑ Back to docs](generate_big_py_docs.md)

### `return`

```
        )
        return
    low, high = 0, 100
```

[↑ Back to docs](generate_big_py_docs.md)

### `root`

```
def generate(generate_if_exists, copy_dir: str):
    print("Note: this script must be run under root directory of the project.")
    row_n = 1000
```

[↑ Back to docs](generate_big_py_docs.md)

### `row_n`

```
    print("Note: this script must be run under root directory of the project.")
    row_n = 1000
    dim = 128
```

[↑ Back to docs](generate_big_py_docs.md)

### `run`

```
def generate(generate_if_exists, copy_dir: str):
    print("Note: this script must be run under root directory of the project.")
    row_n = 1000
```

[↑ Back to docs](generate_big_py_docs.md)


## S

### `SELECT`

```
        slt_file.write("query II\n")
        slt_file.write("SELECT c1, c2 FROM {};\n".format(table_name))
        slt_file.write("----\n")
```

[↑ Back to docs](generate_big_py_docs.md)

### `Skip`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, csv_path
```

[↑ Back to docs](generate_big_py_docs.md)

### `script`

```
def generate(generate_if_exists, copy_dir: str):
    print("Note: this script must be run under root directory of the project.")
    row_n = 1000
```

[↑ Back to docs](generate_big_py_docs.md)

### `slt`

```
def generate_test_varchar(
    slt_path: str,
    csv_path: str,
```

[↑ Back to docs](generate_big_py_docs.md)

### `slt_dir`

```
    dim = 128
    slt_dir = "./test/sql/dml/import"
    csv_dir = "./test/data/csv"
```

[↑ Back to docs](generate_big_py_docs.md)

### `slt_file`

```
    table_name = "big_varchar_table"
    with open(slt_path, "w") as slt_file, open(csv_path, "w") as csv_file:
        slt_file.write("statement ok\n...
```

[↑ Back to docs](generate_big_py_docs.md)

### `slt_path`

```
def generate_test_varchar(
    slt_path: str,
    csv_path: str,
```

[↑ Back to docs](generate_big_py_docs.md)

### `sql`

```
    dim = 128
    slt_dir = "./test/sql/dml/import"
    csv_dir = "./test/data/csv"
```

[↑ Back to docs](generate_big_py_docs.md)

### `statement`

```
    with open(slt_path, "w") as slt_file, open(csv_path, "w") as csv_file:
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE...
```

[↑ Back to docs](generate_big_py_docs.md)

### `str`

```
def generate_test_varchar(
    slt_path: str,
    csv_path: str,
```

[↑ Back to docs](generate_big_py_docs.md)


## T

### `TABLE`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_big_py_docs.md)

### `True`

```

    os.makedirs(slt_dir, exist_ok=True)
    os.makedirs(csv_dir, exist_ok=True)
```

[↑ Back to docs](generate_big_py_docs.md)

### `table_name`

```
    low, high = 0, 100
    table_name = "big_varchar_table"
    with open(slt_path, "w") as slt_file, open(csv_path, "w") as csv_file:
```

[↑ Back to docs](generate_big_py_docs.md)

### `test`

```

def generate_test_varchar(
    slt_path: str,
```

[↑ Back to docs](generate_big_py_docs.md)

### `test_big_embedding`

```

    slt_path = slt_dir + "/test_big_embedding.slt"
    csv_path = csv_dir + "/big_embedding.csv"
```

[↑ Back to docs](generate_big_py_docs.md)

### `test_big_varchar`

```
                            row_n, dim, generate_if_exists)
    slt_path = slt_dir + "/test_big_varchar.slt"
    csv_path = csv_dir + "/big_varchar.cs...
```

[↑ Back to docs](generate_big_py_docs.md)

### `test_data`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_big_py_docs.md)

### `the`

```
def generate(generate_if_exists, copy_dir: str):
    print("Note: this script must be run under root directory of the project.")
    row_n = 1000
```

[↑ Back to docs](generate_big_py_docs.md)

### `this`

```
def generate(generate_if_exists, copy_dir: str):
    print("Note: this script must be run under root directory of the project.")
    row_n = 1000
```

[↑ Back to docs](generate_big_py_docs.md)

### `type`

```
        "--generate",
        type=bool,
        default=False,
```

[↑ Back to docs](generate_big_py_docs.md)


## U

### `under`

```
def generate(generate_if_exists, copy_dir: str):
    print("Note: this script must be run under root directory of the project.")
    row_n = 1000
```

[↑ Back to docs](generate_big_py_docs.md)


## V

### `var`

```

def generate_test_varchar(
    slt_path: str,
```

[↑ Back to docs](generate_big_py_docs.md)

### `varchar`

```

def generate_test_varchar(
    slt_path: str,
```

[↑ Back to docs](generate_big_py_docs.md)


## W

### `WITH`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(
                table_name, copy_path)
```

[↑ Back to docs](generate_big_py_docs.md)

### `with`

```
    table_name = "big_varchar_table"
    with open(slt_path, "w") as slt_file, open(csv_path, "w") as csv_file:
        slt_file.write("statement ok\n...
```

[↑ Back to docs](generate_big_py_docs.md)

### `write`

```
    with open(slt_path, "w") as slt_file, open(csv_path, "w") as csv_file:
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE...
```

[↑ Back to docs](generate_big_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
