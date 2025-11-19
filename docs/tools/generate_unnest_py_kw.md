# Keywords Index: generate_unnest.py

**Source:** `tools/generate_unnest.py`
**Total Keywords:** 138

---


## A

### `ARRAY`

```
        slt_file.write(
            f"CREATE TABLE {table_name} (id INTEGER, c1 INTEGER, c2 ARRAY(VARCHAR));\n"
        )
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `ArgumentParser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument(
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `add_argument`

```
    parser = argparse.ArgumentParser()
    parser.add_argument(
        "-g", "--generate", type=bool, default=False, dest="generate_if_exists"
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `already`

```
    if os.path.exists(slt_path) and not generate_if_exists:
        print("File {} already existed exists. Skip Generating.".format(slt_path))
       ...
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `and`

```
import csv
import random
from collections import defaultdict
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `append`

```
            if sample not in c2:
                c2.append(sample)
        data.append((c1, c2))
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `argparse`

```
import argparse
import os
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `args`

```
    )
    args = parser.parse_args()
    generate(args.generate_if_exists, args.copy_dir)
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `array_length_max`

```
    ]
    array_length_max = 5
    assert array_length_max < len(varchar_samples)
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `assert`

```
    array_length_max = 5
    assert array_length_max < len(varchar_samples)
    c1_max = 100
