# Keywords Index: remote_benchmark_sparse.py

**Source:** `python/benchmark/legacy_benchmark/remote_benchmark_sparse.py`
**Total Keywords:** 206

---


## A

### `ANY`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `All`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `Apache`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `ArgumentParser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Benchmark Infinity")

```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `Avg`

```
    dur_sum /= rounds
    results.append(f"Avg Dur: {dur_sum:.2f} s")
    results.append(f"Avg Qps: {(query_mat.nrow / dur_sum):.2f}")
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `action`

```
        "--remote",
        action="store_true",
        default=True,
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `add_argument`

```

    parser.add_argument(
        "-t",
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `agreed`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `alpha`

```

def work(remote, queries, topk, alpha, beta):
    if remote:
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `and`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `apache`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `append`

```
        for _ in range(nrow + 1):
            indptr.append(struct.unpack("q", f.read(8))[0])
        indices = []
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `applicable`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `apply_async`

```
        for idx in range(threads):
            p.apply_async(work, args=(remote, queries[idx], topk, alpha, beta))
        p.close()
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `argparse`

```

import argparse
import os
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `args`

```
        for idx in range(threads):
            p.apply_async(work, args=(remote, queries[idx], topk, alpha, beta))
        p.close()
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `assert`

```
        topk1, gt = gt_read_all(gt_path)
        assert topk == topk1
        recall = calculate_recall(gt, query_results)
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `at`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)


## B

### `BASIS`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `Benchmark`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Benchmark Infinity")

```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `base_full`

```
    elif data_set == "splade_full":
        gt_path = data_dir + "/base_full.dev.gt"
    else:
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `base_small`

```
    if data_set == "splade_small":
        gt_path = data_dir + "/base_small.dev.gt"
    elif data_set == "splade_1M":
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `benchmark`

```
        infinity_obj = infinity.connect(LOCAL_INFINITY_PATH)
    table = infinity_obj.get_database("default_db").get_table("splade_benchmark")
    for...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `beta`

```

def work(remote, queries, topk, alpha, beta):
    if remote:
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `bool`

```
    beta: float,
    remote: bool,
):
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)


## C

### `CONDITIONS`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `Copyright`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `Count`

```
        results.append(f"Total Dur: {dur:.2f} s")
        results.append(f"Query Count: {total_queries_count}")
        results.append(f"QPS: {(total_...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `calculate_recall`

```

def calculate_recall(gt, query_res):
    correct = 0
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `class`

```

class SparseMatrix:
    nrow: int
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `close`

```
            p.apply_async(work, args=(remote, queries[idx], topk, alpha, beta))
        p.close()
        p.join()
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `col1`

```
        query_builder.match_sparse(
            "col1",
            SparseVector(**{"indices": indices, "values": value}),
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `common`

```
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
from infinity.common import LOCAL_HOST, LOCAL_INFINITY_PATH, SparseVector

```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `compliance`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `connect`

```
    if remote:
        infinity_obj = infinity.connect(LOCAL_HOST)
    else:
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `copy`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `correct`

```
def calculate_recall(gt, query_res):
    correct = 0
    for gt_row, query_row in zip(gt, query_res):
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `csr`

```

def csr_read_all(filename: str) -> SparseMatrix:
    if not os.path.exists(filename):
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `csr_read_all`

```

def csr_read_all(filename: str) -> SparseMatrix:
    if not os.path.exists(filename):
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `current_path`

```
):
    current_path = os.getcwd()
    data_dir = current_path + "/test/data/benchmark/splade"
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)


## D

### `Data`

```
    data_dir = current_path + "/test/data/benchmark/splade"
    print(f"Data Dir: {data_dir}")

```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `Dir`

```
    data_dir = current_path + "/test/data/benchmark/splade"
    print(f"Data Dir: {data_dir}")

```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `Dur`

```
        results.append(f"Round {i + 1}:")
        results.append(f"Total Dur: {dur:.2f} s")
        results.append(f"Query Count: {total_queries_count...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `data`

```
    indices: list[int]
    data: list[float]

```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `data_dir`

```
    current_path = os.getcwd()
    data_dir = current_path + "/test/data/benchmark/splade"
    print(f"Data Dir: {data_dir}")
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `data_set`

```
    threads: int,
    data_set: str,
    rounds: int,
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `def`

```

    def __init__(self, nrow, ncol, nnz, indptr, indices, data):
        self.nrow = nrow
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `default`

```
        infinity_obj = infinity.connect(LOCAL_INFINITY_PATH)
    table = infinity_obj.get_database("default_db").get_table("splade_benchmark")
    for...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `default_db`

```
        infinity_obj = infinity.connect(LOCAL_INFINITY_PATH)
    table = infinity_obj.get_database("default_db").get_table("splade_benchmark")
    for...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `description`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Benchmark Infinity")

