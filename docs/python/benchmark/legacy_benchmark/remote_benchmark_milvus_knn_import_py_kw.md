# Keywords Index: remote_benchmark_milvus_knn_import.py

**Source:** `python/benchmark/legacy_benchmark/remote_benchmark_milvus_knn_import.py`
**Total Keywords:** 142

---


## A

### `ArgumentParser`

```

    parser = argparse.ArgumentParser(description="Benchmark Infinity")

```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `add_argument`

```

    parser.add_argument(
        "-d",
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `add_field`

```
    )
    schema.add_field(field_name="id", datatype=DataType.INT64, is_primary=True)
    schema.add_field(field_name="vector", datatype=DataType.FLOA...
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `add_index`

```
    index_params = client.prepare_index_params()
    index_params.add_index(
        field_name="vector",
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `and`

```
def insert_data(threads, data_set, path):
    if not os.path.exists(path + "/sift_base.fvecs") and not os.path.exists(path + "/gist_base.fvecs"):
    ...
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `append`

```
                assert dims == len(vec)
                vectors.append(list(vec))
            except struct.error:
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `argparse`

```
import argparse
import multiprocessing
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `args`

```

    data_dir = current_path + "/test/data/benchmark/" + parser.parse_args().data_set
    print(f"Data Dir: {data_dir}")
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `assert`

```
                vec = struct.unpack('{}f'.format(dims), f.read(4 * dims))
                assert dims == len(vec)
                vectors.append(list(...
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `auto_id`

```
    schema = MilvusClient.create_schema(
        auto_id=False,
        enable_dynamic_field=True,
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)


## B

### `Benchmark`

```

    parser = argparse.ArgumentParser(description="Benchmark Infinity")

```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `benchmark`

```

    if client.has_collection(collection_name="sift_benchmark_collection"):
        client.drop_collection(collection_name="sift_benchmark_collection"...
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `break`

```
            except struct.error:
                break
    return vectors
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)


## C

### `Create`

```
    # dur = end - start
    # print(f"Create index on sift_1m cost time: {dur} s")

```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `Current`

```

    print(f"Current Path: {current_path}")
    print(f"Parent Path: {parent_path}")
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `clear`

```
            )
            vectors.clear()

```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `client`

```
def insert_sift_1m(path):
    client = MilvusClient(
        uri="http://localhost:19530",
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `collection_name`

```

    if client.has_collection(collection_name="sift_benchmark_collection"):
        client.drop_collection(collection_name="sift_benchmark_collection"...
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `cost`

```
            # dur = loop_end - loop_start
            print(f"{count} rows inserted, cost time: {dur} s")
            # loop_start = time.time()
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `count`

```

    count = 0
    start = time.time()
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `create_collection`

```

    client.create_collection(
        collection_name="sift_benchmark_collection",
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `create_index`

```
    # start = time.time()
    # create_index("sift_benchmark")
    # end = time.time()
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `create_schema`

```

    schema = MilvusClient.create_schema(
        auto_id=False,
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `current_path`

```
if __name__ == '__main__':
    current_path = os.getcwd()
    parent_path = os.path.dirname(current_path)
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)


## D

### `Data`

```

from pymilvus import MilvusClient, DataType

```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `DataType`

```

from pymilvus import MilvusClient, DataType

```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `Dir`

```
    data_dir = current_path + "/test/data/benchmark/" + parser.parse_args().data_set
    print(f"Data Dir: {data_dir}")

```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `data`

```
    )
    schema.add_field(field_name="id", datatype=DataType.INT64, is_primary=True)
    schema.add_field(field_name="vector", datatype=DataType.FLOA...
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `data_dir`

```

    data_dir = current_path + "/test/data/benchmark/" + parser.parse_args().data_set
    print(f"Data Dir: {data_dir}")
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `data_path`

```
    if data_set == "sift_1m":
        data_path = path + "/sift_base.fvecs"
        if threads > 1:
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `data_set`

```

def insert_data(threads, data_set, path):
    if not os.path.exists(path + "/sift_base.fvecs") and not os.path.exists(path + "/gist_base.fvecs"):
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `datatype`

```
    )
    schema.add_field(field_name="id", datatype=DataType.INT64, is_primary=True)
    schema.add_field(field_name="vector", datatype=DataType.FLOA...
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `def`

```

def fvecs_read_all(filename):
    vectors = []
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `default`

```
        type=str,
        default='sift_1m',
        # default='gist_1m',
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `description`

```

    parser = argparse.ArgumentParser(description="Benchmark Infinity")

```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `dest`

```
        # default='gist_1m',
        dest="data_set",
    )
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `dim`

```
            try:
                dims = struct.unpack('i', f.read(4))[0]
                vec = struct.unpack('{}f'.format(dims), f.read(4 * dims))
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `dims`

```
            try:
                dims = struct.unpack('i', f.read(4))[0]
                vec = struct.unpack('{}f'.format(dims), f.read(4 * dims))
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `dirname`

```
    current_path = os.getcwd()
    parent_path = os.path.dirname(current_path)
    parent_path = os.path.dirname(parent_path)
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `drop_collection`

```
    if client.has_collection(collection_name="sift_benchmark_collection"):
        client.drop_collection(collection_name="sift_benchmark_collection")...
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `dur`

```
            loop_end = time.time()
            dur = loop_end - start
            # dur = loop_end - loop_start
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)


## E

### `Exception`

```
    if not os.path.exists(path + "/sift_base.fvecs") and not os.path.exists(path + "/gist_base.fvecs"):
        raise Exception("Invalid data set")
  ...
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `elif`

```
            insert_sift_1m(data_path)
    elif data_set == "gist_1m":
        data_path = path + "/gist_base.fvecs"
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `else`

```
            #process_pool(threads, data_path, "sift_benchmark")
        else:
            print(f"Single-thread")
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `enable_dynamic_field`

```
        auto_id=False,
        enable_dynamic_field=True,
    )
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `end`

```
                assert dims == len(vec)
                vectors.append(list(vec))
            except struct.error:
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `enumerate`

```
    loop_start = time.time()
    for idx, query_vec in enumerate(fvecs_read(path)):
        vectors.append({"id":idx, "vector":query_vec})
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `error`

```
                vectors.append(list(vec))
            except struct.error:
                break
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `except`

```
                vectors.append(list(vec))
            except struct.error:
                break
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `exists`

```

    assert os.path.exists(path)
    print("Start insert data")
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)


## F

### `FLOAT_VECTOR`

```
    schema.add_field(field_name="id", datatype=DataType.INT64, is_primary=True)
    schema.add_field(field_name="vector", datatype=DataType.FLOAT_VECT...
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `False`

```
    schema = MilvusClient.create_schema(
        auto_id=False,
        enable_dynamic_field=True,
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `field_name`

```
    )
    schema.add_field(field_name="id", datatype=DataType.INT64, is_primary=True)
    schema.add_field(field_name="vector", datatype=DataType.FLOA...
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `filename`

```

def fvecs_read_all(filename):
    vectors = []
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `for`

```
                dims = struct.unpack('i', f.read(4))[0]
                vec = struct.unpack('{}f'.format(dims), f.read(4 * dims))
                asse...
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `format`

```
                dims = struct.unpack('i', f.read(4))[0]
                vec = struct.unpack('{}f'.format(dims), f.read(4 * dims))
                asse...
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `from`

```

from pymilvus import MilvusClient, DataType

```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `fvecs`

```

def fvecs_read_all(filename):
    vectors = []
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `fvecs_read`

```

def fvecs_read_all(filename):
    vectors = []
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `fvecs_read_all`

```

def fvecs_read_all(filename):
    vectors = []
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)


## G

### `getcwd`

```
if __name__ == '__main__':
    current_path = os.getcwd()
    parent_path = os.path.dirname(current_path)
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `gist_1m`

```

def insert_gist_1m(path):
    client = MilvusClient(
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `gist_base`

```
def insert_data(threads, data_set, path):
    if not os.path.exists(path + "/sift_base.fvecs") and not os.path.exists(path + "/gist_base.fvecs"):
    ...
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `gist_benchmark`

```
            print(f"Multi-threads: {threads}")
            #process_pool(threads, data_path, "gist_benchmark")
        else:
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)


## H

### `HNSW`

```
        field_name="vector",
        index_type="HNSW",
        metric_type="L2",
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `has_collection`

```

    if client.has_collection(collection_name="sift_benchmark_collection"):
        client.drop_collection(collection_name="sift_benchmark_collection"...
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `http`

```
    client = MilvusClient(
        uri="http://localhost:19530",
        token="root:Milvus"
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)


## I

### `INT64`

```
    )
    schema.add_field(field_name="id", datatype=DataType.INT64, is_primary=True)
    schema.add_field(field_name="vector", datatype=DataType.FLOA...
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `IVF_FLAT`

```
        field_name="vector",
        index_type="IVF_FLAT",
        metric_type="IP",
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `Import`

```
    dur = end - start
    print(f"Import sift_1m cost time: {dur} s, tps: {count * 1.0 / dur}")
    # start = time.time()
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `Infinity`

```

    parser = argparse.ArgumentParser(description="Benchmark Infinity")

```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `Invalid`

```
    if not os.path.exists(path + "/sift_base.fvecs") and not os.path.exists(path + "/gist_base.fvecs"):
        raise Exception("Invalid data set")
  ...
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `idx`

```
    loop_start = time.time()
    for idx, query_vec in enumerate(fvecs_read(path)):
        vectors.append({"id":idx, "vector":query_vec})
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `import`

```
import argparse
import multiprocessing
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `index`

```

    index_params = client.prepare_index_params()
    index_params.add_index(
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `index_params`

```

    index_params = client.prepare_index_params()
    index_params.add_index(
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `index_type`

```
        field_name="vector",
        index_type="HNSW",
        metric_type="L2",
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `insert`

```

def insert_sift_1m(path):
    client = MilvusClient(
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `insert_data`

```

def insert_data(threads, data_set, path):
    if not os.path.exists(path + "/sift_base.fvecs") and not os.path.exists(path + "/gist_base.fvecs"):
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `insert_gist_1m`

```

def insert_gist_1m(path):
    client = MilvusClient(
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `insert_sift_1m`

```

def insert_sift_1m(path):
    client = MilvusClient(
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `inserted`

```
            # dur = loop_end - loop_start
            print(f"{count} rows inserted, cost time: {dur} s")
            # loop_start = time.time()
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `int`

```
    assert os.path.exists(path)
    print("Start insert data")

```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `is_primary`

```
    )
    schema.add_field(field_name="id", datatype=DataType.INT64, is_primary=True)
    schema.add_field(field_name="vector", datatype=DataType.FLOA...
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)


## L

### `len`

```

def fvecs_read_all(filename):
    vectors = []
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `list`

```
                assert dims == len(vec)
                vectors.append(list(vec))
            except struct.error:
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `localhost`

```
    client = MilvusClient(
        uri="http://localhost:19530",
        token="root:Milvus"
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `loop_end`

```
        if count % 10000 == 0:
            loop_end = time.time()
            dur = loop_end - start
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `loop_start`

```
    vectors = []
    loop_start = time.time()
    for idx, query_vec in enumerate(fvecs_read(path)):
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)


## M

### `Milvus`

```

from pymilvus import MilvusClient, DataType

```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `MilvusClient`

```

from pymilvus import MilvusClient, DataType

```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `Multi`

```
        if threads > 1:
            print(f"Multi-threads: {threads}")
            #process_pool(threads, data_path, "sift_benchmark")
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `metric_type`

```
        index_type="HNSW",
        metric_type="L2",
        params={"M": 16, "efConstruction": 200}
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `multiprocessing`

```
import argparse
import multiprocessing
import os
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)


## N

### `nlist`

```
        metric_type="IP",
        #params={"nlist": 128}
    )
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `not`

```
def insert_data(threads, data_set, path):
    if not os.path.exists(path + "/sift_base.fvecs") and not os.path.exists(path + "/gist_base.fvecs"):
    ...
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)


## O

### `open`

```
    vectors = []
    with open(filename, 'rb') as f:
        while True:
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)


## P

### `Parent`

```
    print(f"Current Path: {current_path}")
    print(f"Parent Path: {parent_path}")

```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `Path`

```

    print(f"Current Path: {current_path}")
    print(f"Parent Path: {parent_path}")
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `params`

```

    index_params = client.prepare_index_params()
    index_params.add_index(
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `parent_path`

```
    current_path = os.getcwd()
    parent_path = os.path.dirname(current_path)
    parent_path = os.path.dirname(parent_path)
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `parse_args`

```

    data_dir = current_path + "/test/data/benchmark/" + parser.parse_args().data_set
    print(f"Data Dir: {data_dir}")
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `parser`

```

    parser = argparse.ArgumentParser(description="Benchmark Infinity")

```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `path`

```

def insert_sift_1m(path):
    client = MilvusClient(
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `prepare_index_params`

```

    index_params = client.prepare_index_params()
    index_params.add_index(
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `print`

```
    assert os.path.exists(path)
    print("Start insert data")

```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `process_pool`

```
            print(f"Multi-threads: {threads}")
            #process_pool(threads, data_path, "sift_benchmark")
        else:
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `pymilvus`

```

from pymilvus import MilvusClient, DataType

```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)


## Q

### `query_vec`

```
    loop_start = time.time()
    for idx, query_vec in enumerate(fvecs_read(path)):
        vectors.append({"id":idx, "vector":query_vec})
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)


## R

### `raise`

```
    if not os.path.exists(path + "/sift_base.fvecs") and not os.path.exists(path + "/gist_base.fvecs"):
        raise Exception("Invalid data set")
  ...
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `read`

```

def fvecs_read_all(filename):
    vectors = []
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `return`

```
                break
    return vectors

```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `root`

```
        uri="http://localhost:19530",
        token="root:Milvus"
    )
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `rows`

```
            # dur = loop_end - loop_start
            print(f"{count} rows inserted, cost time: {dur} s")
            # loop_start = time.time()
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)


## S

### `Single`

```
        else:
            print(f"Single-thread")
            insert_sift_1m(data_path)
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `Start`

```
    assert os.path.exists(path)
    print("Start insert data")

```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `schema`

```

    schema = MilvusClient.create_schema(
        auto_id=False,
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `set`

```

def insert_data(threads, data_set, path):
    if not os.path.exists(path + "/sift_base.fvecs") and not os.path.exists(path + "/gist_base.fvecs"):
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `sift_1m`

```

def insert_sift_1m(path):
    client = MilvusClient(
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `sift_base`

```
def insert_data(threads, data_set, path):
    if not os.path.exists(path + "/sift_base.fvecs") and not os.path.exists(path + "/gist_base.fvecs"):
    ...
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `sift_benchmark`

```

    if client.has_collection(collection_name="sift_benchmark_collection"):
        client.drop_collection(collection_name="sift_benchmark_collection"...
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `sift_benchmark_collection`

```

    if client.has_collection(collection_name="sift_benchmark_collection"):
        client.drop_collection(collection_name="sift_benchmark_collection"...
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `start`

```
    count = 0
    start = time.time()

```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `str`

```
import os
import struct
import time
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `struct`

```
import os
import struct
import time
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)


## T

### `True`

```
    with open(filename, 'rb') as f:
        while True:
            try:
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `test`

```

    data_dir = current_path + "/test/data/benchmark/" + parser.parse_args().data_set
    print(f"Data Dir: {data_dir}")
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `thread`

```

def insert_data(threads, data_set, path):
    if not os.path.exists(path + "/sift_base.fvecs") and not os.path.exists(path + "/gist_base.fvecs"):
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `threads`

```

def insert_data(threads, data_set, path):
    if not os.path.exists(path + "/sift_base.fvecs") and not os.path.exists(path + "/gist_base.fvecs"):
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `time`

```
import struct
import time

```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `token`

```
        uri="http://localhost:19530",
        token="root:Milvus"
    )
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `tps`

```
    dur = end - start
    print(f"Import sift_1m cost time: {dur} s, tps: {count * 1.0 / dur}")
    # start = time.time()
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `try`

```
        while True:
            try:
                dims = struct.unpack('i', f.read(4))[0]
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `type`

```
    )
    schema.add_field(field_name="id", datatype=DataType.INT64, is_primary=True)
    schema.add_field(field_name="vector", datatype=DataType.FLOA...
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)


## U

### `unpack`

```
            try:
                dims = struct.unpack('i', f.read(4))[0]
                vec = struct.unpack('{}f'.format(dims), f.read(4 * dims))
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `uri`

```
    client = MilvusClient(
        uri="http://localhost:19530",
        token="root:Milvus"
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)


## V

### `vec`

```

def fvecs_read_all(filename):
    vectors = []
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `vector`

```
def fvecs_read_all(filename):
    vectors = []
    with open(filename, 'rb') as f:
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `vectors`

```
def fvecs_read_all(filename):
    vectors = []
    with open(filename, 'rb') as f:
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)


## W

### `while`

```
    with open(filename, 'rb') as f:
        while True:
            try:
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)

### `with`

```
    vectors = []
    with open(filename, 'rb') as f:
        while True:
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)


## Y

### `yield`

```
                assert dims == len(vec)
                yield list(vec)
            except struct.error:
```

[↑ Back to docs](remote_benchmark_milvus_knn_import_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
