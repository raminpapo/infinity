# Keywords Index: generate_limit.py

**Source:** `tools/generate_limit.py`
**Total Keywords:** 79

---


## A

### `ArgumentParser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(
        description="Generate limit data for test")
```

[↑ Back to docs](generate_limit_py_docs.md)

### `add_argument`

```

    parser.add_argument(
        "-g",
```

[↑ Back to docs](generate_limit_py_docs.md)

### `already`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, limit_path
```

[↑ Back to docs](generate_limit_py_docs.md)

### `and`

```
import numpy as np
import random
import os
```

[↑ Back to docs](generate_limit_py_docs.md)

### `argparse`

```
import os
import argparse

```

[↑ Back to docs](generate_limit_py_docs.md)

### `args`

```
    )
    args = parser.parse_args()
    generate(args.generate_if_exists, args.copy_dir)
```

[↑ Back to docs](generate_limit_py_docs.md)


## B

### `big_limit`

```

    table_name = "test_big_limit"
    limit_path = limit_dir + "/test_big_limit.csv"
```

[↑ Back to docs](generate_limit_py_docs.md)

### `bool`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 9000
```

[↑ Back to docs](generate_limit_py_docs.md)


## C

### `COPY`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(
                table_name, copy_path
```

[↑ Back to docs](generate_limit_py_docs.md)

### `CREATE`

```
        slt_file.write(
            "CREATE TABLE {} (c1 int, c2 int);\n".format(table_name)
        )
```

[↑ Back to docs](generate_limit_py_docs.md)

### `CSV`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(
                table_name, copy_path
```

[↑ Back to docs](generate_limit_py_docs.md)

### `copy`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 9000
```

[↑ Back to docs](generate_limit_py_docs.md)

### `copy_dir`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 9000
```

[↑ Back to docs](generate_limit_py_docs.md)

### `copy_path`

```
    slt_path = slt_dir + "/big_limit.slt"
    copy_path = copy_dir + "/test_big_limit.csv"

```

[↑ Back to docs](generate_limit_py_docs.md)

### `csv`

```
    offset = 20
    limit_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql"
```

[↑ Back to docs](generate_limit_py_docs.md)


## D

### `DELIMITER`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(
                table_name, copy_path
```

[↑ Back to docs](generate_limit_py_docs.md)

### `DROP`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_limit_py_docs.md)

### `data`

```
    offset = 20
    limit_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql"
```

[↑ Back to docs](generate_limit_py_docs.md)

### `def`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 9000
```

[↑ Back to docs](generate_limit_py_docs.md)

### `default`

```
        type=bool,
        default=False,
        dest="generate_if_exists",
```

[↑ Back to docs](generate_limit_py_docs.md)

### `description`

```
    parser = argparse.ArgumentParser(
        description="Generate limit data for test")

```

[↑ Back to docs](generate_limit_py_docs.md)

### `dest`

```
        default=False,
        dest="generate_if_exists",
    )
```

[↑ Back to docs](generate_limit_py_docs.md)

### `dql`

```
    limit_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql"

```

[↑ Back to docs](generate_limit_py_docs.md)


## E

### `EXISTS`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_limit_py_docs.md)

### `exist_ok`

```

    os.makedirs(limit_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_limit_py_docs.md)

### `existed`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, limit_path
```

[↑ Back to docs](generate_limit_py_docs.md)

### `exists`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 9000
```

[↑ Back to docs](generate_limit_py_docs.md)


## F

### `FORMAT`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(
                table_name, copy_path
```

[↑ Back to docs](generate_limit_py_docs.md)

### `FROM`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(
                table_name, copy_path
```

[↑ Back to docs](generate_limit_py_docs.md)

### `False`

```
        type=bool,
        default=False,
        dest="generate_if_exists",
```

[↑ Back to docs](generate_limit_py_docs.md)

### `File`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, limit_path
```

[↑ Back to docs](generate_limit_py_docs.md)

### `for`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, limit_path
```

[↑ Back to docs](generate_limit_py_docs.md)

### `format`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, limit_path
```

[↑ Back to docs](generate_limit_py_docs.md)


## G

### `Generate`

```
    parser = argparse.ArgumentParser(
        description="Generate limit data for test")

```

[↑ Back to docs](generate_limit_py_docs.md)

### `Generating`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, limit_path
```

[↑ Back to docs](generate_limit_py_docs.md)

### `generate`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 9000
```

[↑ Back to docs](generate_limit_py_docs.md)

### `generate_if_exists`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 9000
```

[↑ Back to docs](generate_limit_py_docs.md)


## I

### `import`

```
import numpy as np
import random
```

[↑ Back to docs](generate_limit_py_docs.md)

### `infinity`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_limit_py_docs.md)

### `int`

```
    if os.path.exists(limit_path) and os.path.exists(slt_path) and not generate_if_exists:
        print(
            "File {} and {} already existed ...
```

[↑ Back to docs](generate_limit_py_docs.md)


## L

### `limit`

```
    row_n = 9000
    limit = 8500
    offset = 20
```

[↑ Back to docs](generate_limit_py_docs.md)

### `limit_dir`

```
    offset = 20
    limit_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql"
```

[↑ Back to docs](generate_limit_py_docs.md)

### `limit_file`