```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `dest`

```
        default=1,
        dest="threads",
    )
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `dev`

```

    query_path = data_dir + "/queries.dev.csr"
    if data_set == "splade_small":
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `disconnect`

```
        query_builder.to_result()
    infinity_obj.disconnect()

```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `distributed`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `dur`

```
        end = time.time()
        dur = end - start

```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `dur_sum`

```
    results = []
    dur_sum = 0

```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)


## E

### `Exception`

```
    else:
        raise Exception("Invalid data set")

```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `either`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `elif`

```
        gt_path = data_dir + "/base_small.dev.gt"
    elif data_set == "splade_1M":
        gt_path = data_dir + "/base_1M.dev.gt"
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `else`

```
        infinity_obj = infinity.connect(LOCAL_HOST)
    else:
        infinity_obj = infinity.connect(LOCAL_INFINITY_PATH)
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `end`

```
    def at(self, i: int):
        start, end = self.indptr[i], self.indptr[i + 1]
        return self.indices[start:end], self.data[start:end]
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `except`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `exists`

```
def csr_read_all(filename: str) -> SparseMatrix:
    if not os.path.exists(filename):
        raise FileNotFoundError(f"{filename} not found")
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `express`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)


## F

### `FileNotFoundError`

```
    if not os.path.exists(filename):
        raise FileNotFoundError(f"{filename} not found")
    with open(filename, "rb") as f:
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `file`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `filename`

```

def csr_read_all(filename: str) -> SparseMatrix:
    if not os.path.exists(filename):
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `float`

```
    indices: list[int]
    data: list[float]

```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `for`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `found`

```
    if not os.path.exists(filename):
        raise FileNotFoundError(f"{filename} not found")
    with open(filename, "rb") as f:
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `from`

```
import infinity
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
from infinity.common import LOCAL_HOST, LOCAL_INFINITY_PAT...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)


## G

### `get_database`

```
        infinity_obj = infinity.connect(LOCAL_INFINITY_PATH)
    table = infinity_obj.get_database("default_db").get_table("splade_benchmark")
    for...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `get_table`

```
        infinity_obj = infinity.connect(LOCAL_INFINITY_PATH)
    table = infinity_obj.get_database("default_db").get_table("splade_benchmark")
    for...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `getcwd`

```
):
    current_path = os.getcwd()
    data_dir = current_path + "/test/data/benchmark/splade"
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `governing`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `gt_path`

```

def one_thread(remote, rounds, query_path, gt_path, alpha, beta):
    if remote:
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `gt_read_all`

```

def gt_read_all(filename: str):
    if not os.path.exists(filename):
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `gt_row`

```
    correct = 0
    for gt_row, query_row in zip(gt, query_res):
        for gt_val in gt_row:
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `gt_val`

```
    for gt_row, query_row in zip(gt, query_res):
        for gt_val in gt_row:
            if gt_val in query_row:
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)


## H

### `https`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)


## I

### `Inc`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `InfiniFlow`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `Infinity`

```
import infinity
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
from infinity.common import LOCAL_HOST, LOCAL_INFINITY_PAT...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `InfinityThriftQueryBuilder`

```
import infinity
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
from infinity.common import LOCAL_HOST, LOCAL_INFINITY_PAT...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `Invalid`

```
    else:
        raise Exception("Invalid data set")

```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `idx`

```
        start = time.time()
        for idx in range(threads):
            p.apply_async(work, args=(remote, queries[idx], topk, alpha, beta))
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `implied`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `import`

```

import argparse
import os
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `indices`

```
    indptr: list[int]
    indices: list[int]
    data: list[float]
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `indptr`

```
    nnz: int
    indptr: list[int]
    indices: list[int]
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `infinity`

```

import infinity
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `infinity_obj`

```
    if remote:
        infinity_obj = infinity.connect(LOCAL_HOST)
    else:
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `int`

```
class SparseMatrix:
    nrow: int
    ncol: int
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)


## J

### `join`

```
        p.close()
        p.join()
        end = time.time()
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)


## K

### `KIND`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)


## L

### `LICENSE`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `LOCAL_HOST`

```
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
from infinity.common import LOCAL_HOST, LOCAL_INFINITY_PATH, SparseVector

```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `LOCAL_INFINITY_PATH`

```
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
from infinity.common import LOCAL_HOST, LOCAL_INFINITY_PATH, SparseVector

```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `License`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `Licensed`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `language`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `law`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `len`

```

def csr_read_all(filename: str) -> SparseMatrix:
    if not os.path.exists(filename):
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `licenses`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `limitations`

```
# See the License for the specific language governing permissions and
# limitations under the License.

```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `list`

```
    nnz: int
    indptr: list[int]
    indices: list[int]
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)


## M

### `Multi`

