# Keywords Index: remote_benchmark_knn_insert.py

**Source:** `python/benchmark/legacy_benchmark/remote_benchmark_knn_insert.py`
**Total Keywords:** 160

---


## A

### `ArgumentParser`

```

    parser = argparse.ArgumentParser(description="Benchmark Infinity")

```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `add_argument`

```

    parser.add_argument(
        "-d",
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `and`

```
def insert_data(threads, data_set, path):
    if not os.path.exists(path + "/sift_base.fvecs") and not os.path.exists(path + "/gist_base.fvecs"):
    ...
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `append`

```
                assert dims == len(vec)
                vectors.append(list(vec))
            except struct.error:
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `apply_async`

```
        for idx in range(threads):
            p.apply_async(work, args=(vectors[idx], table_name, "col1"))
        p.close()
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `argparse`

```
import argparse
import functools
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `args`

```
        for idx in range(threads):
            p.apply_async(work, args=(vectors[idx], table_name, "col1"))
        p.close()
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `assert`

```
                vec = struct.unpack('{}f'.format(dims), f.read(4 * dims))
                assert dims == len(vec)
                vectors.append(list(...
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)


## B

### `Benchmark`

```

    parser = argparse.ArgumentParser(description="Benchmark Infinity")

```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `batch`

```
    for i in range(10):
        batch = total_count / 10
        left = int(batch * i)
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `benchmark`

```
    assert db_obj
    db_obj.drop_table("sift_benchmark")
    db_obj.create_table("sift_benchmark", {"col1": {"type": "vector,128,float"}})
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `break`

```
            except struct.error:
                break
    return vectors
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)


## C

### `Count`

```
    total_count = len(total_vectors)
    print(f"Total Data Count: {total_count}")

```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `Create`

```
    # dur = end - start
    # print(f"Create index on sift_1m cost time: {dur} s")

```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `Current`

```

    print(f"Current Path: {current_path}")
    print(f"Parent Path: {parent_path}")
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `client`

```
from infinity.errors import ErrorCode
from infinity.remote_thrift.client import ThriftInfinityClient
from infinity.remote_thrift.table import RemoteTa...
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `close`

```
            p.apply_async(work, args=(vectors[idx], table_name, "col1"))
        p.close()
        p.join()
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `col1`

```
    db_obj.drop_table("sift_benchmark")
    db_obj.create_table("sift_benchmark", {"col1": {"type": "vector,128,float"}})
    table_obj = db_obj.get_t...
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `column_name`

```

def work(vectors, table_name, column_name):
    infinity_obj = infinity.connect(LOCAL_HOST)
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `common`

```
from infinity import index
from infinity.common import LOCAL_HOST
from infinity.errors import ErrorCode
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `conn`

```
def insert_sift_1m(path):
    infinity_obj = infinity.connect(LOCAL_HOST)
    assert infinity_obj
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `connect`

```
def insert_sift_1m(path):
    infinity_obj = infinity.connect(LOCAL_HOST)
    assert infinity_obj
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `cost`

```
            # dur = loop_end - loop_start
            print(f"{count} rows inserted, cost time: {dur} s")
            # loop_start = time.time()
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `count`

```

    count = 0
    start = time.time()
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `create_index`

```
    # start = time.time()
    # create_index("sift_benchmark")
    # end = time.time()
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `create_table`

```
    db_obj.drop_table("sift_benchmark")
    db_obj.create_table("sift_benchmark", {"col1": {"type": "vector,128,float"}})
    table_obj = db_obj.get_t...
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `current_path`

```
if __name__ == '__main__':
    current_path = os.getcwd()
    parent_path = os.path.dirname(current_path)
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)


## D

### `Data`

```
    total_count = len(total_vectors)
    print(f"Total Data Count: {total_count}")

```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `Dir`

```
    data_dir = parent_path + "/test/data/benchmark/" + parser.parse_args().data_set
    print(f"Data Dir: {data_dir}")

```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `data`

```

    db_obj = infinity_obj.get_database("default_db")
    assert db_obj
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `data_dir`

