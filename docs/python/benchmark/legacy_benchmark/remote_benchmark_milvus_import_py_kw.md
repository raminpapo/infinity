# Keywords Index: remote_benchmark_milvus_import.py

**Source:** `python/benchmark/legacy_benchmark/remote_benchmark_milvus_import.py`
**Total Keywords:** 133

---


## A

### `ArgumentParser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Benchmark Infinity")
    parser.add_argument(
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `add_argument`

```
    parser = argparse.ArgumentParser(description="Benchmark Infinity")
    parser.add_argument(
        "-d",
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `add_field`

```
    )
    schema.add_field(field_name="id", datatype=DataType.INT64, is_primary=True)
    schema.add_field(field_name="vector", datatype=DataType.SPAR...
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `add_index`

```
    index_params = client.prepare_index_params()
    #index_params.add_index(
    #    field_name="id",
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `append`

```
        for i,j in zip(indices, values):
            sparse_embedding.append((i, j))

```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `argparse`

```
import argparse
import os
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `args`

```

    args = parser.parse_args()

```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `assert`

```

    assert os.path.exists(import_path)
    start = time.time()
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `auto_id`

```
    schema = MilvusClient.create_schema(
        auto_id=False,
        enable_dynamic_field=True,
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)


## B

### `Benchmark`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Benchmark Infinity")
    parser.add_argument(
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `base_full`

```
    elif data_set == "splade_full":
        import_path = data_dir + "/base_full.csr"
    else:
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `base_small`

```
    if data_set == "splade_small":
        import_path = data_dir + "/base_small.csr"
    elif data_set == "splade_1M":
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `benchmark`

```
    current_path = os.getcwd()
    data_dir = current_path + "/test/data/benchmark/splade"
    print(f"Data Dir: {data_dir}")
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `block_size`

```
    data_set: str,
    block_size: int,
    compress: bool,
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `bool`

```
    block_size: int,
    compress: bool,
    opt_topk: int,
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `bp_reorder`

```
    opt_topk: int,
    bp_reorder: bool,
    remote: bool,
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)


## C

### `Currently`

```
        index_type="SPARSE_WAND", # the type of index to be created. set to `SPARSE_INVERTED_INDEX` or `SPARSE_WAND`.
        metric_type="IP", # the ...
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `clear`

```
            )
            vectors.clear()
            print(data_id)
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `client`

```
    if remote:
        client = MilvusClient(
            uri="http://localhost:19530",
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `close`

```
    print(f"Import splade cost time: {dur} s")
    client.close()