```
    if threads > 1:
        print(f"Multi-thread: {threads}")
        print(f"Rounds: {rounds}")
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `match_sparse`

```
        query_builder.output(["_row_id"])
        query_builder.match_sparse(
            "col1",
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `may`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `multiprocessing`

```
import time
import multiprocessing
import struct
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)


## N

### `ncol`

```
    nrow: int
    ncol: int
    nnz: int
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `nnz`

```
    ncol: int
    nnz: int
    indptr: list[int]
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `not`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `nrow`

```
class SparseMatrix:
    nrow: int
    ncol: int
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `num`

```
    with open(filename, "rb") as f:
        num = struct.unpack("i", f.read(4))[0]
        topk = struct.unpack("i", f.read(4))[0]
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)


## O

### `obtain`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `one_thread`

```

def one_thread(remote, rounds, query_path, gt_path, alpha, beta):
    if remote:
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `open`

```
        raise FileNotFoundError(f"{filename} not found")
    with open(filename, "rb") as f:
        nrow = struct.unpack("q", f.read(8))[0]
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `org`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `output`

```
        query_builder = InfinityThriftQueryBuilder(table)
        query_builder.output(["_row_id"])
        query_builder.match_sparse(
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)


## P

### `Pool`

```
    for i in range(rounds):
        p = multiprocessing.Pool(threads)
        start = time.time()
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `parse_args`

```
    )
    args = parser.parse_args()

```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `parser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Benchmark Infinity")

```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `path`

```
def csr_read_all(filename: str) -> SparseMatrix:
    if not os.path.exists(filename):
        raise FileNotFoundError(f"{filename} not found")
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `permissions`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `print`

```
    for res in results:
        print(res)

```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `process_pool`

```

def process_pool(remote, threads, rounds, query_path, topk, alpha, beta):
    query_mat = csr_read_all(query_path)
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)


## Q

### `QPS`

```
        results.append(f"Query Count: {total_queries_count}")
        results.append(f"QPS: {(total_queries_count / dur):.2f}")
    for res in results...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `Qps`

```
    results.append(f"Avg Dur: {dur_sum:.2f} s")
    results.append(f"Avg Qps: {(query_mat.nrow / dur_sum):.2f}")

```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `Query`

```
import infinity
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
from infinity.common import LOCAL_HOST, LOCAL_INFINITY_PAT...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `queries`

```

def work(remote, queries, topk, alpha, beta):
    if remote:
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `query_builder`

```
import infinity
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
from infinity.common import LOCAL_HOST, LOCAL_INFINITY_PAT...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `query_id`

```
        dur = 0.0
        for query_id in range(query_mat.nrow):
            indices, values = query_mat.at(query_id)
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `query_mat`

```
def process_pool(remote, threads, rounds, query_path, topk, alpha, beta):
    query_mat = csr_read_all(query_path)

```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `query_path`

```

def process_pool(remote, threads, rounds, query_path, topk, alpha, beta):
    query_mat = csr_read_all(query_path)
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `query_res`

```

def calculate_recall(gt, query_res):
    correct = 0
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `query_results`

```
    for i in range(rounds):
        query_results = [[] for _ in range(query_mat.nrow)]
        dur = 0.0
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `query_row`

```
    correct = 0
    for gt_row, query_row in zip(gt, query_res):
        for gt_val in gt_row:
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)


## R

### `ROW_ID`

```

            res_list = res["ROW_ID"]
            for res in res_list:
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `Recall`

```
        results.append(f"QPS: {(query_mat.nrow / dur):.2f}")
        results.append(f"Recall@{topk}: {recall}")

```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `Round`

```

        results.append(f"Round {i + 1}:")
        results.append(f"Total Dur: {dur:.2f} s")
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `Rounds`

```
        print(f"Multi-thread: {threads}")
        print(f"Rounds: {rounds}")
        process_pool(remote, threads, rounds, query_path, topk, alpha, be...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `raise`

```
    if not os.path.exists(filename):
        raise FileNotFoundError(f"{filename} not found")
    with open(filename, "rb") as f:
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `range`

```
        indptr = []
        for _ in range(nrow + 1):
            indptr.append(struct.unpack("q", f.read(8))[0])
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `read`

```

def csr_read_all(filename: str) -> SparseMatrix:
    if not os.path.exists(filename):
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `recall`

```

def calculate_recall(gt, query_res):
    correct = 0
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `remote`

```
import infinity
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
from infinity.common import LOCAL_HOST, LOCAL_INFINITY_PAT...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `remote_thrift`

```
import infinity
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
from infinity.common import LOCAL_HOST, LOCAL_INFINITY_PAT...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `required`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `res`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `res_list`

```

            res_list = res["ROW_ID"]
            for res in res_list:
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `reserved`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `results`

