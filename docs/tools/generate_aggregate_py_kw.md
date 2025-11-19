# Keywords Index: generate_aggregate.py

**Source:** `tools/generate_aggregate.py`
**Total Keywords:** 94

---


## A

### `AVG`

```
        slt_file.write("query I\n")
        slt_file.write("SELECT AVG(c1) FROM {};\n".format(table_name))
        slt_file.write("----\n")
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `ArgumentParser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(
        description="Generate limit data for test")
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `add_argument`

```

    parser.add_argument(
        "-g",
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `agg_file`

```
    sequence = np.arange(1, row_n + 1)
    with open(agg_path, "w") as agg_file, open(slt_path, "w") as slt_file:
        # write to csv
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `agg_path`

```
    table_name = "test_simple_agg_big_cpp"
    agg_path = sort_dir + "/test_simple_agg_big.csv"
    slt_path = slt_dir + "/test_simple_agg_big.slt"
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `aggregate`

```
    sort_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/aggregate"

```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `already`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, agg_path
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `and`

```
import numpy as np
import random
import os
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `arange`

```

    sequence = np.arange(1, row_n + 1)
    with open(agg_path, "w") as agg_file, open(slt_path, "w") as slt_file:
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `argparse`

```
import os
import argparse

```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `args`

```
    )
    args = parser.parse_args()
    generate(args.generate_if_exists, args.copy_dir)
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `around`

```
        slt_file.write("----\n")
        slt_file.write(str(np.around(np.sum(np.arange(1, 128)) / 9000, 6)))
        slt_file.write("\n")
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `avg`

```

        # select avg(c1) from test_simple_agg_big
        slt_file.write("\n")
```

[↑ Back to docs](generate_aggregate_py_docs.md)


## B

### `bool`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 9000
```

[↑ Back to docs](generate_aggregate_py_docs.md)


## C

### `COPY`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(
                table_name, copy_path
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `CREATE`

```
        slt_file.write(
            "CREATE TABLE {} (c1 int, c2 float);\n".format(table_name)
        )
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `CSV`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(
                table_name, copy_path
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `copy`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 9000
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `copy_dir`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 9000
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `copy_path`

```
    slt_path = slt_dir + "/test_simple_agg_big.slt"
    copy_path = copy_dir + "/test_simple_agg_big.csv"

```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `count`

```

        # select count(*) from test_simple_agg_big
        slt_file.write("\n")
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `csv`

```
    row_n = 9000
    sort_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/aggregate"
```

[↑ Back to docs](generate_aggregate_py_docs.md)


## D

### `DELIMITER`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(
                table_name, copy_path
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `DROP`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `data`

```
    row_n = 9000
    sort_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/aggregate"
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `def`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 9000
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `default`

```
        type=bool,
        default=False,
        dest="generate_if_exists",
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `description`

```
    parser = argparse.ArgumentParser(
        description="Generate limit data for test")

```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `dest`

```
        default=False,
        dest="generate_if_exists",
    )
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `dql`

```
    sort_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/aggregate"

```

[↑ Back to docs](generate_aggregate_py_docs.md)


## E

### `EXISTS`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `exist_ok`

```

    os.makedirs(sort_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `existed`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, agg_path
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `exists`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 9000
```

[↑ Back to docs](generate_aggregate_py_docs.md)


## F

### `FORMAT`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(
                table_name, copy_path
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `FROM`

```
        slt_file.write("query I\n")
        slt_file.write("SELECT count(*) FROM {};\n".format(table_name))
        slt_file.write("----\n")
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `False`

```
        type=bool,
        default=False,
        dest="generate_if_exists",
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `File`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, agg_path
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `float`

```
        slt_file.write(
            "CREATE TABLE {} (c1 int, c2 float);\n".format(table_name)
        )
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `for`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, agg_path
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `format`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, agg_path
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `from`

```

        # select count(*) from test_simple_agg_big
        slt_file.write("\n")
```

[↑ Back to docs](generate_aggregate_py_docs.md)


## G

### `Generate`

```
    parser = argparse.ArgumentParser(
        description="Generate limit data for test")

```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `Generating`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, agg_path
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `generate`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 9000
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `generate_if_exists`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 9000
```

[↑ Back to docs](generate_aggregate_py_docs.md)


## I

### `import`

```
import numpy as np
import random
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `infinity`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `int`

```
    if os.path.exists(agg_path) and os.path.exists(slt_path) and not generate_if_exists:
        print(
            "File {} and {} already existed ex...
```

[↑ Back to docs](generate_aggregate_py_docs.md)


## L

### `limit`

```
    parser = argparse.ArgumentParser(
        description="Generate limit data for test")

```

[↑ Back to docs](generate_aggregate_py_docs.md)


## M

### `makedirs`

```

    os.makedirs(sort_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `max`

```

        # select max(c1) from test_simple_agg_big

```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `mean`

```
        slt_file.write("----\n")
        slt_file.write(str(np.mean(sequence)) + "00000")
        slt_file.write("\n")
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `min`

```

        # select min(c2) from test_simple_agg_big

```

[↑ Back to docs](generate_aggregate_py_docs.md)


## N

### `not`

```
    os.makedirs(slt_dir, exist_ok=True)
    if os.path.exists(agg_path) and os.path.exists(slt_path) and not generate_if_exists:
        print(
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `numpy`

```
import numpy as np
import random
```

[↑ Back to docs](generate_aggregate_py_docs.md)


## O

### `open`

```
    sequence = np.arange(1, row_n + 1)
    with open(agg_path, "w") as agg_file, open(slt_path, "w") as slt_file:
        # write to csv
```

[↑ Back to docs](generate_aggregate_py_docs.md)


## P

### `parse_args`

```
    )
    args = parser.parse_args()
    generate(args.generate_if_exists, args.copy_dir)
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `parser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(
        description="Generate limit data for test")
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `path`

```
    table_name = "test_simple_agg_big_cpp"
    agg_path = sort_dir + "/test_simple_agg_big.csv"
    slt_path = slt_dir + "/test_simple_agg_big.slt"
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `pow`

