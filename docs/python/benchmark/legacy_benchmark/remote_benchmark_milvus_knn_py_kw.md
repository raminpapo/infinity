# Keywords Index: remote_benchmark_milvus_knn.py

**Source:** `python/benchmark/legacy_benchmark/remote_benchmark_milvus_knn.py`
**Total Keywords:** 193

---


## A

### `ArgumentParser`

```

    parser = argparse.ArgumentParser(description="Benchmark Infinity")

```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `ArgumentTypeError`

```
    else:
        raise argparse.ArgumentTypeError("Boolean value expected")

```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `Avg`

```
    dur_sum /= rounds
    results.append(f"Avg total dur: {dur_sum:.2f} s")
    results.append(f"Avg QPS: {(len(total_queries) / dur_sum):.2f}")
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `actual`

```
        res = client.search(
            collection_name="sift_benchmark_collection",  # Replace with the actual name of your collection
            d...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `add`

```
            if j < 1:
                ground_truth_sets_1[i].add(x)
            if j < 10:
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `add_argument`

```

    parser.add_argument(
        "-t",
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `and`

```
        for i in range(len(result)):
            if i < 1 and result[i] in ground_truth_1:
                correct_1 += 1.0
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `append`

```
                assert dims == len(vec)
                vectors.append(list(vec))
            except struct.error:
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `apply_async`

```
        for idx in range(threads):
            p.apply_async(work, args=(queries[idx], limit, "l2", "col1", "float", ef, remote, table_name))
        ...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `argparse`

```
import argparse
import functools
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `args`

```
    @functools.wraps(func)
    def wrapped_func(*args, **kwargs):
        try:
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `assert`

```
                vec = struct.unpack('{}f'.format(dims), f.read(4 * dims))
                assert dims == len(vec)
                vectors.append(list(...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)


## B

### `Benchmark`

```

    parser = argparse.ArgumentParser(description="Benchmark Infinity")

```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `Boolean`

```
    else:
        raise argparse.ArgumentTypeError("Boolean value expected")

```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `benchmark`

```
@trace_unhandled_exceptions
def work(queries, topk, metric_type, column_name, data_type, ef: int, remote: bool, table_name="sift_benchmark"):
    infi...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `bool`

```
@trace_unhandled_exceptions
def work(queries, topk, metric_type, column_name, data_type, ef: int, remote: bool, table_name="sift_benchmark"):
    infi...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `break`

```
            except struct.error:
                break
    return vectors
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)


## C

### `Count`

```
    total_queries_count = len(total_queries)
    print(f"Total Query Count: {total_queries_count}")
    for i, query in enumerate(total_queries):
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `calculate_recall_all`

```

def calculate_recall_all(ground_truth_sets_1, ground_truth_sets_10, ground_truth_sets_100, query_results):
    correct_1 = 0.0
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `client`

```
    if remote:
        client = MilvusClient(
            uri="http://localhost:19530"
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `close`

```
        )
    client.close()

```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `col1`

```
        for idx in range(threads):
            p.apply_async(work, args=(queries[idx], limit, "l2", "col1", "float", ef, remote, table_name))
        ...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `collection`

```
        )
    client.load_collection(collection_name="sift_benchmark_collection")
    for query in queries:
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `collection_name`

```
        )
    client.load_collection(collection_name="sift_benchmark_collection")
    for query in queries:
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `column_name`

```
@trace_unhandled_exceptions
def work(queries, topk, metric_type, column_name, data_type, ef: int, remote: bool, table_name="sift_benchmark"):
    infi...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `correct_1`

```
def calculate_recall_all(ground_truth_sets_1, ground_truth_sets_10, ground_truth_sets_100, query_results):
    correct_1 = 0.0
    correct_10 = 0.0
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `correct_10`

```
    correct_1 = 0.0
    correct_10 = 0.0
    correct_100 = 0.0
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `correct_100`

```
    correct_10 = 0.0
    correct_100 = 0.0

```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `current_path`

```
if __name__ == '__main__':
    current_path = os.getcwd()

```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)


## D

### `Data`

```

from pymilvus import MilvusClient, DataType

```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `DataType`

```

from pymilvus import MilvusClient, DataType

```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `Dir`

```
    data_dir = current_path + "/test/data/benchmark/" + parser.parse_args().data_set
    print(f"Data Dir: {data_dir}")

```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `Dur`

```
        results.append(f"Round {i + 1}:")
        results.append(f"Total Dur: {dur:.2f} s")
        results.append(f"Query Count: {total_queries_count...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `data`

```
@trace_unhandled_exceptions
def work(queries, topk, metric_type, column_name, data_type, ef: int, remote: bool, table_name="sift_benchmark"):
    infi...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `data_dir`

```

    data_dir = current_path + "/test/data/benchmark/" + parser.parse_args().data_set
    print(f"Data Dir: {data_dir}")
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `data_set`

```

def benchmark(threads, rounds, data_set, ef: int, limit: int, remote: bool, path):
    if not os.path.exists(path):
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `data_type`

```
@trace_unhandled_exceptions
def work(queries, topk, metric_type, column_name, data_type, ef: int, remote: bool, table_name="sift_benchmark"):
    infi...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `def`

```

def fvecs_read_all(filename):
    vectors = []
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `default`

```
        type=int,
        default=1,
        dest="threads",
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `description`

```

    parser = argparse.ArgumentParser(description="Benchmark Infinity")

```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `dest`

```
        default=1,
        dest="threads",
    )
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `diff`

```

            diff = end - start
            dur += diff
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `dims`

```
            try:
                dims = struct.unpack('i', f.read(4))[0]
                vec = struct.unpack('{}f'.format(dims), f.read(4 * dims))
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `doesn`

```
    if not os.path.exists(query_path):
        print(f"File: {query_path} doesn't exist")
        raise Exception(f"File: {query_path} doesn't exist")
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `dur`

```

    dur_sum = 0
    for i in range(rounds):
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `dur_sum`

```

    dur_sum = 0
    for i in range(rounds):
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)


## E

### `Exception`

```
        except:
            print('Exception in ' + func.__name__)
            traceback.print_exc()
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `elif`

```
            one_thread(rounds, query_path, ground_truth_path, ef, limit, remote, "sift_benchmark")
    elif data_set == "gist_1m":
        query_path ...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `else`

```

        else:
            print(f"Single-thread")
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `end`

```
                assert dims == len(vec)
                vectors.append(list(vec))
            except struct.error:
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `enumerate`

```
    print(f"Total Query Count: {total_queries_count}")
    for i, query in enumerate(total_queries):
        queries[i % threads].append(query)
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `error`

```
                vectors.append(list(vec))
            except struct.error:
                break
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `except`

```
                vectors.append(list(vec))
            except struct.error:
                break
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `exist`

```
def process_pool(threads, rounds, query_path, ef: int, limit: int, remote: bool, table_name):
    if not os.path.exists(query_path):
        print(f"F...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `exists`

```
def process_pool(threads, rounds, query_path, ef: int, limit: int, remote: bool, table_name):
    if not os.path.exists(query_path):
        print(f"F...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `expected`

```
    else:
        raise argparse.ArgumentTypeError("Boolean value expected")

```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)


## F

### `False`

```
    elif value.lower() in ("no", "false", "f", "n", "0"):
        return False
    else:
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `File`

```
    if not os.path.exists(query_path):
        print(f"File: {query_path} doesn't exist")
        raise Exception(f"File: {query_path} doesn't exist")
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `false`

```
        return True
    elif value.lower() in ("no", "false", "f", "n", "0"):
        return False
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `filename`

```

def fvecs_read_all(filename):
    vectors = []
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `float`

```
        for idx in range(threads):
            p.apply_async(work, args=(queries[idx], limit, "l2", "col1", "float", ef, remote, table_name))
        ...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `for`

```
                dims = struct.unpack('i', f.read(4))[0]
                vec = struct.unpack('{}f'.format(dims), f.read(4 * dims))
                asse...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `format`

```
                dims = struct.unpack('i', f.read(4))[0]
                vec = struct.unpack('{}f'.format(dims), f.read(4 * dims))
                asse...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `from`

```

from pymilvus import MilvusClient, DataType

```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `func`

```
import argparse
import functools
import multiprocessing
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `functools`

```
import argparse
import functools
import multiprocessing
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `fvecs`

```

def fvecs_read_all(filename):
    vectors = []
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `fvecs_read`

```

def fvecs_read_all(filename):
    vectors = []
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `fvecs_read_all`

```

def fvecs_read_all(filename):
    vectors = []
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)


