# Keywords Index: generate_big_sparse.py

**Source:** `tools/generate_big_sparse.py`
**Total Keywords:** 135

---


## A

### `ALTER`

```
        bmp_knn_slt_file.write(
            "ALTER {} ON {} WITH (bp_reorder, topk = {});\n".format(
                index_name, table_name, topk
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `ArgumentParser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate fvecs data for test")
    parser.add_argument(
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `add_argument`

```
    parser = argparse.ArgumentParser(description="Generate fvecs data for test")
    parser.add_argument(
        "-g",
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `alpha`

```
            bmp_knn_slt_file.write(
                "SELECT c1 FROM {} SEARCH MATCH SPARSE (c2, [{}], 'ip', {}) WITH (alpha = 1.0, beta = 1.0);\n".for...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `already`

```
        print(
            "File {} and {} and {} and {} already existed. Skip Generating.".format(
                csv_path, import_slt_path, insert_...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `and`

```
        os.path.exists(csv_path)
        and os.path.exists(import_slt_path)
        and os.path.exists(insert_slt_path)
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `argparse`

```

import argparse
import os
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `args`

```
    )
    args = parser.parse_args()
    generate(args.generate_if_exists, args.copy_dir)
```

[↑ Back to docs](generate_big_sparse_py_docs.md)


## B

### `Bmp`

```
        bmp_knn_slt_file.write(
            "CREATE INDEX {} ON {} (c2) USING Bmp WITH (block_size = 8, compress_type = compress);\n".format(
        ...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `beta`

```
            bmp_knn_slt_file.write(
                "SELECT c1 FROM {} SEARCH MATCH SPARSE (c2, [{}], 'ip', {}) WITH (alpha = 1.0, beta = 1.0);\n".for...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `big_sparse`

```
# generate 'test/sql/dml/import/test_import_big_sparse.slt' & 'test/sql/dml/import/test_insert_big_sparse.slt' & 'test/sql/dql/knn/sparse/test_knn_spa...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `big_sparse_table`

```

    table_name = "big_sparse_table"
    csv_filename = "big_sparse.csv"
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `block_size`

```
        bmp_knn_slt_file.write(
            "CREATE INDEX {} ON {} (c2) USING Bmp WITH (block_size = 8, compress_type = compress);\n".format(
        ...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `bmp_index`

```

    index_name = "bmp_index"
    topk = 3
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `bmp_knn_slt_file`

```

    with open(bmp_knn_slt_path, "w") as bmp_knn_slt_file:
        bmp_knn_slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `bmp_knn_slt_path`

```
    insert_slt_path = insert_slt_dir + "/test_insert_big_sparse.slt"
    bmp_knn_slt_path = knn_slt_dir + "/test_knn_sparse_bmp_big.slt"
    copy_path...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `bool`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 10000
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `bp_reorder`

```
        bmp_knn_slt_file.write(
            "ALTER {} ON {} WITH (bp_reorder, topk = {});\n".format(
                index_name, table_name, topk
```

[↑ Back to docs](generate_big_sparse_py_docs.md)


## C

### `COPY`

```
        import_slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV);\n".format(table_name, copy_path)
        )
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `CREATE`

```
        import_slt_file.write(
            "CREATE TABLE {} ( c1 INT, c2 SPARSE(FLOAT, {}) WITH (SORTED));\n".format(
                table_name, max_...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `CSV`

```
        import_slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV);\n".format(table_name, copy_path)
        )
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `compress`

```
        bmp_knn_slt_file.write(
            "CREATE INDEX {} ON {} (c2) USING Bmp WITH (block_size = 8, compress_type = compress);\n".format(
        ...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `compress_type`

```
        bmp_knn_slt_file.write(
            "CREATE INDEX {} ON {} (c2) USING Bmp WITH (block_size = 8, compress_type = compress);\n".format(
        ...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `copy`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 10000
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `copy_dir`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 10000
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `copy_path`

```
    bmp_knn_slt_path = knn_slt_dir + "/test_knn_sparse_bmp_big.slt"
    copy_path = copy_dir + "/" + csv_filename

```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `csv`

```
# generate 'test/sql/dml/import/test_import_big_sparse.slt' & 'test/sql/dml/import/test_insert_big_sparse.slt' & 'test/sql/dql/knn/sparse/test_knn_spa...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `csv_dir`

```

    csv_dir = "./test/data/csv/test_sparse"
    import_slt_dir = "./test/sql/dml/import"
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `csv_file`

```
    table_name = "big_sparse_table"
    csv_filename = "big_sparse.csv"
    csv_path = csv_dir + "/" + csv_filename
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `csv_filename`

```
    table_name = "big_sparse_table"
    csv_filename = "big_sparse.csv"
    csv_path = csv_dir + "/" + csv_filename
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `csv_path`

```
    csv_filename = "big_sparse.csv"
    csv_path = csv_dir + "/" + csv_filename
    import_slt_path = import_slt_dir + "/test_import_big_sparse.slt"
```

[↑ Back to docs](generate_big_sparse_py_docs.md)


## D

### `DELIMITER`

```
        import_slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV);\n".format(table_name, copy_path)
        )
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `DROP`

```
        import_slt_file.write("statement ok\n")
        import_slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        import_slt_file...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `data`

```
# generate 'test/sql/dml/import/test_import_big_sparse.slt' & 'test/sql/dml/import/test_insert_big_sparse.slt' & 'test/sql/dql/knn/sparse/test_knn_spa...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `def`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 10000
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `default`

```
        type=bool,
        default=False,
        dest="generate_if_exists",
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `description`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate fvecs data for test")
    parser.add_argument(
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `dest`

```
        default=False,
        dest="generate_if_exists",
    )
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `dml`

```
# generate 'test/sql/dml/import/test_import_big_sparse.slt' & 'test/sql/dml/import/test_insert_big_sparse.slt' & 'test/sql/dql/knn/sparse/test_knn_spa...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `dql`

```
# generate 'test/sql/dml/import/test_import_big_sparse.slt' & 'test/sql/dml/import/test_insert_big_sparse.slt' & 'test/sql/dql/knn/sparse/test_knn_spa...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)


## E

### `EXISTS`

```
        import_slt_file.write("statement ok\n")
        import_slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        import_slt_file...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `end`

```
        for row_id in range(row_n):
            start, end = indptr[row_id], indptr[row_id + 1]

```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `exist_ok`

```

    os.makedirs(csv_dir, exist_ok=True)
    os.makedirs(import_slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `existed`

```
        print(
            "File {} and {} and {} and {} already existed. Skip Generating.".format(
                csv_path, import_slt_path, insert_...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `exists`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 10000
```

[↑ Back to docs](generate_big_sparse_py_docs.md)


## F

### `FLOAT`

```
        import_slt_file.write(
            "CREATE TABLE {} ( c1 INT, c2 SPARSE(FLOAT, {}) WITH (SORTED));\n".format(
                table_name, max_...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `FORMAT`

```
        import_slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV);\n".format(table_name, copy_path)
        )
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `FROM`

```
        import_slt_file.write(
            "COPY {} FROM '{}' WITH ( DELIMITER ',', FORMAT CSV);\n".format(table_name, copy_path)
        )
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `False`

```
        type=bool,
        default=False,
        dest="generate_if_exists",
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `File`

```
        print(
            "File {} and {} and {} and {} already existed. Skip Generating.".format(
                csv_path, import_slt_path, insert_...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `find_topk`

```
            )
            res = find_topk(
                indptr, indices, data, topk, qindices[start:end], qdata[start:end]
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `for`

```
from generate_util.generate_sparse_data import *
from generate_util.format_data import sparse_format_float

```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `format`

```
from generate_util.generate_sparse_data import *
from generate_util.format_data import sparse_format_float

```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `format_data`

```
from generate_util.generate_sparse_data import *
from generate_util.format_data import sparse_format_float

```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `from`

```
import os
from generate_util.generate_sparse_data import *
from generate_util.format_data import sparse_format_float
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `fvecs`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate fvecs data for test")
    parser.add_argument(
```

[↑ Back to docs](generate_big_sparse_py_docs.md)


## G

### `Generate`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate fvecs data for test")
    parser.add_argument(
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `Generating`

```
        print(
            "File {} and {} and {} and {} already existed. Skip Generating.".format(
                csv_path, import_slt_path, insert_...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `generate`

```
# generate 'test/sql/dml/import/test_import_big_sparse.slt' & 'test/sql/dml/import/test_insert_big_sparse.slt' & 'test/sql/dql/knn/sparse/test_knn_spa...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `generate_if_exists`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 10000
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `generate_sparse_data`

```
import os
from generate_util.generate_sparse_data import *
from generate_util.format_data import sparse_format_float
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `generate_util`

```
import os
from generate_util.generate_sparse_data import *
from generate_util.format_data import sparse_format_float
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `genrate`

```
# generate 'test/sql/dml/import/test_import_big_sparse.slt' & 'test/sql/dml/import/test_insert_big_sparse.slt' & 'test/sql/dql/knn/sparse/test_knn_spa...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)


## I

### `INDEX`

```
        bmp_knn_slt_file.write(
            "CREATE INDEX {} ON {} (c2) USING Bmp WITH (block_size = 8, compress_type = compress);\n".format(
        ...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `INSERT`

```
            insert_slt_file.write("statement ok\n")
            insert_slt_file.write("INSERT INTO {} VALUES\n".format(table_name))
            for j ...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `INT`

```
        import_slt_file.write(
            "CREATE TABLE {} ( c1 INT, c2 SPARSE(FLOAT, {}) WITH (SORTED));\n".format(
                table_name, max_...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `INTO`

```
            insert_slt_file.write("statement ok\n")
            insert_slt_file.write("INSERT INTO {} VALUES\n".format(table_name))
            for j ...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `import`

```
# generate 'test/sql/dml/import/test_import_big_sparse.slt' & 'test/sql/dml/import/test_insert_big_sparse.slt' & 'test/sql/dql/knn/sparse/test_knn_spa...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `import_slt_dir`

```
    csv_dir = "./test/data/csv/test_sparse"
    import_slt_dir = "./test/sql/dml/import"
    insert_slt_dir = "./test/sql/dml/insert"
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `import_slt_file`

```

    with open(import_slt_path, "w") as import_slt_file, open(csv_path, "w") as csv_file:
        import_slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `import_slt_path`

```
    csv_path = csv_dir + "/" + csv_filename
    import_slt_path = import_slt_dir + "/test_import_big_sparse.slt"
    insert_slt_path = insert_slt_dir ...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `index_name`

```

    index_name = "bmp_index"
    topk = 3
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `indices`

```

    indptr, indices, data = generate_sparse_data(row_n, max_dim, sparsity)

```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `indptr`

```

    indptr, indices, data = generate_sparse_data(row_n, max_dim, sparsity)

```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `infinity`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `insert`

```
# generate 'test/sql/dml/import/test_import_big_sparse.slt' & 'test/sql/dml/import/test_insert_big_sparse.slt' & 'test/sql/dql/knn/sparse/test_knn_spa...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `insert_batch`

```

    insert_batch = 10

```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `insert_slt_dir`

```
    import_slt_dir = "./test/sql/dml/import"
    insert_slt_dir = "./test/sql/dml/insert"
    knn_slt_dir = "./test/sql/dql/knn/sparse"
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `insert_slt_file`

```

    with open(insert_slt_path, "w") as insert_slt_file:
        insert_slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `insert_slt_path`

```
    import_slt_path = import_slt_dir + "/test_import_big_sparse.slt"
    insert_slt_path = insert_slt_dir + "/test_insert_big_sparse.slt"
    bmp_knn_...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)


## J

### `join`

```
                    table_name,
                    ",".join(
                        [
```

[↑ Back to docs](generate_big_sparse_py_docs.md)


## K

### `knn`

```
# generate 'test/sql/dml/import/test_import_big_sparse.slt' & 'test/sql/dml/import/test_insert_big_sparse.slt' & 'test/sql/dql/knn/sparse/test_knn_spa...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `knn_slt_dir`

```
    insert_slt_dir = "./test/sql/dml/insert"
    knn_slt_dir = "./test/sql/dql/knn/sparse"

```

[↑ Back to docs](generate_big_sparse_py_docs.md)


## M

### `MATCH`

```
            bmp_knn_slt_file.write(
                "SELECT c1 FROM {} SEARCH MATCH SPARSE (c2, [{}], 'ip', {}) WITH (alpha = 1.0, beta = 1.0);\n".for...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `makedirs`

```

    os.makedirs(csv_dir, exist_ok=True)
    os.makedirs(import_slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `max_dim`

```
    row_n = 10000
    max_dim = 30000
    sparsity = 0.01
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `min`

```
            insert_slt_file.write("INSERT INTO {} VALUES\n".format(table_name))
            for j in range(i, min(i + insert_batch, row_n)):
         ...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)


## N

### `not`

```
        and os.path.exists(bmp_knn_slt_path)
        and not generate_if_exists
    ):
```

[↑ Back to docs](generate_big_sparse_py_docs.md)


## O

### `open`

```

    with open(import_slt_path, "w") as import_slt_file, open(csv_path, "w") as csv_file:
        import_slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_big_sparse_py_docs.md)


## P

### `parse_args`

```
    )
    args = parser.parse_args()
    generate(args.generate_if_exists, args.copy_dir)
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `parser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate fvecs data for test")
    parser.add_argument(
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `path`

```
    csv_filename = "big_sparse.csv"
    csv_path = csv_dir + "/" + csv_filename
    import_slt_path = import_slt_dir + "/test_import_big_sparse.slt"
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `print`

```
    ):
        print(
            "File {} and {} and {} and {} already existed. Skip Generating.".format(
```

[↑ Back to docs](generate_big_sparse_py_docs.md)


## Q

### `qdata`

```
    qsparsity = 0.005
    qindptr, qindices, qdata = generate_sparse_data(query_n, max_dim, qsparsity)

```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `qindices`

```
    qsparsity = 0.005
    qindptr, qindices, qdata = generate_sparse_data(query_n, max_dim, qsparsity)

```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `qindptr`

```
    qsparsity = 0.005
    qindptr, qindices, qdata = generate_sparse_data(query_n, max_dim, qsparsity)

```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `qsparsity`

```
    query_n = 10
    qsparsity = 0.005
    qindptr, qindices, qdata = generate_sparse_data(query_n, max_dim, qsparsity)
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `query`

```

        import_slt_file.write("query I\n")
        import_slt_file.write("SELECT * FROM {};\n".format(table_name))
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `query_n`

```
    topk = 3
    query_n = 10
    qsparsity = 0.005
```

[↑ Back to docs](generate_big_sparse_py_docs.md)


## R

### `range`

```
        import_slt_file.write("----\n")
        for row_id in range(row_n):
            start, end = indptr[row_id], indptr[row_id + 1]
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `res`

```
        bmp_knn_slt_file.write(
            "CREATE INDEX {} ON {} (c2) USING Bmp WITH (block_size = 8, compress_type = compress);\n".format(
        ...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `return`

```
        )
        return

```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `row_id`

```
        import_slt_file.write("----\n")
        for row_id in range(row_n):
            start, end = indptr[row_id], indptr[row_id + 1]
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `row_n`

```
def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 10000
    max_dim = 30000
```

[↑ Back to docs](generate_big_sparse_py_docs.md)


## S

### `SEARCH`

```
            bmp_knn_slt_file.write(
                "SELECT c1 FROM {} SEARCH MATCH SPARSE (c2, [{}], 'ip', {}) WITH (alpha = 1.0, beta = 1.0);\n".for...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `SELECT`

```
        import_slt_file.write("query I\n")
        import_slt_file.write("SELECT * FROM {};\n".format(table_name))
        import_slt_file.write("----...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `SORTED`

```
        import_slt_file.write(
            "CREATE TABLE {} ( c1 INT, c2 SPARSE(FLOAT, {}) WITH (SORTED));\n".format(
                table_name, max_...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `SPARSE`

```
        import_slt_file.write(
            "CREATE TABLE {} ( c1 INT, c2 SPARSE(FLOAT, {}) WITH (SORTED));\n".format(
                table_name, max_...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `Skip`

```
        print(
            "File {} and {} and {} and {} already existed. Skip Generating.".format(
                csv_path, import_slt_path, insert_...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `slt`

```
# generate 'test/sql/dml/import/test_import_big_sparse.slt' & 'test/sql/dml/import/test_insert_big_sparse.slt' & 'test/sql/dql/knn/sparse/test_knn_spa...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `sparse`

```
# generate 'test/sql/dml/import/test_import_big_sparse.slt' & 'test/sql/dml/import/test_insert_big_sparse.slt' & 'test/sql/dql/knn/sparse/test_knn_spa...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `sparse_format_float`

```
from generate_util.generate_sparse_data import *
from generate_util.format_data import sparse_format_float

```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `sparsity`

```
    max_dim = 30000
    sparsity = 0.01

```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `sql`

```
# generate 'test/sql/dml/import/test_import_big_sparse.slt' & 'test/sql/dml/import/test_insert_big_sparse.slt' & 'test/sql/dql/knn/sparse/test_knn_spa...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `start`

```
        for row_id in range(row_n):
            start, end = indptr[row_id], indptr[row_id + 1]

```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `statement`

```
    with open(import_slt_path, "w") as import_slt_file, open(csv_path, "w") as csv_file:
        import_slt_file.write("statement ok\n")
        impor...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `str`

```

def generate(generate_if_exists: bool, copy_dir: str):
    row_n = 10000
```

[↑ Back to docs](generate_big_sparse_py_docs.md)


## T

### `TABLE`

```
        import_slt_file.write("statement ok\n")
        import_slt_file.write("DROP TABLE IF EXISTS {};\n".format(table_name))
        import_slt_file...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `True`

```

    os.makedirs(csv_dir, exist_ok=True)
    os.makedirs(import_slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `table_name`

```

    table_name = "big_sparse_table"
    csv_filename = "big_sparse.csv"
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `test`

```
# generate 'test/sql/dml/import/test_import_big_sparse.slt' & 'test/sql/dml/import/test_insert_big_sparse.slt' & 'test/sql/dql/knn/sparse/test_knn_spa...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `test_data`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `test_import_big_sparse`

```
# generate 'test/sql/dml/import/test_import_big_sparse.slt' & 'test/sql/dml/import/test_insert_big_sparse.slt' & 'test/sql/dql/knn/sparse/test_knn_spa...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `test_insert_big_sparse`

```
# generate 'test/sql/dml/import/test_import_big_sparse.slt' & 'test/sql/dml/import/test_insert_big_sparse.slt' & 'test/sql/dql/knn/sparse/test_knn_spa...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `test_knn_sparse_bmp_big`

```
# generate 'test/sql/dml/import/test_import_big_sparse.slt' & 'test/sql/dml/import/test_insert_big_sparse.slt' & 'test/sql/dql/knn/sparse/test_knn_spa...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `test_sparse`

```
# generate 'test/sql/dml/import/test_import_big_sparse.slt' & 'test/sql/dml/import/test_insert_big_sparse.slt' & 'test/sql/dql/knn/sparse/test_knn_spa...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `topk`

```
    index_name = "bmp_index"
    topk = 3
    query_n = 10
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `type`

```
        bmp_knn_slt_file.write(
            "CREATE INDEX {} ON {} (c2) USING Bmp WITH (block_size = 8, compress_type = compress);\n".format(
        ...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)


## U

### `USING`

```
        bmp_knn_slt_file.write(
            "CREATE INDEX {} ON {} (c2) USING Bmp WITH (block_size = 8, compress_type = compress);\n".format(
        ...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)


## V

### `VALUES`

```
            insert_slt_file.write("statement ok\n")
            insert_slt_file.write("INSERT INTO {} VALUES\n".format(table_name))
            for j ...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `var`

```
        type=str,
        default="/var/infinity/test_data",
        dest="copy_dir",
```

[↑ Back to docs](generate_big_sparse_py_docs.md)


## W

### `WITH`

```
        import_slt_file.write(
            "CREATE TABLE {} ( c1 INT, c2 SPARSE(FLOAT, {}) WITH (SORTED));\n".format(
                table_name, max_...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `with`

```

    with open(import_slt_path, "w") as import_slt_file, open(csv_path, "w") as csv_file:
        import_slt_file.write("statement ok\n")
```

[↑ Back to docs](generate_big_sparse_py_docs.md)

### `write`

```
    with open(import_slt_path, "w") as import_slt_file, open(csv_path, "w") as csv_file:
        import_slt_file.write("statement ok\n")
        impor...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)


## Z

### `zip`

```
                            "{}:{}".format(i, d) # sparse_format_float(d)
                            for (i, d) in zip(qindices[start:end], qdata[sta...
```

[↑ Back to docs](generate_big_sparse_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