```

    results = []
    total_queries_count = query_mat.nrow
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `return`

```
        start, end = self.indptr[i], self.indptr[i + 1]
        return self.indices[start:end], self.data[start:end]

```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `rights`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `rounds`

```

def process_pool(remote, threads, rounds, query_path, topk, alpha, beta):
    query_mat = csr_read_all(query_path)
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `row`

```
class SparseMatrix:
    nrow: int
    ncol: int
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)


## S

### `See`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `Single`

```
    else:
        print(f"Single-thread")
        print(f"Rounds: {rounds}")
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `SparseMatrix`

```

class SparseMatrix:
    nrow: int
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `SparseVector`

```
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
from infinity.common import LOCAL_HOST, LOCAL_INFINITY_PATH, SparseVector

```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `score`

```
            gt.append(row)
        # score = []
        # for _ in range(num):
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `self`

```

    def __init__(self, nrow, ncol, nnz, indptr, indices, data):
        self.nrow = nrow
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `set`

```
    threads: int,
    data_set: str,
    rounds: int,
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `software`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `specific`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `splade`

```
        infinity_obj = infinity.connect(LOCAL_INFINITY_PATH)
    table = infinity_obj.get_database("default_db").get_table("splade_benchmark")
    for...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `splade_benchmark`

```
        infinity_obj = infinity.connect(LOCAL_INFINITY_PATH)
    table = infinity_obj.get_database("default_db").get_table("splade_benchmark")
    for...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `splade_full`

```
        gt_path = data_dir + "/base_1M.dev.gt"
    elif data_set == "splade_full":
        gt_path = data_dir + "/base_full.dev.gt"
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `splade_small`

```
    query_path = data_dir + "/queries.dev.csr"
    if data_set == "splade_small":
        gt_path = data_dir + "/base_small.dev.gt"
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `start`

```
    def at(self, i: int):
        start, end = self.indptr[i], self.indptr[i + 1]
        return self.indices[start:end], self.data[start:end]
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `store_true`

```
        "--remote",
        action="store_true",
        default=True,
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `str`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `struct`

```
import multiprocessing
import struct

```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)


## T

### `Total`

```
        results.append(f"Round {i + 1}:")
        results.append(f"Total Dur: {dur:.2f} s")
        results.append(f"Query Count: {total_queries_count...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `True`

```
        action="store_true",
        default=True,
        dest="remote",
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `table`

```
        infinity_obj = infinity.connect(LOCAL_INFINITY_PATH)
    table = infinity_obj.get_database("default_db").get_table("splade_benchmark")
    for...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `test`

```
    current_path = os.getcwd()
    data_dir = current_path + "/test/data/benchmark/splade"
    print(f"Data Dir: {data_dir}")
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `the`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `this`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `thread`

```

def process_pool(remote, threads, rounds, query_path, topk, alpha, beta):
    query_mat = csr_read_all(query_path)
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `threads`

```

def process_pool(remote, threads, rounds, query_path, topk, alpha, beta):
    query_mat = csr_read_all(query_path)
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `time`

```
import os
import time
import multiprocessing
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `to_result`

```
        )
        query_builder.to_result()
    infinity_obj.disconnect()
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `topk`

```
        num = struct.unpack("i", f.read(4))[0]
        topk = struct.unpack("i", f.read(4))[0]
        gt = []
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `topk1`

```

        topk1, gt = gt_read_all(gt_path)
        assert topk == topk1
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `total_queries_count`

```
    results = []
    total_queries_count = query_mat.nrow

```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `type`

```
        "--threads",
        type=int,
        default=1,
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)


## U

### `Unless`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `under`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `unpack`

```
    with open(filename, "rb") as f:
        nrow = struct.unpack("q", f.read(8))[0]
        ncol = struct.unpack("q", f.read(8))[0]
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `use`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)


## V

### `Version`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `value`

```
    table = infinity_obj.get_database("default_db").get_table("splade_benchmark")
    for indices, value in queries:
        query_builder = InfinityT...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `values`

```
            "col1",
            SparseVector(**{"indices": indices, "values": value}),
            "ip",
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)


## W

### `WARRANTIES`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `WITHOUT`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `with`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `work`

```

def work(remote, queries, topk, alpha, beta):
    if remote:
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `writing`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `www`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)


## Y

### `You`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `you`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)


## Z

### `zip`

```
    correct = 0
    for gt_row, query_row in zip(gt, query_res):
        for gt_val in gt_row:
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)


## _

### `__init__`

```

    def __init__(self, nrow, ncol, nnz, indptr, indices, data):
        self.nrow = nrow
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)

### `_row_id`

```
        query_builder = InfinityThriftQueryBuilder(table)
        query_builder.output(["_row_id"])
        query_builder.match_sparse(
```

[↑ Back to docs](remote_benchmark_sparse_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
