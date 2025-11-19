# Keywords Index: generate_top_varchar.py

**Source:** `tools/generate_top_varchar.py`
**Total Keywords:** 97

---


## A

### `ArgumentParser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate top data for test")

```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `add_argument`

```

    parser.add_argument("-g", "--generate", type=bool,
                        default=False, dest="generate_if_exists", )
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `already`

```
    if os.path.exists(csv_path) and os.path.exists(slt_path) and not generate_if_exists:
        print("File {} and {} already existed exists. Skip Ge...
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `and`

```
import argparse
import random
import string
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `argparse`

```
import os
import argparse
import random
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `args`

```
                        default="/var/infinity/test_data", dest="copy_dir", )
    args = parser.parse_args()
    generate(args.generate_if_exists, arg...
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `ascii_letters`

```
    if i % 3 == 0:
        return optional_common_prefix + ''.join(random.choices(string.ascii_letters, k=random.randint(1, 97)))
    else:
```

[↑ Back to docs](generate_top_varchar_py_docs.md)


## B

### `big_top_varchar`

```
    slt_dir = "./test/sql/dql/sort_top"
    csv_name = "/test_big_top_varchar.csv"
    slt_name = "/big_top_varchar.slt"
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `bool`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 10000
```

[↑ Back to docs](generate_top_varchar_py_docs.md)


## C

### `COPY`

```
        top_slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(table_name, copy_path))

```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `CREATE`

```
        top_slt_file.write(
            "CREATE TABLE {} (c1 varchar, c2 integer);\n".format(table_name))
        top_slt_file.write("\n")
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `CSV`

```
        top_slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(table_name, copy_path))

```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `choices`

```
    if i % 3 == 0:
        return optional_common_prefix + ''.join(random.choices(string.ascii_letters, k=random.randint(1, 97)))
    else:
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `copy`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 10000
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `copy_dir`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 10000
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `copy_path`

```
    slt_path = slt_dir + slt_name
    copy_path = copy_dir + csv_name

```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `csv`

```
    limit_offset = [[10, 9000], [10, 10], [8, 9995], [9000, 1000], [100000, 0]]
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/sort_top...
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `csv_dir`

```
    limit_offset = [[10, 9000], [10, 10], [8, 9995], [9000, 1000], [100000, 0]]
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/sort_top...
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `csv_name`

```
    slt_dir = "./test/sql/dql/sort_top"
    csv_name = "/test_big_top_varchar.csv"
    slt_name = "/big_top_varchar.slt"
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `csv_path`

```

    csv_path = csv_dir + csv_name
    slt_path = slt_dir + slt_name
```

[↑ Back to docs](generate_top_varchar_py_docs.md)


## D

### `DELIMITER`

```
        top_slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(table_name, copy_path))