```

    data_dir = parent_path + "/test/data/benchmark/" + parser.parse_args().data_set
    print(f"Data Dir: {data_dir}")
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `data_path`

```
    if data_set == "sift_1m":
        data_path = path + "/sift_base.fvecs"
        if threads > 1:
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `data_set`

```

def insert_data(threads, data_set, path):
    if not os.path.exists(path + "/sift_base.fvecs") and not os.path.exists(path + "/gist_base.fvecs"):
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `db_obj`

```

    db_obj = infinity_obj.get_database("default_db")
    assert db_obj
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `def`

```

def fvecs_read_all(filename):
    vectors = []
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `default`

```

    db_obj = infinity_obj.get_database("default_db")
    assert db_obj
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `default_db`

```

    db_obj = infinity_obj.get_database("default_db")
    assert db_obj
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `description`

```

    parser = argparse.ArgumentParser(description="Benchmark Infinity")

```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `dest`

```
        # default='gist_1m',
        dest="data_set",
    )
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `dims`

```
            try:
                dims = struct.unpack('i', f.read(4))[0]
                vec = struct.unpack('{}f'.format(dims), f.read(4 * dims))
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `dirname`

```
    current_path = os.getcwd()
    parent_path = os.path.dirname(current_path)
    parent_path = os.path.dirname(parent_path)
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `disconnect`

```
    db_obj.create_table(table_name, {"col1": {"type": "vector,128,float"}})
    infinity_obj.disconnect()

```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `doesn`

```
    if not os.path.exists(path):
        print(f"File: {path} doesn't exist")
        raise Exception(f"File: {path} doesn't exist")
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `drop_table`

```
    assert db_obj
    db_obj.drop_table("sift_benchmark")
    db_obj.create_table("sift_benchmark", {"col1": {"type": "vector,128,float"}})
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `dur`

```
            loop_end = time.time()
            dur = loop_end - start
            # dur = loop_end - loop_start
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)


## E

### `ErrorCode`

```
from infinity.common import LOCAL_HOST
from infinity.errors import ErrorCode
from infinity.remote_thrift.client import ThriftInfinityClient
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `Exception`

```
        print(f"File: {path} doesn't exist")
        raise Exception(f"File: {path} doesn't exist")

```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `ef_construction`

```
                                                 "m": "16",
                                                 "ef_construction": "200",
               ...
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `elif`

```
            insert_sift_1m(data_path)
    elif data_set == "gist_1m":
        data_path = path + "/gist_base.fvecs"
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `else`

```
            process_pool(threads, data_path, "sift_benchmark")
        else:
            print(f"Single-thread")
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `encode`

```
                                                 "metric": "l2",
                                                 "encode": "lvq"
                    ...
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `end`

```
                assert dims == len(vec)
                vectors.append(list(vec))
            except struct.error:
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `enumerate`

```
    loop_start = time.time()
    for idx, query_vec in enumerate(fvecs_read(path)):
        table_obj.insert([{"col1": query_vec}])
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `error`

```
from infinity.common import LOCAL_HOST
from infinity.errors import ErrorCode
from infinity.remote_thrift.client import ThriftInfinityClient
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `error_code`

```

    assert res.error_code == ErrorCode.OK

```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `errors`

```
from infinity.common import LOCAL_HOST
from infinity.errors import ErrorCode
from infinity.remote_thrift.client import ThriftInfinityClient
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `except`

```
                vectors.append(list(vec))
            except struct.error:
                break
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `exist`

```

    assert os.path.exists(path)

```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `exists`

```

    assert os.path.exists(path)

```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)


## F

### `File`

```
    if not os.path.exists(path):
        print(f"File: {path} doesn't exist")
        raise Exception(f"File: {path} doesn't exist")
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `filename`

```

def fvecs_read_all(filename):
    vectors = []
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `float`

```
    db_obj.drop_table("sift_benchmark")
    db_obj.create_table("sift_benchmark", {"col1": {"type": "vector,128,float"}})
    table_obj = db_obj.get_t...
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `for`