```

[↑ Back to docs](generate_unnest_py_docs.md)


## B

### `Beijing`

```
    varchar_samples = [
        "Beijing",
        "Shanghai",
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `batch_data`

```
            slt_file.write(f"INSERT INTO {table_name} VALUES\n")
            batch_data = data[i : i + batch_size]
            for i, (c1, c2) in enum...
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `batch_size`

```
    row_n = 10000
    batch_size = 100
    data = []
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `bool`

```

def generate(generate_if_exists: bool, copy_dir: str):
    data_dir = "./test/data/csv"
```

[↑ Back to docs](generate_unnest_py_docs.md)


## C

### `CREATE`

```
        slt_file.write(
            f"CREATE TABLE {table_name} (id INTEGER, c1 INTEGER, c2 ARRAY(VARCHAR));\n"
        )
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `Changchun`

```
        "Shenyang",
        "Changchun",
        "Harbin",
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `Changsha`

```
        "Xian",
        "Changsha",
        "Zhengzhou",
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `Chengdu`

```
        "Hangzhou",
        "Chengdu",
        "Nanjing",
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `Chongqing`

```
        "Tianjin",
        "Chongqing",
        "Xian",
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `c1_list`

```
        select_res = []
        for c2, c1_list in varchar_to_int.items():
            select_res.append(f"{c2} {sum(c1_list)}\n")
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `c1_max`

```
    assert array_length_max < len(varchar_samples)
    c1_max = 100
    row_n = 10000
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `c2_item`

```
        data.append((c1, c2))
        for c2_item in c2:
            varchar_to_int[c2_item].append(c1)
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `c2_len`

```
        c2 = []
        c2_len = random.randint(0, array_length_max)
        while len(c2) < c2_len:
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `c2_str`

```
            for i, (c1, c2) in enumerate(batch_data):
                c2_str = "{" + ",".join(list(map(lambda x: f"'{x}'", c2))) + "}"
               ...
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `choice`

```
        while len(c2) < c2_len:
            sample = random.choice(varchar_samples)
            if sample not in c2:
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `collections`

```
import random
from collections import defaultdict

```

[↑ Back to docs](generate_unnest_py_docs.md)

### `copy`

```

def generate(generate_if_exists: bool, copy_dir: str):
    data_dir = "./test/data/csv"
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `copy_dir`

```

def generate(generate_if_exists: bool, copy_dir: str):
    data_dir = "./test/data/csv"
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `copy_path`

```
    slt_path = slt_dir + "/test_big_unnest.slt"
    copy_path = copy_dir + "/test_big_unnest.csv"

```

[↑ Back to docs](generate_unnest_py_docs.md)

### `csv`

```
import os
import csv
import random
```

[↑ Back to docs](generate_unnest_py_docs.md)


## D

### `DROP`

```
        slt_file.write("statement ok\n")
        slt_file.write(f"DROP TABLE IF EXISTS {table_name};\n")
        slt_file.write("\n")
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `Dalian`

```
        "Zhengzhou",
        "Dalian",
        "Qingdao",
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `data`

```
def generate(generate_if_exists: bool, copy_dir: str):
    data_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/unnest"
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `data_dir`

```
def generate(generate_if_exists: bool, copy_dir: str):
    data_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/unnest"
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `def`

```
import random
from collections import defaultdict

```

[↑ Back to docs](generate_unnest_py_docs.md)

### `default`

```
import random
from collections import defaultdict

```

[↑ Back to docs](generate_unnest_py_docs.md)

### `defaultdict`

```
import random
from collections import defaultdict

```

[↑ Back to docs](generate_unnest_py_docs.md)

### `dest`

```
    parser.add_argument(
        "-g", "--generate", type=bool, default=False, dest="generate_if_exists"
    )
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `dql`

```
    data_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/unnest"

```

[↑ Back to docs](generate_unnest_py_docs.md)


## E

### `EXISTS`

```
        slt_file.write("statement ok\n")
        slt_file.write(f"DROP TABLE IF EXISTS {table_name};\n")
        slt_file.write("\n")
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `else`

```
                    slt_file.write(",")
                else:
                    slt_file.write(";")
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `enumerate`

```
            batch_data = data[i : i + batch_size]
            for i, (c1, c2) in enumerate(batch_data):
                c2_str = "{" + ",".join(list(m...
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `exist_ok`

```

    os.makedirs(data_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `existed`

```
    if os.path.exists(slt_path) and not generate_if_exists:
        print("File {} already existed exists. Skip Generating.".format(slt_path))
       ...
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `exists`

```

def generate(generate_if_exists: bool, copy_dir: str):
    data_dir = "./test/data/csv"
```

[↑ Back to docs](generate_unnest_py_docs.md)


## F

### `FROM`

```
        slt_file.write("query IIT rowsort\n")
        slt_file.write(f"SELECT id, c1, UNNEST(c2) FROM {table_name};\n")
        slt_file.write("----\n...
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `False`

```
    parser.add_argument(
        "-g", "--generate", type=bool, default=False, dest="generate_if_exists"
    )
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `File`

```
    if os.path.exists(slt_path) and not generate_if_exists:
        print("File {} already existed exists. Skip Generating.".format(slt_path))
       ...
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `Fuzhou`

```
        "Hefei",
        "Fuzhou",
        "Xiamen",
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `for`

```
    if os.path.exists(slt_path) and not generate_if_exists:
        print("File {} already existed exists. Skip Generating.".format(slt_path))
       ...
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `format`

```
    if os.path.exists(slt_path) and not generate_if_exists:
        print("File {} already existed exists. Skip Generating.".format(slt_path))
       ...
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `from`

```
import random
from collections import defaultdict

```

[↑ Back to docs](generate_unnest_py_docs.md)


## G

### `GROUP`

```
        slt_file.write(
            f"SELECT UNNEST(c2) as uc2, SUM(c1) FROM {table_name} GROUP BY uc2;\n"
        )
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `Generating`

```
    if os.path.exists(slt_path) and not generate_if_exists:
        print("File {} already existed exists. Skip Generating.".format(slt_path))
       ...
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `Guangzhou`

```
        "Shanghai",
        "Guangzhou",
        "Shenzhen",
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `Guiyang`

```
        "Nanchang",
        "Guiyang",
        "Haikou",
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `generate`

```

def generate(generate_if_exists: bool, copy_dir: str):
    data_dir = "./test/data/csv"
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `generate_if_exists`

```

def generate(generate_if_exists: bool, copy_dir: str):
    data_dir = "./test/data/csv"
```

[↑ Back to docs](generate_unnest_py_docs.md)


## H

### `Haikou`

```
        "Guiyang",
        "Haikou",
    ]
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `Hangzhou`

```
        "Shenzhen",
        "Hangzhou",
        "Chengdu",
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `Harbin`

```
        "Changchun",
        "Harbin",
        "Nanning",
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `Hefei`

```
        "Lhasa",
        "Hefei",
        "Fuzhou",
```

[↑ Back to docs](generate_unnest_py_docs.md)


## I

### `IIT`

```

        slt_file.write("query IIT rowsort\n")
        slt_file.write(f"SELECT id, c1, UNNEST(c2) FROM {table_name};\n")
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `INSERT`

```
            slt_file.write("statement ok\n")
            slt_file.write(f"INSERT INTO {table_name} VALUES\n")
            batch_data = data[i : i + ba...
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `INTEGER`

```
        slt_file.write(
            f"CREATE TABLE {table_name} (id INTEGER, c1 INTEGER, c2 ARRAY(VARCHAR));\n"
        )
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `INTO`

```
            slt_file.write("statement ok\n")
            slt_file.write(f"INSERT INTO {table_name} VALUES\n")
            batch_data = data[i : i + ba...
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `import`

```
import argparse
import os
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `infinity`

```
    parser.add_argument(
        "-c", "--copy", type=str, default="/var/infinity/test_data", dest="copy_dir"
    )
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `items`

```
        select_res = []
        for c2, c1_list in varchar_to_int.items():
            select_res.append(f"{c2} {sum(c1_list)}\n")
```

[↑ Back to docs](generate_unnest_py_docs.md)


## J

### `join`

```
            for i, (c1, c2) in enumerate(batch_data):
                c2_str = "{" + ",".join(list(map(lambda x: f"'{x}'", c2))) + "}"
               ...
```

[↑ Back to docs](generate_unnest_py_docs.md)


## K

### `Kunming`

```
        "Nanning",
        "Kunming",
        "Lhasa",
```

[↑ Back to docs](generate_unnest_py_docs.md)


## L

### `Lhasa`

```
        "Kunming",
        "Lhasa",
        "Hefei",
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `lambda`

```
            for i, (c1, c2) in enumerate(batch_data):
                c2_str = "{" + ",".join(list(map(lambda x: f"'{x}'", c2))) + "}"
               ...
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `len`

```
    ]
    array_length_max = 5
    assert array_length_max < len(varchar_samples)
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `list`

```

    varchar_to_int = defaultdict(list)
    for i in range(row_n):
```

[↑ Back to docs](generate_unnest_py_docs.md)


## M

### `makedirs`

```

    os.makedirs(data_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `map`

```
            for i, (c1, c2) in enumerate(batch_data):
                c2_str = "{" + ",".join(list(map(lambda x: f"'{x}'", c2))) + "}"
               ...
```

[↑ Back to docs](generate_unnest_py_docs.md)


## N

### `Nanchang`

```
        "Xiamen",
        "Nanchang",
        "Guiyang",
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `Nanjing`

```
        "Chengdu",
        "Nanjing",
        "Wuhan",
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `Nanning`

```
        "Harbin",
        "Nanning",
        "Kunming",
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `not`

```
    os.makedirs(slt_dir, exist_ok=True)
    if os.path.exists(slt_path) and not generate_if_exists:
        print("File {} already existed exists. Ski...
```

[↑ Back to docs](generate_unnest_py_docs.md)


## O

### `off`

```

        off = 0
        for i in range(0, row_n, batch_size):
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `open`

```

    with open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_unnest_py_docs.md)


## P

### `parse_args`

```
    )
    args = parser.parse_args()
    generate(args.generate_if_exists, args.copy_dir)
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `parser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument(
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `path`

```
    table_name = "test_big_unnest"
    slt_path = slt_dir + "/test_big_unnest.slt"
    copy_path = copy_dir + "/test_big_unnest.csv"
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `print`

```
    if os.path.exists(slt_path) and not generate_if_exists:
        print("File {} already existed exists. Skip Generating.".format(slt_path))
       ...
```

[↑ Back to docs](generate_unnest_py_docs.md)


## Q

### `Qingdao`

```
        "Dalian",
        "Qingdao",
        "Shenyang",
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `query`

```

        slt_file.write("query IIT rowsort\n")
        slt_file.write(f"SELECT id, c1, UNNEST(c2) FROM {table_name};\n")
```

[↑ Back to docs](generate_unnest_py_docs.md)


## R

### `randint`

```
    for i in range(row_n):
        c1 = random.randint(0, c1_max - 1)
        c2 = []
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `random`

```
import csv
import random
from collections import defaultdict
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `range`

```
    varchar_to_int = defaultdict(list)
    for i in range(row_n):
        c1 = random.randint(0, c1_max - 1)
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `res`

```
        slt_file.write("----\n")
        select_res = []
        for id, (c1, c2) in enumerate(data):
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `return`

```
        print("File {} already existed exists. Skip Generating.".format(slt_path))
        return

```

[↑ Back to docs](generate_unnest_py_docs.md)

### `row_n`

```
    c1_max = 100
    row_n = 10000
    batch_size = 100
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `rowsort`

```

        slt_file.write("query IIT rowsort\n")
        slt_file.write(f"SELECT id, c1, UNNEST(c2) FROM {table_name};\n")
```

[↑ Back to docs](generate_unnest_py_docs.md)


## S

### `SELECT`

```
        slt_file.write("query IIT rowsort\n")
        slt_file.write(f"SELECT id, c1, UNNEST(c2) FROM {table_name};\n")
        slt_file.write("----\n...
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `SUM`

```
        slt_file.write(
            f"SELECT UNNEST(c2) as uc2, SUM(c1) FROM {table_name} GROUP BY uc2;\n"
        )
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `Shanghai`

```
        "Beijing",
        "Shanghai",
        "Guangzhou",
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `Shenyang`

```
        "Qingdao",
        "Shenyang",
        "Changchun",
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `Shenzhen`

```
        "Guangzhou",
        "Shenzhen",
        "Hangzhou",
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `Skip`

```
    if os.path.exists(slt_path) and not generate_if_exists:
        print("File {} already existed exists. Skip Generating.".format(slt_path))
       ...
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `Suzhou`

```
        "Wuhan",
        "Suzhou",
        "Tianjin",
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `sample`

```

    varchar_samples = [
        "Beijing",
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `select_res`

```
        slt_file.write("----\n")
        select_res = []
        for id, (c1, c2) in enumerate(data):
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `slt`

```
    data_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/unnest"

```

[↑ Back to docs](generate_unnest_py_docs.md)

### `slt_dir`

```
    data_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/unnest"

```

[↑ Back to docs](generate_unnest_py_docs.md)

### `slt_file`

```

    with open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `slt_path`

```
    table_name = "test_big_unnest"
    slt_path = slt_dir + "/test_big_unnest.slt"
    copy_path = copy_dir + "/test_big_unnest.csv"
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `sort`

```

        slt_file.write("query IIT rowsort\n")
        slt_file.write(f"SELECT id, c1, UNNEST(c2) FROM {table_name};\n")
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `sql`

```
    data_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/unnest"

```

[↑ Back to docs](generate_unnest_py_docs.md)

### `statement`

```
    with open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
        slt_file.write(f"DROP TABLE IF EXISTS {table_name};\n")
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `str`

```

def generate(generate_if_exists: bool, copy_dir: str):
    data_dir = "./test/data/csv"
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `sum`

```
        for c2, c1_list in varchar_to_int.items():
            select_res.append(f"{c2} {sum(c1_list)}\n")
        select_res.sort()
```

[↑ Back to docs](generate_unnest_py_docs.md)


## T

### `TABLE`

```
        slt_file.write("statement ok\n")
        slt_file.write(f"DROP TABLE IF EXISTS {table_name};\n")
        slt_file.write("\n")
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `Tianjin`

```
        "Suzhou",
        "Tianjin",
        "Chongqing",
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `True`

```

    os.makedirs(data_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `table_name`

```

    table_name = "test_big_unnest"
    slt_path = slt_dir + "/test_big_unnest.slt"
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `test`

```
def generate(generate_if_exists: bool, copy_dir: str):
    data_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/unnest"
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `test_big_unnest`

```

    table_name = "test_big_unnest"
    slt_path = slt_dir + "/test_big_unnest.slt"
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `test_data`

```
    parser.add_argument(
        "-c", "--copy", type=str, default="/var/infinity/test_data", dest="copy_dir"
    )
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `type`

```
    parser.add_argument(
        "-g", "--generate", type=bool, default=False, dest="generate_if_exists"
    )
```

[↑ Back to docs](generate_unnest_py_docs.md)


## U

### `UNNEST`

```
        slt_file.write("query IIT rowsort\n")
        slt_file.write(f"SELECT id, c1, UNNEST(c2) FROM {table_name};\n")
        slt_file.write("----\n...
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `uc2`

```
        slt_file.write("query IIT rowsort\n")
        slt_file.write(f"SELECT id, c1, UNNEST(c2) as uc2 FROM {table_name} WHERE uc2 = 'Shanghai';\n")
...
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `unnest`

```
    data_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/unnest"

```

[↑ Back to docs](generate_unnest_py_docs.md)


## V

### `VALUES`

```
            slt_file.write("statement ok\n")
            slt_file.write(f"INSERT INTO {table_name} VALUES\n")
            batch_data = data[i : i + ba...
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `VARCHAR`

```
        slt_file.write(
            f"CREATE TABLE {table_name} (id INTEGER, c1 INTEGER, c2 ARRAY(VARCHAR));\n"
        )
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `var`

```

    varchar_samples = [
        "Beijing",
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `varchar_samples`

```

    varchar_samples = [
        "Beijing",
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `varchar_to_int`

```

    varchar_to_int = defaultdict(list)
    for i in range(row_n):
```

[↑ Back to docs](generate_unnest_py_docs.md)


## W

### `WHERE`

```
        slt_file.write("query IIT rowsort\n")
        slt_file.write(f"SELECT id, c1, UNNEST(c2) as uc2 FROM {table_name} WHERE uc2 = 'Shanghai';\n")
...
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `Wuhan`

```
        "Nanjing",
        "Wuhan",
        "Suzhou",
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `while`

```
        c2_len = random.randint(0, array_length_max)
        while len(c2) < c2_len:
            sample = random.choice(varchar_samples)
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `with`

```

    with open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `write`

```
    with open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
        slt_file.write(f"DROP TABLE IF EXISTS {table_name};\n")
```

[↑ Back to docs](generate_unnest_py_docs.md)


## X

### `Xiamen`

```
        "Fuzhou",
        "Xiamen",
        "Nanchang",
```

[↑ Back to docs](generate_unnest_py_docs.md)

### `Xian`

```
        "Chongqing",
        "Xian",
        "Changsha",
```

[↑ Back to docs](generate_unnest_py_docs.md)


## Z

### `Zhengzhou`

```
        "Changsha",
        "Zhengzhou",
        "Dalian",
```

[↑ Back to docs](generate_unnest_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
