# Keywords Index: generate_test_parquet.py

**Source:** `tools/generate_test_parquet.py`
**Total Keywords:** 116

---


## A

### `ArgumentParser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate parquet data for test")
    parser.add_argument(
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `add_argument`

```
    parser = argparse.ArgumentParser(description="Generate parquet data for test")
    parser.add_argument(
        "-g",
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `already`

```
        print(
            "File {} and {} already existed. Skip Generating.".format(
                parquet_path, import_slt_path
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `and`

```
        os.path.exists(parquet_path)
        and os.path.exists(import_slt_path)
        and not generate_if_exist
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `append`

```
    for i in range(row_n):
        bool_vec.append(True if i % 2 == 0 else False)
        int8_vec.append(i)
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `argparse`

```
import argparse
import os
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `args`

```
    )
    args = parser.parse_args()
    generate(args.generate_if_exists, args.copy_dir)
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `array`

```

    col1 = pa.array(bool_vec, type=pa.bool_())
    col2 = pa.array(int8_vec, type=pa.int8())
```

[↑ Back to docs](generate_test_parquet_py_docs.md)


## B

### `BIGINT`

```
        slt_file.write(
            "CREATE TABLE {} (col1 Boolean, col2 TINYINT, col3 BIGINT, col4 FLOAT);\n".format(
                table_name
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `Boolean`

```
        slt_file.write(
            "CREATE TABLE {} (col1 Boolean, col2 TINYINT, col3 BIGINT, col4 FLOAT);\n".format(
                table_name
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `bool`

```

def generate(generate_if_exist: bool, copy_dir: str):
    parquet_dir = "./test/data/parquet"
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `bool_`

```

    bool_vec = []
    int8_vec = []
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `bool_vec`

```

    bool_vec = []
    int8_vec = []
```

[↑ Back to docs](generate_test_parquet_py_docs.md)


## C

### `COPY`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH (FORMAT PARQUET);\n".format(table_name, copy_path)
        )
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `CREATE`

```
        slt_file.write(
            "CREATE TABLE {} (col1 Boolean, col2 TINYINT, col3 BIGINT, col4 FLOAT);\n".format(
                table_name
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `col1`

```

    col1 = pa.array(bool_vec, type=pa.bool_())
    col2 = pa.array(int8_vec, type=pa.int8())
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `col2`

```
    col1 = pa.array(bool_vec, type=pa.bool_())
    col2 = pa.array(int8_vec, type=pa.int8())
    col3 = pa.array(int64_vec, type=pa.int64())
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `col3`

```
    col2 = pa.array(int8_vec, type=pa.int8())
    col3 = pa.array(int64_vec, type=pa.int64())
    col4 = pa.array(float_vec, type=pa.float32())
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `col4`

```
    col3 = pa.array(int64_vec, type=pa.int64())
    col4 = pa.array(float_vec, type=pa.float32())
    pa_table = pa.table({"col1": col1, "col2": col2,...
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `copy`

```

def generate(generate_if_exist: bool, copy_dir: str):
    parquet_dir = "./test/data/parquet"
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `copy_dir`

```

def generate(generate_if_exist: bool, copy_dir: str):
    parquet_dir = "./test/data/parquet"
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `copy_path`

```
    import_slt_path = import_slt_dir + "/test_import_gen_parquet.slt"
    copy_path = copy_dir + "/" + parquet_filename
    copy_path1 = copy_dir + "/...
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `copy_path1`

```
    copy_path = copy_dir + "/" + parquet_filename
    copy_path1 = copy_dir + "/tmp/" + parquet_filename1

```

[↑ Back to docs](generate_test_parquet_py_docs.md)


## D

### `DROP`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `data`

```
import pyarrow.parquet as pq
from generate_util.format_data import sparse_format_float

```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `def`

```

def generate(generate_if_exist: bool, copy_dir: str):
    parquet_dir = "./test/data/parquet"
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `default`

```
        type=bool,
        default=False,
        dest="generate_if_exists",
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `description`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate parquet data for test")
    parser.add_argument(
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `dest`

```
        default=False,
        dest="generate_if_exists",
    )
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `dml`

```
    parquet_dir = "./test/data/parquet"
    import_slt_dir = "./test/sql/dml/import"

```

[↑ Back to docs](generate_test_parquet_py_docs.md)


## E

### `EXISTS`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `else`

```
    for i in range(row_n):
        bool_vec.append(True if i % 2 == 0 else False)
        int8_vec.append(i)
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `error`

```

        slt_file.write("statement error\n")
        slt_file.write(
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `exist_ok`

```

    os.makedirs(parquet_dir, exist_ok=True)
    os.makedirs(import_slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `existed`

```
        print(
            "File {} and {} already existed. Skip Generating.".format(
                parquet_path, import_slt_path
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `exists`

```
    if (
        os.path.exists(parquet_path)
        and os.path.exists(import_slt_path)
```

[↑ Back to docs](generate_test_parquet_py_docs.md)


## F

### `FLOAT`

```
        slt_file.write(
            "CREATE TABLE {} (col1 Boolean, col2 TINYINT, col3 BIGINT, col4 FLOAT);\n".format(
                table_name
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `FORMAT`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH (FORMAT PARQUET);\n".format(table_name, copy_path)
        )
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `FROM`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH (FORMAT PARQUET);\n".format(table_name, copy_path)
        )
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `False`

```
    for i in range(row_n):
        bool_vec.append(True if i % 2 == 0 else False)
        int8_vec.append(i)
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `File`

```
        print(
            "File {} and {} already existed. Skip Generating.".format(
                parquet_path, import_slt_path
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `false`

```
                "{} {} {} {}\n".format(
                    "true" if bool_vec[i] else "false",
                    int8_vec[i],
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `float32`

```
    col3 = pa.array(int64_vec, type=pa.int64())
    col4 = pa.array(float_vec, type=pa.float32())
    pa_table = pa.table({"col1": col1, "col2": col2,...
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `float_vec`

```
    int64_vec = []
    float_vec = []
    row_n = 10
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `for`

```
import pyarrow.parquet as pq
from generate_util.format_data import sparse_format_float

```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `format`

```
import pyarrow.parquet as pq
from generate_util.format_data import sparse_format_float

```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `format_data`

```
import pyarrow.parquet as pq
from generate_util.format_data import sparse_format_float

```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `from`

```
import pyarrow.parquet as pq
from generate_util.format_data import sparse_format_float

```

[↑ Back to docs](generate_test_parquet_py_docs.md)


## G

### `Generate`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate parquet data for test")
    parser.add_argument(
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `Generating`

```
        print(
            "File {} and {} already existed. Skip Generating.".format(
                parquet_path, import_slt_path
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `gen_test`

```
    table_name_err = "parquet_test_table_err"
    parquet_filename = "gen_test.parquet"
    parquet_filename1 = "gen_test1.parquet"
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `gen_test1`

```
    parquet_filename = "gen_test.parquet"
    parquet_filename1 = "gen_test1.parquet"
    parquet_path = parquet_dir + "/" + parquet_filename
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `generate`

```
import pyarrow.parquet as pq
from generate_util.format_data import sparse_format_float

```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `generate_if_exist`

```

def generate(generate_if_exist: bool, copy_dir: str):
    parquet_dir = "./test/data/parquet"
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `generate_if_exists`

```
        default=False,
        dest="generate_if_exists",
    )
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `generate_util`

```
import pyarrow.parquet as pq
from generate_util.format_data import sparse_format_float

```

[↑ Back to docs](generate_test_parquet_py_docs.md)


## I

### `import`

```
import argparse
import os
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `import_slt_dir`

```
    parquet_dir = "./test/data/parquet"
    import_slt_dir = "./test/sql/dml/import"

```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `import_slt_path`

```
    parquet_path = parquet_dir + "/" + parquet_filename
    import_slt_path = import_slt_dir + "/test_import_gen_parquet.slt"
    copy_path = copy_dir...
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `incompatible`

```

        # import with incompatible schema
        slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `infinity`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `int64`

```
    int8_vec = []
    int64_vec = []
    float_vec = []
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `int64_vec`

```
    int8_vec = []
    int64_vec = []
    float_vec = []
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `int8`

```
    bool_vec = []
    int8_vec = []
    int64_vec = []
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `int8_vec`

```
    bool_vec = []
    int8_vec = []
    int64_vec = []
```

[↑ Back to docs](generate_test_parquet_py_docs.md)


## M

### `makedirs`

```

    os.makedirs(parquet_dir, exist_ok=True)
    os.makedirs(import_slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_test_parquet_py_docs.md)


## N

### `not`

```
        and os.path.exists(import_slt_path)
        and not generate_if_exist
    ):
```

[↑ Back to docs](generate_test_parquet_py_docs.md)


## O

### `open`

```

    with open(import_slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_test_parquet_py_docs.md)


## P

### `PARQUET`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH (FORMAT PARQUET);\n".format(table_name, copy_path)
        )
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `ParquetWriter`

```
    pa_table = pa.table({"col1": col1, "col2": col2, "col3": col3, "col4": col4})
    with pq.ParquetWriter(parquet_path, pa_table.schema) as writer:
...
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `pa_table`

```
    col4 = pa.array(float_vec, type=pa.float32())
    pa_table = pa.table({"col1": col1, "col2": col2, "col3": col3, "col4": col4})
    with pq.Parque...
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `parquet`

```
import pyarrow as pa
import pyarrow.parquet as pq
from generate_util.format_data import sparse_format_float
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `parquet_dir`

```
def generate(generate_if_exist: bool, copy_dir: str):
    parquet_dir = "./test/data/parquet"
    import_slt_dir = "./test/sql/dml/import"
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `parquet_filename`

```
    table_name_err = "parquet_test_table_err"
    parquet_filename = "gen_test.parquet"
    parquet_filename1 = "gen_test1.parquet"
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `parquet_filename1`

```
    parquet_filename = "gen_test.parquet"
    parquet_filename1 = "gen_test1.parquet"
    parquet_path = parquet_dir + "/" + parquet_filename
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `parquet_path`

```
    parquet_filename1 = "gen_test1.parquet"
    parquet_path = parquet_dir + "/" + parquet_filename
    import_slt_path = import_slt_dir + "/test_impo...
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `parquet_test_table`

```

    table_name = "parquet_test_table"
    table_name1 = "parquet_test_table1"
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `parquet_test_table1`

```
    table_name = "parquet_test_table"
    table_name1 = "parquet_test_table1"
    table_name_err = "parquet_test_table_err"
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `parquet_test_table_err`

```
    table_name1 = "parquet_test_table1"
    table_name_err = "parquet_test_table_err"
    parquet_filename = "gen_test.parquet"
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `parse_args`

```
    )
    args = parser.parse_args()
    generate(args.generate_if_exists, args.copy_dir)
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `parser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate parquet data for test")
    parser.add_argument(
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `path`

```
    parquet_filename1 = "gen_test1.parquet"
    parquet_path = parquet_dir + "/" + parquet_filename
    import_slt_path = import_slt_dir + "/test_impo...
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `print`

```
    ):
        print(
            "File {} and {} already existed. Skip Generating.".format(
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `pyarrow`

```
import os
import pyarrow as pa
import pyarrow.parquet as pq
```

[↑ Back to docs](generate_test_parquet_py_docs.md)


## Q

### `query`

```

        slt_file.write("query I\n")
        slt_file.write("SELECT * FROM {};\n".format(table_name))
```

[↑ Back to docs](generate_test_parquet_py_docs.md)


## R

### `range`

```
    row_n = 10
    for i in range(row_n):
        bool_vec.append(True if i % 2 == 0 else False)
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `return`

```
        )
        return

```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `row_n`

```
    float_vec = []
    row_n = 10
    for i in range(row_n):
```

[↑ Back to docs](generate_test_parquet_py_docs.md)


## S

### `SELECT`

```
        slt_file.write("query I\n")
        slt_file.write("SELECT * FROM {};\n".format(table_name))
        slt_file.write("----\n")
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `Skip`

```
        print(
            "File {} and {} already existed. Skip Generating.".format(
                parquet_path, import_slt_path
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `schema`

```
    pa_table = pa.table({"col1": col1, "col2": col2, "col3": col3, "col4": col4})
    with pq.ParquetWriter(parquet_path, pa_table.schema) as writer:
...
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `slt`

```
    parquet_dir = "./test/data/parquet"
    import_slt_dir = "./test/sql/dml/import"

```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `slt_file`

```

    with open(import_slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `sparse_format_float`

```
import pyarrow.parquet as pq
from generate_util.format_data import sparse_format_float

```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `sql`

```
    parquet_dir = "./test/data/parquet"
    import_slt_dir = "./test/sql/dml/import"

```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `statement`

```
    with open(import_slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(t...
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `str`

```

def generate(generate_if_exist: bool, copy_dir: str):
    parquet_dir = "./test/data/parquet"
```

[↑ Back to docs](generate_test_parquet_py_docs.md)


## T

### `TABLE`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `TINYINT`

```
        slt_file.write(
            "CREATE TABLE {} (col1 Boolean, col2 TINYINT, col3 BIGINT, col4 FLOAT);\n".format(
                table_name
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `True`

```

    os.makedirs(parquet_dir, exist_ok=True)
    os.makedirs(import_slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `table`

```

    table_name = "parquet_test_table"
    table_name1 = "parquet_test_table1"
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `table_name`

```

    table_name = "parquet_test_table"
    table_name1 = "parquet_test_table1"
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `table_name1`

```
    table_name = "parquet_test_table"
    table_name1 = "parquet_test_table1"
    table_name_err = "parquet_test_table_err"
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `table_name_err`

```
    table_name1 = "parquet_test_table1"
    table_name_err = "parquet_test_table_err"
    parquet_filename = "gen_test.parquet"
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `test`

```
def generate(generate_if_exist: bool, copy_dir: str):
    parquet_dir = "./test/data/parquet"
    import_slt_dir = "./test/sql/dml/import"
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `test_data`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `test_import_gen_parquet`

```
    parquet_path = parquet_dir + "/" + parquet_filename
    import_slt_path = import_slt_dir + "/test_import_gen_parquet.slt"
    copy_path = copy_dir...
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `tmp`

```
    copy_path = copy_dir + "/" + parquet_filename
    copy_path1 = copy_dir + "/tmp/" + parquet_filename1

```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `true`

```
                "{} {} {} {}\n".format(
                    "true" if bool_vec[i] else "false",
                    int8_vec[i],
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `type`

```

    col1 = pa.array(bool_vec, type=pa.bool_())
    col2 = pa.array(int8_vec, type=pa.int8())
```

[↑ Back to docs](generate_test_parquet_py_docs.md)


## V

### `var`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_test_parquet_py_docs.md)


## W

### `WITH`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH (FORMAT PARQUET);\n".format(table_name, copy_path)
        )
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `with`

```
    pa_table = pa.table({"col1": col1, "col2": col2, "col3": col3, "col4": col4})
    with pq.ParquetWriter(parquet_path, pa_table.schema) as writer:
...
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `write`

```
    pa_table = pa.table({"col1": col1, "col2": col2, "col3": col3, "col4": col4})
    with pq.ParquetWriter(parquet_path, pa_table.schema) as writer:
...
```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `write_table`

```
    with pq.ParquetWriter(parquet_path, pa_table.schema) as writer:
        writer.write_table(pa_table)

```

[↑ Back to docs](generate_test_parquet_py_docs.md)

### `writer`

```
    pa_table = pa.table({"col1": col1, "col2": col2, "col3": col3, "col4": col4})
    with pq.ParquetWriter(parquet_path, pa_table.schema) as writer:
...
```

[↑ Back to docs](generate_test_parquet_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
