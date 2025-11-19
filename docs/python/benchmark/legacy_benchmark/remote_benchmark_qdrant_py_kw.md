# Keywords Index: remote_benchmark_qdrant.py

**Source:** `python/benchmark/legacy_benchmark/remote_benchmark_qdrant.py`
**Total Keywords:** 152

---


## A

### `ArgumentParser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Benchmark Infinity")

```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `Avg`

```
    dur_sum /= rounds
    results.append(f"Avg Dur: {dur_sum:.2f} s")
    results.append(f"Avg Qps: {(query_mat.nrow / dur_sum):.2f}")
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `action`

```
        "--remote",
        action="store_true",
        default=True,
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `add_argument`

```

    parser.add_argument(
        "-t",
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `alpha`

```

def work(remote, queries, topk, alpha, beta):
    if remote:
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `append`

```
        for _ in range(nrow + 1):
            indptr.append(struct.unpack("q", f.read(8))[0])
        indices = []
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `apply_async`

```
        for idx in range(threads):
            p.apply_async(work, args=(remote, queries[idx], topk, alpha, beta))
        p.close()
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `argparse`

```
import argparse
import os
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `args`

```
        for idx in range(threads):
            p.apply_async(work, args=(remote, queries[idx], topk, alpha, beta))
        p.close()
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `assert`

```
        topk1, gt = gt_read_all(gt_path)
        assert topk == topk1
        assert len(res_list) == topk
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `at`

```

class SparseMatrix:
    nrow: int
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)


## B

### `Benchmark`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Benchmark Infinity")

```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `base_full`

```
    elif data_set == "splade_full":
        gt_path = data_dir + "/base_full.dev.gt"
    else:
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `base_small`

```
    if data_set == "splade_small":
        gt_path = data_dir + "/base_small.dev.gt"
    elif data_set == "splade_1M":
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `benchmark`

```
        res = client.search(
            collection_name="splade_benchmark_collection",
            query_vector=models.NamedSparseVector(
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `beta`

```

def work(remote, queries, topk, alpha, beta):
    if remote:
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `bool`

```
    beta: float,
    remote: bool,
):
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)


## C

### `Count`

```
        results.append(f"Total Dur: {dur:.2f} s")
        results.append(f"Query Count: {total_queries_count}")
        results.append(f"QPS: {(total_...
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `calculate_recall`

```

def calculate_recall(gt, query_res):
    correct = 0
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `class`

```

class SparseMatrix:
    nrow: int
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `client`

```

from qdrant_client import QdrantClient, models
from qdrant_client.models import PointStruct
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `close`

```
            p.apply_async(work, args=(remote, queries[idx], topk, alpha, beta))
        p.close()
        p.join()
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `collection_name`

```
        res = client.search(
            collection_name="splade_benchmark_collection",
            query_vector=models.NamedSparseVector(
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `correct`

```
def calculate_recall(gt, query_res):
    correct = 0
    for gt_row, query_row in zip(gt, query_res):
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `csr`

```

def csr_read_all(filename: str) -> SparseMatrix:
    if not os.path.exists(filename):
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `csr_read_all`

```

def csr_read_all(filename: str) -> SparseMatrix:
    if not os.path.exists(filename):
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `current_path`

```
):
    current_path = os.getcwd()
    data_dir = current_path + "/test/data/benchmark/splade"
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)


## D

### `Data`

```
    data_dir = current_path + "/test/data/benchmark/splade"
    print(f"Data Dir: {data_dir}")

```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `Dir`

```
    data_dir = current_path + "/test/data/benchmark/splade"
    print(f"Data Dir: {data_dir}")

```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `Distance`

```
from qdrant_client.models import PointStruct
from qdrant_client.models import Distance, VectorParams

```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `Dur`

```
        results.append(f"Round {i + 1}:")
        results.append(f"Total Dur: {dur:.2f} s")
        results.append(f"Query Count: {total_queries_count...
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `data`

```
    indices: list[int]
    data: list[float]

```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `data_dir`

```
    current_path = os.getcwd()
    data_dir = current_path + "/test/data/benchmark/splade"
    print(f"Data Dir: {data_dir}")
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `data_set`

```
    threads: int,
    data_set: str,
    rounds: int,
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `def`

```

    def __init__(self, nrow, ncol, nnz, indptr, indices, data):
        self.nrow = nrow
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `default`

```
        type=int,
        default=1,
        dest="threads",
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `delete_collection`

```

    #client.delete_collection("splade_benchmark_collection")

```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `description`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Benchmark Infinity")

```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `dest`

```
        default=1,
        dest="threads",
    )
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `dev`

```

    query_path = data_dir + "/queries.dev.csr"
    if data_set == "splade_small":
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `dur`

```
        end = time.time()
        dur = end - start

```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `dur_sum`

```
    results = []
    dur_sum = 0

```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)


## E

### `Exception`

```
    else:
        raise Exception("Invalid data set")

```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `elif`

```
        gt_path = data_dir + "/base_small.dev.gt"
    elif data_set == "splade_1M":
        gt_path = data_dir + "/base_1M.dev.gt"
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `else`

```
        gt_path = data_dir + "/base_full.dev.gt"
    else:
        raise Exception("Invalid data set")
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `end`

```
    def at(self, i: int):
        start, end = self.indptr[i], self.indptr[i + 1]
        return self.indices[start:end], self.data[start:end]
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `exists`

```
def csr_read_all(filename: str) -> SparseMatrix:
    if not os.path.exists(filename):
        raise FileNotFoundError(f"{filename} not found")
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)


## F

### `FileNotFoundError`

```
    if not os.path.exists(filename):
        raise FileNotFoundError(f"{filename} not found")
    with open(filename, "rb") as f:
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `filename`

```

def csr_read_all(filename: str) -> SparseMatrix:
    if not os.path.exists(filename):
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `float`

```
    indices: list[int]
    data: list[float]

```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `for`

```
        indptr = []
        for _ in range(nrow + 1):
            indptr.append(struct.unpack("q", f.read(8))[0])
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `found`

```
    if not os.path.exists(filename):
        raise FileNotFoundError(f"{filename} not found")
    with open(filename, "rb") as f:
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `from`

```

from qdrant_client import QdrantClient, models
from qdrant_client.models import PointStruct
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)


## G

### `getcwd`

```
):
    current_path = os.getcwd()
    data_dir = current_path + "/test/data/benchmark/splade"
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `gt_path`

```

def one_thread(remote, rounds, query_path, gt_path, alpha, beta):
    if remote:
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `gt_read_all`

```

def gt_read_all(filename: str):
    if not os.path.exists(filename):
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `gt_row`

```
    correct = 0
    for gt_row, query_row in zip(gt, query_res):
        for gt_val in gt_row:
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `gt_val`

```
    for gt_row, query_row in zip(gt, query_res):
        for gt_val in gt_row:
            if gt_val in query_row:
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)


## H

### `host`

```
    if remote:
        client = QdrantClient(host="localhost", port=6333)

```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)


## I

### `Infinity`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Benchmark Infinity")

```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `Invalid`

```
    else:
        raise Exception("Invalid data set")

```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `idx`

```
        start = time.time()
        for idx in range(threads):
            p.apply_async(work, args=(remote, queries[idx], topk, alpha, beta))
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `import`

```
import argparse
import os
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `indices`

```
    indptr: list[int]
    indices: list[int]
    data: list[float]
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `indptr`

```
    nnz: int
    indptr: list[int]
    indices: list[int]
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `int`

```
from qdrant_client import QdrantClient, models
from qdrant_client.models import PointStruct
from qdrant_client.models import Distance, VectorParams
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)


## J

### `join`

```
        p.close()
        p.join()
        end = time.time()
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)


