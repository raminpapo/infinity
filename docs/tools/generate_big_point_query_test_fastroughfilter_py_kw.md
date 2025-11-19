# Keywords Index: generate_big_point_query_test_fastroughfilter.py

**Source:** `tools/generate_big_point_query_test_fastroughfilter.py`
**Total Keywords:** 94

---


## A

### `ArgumentParser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(
        description="Generate point query test data")
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `add_argument`

```

    parser.add_argument("-g", "--generate", type=bool,
                        default=False, dest="generate_if_exists", )
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `already`

```
    if os.path.exists(slt_path1) and os.path.exists(slt_path2) and not generate_if_exists:
        print("File {} and {} already existed exists. Skip ...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `and`

```
import argparse
import random

```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `argparse`

```
import os
import argparse
import random
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `args`

```
                        default="/var/infinity/test_data", dest="copy_dir", )
    args = parser.parse_args()
    generate(args.generate_if_exists, arg...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)


## B

### `big_point_query_bloom_filter_exist`

```
    table_name1 = "test_big_point_query_bloom_filter_miss"
    table_name2 = "test_big_point_query_bloom_filter_exist"
    slt_name1 = "/big_point_que...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `big_point_query_bloom_filter_miss`

```
    csv_name = "/test_big_top.csv"
    table_name1 = "test_big_point_query_bloom_filter_miss"
    table_name2 = "test_big_point_query_bloom_filter_exi...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `bloom_filter_columns`

```
        test_slt_file1.write(
            "CREATE TABLE {} (c1 integer, c2 boolean) PROPERTIES (bloom_filter_columns = \"c1,c2\");\n".format(
        ...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `bool`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 1000000
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `boolean`

```
        test_slt_file1.write(
            "CREATE TABLE {} (c1 integer, c2 boolean) PROPERTIES (bloom_filter_columns = \"c1,c2\");\n".format(
        ...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)


## C

### `COPY`

```
        test_slt_file1.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(table_name1, copy_path))

```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `CREATE`

```
        test_slt_file1.write(
            "CREATE TABLE {} (c1 integer, c2 boolean) PROPERTIES (bloom_filter_columns = \"c1,c2\");\n".format(
        ...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `CSV`

```
        test_slt_file1.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(table_name1, copy_path))

```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `copy`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 1000000
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `copy_dir`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 1000000
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `copy_path`

```

    copy_path = copy_dir + csv_name
    slt_path1 = slt_dir + slt_name1
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `csv`

```
    repeat_n = 100
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/filter"
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `csv_dir`

```
    repeat_n = 100
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/filter"
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `csv_name`

```
    slt_dir = "./test/sql/dql/filter"
    csv_name = "/test_big_top.csv"
    table_name1 = "test_big_point_query_bloom_filter_miss"
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)


## D

### `DELIMITER`

```
        test_slt_file1.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(table_name1, copy_path))

```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `DROP`

```
        test_slt_file1.write("statement ok\n")
        test_slt_file1.write("DROP TABLE IF EXISTS {};\n".format(table_name1))
        test_slt_file1.w...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `data`

```
    repeat_n = 100
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/filter"
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `def`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 1000000
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `default`

```
    parser.add_argument("-g", "--generate", type=bool,
                        default=False, dest="generate_if_exists", )
    parser.add_argument("-c...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `description`

```
    parser = argparse.ArgumentParser(
        description="Generate point query test data")

```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `dest`

```
    parser.add_argument("-g", "--generate", type=bool,
                        default=False, dest="generate_if_exists", )
    parser.add_argument("-c...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `dql`

```
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/filter"
    csv_name = "/test_big_top.csv"
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)


## E

### `EXISTS`

```
        test_slt_file1.write("statement ok\n")
        test_slt_file1.write("DROP TABLE IF EXISTS {};\n".format(table_name1))
        test_slt_file1.w...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `else`

```
            test_slt_file2.write("{} {}\n".format(
                x, "true" if x % 3 == 0 else "false"))

```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `exist_ok`

```

    os.makedirs(csv_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `existed`

```
    if os.path.exists(slt_path1) and os.path.exists(slt_path2) and not generate_if_exists:
        print("File {} and {} already existed exists. Skip ...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `exists`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 1000000
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)


## F

### `FORMAT`

```
        test_slt_file1.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(table_name1, copy_path))

```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `FROM`

```
        test_slt_file1.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(table_name1, copy_path))