```
                dims = struct.unpack('i', f.read(4))[0]
                vec = struct.unpack('{}f'.format(dims), f.read(4 * dims))
                asse...
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `format`

```
                dims = struct.unpack('i', f.read(4))[0]
                vec = struct.unpack('{}f'.format(dims), f.read(4 * dims))
                asse...
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `from`

```
import infinity
from infinity import index
from infinity.common import LOCAL_HOST
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `functools`

```
import argparse
import functools
import multiprocessing
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `fvecs`

```

def fvecs_read_all(filename):
    vectors = []
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `fvecs_read`

```

def fvecs_read_all(filename):
    vectors = []
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `fvecs_read_all`

```

def fvecs_read_all(filename):
    vectors = []
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)


## G

### `get_database`

```

    db_obj = infinity_obj.get_database("default_db")
    assert db_obj
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `get_table`

```
    db_obj.create_table("sift_benchmark", {"col1": {"type": "vector,128,float"}})
    table_obj = db_obj.get_table("sift_benchmark")
    assert table_...
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `getcwd`

```
if __name__ == '__main__':
    current_path = os.getcwd()
    parent_path = os.path.dirname(current_path)
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `gist_1m`

```

def insert_gist_1m(path):
    infinity_obj = infinity.connect(LOCAL_HOST)
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `gist_base`

```
def insert_data(threads, data_set, path):
    if not os.path.exists(path + "/sift_base.fvecs") and not os.path.exists(path + "/gist_base.fvecs"):
    ...
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `gist_benchmark`

```
    assert db_obj
    db_obj.drop_table("gist_benchmark")
    db_obj.create_table("gist_benchmark", {"col1": {"type": "vector,960,float"}})
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)


## H

### `Hnsw`

```
                             index.IndexInfo("col1",
                                             index.IndexType.Hnsw,
                              ...
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `hnsw_index`

```
    table = RemoteTable(conn, "default_db", table_name)
    res = table.create_index("hnsw_index",
                             index.IndexInfo("col1"...
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)


## I

### `Import`

```
    dur = end - start
    print(f"Import sift_1m cost time: {dur} s, tps: {count * 1.0 / dur}")
    # start = time.time()
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `IndexInfo`

```
    res = table.create_index("hnsw_index",
                             index.IndexInfo("col1",
                                             index.Ind...
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `IndexType`

```
                             index.IndexInfo("col1",
                                             index.IndexType.Hnsw,
                              ...
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `Infinity`

```
from infinity.errors import ErrorCode
from infinity.remote_thrift.client import ThriftInfinityClient
from infinity.remote_thrift.table import RemoteTa...
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `Invalid`

```
    if not os.path.exists(path + "/sift_base.fvecs") and not os.path.exists(path + "/gist_base.fvecs"):
        raise Exception("Invalid data set")
  ...
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `idx`

```
    loop_start = time.time()
    for idx, query_vec in enumerate(fvecs_read(path)):
        table_obj.insert([{"col1": query_vec}])
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `import`

```
import argparse
import functools
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `index`

```
import infinity
from infinity import index
from infinity.common import LOCAL_HOST
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `infinity`

```

import infinity
from infinity import index
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `infinity_obj`

```
def insert_sift_1m(path):
    infinity_obj = infinity.connect(LOCAL_HOST)
    assert infinity_obj
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `insert`

```

def insert_sift_1m(path):
    infinity_obj = infinity.connect(LOCAL_HOST)
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `insert_data`

```

def insert_data(threads, data_set, path):
    if not os.path.exists(path + "/sift_base.fvecs") and not os.path.exists(path + "/gist_base.fvecs"):
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `insert_gist_1m`

```

def insert_gist_1m(path):
    infinity_obj = infinity.connect(LOCAL_HOST)
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `insert_sift_1m`

```

def insert_sift_1m(path):
    infinity_obj = infinity.connect(LOCAL_HOST)
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `inserted`

```
            # dur = loop_end - loop_start
            print(f"{count} rows inserted, cost time: {dur} s")
            # loop_start = time.time()
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `int`

```

    print("Start insert data")

```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)


## J

### `join`

```
        p.close()
        p.join()
        end = time.time()
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)


## L

### `LOCAL_HOST`

```
from infinity import index
from infinity.common import LOCAL_HOST
from infinity.errors import ErrorCode
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `left`

```
        batch = total_count / 10
        left = int(batch * i)
        right = int(batch * (i + 1))
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `len`

```

def fvecs_read_all(filename):
    vectors = []
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `list`

```
                assert dims == len(vec)
                vectors.append(list(vec))
            except struct.error:
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `loop_end`

```
        if count % 10000 == 0:
            loop_end = time.time()
            dur = loop_end - start
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `loop_start`

```

    loop_start = time.time()
    for idx, query_vec in enumerate(fvecs_read(path)):
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `lvq`

```
                                                 "metric": "l2",
                                                 "encode": "lvq"
                    ...
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)