## L

### `len`

```

def csr_read_all(filename: str) -> SparseMatrix:
    if not os.path.exists(filename):
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `limit`

```
            ),
            limit = topk
        )
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `list`

```
    nnz: int
    indptr: list[int]
    indices: list[int]
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `localhost`

```
    if remote:
        client = QdrantClient(host="localhost", port=6333)

```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)


## M

### `Multi`

```
    if threads > 1:
        print(f"Multi-thread: {threads}")
        print(f"Rounds: {rounds}")
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `models`

```

from qdrant_client import QdrantClient, models
from qdrant_client.models import PointStruct
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `multiprocessing`

```
import time
import multiprocessing
import struct
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)


## N

### `NamedSparseVector`

```
            collection_name="splade_benchmark_collection",
            query_vector=models.NamedSparseVector(
                name="text",
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `name`

```

def csr_read_all(filename: str) -> SparseMatrix:
    if not os.path.exists(filename):
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `ncol`

```
    nrow: int
    ncol: int
    nnz: int
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `nnz`

```
    ncol: int
    nnz: int
    indptr: list[int]
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `not`

```
def csr_read_all(filename: str) -> SparseMatrix:
    if not os.path.exists(filename):
        raise FileNotFoundError(f"{filename} not found")
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `nrow`

```
class SparseMatrix:
    nrow: int
    ncol: int
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `num`

