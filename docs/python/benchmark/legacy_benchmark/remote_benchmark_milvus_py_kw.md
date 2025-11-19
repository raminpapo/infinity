# Keywords Index: remote_benchmark_milvus.py

**Source:** `python/benchmark/legacy_benchmark/remote_benchmark_milvus.py`
**Total Keywords:** 134

---


## A

### `ArgumentParser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Benchmark Infinity")

```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `Avg`

```
    dur_sum /= rounds
    results.append(f"Avg Dur: {dur_sum:.2f} s")
    results.append(f"Avg Qps: {(query_mat.nrow / dur_sum):.2f}")
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `action`

```
        "--remote",
        action="store_true",
        default=True,
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `add_argument`

```

    parser.add_argument(
        "-t",
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `alpha`

```

def work(remote, queries, topk, alpha, beta):
    if remote:
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `append`

```
        for i, j in zip(indices, values):
            query_vector.append((i, j))
        res = client.search(
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `apply_async`

```
        for idx in range(threads):
            p.apply_async(work, args=(remote, queries[idx], topk, alpha, beta))
        p.close()
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `argparse`

```
import argparse
import os
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `args`

```
        for idx in range(threads):
            p.apply_async(work, args=(remote, queries[idx], topk, alpha, beta))
        p.close()
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `assert`

```
        topk1, gt = gt_read_all(gt_path)
        assert topk == topk1
        recall = calculate_recall(gt, query_results)
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)


## B

### `Benchmark`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Benchmark Infinity")

```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `base_full`

```
    elif data_set == "splade_full":
        gt_path = data_dir + "/base_full.dev.gt"
    else:
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `base_small`

```
    if data_set == "splade_small":
        gt_path = data_dir + "/base_small.dev.gt"
    elif data_set == "splade_1M":
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `benchmark`

```
        )
    client.load_collection(collection_name="splade_benchmark_collection")
    for indices, values in queries:
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `beta`

```

def work(remote, queries, topk, alpha, beta):
    if remote:
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `bool`

```
    beta: float,
    remote: bool,
):
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)


## C

### `Count`

```
        results.append(f"Total Dur: {dur:.2f} s")
        results.append(f"Query Count: {total_queries_count}")
        results.append(f"QPS: {(total_...
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `calculate_recall`

```

def calculate_recall(gt, query_res):
    correct = 0
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `client`

```
    if remote:
        client = MilvusClient(
            uri="http://localhost:19530"
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `close`

```
    #client.release_collection(collection_name="splade_benchmark_collection")
    client.close()

```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `collection_name`

```
        )
    client.load_collection(collection_name="splade_benchmark_collection")
    for indices, values in queries:
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `connections`

```
from pymilvus import MilvusClient, DataType
from pymilvus import connections, db

```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `correct`

```
def calculate_recall(gt, query_res):
    correct = 0
    for gt_row, query_row in zip(gt, query_res):
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `csr`

```

from utils import SparseMatrix, csr_read_all, gt_read_all

```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `csr_read_all`

```

from utils import SparseMatrix, csr_read_all, gt_read_all

```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `current_path`

```
):
    current_path = os.getcwd()
    data_dir = current_path + "/test/data/benchmark/splade"
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)


## D

### `Data`

```

from pymilvus import MilvusClient, DataType
from pymilvus import connections, db
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `DataType`

```

from pymilvus import MilvusClient, DataType
from pymilvus import connections, db
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `Dir`

```
    data_dir = current_path + "/test/data/benchmark/splade"
    print(f"Data Dir: {data_dir}")

```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `Dur`

```
        results.append(f"Round {i + 1}:")
        results.append(f"Total Dur: {dur:.2f} s")
        results.append(f"Query Count: {total_queries_count...
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `data`

```
            collection_name="splade_benchmark_collection",
            data=[query_vector],
            limit=topk,  # Max. number of search results t...
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `data_dir`