## M

### `Multi`

```
        if threads > 1:
            print(f"Multi-threads: {threads}")
            process_pool(threads, data_path, "sift_benchmark")
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `metric`

```
                                                 "ef_construction": "200",
                                                 "metric": "l2",
          ...
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `multiprocessing`

```
import functools
import multiprocessing
import os
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)


## N

### `not`

```
def process_pool(threads, path, table_name):
    if not os.path.exists(path):
        print(f"File: {path} doesn't exist")
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)


## O

### `open`

```
    vectors = []
    with open(filename, 'rb') as f:
        while True:
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)


## P

### `Parent`

```
    print(f"Current Path: {current_path}")
    print(f"Parent Path: {parent_path}")

```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `Path`

```

    print(f"Current Path: {current_path}")
    print(f"Parent Path: {parent_path}")
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `Pool`

```

        p = multiprocessing.Pool(threads)
        print("Start insert data.")
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `parent_path`

```
    current_path = os.getcwd()
    parent_path = os.path.dirname(current_path)
    parent_path = os.path.dirname(parent_path)
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `parse_args`

```

    data_dir = parent_path + "/test/data/benchmark/" + parser.parse_args().data_set
    print(f"Data Dir: {data_dir}")
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `parser`

```

    parser = argparse.ArgumentParser(description="Benchmark Infinity")

```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `path`

```

def insert_sift_1m(path):
    infinity_obj = infinity.connect(LOCAL_HOST)
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `print`

```

    print("Start insert data")

```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `process_pool`

```

def process_pool(threads, path, table_name):
    if not os.path.exists(path):
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)


## Q

### `query_vec`

```
    loop_start = time.time()
    for idx, query_vec in enumerate(fvecs_read(path)):
        table_obj.insert([{"col1": query_vec}])
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)


## R

### `RemoteTable`

```
from infinity.remote_thrift.client import ThriftInfinityClient
from infinity.remote_thrift.table import RemoteTable

```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `raise`

```
        print(f"File: {path} doesn't exist")
        raise Exception(f"File: {path} doesn't exist")

```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `range`

```
    total_time = 0
    for i in range(10):
        batch = total_count / 10
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `read`

```

def fvecs_read_all(filename):
    vectors = []
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `remote_thrift`