```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `DROP`

```
        top_slt_file.write("statement ok\n")
        top_slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        top_slt_file.write("\...
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `data`

```
    limit_offset = [[10, 9000], [10, 10], [8, 9995], [9000, 1000], [100000, 0]]
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/sort_top...
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `def`

```

def my_get_random_string(i):
    optional_common_prefix = "PrefixExample"
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `default`

```
    parser.add_argument("-g", "--generate", type=bool,
                        default=False, dest="generate_if_exists", )
    parser.add_argument("-c...
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `description`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate top data for test")

```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `dest`

```
    parser.add_argument("-g", "--generate", type=bool,
                        default=False, dest="generate_if_exists", )
    parser.add_argument("-c...
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `dql`

```
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/sort_top"
    csv_name = "/test_big_top_varchar.csv"
```

[↑ Back to docs](generate_top_varchar_py_docs.md)


## E

### `EXISTS`

```
        top_slt_file.write("statement ok\n")
        top_slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        top_slt_file.write("\...
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `else`

```
        return optional_common_prefix + ''.join(random.choices(string.ascii_letters, k=random.randint(1, 97)))
    else:
        return ''.join(random...
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `exist_ok`

```

    os.makedirs(csv_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `existed`

```
    if os.path.exists(csv_path) and os.path.exists(slt_path) and not generate_if_exists:
        print("File {} and {} already existed exists. Skip Ge...
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `exists`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 10000
```

[↑ Back to docs](generate_top_varchar_py_docs.md)


## F

### `FORMAT`

```
        top_slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(table_name, copy_path))

```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `FROM`

```
        top_slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(table_name, copy_path))

```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `False`

```
    parser.add_argument("-g", "--generate", type=bool,
                        default=False, dest="generate_if_exists", )
    parser.add_argument("-c...
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `File`

```
    if os.path.exists(csv_path) and os.path.exists(slt_path) and not generate_if_exists:
        print("File {} and {} already existed exists. Skip Ge...
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `for`

```
    if os.path.exists(csv_path) and os.path.exists(slt_path) and not generate_if_exists:
        print("File {} and {} already existed exists. Skip Ge...
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `format`

```
    if os.path.exists(csv_path) and os.path.exists(slt_path) and not generate_if_exists:
        print("File {} and {} already existed exists. Skip Ge...
```

[↑ Back to docs](generate_top_varchar_py_docs.md)


## G

### `Generate`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate top data for test")

```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `Generating`

```
    if os.path.exists(csv_path) and os.path.exists(slt_path) and not generate_if_exists:
        print("File {} and {} already existed exists. Skip Ge...
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `generate`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 10000
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `generate_if_exists`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 10000
```

[↑ Back to docs](generate_top_varchar_py_docs.md)


## I

### `import`

```
import os
import argparse
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `infinity`

```
    parser.add_argument("-c", "--copy", type=str,
                        default="/var/infinity/test_data", dest="copy_dir", )
    args = parser.pars...
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `integer`

```
        top_slt_file.write(
            "CREATE TABLE {} (c1 varchar, c2 integer);\n".format(table_name))
        top_slt_file.write("\n")
```

[↑ Back to docs](generate_top_varchar_py_docs.md)


## J

### `join`

```
    if i % 3 == 0:
        return optional_common_prefix + ''.join(random.choices(string.ascii_letters, k=random.randint(1, 97)))
    else:
```

[↑ Back to docs](generate_top_varchar_py_docs.md)


## L

### `lim_off`

```
        x.sort()
        for lim_off in limit_offset:
            limit = lim_off[0]
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `limit`

```
    row_n = 10000
    limit_offset = [[10, 9000], [10, 10], [8, 9995], [9000, 1000], [100000, 0]]
    csv_dir = "./test/data/csv"
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `limit_offset`

```
    row_n = 10000
    limit_offset = [[10, 9000], [10, 10], [8, 9995], [9000, 1000], [100000, 0]]
    csv_dir = "./test/data/csv"
```

[↑ Back to docs](generate_top_varchar_py_docs.md)


## M

### `makedirs`

```

    os.makedirs(csv_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `min`

```

            limit = min(limit, row_n - offset)
            for j in range(limit):
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `my_get_random_string`

```

def my_get_random_string(i):
    optional_common_prefix = "PrefixExample"
```

[↑ Back to docs](generate_top_varchar_py_docs.md)


## N

### `not`

```
    os.makedirs(slt_dir, exist_ok=True)
    if os.path.exists(csv_path) and os.path.exists(slt_path) and not generate_if_exists:
        print("File {...
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `nquery`

```
            offset = lim_off[1]
            top_slt_file.write("\nquery I\n")
            top_slt_file.write(
```

[↑ Back to docs](generate_top_varchar_py_docs.md)


## O

### `offset`

```
    row_n = 10000
    limit_offset = [[10, 9000], [10, 10], [8, 9995], [9000, 1000], [100000, 0]]
    csv_dir = "./test/data/csv"
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `open`

```
        return
    with (open(csv_path, "w") as top_csv_file, open(slt_path, "w") as top_slt_file):
        x = [(my_get_random_string(i), i) for i in...
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `optional_common_prefix`

```
def my_get_random_string(i):
    optional_common_prefix = "PrefixExample"
    if i % 3 == 0:
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `order`

```
            top_slt_file.write(
                "SELECT * FROM {} order by c1, c2 limit {} offset {};\n".format(table_name, limit, offset))
          ...
```

[↑ Back to docs](generate_top_varchar_py_docs.md)


## P

### `PrefixExample`

```
def my_get_random_string(i):
    optional_common_prefix = "PrefixExample"
    if i % 3 == 0:
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `parse_args`

```
                        default="/var/infinity/test_data", dest="copy_dir", )
    args = parser.parse_args()
    generate(args.generate_if_exists, arg...
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `parser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate top data for test")

```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `path`

```

    csv_path = csv_dir + csv_name
    slt_path = slt_dir + slt_name
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `print`

```
    if os.path.exists(csv_path) and os.path.exists(slt_path) and not generate_if_exists:
        print("File {} and {} already existed exists. Skip Ge...
```

[↑ Back to docs](generate_top_varchar_py_docs.md)


## R

### `randint`

```
    if i % 3 == 0:
        return optional_common_prefix + ''.join(random.choices(string.ascii_letters, k=random.randint(1, 97)))
    else:
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `random`

```
import argparse
import random
import string
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `range`

```
    with (open(csv_path, "w") as top_csv_file, open(slt_path, "w") as top_slt_file):
        x = [(my_get_random_string(i), i) for i in range(row_n)]
...
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `return`

```
    if i % 3 == 0:
        return optional_common_prefix + ''.join(random.choices(string.ascii_letters, k=random.randint(1, 97)))
    else:
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `row_n`

```
def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 10000
    limit_offset = [[10, 9000], [10, 10], [8, 9995], [9000, 1000], [100000, 0...
```

[↑ Back to docs](generate_top_varchar_py_docs.md)


## S

### `SELECT`

```
            top_slt_file.write(
                "SELECT * FROM {} order by c1, c2 limit {} offset {};\n".format(table_name, limit, offset))
          ...
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `Skip`

```
    if os.path.exists(csv_path) and os.path.exists(slt_path) and not generate_if_exists:
        print("File {} and {} already existed exists. Skip Ge...
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `shuffle`

```
        x = [(my_get_random_string(i), i) for i in range(row_n)]
        random.shuffle(x)
        for s, i in x:
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `slt`

```
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/sort_top"
    csv_name = "/test_big_top_varchar.csv"
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `slt_dir`

```
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/sort_top"
    csv_name = "/test_big_top_varchar.csv"
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `slt_name`

```
    csv_name = "/test_big_top_varchar.csv"
    slt_name = "/big_top_varchar.slt"
    table_name = "test_big_top_varchar"
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `slt_path`

```
    csv_path = csv_dir + csv_name
    slt_path = slt_dir + slt_name
    copy_path = copy_dir + csv_name
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `sort`

```
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/sort_top"
    csv_name = "/test_big_top_varchar.csv"
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `sort_top`

```
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/sort_top"
    csv_name = "/test_big_top_varchar.csv"
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `sql`

```
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/sort_top"
    csv_name = "/test_big_top_varchar.csv"
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `statement`

```

        top_slt_file.write("statement ok\n")
        top_slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `str`

```
import random
import string

```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `string`

```
import random
import string

```

[↑ Back to docs](generate_top_varchar_py_docs.md)


## T

### `TABLE`

```
        top_slt_file.write("statement ok\n")
        top_slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        top_slt_file.write("\...
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `True`

```

    os.makedirs(csv_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `table_name`

```
    slt_name = "/big_top_varchar.slt"
    table_name = "test_big_top_varchar"

```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `test`

```
    limit_offset = [[10, 9000], [10, 10], [8, 9995], [9000, 1000], [100000, 0]]
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/sort_top...
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `test_big_top_varchar`

```
    slt_dir = "./test/sql/dql/sort_top"
    csv_name = "/test_big_top_varchar.csv"
    slt_name = "/big_top_varchar.slt"
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `test_data`

```
    parser.add_argument("-c", "--copy", type=str,
                        default="/var/infinity/test_data", dest="copy_dir", )
    args = parser.pars...
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `top`

```
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/sort_top"
    csv_name = "/test_big_top_varchar.csv"
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `top_csv_file`

```
        return
    with (open(csv_path, "w") as top_csv_file, open(slt_path, "w") as top_slt_file):
        x = [(my_get_random_string(i), i) for i in...
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `top_slt_file`

```
        return
    with (open(csv_path, "w") as top_csv_file, open(slt_path, "w") as top_slt_file):
        x = [(my_get_random_string(i), i) for i in...
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `type`

```

    parser.add_argument("-g", "--generate", type=bool,
                        default=False, dest="generate_if_exists", )
```

[↑ Back to docs](generate_top_varchar_py_docs.md)


## V

### `var`

```
    slt_dir = "./test/sql/dql/sort_top"
    csv_name = "/test_big_top_varchar.csv"
    slt_name = "/big_top_varchar.slt"
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `varchar`

```
    slt_dir = "./test/sql/dql/sort_top"
    csv_name = "/test_big_top_varchar.csv"
    slt_name = "/big_top_varchar.slt"
```

[↑ Back to docs](generate_top_varchar_py_docs.md)


## W

### `WITH`

```
        top_slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(table_name, copy_path))

```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `with`

```
        return
    with (open(csv_path, "w") as top_csv_file, open(slt_path, "w") as top_slt_file):
        x = [(my_get_random_string(i), i) for i in...
```

[↑ Back to docs](generate_top_varchar_py_docs.md)

### `write`

```
        for s, i in x:
            top_csv_file.write("{},{}\n".format(s, i))

```

[↑ Back to docs](generate_top_varchar_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
