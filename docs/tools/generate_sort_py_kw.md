# Keywords Index: generate_sort.py

**Source:** `tools/generate_sort.py`
**Total Keywords:** 85

---


## A

### `ArgumentParser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate sort data for test")

```

[↑ Back to docs](generate_sort_py_docs.md)

### `add_argument`

```

    parser.add_argument(
        "-g",
```

[↑ Back to docs](generate_sort_py_docs.md)

### `already`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, sort_path
```

[↑ Back to docs](generate_sort_py_docs.md)

### `and`

```
import numpy as np
import random
import os
```

[↑ Back to docs](generate_sort_py_docs.md)

### `argparse`

```
import os
import argparse

```

[↑ Back to docs](generate_sort_py_docs.md)

### `args`

```
    )
    args = parser.parse_args()
    generate(args.generate_if_exists, args.copy_dir)
```

[↑ Back to docs](generate_sort_py_docs.md)


## B

### `big_sort`

```
    table_name = "test_sort"
    sort_path = sort_dir + "/test_big_sort.csv"
    slt_path = slt_dir + "/big_sort.slt"
```

[↑ Back to docs](generate_sort_py_docs.md)

### `bool`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 9000
```

[↑ Back to docs](generate_sort_py_docs.md)


## C

### `COPY`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(
                table_name, copy_path
```

[↑ Back to docs](generate_sort_py_docs.md)

### `CREATE`

```
        slt_file.write(
            "CREATE TABLE {} (c1 int, c2 int);\n".format(table_name)
        )
```

[↑ Back to docs](generate_sort_py_docs.md)

### `CSV`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(
                table_name, copy_path
```

[↑ Back to docs](generate_sort_py_docs.md)

### `copy`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 9000
```

[↑ Back to docs](generate_sort_py_docs.md)

### `copy_dir`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 9000
```

[↑ Back to docs](generate_sort_py_docs.md)

### `copy_path`

```
    slt_path = slt_dir + "/big_sort.slt"
    copy_path = copy_dir + "/test_big_sort.csv"

```

[↑ Back to docs](generate_sort_py_docs.md)

### `csv`

```
    row_n = 9000
    sort_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/sort_top"
```

[↑ Back to docs](generate_sort_py_docs.md)


## D

### `DELIMITER`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(
                table_name, copy_path
```

[↑ Back to docs](generate_sort_py_docs.md)

### `DROP`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_sort_py_docs.md)

### `data`

```
    row_n = 9000
    sort_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/sort_top"
```

[↑ Back to docs](generate_sort_py_docs.md)

### `def`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 9000
```

[↑ Back to docs](generate_sort_py_docs.md)

### `default`

```
        type=bool,
        default=False,
        dest="generate_if_exists",
```

[↑ Back to docs](generate_sort_py_docs.md)

### `description`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate sort data for test")

```

[↑ Back to docs](generate_sort_py_docs.md)

### `dest`

```
        default=False,
        dest="generate_if_exists",
    )
```

[↑ Back to docs](generate_sort_py_docs.md)

### `dql`

```
    sort_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/sort_top"

```

[↑ Back to docs](generate_sort_py_docs.md)


## E

### `EXISTS`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_sort_py_docs.md)

### `exist_ok`

```

    os.makedirs(sort_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_sort_py_docs.md)

### `existed`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, sort_path
```

[↑ Back to docs](generate_sort_py_docs.md)

### `exists`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 9000
```

[↑ Back to docs](generate_sort_py_docs.md)


## F

### `FORMAT`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(
                table_name, copy_path
```

[↑ Back to docs](generate_sort_py_docs.md)

### `FROM`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(
                table_name, copy_path
```

[↑ Back to docs](generate_sort_py_docs.md)

### `False`

```
        type=bool,
        default=False,
        dest="generate_if_exists",
```

[↑ Back to docs](generate_sort_py_docs.md)

### `File`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, sort_path
```

[↑ Back to docs](generate_sort_py_docs.md)

### `for`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, sort_path
```

[↑ Back to docs](generate_sort_py_docs.md)

### `format`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, sort_path
```

[↑ Back to docs](generate_sort_py_docs.md)


## G

### `Generate`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate sort data for test")

```

[↑ Back to docs](generate_sort_py_docs.md)

### `Generating`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, sort_path
```

[↑ Back to docs](generate_sort_py_docs.md)

### `generate`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 9000
```

[↑ Back to docs](generate_sort_py_docs.md)

### `generate_if_exists`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 9000
```

[↑ Back to docs](generate_sort_py_docs.md)


## H

### `high`

```

        random_integers = np.random.randint(low=1, high=row_n, size=row_n)

```

[↑ Back to docs](generate_sort_py_docs.md)


## I

### `import`

```
import numpy as np
import random
```

[↑ Back to docs](generate_sort_py_docs.md)

### `infinity`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_sort_py_docs.md)

### `int`

```
    if os.path.exists(sort_path) and os.path.exists(slt_path) and not generate_if_exists:
        print(
            "File {} and {} already existed e...
```

[↑ Back to docs](generate_sort_py_docs.md)


## L

### `low`

```

        random_integers = np.random.randint(low=1, high=row_n, size=row_n)

```

[↑ Back to docs](generate_sort_py_docs.md)


## M

### `makedirs`

```

    os.makedirs(sort_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_sort_py_docs.md)


## N

### `not`

```
    os.makedirs(slt_dir, exist_ok=True)
    if os.path.exists(sort_path) and os.path.exists(slt_path) and not generate_if_exists:
        print(
```

[↑ Back to docs](generate_sort_py_docs.md)

### `numpy`

```
import numpy as np
import random
```

[↑ Back to docs](generate_sort_py_docs.md)


## O

### `open`

```
        return
    with open(sort_path, "w") as sort_file, open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_sort_py_docs.md)

### `order`

```
        slt_file.write(
            "SELECT * FROM {} order by c1, c2;\n".format(table_name))
        slt_file.write("----\n")
```

[↑ Back to docs](generate_sort_py_docs.md)


## P

### `parse_args`

```
    )
    args = parser.parse_args()
    generate(args.generate_if_exists, args.copy_dir)
```

[↑ Back to docs](generate_sort_py_docs.md)

### `parser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate sort data for test")

```

[↑ Back to docs](generate_sort_py_docs.md)

### `path`

```
    table_name = "test_sort"
    sort_path = sort_dir + "/test_big_sort.csv"
    slt_path = slt_dir + "/big_sort.slt"
```

[↑ Back to docs](generate_sort_py_docs.md)

### `print`

```
    if os.path.exists(sort_path) and os.path.exists(slt_path) and not generate_if_exists:
        print(
            "File {} and {} already existed e...
```

[↑ Back to docs](generate_sort_py_docs.md)


## Q

### `query`

```
        slt_file.write("\n")
        slt_file.write("query I\n")
        slt_file.write(
```

[↑ Back to docs](generate_sort_py_docs.md)


## R

### `randint`

```

        random_integers = np.random.randint(low=1, high=row_n, size=row_n)

```

[↑ Back to docs](generate_sort_py_docs.md)

### `random`

```
import numpy as np
import random
import os
```

[↑ Back to docs](generate_sort_py_docs.md)

### `random_integers`

```

        random_integers = np.random.randint(low=1, high=row_n, size=row_n)

```

[↑ Back to docs](generate_sort_py_docs.md)

### `return`

```
        )
        return
    with open(sort_path, "w") as sort_file, open(slt_path, "w") as slt_file:
```

[↑ Back to docs](generate_sort_py_docs.md)

### `row_n`

```
def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 9000
    sort_dir = "./test/data/csv"
```

[↑ Back to docs](generate_sort_py_docs.md)


## S

### `SELECT`

```
        slt_file.write(
            "SELECT * FROM {} order by c1, c2;\n".format(table_name))
        slt_file.write("----\n")
```

[↑ Back to docs](generate_sort_py_docs.md)

### `Skip`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, sort_path
```

[↑ Back to docs](generate_sort_py_docs.md)

### `size`

```

        random_integers = np.random.randint(low=1, high=row_n, size=row_n)

```

[↑ Back to docs](generate_sort_py_docs.md)

### `slt`

```
    sort_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/sort_top"

```

[↑ Back to docs](generate_sort_py_docs.md)

### `slt_dir`

```
    sort_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/sort_top"

```

[↑ Back to docs](generate_sort_py_docs.md)

### `slt_file`

```
        return
    with open(sort_path, "w") as sort_file, open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_sort_py_docs.md)

### `slt_path`

```
    sort_path = sort_dir + "/test_big_sort.csv"
    slt_path = slt_dir + "/big_sort.slt"
    copy_path = copy_dir + "/test_big_sort.csv"
```

[↑ Back to docs](generate_sort_py_docs.md)

### `sort`

```
    row_n = 9000
    sort_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/sort_top"
```

[↑ Back to docs](generate_sort_py_docs.md)

### `sort_dir`

```
    row_n = 9000
    sort_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/sort_top"
```

[↑ Back to docs](generate_sort_py_docs.md)

### `sort_file`

```
        return
    with open(sort_path, "w") as sort_file, open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_sort_py_docs.md)

### `sort_path`

```
    table_name = "test_sort"
    sort_path = sort_dir + "/test_big_sort.csv"
    slt_path = slt_dir + "/big_sort.slt"
```

[↑ Back to docs](generate_sort_py_docs.md)

### `sort_top`

```
    sort_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/sort_top"

```

[↑ Back to docs](generate_sort_py_docs.md)

### `sorted`

```
            sort_file.write("\n")
        for i in sorted(random_integers):
            slt_file.write("0 " + str(i))
```

[↑ Back to docs](generate_sort_py_docs.md)

### `sql`

```
    sort_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/sort_top"

```

[↑ Back to docs](generate_sort_py_docs.md)

### `statement`

```
    with open(sort_path, "w") as sort_file, open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
        slt_file.write("DROP TAB...
```

[↑ Back to docs](generate_sort_py_docs.md)

### `str`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 9000
```

[↑ Back to docs](generate_sort_py_docs.md)


## T

### `TABLE`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_sort_py_docs.md)

### `True`

```

    os.makedirs(sort_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_sort_py_docs.md)

### `table_name`

```

    table_name = "test_sort"
    sort_path = sort_dir + "/test_big_sort.csv"
```

[↑ Back to docs](generate_sort_py_docs.md)

### `test`

```
    row_n = 9000
    sort_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/sort_top"
```

[↑ Back to docs](generate_sort_py_docs.md)

### `test_big_sort`

```
    table_name = "test_sort"
    sort_path = sort_dir + "/test_big_sort.csv"
    slt_path = slt_dir + "/big_sort.slt"
```

[↑ Back to docs](generate_sort_py_docs.md)

### `test_data`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_sort_py_docs.md)

### `test_sort`

```

    table_name = "test_sort"
    sort_path = sort_dir + "/test_big_sort.csv"
```

[↑ Back to docs](generate_sort_py_docs.md)

### `type`

```
        "--generate",
        type=bool,
        default=False,
```

[↑ Back to docs](generate_sort_py_docs.md)


## V

### `var`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_sort_py_docs.md)


## W

### `WITH`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(
                table_name, copy_path
```

[↑ Back to docs](generate_sort_py_docs.md)

### `with`

```
        return
    with open(sort_path, "w") as sort_file, open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_sort_py_docs.md)

### `write`

```
    with open(sort_path, "w") as sort_file, open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
        slt_file.write("DROP TAB...
```

[↑ Back to docs](generate_sort_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
