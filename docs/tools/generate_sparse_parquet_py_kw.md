# Keywords Index: generate_sparse_parquet.py

**Source:** `tools/generate_sparse_parquet.py`
**Total Keywords:** 120

---


## A

### `ArgumentParser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate parquet data for test")
    parser.add_argument(
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `add_argument`

```
    parser = argparse.ArgumentParser(description="Generate parquet data for test")
    parser.add_argument(
        "-g",
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `already`

```
        print(
            "File {} and {} already existed. Skip Generating.".format(
                parquet_path, import_slt_path
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `and`

```
        os.path.exists(parquet_path)
        and os.path.exists(import_slt_path)
        and not generate_if_exists
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `append`

```
        start, end = indptr[row_id], indptr[row_id + 1]
        col2_vec.append(
            {
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `argparse`

```
import argparse
import os
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `args`

```
    )
    args = parser.parse_args()
    generate(args.generate_if_exists, args.copy_dir)
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `array`

```
    indptr, indices, data = generate_sparse_data(row_n, max_dim, sparsity)
    col1 = pa.array(range(row_n), type=pa.int32())
    col2_vec = []
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)


## B

### `bool`

```

def generate(generate_if_exists: bool, copy_dir: str):
    parquet_dir = "./test/data/parquet"
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)


## C

### `COPY`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH (FORMAT PARQUET);\n".format(table_name, copy_path)
        )
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `CREATE`

```
        slt_file.write(
            "CREATE TABLE {} (c1 INT, c2 SPARSE(FLOAT, {}) WITH (SORTED));\n".format(
                table_name, max_dim
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `col1`

```
    indptr, indices, data = generate_sparse_data(row_n, max_dim, sparsity)
    col1 = pa.array(range(row_n), type=pa.int32())
    col2_vec = []
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `col2`

```
    col1 = pa.array(range(row_n), type=pa.int32())
    col2_vec = []

```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `col2_vec`

```
    col1 = pa.array(range(row_n), type=pa.int32())
    col2_vec = []

```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `copy`

```

def generate(generate_if_exists: bool, copy_dir: str):
    parquet_dir = "./test/data/parquet"
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `copy_dir`

```

def generate(generate_if_exists: bool, copy_dir: str):
    parquet_dir = "./test/data/parquet"
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `copy_path`

```
    import_slt_path = import_slt_dir + "/test_import_gen_parquet_sparse.slt"
    copy_path = copy_dir + "/" + parquet_filename
    copy_path1 = copy_d...
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `copy_path1`

```
    copy_path = copy_dir + "/" + parquet_filename
    copy_path1 = copy_dir + "/tmp/" + parquet_filename1

```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)


## D

### `DOUBlE`

```
        slt_file.write(
            "CREATE TABLE {} (c1 INT, c2 SPARSE(DOUBlE, {}) WITH (SORTED));\n".format(
                table_name_err, max_dim
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `DROP`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `data`

```

from generate_util.generate_sparse_data import generate_sparse_data
from generate_util.format_data import sparse_format_float
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `def`

```

def generate(generate_if_exists: bool, copy_dir: str):
    parquet_dir = "./test/data/parquet"
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `default`

```
        type=bool,
        default=False,
        dest="generate_if_exists",
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `description`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate parquet data for test")
    parser.add_argument(
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `dest`

```
        default=False,
        dest="generate_if_exists",
    )
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `dml`

```
    parquet_dir = "./test/data/parquet"
    import_slt_dir = "./test/sql/dml/import"

```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)


## E

### `EXISTS`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `end`

```
            for row_id in range(row_n):
                start, end = indptr[row_id], indptr[row_id + 1]
                slt_file.write("{} [".format(r...
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `error`

```

        slt_file.write("statement error\n")
        slt_file.write(
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `exist_ok`

```

    os.makedirs(parquet_dir, exist_ok=True)
    os.makedirs(import_slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `existed`

```
        print(
            "File {} and {} already existed. Skip Generating.".format(
                parquet_path, import_slt_path
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `exists`

```

def generate(generate_if_exists: bool, copy_dir: str):
    parquet_dir = "./test/data/parquet"
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)


## F

### `FLOAT`

```
        slt_file.write(
            "CREATE TABLE {} (c1 INT, c2 SPARSE(FLOAT, {}) WITH (SORTED));\n".format(
                table_name, max_dim
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `FORMAT`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH (FORMAT PARQUET);\n".format(table_name, copy_path)
        )
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `FROM`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH (FORMAT PARQUET);\n".format(table_name, copy_path)
        )
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `False`

```
        type=bool,
        default=False,
        dest="generate_if_exists",
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `File`

```
        print(
            "File {} and {} already existed. Skip Generating.".format(
                parquet_path, import_slt_path
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `field`

```
            [
                pa.field("index", pa.list_(pa.int16())),
                pa.field("value", pa.list_(pa.float32())),
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `float32`

```
                pa.field("index", pa.list_(pa.int16())),
                pa.field("value", pa.list_(pa.float32())),
            ]
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `for`

```
from generate_util.generate_sparse_data import generate_sparse_data
from generate_util.format_data import sparse_format_float

```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `format`

```
from generate_util.generate_sparse_data import generate_sparse_data
from generate_util.format_data import sparse_format_float

```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `format_data`

```
from generate_util.generate_sparse_data import generate_sparse_data
from generate_util.format_data import sparse_format_float

```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `from`

```

from generate_util.generate_sparse_data import generate_sparse_data
from generate_util.format_data import sparse_format_float
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)


## G

### `Generate`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate parquet data for test")
    parser.add_argument(
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `Generating`

```
        print(
            "File {} and {} already existed. Skip Generating.".format(
                parquet_path, import_slt_path
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `gen_sparse`

```
    table_name_err = "parquet_sparse_table_err"
    parquet_filename = "gen_sparse.parquet"
    parquet_filename1 = "gen_sparse1.parquet"
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `gen_sparse1`

```
    parquet_filename = "gen_sparse.parquet"
    parquet_filename1 = "gen_sparse1.parquet"
    parquet_path = parquet_dir + "/" + parquet_filename
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `generate`

```

from generate_util.generate_sparse_data import generate_sparse_data
from generate_util.format_data import sparse_format_float
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `generate_if_exists`

```

def generate(generate_if_exists: bool, copy_dir: str):
    parquet_dir = "./test/data/parquet"
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `generate_sparse_data`

```

from generate_util.generate_sparse_data import generate_sparse_data
from generate_util.format_data import sparse_format_float
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `generate_util`

```

from generate_util.generate_sparse_data import generate_sparse_data
from generate_util.format_data import sparse_format_float
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)


## I

### `INT`

```
        slt_file.write(
            "CREATE TABLE {} (c1 INT, c2 SPARSE(FLOAT, {}) WITH (SORTED));\n".format(
                table_name, max_dim
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `import`

```
import argparse
import os
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `import_slt_dir`

```
    parquet_dir = "./test/data/parquet"
    import_slt_dir = "./test/sql/dml/import"

```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `import_slt_path`

```
    parquet_path = parquet_dir + "/" + parquet_filename
    import_slt_path = import_slt_dir + "/test_import_gen_parquet_sparse.slt"
    copy_path = c...
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `incompactible`

```

        # import with incompactible schema
        slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `index`

```
            {
                "index": indices[start:end],
                "value": data[start:end],
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `indices`

```
    sparsity = 0.01
    indptr, indices, data = generate_sparse_data(row_n, max_dim, sparsity)
    col1 = pa.array(range(row_n), type=pa.int32())
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `indptr`

```
    sparsity = 0.01
    indptr, indices, data = generate_sparse_data(row_n, max_dim, sparsity)
    col1 = pa.array(range(row_n), type=pa.int32())
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `infinity`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `int16`

```
            [
                pa.field("index", pa.list_(pa.int16())),
                pa.field("value", pa.list_(pa.float32())),
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `int32`

```
    indptr, indices, data = generate_sparse_data(row_n, max_dim, sparsity)
    col1 = pa.array(range(row_n), type=pa.int32())
    col2_vec = []
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)


## L

### `list_`

```
            [
                pa.field("index", pa.list_(pa.int16())),
                pa.field("value", pa.list_(pa.float32())),
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)


## M

### `makedirs`

```

    os.makedirs(parquet_dir, exist_ok=True)
    os.makedirs(import_slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `max_dim`

```
    row_n = 10
    max_dim = 30000
    sparsity = 0.01
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)


## N

### `not`

```
        and os.path.exists(import_slt_path)
        and not generate_if_exists
    ):
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)


## O

### `open`

```

    with open(import_slt_path, "w") as slt_file:

```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)


## P

### `PARQUET`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH (FORMAT PARQUET);\n".format(table_name, copy_path)
        )
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `ParquetWriter`

```

    with pq.ParquetWriter(
        parquet_path,
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `parquet`

```
import pyarrow as pa
import pyarrow.parquet as pq

```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `parquet_dir`

```
def generate(generate_if_exists: bool, copy_dir: str):
    parquet_dir = "./test/data/parquet"
    import_slt_dir = "./test/sql/dml/import"
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `parquet_filename`

```
    table_name_err = "parquet_sparse_table_err"
    parquet_filename = "gen_sparse.parquet"
    parquet_filename1 = "gen_sparse1.parquet"
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `parquet_filename1`

```
    parquet_filename = "gen_sparse.parquet"
    parquet_filename1 = "gen_sparse1.parquet"
    parquet_path = parquet_dir + "/" + parquet_filename
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `parquet_path`

```
    parquet_filename1 = "gen_sparse1.parquet"
    parquet_path = parquet_dir + "/" + parquet_filename
    import_slt_path = import_slt_dir + "/test_im...
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `parquet_sparse_table`

```

    table_name = "parquet_sparse_table"
    table_name1 = "parquet_sparse_table1"
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `parquet_sparse_table1`

```
    table_name = "parquet_sparse_table"
    table_name1 = "parquet_sparse_table1"
    table_name_err = "parquet_sparse_table_err"
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `parquet_sparse_table_err`

```
    table_name1 = "parquet_sparse_table1"
    table_name_err = "parquet_sparse_table_err"
    parquet_filename = "gen_sparse.parquet"
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `parse_args`

```
    )
    args = parser.parse_args()
    generate(args.generate_if_exists, args.copy_dir)
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `parser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate parquet data for test")
    parser.add_argument(
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `path`

```
    parquet_filename1 = "gen_sparse1.parquet"
    parquet_path = parquet_dir + "/" + parquet_filename
    import_slt_path = import_slt_dir + "/test_im...
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `print`

```
    ):
        print(
            "File {} and {} already existed. Skip Generating.".format(
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `pyarrow`

```
import os
import pyarrow as pa
import pyarrow.parquet as pq
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)


## Q

### `query`

```

        def write_query():
            for row_id in range(row_n):
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)


## R

### `range`

```
    indptr, indices, data = generate_sparse_data(row_n, max_dim, sparsity)
    col1 = pa.array(range(row_n), type=pa.int32())
    col2_vec = []
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `return`

```
        )
        return

```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `row_id`

```
        def write_query():
            for row_id in range(row_n):
                start, end = indptr[row_id], indptr[row_id + 1]
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `row_n`

```

    row_n = 10
    max_dim = 30000
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)


## S

### `SELECT`

```
        slt_file.write("query I\n")
        slt_file.write("SELECT * FROM {};\n".format(table_name))
        slt_file.write("----\n")
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `SORTED`

```
        slt_file.write(
            "CREATE TABLE {} (c1 INT, c2 SPARSE(FLOAT, {}) WITH (SORTED));\n".format(
                table_name, max_dim
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `SPARSE`

```
        slt_file.write(
            "CREATE TABLE {} (c1 INT, c2 SPARSE(FLOAT, {}) WITH (SORTED));\n".format(
                table_name, max_dim
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `Skip`

```
        print(
            "File {} and {} already existed. Skip Generating.".format(
                parquet_path, import_slt_path
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `schema`

```

        # import with incompactible schema
        slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `slt`

```
    parquet_dir = "./test/data/parquet"
    import_slt_dir = "./test/sql/dml/import"

```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `slt_file`

```

    with open(import_slt_path, "w") as slt_file:

```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `sparse_format_float`

```
from generate_util.generate_sparse_data import generate_sparse_data
from generate_util.format_data import sparse_format_float

```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `sparsity`

```
    max_dim = 30000
    sparsity = 0.01
    indptr, indices, data = generate_sparse_data(row_n, max_dim, sparsity)
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `sql`

```
    parquet_dir = "./test/data/parquet"
    import_slt_dir = "./test/sql/dml/import"

```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `start`

```
            for row_id in range(row_n):
                start, end = indptr[row_id], indptr[row_id + 1]
                slt_file.write("{} [".format(r...
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `statement`

```

        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `str`

```

def generate(generate_if_exists: bool, copy_dir: str):
    parquet_dir = "./test/data/parquet"
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `struct`

```
        col2_vec,
        type=pa.struct(
            [
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)


## T

### `TABLE`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `True`

```

    os.makedirs(parquet_dir, exist_ok=True)
    os.makedirs(import_slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `table`

```

    table_name = "parquet_sparse_table"
    table_name1 = "parquet_sparse_table1"
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `table_name`

```

    table_name = "parquet_sparse_table"
    table_name1 = "parquet_sparse_table1"
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `table_name1`

```
    table_name = "parquet_sparse_table"
    table_name1 = "parquet_sparse_table1"
    table_name_err = "parquet_sparse_table_err"
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `table_name_err`

```
    table_name1 = "parquet_sparse_table1"
    table_name_err = "parquet_sparse_table_err"
    parquet_filename = "gen_sparse.parquet"
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `test`

```
def generate(generate_if_exists: bool, copy_dir: str):
    parquet_dir = "./test/data/parquet"
    import_slt_dir = "./test/sql/dml/import"
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `test_data`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `test_import_gen_parquet_sparse`

```
    parquet_path = parquet_dir + "/" + parquet_filename
    import_slt_path = import_slt_dir + "/test_import_gen_parquet_sparse.slt"
    copy_path = c...
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `tmp`

```
    copy_path = copy_dir + "/" + parquet_filename
    copy_path1 = copy_dir + "/tmp/" + parquet_filename1

```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `type`

```
    indptr, indices, data = generate_sparse_data(row_n, max_dim, sparsity)
    col1 = pa.array(range(row_n), type=pa.int32())
    col2_vec = []
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)


## V

### `value`

```
                "index": indices[start:end],
                "value": data[start:end],
            }
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `var`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)


## W

### `WITH`

```
        slt_file.write(
            "CREATE TABLE {} (c1 INT, c2 SPARSE(FLOAT, {}) WITH (SORTED));\n".format(
                table_name, max_dim
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `with`

```

    with open(import_slt_path, "w") as slt_file:

```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `write`

```

        def write_query():
            for row_id in range(row_n):
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `write_query`

```

        def write_query():
            for row_id in range(row_n):
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `write_table`

```
    ) as writer:
        writer.write_table(table)

```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)

### `writer`

```
        table.schema,
    ) as writer:
        writer.write_table(table)
```

[↑ Back to docs](generate_sparse_parquet_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
