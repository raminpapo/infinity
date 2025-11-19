# Keywords Index: remote_benchmark_knn.py

**Source:** `python/benchmark/legacy_benchmark/remote_benchmark_knn.py`
**Total Keywords:** 229

---


## A

### `ANY`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `All`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `Apache`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `ArgumentParser`

```

    parser = argparse.ArgumentParser(description="Benchmark Infinity")

```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `Avg`

```
    print(f"Round result [1, {rounds}]:")
    print(f"ef: {ef}, Avg total dur: {dur_sum:.2f} s, Avg QPS: {(total_queries_count / dur_sum):.2f}")

```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `add`

```
            if j < 1:
                ground_truth_sets_1[i].add(x)
            if j < 10:
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `add_argument`

```

    parser.add_argument("-t", "--threads", type=int, default=1, dest="threads")
    parser.add_argument("-r", "--rounds", type=int, default=5, dest="...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `agreed`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `and`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `apache`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `append`

```
                assert dims == len(vec)
                vectors.append(list(vec))
            except struct.error:
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `applicable`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `apply_async`

```
        for idx in range(threads):
            p.apply_async(work, args=(queries[idx], 100, "l2", "col1", "float", ef, table_name))
        p.close()
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `argparse`

```

import argparse
import functools
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `args`

```
    @functools.wraps(func)
    def wrapped_func(*args, **kwargs):
        try:
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `assert`

```
                vec = struct.unpack('{}f'.format(dims), f.read(4 * dims))
                assert dims == len(vec)
                vectors.append(list(...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)


## B

### `BASIS`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `Benchmark`

```

    parser = argparse.ArgumentParser(description="Benchmark Infinity")

```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `benchmark`

```
@trace_unhandled_exceptions
def work(queries, topk, metric_type, column_name, data_type, ef: int, table_name="sift_benchmark"):
    infinity_obj = inf...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `break`

```
            except struct.error:
                break
    return vectors
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)


## C

### `CONDITIONS`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `Copyright`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `Count`

```
    total_queries_count = len(total_queries)
    print(f"Total Query Count: {total_queries_count}")
    for i, query in enumerate(total_queries):
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `calculate_recall_all`

```

def calculate_recall_all(ground_truth_sets_1, ground_truth_sets_10, ground_truth_sets_100, query_results):
    correct_1 = 0.0
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `close`

```
            p.apply_async(work, args=(queries[idx], 100, "l2", "col1", "float", ef, table_name))
        p.close()
        p.join()
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `col1`

```
        for idx in range(threads):
            p.apply_async(work, args=(queries[idx], 100, "l2", "col1", "float", ef, table_name))
        p.close()
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `column_name`

```
@trace_unhandled_exceptions
def work(queries, topk, metric_type, column_name, data_type, ef: int, table_name="sift_benchmark"):
    infinity_obj = inf...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `common`

```
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
from infinity.common import LOCAL_HOST

```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `compliance`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `connect`

```
def work(queries, topk, metric_type, column_name, data_type, ef: int, table_name="sift_benchmark"):
    infinity_obj = infinity.connect(LOCAL_HOST)
  ...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `copy`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `correct_1`

```
def calculate_recall_all(ground_truth_sets_1, ground_truth_sets_10, ground_truth_sets_100, query_results):
    correct_1 = 0.0
    correct_10 = 0.0
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `correct_10`

```
    correct_1 = 0.0
    correct_10 = 0.0
    correct_100 = 0.0
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `correct_100`

```
    correct_10 = 0.0
    correct_100 = 0.0

```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `current_path`

```
if __name__ == '__main__':
    current_path = os.getcwd()

```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)


## D

### `Data`

```
    data_dir = current_path + "/test/data/benchmark/" + parser.parse_args().data_set
    print(f"Data Dir: {data_dir}")

```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `Dir`

```
    data_dir = current_path + "/test/data/benchmark/" + parser.parse_args().data_set
    print(f"Data Dir: {data_dir}")

```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `Dur`

```
        print(f"Query Count: {total_queries_count}")
        print(f"Total Dur: {dur:.2f} s, QPS: {(total_queries_count / dur):.2f}")
        dur_sum ...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `data`

```
@trace_unhandled_exceptions
def work(queries, topk, metric_type, column_name, data_type, ef: int, table_name="sift_benchmark"):
    infinity_obj = inf...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `data_dir`

```

    data_dir = current_path + "/test/data/benchmark/" + parser.parse_args().data_set
    print(f"Data Dir: {data_dir}")
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `data_set`

```

def benchmark(threads, rounds, data_set, ef: int, path):
    if not os.path.exists(path):
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `data_type`

```
@trace_unhandled_exceptions
def work(queries, topk, metric_type, column_name, data_type, ef: int, table_name="sift_benchmark"):
    infinity_obj = inf...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `def`

```

def fvecs_read_all(filename):
    vectors = []
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `default`

```
    infinity_obj = infinity.connect(LOCAL_HOST)
    table = infinity_obj.get_database("default_db").get_table(table_name)
    for query in queries:
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `default_db`

```
    infinity_obj = infinity.connect(LOCAL_HOST)
    table = infinity_obj.get_database("default_db").get_table(table_name)
    for query in queries:
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `description`

```

    parser = argparse.ArgumentParser(description="Benchmark Infinity")

```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `dest`

```

    parser.add_argument("-t", "--threads", type=int, default=1, dest="threads")
    parser.add_argument("-r", "--rounds", type=int, default=5, dest="...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `diff`

```

            diff = end - start
            dur += diff
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `dims`

```
            try:
                dims = struct.unpack('i', f.read(4))[0]
                vec = struct.unpack('{}f'.format(dims), f.read(4 * dims))
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `disconnect`

```
        query_builder.to_result()
    infinity_obj.disconnect()

```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `distributed`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `doesn`

```
    if not os.path.exists(query_path):
        print(f"File: {query_path} doesn't exist")
        raise Exception(f"File: {query_path} doesn't exist")
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `dur`

```

    dur_sum = 0
    for i in range(rounds):
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `dur_sum`

```

    dur_sum = 0
    for i in range(rounds):
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)


## E

### `Exception`

```
        except:
            print('Exception in ' + func.__name__)
            traceback.print_exc()
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `either`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `elif`

```
            one_thread(rounds, query_path, ground_truth_path, ef, remote, f"sift_benchmark")
    elif data_set == "sift_10k":
        query_path = pat...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `else`

```

        else:
            print(f"Single-thread")
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `end`

```
                assert dims == len(vec)
                vectors.append(list(vec))
            except struct.error:
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `enumerate`

```
    print(f"Total Query Count: {total_queries_count}")
    for i, query in enumerate(total_queries):
        queries[i % threads].append(query)
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `error`

```
                vectors.append(list(vec))
            except struct.error:
                break
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `except`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `exist`

```
def process_pool(threads, rounds, query_path, ef: int, table_name):
    if not os.path.exists(query_path):
        print(f"File: {query_path} doesn't ...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `exists`

```
def process_pool(threads, rounds, query_path, ef: int, table_name):
    if not os.path.exists(query_path):
        print(f"File: {query_path} doesn't ...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `express`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)


## F

### `File`

```
    if not os.path.exists(query_path):
        print(f"File: {query_path} doesn't exist")
        raise Exception(f"File: {query_path} doesn't exist")
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `file`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `filename`

```

def fvecs_read_all(filename):
    vectors = []
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `float`

```
        for idx in range(threads):
            p.apply_async(work, args=(queries[idx], 100, "l2", "col1", "float", ef, table_name))
        p.close()
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `for`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `format`

```
                dims = struct.unpack('i', f.read(4))[0]
                vec = struct.unpack('{}f'.format(dims), f.read(4 * dims))
                asse...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `from`

```
import infinity
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
from infinity.common import LOCAL_HOST
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `func`

```
import argparse
import functools
import multiprocessing
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `functools`

```
import argparse
import functools
import multiprocessing
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `fvecs`

```

def fvecs_read_all(filename):
    vectors = []
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `fvecs_read`

```

def fvecs_read_all(filename):
    vectors = []
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `fvecs_read_all`

```

def fvecs_read_all(filename):
    vectors = []
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)


## G

### `get_database`

```
    infinity_obj = infinity.connect(LOCAL_HOST)
    table = infinity_obj.get_database("default_db").get_table(table_name)
    for query in queries:
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `get_table`

```
    infinity_obj = infinity.connect(LOCAL_HOST)
    table = infinity_obj.get_database("default_db").get_table(table_name)
    for query in queries:
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `getcwd`

```
if __name__ == '__main__':
    current_path = os.getcwd()

```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `gist_1m`

```
            one_thread(rounds, query_path, ground_truth_path, ef, f"sift_benchmark")
    elif data_set == "gist_1m":
        query_path = path + "/gis...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `gist_benchmark`

```
            print(f"Rounds: {rounds}")
            process_pool(threads, rounds, query_path, ef, f"gist_benchmark")

```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `gist_groundtruth`

```
        query_path = path + "/gist_query.fvecs"
        ground_truth_path = path + "/gist_groundtruth.ivecs"
        if threads > 1:
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `gist_query`

```
    elif data_set == "gist_1m":
        query_path = path + "/gist_query.fvecs"
        ground_truth_path = path + "/gist_groundtruth.ivecs"
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `governing`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `ground_truth_1`

```
        result = query_results[query_idx]
        ground_truth_1 = ground_truth_sets_1[query_idx]
        ground_truth_10 = ground_truth_sets_10[query...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `ground_truth_10`

```
        ground_truth_1 = ground_truth_sets_1[query_idx]
        ground_truth_10 = ground_truth_sets_10[query_idx]
        ground_truth_100 = ground_tr...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `ground_truth_100`

```
        ground_truth_10 = ground_truth_sets_10[query_idx]
        ground_truth_100 = ground_truth_sets_100[query_idx]

```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `ground_truth_path`

```

def one_thread(rounds, query_path, ground_truth_path, ef: int, table_name):
    if not os.path.exists(query_path):
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `ground_truth_sets_1`

```

    ground_truth_sets_1 = [set() for _ in range(gt_count)]
    ground_truth_sets_10 = [set() for _ in range(gt_count)]
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `ground_truth_sets_10`

```
    ground_truth_sets_1 = [set() for _ in range(gt_count)]
    ground_truth_sets_10 = [set() for _ in range(gt_count)]
    ground_truth_sets_100 = [se...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `ground_truth_sets_100`

```
    ground_truth_sets_10 = [set() for _ in range(gt_count)]
    ground_truth_sets_100 = [set() for _ in range(gt_count)]

```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `gt_count`

```

    gt_count = len(vectors)
    gt_top_k = len(vectors[0])
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `gt_top_k`

```
    gt_count = len(vectors)
    gt_top_k = len(vectors[0])

```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)


## H

### `hnsw_index`

```
            query_builder.match_dense('col1', query_vec, 'float', 'l2', 100,
                                      {'index_name': 'hnsw_index', 'ef': ...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `https`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)


## I

### `Inc`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `InfiniFlow`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `Infinity`

```
import infinity
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
from infinity.common import LOCAL_HOST
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `InfinityThriftQueryBuilder`

```
import infinity
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
from infinity.common import LOCAL_HOST
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `idx`

```

    for query_idx in range(len(query_results)):
        result = query_results[query_idx]
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `implied`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `import`

```

import argparse
import functools
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `index_name`

```
            query_builder.match_dense('col1', query_vec, 'float', 'l2', 100,
                                      {'index_name': 'hnsw_index', 'ef': ...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `infinity`

```

import infinity
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `infinity_obj`

```
def work(queries, topk, metric_type, column_name, data_type, ef: int, table_name="sift_benchmark"):
    infinity_obj = infinity.connect(LOCAL_HOST)
  ...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `int`

```

    # print("len(vectors): ", len(vectors))

```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `ivecs`

```
        query_path = path + "/sift_query.fvecs"
        ground_truth_path = path + "/sift_groundtruth.ivecs"
        if threads > 1:
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)


## J

### `join`

```
        p.close()
        p.join()
        end = time.time()
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)


## K

### `KIND`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `kwargs`

```
    @functools.wraps(func)
    def wrapped_func(*args, **kwargs):
        try:
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)


## L

### `LICENSE`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `LOCAL_HOST`

```
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
from infinity.common import LOCAL_HOST

```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `License`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `Licensed`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `language`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `law`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `len`

```

def fvecs_read_all(filename):
    vectors = []
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `licenses`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `limitations`

```
# See the License for the specific language governing permissions and
# limitations under the License.

```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `list`

```
                assert dims == len(vec)
                vectors.append(list(vec))
            except struct.error:
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)


## M

### `Multi`

```
        if threads > 1:
            print(f"Multi-threads: {threads}")
            print(f"Rounds: {rounds}")
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `match_dense`

```
        # print(len(query))
        # table.match_dense(column_name, query_vec, data_type, metric_type, topk).output(["_row_id"]).to_result()
        ...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `may`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `metric_type`

```
@trace_unhandled_exceptions
def work(queries, topk, metric_type, column_name, data_type, ef: int, table_name="sift_benchmark"):
    infinity_obj = inf...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `msmarco_1m`

```
            one_thread(rounds, query_path, ground_truth_path, ef, f"gist_benchmark")
    elif data_set == "msmarco_1m":
        query_path = path + "/...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `msmarco_benchmark`

```
            print(f"Rounds: {rounds}")
            process_pool(threads, rounds, query_path, ef, f"msmarco_benchmark")

```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `msmarco_groundtruth`

```
        query_path = path + "/msmarco_query.fvecs"
        ground_truth_path = path + "/msmarco_groundtruth.ivecs"
        if threads > 1:
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `msmarco_query`

```
    elif data_set == "msmarco_1m":
        query_path = path + "/msmarco_query.fvecs"
        ground_truth_path = path + "/msmarco_groundtruth.ivecs"
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `multiprocessing`

```
import functools
import multiprocessing
import os
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)


## N

### `not`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)


## O

### `obtain`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `one_thread`

```

def one_thread(rounds, query_path, ground_truth_path, ef: int, table_name):
    if not os.path.exists(query_path):
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `open`

```
    vectors = []
    with open(filename, 'rb') as f:
        while True:
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `org`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `output`

```
        # print(len(query))
        # table.match_dense(column_name, query_vec, data_type, metric_type, topk).output(["_row_id"]).to_result()
        ...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)


## P

### `Path`

```
    if not os.path.exists(path):
        print(f"Path: {path} doesn't exist")
        raise Exception(f"Path: {path} doesn't exist")
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `Pool`

```
    for i in range(rounds):
        p = multiprocessing.Pool(threads)
        start = time.time()
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `parse_args`

```

    data_dir = current_path + "/test/data/benchmark/" + parser.parse_args().data_set
    print(f"Data Dir: {data_dir}")
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `parser`

```

    parser = argparse.ArgumentParser(description="Benchmark Infinity")

```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `path`

```

def process_pool(threads, rounds, query_path, ef: int, table_name):
    if not os.path.exists(query_path):
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `permissions`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `print`

```

    # print("len(vectors): ", len(vectors))

```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `print_exc`

```
            print('Exception in ' + func.__name__)
            traceback.print_exc()

```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `process_pool`

```

def process_pool(threads, rounds, query_path, ef: int, table_name):
    if not os.path.exists(query_path):
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)


## Q

### `QPS`

```
        print(f"Query Count: {total_queries_count}")
        print(f"Total Dur: {dur:.2f} s, QPS: {(total_queries_count / dur):.2f}")
        dur_sum ...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `Query`

```
import infinity
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
from infinity.common import LOCAL_HOST
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `queries`

```
@trace_unhandled_exceptions
def work(queries, topk, metric_type, column_name, data_type, ef: int, table_name="sift_benchmark"):
    infinity_obj = inf...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `query`

```
import infinity
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
from infinity.common import LOCAL_HOST
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `query_builder`

```
import infinity
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
from infinity.common import LOCAL_HOST
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `query_idx`

```

    for query_idx in range(len(query_results)):
        result = query_results[query_idx]
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `query_path`

```

def process_pool(threads, rounds, query_path, ef: int, table_name):
    if not os.path.exists(query_path):
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `query_results`

```

def calculate_recall_all(ground_truth_sets_1, ground_truth_sets_10, ground_truth_sets_100, query_results):
    correct_1 = 0.0
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `query_vec`

```
        # print(len(query))
        # table.match_dense(column_name, query_vec, data_type, metric_type, topk).output(["_row_id"]).to_result()
        ...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)


## R

### `ROW_ID`

```

            res_list = res["ROW_ID"]
            # print(len(res_list))
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `Recall`

```
        print(f"Query Count: {len(queries)}")
        print(f"Recall@1: {recall_1}")
        print(f"Recall@10: {recall_10}")
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `Round`

```
        dur = end - start
        print(f"Round {i + 1}:")
        print(f"Query Count: {total_queries_count}")
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `Rounds`

```
            print(f"Multi-threads: {threads}")
            print(f"Rounds: {rounds}")
            process_pool(threads, rounds, query_path, ef, f"sift...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `raise`

```
        print(f"File: {query_path} doesn't exist")
        raise Exception(f"File: {query_path} doesn't exist")

```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `range`

```

    ground_truth_sets_1 = [set() for _ in range(gt_count)]
    ground_truth_sets_10 = [set() for _ in range(gt_count)]
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `read`

```

def fvecs_read_all(filename):
    vectors = []
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `read_groundtruth`

```

def read_groundtruth(filename):
    vectors = []
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `recall_1`

```

    recall_1 = correct_1 / (len(query_results) * 1)
    recall_10 = correct_10 / (len(query_results) * 10)
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `recall_10`

```
    recall_1 = correct_1 / (len(query_results) * 1)
    recall_10 = correct_10 / (len(query_results) * 10)
    recall_100 = correct_100 / (len(query_r...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `recall_100`

```
    recall_10 = correct_10 / (len(query_results) * 10)
    recall_100 = correct_100 / (len(query_results) * 100)
    return recall_1, recall_10, recal...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `remote`

```
import infinity
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
from infinity.common import LOCAL_HOST
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `remote_thrift`

```
import infinity
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
from infinity.common import LOCAL_HOST
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `required`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `res`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `res_list`

```

            res_list = res["ROW_ID"]
            # print(len(res_list))
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `reserved`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `result`

```

def calculate_recall_all(ground_truth_sets_1, ground_truth_sets_10, ground_truth_sets_100, query_results):
    correct_1 = 0.0
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `return`

```
                break
    return vectors

```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `rights`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `rounds`

```

def process_pool(threads, rounds, query_path, ef: int, table_name):
    if not os.path.exists(query_path):
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)


## S

### `See`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `Single`

```
        else:
            print(f"Single-thread")
            print(f"Rounds: {rounds}")
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `set`

```

    ground_truth_sets_1 = [set() for _ in range(gt_count)]
    ground_truth_sets_10 = [set() for _ in range(gt_count)]
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `sift10k_groundtruth`

```
        query_path = path + "/sift10k_query.fvecs"
        ground_truth_path = path + "/sift10k_groundtruth.ivecs"
        if threads > 1:
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `sift10k_query`

```
    elif data_set == "sift_10k":
        query_path = path + "/sift10k_query.fvecs"
        ground_truth_path = path + "/sift10k_groundtruth.ivecs"
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `sift_10k`

```
            one_thread(rounds, query_path, ground_truth_path, ef, remote, f"sift_benchmark")
    elif data_set == "sift_10k":
        query_path = pat...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `sift_1m`

```
        raise Exception(f"Path: {path} doesn't exist")
    if data_set == "sift_1m":
        query_path = path + "/sift_query.fvecs"
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `sift_benchmark`

```
@trace_unhandled_exceptions
def work(queries, topk, metric_type, column_name, data_type, ef: int, table_name="sift_benchmark"):
    infinity_obj = inf...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `sift_groundtruth`

```
        query_path = path + "/sift_query.fvecs"
        ground_truth_path = path + "/sift_groundtruth.ivecs"
        if threads > 1:
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `sift_query`

```
    if data_set == "sift_1m":
        query_path = path + "/sift_query.fvecs"
        ground_truth_path = path + "/sift_groundtruth.ivecs"
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `software`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `specific`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `start`

```
        p = multiprocessing.Pool(threads)
        start = time.time()
        for idx in range(threads):
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `str`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `struct`

```
import os
import struct
import time
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)


## T

### `Total`

```
    total_queries_count = len(total_queries)
    print(f"Total Query Count: {total_queries_count}")
    for i, query in enumerate(total_queries):
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `True`

```
    with open(filename, 'rb') as f:
        while True:
            try:
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `table`

```
@trace_unhandled_exceptions
def work(queries, topk, metric_type, column_name, data_type, ef: int, table_name="sift_benchmark"):
    infinity_obj = inf...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `table_name`

```
@trace_unhandled_exceptions
def work(queries, topk, metric_type, column_name, data_type, ef: int, table_name="sift_benchmark"):
    infinity_obj = inf...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `test`

```

    data_dir = current_path + "/test/data/benchmark/" + parser.parse_args().data_set
    print(f"Data Dir: {data_dir}")
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `the`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `this`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `thread`

```

def process_pool(threads, rounds, query_path, ef: int, table_name):
    if not os.path.exists(query_path):
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `threads`

```

def process_pool(threads, rounds, query_path, ef: int, table_name):
    if not os.path.exists(query_path):
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `time`

```
import struct
import time
import traceback
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `to_result`

```
        # print(len(query))
        # table.match_dense(column_name, query_vec, data_type, metric_type, topk).output(["_row_id"]).to_result()
        ...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `topk`

```
@trace_unhandled_exceptions
def work(queries, topk, metric_type, column_name, data_type, ef: int, table_name="sift_benchmark"):
    infinity_obj = inf...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `total`

```

    total_queries = fvecs_read_all(query_path)
    queries = [[] for i in range(threads)]
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `total_queries`

```

    total_queries = fvecs_read_all(query_path)
    queries = [[] for i in range(threads)]
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `total_queries_count`

```
    queries = [[] for i in range(threads)]
    total_queries_count = len(total_queries)
    print(f"Total Query Count: {total_queries_count}")
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `trace_unhandled_exceptions`

```

def trace_unhandled_exceptions(func):
    @functools.wraps(func)
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `traceback`

```
import time
import traceback

```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `try`

```
        while True:
            try:
                dims = struct.unpack('i', f.read(4))[0]
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `type`

```
@trace_unhandled_exceptions
def work(queries, topk, metric_type, column_name, data_type, ef: int, table_name="sift_benchmark"):
    infinity_obj = inf...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)


## U

### `Unless`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `under`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `unpack`

```
            try:
                dims = struct.unpack('i', f.read(4))[0]
                vec = struct.unpack('{}f'.format(dims), f.read(4 * dims))
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `use`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)


## V

### `Version`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `vec`

```

def fvecs_read_all(filename):
    vectors = []
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `vectors`

```
def fvecs_read_all(filename):
    vectors = []
    with open(filename, 'rb') as f:
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)


## W

### `WARRANTIES`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `WITHOUT`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `while`

```
    with open(filename, 'rb') as f:
        while True:
            try:
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `with`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `work`

```
@trace_unhandled_exceptions
def work(queries, topk, metric_type, column_name, data_type, ef: int, table_name="sift_benchmark"):
    infinity_obj = inf...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `wrapped_func`

```
    @functools.wraps(func)
    def wrapped_func(*args, **kwargs):
        try:
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `wraps`

```
def trace_unhandled_exceptions(func):
    @functools.wraps(func)
    def wrapped_func(*args, **kwargs):
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `writing`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `www`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)


## Y

### `You`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `yield`

```
                assert dims == len(vec)
                yield list(vec)
            except struct.error:
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)

### `you`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)


## _

### `_row_id`

```
        # print(len(query))
        # table.match_dense(column_name, query_vec, data_type, metric_type, topk).output(["_row_id"]).to_result()
        ...
```

[↑ Back to docs](remote_benchmark_knn_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