```
    current_path = os.getcwd()
    data_dir = current_path + "/test/data/benchmark/splade"
    print(f"Data Dir: {data_dir}")
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `data_set`

```
    threads: int,
    data_set: str,
    rounds: int,
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `def`

```

def work(remote, queries, topk, alpha, beta):
    if remote:
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `default`

```
        type=int,
        default=1,
        dest="threads",
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `delete_collection`

```

    #client.delete_collection("splade_benchmark_collection")

```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `description`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Benchmark Infinity")

```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `dest`

```
        default=1,
        dest="threads",
    )
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `dev`

```

    query_path = data_dir + "/queries.dev.csr"
    if data_set == "splade_small":
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `drop_ratio_search`

```
            limit=topk,  # Max. number of search results to return
            search_params={"metric_type": "IP", "params": {"drop_ratio_search": 0.2...
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `dur`

```
        end = time.time()
        dur = end - start

```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `dur_sum`

```
    results = []
    dur_sum = 0

```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)


## E

### `Exception`

```
    else:
        raise Exception("Invalid data set")

```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `elif`

```
        gt_path = data_dir + "/base_small.dev.gt"
    elif data_set == "splade_1M":
        gt_path = data_dir + "/base_1M.dev.gt"
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `else`

```
        gt_path = data_dir + "/base_full.dev.gt"
    else:
        raise Exception("Invalid data set")
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `end`

```
        for i, j in zip(indices, values):
            query_vector.append((i, j))
        res = client.search(
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)


## F

### `finished`

```
        #client.release_collection(collection_name="splade_benchmark_collection")
        print(f"Round {i + 1} finished\n")
        topk1, gt = gt_re...
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `float`

```
    topk: int,
    alpha: float,
    beta: float,
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `for`

```
    client.load_collection(collection_name="splade_benchmark_collection")
    for indices, values in queries:
        query_vector = []
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `from`

```

from pymilvus import MilvusClient, DataType
from pymilvus import connections, db
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)


## G

### `getcwd`

```
):
    current_path = os.getcwd()
    data_dir = current_path + "/test/data/benchmark/splade"
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `gt_path`

```

def one_thread(remote, rounds, query_path, gt_path, alpha, beta):
    if remote:
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `gt_read_all`

```

from utils import SparseMatrix, csr_read_all, gt_read_all

```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `gt_row`

```
    correct = 0
    for gt_row, query_row in zip(gt, query_res):
        for gt_val in gt_row:
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `gt_val`

```
    for gt_row, query_row in zip(gt, query_res):
        for gt_val in gt_row:
            if gt_val in query_row:
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)


## H

### `http`

```
        client = MilvusClient(
            uri="http://localhost:19530"
        )
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)


## I

### `Infinity`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Benchmark Infinity")

```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `Invalid`

```
    else:
        raise Exception("Invalid data set")

```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `idx`

```
        start = time.time()
        for idx in range(threads):
            p.apply_async(work, args=(remote, queries[idx], topk, alpha, beta))
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `import`

```
import argparse
import os
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `indices`

```
    client.load_collection(collection_name="splade_benchmark_collection")
    for indices, values in queries:
        query_vector = []
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `int`

```
    for res in results:
        print(res)

```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)


## J

### `join`

```
        p.close()
        p.join()
        end = time.time()
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)


## L

### `len`

```
                correct += 1
    return correct / (len(gt) * len(gt[0]))

```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `limit`

```
            data=[query_vector],
            limit=topk,  # Max. number of search results to return
            search_params={"metric_type": "IP", "p...
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `load_collection`

```
        )
    client.load_collection(collection_name="splade_benchmark_collection")
    for indices, values in queries:
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `localhost`

```
        client = MilvusClient(
            uri="http://localhost:19530"
        )
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)


## M

### `Max`

```
            data=[query_vector],
            limit=topk,  # Max. number of search results to return
            search_params={"metric_type": "IP", "p...
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `MilvusClient`

```

from pymilvus import MilvusClient, DataType
from pymilvus import connections, db
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `Multi`

