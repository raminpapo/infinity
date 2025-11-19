# Keywords Index: generate_csr.py

**Source:** `tools/generate_csr.py`
**Total Keywords:** 91

---


## A

### `ArgumentParser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate fvecs data for test")
    parser.add_argument(
```

[↑ Back to docs](generate_csr_py_docs.md)

### `add_argument`

```
    parser = argparse.ArgumentParser(description="Generate fvecs data for test")
    parser.add_argument(
        "-g",
```

[↑ Back to docs](generate_csr_py_docs.md)

### `already`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, csr_path
```

[↑ Back to docs](generate_csr_py_docs.md)

### `and`

```
    os.makedirs(slt_dir, exist_ok=True)
    if os.path.exists(csr_path) and os.path.exists(slt_path) and not generate_if_exists:
        print(
```

[↑ Back to docs](generate_csr_py_docs.md)

### `argparse`

```

import argparse
import argparse
```

[↑ Back to docs](generate_csr_py_docs.md)

### `args`

```
    )
    args = parser.parse_args()
    generate(args.generate_if_exists, args.copy_dir)
```

[↑ Back to docs](generate_csr_py_docs.md)


## B

### `bool`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 10000
```

[↑ Back to docs](generate_csr_py_docs.md)


## C

### `COPY`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT csr);\n".format(
                table_name, copy_path
```

[↑ Back to docs](generate_csr_py_docs.md)

### `CREATE`

```
        slt_file.write(
            "CREATE TABLE {} ( c1 SPARSE(FLOAT, {}));\n".format(table_name, max_dim)
        )
```

[↑ Back to docs](generate_csr_py_docs.md)

### `copy`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 10000
```

[↑ Back to docs](generate_csr_py_docs.md)

### `copy_dir`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 10000
```

[↑ Back to docs](generate_csr_py_docs.md)

### `copy_path`

```
    slt_path = slt_dir + "/test_csr.slt"
    copy_path = copy_dir + "/test.csr"

```

[↑ Back to docs](generate_csr_py_docs.md)

### `csr`

```
# generate 'test/sql/dml/import/test_csr.slt' & 'test/data/csr/test.csr'

```

[↑ Back to docs](generate_csr_py_docs.md)

### `csr_file`

```

    with open(csr_path, "wb") as csr_file:
        csr_file.write(row_n.to_bytes(8, "little"))
```

[↑ Back to docs](generate_csr_py_docs.md)

### `csr_path`

```
    table_name = "test_csr"
    csr_path = fvecs_dir + "/test.csr"
    slt_path = slt_dir + "/test_csr.slt"
```

[↑ Back to docs](generate_csr_py_docs.md)


## D

### `DELIMITER`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT csr);\n".format(
                table_name, copy_path
```

[↑ Back to docs](generate_csr_py_docs.md)

### `DROP`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_csr_py_docs.md)

### `data`

```
# generate 'test/sql/dml/import/test_csr.slt' & 'test/data/csr/test.csr'

```

[↑ Back to docs](generate_csr_py_docs.md)

### `def`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 10000
```

[↑ Back to docs](generate_csr_py_docs.md)

### `default`

```
        type=bool,
        default=False,
        dest="generate_if_exists",
```

[↑ Back to docs](generate_csr_py_docs.md)

### `description`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate fvecs data for test")
    parser.add_argument(
```

[↑ Back to docs](generate_csr_py_docs.md)

### `dest`

```
        default=False,
        dest="generate_if_exists",
    )
```

[↑ Back to docs](generate_csr_py_docs.md)

### `dml`

```
# generate 'test/sql/dml/import/test_csr.slt' & 'test/data/csr/test.csr'

```

[↑ Back to docs](generate_csr_py_docs.md)


## E

### `EXISTS`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_csr_py_docs.md)

### `end`

```
        for row_id in range(row_n):
            start, end = indptr[row_id], indptr[row_id + 1]
            slt_file.write("[")
```

[↑ Back to docs](generate_csr_py_docs.md)

### `exist_ok`

```

    os.makedirs(fvecs_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_csr_py_docs.md)

### `existed`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, csr_path
```

[↑ Back to docs](generate_csr_py_docs.md)

### `exists`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 10000
```

[↑ Back to docs](generate_csr_py_docs.md)


## F

### `FLOAT`

```
        slt_file.write(
            "CREATE TABLE {} ( c1 SPARSE(FLOAT, {}));\n".format(table_name, max_dim)
        )
```

[↑ Back to docs](generate_csr_py_docs.md)

### `FORMAT`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT csr);\n".format(
                table_name, copy_path
```

[↑ Back to docs](generate_csr_py_docs.md)

### `FROM`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT csr);\n".format(
                table_name, copy_path
```

[↑ Back to docs](generate_csr_py_docs.md)

### `False`

```
        type=bool,
        default=False,
        dest="generate_if_exists",
```

[↑ Back to docs](generate_csr_py_docs.md)

### `File`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, csr_path
```

[↑ Back to docs](generate_csr_py_docs.md)

### `for`

```
from generate_util.generate_sparse_data import generate_sparse_data
from generate_util.format_data import sparse_format_float

```

[↑ Back to docs](generate_csr_py_docs.md)

### `format`

```
from generate_util.generate_sparse_data import generate_sparse_data
from generate_util.format_data import sparse_format_float

```

[↑ Back to docs](generate_csr_py_docs.md)

### `format_data`

```
from generate_util.generate_sparse_data import generate_sparse_data
from generate_util.format_data import sparse_format_float

```

[↑ Back to docs](generate_csr_py_docs.md)

### `from`

```
import os
from generate_util.generate_sparse_data import generate_sparse_data
from generate_util.format_data import sparse_format_float
```

[↑ Back to docs](generate_csr_py_docs.md)

### `fvecs`

```
    sparsity = 0.01
    fvecs_dir = "./test/data/csr"
    slt_dir = "./test/sql/dml/import"
```

[↑ Back to docs](generate_csr_py_docs.md)

### `fvecs_dir`

```
    sparsity = 0.01
    fvecs_dir = "./test/data/csr"
    slt_dir = "./test/sql/dml/import"
```

[↑ Back to docs](generate_csr_py_docs.md)


## G

### `Generate`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate fvecs data for test")
    parser.add_argument(
```

[↑ Back to docs](generate_csr_py_docs.md)

### `Generating`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, csr_path
```

[↑ Back to docs](generate_csr_py_docs.md)

### `generate`

```
# generate 'test/sql/dml/import/test_csr.slt' & 'test/data/csr/test.csr'

```

[↑ Back to docs](generate_csr_py_docs.md)

### `generate_if_exists`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 10000
```

[↑ Back to docs](generate_csr_py_docs.md)

### `generate_sparse_data`

```
import os
from generate_util.generate_sparse_data import generate_sparse_data
from generate_util.format_data import sparse_format_float
```

[↑ Back to docs](generate_csr_py_docs.md)

### `generate_util`

```
import os
from generate_util.generate_sparse_data import generate_sparse_data
from generate_util.format_data import sparse_format_float
```

[↑ Back to docs](generate_csr_py_docs.md)


## I

### `import`

```
# generate 'test/sql/dml/import/test_csr.slt' & 'test/data/csr/test.csr'

```

[↑ Back to docs](generate_csr_py_docs.md)

### `indices`

```

    indptr, indices, data = generate_sparse_data(row_n, max_dim, sparsity)

```

[↑ Back to docs](generate_csr_py_docs.md)

### `indptr`

```

    indptr, indices, data = generate_sparse_data(row_n, max_dim, sparsity)

```

[↑ Back to docs](generate_csr_py_docs.md)

### `infinity`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_csr_py_docs.md)

### `int`

```
    if os.path.exists(csr_path) and os.path.exists(slt_path) and not generate_if_exists:
        print(
            "File {} and {} already existed ex...
```

[↑ Back to docs](generate_csr_py_docs.md)


## L

### `little`

```
    with open(csr_path, "wb") as csr_file:
        csr_file.write(row_n.to_bytes(8, "little"))
        csr_file.write(max_dim.to_bytes(8, "little"))
```

[↑ Back to docs](generate_csr_py_docs.md)


## M

### `makedirs`

```

    os.makedirs(fvecs_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_csr_py_docs.md)

### `max_dim`

```
    row_n = 10000
    max_dim = 30000
    sparsity = 0.01
```

[↑ Back to docs](generate_csr_py_docs.md)


## N

### `nnz`

```

    nnz = int(row_n * max_dim * sparsity)

```

[↑ Back to docs](generate_csr_py_docs.md)

### `not`

```
    os.makedirs(slt_dir, exist_ok=True)
    if os.path.exists(csr_path) and os.path.exists(slt_path) and not generate_if_exists:
        print(
```

[↑ Back to docs](generate_csr_py_docs.md)


## O

### `open`

```

    with open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_csr_py_docs.md)


## P

### `parse_args`

```
    )
    args = parser.parse_args()
    generate(args.generate_if_exists, args.copy_dir)
```

[↑ Back to docs](generate_csr_py_docs.md)

### `parser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate fvecs data for test")
    parser.add_argument(
```

[↑ Back to docs](generate_csr_py_docs.md)

### `path`

```
    table_name = "test_csr"
    csr_path = fvecs_dir + "/test.csr"
    slt_path = slt_dir + "/test_csr.slt"
```

[↑ Back to docs](generate_csr_py_docs.md)

### `print`

```
    if os.path.exists(csr_path) and os.path.exists(slt_path) and not generate_if_exists:
        print(
            "File {} and {} already existed ex...
```

[↑ Back to docs](generate_csr_py_docs.md)


## Q

### `query`

```

        slt_file.write("query I\n")
        slt_file.write("SELECT c1 FROM {};\n".format(table_name))
```

[↑ Back to docs](generate_csr_py_docs.md)


## R

### `range`

```
        slt_file.write("----\n")
        for row_id in range(row_n):
            start, end = indptr[row_id], indptr[row_id + 1]
```

[↑ Back to docs](generate_csr_py_docs.md)

### `return`

```
        )
        return

```

[↑ Back to docs](generate_csr_py_docs.md)

### `row_id`

```
        slt_file.write("----\n")
        for row_id in range(row_n):
            start, end = indptr[row_id], indptr[row_id + 1]
```

[↑ Back to docs](generate_csr_py_docs.md)

### `row_n`

```
def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 10000
    max_dim = 30000
```

[↑ Back to docs](generate_csr_py_docs.md)


## S

### `SELECT`

```
        slt_file.write("query I\n")
        slt_file.write("SELECT c1 FROM {};\n".format(table_name))
        slt_file.write("----\n")
```

[↑ Back to docs](generate_csr_py_docs.md)

### `SPARSE`

```
        slt_file.write(
            "CREATE TABLE {} ( c1 SPARSE(FLOAT, {}));\n".format(table_name, max_dim)
        )
```

[↑ Back to docs](generate_csr_py_docs.md)

### `Skip`

```
        print(
            "File {} and {} already existed exists. Skip Generating.".format(
                slt_path, csr_path
```

[↑ Back to docs](generate_csr_py_docs.md)

### `slt`

```
# generate 'test/sql/dml/import/test_csr.slt' & 'test/data/csr/test.csr'

```

[↑ Back to docs](generate_csr_py_docs.md)

### `slt_dir`

```
    fvecs_dir = "./test/data/csr"
    slt_dir = "./test/sql/dml/import"

```

[↑ Back to docs](generate_csr_py_docs.md)

### `slt_file`

```

    with open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_csr_py_docs.md)

### `slt_path`

```
    csr_path = fvecs_dir + "/test.csr"
    slt_path = slt_dir + "/test_csr.slt"
    copy_path = copy_dir + "/test.csr"
```

[↑ Back to docs](generate_csr_py_docs.md)

### `sparse_format_float`

```
from generate_util.generate_sparse_data import generate_sparse_data
from generate_util.format_data import sparse_format_float

```

[↑ Back to docs](generate_csr_py_docs.md)

### `sparsity`

```
    max_dim = 30000
    sparsity = 0.01
    fvecs_dir = "./test/data/csr"
```

[↑ Back to docs](generate_csr_py_docs.md)

### `sql`

```
# generate 'test/sql/dml/import/test_csr.slt' & 'test/data/csr/test.csr'

```

[↑ Back to docs](generate_csr_py_docs.md)

### `start`

```
        for row_id in range(row_n):
            start, end = indptr[row_id], indptr[row_id + 1]
            slt_file.write("[")
```

[↑ Back to docs](generate_csr_py_docs.md)

### `statement`

```
    with open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_na...
```

[↑ Back to docs](generate_csr_py_docs.md)

### `str`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 10000
```

[↑ Back to docs](generate_csr_py_docs.md)


## T

### `TABLE`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_csr_py_docs.md)

### `True`

```

    os.makedirs(fvecs_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_csr_py_docs.md)

### `table_name`

```

    table_name = "test_csr"
    csr_path = fvecs_dir + "/test.csr"
```

[↑ Back to docs](generate_csr_py_docs.md)

### `test`

```
# generate 'test/sql/dml/import/test_csr.slt' & 'test/data/csr/test.csr'

```

[↑ Back to docs](generate_csr_py_docs.md)

### `test_csr`

```
# generate 'test/sql/dml/import/test_csr.slt' & 'test/data/csr/test.csr'

```

[↑ Back to docs](generate_csr_py_docs.md)

### `test_data`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_csr_py_docs.md)

### `to_bytes`

```
    with open(csr_path, "wb") as csr_file:
        csr_file.write(row_n.to_bytes(8, "little"))
        csr_file.write(max_dim.to_bytes(8, "little"))
```

[↑ Back to docs](generate_csr_py_docs.md)

### `tofile`

```
        csr_file.write(nnz.to_bytes(8, "little"))
        indptr.tofile(csr_file)
        indices.tofile(csr_file)
```

[↑ Back to docs](generate_csr_py_docs.md)

### `type`

```
        "--generate",
        type=bool,
        default=False,
```

[↑ Back to docs](generate_csr_py_docs.md)


## V

### `var`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_csr_py_docs.md)


## W

### `WITH`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT csr);\n".format(
                table_name, copy_path
```

[↑ Back to docs](generate_csr_py_docs.md)

### `with`

```

    with open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_csr_py_docs.md)

### `write`

```
    with open(slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_na...
```

[↑ Back to docs](generate_csr_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
