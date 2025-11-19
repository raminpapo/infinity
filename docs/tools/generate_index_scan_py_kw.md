# Keywords Index: generate_index_scan.py

**Source:** `tools/generate_index_scan.py`
**Total Keywords:** 107

---


## A

### `AND`

```
        index_scan_slt_file.write(
            "SELECT * FROM {} WHERE (c1 < 5) OR (c1 > 10000 AND c1 < 10005) OR c1 = 19990 ORDER BY c1;\n".format(
 ...
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `ArgumentParser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate top data for test")

```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `add_argument`

```

    parser.add_argument("-g", "--generate", type=bool,
                        default=False, dest="generate_if_exists", )
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `already`

```
    if os.path.exists(csv_path) and os.path.exists(slt_path) and not generate_if_exists:
        print("File {} and {} already existed exists. Skip Ge...
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `and`

```
import argparse
import random

```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `argparse`

```
import os
import argparse
import random
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `args`

```
                        default="/var/infinity/test_data", dest="copy_dir", )
    args = parser.parse_args()
    generate(args.generate_if_exists, arg...
```

[↑ Back to docs](generate_index_scan_py_docs.md)


## B

### `big_index_scan`

```
    slt_dir = "./test/sql/dql/index_scan"
    csv_name = "/test_big_index_scan.csv"
    slt_name = "/big_index_scan.slt"
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `bool`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 20000
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `both`

```

        index_scan_slt_file.write("\n# both index scan and ordinary filter\n")
        index_scan_slt_file.write("query II\n")
```

[↑ Back to docs](generate_index_scan_py_docs.md)


## C

### `COPY`

```
        index_scan_slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(table_name, copy_path))

```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `CREATE`

```
        index_scan_slt_file.write(
            "CREATE TABLE {} (c1 integer, mod_256_min_128 tinyint, mod_7 tinyint);\n".format(table_name))

```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `CSV`

```
        index_scan_slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(table_name, copy_path))

```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `copy`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 20000
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `copy_dir`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 20000
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `copy_path`

```
    slt_path = slt_dir + slt_name
    copy_path = copy_dir + csv_name

```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `csv`

```
    row_n = 20000
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/index_scan"
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `csv_dir`

```
    row_n = 20000
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/index_scan"
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `csv_name`

```
    slt_dir = "./test/sql/dql/index_scan"
    csv_name = "/test_big_index_scan.csv"
    slt_name = "/big_index_scan.slt"
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `csv_path`

```

    csv_path = csv_dir + csv_name
    slt_path = slt_dir + slt_name
```

[↑ Back to docs](generate_index_scan_py_docs.md)


## D

### `DELIMITER`

```
        index_scan_slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(table_name, copy_path))

```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `DROP`

```
        index_scan_slt_file.write(
            "DROP TABLE IF EXISTS {};\n".format(table_name))

```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `data`

