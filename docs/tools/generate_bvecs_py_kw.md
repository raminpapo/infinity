# Keywords Index: generate_bvecs.py

**Source:** `tools/generate_bvecs.py`
**Total Keywords:** 92

---


## A

### `ArgumentParser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate bvecs data for test")

```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `add_argument`

```

    parser.add_argument(
        "-g",
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `already`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, bvecs_path
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `and`

```
import numpy as np
import random
import os
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `argparse`

```
import os
import argparse
from generate_util.format_data import format_float1
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `args`

```
    )
    args = parser.parse_args()
    generate(args.generate_if_exists, args.copy_dir)
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `astype`

```
            random_array = 20 * np.random.random(dim) # 0~20
            ivec = random_array.astype(np.uint8) # 0~20
            ivec.tofile(bvecs_fil...
```

[↑ Back to docs](generate_bvecs_py_docs.md)


## B

### `bool`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 1000
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `bvec`

```
    dim = 128
    bvecs_dir = "./test/data/bvecs"
    slt_dir = "./test/sql/dml/import"
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `bvec_str`

```
            bvec = ivec.astype(np.uint8)
            bvec_str = ",".join([format_float1(x) for x in bvec])
            slt_file.write("[")
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `bvecs`

```
    dim = 128
    bvecs_dir = "./test/data/bvecs"
    slt_dir = "./test/sql/dml/import"
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `bvecs_dir`

```
    dim = 128
    bvecs_dir = "./test/data/bvecs"
    slt_dir = "./test/sql/dml/import"
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `bvecs_file`

```
        return
    with open(bvecs_path, "wb") as bvecs_file, open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `bvecs_path`

```
    table_name = "test_bvecs"
    bvecs_path = bvecs_dir + "/test.bvecs"
    slt_path = slt_dir + "/test_bvecs.slt"
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `byteorder`

```
        for _ in range(row_n):
            bvecs_file.write((dim).to_bytes(4, byteorder="little"))
            random_array = 20 * np.random.random(di...
```

[↑ Back to docs](generate_bvecs_py_docs.md)


## C

### `COPY`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT bvecs);\n".format(
                table_name, copy_path
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `CREATE`

```
        slt_file.write(
            "CREATE TABLE {} ( c1 embedding(unsigned tinyint, {}));\n".format(table_name, dim)
        )
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `copy`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 1000
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `copy_dir`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 1000
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `copy_path`

```
    slt_path = slt_dir + "/test_bvecs.slt"
    copy_path = copy_dir + "/test.bvecs"

```

[↑ Back to docs](generate_bvecs_py_docs.md)


## D

### `DELIMITER`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT bvecs);\n".format(
                table_name, copy_path
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `DROP`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `data`

```
import argparse
from generate_util.format_data import format_float1

```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `def`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 1000
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `default`

```
        type=bool,
        default=False,
        dest="generate_if_exists",
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `description`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate bvecs data for test")

```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `dest`

```
        default=False,
        dest="generate_if_exists",
    )
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `dim`

```
    row_n = 1000
    dim = 128
    bvecs_dir = "./test/data/bvecs"
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `dml`

```
    bvecs_dir = "./test/data/bvecs"
    slt_dir = "./test/sql/dml/import"

```

[↑ Back to docs](generate_bvecs_py_docs.md)


## E

### `EXISTS`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `embedding`

```
        slt_file.write(
            "CREATE TABLE {} ( c1 embedding(unsigned tinyint, {}));\n".format(table_name, dim)
        )
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `exist_ok`

```

    os.makedirs(bvecs_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `existed`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, bvecs_path
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `exists`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 1000
```

[↑ Back to docs](generate_bvecs_py_docs.md)


## F

### `FORMAT`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT bvecs);\n".format(
                table_name, copy_path
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `FROM`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT bvecs);\n".format(
                table_name, copy_path
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `False`

```
        type=bool,
        default=False,
        dest="generate_if_exists",
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `File`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, bvecs_path
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `for`

```
import argparse
from generate_util.format_data import format_float1

```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `format`

```
import argparse
from generate_util.format_data import format_float1

```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `format_data`

```
import argparse
from generate_util.format_data import format_float1

```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `format_float1`

```
import argparse
from generate_util.format_data import format_float1

```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `from`

```
import argparse
from generate_util.format_data import format_float1

```

[↑ Back to docs](generate_bvecs_py_docs.md)


## G

### `Generate`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate bvecs data for test")

```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `Generating`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, bvecs_path
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `generate`

```
import argparse
from generate_util.format_data import format_float1

```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `generate_if_exists`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 1000
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `generate_util`

```
import argparse
from generate_util.format_data import format_float1

```

[↑ Back to docs](generate_bvecs_py_docs.md)


## I

### `import`

```
import numpy as np
import random
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `infinity`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `ivec`

```
            random_array = 20 * np.random.random(dim) # 0~20
            ivec = random_array.astype(np.uint8) # 0~20
            ivec.tofile(bvecs_fil...
```

[↑ Back to docs](generate_bvecs_py_docs.md)


## J

### `join`

```
            bvec = ivec.astype(np.uint8)
            bvec_str = ",".join([format_float1(x) for x in bvec])
            slt_file.write("[")
```

[↑ Back to docs](generate_bvecs_py_docs.md)


## L

### `little`

```
        for _ in range(row_n):
            bvecs_file.write((dim).to_bytes(4, byteorder="little"))
            random_array = 20 * np.random.random(di...
```

[↑ Back to docs](generate_bvecs_py_docs.md)


## M

### `makedirs`

```

    os.makedirs(bvecs_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_bvecs_py_docs.md)


## N

### `not`

```
    os.makedirs(slt_dir, exist_ok=True)
    if os.path.exists(bvecs_path) and os.path.exists(slt_path) and not generate_if_exists:
        print(
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `numpy`

```
import numpy as np
import random
```

[↑ Back to docs](generate_bvecs_py_docs.md)


## O

### `open`

```
        return
    with open(bvecs_path, "wb") as bvecs_file, open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_bvecs_py_docs.md)


## P

### `parse_args`

```
    )
    args = parser.parse_args()
    generate(args.generate_if_exists, args.copy_dir)
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `parser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate bvecs data for test")

```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `path`

```
    table_name = "test_bvecs"
    bvecs_path = bvecs_dir + "/test.bvecs"
    slt_path = slt_dir + "/test_bvecs.slt"
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `print`

```
    if os.path.exists(bvecs_path) and os.path.exists(slt_path) and not generate_if_exists:
        print(
            "File {} and {} already existed ...
```

[↑ Back to docs](generate_bvecs_py_docs.md)


## Q

### `query`

```
        slt_file.write("\n")
        slt_file.write("query I\n")
        slt_file.write(
```

[↑ Back to docs](generate_bvecs_py_docs.md)


## R

### `random`

```
import numpy as np
import random
import os
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `random_array`

```
            bvecs_file.write((dim).to_bytes(4, byteorder="little"))
            random_array = 20 * np.random.random(dim) # 0~20
            ivec = ra...
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `range`

```
        slt_file.write("----\n")
        for _ in range(row_n):
            bvecs_file.write((dim).to_bytes(4, byteorder="little"))
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `return`

```
        )
        return
    with open(bvecs_path, "wb") as bvecs_file, open(slt_path, "w") as slt_file:
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `row_n`

```
def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 1000
    dim = 128
```

[↑ Back to docs](generate_bvecs_py_docs.md)


## S

### `SELECT`

```
        slt_file.write("query I\n")
        slt_file.write("SELECT c1 FROM {};\n".format(table_name))
        slt_file.write("----\n")
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `Skip`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, bvecs_path
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `slt`

```
    bvecs_dir = "./test/data/bvecs"
    slt_dir = "./test/sql/dml/import"

```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `slt_dir`

```
    bvecs_dir = "./test/data/bvecs"
    slt_dir = "./test/sql/dml/import"

```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `slt_file`

```
        return
    with open(bvecs_path, "wb") as bvecs_file, open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `slt_path`

```
    bvecs_path = bvecs_dir + "/test.bvecs"
    slt_path = slt_dir + "/test_bvecs.slt"
    copy_path = copy_dir + "/test.bvecs"
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `sql`

```
    bvecs_dir = "./test/data/bvecs"
    slt_dir = "./test/sql/dml/import"

```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `statement`

```
    with open(bvecs_path, "wb") as bvecs_file, open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
        slt_file.write("DROP ...
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `str`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 1000
```

[↑ Back to docs](generate_bvecs_py_docs.md)


## T

### `TABLE`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `True`

```

    os.makedirs(bvecs_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `table_name`

```

    table_name = "test_bvecs"
    bvecs_path = bvecs_dir + "/test.bvecs"
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `test`

```
    dim = 128
    bvecs_dir = "./test/data/bvecs"
    slt_dir = "./test/sql/dml/import"
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `test_bvecs`

```

    table_name = "test_bvecs"
    bvecs_path = bvecs_dir + "/test.bvecs"
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `test_data`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `tinyint`

```
        slt_file.write(
            "CREATE TABLE {} ( c1 embedding(unsigned tinyint, {}));\n".format(table_name, dim)
        )
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `to_bytes`

```
        for _ in range(row_n):
            bvecs_file.write((dim).to_bytes(4, byteorder="little"))
            random_array = 20 * np.random.random(di...
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `tofile`

```
            ivec = random_array.astype(np.uint8) # 0~20
            ivec.tofile(bvecs_file)
            bvec = ivec.astype(np.uint8)
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `type`

```
            random_array = 20 * np.random.random(dim) # 0~20
            ivec = random_array.astype(np.uint8) # 0~20
            ivec.tofile(bvecs_fil...
```

[↑ Back to docs](generate_bvecs_py_docs.md)


## U

### `uint8`

```
            random_array = 20 * np.random.random(dim) # 0~20
            ivec = random_array.astype(np.uint8) # 0~20
            ivec.tofile(bvecs_fil...
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `unsigned`

```
        slt_file.write(
            "CREATE TABLE {} ( c1 embedding(unsigned tinyint, {}));\n".format(table_name, dim)
        )
```

[↑ Back to docs](generate_bvecs_py_docs.md)


## V

### `var`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_bvecs_py_docs.md)


## W

### `WITH`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT bvecs);\n".format(
                table_name, copy_path
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `with`

```
        return
    with open(bvecs_path, "wb") as bvecs_file, open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_bvecs_py_docs.md)

### `write`

```
    with open(bvecs_path, "wb") as bvecs_file, open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
        slt_file.write("DROP ...
```

[↑ Back to docs](generate_bvecs_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