```
    with open(filename, "rb") as f:
        num = struct.unpack("i", f.read(4))[0]
        topk = struct.unpack("i", f.read(4))[0]
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)


## O

### `one_thread`

```

def one_thread(remote, rounds, query_path, gt_path, alpha, beta):
    if remote:
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `open`

```
        raise FileNotFoundError(f"{filename} not found")
    with open(filename, "rb") as f:
        nrow = struct.unpack("q", f.read(8))[0]
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)


## P

### `PointStruct`

```
from qdrant_client import QdrantClient, models
from qdrant_client.models import PointStruct
from qdrant_client.models import Distance, VectorParams
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `Pool`

```
    for i in range(rounds):
        p = multiprocessing.Pool(threads)
        start = time.time()
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `parse_args`

```
    )
    args = parser.parse_args()

```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `parser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Benchmark Infinity")

```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `path`

```
def csr_read_all(filename: str) -> SparseMatrix:
    if not os.path.exists(filename):
        raise FileNotFoundError(f"{filename} not found")
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `port`

```
import argparse
import os
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `print`

```
    for res in results:
        print(res)

```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `process_pool`

```

def process_pool(remote, threads, rounds, query_path, topk, alpha, beta):
    query_mat = csr_read_all(query_path)
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)


## Q

### `QPS`

```
        results.append(f"Query Count: {total_queries_count}")
        results.append(f"QPS: {(total_queries_count / dur):.2f}")
    for res in results...
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `QdrantClient`

```

from qdrant_client import QdrantClient, models
from qdrant_client.models import PointStruct
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `Qps`

```
    results.append(f"Avg Dur: {dur_sum:.2f} s")
    results.append(f"Avg Qps: {(query_mat.nrow / dur_sum):.2f}")

```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `Query`

```
        results.append(f"Total Dur: {dur:.2f} s")
        results.append(f"Query Count: {total_queries_count}")
        results.append(f"QPS: {(total_...
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `qdrant_client`

```

from qdrant_client import QdrantClient, models
from qdrant_client.models import PointStruct
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `queries`

```

def work(remote, queries, topk, alpha, beta):
    if remote:
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `query_id`

```
        dur = 0.0
        for query_id in range(query_mat.nrow):
            indices, values = query_mat.at(query_id)
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `query_mat`

```
def process_pool(remote, threads, rounds, query_path, topk, alpha, beta):
    query_mat = csr_read_all(query_path)

```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `query_path`

```

def process_pool(remote, threads, rounds, query_path, topk, alpha, beta):
    query_mat = csr_read_all(query_path)
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `query_res`

```

def calculate_recall(gt, query_res):
    correct = 0
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `query_results`

```
    for i in range(rounds):
        query_results = [[] for _ in range(query_mat.nrow)]
        dur = 0.0
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `query_row`

```
    correct = 0
    for gt_row, query_row in zip(gt, query_res):
        for gt_val in gt_row:
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `query_vector`

```
            collection_name="splade_benchmark_collection",
            query_vector=models.NamedSparseVector(
                name="text",
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)


## R

### `Recall`

```
        results.append(f"QPS: {(query_mat.nrow / dur):.2f}")
        results.append(f"Recall@{topk}: {recall}")

```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `Round`

```

        results.append(f"Round {i + 1}:")
        results.append(f"Total Dur: {dur:.2f} s")
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `Rounds`

```
        print(f"Multi-thread: {threads}")
        print(f"Rounds: {rounds}")
        process_pool(remote, threads, rounds, query_path, topk, alpha, be...
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `raise`

```
    if not os.path.exists(filename):
        raise FileNotFoundError(f"{filename} not found")
    with open(filename, "rb") as f:
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `range`

```
        indptr = []
        for _ in range(nrow + 1):
            indptr.append(struct.unpack("q", f.read(8))[0])
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `read`

```

def csr_read_all(filename: str) -> SparseMatrix:
    if not os.path.exists(filename):
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `recall`

```

def calculate_recall(gt, query_res):
    correct = 0
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `remote`

```

def work(remote, queries, topk, alpha, beta):
    if remote:
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `res`

