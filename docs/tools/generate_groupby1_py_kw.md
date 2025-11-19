# Keywords Index: generate_groupby1.py

**Source:** `tools/generate_groupby1.py`
**Total Keywords:** 106

---


## A

### `ArgumentParser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate groupby data for test")
    parser.add_argument(
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `add_argument`

```
    parser = argparse.ArgumentParser(description="Generate groupby data for test")
    parser.add_argument(
        "-g",
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `aggregate`

```
    data_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/aggregate"

```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `already`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, data_path
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `and`

```
import csv
import random
from collections import defaultdict
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `append`

```
                writer.writerow([c1, c2])
                groupby_c1[c1].append(c2)
                groupby_c2[c2].append(c1)
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `argparse`

```
import argparse
import os
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `args`

```
    )
    args = parser.parse_args()
    generate(args.generate_if_exists, args.copy_dir)
```

[↑ Back to docs](generate_groupby1_py_docs.md)


## B

### `bool`

```

def generate(generate_if_exists: bool, copy_dir: str):
    data_dir = "./test/data/csv"
```

[↑ Back to docs](generate_groupby1_py_docs.md)


## C

### `COPY`

```
            slt_file.write(
                "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(
                    table_name, c_path
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `COUNT`

```
        slt_file.write(
            "SELECT c2, COUNT(*), SUM(c1) FROM {} GROUP BY c2;\n".format(table_name)
        )
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `CREATE`

```
        slt_file.write("statement ok\n")
        slt_file.write("CREATE TABLE {} (c1 int, c2 int);\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `CSV`

```
            slt_file.write(
                "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(
                    table_name, c_path
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `c1_list`

```
        select_res = []
        for c2, c1_list in groupby_c2.items():
            select_res.append(f"{c2} {len(c1_list)} {sum(c1_list)}\n")
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `c2_list`

```
        select_res = []
        for c1, c2_list in groupby_c1.items():
            select_res.append(f"{c1} {len(c2_list)} {sum(c2_list)}\n")
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `c_path`

```

        for c_path in [copy_path, copy_path2]:
            slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `collections`

```
import random
from collections import defaultdict

```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `copy`

```

def generate(generate_if_exists: bool, copy_dir: str):
    data_dir = "./test/data/csv"
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `copy_dir`

```

def generate(generate_if_exists: bool, copy_dir: str):
    data_dir = "./test/data/csv"
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `copy_path`

```
    slt_path = slt_dir + "/test_big_groupby.slt"
    copy_path = copy_dir + "/test_big_groupby.csv"
    copy_path2 = copy_dir + "/test_big_groupby2.cs...
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `copy_path2`

```
    copy_path = copy_dir + "/test_big_groupby.csv"
    copy_path2 = copy_dir + "/test_big_groupby2.csv"

```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `csv`

```
import os
import csv
import random
```

[↑ Back to docs](generate_groupby1_py_docs.md)


## D

### `DELIMITER`

```
            slt_file.write(
                "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(
                    table_name, c_path
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `DROP`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `d_path`

```
    groupby_c2 = defaultdict(list)
    for d_path in [data_path, data_path2]:
        with open(d_path, "w") as data_file:
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `data`

```
def generate(generate_if_exists: bool, copy_dir: str):
    data_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/aggregate"
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `data_dir`

```
def generate(generate_if_exists: bool, copy_dir: str):
    data_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/aggregate"
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `data_file`

```
    for d_path in [data_path, data_path2]:
        with open(d_path, "w") as data_file:
            writer = csv.writer(data_file)
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `data_path`

```
    table_name = "test_big_groupby"
    data_path = data_dir + "/test_big_groupby.csv"
    data_path2 = data_dir + "/test_big_groupby2.csv"
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `data_path2`

```
    data_path = data_dir + "/test_big_groupby.csv"
    data_path2 = data_dir + "/test_big_groupby2.csv"
    slt_path = slt_dir + "/test_big_groupby.sl...
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `def`

```
import random
from collections import defaultdict

```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `default`

```
import random
from collections import defaultdict

```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `defaultdict`

```
import random
from collections import defaultdict

```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `description`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate groupby data for test")
    parser.add_argument(
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `dest`

```
        default=False,
        dest="generate_if_exists",
    )
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `dql`

```
    data_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/aggregate"

```

[↑ Back to docs](generate_groupby1_py_docs.md)


## E

### `EXISTS`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `exist_ok`

```

    os.makedirs(data_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `existed`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, data_path
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `exists`

```

def generate(generate_if_exists: bool, copy_dir: str):
    data_dir = "./test/data/csv"
```

[↑ Back to docs](generate_groupby1_py_docs.md)


## F

### `FORMAT`

```
            slt_file.write(
                "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(
                    table_name, c_path
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `FROM`

```
            slt_file.write(
                "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(
                    table_name, c_path
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `False`

```
        type=bool,
        default=False,
        dest="generate_if_exists",
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `File`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, data_path
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `for`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, data_path
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `format`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, data_path
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `from`

```
import random
from collections import defaultdict

```

[↑ Back to docs](generate_groupby1_py_docs.md)


## G

### `GROUP`

```
        slt_file.write(
            "SELECT c2, COUNT(*), SUM(c1) FROM {} GROUP BY c2;\n".format(table_name)
        )
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `Generate`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate groupby data for test")
    parser.add_argument(
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `Generating`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, data_path
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `generate`

```

def generate(generate_if_exists: bool, copy_dir: str):
    data_dir = "./test/data/csv"
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `generate_if_exists`

```

def generate(generate_if_exists: bool, copy_dir: str):
    data_dir = "./test/data/csv"
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `group_n1`

```
    row_n = 100000
    group_n1 = 150
    group_n2 = 100
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `group_n2`

```
    group_n1 = 150
    group_n2 = 100
    groupby_c1 = defaultdict(list)
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `groupby`

```

    table_name = "test_big_groupby"
    data_path = data_dir + "/test_big_groupby.csv"
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `groupby_c1`

```
    group_n2 = 100
    groupby_c1 = defaultdict(list)
    groupby_c2 = defaultdict(list)
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `groupby_c2`

```
    groupby_c1 = defaultdict(list)
    groupby_c2 = defaultdict(list)
    for d_path in [data_path, data_path2]:
```

[↑ Back to docs](generate_groupby1_py_docs.md)


## I

### `III`

```

        slt_file.write("query III rowsort\n")
        slt_file.write(
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `import`

```
import argparse
import os
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `infinity`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `int`

```
    ):
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `items`

```
        select_res = []
        for c2, c1_list in groupby_c2.items():
            select_res.append(f"{c2} {len(c1_list)} {sum(c1_list)}\n")
```

[↑ Back to docs](generate_groupby1_py_docs.md)


## L

### `len`

```
        for c2, c1_list in groupby_c2.items():
            select_res.append(f"{c2} {len(c1_list)} {sum(c1_list)}\n")
        select_res.sort()
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `list`

```
    group_n2 = 100
    groupby_c1 = defaultdict(list)
    groupby_c2 = defaultdict(list)
```

[↑ Back to docs](generate_groupby1_py_docs.md)


## M

### `makedirs`

```

    os.makedirs(data_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_groupby1_py_docs.md)


## N

### `not`

```
        and os.path.exists(slt_path)
        and not generate_if_exists
    ):
```

[↑ Back to docs](generate_groupby1_py_docs.md)


## O

### `open`

```
    for d_path in [data_path, data_path2]:
        with open(d_path, "w") as data_file:
            writer = csv.writer(data_file)
```

[↑ Back to docs](generate_groupby1_py_docs.md)


## P

### `parse_args`

```
    )
    args = parser.parse_args()
    generate(args.generate_if_exists, args.copy_dir)
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `parser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate groupby data for test")
    parser.add_argument(
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `path`

```
    table_name = "test_big_groupby"
    data_path = data_dir + "/test_big_groupby.csv"
    data_path2 = data_dir + "/test_big_groupby2.csv"
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `print`

```
    ):
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
```

[↑ Back to docs](generate_groupby1_py_docs.md)


## Q

### `query`

```

        slt_file.write("query III rowsort\n")
        slt_file.write(
```

[↑ Back to docs](generate_groupby1_py_docs.md)


## R

### `randint`

```
            for i in range(row_n):
                c1 = random.randint(0, group_n1 - 1)
                c2 = random.randint(0, group_n2 - 1)
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `random`

```
import csv
import random
from collections import defaultdict
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `range`

```
            writer = csv.writer(data_file)
            for i in range(row_n):
                c1 = random.randint(0, group_n1 - 1)
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `res`

```
        slt_file.write("----\n")
        select_res = []
        for c2, c1_list in groupby_c2.items():
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `return`

```
        )
        return

```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `row_n`

```

    row_n = 100000
    group_n1 = 150
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `rowsort`

```

        slt_file.write("query III rowsort\n")
        slt_file.write(
```

[↑ Back to docs](generate_groupby1_py_docs.md)


## S

### `SELECT`

```
        slt_file.write(
            "SELECT c2, COUNT(*), SUM(c1) FROM {} GROUP BY c2;\n".format(table_name)
        )
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `SUM`

```
        slt_file.write(
            "SELECT c2, COUNT(*), SUM(c1) FROM {} GROUP BY c2;\n".format(table_name)
        )
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `Skip`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, data_path
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `select_res`

```
        slt_file.write("----\n")
        select_res = []
        for c2, c1_list in groupby_c2.items():
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `slt`

```
    data_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/aggregate"

```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `slt_dir`

```
    data_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/aggregate"

```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `slt_file`

```

    with open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `slt_path`

```
    data_path2 = data_dir + "/test_big_groupby2.csv"
    slt_path = slt_dir + "/test_big_groupby.slt"
    copy_path = copy_dir + "/test_big_groupby.cs...
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `sort`

```

        slt_file.write("query III rowsort\n")
        slt_file.write(
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `sql`

```
    data_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/aggregate"

```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `statement`

```
    with open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_na...
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `str`

```

def generate(generate_if_exists: bool, copy_dir: str):
    data_dir = "./test/data/csv"
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `sum`

```
        for c2, c1_list in groupby_c2.items():
            select_res.append(f"{c2} {len(c1_list)} {sum(c1_list)}\n")
        select_res.sort()
```

[↑ Back to docs](generate_groupby1_py_docs.md)


## T

### `TABLE`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `True`

```

    os.makedirs(data_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `table_name`

```

    table_name = "test_big_groupby"
    data_path = data_dir + "/test_big_groupby.csv"
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `test`

```
def generate(generate_if_exists: bool, copy_dir: str):
    data_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/aggregate"
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `test_big_groupby`

```

    table_name = "test_big_groupby"
    data_path = data_dir + "/test_big_groupby.csv"
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `test_big_groupby2`

```
    data_path = data_dir + "/test_big_groupby.csv"
    data_path2 = data_dir + "/test_big_groupby2.csv"
    slt_path = slt_dir + "/test_big_groupby.sl...
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `test_data`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `type`

```
        "--generate",
        type=bool,
        default=False,
```

[↑ Back to docs](generate_groupby1_py_docs.md)


## V

### `var`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_groupby1_py_docs.md)


## W

### `WITH`

```
            slt_file.write(
                "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(
                    table_name, c_path
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `with`

```
    for d_path in [data_path, data_path2]:
        with open(d_path, "w") as data_file:
            writer = csv.writer(data_file)
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `write`

```
        with open(d_path, "w") as data_file:
            writer = csv.writer(data_file)
            for i in range(row_n):
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `writer`

```
        with open(d_path, "w") as data_file:
            writer = csv.writer(data_file)
            for i in range(row_n):
```

[↑ Back to docs](generate_groupby1_py_docs.md)

### `writerow`

```
                c2 = random.randint(0, group_n2 - 1)
                writer.writerow([c1, c2])
                groupby_c1[c1].append(c2)
```

[↑ Back to docs](generate_groupby1_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
