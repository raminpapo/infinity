# Keywords Index: generate_many_import_drop.py

**Source:** `tools/generate_many_import_drop.py`
**Total Keywords:** 95

---


## A

### `ArgumentParser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(
        description="Generate many import for test")
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `add`

```
            slt_file.write("\n")
        # # The delete will throw exception when compacting, so add this to wait for sometime
        # slt_file.writ...
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `add_argument`

```

    parser.add_argument(
        "-g",
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `already`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, csv_path
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `and`

```
import argparse
import random

```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `argparse`

```
import os
import argparse
import random
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `args`

```
    )
    args = parser.parse_args()
    generate(args.generate_if_exists, args.copy_dir)
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)


## B

### `bool`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 100
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)


## C

### `COPY`

```
                slt_file.write(
                    "COPY {} FROM '{}{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(
                        table_...
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `CREATE`

```
            slt_file.write(
                "CREATE TABLE {} (c1 INTEGER);\n".format(table_name))
            slt_file.write("\n")
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `CSV`

```
                slt_file.write(
                    "COPY {} FROM '{}{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(
                        table_...
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `cleanup`

```
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dml/cleanup"
    csv_name = "/{}.csv".format(table_name)
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `compact`

```
# generate 'test/sql/dml/compact/test_big_many_import_drop.slt'

```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `compacting`

```
            slt_file.write("\n")
        # # The delete will throw exception when compacting, so add this to wait for sometime
        # slt_file.writ...
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `copy`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 100
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `copy_dir`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 100
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `csv`

```

    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dml/cleanup"
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `csv_dir`

```

    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dml/cleanup"
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `csv_file`

```

    with open(csv_path, "w") as csv_file:
        for _ in range(p):
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `csv_name`

```
    slt_dir = "./test/sql/dml/cleanup"
    csv_name = "/{}.csv".format(table_name)
    slt_name = "/{}.slt".format(table_name)
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `csv_path`

```

    csv_path = csv_dir + csv_name
    slt_path = slt_dir + slt_name
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)


## D

### `DELETE`

```
        #     slt_file.write("statement ok\n")
        #     slt_file.write("DELETE FROM {} WHERE c1 = {};\n".format(table_name, v))
        #     slt...
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `DELIMITER`

```
                slt_file.write(
                    "COPY {} FROM '{}{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(
                        table_...
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `DROP`

```
            slt_file.write("statement ok\n")
            slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
            slt_file.write("\...
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `data`

```

    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dml/cleanup"
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `def`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 100
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `default`

```
        type=bool,
        default=False,
        dest="generate_if_exists",
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `delete`

```
            slt_file.write("\n")
        # # The delete will throw exception when compacting, so add this to wait for sometime
        # slt_file.writ...
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `description`

```
    parser = argparse.ArgumentParser(
        description="Generate many import for test")

```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `dest`

```
        default=False,
        dest="generate_if_exists",
    )
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `dml`

```
# generate 'test/sql/dml/compact/test_big_many_import_drop.slt'

```

[↑ Back to docs](generate_many_import_drop_py_docs.md)


## E

### `EXISTS`

```
            slt_file.write("statement ok\n")
            slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
            slt_file.write("\...
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `exception`

```
            slt_file.write("\n")
        # # The delete will throw exception when compacting, so add this to wait for sometime
        # slt_file.writ...
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `exist_ok`

```

    os.makedirs(csv_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `existed`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, csv_path
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `exists`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 100
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)


## F

### `FORMAT`

```
                slt_file.write(
                    "COPY {} FROM '{}{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(
                        table_...
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `FROM`

```
                slt_file.write(
                    "COPY {} FROM '{}{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(
                        table_...
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `False`

```
        type=bool,
        default=False,
        dest="generate_if_exists",
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `File`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, csv_path
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `for`

```
    slt_dir = "./test/sql/dml/cleanup"
    csv_name = "/{}.csv".format(table_name)
    slt_name = "/{}.slt".format(table_name)
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `format`

```
    slt_dir = "./test/sql/dml/cleanup"
    csv_name = "/{}.csv".format(table_name)
    slt_name = "/{}.slt".format(table_name)
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)


## G

### `Generate`

```
    parser = argparse.ArgumentParser(
        description="Generate many import for test")

```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `Generating`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, csv_path
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `generate`

```
# generate 'test/sql/dml/compact/test_big_many_import_drop.slt'

```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `generate_if_exists`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 100
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)


## I

### `INTEGER`

```
            slt_file.write(
                "CREATE TABLE {} (c1 INTEGER);\n".format(table_name))
            slt_file.write("\n")
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `import`

```
# generate 'test/sql/dml/compact/test_big_many_import_drop.slt'

```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `import_n`

```
    row_n = 100
    import_n = 100
    loop_n = 100
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `infinity`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)


## L

### `loop_n`

```
    import_n = 100
    loop_n = 100
    table_name = "test_big_many_import_drop"
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)


## M

### `makedirs`

```

    os.makedirs(csv_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `many`

```
# generate 'test/sql/dml/compact/test_big_many_import_drop.slt'

```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `max_v`

```
    p = 1000
    max_v = row_n // p

```

[↑ Back to docs](generate_many_import_drop_py_docs.md)


## N

### `not`

```
    os.makedirs(slt_dir, exist_ok=True)
    if os.path.exists(csv_path) and os.path.exists(slt_path) and not generate_if_exists:
        print(
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)


## O

### `open`

```

    with open(csv_path, "w") as csv_file:
        for _ in range(p):
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)


## P

### `parse_args`

```
    )
    args = parser.parse_args()
    generate(args.generate_if_exists, args.copy_dir)
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `parser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(
        description="Generate many import for test")
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `path`

```

    csv_path = csv_dir + csv_name
    slt_path = slt_dir + slt_name
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `print`

```
    if os.path.exists(csv_path) and os.path.exists(slt_path) and not generate_if_exists:
        print(
            "File {} and {} already existed ex...
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)


## Q

### `query`

```

        # slt_file.write("query I\n")
        # slt_file.write("SELECT * FROM {};\n".format(table_name))
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)


