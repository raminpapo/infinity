# Keywords Index: generate_tensor_array_parquet.py

**Source:** `tools/generate_tensor_array_parquet.py`
**Total Keywords:** 117

---


## A

### `ArgumentParser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate parquet data for test")
    parser.add_argument(
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `add_argument`

```
    parser = argparse.ArgumentParser(description="Generate parquet data for test")
    parser.add_argument(
        "-g",
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `already`

```
        print(
            "File {} and {} already existed. Skip Generating.".format(
                parquet_path, import_slt_path
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `and`

```
        os.path.exists(parquet_path)
        and os.path.exists(import_slt_path)
        and not generate_if_exists
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `append`

```
            for _ in range(embedding_num):
                tensor.append(
                    [int(np.random.uniform(min_x, max_x)) for _ in range(dim...
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `argparse`

```
import argparse
import os
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `args`

```
    )
    args = parser.parse_args()
    generate(args.generate_if_exists, args.copy_dir)
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `array`

```

    table_name = "parquet_tensor_array_table"
    table_name1 = "parquet_tensor_array_table1"
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)


## B

### `bool`

```

def generate(generate_if_exists: bool, copy_dir: str):
    parquet_dir = "./test/data/parquet"
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)


## C

### `COPY`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH (FORMAT PARQUET);\n".format(table_name, copy_path)
        )
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `CREATE`

```
        slt_file.write(
            "CREATE TABLE {} (c1 INT, c2 TENSORARRAY(INT, {}));\n".format(
                table_name, dim
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `col1`

```

    col1 = pa.array(range(row_n), type=pa.int32())
    col2 = pa.array(data, type=pa.list_(pa.list_(pa.list_(pa.int32(), dim))))
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `col2`

```
    col1 = pa.array(range(row_n), type=pa.int32())
    col2 = pa.array(data, type=pa.list_(pa.list_(pa.list_(pa.int32(), dim))))
    table = pa.table(...
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `copy`

```

def generate(generate_if_exists: bool, copy_dir: str):
    parquet_dir = "./test/data/parquet"
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `copy_dir`

```

def generate(generate_if_exists: bool, copy_dir: str):
    parquet_dir = "./test/data/parquet"
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `copy_path`

```
    import_slt_path = import_slt_dir + "/test_import_gen_parquet_tensor_array.slt"
    copy_path = copy_dir + "/" + parquet_filename
    copy_path1 = ...
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `copy_path1`

```
    copy_path = copy_dir + "/" + parquet_filename
    copy_path1 = copy_dir + "/tmp/" + parquet_filename1

```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)


## D

### `DROP`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `data`

```
def generate(generate_if_exists: bool, copy_dir: str):
    parquet_dir = "./test/data/parquet"
    import_slt_dir = "./test/sql/dml/import"
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `def`

```

def generate(generate_if_exists: bool, copy_dir: str):
    parquet_dir = "./test/data/parquet"
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `default`

```
        type=bool,
        default=False,
        dest="generate_if_exists",
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `description`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate parquet data for test")
    parser.add_argument(
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `dest`

```
        default=False,
        dest="generate_if_exists",
    )
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `dim`

```
    row_n = 10
    dim = 5
    tensor_num_min = 1
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `dml`

```
    parquet_dir = "./test/data/parquet"
    import_slt_dir = "./test/sql/dml/import"

```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)


## E

### `EXISTS`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `embedding_num`

```
    tensor_num_max = 5
    embedding_num_min = 1
    embedding_num_max = 5
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `embedding_num_max`

```
    embedding_num_min = 1
    embedding_num_max = 5
    min_x = 0
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `embedding_num_min`

```
    tensor_num_max = 5
    embedding_num_min = 1
    embedding_num_max = 5
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `error`

```

        slt_file.write("statement error\n")
        slt_file.write(
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `exist_ok`

```

    os.makedirs(parquet_dir, exist_ok=True)
    os.makedirs(import_slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `existed`

```
        print(
            "File {} and {} already existed. Skip Generating.".format(
                parquet_path, import_slt_path
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `exists`

```

def generate(generate_if_exists: bool, copy_dir: str):
    parquet_dir = "./test/data/parquet"
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)


## F

### `FORMAT`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH (FORMAT PARQUET);\n".format(table_name, copy_path)
        )
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `FROM`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH (FORMAT PARQUET);\n".format(table_name, copy_path)
        )
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `False`