## G

### `getcwd`

```
if __name__ == '__main__':
    current_path = os.getcwd()

```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `gist_1m`

```
            one_thread(rounds, query_path, ground_truth_path, ef, limit, remote, "sift_benchmark")
    elif data_set == "gist_1m":
        query_path ...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `gist_benchmark`

```
            print(f"Rounds: {rounds}")
            process_pool(threads, rounds, query_path, ef, "gist_benchmark")

```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `gist_groundtruth`

```
        query_path = path + "/gist_query.fvecs"
        ground_truth_path = path + "/gist_groundtruth.ivecs"
        if threads > 1:
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `gist_query`

```
    elif data_set == "gist_1m":
        query_path = path + "/gist_query.fvecs"
        ground_truth_path = path + "/gist_groundtruth.ivecs"
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `ground_truth_1`

```
        result = query_results[query_idx]
        ground_truth_1 = ground_truth_sets_1[query_idx]
        ground_truth_10 = ground_truth_sets_10[query...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `ground_truth_10`

```
        ground_truth_1 = ground_truth_sets_1[query_idx]
        ground_truth_10 = ground_truth_sets_10[query_idx]
        ground_truth_100 = ground_tr...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `ground_truth_100`

```
        ground_truth_10 = ground_truth_sets_10[query_idx]
        ground_truth_100 = ground_truth_sets_100[query_idx]

```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `ground_truth_path`

```

def one_thread(rounds, query_path, ground_truth_path, ef: int, limit: int, remote: bool, table_name):
    if not os.path.exists(query_path):
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `ground_truth_sets_1`

```

    ground_truth_sets_1 = [set() for _ in range(gt_count)]
    ground_truth_sets_10 = [set() for _ in range(gt_count)]
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `ground_truth_sets_10`

```
    ground_truth_sets_1 = [set() for _ in range(gt_count)]
    ground_truth_sets_10 = [set() for _ in range(gt_count)]
    ground_truth_sets_100 = [se...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `ground_truth_sets_100`

```
    ground_truth_sets_10 = [set() for _ in range(gt_count)]
    ground_truth_sets_100 = [set() for _ in range(gt_count)]

```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `gt_count`

```

    gt_count = len(vectors)
    gt_top_k = len(vectors[0])
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `gt_top_k`

```
    gt_count = len(vectors)
    gt_top_k = len(vectors[0])

```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)


## H

### `http`

```
        client = MilvusClient(
            uri="http://localhost:19530"
        )
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)


## I

### `Infinity`

```

    parser = argparse.ArgumentParser(description="Benchmark Infinity")

```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `idx`

```

    for query_idx in range(len(query_results)):
        result = query_results[query_idx]
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `import`

```
import argparse
import functools
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `infinity_obj`

```
def work(queries, topk, metric_type, column_name, data_type, ef: int, remote: bool, table_name="sift_benchmark"):
    infinity_obj = None
    if remot...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `int`

```

    # print("len(vectors): ", len(vectors))

```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `isinstance`

```
def str2bool(value):
    if isinstance(value, bool):
        return value
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `ivecs`

```
        query_path = path + "/sift_query.fvecs"
        ground_truth_path = path + "/sift_groundtruth.ivecs"
        if threads > 1:
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)


## J

### `join`

```
        p.close()
        p.join()
        end = time.time()
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)