## R

### `random`

```
import argparse
import random

```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `range`

```
    with open(csv_path, "w") as csv_file:
        for _ in range(p):
            x = [i for i in range(max_v)]
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `return`

```
        )
        return

```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `row_n`

```
def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 100
    import_n = 100
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)


## S

### `SELECT`

```
        # slt_file.write("statement ok\n")
        # slt_file.write("SELECT * FROM {};\n".format(table_name))
        # slt_file.write("\n")
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `Skip`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, csv_path
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `shuffle`

```
            x = [i for i in range(max_v)]
            random.shuffle(x)
            for x1 in x:
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `slt`

```
# generate 'test/sql/dml/compact/test_big_many_import_drop.slt'

```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `slt_dir`

```
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dml/cleanup"
    csv_name = "/{}.csv".format(table_name)
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `slt_file`

```

    with open(slt_path, "w") as slt_file:
        for i in range(loop_n):
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `slt_name`

```
    csv_name = "/{}.csv".format(table_name)
    slt_name = "/{}.slt".format(table_name)

```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `slt_path`

```
    csv_path = csv_dir + csv_name
    slt_path = slt_dir + slt_name

```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `sometime`

```
            slt_file.write("\n")
        # # The delete will throw exception when compacting, so add this to wait for sometime
        # slt_file.writ...
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `sql`

```
# generate 'test/sql/dml/compact/test_big_many_import_drop.slt'

```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `statement`

```
        for i in range(loop_n):
            slt_file.write("statement ok\n")
            slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name...
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `str`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 100
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)


## T

### `TABLE`

```
            slt_file.write("statement ok\n")
            slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
            slt_file.write("\...
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `The`

```
            slt_file.write("\n")
        # # The delete will throw exception when compacting, so add this to wait for sometime
        # slt_file.writ...
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `True`

```

    os.makedirs(csv_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `table_name`

```
    loop_n = 100
    table_name = "test_big_many_import_drop"

```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `test`

```
# generate 'test/sql/dml/compact/test_big_many_import_drop.slt'

```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `test_big_many_import_drop`

```
# generate 'test/sql/dml/compact/test_big_many_import_drop.slt'

```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `test_data`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `this`

```
            slt_file.write("\n")
        # # The delete will throw exception when compacting, so add this to wait for sometime
        # slt_file.writ...
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `throw`

```
            slt_file.write("\n")
        # # The delete will throw exception when compacting, so add this to wait for sometime
        # slt_file.writ...
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `type`

```
        "--generate",
        type=bool,
        default=False,
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)


## V

### `var`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)


## W

### `WHERE`

```
        #     slt_file.write("statement ok\n")
        #     slt_file.write("DELETE FROM {} WHERE c1 = {};\n".format(table_name, v))
        #     slt...
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `WITH`

```
                slt_file.write(
                    "COPY {} FROM '{}{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(
                        table_...
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `wait`

```
            slt_file.write("\n")
        # # The delete will throw exception when compacting, so add this to wait for sometime
        # slt_file.writ...
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `when`

```
            slt_file.write("\n")
        # # The delete will throw exception when compacting, so add this to wait for sometime
        # slt_file.writ...
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `will`

```
            slt_file.write("\n")
        # # The delete will throw exception when compacting, so add this to wait for sometime
        # slt_file.writ...
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `with`

```

    with open(csv_path, "w") as csv_file:
        for _ in range(p):
```

[↑ Back to docs](generate_many_import_drop_py_docs.md)

### `write`

```
            for x1 in x:
                csv_file.write("{}\n".format(x1))

```

[↑ Back to docs](generate_many_import_drop_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