```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `False`

```
    parser.add_argument("-g", "--generate", type=bool,
                        default=False, dest="generate_if_exists", )
    parser.add_argument("-c...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `File`

```
    if os.path.exists(slt_path1) and os.path.exists(slt_path2) and not generate_if_exists:
        print("File {} and {} already existed exists. Skip ...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `false`

```
            test_slt_file2.write("{} {}\n".format(
                x, "true" if x % 3 == 0 else "false"))

```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `filter`

```
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/filter"
    csv_name = "/test_big_top.csv"
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `for`

```
    if os.path.exists(slt_path1) and os.path.exists(slt_path2) and not generate_if_exists:
        print("File {} and {} already existed exists. Skip ...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `format`

```
    if os.path.exists(slt_path1) and os.path.exists(slt_path2) and not generate_if_exists:
        print("File {} and {} already existed exists. Skip ...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)


## G

### `Generate`

```
    parser = argparse.ArgumentParser(
        description="Generate point query test data")

```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `Generating`

```
    if os.path.exists(slt_path1) and os.path.exists(slt_path2) and not generate_if_exists:
        print("File {} and {} already existed exists. Skip ...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `generate`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 1000000
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `generate_if_exists`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 1000000
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)


## I

### `import`

```
import os
import argparse
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `infinity`

```
    parser.add_argument("-c", "--copy", type=str,
                        default="/var/infinity/test_data", dest="copy_dir", )
    args = parser.pars...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `integer`

```
        test_slt_file1.write(
            "CREATE TABLE {} (c1 integer, c2 boolean) PROPERTIES (bloom_filter_columns = \"c1,c2\");\n".format(
        ...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)


## M

### `makedirs`

```

    os.makedirs(csv_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)


## N

### `not`

```
    os.makedirs(slt_dir, exist_ok=True)
    if os.path.exists(slt_path1) and os.path.exists(slt_path2) and not generate_if_exists:
        print("File...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `nquery`

```
            z = random.randint(row_n + 1, row_n * 3)
            test_slt_file1.write("\nquery I\n")
            test_slt_file1.write(
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)


## O

### `open`

```
        return
    with (open(slt_path1, "w") as test_slt_file1, open(slt_path2, "w") as test_slt_file2):
        test_slt_file1.write("statement ok\n...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)


## P

### `PROPERTIES`

```
        test_slt_file1.write(
            "CREATE TABLE {} (c1 integer, c2 boolean) PROPERTIES (bloom_filter_columns = \"c1,c2\");\n".format(
        ...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `parse_args`

```
                        default="/var/infinity/test_data", dest="copy_dir", )
    args = parser.parse_args()
    generate(args.generate_if_exists, arg...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `parser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(
        description="Generate point query test data")
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `path`

```

    copy_path = copy_dir + csv_name
    slt_path1 = slt_dir + slt_name1
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `point`

```
    csv_name = "/test_big_top.csv"
    table_name1 = "test_big_point_query_bloom_filter_miss"
    table_name2 = "test_big_point_query_bloom_filter_exi...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `print`

```
    if os.path.exists(slt_path1) and os.path.exists(slt_path2) and not generate_if_exists:
        print("File {} and {} already existed exists. Skip ...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)


## Q

### `query`

```
    csv_name = "/test_big_top.csv"
    table_name1 = "test_big_point_query_bloom_filter_miss"
    table_name2 = "test_big_point_query_bloom_filter_exi...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)


## R

### `randint`

```
        for i in range(repeat_n):
            x = random.randint(row_n + 1, row_n * 3)
            y = random.randint(row_n + 1, row_n * 3)
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `random`

```
import argparse
import random

```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `range`

```

        for i in range(repeat_n):
            x = random.randint(row_n + 1, row_n * 3)
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `repeat_n`

```
    row_n = 1000000
    repeat_n = 100
    csv_dir = "./test/data/csv"
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `return`

```
            slt_path1, slt_path2))
        return
    with (open(slt_path1, "w") as test_slt_file1, open(slt_path2, "w") as test_slt_file2):
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `row_n`

```
def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 1000000
    repeat_n = 100
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)


## S

### `SELECT`

```
            test_slt_file1.write(
                "SELECT * FROM {} where c1 = {} or c1 = {} or c1 = {};\n".format(table_name1, x, y, z))
            ...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `Skip`

```
    if os.path.exists(slt_path1) and os.path.exists(slt_path2) and not generate_if_exists:
        print("File {} and {} already existed exists. Skip ...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `slt`

```
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/filter"
    csv_name = "/test_big_top.csv"
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `slt_dir`

```
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/filter"
    csv_name = "/test_big_top.csv"
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `slt_name1`

```
    table_name2 = "test_big_point_query_bloom_filter_exist"
    slt_name1 = "/big_point_query_bloom_filter_miss.slt"
    slt_name2 = "/big_point_query...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `slt_name2`

```
    slt_name1 = "/big_point_query_bloom_filter_miss.slt"
    slt_name2 = "/big_point_query_bloom_filter_exist.slt"

```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `slt_path1`

```
    copy_path = copy_dir + csv_name
    slt_path1 = slt_dir + slt_name1
    slt_path2 = slt_dir + slt_name2
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `slt_path2`

```
    slt_path1 = slt_dir + slt_name1
    slt_path2 = slt_dir + slt_name2

```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `sql`

```
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/filter"
    csv_name = "/test_big_top.csv"
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `statement`

```
    with (open(slt_path1, "w") as test_slt_file1, open(slt_path2, "w") as test_slt_file2):
        test_slt_file1.write("statement ok\n")
        test...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `str`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 1000000
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)


## T

### `TABLE`

```
        test_slt_file1.write("statement ok\n")
        test_slt_file1.write("DROP TABLE IF EXISTS {};\n".format(table_name1))
        test_slt_file1.w...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `True`

```

    os.makedirs(csv_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `table_name1`

```
    csv_name = "/test_big_top.csv"
    table_name1 = "test_big_point_query_bloom_filter_miss"
    table_name2 = "test_big_point_query_bloom_filter_exi...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `table_name2`

```
    table_name1 = "test_big_point_query_bloom_filter_miss"
    table_name2 = "test_big_point_query_bloom_filter_exist"
    slt_name1 = "/big_point_que...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `test`

```
    repeat_n = 100
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/filter"
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `test_big_point_query_bloom_filter_exist`

```
    table_name1 = "test_big_point_query_bloom_filter_miss"
    table_name2 = "test_big_point_query_bloom_filter_exist"
    slt_name1 = "/big_point_que...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `test_big_point_query_bloom_filter_miss`

```
    csv_name = "/test_big_top.csv"
    table_name1 = "test_big_point_query_bloom_filter_miss"
    table_name2 = "test_big_point_query_bloom_filter_exi...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `test_big_top`

```
    slt_dir = "./test/sql/dql/filter"
    csv_name = "/test_big_top.csv"
    table_name1 = "test_big_point_query_bloom_filter_miss"
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `test_data`

```
    parser.add_argument("-c", "--copy", type=str,
                        default="/var/infinity/test_data", dest="copy_dir", )
    args = parser.pars...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `test_slt_file1`

```
        return
    with (open(slt_path1, "w") as test_slt_file1, open(slt_path2, "w") as test_slt_file2):
        test_slt_file1.write("statement ok\n...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `test_slt_file2`

```
        return
    with (open(slt_path1, "w") as test_slt_file1, open(slt_path2, "w") as test_slt_file2):
        test_slt_file1.write("statement ok\n...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `true`

```
            test_slt_file2.write("{} {}\n".format(
                x, "true" if x % 3 == 0 else "false"))

```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `type`

```

    parser.add_argument("-g", "--generate", type=bool,
                        default=False, dest="generate_if_exists", )
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)


## V

### `var`

```
    parser.add_argument("-c", "--copy", type=str,
                        default="/var/infinity/test_data", dest="copy_dir", )
    args = parser.pars...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)


## W

### `WITH`

```
        test_slt_file1.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV );\n".format(table_name1, copy_path))

```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `where`

```
            test_slt_file1.write(
                "SELECT * FROM {} where c1 = {} or c1 = {} or c1 = {};\n".format(table_name1, x, y, z))
            ...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `with`

```
        return
    with (open(slt_path1, "w") as test_slt_file1, open(slt_path2, "w") as test_slt_file2):
        test_slt_file1.write("statement ok\n...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)

### `write`

```
    with (open(slt_path1, "w") as test_slt_file1, open(slt_path2, "w") as test_slt_file2):
        test_slt_file1.write("statement ok\n")
        test...
```

[↑ Back to docs](generate_big_point_query_test_fastroughfilter_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