```
from infinity.errors import ErrorCode
from infinity.remote_thrift.client import ThriftInfinityClient
from infinity.remote_thrift.table import RemoteTa...
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `res`

```
    table = RemoteTable(conn, "default_db", table_name)
    res = table.create_index("hnsw_index",
                             index.IndexInfo("col1"...
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `results`

```

    results = []
    total_vectors = fvecs_read_all(path)
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `return`

```
                break
    return vectors

```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `right`

```
        left = int(batch * i)
        right = int(batch * (i + 1))
        vectors = [[] for i in range(threads)]
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `rows`

```
            # dur = loop_end - loop_start
            print(f"{count} rows inserted, cost time: {dur} s")
            # loop_start = time.time()
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)


## S

### `Single`

```
        else:
            print(f"Single-thread")
            insert_sift_1m(data_path)
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `Start`

```

    print("Start insert data")

```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `set`

```

def insert_data(threads, data_set, path):
    if not os.path.exists(path + "/sift_base.fvecs") and not os.path.exists(path + "/gist_base.fvecs"):
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `sift_1m`

```

def insert_sift_1m(path):
    infinity_obj = infinity.connect(LOCAL_HOST)
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `sift_base`

```
def insert_data(threads, data_set, path):
    if not os.path.exists(path + "/sift_base.fvecs") and not os.path.exists(path + "/gist_base.fvecs"):
    ...
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `sift_benchmark`

```
    assert db_obj
    db_obj.drop_table("sift_benchmark")
    db_obj.create_table("sift_benchmark", {"col1": {"type": "vector,128,float"}})
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `start`

```
    count = 0
    start = time.time()

```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `str`

```
import os
import struct
import time
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `struct`

```
import os
import struct
import time
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)


## T

### `ThriftInfinityClient`

```
from infinity.errors import ErrorCode
from infinity.remote_thrift.client import ThriftInfinityClient
from infinity.remote_thrift.table import RemoteTa...
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `Total`

```
    total_count = len(total_vectors)
    print(f"Total Data Count: {total_count}")

```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `True`

```
    with open(filename, 'rb') as f:
        while True:
            try:
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `table`

```
from infinity.remote_thrift.client import ThriftInfinityClient
from infinity.remote_thrift.table import RemoteTable

```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `table_name`

```

def create_index(table_name):
    conn = ThriftInfinityClient(LOCAL_HOST)
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `table_obj`

```
    db_obj.create_table("sift_benchmark", {"col1": {"type": "vector,128,float"}})
    table_obj = db_obj.get_table("sift_benchmark")
    assert table_...
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `test`

```

    data_dir = parent_path + "/test/data/benchmark/" + parser.parse_args().data_set
    print(f"Data Dir: {data_dir}")
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `thread`

```

def process_pool(threads, path, table_name):
    if not os.path.exists(path):
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `threads`

```

def process_pool(threads, path, table_name):
    if not os.path.exists(path):
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `time`

```
import struct
import time
import traceback
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `total_count`

```
    total_vectors = fvecs_read_all(path)
    total_count = len(total_vectors)
    print(f"Total Data Count: {total_count}")
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `total_time`

```

    total_time = 0
    for i in range(10):
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `total_vectors`

```
    results = []
    total_vectors = fvecs_read_all(path)
    total_count = len(total_vectors)
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `tps`

```
    dur = end - start
    print(f"Import sift_1m cost time: {dur} s, tps: {count * 1.0 / dur}")
    # start = time.time()
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `traceback`

```
import time
import traceback

```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `try`

```
        while True:
            try:
                dims = struct.unpack('i', f.read(4))[0]
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `type`

```
    db_obj.drop_table("sift_benchmark")
    db_obj.create_table("sift_benchmark", {"col1": {"type": "vector,128,float"}})
    table_obj = db_obj.get_t...
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)


## U

### `unpack`

```
            try:
                dims = struct.unpack('i', f.read(4))[0]
                vec = struct.unpack('{}f'.format(dims), f.read(4 * dims))
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)


## V

### `vec`

```

def fvecs_read_all(filename):
    vectors = []
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `vector`

```
def fvecs_read_all(filename):
    vectors = []
    with open(filename, 'rb') as f:
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `vectors`

```
def fvecs_read_all(filename):
    vectors = []
    with open(filename, 'rb') as f:
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)


## W

### `while`

```
    with open(filename, 'rb') as f:
        while True:
            try:
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `with`

```
    vectors = []
    with open(filename, 'rb') as f:
        while True:
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)

### `work`

```

def work(vectors, table_name, column_name):
    infinity_obj = infinity.connect(LOCAL_HOST)
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)


## Y

### `yield`

```
                assert dims == len(vec)
                yield list(vec)
            except struct.error:
```

[↑ Back to docs](remote_benchmark_knn_insert_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