```
        type=bool,
        default=False,
        dest="generate_if_exists",
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `File`

```
        print(
            "File {} and {} already existed. Skip Generating.".format(
                parquet_path, import_slt_path
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `for`

```
        print(
            "File {} and {} already existed. Skip Generating.".format(
                parquet_path, import_slt_path
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `format`

```
        print(
            "File {} and {} already existed. Skip Generating.".format(
                parquet_path, import_slt_path
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)


## G

### `Generate`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate parquet data for test")
    parser.add_argument(
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `Generating`

```
        print(
            "File {} and {} already existed. Skip Generating.".format(
                parquet_path, import_slt_path
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `gen_tensor_array`

```
    table_name_err = "parquet_tensor_array_table_err"
    parquet_filename = "gen_tensor_array.parquet"
    parquet_filename1 = "gen_tensor_array1.par...
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `gen_tensor_array1`

```
    parquet_filename = "gen_tensor_array.parquet"
    parquet_filename1 = "gen_tensor_array1.parquet"
    parquet_path = parquet_dir + "/" + parquet_f...
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `generate`

```

def generate(generate_if_exists: bool, copy_dir: str):
    parquet_dir = "./test/data/parquet"
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `generate_if_exists`

```

def generate(generate_if_exists: bool, copy_dir: str):
    parquet_dir = "./test/data/parquet"
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)


## I

### `INT`

```
        slt_file.write(
            "CREATE TABLE {} (c1 INT, c2 TENSORARRAY(INT, {}));\n".format(
                table_name, dim
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `import`

```
import argparse
import os
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `import_slt_dir`

```
    parquet_dir = "./test/data/parquet"
    import_slt_dir = "./test/sql/dml/import"

```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `import_slt_path`

```
    parquet_path = parquet_dir + "/" + parquet_filename
    import_slt_path = import_slt_dir + "/test_import_gen_parquet_tensor_array.slt"
    copy_pa...
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `incompactible`

```

        # import with incompactible schema
        slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `infinity`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `int`

```
    ):
        print(
            "File {} and {} already existed. Skip Generating.".format(
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `int32`

```

    col1 = pa.array(range(row_n), type=pa.int32())
    col2 = pa.array(data, type=pa.list_(pa.list_(pa.list_(pa.int32(), dim))))
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)


## L

### `len`

```
    table_name_err = "parquet_tensor_array_table_err"
    parquet_filename = "gen_tensor_array.parquet"
    parquet_filename1 = "gen_tensor_array1.par...
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `list_`

```
    col1 = pa.array(range(row_n), type=pa.int32())
    col2 = pa.array(data, type=pa.list_(pa.list_(pa.list_(pa.int32(), dim))))
    table = pa.table(...
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)


## M

### `makedirs`

```

    os.makedirs(parquet_dir, exist_ok=True)
    os.makedirs(import_slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `max_x`

```
    min_x = 0
    max_x = 100
    data = []
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `min_x`

```
    embedding_num_max = 5
    min_x = 0
    max_x = 100
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)


## N

### `not`

```
        and os.path.exists(import_slt_path)
        and not generate_if_exists
    ):
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `numpy`

```
import pyarrow.parquet as pq
import numpy as np

```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)


## O

### `open`

```
    # print(t)
    with open(import_slt_path, "w") as slt_file:

```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)


## P

### `PARQUET`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH (FORMAT PARQUET);\n".format(table_name, copy_path)
        )
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `ParquetWriter`

```

    with pq.ParquetWriter(parquet_path, table.schema) as writer:
        writer.write_table(table)
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `parquet`

```
import pyarrow as pa
import pyarrow.parquet as pq
import numpy as np
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `parquet_dir`

```
def generate(generate_if_exists: bool, copy_dir: str):
    parquet_dir = "./test/data/parquet"
    import_slt_dir = "./test/sql/dml/import"
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `parquet_filename`

```
    table_name_err = "parquet_tensor_array_table_err"
    parquet_filename = "gen_tensor_array.parquet"
    parquet_filename1 = "gen_tensor_array1.par...
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `parquet_filename1`

```
    parquet_filename = "gen_tensor_array.parquet"
    parquet_filename1 = "gen_tensor_array1.parquet"
    parquet_path = parquet_dir + "/" + parquet_f...
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `parquet_path`

```
    parquet_filename1 = "gen_tensor_array1.parquet"
    parquet_path = parquet_dir + "/" + parquet_filename
    import_slt_path = import_slt_dir + "/t...
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `parquet_tensor_array_table`

```

    table_name = "parquet_tensor_array_table"
    table_name1 = "parquet_tensor_array_table1"
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `parquet_tensor_array_table1`

```
    table_name = "parquet_tensor_array_table"
    table_name1 = "parquet_tensor_array_table1"
    table_name_err = "parquet_tensor_array_table_err"
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `parquet_tensor_array_table_err`

```
    table_name1 = "parquet_tensor_array_table1"
    table_name_err = "parquet_tensor_array_table_err"
    parquet_filename = "gen_tensor_array.parquet...
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `parse_args`

```
    )
    args = parser.parse_args()
    generate(args.generate_if_exists, args.copy_dir)
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `parser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate parquet data for test")
    parser.add_argument(
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `path`

```
    parquet_filename1 = "gen_tensor_array1.parquet"
    parquet_path = parquet_dir + "/" + parquet_filename
    import_slt_path = import_slt_dir + "/t...
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `print`

```
    ):
        print(
            "File {} and {} already existed. Skip Generating.".format(
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `pyarrow`

```
import os
import pyarrow as pa
import pyarrow.parquet as pq
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)


## Q

### `query`

```

        def write_query():
            for row_id in range(row_n):
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)


## R

### `randint`

```
    for _ in range(row_n):
        tensor_num = np.random.randint(tensor_num_min, tensor_num_max)
        tensor_array = []
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `random`

```
    for _ in range(row_n):
        tensor_num = np.random.randint(tensor_num_min, tensor_num_max)
        tensor_array = []
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `range`

```
    data = []
    for _ in range(row_n):
        tensor_num = np.random.randint(tensor_num_min, tensor_num_max)
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `read_table`

```

    # t = pq.read_table(parquet_path)
    # print(t)
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `return`

```
        )
        return

```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `row_id`

```
        def write_query():
            for row_id in range(row_n):
                slt_file.write("{} [".format(row_id))
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `row_n`

```

    row_n = 10
    dim = 5
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)


## S

### `SELECT`

```
        slt_file.write("query I\n")
        slt_file.write("SELECT * FROM {};\n".format(table_name))
        slt_file.write("----\n")
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `Skip`

```
        print(
            "File {} and {} already existed. Skip Generating.".format(
                parquet_path, import_slt_path
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `schema`

```

    with pq.ParquetWriter(parquet_path, table.schema) as writer:
        writer.write_table(table)
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `slt`

```
    parquet_dir = "./test/data/parquet"
    import_slt_dir = "./test/sql/dml/import"

```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `slt_file`

```
    # print(t)
    with open(import_slt_path, "w") as slt_file:

```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `sql`

```
    parquet_dir = "./test/data/parquet"
    import_slt_dir = "./test/sql/dml/import"

```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `statement`

```

        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `str`

```

def generate(generate_if_exists: bool, copy_dir: str):
    parquet_dir = "./test/data/parquet"
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)


## T

### `TABLE`

```
        slt_file.write("statement ok\n")
        slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        slt_file.write("\n")
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `TENSORARRAY`

```
        slt_file.write(
            "CREATE TABLE {} (c1 INT, c2 TENSORARRAY(INT, {}));\n".format(
                table_name, dim
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `True`

```

    os.makedirs(parquet_dir, exist_ok=True)
    os.makedirs(import_slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `table`

```

    table_name = "parquet_tensor_array_table"
    table_name1 = "parquet_tensor_array_table1"
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `table_name`

```

    table_name = "parquet_tensor_array_table"
    table_name1 = "parquet_tensor_array_table1"
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `table_name1`

```
    table_name = "parquet_tensor_array_table"
    table_name1 = "parquet_tensor_array_table1"
    table_name_err = "parquet_tensor_array_table_err"
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `table_name_err`

```
    table_name1 = "parquet_tensor_array_table1"
    table_name_err = "parquet_tensor_array_table_err"
    parquet_filename = "gen_tensor_array.parquet...
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `tensor`

```

    table_name = "parquet_tensor_array_table"
    table_name1 = "parquet_tensor_array_table1"
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `tensor_array`

```

    table_name = "parquet_tensor_array_table"
    table_name1 = "parquet_tensor_array_table1"
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `tensor_num`

```
    dim = 5
    tensor_num_min = 1
    tensor_num_max = 5
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `tensor_num_max`

```
    tensor_num_min = 1
    tensor_num_max = 5
    embedding_num_min = 1
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `tensor_num_min`

```
    dim = 5
    tensor_num_min = 1
    tensor_num_max = 5
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `test`

```
def generate(generate_if_exists: bool, copy_dir: str):
    parquet_dir = "./test/data/parquet"
    import_slt_dir = "./test/sql/dml/import"
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `test_data`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `test_import_gen_parquet_tensor_array`

```
    parquet_path = parquet_dir + "/" + parquet_filename
    import_slt_path = import_slt_dir + "/test_import_gen_parquet_tensor_array.slt"
    copy_pa...
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `tmp`

```
    copy_path = copy_dir + "/" + parquet_filename
    copy_path1 = copy_dir + "/tmp/" + parquet_filename1

```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `type`

```

    col1 = pa.array(range(row_n), type=pa.int32())
    col2 = pa.array(data, type=pa.list_(pa.list_(pa.list_(pa.int32(), dim))))
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)


## U

### `uniform`

```
                tensor.append(
                    [int(np.random.uniform(min_x, max_x)) for _ in range(dim)]
                )
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)


## V

### `var`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)


## W

### `WITH`

```
        slt_file.write(
            "COPY {} FROM '{}' WITH (FORMAT PARQUET);\n".format(table_name, copy_path)
        )
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `with`

```

    with pq.ParquetWriter(parquet_path, table.schema) as writer:
        writer.write_table(table)
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `write`

```

    with pq.ParquetWriter(parquet_path, table.schema) as writer:
        writer.write_table(table)
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `write_query`

```

        def write_query():
            for row_id in range(row_n):
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `write_table`

```
    with pq.ParquetWriter(parquet_path, table.schema) as writer:
        writer.write_table(table)

```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)

### `writer`

```

    with pq.ParquetWriter(parquet_path, table.schema) as writer:
        writer.write_table(table)
```

[↑ Back to docs](generate_tensor_array_parquet_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
