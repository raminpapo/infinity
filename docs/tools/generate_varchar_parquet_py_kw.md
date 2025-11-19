# Keywords Index: generate_varchar_parquet.py

**Source:** `tools/generate_varchar_parquet.py`
**Total Keywords:** 106

---


## A

### `ArgumentParser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate parquet data for test")
    parser.add_argument(
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `add_argument`

```
    parser = argparse.ArgumentParser(description="Generate parquet data for test")
    parser.add_argument(
        "-g",
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `already`

```
        print(
            "File {} and {} already existed. Skip Generating.".format(
                parquet_path, import_slt_path
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `and`

```
        os.path.exists(parquet_path)
        and os.path.exists(import_slt_path)
        and not generate_if_exists
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `append`

```
        len = np.random.randint(min_len, max_len)
        data.append("".join([chr(np.random.randint(32, 127)) for _ in range(len)]))

```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `argparse`

```
import argparse
import os
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `args`

```
    )
    args = parser.parse_args()
    generate(args.generate_if_exists, args.copy_dir)
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `array`

```

    col1 = pa.array(range(row_n), type=pa.int32())
    col2 = pa.array(data, type=pa.string())
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)


## B

### `bool`

```

def generate(generate_if_exists: bool, copy_dir: str):
    parquet_dir = "./test/data/parquet"
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)


## C

### `COPY`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH (FORMAT PARQUET);\n".format(table_name, copy_path)
        )
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `CREATE`

```
        slt_file.write("statement ok\n")
        slt_file.write("CREATE TABLE {} (c1 INT, c2 VARCHAR);\n".format(table_name))
        slt_file.write("...
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `chr`

```
        len = np.random.randint(min_len, max_len)
        data.append("".join([chr(np.random.randint(32, 127)) for _ in range(len)]))

```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `col1`

```

    col1 = pa.array(range(row_n), type=pa.int32())
    col2 = pa.array(data, type=pa.string())
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `col2`

```
    col1 = pa.array(range(row_n), type=pa.int32())
    col2 = pa.array(data, type=pa.string())
    table = pa.table({"c1": col1, "c2": col2})
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `copy`

```

def generate(generate_if_exists: bool, copy_dir: str):
    parquet_dir = "./test/data/parquet"
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `copy_dir`

```

def generate(generate_if_exists: bool, copy_dir: str):
    parquet_dir = "./test/data/parquet"
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `copy_path`

```
    import_slt_path = import_slt_dir + "/test_import_gen_parquet_varchar.slt"
    copy_path = copy_dir + "/" + parquet_filename
    copy_path1 = copy_...
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `copy_path1`

```
    copy_path = copy_dir + "/" + parquet_filename
    copy_path1 = copy_dir + "/tmp/" + parquet_filename1

```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)


## D

### `DROP`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `data`

```
def generate(generate_if_exists: bool, copy_dir: str):
    parquet_dir = "./test/data/parquet"
    import_slt_dir = "./test/sql/dml/import"
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `def`

```

def generate(generate_if_exists: bool, copy_dir: str):
    parquet_dir = "./test/data/parquet"
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `default`

```
        type=bool,
        default=False,
        dest="generate_if_exists",
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `description`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate parquet data for test")
    parser.add_argument(
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `dest`

```
        default=False,
        dest="generate_if_exists",
    )
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `dml`

```
    parquet_dir = "./test/data/parquet"
    import_slt_dir = "./test/sql/dml/import"

```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)


## E

### `EXISTS`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `error`

```

        slt_file.write("statement error\n")
        slt_file.write(
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `exist_ok`

```

    os.makedirs(parquet_dir, exist_ok=True)
    os.makedirs(import_slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `existed`

```
        print(
            "File {} and {} already existed. Skip Generating.".format(
                parquet_path, import_slt_path
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `exists`

```

def generate(generate_if_exists: bool, copy_dir: str):
    parquet_dir = "./test/data/parquet"
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)


## F

### `FORMAT`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH (FORMAT PARQUET);\n".format(table_name, copy_path)
        )
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `FROM`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH (FORMAT PARQUET);\n".format(table_name, copy_path)
        )
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `False`

```
        type=bool,
        default=False,
        dest="generate_if_exists",
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `File`

```
        print(
            "File {} and {} already existed. Skip Generating.".format(
                parquet_path, import_slt_path
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `for`

```
        print(
            "File {} and {} already existed. Skip Generating.".format(
                parquet_path, import_slt_path
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `format`

```
        print(
            "File {} and {} already existed. Skip Generating.".format(
                parquet_path, import_slt_path
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)


## G

### `Generate`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate parquet data for test")
    parser.add_argument(
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `Generating`

```
        print(
            "File {} and {} already existed. Skip Generating.".format(
                parquet_path, import_slt_path
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `gen_varchar`

```
    table_name_err = "parquet_varchar_table_err"
    parquet_filename = "gen_varchar.parquet"
    parquet_filename1 = "gen_varchar1.parquet"
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `gen_varchar1`

```
    parquet_filename = "gen_varchar.parquet"
    parquet_filename1 = "gen_varchar1.parquet"
    parquet_path = parquet_dir + "/" + parquet_filename
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `generate`

```

def generate(generate_if_exists: bool, copy_dir: str):
    parquet_dir = "./test/data/parquet"
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `generate_if_exists`

```

def generate(generate_if_exists: bool, copy_dir: str):
    parquet_dir = "./test/data/parquet"
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)


## I

### `INT`

```
        slt_file.write("statement ok\n")
        slt_file.write("CREATE TABLE {} (c1 INT, c2 VARCHAR);\n".format(table_name))
        slt_file.write("...
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `import`

```
import argparse
import os
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `import_slt_dir`

```
    parquet_dir = "./test/data/parquet"
    import_slt_dir = "./test/sql/dml/import"

```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `import_slt_path`

```
    parquet_path = parquet_dir + "/" + parquet_filename
    import_slt_path = import_slt_dir + "/test_import_gen_parquet_varchar.slt"
    copy_path = ...
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `incompactible`

```

        # import with incompactible schema
        slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `infinity`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `int32`

```

    col1 = pa.array(range(row_n), type=pa.int32())
    col2 = pa.array(data, type=pa.string())
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)


## J

### `join`

```
        len = np.random.randint(min_len, max_len)
        data.append("".join([chr(np.random.randint(32, 127)) for _ in range(len)]))

```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)


## L

### `len`

```
    table_name_err = "parquet_varchar_table_err"
    parquet_filename = "gen_varchar.parquet"
    parquet_filename1 = "gen_varchar1.parquet"
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)


## M

### `makedirs`

```

    os.makedirs(parquet_dir, exist_ok=True)
    os.makedirs(import_slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `max_len`

```
    row_n = 10
    max_len = 2000
    min_len = 100
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `min_len`

```
    max_len = 2000
    min_len = 100
    data = []
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)


## N

### `not`

```
        and os.path.exists(import_slt_path)
        and not generate_if_exists
    ):
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `numpy`

```
import pyarrow.parquet as pq
import numpy as np

```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)


## O

### `open`

```

    with open(import_slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)


## P

### `PARQUET`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH (FORMAT PARQUET);\n".format(table_name, copy_path)
        )
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `ParquetWriter`

```

    with pq.ParquetWriter(parquet_path, table.schema) as writer:
        writer.write_table(table)
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `parquet`

```
import pyarrow as pa
import pyarrow.parquet as pq
import numpy as np
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `parquet_dir`

```
def generate(generate_if_exists: bool, copy_dir: str):
    parquet_dir = "./test/data/parquet"
    import_slt_dir = "./test/sql/dml/import"
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `parquet_filename`

```
    table_name_err = "parquet_varchar_table_err"
    parquet_filename = "gen_varchar.parquet"
    parquet_filename1 = "gen_varchar1.parquet"
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `parquet_filename1`

```
    parquet_filename = "gen_varchar.parquet"
    parquet_filename1 = "gen_varchar1.parquet"
    parquet_path = parquet_dir + "/" + parquet_filename
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `parquet_path`

```
    parquet_filename1 = "gen_varchar1.parquet"
    parquet_path = parquet_dir + "/" + parquet_filename
    import_slt_path = import_slt_dir + "/test_i...
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `parquet_varchar_table`

```

    table_name = "parquet_varchar_table"
    table_name1 = "parquet_varchar_table1"
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `parquet_varchar_table1`

```
    table_name = "parquet_varchar_table"
    table_name1 = "parquet_varchar_table1"
    table_name_err = "parquet_varchar_table_err"
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `parquet_varchar_table_err`

```
    table_name1 = "parquet_varchar_table1"
    table_name_err = "parquet_varchar_table_err"
    parquet_filename = "gen_varchar.parquet"
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `parse_args`

```
    )
    args = parser.parse_args()
    generate(args.generate_if_exists, args.copy_dir)
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `parser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate parquet data for test")
    parser.add_argument(
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `path`

```
    parquet_filename1 = "gen_varchar1.parquet"
    parquet_path = parquet_dir + "/" + parquet_filename
    import_slt_path = import_slt_dir + "/test_i...
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `print`

```
    ):
        print(
            "File {} and {} already existed. Skip Generating.".format(
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `pyarrow`

```
import os
import pyarrow as pa
import pyarrow.parquet as pq
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)


## Q

### `query`

```

        slt_file.write("query I\n")
        slt_file.write("SELECT * FROM {};\n".format(table_name))
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)


## R

### `randint`

```
    for _ in range(row_n):
        len = np.random.randint(min_len, max_len)
        data.append("".join([chr(np.random.randint(32, 127)) for _ in ran...
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `random`

```
    for _ in range(row_n):
        len = np.random.randint(min_len, max_len)
        data.append("".join([chr(np.random.randint(32, 127)) for _ in ran...
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `range`

```
    data = []
    for _ in range(row_n):
        len = np.random.randint(min_len, max_len)
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `return`

```
        )
        return

```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `row_id`

```
        slt_file.write("----\n")
        for row_id in range(row_n):
            slt_file.write("{} {}\n".format(row_id, data[row_id]))
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `row_n`

```

    row_n = 10
    max_len = 2000
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)


## S

### `SELECT`

```
        slt_file.write("query I\n")
        slt_file.write("SELECT * FROM {};\n".format(table_name))
        slt_file.write("----\n")
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `Skip`

```
        print(
            "File {} and {} already existed. Skip Generating.".format(
                parquet_path, import_slt_path
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `schema`

```

    with pq.ParquetWriter(parquet_path, table.schema) as writer:
        writer.write_table(table)
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `slt`

```
    parquet_dir = "./test/data/parquet"
    import_slt_dir = "./test/sql/dml/import"

```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `slt_file`

```

    with open(import_slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `sql`

```
    parquet_dir = "./test/data/parquet"
    import_slt_dir = "./test/sql/dml/import"

```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `statement`

```
    with open(import_slt_path, "w") as slt_file:
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(t...
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `str`

```

def generate(generate_if_exists: bool, copy_dir: str):
    parquet_dir = "./test/data/parquet"
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `string`

```
    col1 = pa.array(range(row_n), type=pa.int32())
    col2 = pa.array(data, type=pa.string())
    table = pa.table({"c1": col1, "c2": col2})
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)


## T

### `TABLE`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `True`

```

    os.makedirs(parquet_dir, exist_ok=True)
    os.makedirs(import_slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `table`

```

    table_name = "parquet_varchar_table"
    table_name1 = "parquet_varchar_table1"
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `table_name`

```

    table_name = "parquet_varchar_table"
    table_name1 = "parquet_varchar_table1"
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `table_name1`

```
    table_name = "parquet_varchar_table"
    table_name1 = "parquet_varchar_table1"
    table_name_err = "parquet_varchar_table_err"
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `table_name_err`

```
    table_name1 = "parquet_varchar_table1"
    table_name_err = "parquet_varchar_table_err"
    parquet_filename = "gen_varchar.parquet"
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `test`

```
def generate(generate_if_exists: bool, copy_dir: str):
    parquet_dir = "./test/data/parquet"
    import_slt_dir = "./test/sql/dml/import"
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `test_data`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `test_import_gen_parquet_varchar`

```
    parquet_path = parquet_dir + "/" + parquet_filename
    import_slt_path = import_slt_dir + "/test_import_gen_parquet_varchar.slt"
    copy_path = ...
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `tmp`

```
    copy_path = copy_dir + "/" + parquet_filename
    copy_path1 = copy_dir + "/tmp/" + parquet_filename1

```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `type`

```

    col1 = pa.array(range(row_n), type=pa.int32())
    col2 = pa.array(data, type=pa.string())
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)


## V

### `VARCHAR`

```
        slt_file.write("statement ok\n")
        slt_file.write("CREATE TABLE {} (c1 INT, c2 VARCHAR);\n".format(table_name))
        slt_file.write("...
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `var`

```

    table_name = "parquet_varchar_table"
    table_name1 = "parquet_varchar_table1"
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)


## W

### `WITH`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH (FORMAT PARQUET);\n".format(table_name, copy_path)
        )
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `with`

```

    with pq.ParquetWriter(parquet_path, table.schema) as writer:
        writer.write_table(table)
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `write`

```

    with pq.ParquetWriter(parquet_path, table.schema) as writer:
        writer.write_table(table)
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `write_table`

```
    with pq.ParquetWriter(parquet_path, table.schema) as writer:
        writer.write_table(table)

```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)

### `writer`

```

    with pq.ParquetWriter(parquet_path, table.schema) as writer:
        writer.write_table(table)
```

[↑ Back to docs](generate_varchar_parquet_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