```
    if threads > 1:
        print(f"Multi-thread: {threads}")
        print(f"Rounds: {rounds}")
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `metric_type`

```
            limit=topk,  # Max. number of search results to return
            search_params={"metric_type": "IP", "params": {"drop_ratio_search": 0.2...
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `multiprocessing`

```
import time
import multiprocessing
import struct
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)


## N

### `nrow`

```
    queries = [[] for _ in range(threads)]
    for i in range(query_mat.nrow):
        queries[i % threads].append(query_mat.at(i))
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `number`

```
            data=[query_vector],
            limit=topk,  # Max. number of search results to return
            search_params={"metric_type": "IP", "p...
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)


## O

### `one_thread`

```

def one_thread(remote, rounds, query_path, gt_path, alpha, beta):
    if remote:
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)


## P

### `Pool`

```
    for i in range(rounds):
        p = multiprocessing.Pool(threads)
        start = time.time()
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `params`

```
            limit=topk,  # Max. number of search results to return
            search_params={"metric_type": "IP", "params": {"drop_ratio_search": 0.2...
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `parse_args`

```
    )
    args = parser.parse_args()

```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `parser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Benchmark Infinity")

```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `print`

```
    for res in results:
        print(res)

```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `process_pool`

```

def process_pool(remote, threads, rounds, query_path, topk, alpha, beta):
    query_mat = csr_read_all(query_path)
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `pymilvus`

```

from pymilvus import MilvusClient, DataType
from pymilvus import connections, db
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)


## Q

### `QPS`

```
        results.append(f"Query Count: {total_queries_count}")
        results.append(f"QPS: {(total_queries_count / dur):.2f}")
    for res in results...
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `Qps`

```
    results.append(f"Avg Dur: {dur_sum:.2f} s")
    results.append(f"Avg Qps: {(query_mat.nrow / dur_sum):.2f}")

```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `Query`

```
        results.append(f"Total Dur: {dur:.2f} s")
        results.append(f"Query Count: {total_queries_count}")
        results.append(f"QPS: {(total_...
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `queries`

```

def work(remote, queries, topk, alpha, beta):
    if remote:
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `query_id`

```

        for query_id in range(query_mat.nrow):
            indices, values = query_mat.at(query_id)
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `query_mat`

```
def process_pool(remote, threads, rounds, query_path, topk, alpha, beta):
    query_mat = csr_read_all(query_path)

```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `query_path`

```

def process_pool(remote, threads, rounds, query_path, topk, alpha, beta):
    query_mat = csr_read_all(query_path)
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `query_res`

```

def calculate_recall(gt, query_res):
    correct = 0
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `query_results`

```
    for i in range(rounds):
        query_results = [[] for _ in range(query_mat.nrow)]
        dur = 0.0
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `query_row`

```
    correct = 0
    for gt_row, query_row in zip(gt, query_res):
        for gt_val in gt_row:
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `query_vector`

```
    for indices, values in queries:
        query_vector = []
        for i, j in zip(indices, values):
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)


## R

### `Recall`

```
        results.append(f"QPS: {(query_mat.nrow / dur):.2f}")
        results.append(f"Recall@{topk}: {recall}")

```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `Round`

```

        results.append(f"Round {i + 1}:")
        results.append(f"Total Dur: {dur:.2f} s")
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `Rounds`

```
        print(f"Multi-thread: {threads}")
        print(f"Rounds: {rounds}")
        process_pool(remote, threads, rounds, query_path, topk, alpha, be...
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `raise`

```
    else:
        raise Exception("Invalid data set")

```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `range`

```

    queries = [[] for _ in range(threads)]
    for i in range(query_mat.nrow):
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `recall`

```

def calculate_recall(gt, query_res):
    correct = 0
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `release_collection`

```
        )
    #client.release_collection(collection_name="splade_benchmark_collection")
    client.close()
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `remote`

```

def work(remote, queries, topk, alpha, beta):
    if remote:
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `res`

```
            query_vector.append((i, j))
        res = client.search(
            collection_name="splade_benchmark_collection",
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `res_list`

```
            start = time.time()
            res_list  = client.search(
                collection_name="splade_benchmark_collection",
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `results`

```
            data=[query_vector],
            limit=topk,  # Max. number of search results to return
            search_params={"metric_type": "IP", "p...
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `return`

```
            data=[query_vector],
            limit=topk,  # Max. number of search results to return
            search_params={"metric_type": "IP", "p...
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `rounds`

```

def process_pool(remote, threads, rounds, query_path, topk, alpha, beta):
    query_mat = csr_read_all(query_path)
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)


## S

### `Single`

```
    else:
        print(f"Single-thread")
        print(f"Rounds: {rounds}")
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `SparseMatrix`

```

from utils import SparseMatrix, csr_read_all, gt_read_all

```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `search`

```
            query_vector.append((i, j))
        res = client.search(
            collection_name="splade_benchmark_collection",
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `search_params`

```
            limit=topk,  # Max. number of search results to return
            search_params={"metric_type": "IP", "params": {"drop_ratio_search": 0.2...
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `set`

```
    threads: int,
    data_set: str,
    rounds: int,
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `splade`

```
        )
    client.load_collection(collection_name="splade_benchmark_collection")
    for indices, values in queries:
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `splade_benchmark_collection`

```
        )
    client.load_collection(collection_name="splade_benchmark_collection")
    for indices, values in queries:
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `splade_full`

```
        gt_path = data_dir + "/base_1M.dev.gt"
    elif data_set == "splade_full":
        gt_path = data_dir + "/base_full.dev.gt"
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `splade_small`

```
    query_path = data_dir + "/queries.dev.csr"
    if data_set == "splade_small":
        gt_path = data_dir + "/base_small.dev.gt"
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `start`

```
        p = multiprocessing.Pool(threads)
        start = time.time()
        for idx in range(threads):
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `store_true`

```
        "--remote",
        action="store_true",
        default=True,
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `str`

```
import multiprocessing
import struct

```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `struct`

```
import multiprocessing
import struct

```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)


## T

### `Total`

```
        results.append(f"Round {i + 1}:")
        results.append(f"Total Dur: {dur:.2f} s")
        results.append(f"Query Count: {total_queries_count...
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `True`

```
        action="store_true",
        default=True,
        dest="remote",
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `test`

```
    current_path = os.getcwd()
    data_dir = current_path + "/test/data/benchmark/splade"
    print(f"Data Dir: {data_dir}")
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `thread`

```

def process_pool(remote, threads, rounds, query_path, topk, alpha, beta):
    query_mat = csr_read_all(query_path)
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `threads`

```

def process_pool(remote, threads, rounds, query_path, topk, alpha, beta):
    query_mat = csr_read_all(query_path)
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `time`

```
import os
import time
import multiprocessing
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `topk`

```

def work(remote, queries, topk, alpha, beta):
    if remote:
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `topk1`

```
        print(f"Round {i + 1} finished\n")
        topk1, gt = gt_read_all(gt_path)
        assert topk == topk1
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `total_queries_count`

```
    results = []
    total_queries_count = query_mat.nrow

```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `type`

```
            limit=topk,  # Max. number of search results to return
            search_params={"metric_type": "IP", "params": {"drop_ratio_search": 0.2...
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)


## U

### `uri`

```
        client = MilvusClient(
            uri="http://localhost:19530"
        )
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)

### `utils`

```

from utils import SparseMatrix, csr_read_all, gt_read_all

```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)


## V

### `values`

```
    client.load_collection(collection_name="splade_benchmark_collection")
    for indices, values in queries:
        query_vector = []
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)


## W

### `work`

```

def work(remote, queries, topk, alpha, beta):
    if remote:
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)


## Z

### `zip`

```
        query_vector = []
        for i, j in zip(indices, values):
            query_vector.append((i, j))
```

[↑ Back to docs](remote_benchmark_milvus_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