```
    for indices, values in queries:
        res = client.search(
            collection_name="splade_benchmark_collection",
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `res_list`

```
            start = time.time()
            res_list  = client.search(
                collection_name="splade_benchmark_collection",
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `results`

```

    results = []
    total_queries_count = query_mat.nrow
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `return`

```
        start, end = self.indptr[i], self.indptr[i + 1]
        return self.indices[start:end], self.data[start:end]

```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `rounds`

```

def process_pool(remote, threads, rounds, query_path, topk, alpha, beta):
    query_mat = csr_read_all(query_path)
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `row`

```
class SparseMatrix:
    nrow: int
    ncol: int
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)


## S

### `Single`

```
    else:
        print(f"Single-thread")
        print(f"Rounds: {rounds}")
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `SparseMatrix`

```

class SparseMatrix:
    nrow: int
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `SparseVector`

```
            collection_name="splade_benchmark_collection",
            query_vector=models.NamedSparseVector(
                name="text",
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `score`

```
            gt.append(row)
        # score = []
        # for _ in range(num):
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `search`

```
    for indices, values in queries:
        res = client.search(
            collection_name="splade_benchmark_collection",
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `self`

```

    def __init__(self, nrow, ncol, nnz, indptr, indices, data):
        self.nrow = nrow
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `set`

```
    threads: int,
    data_set: str,
    rounds: int,
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `splade`

```
        res = client.search(
            collection_name="splade_benchmark_collection",
            query_vector=models.NamedSparseVector(
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `splade_benchmark_collection`

```
        res = client.search(
            collection_name="splade_benchmark_collection",
            query_vector=models.NamedSparseVector(
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `splade_full`

```
        gt_path = data_dir + "/base_1M.dev.gt"
    elif data_set == "splade_full":
        gt_path = data_dir + "/base_full.dev.gt"
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `splade_small`

```
    query_path = data_dir + "/queries.dev.csr"
    if data_set == "splade_small":
        gt_path = data_dir + "/base_small.dev.gt"
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `start`

```
    def at(self, i: int):
        start, end = self.indptr[i], self.indptr[i + 1]
        return self.indices[start:end], self.data[start:end]
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `store_true`

```
        "--remote",
        action="store_true",
        default=True,
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `str`

```
import multiprocessing
import struct

```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `struct`

```
import multiprocessing
import struct

```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)


## T

### `Total`

```
        results.append(f"Round {i + 1}:")
        results.append(f"Total Dur: {dur:.2f} s")
        results.append(f"Query Count: {total_queries_count...
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `True`

```
        action="store_true",
        default=True,
        dest="remote",
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `test`

```
    current_path = os.getcwd()
    data_dir = current_path + "/test/data/benchmark/splade"
    print(f"Data Dir: {data_dir}")
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `text`

```
            query_vector=models.NamedSparseVector(
                name="text",
                vector=models.SparseVector(
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `thread`

```

def process_pool(remote, threads, rounds, query_path, topk, alpha, beta):
    query_mat = csr_read_all(query_path)
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `threads`

```

def process_pool(remote, threads, rounds, query_path, topk, alpha, beta):
    query_mat = csr_read_all(query_path)
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `time`

```
import os
import time
import multiprocessing
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `topk`

```
        num = struct.unpack("i", f.read(4))[0]
        topk = struct.unpack("i", f.read(4))[0]
        gt = []
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `topk1`

```

        topk1, gt = gt_read_all(gt_path)
        assert topk == topk1
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `total_queries_count`

```
    results = []
    total_queries_count = query_mat.nrow

```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `type`

```
        "--threads",
        type=int,
        default=1,
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)


## U

### `unpack`

```
    with open(filename, "rb") as f:
        nrow = struct.unpack("q", f.read(8))[0]
        ncol = struct.unpack("q", f.read(8))[0]
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)


## V

### `VectorParams`

```
from qdrant_client.models import PointStruct
from qdrant_client.models import Distance, VectorParams

```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `values`

```

    for indices, values in queries:
        res = client.search(
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `vector`

```
            collection_name="splade_benchmark_collection",
            query_vector=models.NamedSparseVector(
                name="text",
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)


## W

### `with`

```
        raise FileNotFoundError(f"{filename} not found")
    with open(filename, "rb") as f:
        nrow = struct.unpack("q", f.read(8))[0]
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)

### `work`

```

def work(remote, queries, topk, alpha, beta):
    if remote:
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)


## Z

### `zip`

```
    correct = 0
    for gt_row, query_row in zip(gt, query_res):
        for gt_val in gt_row:
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)


## _

### `__init__`

```

    def __init__(self, nrow, ncol, nnz, indptr, indices, data):
        self.nrow = nrow
```

[↑ Back to docs](remote_benchmark_qdrant_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