```
        slt_file.write("----\n")
        slt_file.write(str(pow(2, 7) - 1))
        slt_file.write("\n")
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `print`

```
    if os.path.exists(agg_path) and os.path.exists(slt_path) and not generate_if_exists:
        print(
            "File {} and {} already existed ex...
```

[↑ Back to docs](generate_aggregate_py_docs.md)


## Q

### `query`

```
        slt_file.write("\n")
        slt_file.write("query I\n")
        slt_file.write("SELECT count(*) FROM {};\n".format(table_name))
```

[↑ Back to docs](generate_aggregate_py_docs.md)


## R

### `random`

```
import numpy as np
import random
import os
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `return`

```
        )
        return

```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `row_n`

```
def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 9000
    sort_dir = "./test/data/csv"
```

[↑ Back to docs](generate_aggregate_py_docs.md)


## S

### `SELECT`

```
        slt_file.write("query I\n")
        slt_file.write("SELECT count(*) FROM {};\n".format(table_name))
        slt_file.write("----\n")
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `SMALLINT`

```
        slt_file.write(
            "CREATE TABLE {} (c1 SMALLINT, c2 TINYINT);\n".format(table_name)
        )
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `Skip`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, agg_path
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `select`

```

        # select count(*) from test_simple_agg_big
        slt_file.write("\n")
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `sequence`

```

    sequence = np.arange(1, row_n + 1)
    with open(agg_path, "w") as agg_file, open(slt_path, "w") as slt_file:
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `slt`

```
    sort_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/aggregate"

```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `slt_dir`

```
    sort_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/aggregate"

```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `slt_file`

```
    sequence = np.arange(1, row_n + 1)
    with open(agg_path, "w") as agg_file, open(slt_path, "w") as slt_file:
        # write to csv
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `slt_path`

```
    agg_path = sort_dir + "/test_simple_agg_big.csv"
    slt_path = slt_dir + "/test_simple_agg_big.slt"
    copy_path = copy_dir + "/test_simple_agg_...
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `sort_dir`

```
    row_n = 9000
    sort_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/aggregate"
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `sql`

```
    sort_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/aggregate"

```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `statement`

```
        # write to slt
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `str`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 9000
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `sum`

```

        # select sum(c1) from test_simple_agg_big

```

[↑ Back to docs](generate_aggregate_py_docs.md)


## T

### `TABLE`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `TINYINT`

```
        slt_file.write(
            "CREATE TABLE {} (c1 SMALLINT, c2 TINYINT);\n".format(table_name)
        )
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `True`

```

    os.makedirs(sort_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `table_name`

```

    table_name = "test_simple_agg_big_cpp"
    agg_path = sort_dir + "/test_simple_agg_big.csv"
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `test`

```
    row_n = 9000
    sort_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/aggregate"
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `test_data`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `test_simple_agg_big`

```

    table_name = "test_simple_agg_big_cpp"
    agg_path = sort_dir + "/test_simple_agg_big.csv"
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `test_simple_agg_big_cpp`

```

    table_name = "test_simple_agg_big_cpp"
    agg_path = sort_dir + "/test_simple_agg_big.csv"
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `tinyint`

```
        # select max(c1) from test_simple_agg_big
        # c2 is tinyint
        slt_file.write("\n")
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `type`

```
        "--generate",
        type=bool,
        default=False,
```

[↑ Back to docs](generate_aggregate_py_docs.md)


## V

### `var`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_aggregate_py_docs.md)


## W

### `WITH`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(
                table_name, copy_path
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `with`

```
    sequence = np.arange(1, row_n + 1)
    with open(agg_path, "w") as agg_file, open(slt_path, "w") as slt_file:
        # write to csv
```

[↑ Back to docs](generate_aggregate_py_docs.md)

### `write`

```
    with open(agg_path, "w") as agg_file, open(slt_path, "w") as slt_file:
        # write to csv
        for i in sequence:
```

[↑ Back to docs](generate_aggregate_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