## K

### `kwargs`

```
    @functools.wraps(func)
    def wrapped_func(*args, **kwargs):
        try:
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)


## L

### `len`

```

def fvecs_read_all(filename):
    vectors = []
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `limit`

```
            data=[query],
            limit=topk,  # Max. number of search results to return
            search_params={"metric_type": "L2", "params":...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `list`

```
                assert dims == len(vec)
                vectors.append(list(vec))
            except struct.error:
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `load_collection`

```
        )
    client.load_collection(collection_name="sift_benchmark_collection")
    for query in queries:
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `localhost`

```
        client = MilvusClient(
            uri="http://localhost:19530"
        )
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `lower`

```
        return value
    if value.lower() in ("yes", "true", "t", "y", "1"):
        return True
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)


## M

### `Max`

```
            data=[query],
            limit=topk,  # Max. number of search results to return
            search_params={"metric_type": "L2", "params":...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `MilvusClient`

```

from pymilvus import MilvusClient, DataType

```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `Multi`

```
        if threads > 1:
            print(f"Multi-threads: {threads}")
            print(f"Rounds: {rounds}")
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `match_dense`

```
            start = time.time()
            #query_builder.match_dense('col1', query_vec, 'float', 'l2', 100, {'ef': str(ef)})
            res_list = ...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `metric_type`

```
@trace_unhandled_exceptions
def work(queries, topk, metric_type, column_name, data_type, ef: int, remote: bool, table_name="sift_benchmark"):
    infi...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `multiprocessing`

```
import functools
import multiprocessing
import os
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)


