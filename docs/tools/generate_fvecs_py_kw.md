# Keywords Index: generate_fvecs.py

**Source:** `tools/generate_fvecs.py`
**Total Keywords:** 89

---


## A

### `ArgumentParser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate fvecs data for test")

```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `add_argument`

```

    parser.add_argument(
        "-g",
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `already`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, fvecs_path
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `and`

```
import numpy as np
import random
import os
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `argparse`

```
import os
import argparse
from generate_util.format_data import format_float1
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `args`

```
    )
    args = parser.parse_args()
    generate(args.generate_if_exists, args.copy_dir)
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `astype`

```
            fvecs_file.write((dim).to_bytes(4, byteorder="little"))
            fvec = np.random.random(dim).astype(np.float32)
            fvec.tofil...
```

[↑ Back to docs](generate_fvecs_py_docs.md)


## B

### `bool`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 1000
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `byteorder`

```
        for _ in range(row_n):
            fvecs_file.write((dim).to_bytes(4, byteorder="little"))
            fvec = np.random.random(dim).astype(np....
```

[↑ Back to docs](generate_fvecs_py_docs.md)


## C

### `COPY`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT fvecs);\n".format(
                table_name, copy_path
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `CREATE`

```
        slt_file.write(
            "CREATE TABLE {} ( c1 embedding(float, {}));\n".format(table_name, dim)
        )
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `copy`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 1000
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `copy_dir`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 1000
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `copy_path`

```
    slt_path = slt_dir + "/test_fvecs.slt"
    copy_path = copy_dir + "/test.fvecs"

```

[↑ Back to docs](generate_fvecs_py_docs.md)


## D

### `DELIMITER`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT fvecs);\n".format(
                table_name, copy_path
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `DROP`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `data`

```
import argparse
from generate_util.format_data import format_float1

```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `def`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 1000
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `default`

```
        type=bool,
        default=False,
        dest="generate_if_exists",
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `description`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate fvecs data for test")

```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `dest`

```
        default=False,
        dest="generate_if_exists",
    )
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `dim`

```
    row_n = 1000
    dim = 128
    fvecs_dir = "./test/data/fvecs"
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `dml`

```
    fvecs_dir = "./test/data/fvecs"
    slt_dir = "./test/sql/dml/import"

```

[↑ Back to docs](generate_fvecs_py_docs.md)


## E

### `EXISTS`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `embedding`

```
        slt_file.write(
            "CREATE TABLE {} ( c1 embedding(float, {}));\n".format(table_name, dim)
        )
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `exist_ok`

```

    os.makedirs(fvecs_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `existed`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, fvecs_path
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `exists`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 1000
```

[↑ Back to docs](generate_fvecs_py_docs.md)


## F

### `FORMAT`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT fvecs);\n".format(
                table_name, copy_path
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `FROM`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT fvecs);\n".format(
                table_name, copy_path
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `False`

```
        type=bool,
        default=False,
        dest="generate_if_exists",
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `File`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, fvecs_path
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `float`

```
import argparse
from generate_util.format_data import format_float1

```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `float32`

```
            fvecs_file.write((dim).to_bytes(4, byteorder="little"))
            fvec = np.random.random(dim).astype(np.float32)
            fvec.tofil...
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `for`

```
import argparse
from generate_util.format_data import format_float1

```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `format`

```
import argparse
from generate_util.format_data import format_float1

```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `format_data`

```
import argparse
from generate_util.format_data import format_float1

```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `format_float1`

```
import argparse
from generate_util.format_data import format_float1

```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `from`

```
import argparse
from generate_util.format_data import format_float1

```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `fvec`

```
    dim = 128
    fvecs_dir = "./test/data/fvecs"
    slt_dir = "./test/sql/dml/import"
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `fvec_str`

```
            fvec.tofile(fvecs_file)
            fvec_str = ",".join([format_float1(x) for x in fvec])
            slt_file.write("[")
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `fvecs`

```
    dim = 128
    fvecs_dir = "./test/data/fvecs"
    slt_dir = "./test/sql/dml/import"
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `fvecs_dir`

```
    dim = 128
    fvecs_dir = "./test/data/fvecs"
    slt_dir = "./test/sql/dml/import"
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `fvecs_file`

```
        return
    with open(fvecs_path, "wb") as fvecs_file, open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `fvecs_path`

```
    table_name = "test_fvecs"
    fvecs_path = fvecs_dir + "/test.fvecs"
    slt_path = slt_dir + "/test_fvecs.slt"
```

[↑ Back to docs](generate_fvecs_py_docs.md)


## G

### `Generate`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate fvecs data for test")

```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `Generating`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, fvecs_path
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `generate`

```
import argparse
from generate_util.format_data import format_float1

```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `generate_if_exists`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 1000
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `generate_util`

```
import argparse
from generate_util.format_data import format_float1

```

[↑ Back to docs](generate_fvecs_py_docs.md)


## I

### `import`

```
import numpy as np
import random
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `infinity`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_fvecs_py_docs.md)


## J

### `join`

```
            fvec.tofile(fvecs_file)
            fvec_str = ",".join([format_float1(x) for x in fvec])
            slt_file.write("[")
```

[↑ Back to docs](generate_fvecs_py_docs.md)


## L

### `little`

```
        for _ in range(row_n):
            fvecs_file.write((dim).to_bytes(4, byteorder="little"))
            fvec = np.random.random(dim).astype(np....
```

[↑ Back to docs](generate_fvecs_py_docs.md)


## M

### `makedirs`

```

    os.makedirs(fvecs_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_fvecs_py_docs.md)


## N

### `not`

```
    os.makedirs(slt_dir, exist_ok=True)
    if os.path.exists(fvecs_path) and os.path.exists(slt_path) and not generate_if_exists:
        print(
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `numpy`

```
import numpy as np
import random
```

[↑ Back to docs](generate_fvecs_py_docs.md)


## O

### `open`

```
        return
    with open(fvecs_path, "wb") as fvecs_file, open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_fvecs_py_docs.md)


## P

### `parse_args`

```
    )
    args = parser.parse_args()
    generate(args.generate_if_exists, args.copy_dir)
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `parser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate fvecs data for test")

```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `path`

```
    table_name = "test_fvecs"
    fvecs_path = fvecs_dir + "/test.fvecs"
    slt_path = slt_dir + "/test_fvecs.slt"
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `print`

```
    if os.path.exists(fvecs_path) and os.path.exists(slt_path) and not generate_if_exists:
        print(
            "File {} and {} already existed ...
```

[↑ Back to docs](generate_fvecs_py_docs.md)


## Q

### `query`

```
        slt_file.write("\n")
        slt_file.write("query I\n")
        slt_file.write(
```

[↑ Back to docs](generate_fvecs_py_docs.md)


## R

### `random`

```
import numpy as np
import random
import os
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `range`

```
        slt_file.write("----\n")
        for _ in range(row_n):
            fvecs_file.write((dim).to_bytes(4, byteorder="little"))
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `return`

```
        )
        return
    with open(fvecs_path, "wb") as fvecs_file, open(slt_path, "w") as slt_file:
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `row_n`

```
def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 1000
    dim = 128
```

[↑ Back to docs](generate_fvecs_py_docs.md)


## S

### `SELECT`

```
        slt_file.write("query I\n")
        slt_file.write("SELECT c1 FROM {};\n".format(table_name))
        slt_file.write("----\n")
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `Skip`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, fvecs_path
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `slt`

```
    fvecs_dir = "./test/data/fvecs"
    slt_dir = "./test/sql/dml/import"

```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `slt_dir`

```
    fvecs_dir = "./test/data/fvecs"
    slt_dir = "./test/sql/dml/import"

```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `slt_file`

```
        return
    with open(fvecs_path, "wb") as fvecs_file, open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `slt_path`

```
    fvecs_path = fvecs_dir + "/test.fvecs"
    slt_path = slt_dir + "/test_fvecs.slt"
    copy_path = copy_dir + "/test.fvecs"
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `sql`

```
    fvecs_dir = "./test/data/fvecs"
    slt_dir = "./test/sql/dml/import"

```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `statement`

```
    with open(fvecs_path, "wb") as fvecs_file, open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
        slt_file.write("DROP ...
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `str`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 1000
```

[↑ Back to docs](generate_fvecs_py_docs.md)


## T

### `TABLE`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `True`

```

    os.makedirs(fvecs_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `table_name`

```

    table_name = "test_fvecs"
    fvecs_path = fvecs_dir + "/test.fvecs"
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `test`

```
    dim = 128
    fvecs_dir = "./test/data/fvecs"
    slt_dir = "./test/sql/dml/import"
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `test_data`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `test_fvecs`

```

    table_name = "test_fvecs"
    fvecs_path = fvecs_dir + "/test.fvecs"
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `to_bytes`

```
        for _ in range(row_n):
            fvecs_file.write((dim).to_bytes(4, byteorder="little"))
            fvec = np.random.random(dim).astype(np....
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `tofile`

```
            fvec = np.random.random(dim).astype(np.float32)
            fvec.tofile(fvecs_file)
            fvec_str = ",".join([format_float1(x) for ...
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `type`

```
            fvecs_file.write((dim).to_bytes(4, byteorder="little"))
            fvec = np.random.random(dim).astype(np.float32)
            fvec.tofil...
```

[↑ Back to docs](generate_fvecs_py_docs.md)


## V

### `var`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_fvecs_py_docs.md)


## W

### `WITH`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT fvecs);\n".format(
                table_name, copy_path
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `with`

```
        return
    with open(fvecs_path, "wb") as fvecs_file, open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_fvecs_py_docs.md)

### `write`

```
    with open(fvecs_path, "wb") as fvecs_file, open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
        slt_file.write("DROP ...
```

[↑ Back to docs](generate_fvecs_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