```
        return
    with open(limit_path, "w") as limit_file, open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_limit_py_docs.md)

### `limit_path`

```
    table_name = "test_big_limit"
    limit_path = limit_dir + "/test_big_limit.csv"
    slt_path = slt_dir + "/big_limit.slt"
```

[↑ Back to docs](generate_limit_py_docs.md)


## M

### `makedirs`

```

    os.makedirs(limit_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_limit_py_docs.md)


## N

### `not`

```
    os.makedirs(slt_dir, exist_ok=True)
    if os.path.exists(limit_path) and os.path.exists(slt_path) and not generate_if_exists:
        print(
```

[↑ Back to docs](generate_limit_py_docs.md)

### `numpy`

```
import numpy as np
import random
```

[↑ Back to docs](generate_limit_py_docs.md)


## O

### `offset`

```
    limit = 8500
    offset = 20
    limit_dir = "./test/data/csv"
```

[↑ Back to docs](generate_limit_py_docs.md)

### `open`

```
        return
    with open(limit_path, "w") as limit_file, open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_limit_py_docs.md)

### `order`

```
        slt_file.write(
            "SELECT * FROM {} order by c1 limit {} offset {};\n".format(table_name, limit, offset))
        slt_file.write("--...
```

[↑ Back to docs](generate_limit_py_docs.md)


## P

### `parse_args`

```
    )
    args = parser.parse_args()
    generate(args.generate_if_exists, args.copy_dir)
```

[↑ Back to docs](generate_limit_py_docs.md)

### `parser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(
        description="Generate limit data for test")
```

[↑ Back to docs](generate_limit_py_docs.md)

### `path`

```
    table_name = "test_big_limit"
    limit_path = limit_dir + "/test_big_limit.csv"
    slt_path = slt_dir + "/big_limit.slt"
```

[↑ Back to docs](generate_limit_py_docs.md)

### `print`

```
    if os.path.exists(limit_path) and os.path.exists(slt_path) and not generate_if_exists:
        print(
            "File {} and {} already existed ...
```

[↑ Back to docs](generate_limit_py_docs.md)


## Q

### `query`

```
        slt_file.write("\n")
        slt_file.write("query I\n")
        slt_file.write(
```

[↑ Back to docs](generate_limit_py_docs.md)


## R

### `random`

```
import numpy as np
import random
import os
```

[↑ Back to docs](generate_limit_py_docs.md)

### `range`

```

        for i in range(row_n):
            limit_file.write(f"{i},0")
```

[↑ Back to docs](generate_limit_py_docs.md)

### `return`

```
        )
        return
    with open(limit_path, "w") as limit_file, open(slt_path, "w") as slt_file:
```

[↑ Back to docs](generate_limit_py_docs.md)

### `row_n`

```
def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 9000
    limit = 8500
```

[↑ Back to docs](generate_limit_py_docs.md)


## S

### `SELECT`

```
        slt_file.write(
            "SELECT * FROM {} order by c1 limit {} offset {};\n".format(table_name, limit, offset))
        slt_file.write("--...
```

[↑ Back to docs](generate_limit_py_docs.md)

### `Skip`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, limit_path
```

[↑ Back to docs](generate_limit_py_docs.md)

### `slt`

```
    limit_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql"

```

[↑ Back to docs](generate_limit_py_docs.md)

### `slt_dir`

```
    limit_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql"

```

[↑ Back to docs](generate_limit_py_docs.md)

### `slt_file`

```
        return
    with open(limit_path, "w") as limit_file, open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_limit_py_docs.md)

### `slt_path`

```
    limit_path = limit_dir + "/test_big_limit.csv"
    slt_path = slt_dir + "/big_limit.slt"
    copy_path = copy_dir + "/test_big_limit.csv"
```

[↑ Back to docs](generate_limit_py_docs.md)

### `sql`

```
    limit_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql"

```

[↑ Back to docs](generate_limit_py_docs.md)

### `statement`

```
    with open(limit_path, "w") as limit_file, open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
        slt_file.write("DROP T...
```

[↑ Back to docs](generate_limit_py_docs.md)

### `str`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 9000
```

[↑ Back to docs](generate_limit_py_docs.md)


## T

### `TABLE`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_limit_py_docs.md)

### `True`

```

    os.makedirs(limit_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_limit_py_docs.md)

### `table_name`

```

    table_name = "test_big_limit"
    limit_path = limit_dir + "/test_big_limit.csv"
```

[↑ Back to docs](generate_limit_py_docs.md)

### `test`

```
    offset = 20
    limit_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql"
```

[↑ Back to docs](generate_limit_py_docs.md)

### `test_big_limit`

```

    table_name = "test_big_limit"
    limit_path = limit_dir + "/test_big_limit.csv"
```

[↑ Back to docs](generate_limit_py_docs.md)

### `test_data`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_limit_py_docs.md)

### `type`

```
        "--generate",
        type=bool,
        default=False,
```

[↑ Back to docs](generate_limit_py_docs.md)


## V

### `var`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_limit_py_docs.md)


## W

### `WITH`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(
                table_name, copy_path
```

[↑ Back to docs](generate_limit_py_docs.md)

### `with`

```
        return
    with open(limit_path, "w") as limit_file, open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_limit_py_docs.md)

### `write`

```
    with open(limit_path, "w") as limit_file, open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
        slt_file.write("DROP T...
```

[↑ Back to docs](generate_limit_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