## N

### `None`

```
def work(queries, topk, metric_type, column_name, data_type, ef: int, remote: bool, table_name="sift_benchmark"):
    infinity_obj = None
    if remot...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `name`

```

def fvecs_read_all(filename):
    vectors = []
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `not`

```
def process_pool(threads, rounds, query_path, ef: int, limit: int, remote: bool, table_name):
    if not os.path.exists(query_path):
        print(f"F...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `number`

```
            data=[query],
            limit=topk,  # Max. number of search results to return
            search_params={"metric_type": "L2", "params":...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)


## O

### `one_thread`

```

def one_thread(rounds, query_path, ground_truth_path, ef: int, limit: int, remote: bool, table_name):
    if not os.path.exists(query_path):
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `open`

```
    vectors = []
    with open(filename, 'rb') as f:
        while True:
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)


## P

### `Path`

```
    if not os.path.exists(path):
        print(f"Path: {path} doesn't exist")
        raise Exception(f"Path: {path} doesn't exist")
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `Pool`

```
    for i in range(rounds):
        p = multiprocessing.Pool(threads)
        start = time.time()
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `parameters`

```
            limit=topk,  # Max. number of search results to return
            search_params={"metric_type": "L2", "params": {"params": {"ef": str(ef)...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `params`

```
            limit=topk,  # Max. number of search results to return
            search_params={"metric_type": "L2", "params": {"params": {"ef": str(ef)...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `parse_args`

```

    data_dir = current_path + "/test/data/benchmark/" + parser.parse_args().data_set
    print(f"Data Dir: {data_dir}")
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `parser`

```

    parser = argparse.ArgumentParser(description="Benchmark Infinity")

```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `path`

```

def process_pool(threads, rounds, query_path, ef: int, limit: int, remote: bool, table_name):
    if not os.path.exists(query_path):
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `print`

```

    # print("len(vectors): ", len(vectors))

```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `print_exc`

```
            print('Exception in ' + func.__name__)
            traceback.print_exc()

```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `process_pool`

```

def process_pool(threads, rounds, query_path, ef: int, limit: int, remote: bool, table_name):
    if not os.path.exists(query_path):
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `pymilvus`

```

from pymilvus import MilvusClient, DataType

```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)


## Q

### `QPS`

```
        results.append(f"Query Count: {total_queries_count}")
        results.append(f"QPS: {(total_queries_count / dur):.2f}")
        dur_sum+=dur
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `Query`

```
    total_queries_count = len(total_queries)
    print(f"Total Query Count: {total_queries_count}")
    for i, query in enumerate(total_queries):
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `queries`

```
@trace_unhandled_exceptions
def work(queries, topk, metric_type, column_name, data_type, ef: int, remote: bool, table_name="sift_benchmark"):
    infi...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `query`

```

def calculate_recall_all(ground_truth_sets_1, ground_truth_sets_10, ground_truth_sets_100, query_results):
    correct_1 = 0.0
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `query_builder`

```
            start = time.time()
            #query_builder.match_dense('col1', query_vec, 'float', 'l2', 100, {'ef': str(ef)})
            res_list = ...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `query_idx`

```

    for query_idx in range(len(query_results)):
        result = query_results[query_idx]
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `query_path`

```

def process_pool(threads, rounds, query_path, ef: int, limit: int, remote: bool, table_name):
    if not os.path.exists(query_path):
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `query_results`

```

def calculate_recall_all(ground_truth_sets_1, ground_truth_sets_10, ground_truth_sets_100, query_results):
    correct_1 = 0.0
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `query_vec`

```
        dur = 0.0
        for idx, query_vec in enumerate(queries):

```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)


## R

### `Recall`

```
        results.append(f"QPS: {(len(queries) / dur):.2f}")
        results.append(f"Recall@1: {recall_1}")
        results.append(f"Recall@10: {recall...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `Replace`

```
        res = client.search(
            collection_name="sift_benchmark_collection",  # Replace with the actual name of your collection
            d...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `Round`

```
        dur = end - start
        results.append(f"Round {i + 1}:")
        results.append(f"Total Dur: {dur:.2f} s")
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `Rounds`

```
            print(f"Multi-threads: {threads}")
            print(f"Rounds: {rounds}")
            process_pool(threads, rounds, query_path, ef, limit,...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `raise`

```
        print(f"File: {query_path} doesn't exist")
        raise Exception(f"File: {query_path} doesn't exist")

```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `range`

```

    ground_truth_sets_1 = [set() for _ in range(gt_count)]
    ground_truth_sets_10 = [set() for _ in range(gt_count)]
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `read`

```

def fvecs_read_all(filename):
    vectors = []
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `read_groundtruth`

```

def read_groundtruth(filename):
    vectors = []
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `recall_1`

```

    recall_1 = correct_1 / (len(query_results) * 1)
    recall_10 = correct_10 / (len(query_results) * 10)
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `recall_10`

```
    recall_1 = correct_1 / (len(query_results) * 1)
    recall_10 = correct_10 / (len(query_results) * 10)
    recall_100 = correct_100 / (len(query_r...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `recall_100`

```
    recall_10 = correct_10 / (len(query_results) * 10)
    recall_100 = correct_100 / (len(query_results) * 100)
    return recall_1, recall_10, recal...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `remote`

```
@trace_unhandled_exceptions
def work(queries, topk, metric_type, column_name, data_type, ef: int, remote: bool, table_name="sift_benchmark"):
    infi...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `res`

```

def calculate_recall_all(ground_truth_sets_1, ground_truth_sets_10, ground_truth_sets_100, query_results):
    correct_1 = 0.0
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `res_list`

```
            #query_builder.match_dense('col1', query_vec, 'float', 'l2', 100, {'ef': str(ef)})
            res_list = client.search(
                c...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `result`

```

def calculate_recall_all(ground_truth_sets_1, ground_truth_sets_10, ground_truth_sets_100, query_results):
    correct_1 = 0.0
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `results`

```

def calculate_recall_all(ground_truth_sets_1, ground_truth_sets_10, ground_truth_sets_100, query_results):
    correct_1 = 0.0
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `return`

```
                break
    return vectors

```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `rounds`

```

def process_pool(threads, rounds, query_path, ef: int, limit: int, remote: bool, table_name):
    if not os.path.exists(query_path):
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)


## S

### `Search`

```
            limit=topk,  # Max. number of search results to return
            search_params={"metric_type": "L2", "params": {"params": {"ef": str(ef)...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `Single`

```
        else:
            print(f"Single-thread")
            print(f"Rounds: {rounds}")
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `search`

```
    for query in queries:
        res = client.search(
            collection_name="sift_benchmark_collection",  # Replace with the actual name of you...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `search_params`

```
            limit=topk,  # Max. number of search results to return
            search_params={"metric_type": "L2", "params": {"params": {"ef": str(ef)...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `set`

```

    ground_truth_sets_1 = [set() for _ in range(gt_count)]
    ground_truth_sets_10 = [set() for _ in range(gt_count)]
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `sift_1m`

```
        raise Exception(f"Path: {path} doesn't exist")
    if data_set == "sift_1m":
        query_path = path + "/sift_query.fvecs"
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `sift_benchmark`

```
@trace_unhandled_exceptions
def work(queries, topk, metric_type, column_name, data_type, ef: int, remote: bool, table_name="sift_benchmark"):
    infi...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `sift_benchmark_collection`

```
        )
    client.load_collection(collection_name="sift_benchmark_collection")
    for query in queries:
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `sift_groundtruth`

```
        query_path = path + "/sift_query.fvecs"
        ground_truth_path = path + "/sift_groundtruth.ivecs"
        if threads > 1:
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `sift_query`

```
    if data_set == "sift_1m":
        query_path = path + "/sift_query.fvecs"
        ground_truth_path = path + "/sift_groundtruth.ivecs"
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `start`

```
        p = multiprocessing.Pool(threads)
        start = time.time()
        for idx in range(threads):
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `str`

```
import os
import struct
import time
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `str2bool`

```

def str2bool(value):
    if isinstance(value, bool):
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `struct`

```
import os
import struct
import time
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)


## T

### `Total`

```
    total_queries_count = len(total_queries)
    print(f"Total Query Count: {total_queries_count}")
    for i, query in enumerate(total_queries):
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `True`

```
    with open(filename, 'rb') as f:
        while True:
            try:
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `table_name`

```
@trace_unhandled_exceptions
def work(queries, topk, metric_type, column_name, data_type, ef: int, remote: bool, table_name="sift_benchmark"):
    infi...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `test`

```

    data_dir = current_path + "/test/data/benchmark/" + parser.parse_args().data_set
    print(f"Data Dir: {data_dir}")
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `the`

```
        res = client.search(
            collection_name="sift_benchmark_collection",  # Replace with the actual name of your collection
            d...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `thread`

```

def process_pool(threads, rounds, query_path, ef: int, limit: int, remote: bool, table_name):
    if not os.path.exists(query_path):
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `threads`

```

def process_pool(threads, rounds, query_path, ef: int, limit: int, remote: bool, table_name):
    if not os.path.exists(query_path):
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `time`

```
import struct
import time
import traceback
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `topk`

```
@trace_unhandled_exceptions
def work(queries, topk, metric_type, column_name, data_type, ef: int, remote: bool, table_name="sift_benchmark"):
    infi...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `total`

```

    total_queries = fvecs_read_all(query_path)
    queries = [[] for i in range(threads)]
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `total_queries`

```

    total_queries = fvecs_read_all(query_path)
    queries = [[] for i in range(threads)]
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `total_queries_count`

```
    queries = [[] for i in range(threads)]
    total_queries_count = len(total_queries)
    print(f"Total Query Count: {total_queries_count}")
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `trace_unhandled_exceptions`

```

def trace_unhandled_exceptions(func):
    @functools.wraps(func)
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `traceback`

```
import time
import traceback

```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `true`

```
        return value
    if value.lower() in ("yes", "true", "t", "y", "1"):
        return True
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `try`

```
        while True:
            try:
                dims = struct.unpack('i', f.read(4))[0]
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `type`

```
@trace_unhandled_exceptions
def work(queries, topk, metric_type, column_name, data_type, ef: int, remote: bool, table_name="sift_benchmark"):
    infi...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)


## U

### `unpack`

```
            try:
                dims = struct.unpack('i', f.read(4))[0]
                vec = struct.unpack('{}f'.format(dims), f.read(4 * dims))
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `uri`

```
        client = MilvusClient(
            uri="http://localhost:19530"
        )
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)


## V

### `value`

```

def str2bool(value):
    if isinstance(value, bool):
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `vec`

```

def fvecs_read_all(filename):
    vectors = []
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `vectors`

```
def fvecs_read_all(filename):
    vectors = []
    with open(filename, 'rb') as f:
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)


## W

### `while`

```
    with open(filename, 'rb') as f:
        while True:
            try:
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `with`

```
    vectors = []
    with open(filename, 'rb') as f:
        while True:
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `work`

```
@trace_unhandled_exceptions
def work(queries, topk, metric_type, column_name, data_type, ef: int, remote: bool, table_name="sift_benchmark"):
    infi...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `wrapped_func`

```
    @functools.wraps(func)
    def wrapped_func(*args, **kwargs):
        try:
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `wraps`

```
def trace_unhandled_exceptions(func):
    @functools.wraps(func)
    def wrapped_func(*args, **kwargs):
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)


## Y

### `yes`

```
        return value
    if value.lower() in ("yes", "true", "t", "y", "1"):
        return True
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `yield`

```
                assert dims == len(vec)
                yield list(vec)
            except struct.error:
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)

### `your`

```
        res = client.search(
            collection_name="sift_benchmark_collection",  # Replace with the actual name of your collection
            d...
```

[↑ Back to docs](remote_benchmark_milvus_knn_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