```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `collection_name`

```

    if client.has_collection(collection_name="splade_benchmark_collection"):
        client.drop_collection(collection_name="splade_benchmark_collect...
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `compress`

```
    block_size: int,
    compress: bool,
    opt_topk: int,
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `connections`

```
from pymilvus import MilvusClient, DataType
from pymilvus import connections, db

```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `cost`

```
    dur = end - start
    print(f"Import splade cost time: {dur} s")
    client.close()
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `count`

```
    vectors = []
    count = 0
    for data_id in range(data_mat.nrow):
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `create_collection`

```

    client.create_collection(
        collection_name="splade_benchmark_collection",
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `create_schema`

```

    schema = MilvusClient.create_schema(
        auto_id=False,
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `created`

```
        index_name="sparse_inverted_index",
        index_type="SPARSE_WAND", # the type of index to be created. set to `SPARSE_INVERTED_INDEX` or `SP...
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `csr`

```

from utils import SparseMatrix, csr_read_all

```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `csr_read_all`

```

from utils import SparseMatrix, csr_read_all

```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `current_path`

```
):
    current_path = os.getcwd()
    data_dir = current_path + "/test/data/benchmark/splade"
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)


## D

### `Data`

```

from pymilvus import MilvusClient, DataType
from pymilvus import connections, db
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `DataType`

```

from pymilvus import MilvusClient, DataType
from pymilvus import connections, db
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `Dir`

```
    data_dir = current_path + "/test/data/benchmark/splade"
    print(f"Data Dir: {data_dir}")

```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `data`

```

def import_data(
    data_set: str,
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `data_dir`

```
    current_path = os.getcwd()
    data_dir = current_path + "/test/data/benchmark/splade"
    print(f"Data Dir: {data_dir}")
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `data_id`

```
    count = 0
    for data_id in range(data_mat.nrow):
        indices, values = data_mat.at(data_id)
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `data_mat`

```

    data_mat = csr_read_all(import_path)

```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `data_set`

```
def import_data(
    data_set: str,
    block_size: int,
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `datatype`

```
        enable_dynamic_field=True,
        datatype=DataType.SPARSE_FLOAT_VECTOR,
    )
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `def`

```

def import_data(
    data_set: str,
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `default`

```
        type=str,
        default="splade_small",
        dest="data_set",
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `description`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Benchmark Infinity")
    parser.add_argument(
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `dest`

```
        default="splade_small",
        dest="data_set",
    )
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `drop_collection`

```
    if client.has_collection(collection_name="splade_benchmark_collection"):
        client.drop_collection(collection_name="splade_benchmark_collecti...
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `drop_ratio_build`

```
        metric_type="IP", # the metric type to be used for the index. Currently, only `IP` (Inner Product) is supported.
        params={"drop_ratio_b...
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `dropped`

```
        metric_type="IP", # the metric type to be used for the index. Currently, only `IP` (Inner Product) is supported.
        params={"drop_ratio_b...
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `dur`

```
        metric_type="IP", # the metric type to be used for the index. Currently, only `IP` (Inner Product) is supported.
        params={"drop_ratio_b...
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `during`

```
        metric_type="IP", # the metric type to be used for the index. Currently, only `IP` (Inner Product) is supported.
        params={"drop_ratio_b...
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)


## E

### `Exception`

```
    else:
        raise Exception("Invalid data set")
    print(f"File Path: {import_path}")
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `elif`

```
        import_path = data_dir + "/base_small.csr"
    elif data_set == "splade_1M":
        import_path = data_dir + "/base_1M.csr"
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `else`

```
        import_path = data_dir + "/base_full.csr"
    else:
        raise Exception("Invalid data set")
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `enable_dynamic_field`

```
        auto_id=False,
        enable_dynamic_field=True,
        datatype=DataType.SPARSE_FLOAT_VECTOR,
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `end`

```
        for i,j in zip(indices, values):
            sparse_embedding.append((i, j))

```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `exists`

```

    assert os.path.exists(import_path)
    start = time.time()
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)


## F

### `False`

```
    schema = MilvusClient.create_schema(
        auto_id=False,
        enable_dynamic_field=True,
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `File`

```
        raise Exception("Invalid data set")
    print(f"File Path: {import_path}")

```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `field_name`

```
    )
    schema.add_field(field_name="id", datatype=DataType.INT64, is_primary=True)
    schema.add_field(field_name="vector", datatype=DataType.SPAR...
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `for`

```
        index_type="SPARSE_WAND", # the type of index to be created. set to `SPARSE_INVERTED_INDEX` or `SPARSE_WAND`.
        metric_type="IP", # the ...
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `from`

```

from pymilvus import MilvusClient, DataType
from pymilvus import connections, db
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)


## G

### `getcwd`

```
):
    current_path = os.getcwd()
    data_dir = current_path + "/test/data/benchmark/splade"
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)


## H

### `has_collection`

```

    if client.has_collection(collection_name="splade_benchmark_collection"):
        client.drop_collection(collection_name="splade_benchmark_collect...
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `http`

```
        client = MilvusClient(
            uri="http://localhost:19530",
            token="root:Milvus"
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)


## I

### `INT64`

```
    )
    schema.add_field(field_name="id", datatype=DataType.INT64, is_primary=True)
    schema.add_field(field_name="vector", datatype=DataType.SPAR...
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `Import`

```
    dur = end - start
    print(f"Import splade cost time: {dur} s")
    client.close()
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `Infinity`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Benchmark Infinity")
    parser.add_argument(
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `Inner`

```
        index_type="SPARSE_WAND", # the type of index to be created. set to `SPARSE_INVERTED_INDEX` or `SPARSE_WAND`.
        metric_type="IP", # the ...
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `Invalid`

```
    else:
        raise Exception("Invalid data set")
    print(f"File Path: {import_path}")
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `import`

```
import argparse
import os
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `import_data`

```

def import_data(
    data_set: str,
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `import_path`

```
    if data_set == "splade_small":
        import_path = data_dir + "/base_small.csr"
    elif data_set == "splade_1M":
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `index`

```
    schema.add_field(field_name="vector", datatype=DataType.SPARSE_FLOAT_VECTOR)
    index_params = client.prepare_index_params()
    #index_params.ad...
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `index_name`

```
        field_name="vector",
        index_name="sparse_inverted_index",
        index_type="SPARSE_WAND", # the type of index to be created. set to `...
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `index_params`

```
    schema.add_field(field_name="vector", datatype=DataType.SPARSE_FLOAT_VECTOR)
    index_params = client.prepare_index_params()
    #index_params.ad...
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `index_type`

```
        index_name="sparse_inverted_index",
        index_type="SPARSE_WAND", # the type of index to be created. set to `SPARSE_INVERTED_INDEX` or `SP...
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `indexi`

```
        metric_type="IP", # the metric type to be used for the index. Currently, only `IP` (Inner Product) is supported.
        params={"drop_ratio_b...
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `indices`

```
    for data_id in range(data_mat.nrow):
        indices, values = data_mat.at(data_id)

```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `insert`

```
            #print(vectors)
            client.insert(
                collection_name="splade_benchmark_collection",
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `int`

```
    data_set: str,
    block_size: int,
    compress: bool,
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `is_primary`

```
    )
    schema.add_field(field_name="id", datatype=DataType.INT64, is_primary=True)
    schema.add_field(field_name="vector", datatype=DataType.SPAR...
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)


## L

### `len`

```

        if len(vectors) == 1000:
            #print(vectors)
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `localhost`

```
        client = MilvusClient(
            uri="http://localhost:19530",
            token="root:Milvus"
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)


## M

### `Milvus`

```

from pymilvus import MilvusClient, DataType
from pymilvus import connections, db
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `MilvusClient`

```

from pymilvus import MilvusClient, DataType
from pymilvus import connections, db
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `metric`

```
        index_type="SPARSE_WAND", # the type of index to be created. set to `SPARSE_INVERTED_INDEX` or `SPARSE_WAND`.
        metric_type="IP", # the ...
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `metric_type`

```
        index_type="SPARSE_WAND", # the type of index to be created. set to `SPARSE_INVERTED_INDEX` or `SPARSE_WAND`.
        metric_type="IP", # the ...
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)


## N

### `nrow`

```
    count = 0
    for data_id in range(data_mat.nrow):
        indices, values = data_mat.at(data_id)
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)


## O

### `only`

```
        index_type="SPARSE_WAND", # the type of index to be created. set to `SPARSE_INVERTED_INDEX` or `SPARSE_WAND`.
        metric_type="IP", # the ...
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `opt_topk`

```
    compress: bool,
    opt_topk: int,
    bp_reorder: bool,
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)


## P

### `Path`

```
        raise Exception("Invalid data set")
    print(f"File Path: {import_path}")

```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `Product`

```
        index_type="SPARSE_WAND", # the type of index to be created. set to `SPARSE_INVERTED_INDEX` or `SPARSE_WAND`.
        metric_type="IP", # the ...
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `params`

```
    schema.add_field(field_name="vector", datatype=DataType.SPARSE_FLOAT_VECTOR)
    index_params = client.prepare_index_params()
    #index_params.ad...
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `parse_args`

```

    args = parser.parse_args()

```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `parser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Benchmark Infinity")
    parser.add_argument(
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `path`

```
):
    current_path = os.getcwd()
    data_dir = current_path + "/test/data/benchmark/splade"
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `prepare_index_params`

```
    schema.add_field(field_name="vector", datatype=DataType.SPARSE_FLOAT_VECTOR)
    index_params = client.prepare_index_params()
    #index_params.ad...
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `print`

```
    data_dir = current_path + "/test/data/benchmark/splade"
    print(f"Data Dir: {data_dir}")

```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `pymilvus`

```

from pymilvus import MilvusClient, DataType
from pymilvus import connections, db
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)


## R

### `raise`

```
    else:
        raise Exception("Invalid data set")
    print(f"File Path: {import_path}")
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `range`

```
    count = 0
    for data_id in range(data_mat.nrow):
        indices, values = data_mat.at(data_id)
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `ratio`

```
        metric_type="IP", # the metric type to be used for the index. Currently, only `IP` (Inner Product) is supported.
        params={"drop_ratio_b...
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `remote`

```
    bp_reorder: bool,
    remote: bool,
):
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `root`

```
            uri="http://localhost:19530",
            token="root:Milvus"
        )
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)


## S

### `SPARSE_FLOAT_VECTOR`

```
        enable_dynamic_field=True,
        datatype=DataType.SPARSE_FLOAT_VECTOR,
    )
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `SPARSE_INVERTED_INDEX`

```
        index_name="sparse_inverted_index",
        index_type="SPARSE_WAND", # the type of index to be created. set to `SPARSE_INVERTED_INDEX` or `SP...
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `SPARSE_WAND`

```
        index_name="sparse_inverted_index",
        index_type="SPARSE_WAND", # the type of index to be created. set to `SPARSE_INVERTED_INDEX` or `SP...
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `SparseMatrix`

```

from utils import SparseMatrix, csr_read_all

```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `schema`

```

    schema = MilvusClient.create_schema(
        auto_id=False,
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `set`

```
def import_data(
    data_set: str,
    block_size: int,
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `small`

```

    if data_set == "splade_small":
        import_path = data_dir + "/base_small.csr"
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `sparse_embedding`

```

        sparse_embedding = []
        for i,j in zip(indices, values):
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `sparse_inverted_index`

```
        field_name="vector",
        index_name="sparse_inverted_index",
        index_type="SPARSE_WAND", # the type of index to be created. set to `...
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `splade`

```
    current_path = os.getcwd()
    data_dir = current_path + "/test/data/benchmark/splade"
    print(f"Data Dir: {data_dir}")
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `splade_benchmark_collection`

```

    if client.has_collection(collection_name="splade_benchmark_collection"):
        client.drop_collection(collection_name="splade_benchmark_collect...
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `splade_full`

```
        import_path = data_dir + "/base_1M.csr"
    elif data_set == "splade_full":
        import_path = data_dir + "/base_full.csr"
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `splade_small`

```

    if data_set == "splade_small":
        import_path = data_dir + "/base_small.csr"
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `start`

```
    assert os.path.exists(import_path)
    start = time.time()

```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `str`

```
import time
import struct

```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `struct`

```
import time
import struct

```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `supported`

```
        index_type="SPARSE_WAND", # the type of index to be created. set to `SPARSE_INVERTED_INDEX` or `SPARSE_WAND`.
        metric_type="IP", # the ...
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)


## T

### `True`

```
        auto_id=False,
        enable_dynamic_field=True,
        datatype=DataType.SPARSE_FLOAT_VECTOR,
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `test`

```
    current_path = os.getcwd()
    data_dir = current_path + "/test/data/benchmark/splade"
    print(f"Data Dir: {data_dir}")
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `the`

```
        index_name="sparse_inverted_index",
        index_type="SPARSE_WAND", # the type of index to be created. set to `SPARSE_INVERTED_INDEX` or `SP...
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `time`

```
import os
import time
import struct
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `token`

```
            uri="http://localhost:19530",
            token="root:Milvus"
        )
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `type`

```
        enable_dynamic_field=True,
        datatype=DataType.SPARSE_FLOAT_VECTOR,
    )
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)


## U

### `uri`

```
        client = MilvusClient(
            uri="http://localhost:19530",
            token="root:Milvus"
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `used`

```
        index_type="SPARSE_WAND", # the type of index to be created. set to `SPARSE_INVERTED_INDEX` or `SPARSE_WAND`.
        metric_type="IP", # the ...
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `utils`

```

from utils import SparseMatrix, csr_read_all

```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)


## V

### `values`

```
        metric_type="IP", # the metric type to be used for the index. Currently, only `IP` (Inner Product) is supported.
        params={"drop_ratio_b...
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `vector`

```
    schema.add_field(field_name="id", datatype=DataType.INT64, is_primary=True)
    schema.add_field(field_name="vector", datatype=DataType.SPARSE_FLO...
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)

### `vectors`

```

    vectors = []
    count = 0
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)


## Z

### `zip`

```
        sparse_embedding = []
        for i,j in zip(indices, values):
            sparse_embedding.append((i, j))
```

[↑ Back to docs](remote_benchmark_milvus_import_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