```
    row_n = 20000
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/index_scan"
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `def`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 20000
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `default`

```
    parser.add_argument("-g", "--generate", type=bool,
                        default=False, dest="generate_if_exists", )
    parser.add_argument("-c...
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `description`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate top data for test")

```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `dest`

```
    parser.add_argument("-g", "--generate", type=bool,
                        default=False, dest="generate_if_exists", )
    parser.add_argument("-c...
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `dql`

```
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/index_scan"
    csv_name = "/test_big_index_scan.csv"
```

[↑ Back to docs](generate_index_scan_py_docs.md)


## E

### `EXISTS`

```
        index_scan_slt_file.write(
            "DROP TABLE IF EXISTS {};\n".format(table_name))

```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `exist_ok`

```

    os.makedirs(csv_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `existed`

```
    if os.path.exists(csv_path) and os.path.exists(slt_path) and not generate_if_exists:
        print("File {} and {} already existed exists. Skip Ge...
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `exists`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 20000
```

[↑ Back to docs](generate_index_scan_py_docs.md)


## F

### `FORMAT`

```
        index_scan_slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(table_name, copy_path))

```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `FROM`

```
        index_scan_slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(table_name, copy_path))

```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `False`

```
    parser.add_argument("-g", "--generate", type=bool,
                        default=False, dest="generate_if_exists", )
    parser.add_argument("-c...
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `File`

```
    if os.path.exists(csv_path) and os.path.exists(slt_path) and not generate_if_exists:
        print("File {} and {} already existed exists. Skip Ge...
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `filter`

```

        index_scan_slt_file.write("\n# both index scan and ordinary filter\n")
        index_scan_slt_file.write("query II\n")
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `for`

```
    if os.path.exists(csv_path) and os.path.exists(slt_path) and not generate_if_exists:
        print("File {} and {} already existed exists. Skip Ge...
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `format`

```
    if os.path.exists(csv_path) and os.path.exists(slt_path) and not generate_if_exists:
        print("File {} and {} already existed exists. Skip Ge...
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `from`

```
        index_scan_slt_file.write("----\n")
        # from 5 to 9000 (included), 8996 rows
        for i in range(5, 9001):
```

[↑ Back to docs](generate_index_scan_py_docs.md)


## G

### `Generate`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate top data for test")

```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `Generating`

```
    if os.path.exists(csv_path) and os.path.exists(slt_path) and not generate_if_exists:
        print("File {} and {} already existed exists. Skip Ge...
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `generate`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 20000
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `generate_if_exists`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 20000
```

[↑ Back to docs](generate_index_scan_py_docs.md)


## I

### `III`

```
        index_scan_slt_file.write("\n# index scan with 2 index\n")
        index_scan_slt_file.write("query III\n")
        index_scan_slt_file.write(
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `INDEX`

```
        index_scan_slt_file.write(
            "CREATE INDEX idx_c1 on {}(c1);\n".format(table_name))

```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `idx_c1`

```
        index_scan_slt_file.write(
            "CREATE INDEX idx_c1 on {}(c1);\n".format(table_name))

```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `idx_mod_7`

```
        index_scan_slt_file.write(
            "CREATE INDEX idx_mod_7 on {}(mod_7);\n".format(table_name))

```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `import`

```
import os
import argparse
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `included`

```
        index_scan_slt_file.write("----\n")
        # from 5 to 9000 (included), 8996 rows
        for i in range(5, 9001):
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `index`

```
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/index_scan"
    csv_name = "/test_big_index_scan.csv"
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `index_scan`

```
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/index_scan"
    csv_name = "/test_big_index_scan.csv"
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `index_scan_csv_file`

```
        return
    with (open(csv_path, "w") as index_scan_csv_file, open(slt_path, "w") as index_scan_slt_file):
        x = [i for i in range(row_n)...
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `index_scan_slt_file`

```
        return
    with (open(csv_path, "w") as index_scan_csv_file, open(slt_path, "w") as index_scan_slt_file):
        x = [i for i in range(row_n)...
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `infinity`

```
    parser.add_argument("-c", "--copy", type=str,
                        default="/var/infinity/test_data", dest="copy_dir", )
    args = parser.pars...
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `integer`

```
        index_scan_slt_file.write(
            "CREATE TABLE {} (c1 integer, mod_256_min_128 tinyint, mod_7 tinyint);\n".format(table_name))

```

[↑ Back to docs](generate_index_scan_py_docs.md)


## L

### `large`

```

        index_scan_slt_file.write("\n# index scan large output (8996 rows)\n")
        index_scan_slt_file.write("query IV\n")
```

[↑ Back to docs](generate_index_scan_py_docs.md)


## M

### `makedirs`

```

    os.makedirs(csv_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `mod_256_min_128`

```
        index_scan_slt_file.write(
            "CREATE TABLE {} (c1 integer, mod_256_min_128 tinyint, mod_7 tinyint);\n".format(table_name))

```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `mod_7`

```
        index_scan_slt_file.write(
            "CREATE TABLE {} (c1 integer, mod_256_min_128 tinyint, mod_7 tinyint);\n".format(table_name))

```

[↑ Back to docs](generate_index_scan_py_docs.md)


## N

### `NOT`

```
        index_scan_slt_file.write(
            "SELECT * FROM {} WHERE ((c1 < 5) OR (c1 > 10000 AND c1 < 10005) OR c1 = 19990) AND NOT mod_7 = 1 ORDER...
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `n10001`

```
        index_scan_slt_file.write(
            "0 0 0\n1 1 1\n2 2 2\n3 3 3\n4 4 4\n10001 17 5\n10002 18 6\n10003 19 0\n10004 20 1\n19990 22 5\n")

```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `n10002`

```
        index_scan_slt_file.write(
            "0 0 0\n1 1 1\n2 2 2\n3 3 3\n4 4 4\n10001 17 5\n10002 18 6\n10003 19 0\n10004 20 1\n19990 22 5\n")

```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `n10003`

```
        index_scan_slt_file.write(
            "0 0 0\n1 1 1\n2 2 2\n3 3 3\n4 4 4\n10001 17 5\n10002 18 6\n10003 19 0\n10004 20 1\n19990 22 5\n")

```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `n10004`

```
        index_scan_slt_file.write(
            "0 0 0\n1 1 1\n2 2 2\n3 3 3\n4 4 4\n10001 17 5\n10002 18 6\n10003 19 0\n10004 20 1\n19990 22 5\n")

```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `n19990`

```
        index_scan_slt_file.write(
            "0 0 0\n1 1 1\n2 2 2\n3 3 3\n4 4 4\n10001 17 5\n10002 18 6\n10003 19 0\n10004 20 1\n19990 22 5\n")

```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `not`

```
    os.makedirs(slt_dir, exist_ok=True)
    if os.path.exists(csv_path) and os.path.exists(slt_path) and not generate_if_exists:
        print("File {...
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `nstatement`

```

        index_scan_slt_file.write("\nstatement ok\n")
        index_scan_slt_file.write(
```

[↑ Back to docs](generate_index_scan_py_docs.md)


## O

### `ORDER`

```
        index_scan_slt_file.write(
            "SELECT * FROM {} WHERE (c1 < 5) OR (c1 > 10000 AND c1 < 10005) OR c1 = 19990 ORDER BY c1;\n".format(
 ...
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `open`

```
        return
    with (open(csv_path, "w") as index_scan_csv_file, open(slt_path, "w") as index_scan_slt_file):
        x = [i for i in range(row_n)...
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `ordinary`

```

        index_scan_slt_file.write("\n# both index scan and ordinary filter\n")
        index_scan_slt_file.write("query II\n")
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `output`

```

        index_scan_slt_file.write("\n# index scan large output (8996 rows)\n")
        index_scan_slt_file.write("query IV\n")
```

[↑ Back to docs](generate_index_scan_py_docs.md)


## P

### `parse_args`

```
                        default="/var/infinity/test_data", dest="copy_dir", )
    args = parser.parse_args()
    generate(args.generate_if_exists, arg...
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `parser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate top data for test")

```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `path`

```

    csv_path = csv_dir + csv_name
    slt_path = slt_dir + slt_name
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `print`

```
    if os.path.exists(csv_path) and os.path.exists(slt_path) and not generate_if_exists:
        print("File {} and {} already existed exists. Skip Ge...
```

[↑ Back to docs](generate_index_scan_py_docs.md)


## Q

### `query`

```
        index_scan_slt_file.write("\n# index scan\n")
        index_scan_slt_file.write("query I\n")
        index_scan_slt_file.write(
```

[↑ Back to docs](generate_index_scan_py_docs.md)


## R

### `random`

```
import argparse
import random

```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `range`

```
    with (open(csv_path, "w") as index_scan_csv_file, open(slt_path, "w") as index_scan_slt_file):
        x = [i for i in range(row_n)]
        rando...
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `return`

```
            slt_path, csv_path))
        return
    with (open(csv_path, "w") as index_scan_csv_file, open(slt_path, "w") as index_scan_slt_file):
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `row_n`

```
def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 20000
    csv_dir = "./test/data/csv"
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `rows`

```

        index_scan_slt_file.write("\n# index scan large output (8996 rows)\n")
        index_scan_slt_file.write("query IV\n")
```

[↑ Back to docs](generate_index_scan_py_docs.md)


## S

### `SELECT`

```
        index_scan_slt_file.write(
            "SELECT * FROM {} WHERE (c1 < 5) OR (c1 > 10000 AND c1 < 10005) OR c1 = 19990 ORDER BY c1;\n".format(
 ...
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `Skip`

```
    if os.path.exists(csv_path) and os.path.exists(slt_path) and not generate_if_exists:
        print("File {} and {} already existed exists. Skip Ge...
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `scan`

```
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/index_scan"
    csv_name = "/test_big_index_scan.csv"
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `shuffle`

```
        x = [i for i in range(row_n)]
        random.shuffle(x)
        for i in x:
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `slt`

```
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/index_scan"
    csv_name = "/test_big_index_scan.csv"
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `slt_dir`

```
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/index_scan"
    csv_name = "/test_big_index_scan.csv"
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `slt_name`

```
    csv_name = "/test_big_index_scan.csv"
    slt_name = "/big_index_scan.slt"
    table_name = "test_big_index_scan"
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `slt_path`

```
    csv_path = csv_dir + csv_name
    slt_path = slt_dir + slt_name
    copy_path = copy_dir + csv_name
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `sql`

```
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/index_scan"
    csv_name = "/test_big_index_scan.csv"
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `statement`

```

        index_scan_slt_file.write("statement ok\n")
        index_scan_slt_file.write(
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `str`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 20000
```

[↑ Back to docs](generate_index_scan_py_docs.md)


## T

### `TABLE`

```
        index_scan_slt_file.write(
            "DROP TABLE IF EXISTS {};\n".format(table_name))

```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `True`

```

    os.makedirs(csv_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `table_name`

```
    slt_name = "/big_index_scan.slt"
    table_name = "test_big_index_scan"

```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `test`

```
    row_n = 20000
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/index_scan"
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `test_big_index_scan`

```
    slt_dir = "./test/sql/dql/index_scan"
    csv_name = "/test_big_index_scan.csv"
    slt_name = "/big_index_scan.slt"
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `test_data`

```
    parser.add_argument("-c", "--copy", type=str,
                        default="/var/infinity/test_data", dest="copy_dir", )
    args = parser.pars...
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `tinyint`

```
        index_scan_slt_file.write(
            "CREATE TABLE {} (c1 integer, mod_256_min_128 tinyint, mod_7 tinyint);\n".format(table_name))

```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `top`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate top data for test")

```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `type`

```

    parser.add_argument("-g", "--generate", type=bool,
                        default=False, dest="generate_if_exists", )
```

[↑ Back to docs](generate_index_scan_py_docs.md)


## V

### `var`

```
    parser.add_argument("-c", "--copy", type=str,
                        default="/var/infinity/test_data", dest="copy_dir", )
    args = parser.pars...
```

[↑ Back to docs](generate_index_scan_py_docs.md)


## W

### `WHERE`

```
        index_scan_slt_file.write(
            "SELECT * FROM {} WHERE (c1 < 5) OR (c1 > 10000 AND c1 < 10005) OR c1 = 19990 ORDER BY c1;\n".format(
 ...
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `WITH`

```
        index_scan_slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(table_name, copy_path))

```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `with`

```
        return
    with (open(csv_path, "w") as index_scan_csv_file, open(slt_path, "w") as index_scan_slt_file):
        x = [i for i in range(row_n)...
```

[↑ Back to docs](generate_index_scan_py_docs.md)

### `write`

```
            k = i % 7
            index_scan_csv_file.write("{},{},{}\n".format(i, j, k))

```

[↑ Back to docs](generate_index_scan_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
