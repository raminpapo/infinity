# Keywords Index: flat_knn_interactive_benchmark.py

**Source:** `python/benchmark/flat_knn/flat_knn_interactive_benchmark.py`
**Total Keywords:** 153

---


## A

### `abspath`

```

current_dir = os.path.dirname(os.path.abspath(inspect.getfile(inspect.currentframe())))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `add`

```
        xb = fvecs_read(self.dataset_path_map[data_set] + self.data_suffix[data_set])
        self.faiss_index[data_set].add(xb)
        end = time.ti...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `all`

```
sys.path.insert(0, parent_dir + "/legacy_benchmark")
from remote_benchmark_knn import benchmark, read_groundtruth, calculate_recall_all
import numpy a...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `all_data_sets`

```
    def __init__(self):
        self.all_data_sets = ["sift_1m", "gist_1m"]
        self.dataset_path_map = {}
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `append`

```
            dur += this_dur
            total_I.append(list(I[0]))
        ground_truth_path = self.dataset_path_map[data_set] + self.gt_suffix[data_s...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `assert`

```
    infinity_obj = infinity.connect(LOCAL_HOST)
    assert infinity_obj
    db_obj = infinity_obj.get_database("default_db")
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)


## B

### `benchmark`

```
parent_dir = os.path.dirname(current_dir)
sys.path.insert(0, parent_dir + "/legacy_benchmark")
from remote_benchmark_knn import benchmark, read_ground...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `benchmark_obj`

```
if __name__ == '__main__':
    benchmark_obj = FlatKNNBenchmark()
    benchmark_obj.main_loop()
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `break`

```
            if data_set_idx == len(self.all_data_sets):
                break
            if data_set_idx > len(self.all_data_sets) or data_set_idx < ...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)


## C

### `ConflictType`

```
import infinity
from infinity.common import LOCAL_HOST, ConflictType
from infinity.errors import ErrorCode
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `Count`

```
        print(f"Total Dur: {dur:.2f} s")
        print(f"Query Count: {len(xq)}")
        print(f"QPS: {(len(xq) / dur):.2f}")
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `calculate_recall_all`

```
sys.path.insert(0, parent_dir + "/legacy_benchmark")
from remote_benchmark_knn import benchmark, read_groundtruth, calculate_recall_all
import numpy a...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `class`

```

class FlatKNNBenchmark:
    def __init__(self):
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `client`

```

            client_target = int(input("Enter target: all(0), infinity(1), faiss(2), or exit(3).\n"))
            if client_target == 3:
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `client_target`

```

            client_target = int(input("Enter target: all(0), infinity(1), faiss(2), or exit(3).\n"))
            if client_target == 3:
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `col1`

```
    db_obj.drop_table("sift_benchmark", ConflictType.Ignore)
    db_obj.create_table("sift_benchmark", {"col1": {"type": "vector,128,float"}})
    tab...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `common`

```
import infinity
from infinity.common import LOCAL_HOST, ConflictType
from infinity.errors import ErrorCode
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `connect`

```
def infinity_import_sift_1m_no_index(path):
    infinity_obj = infinity.connect(LOCAL_HOST)
    assert infinity_obj
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `continue`

```
                print(f"Invalid data set id: {data_set_idx}")
                continue
            data_set = self.all_data_sets[data_set_idx]
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `copy`

```
    d = a[0]
    return a.reshape(-1, d + 1)[:, 1:].copy()

```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `cost`

```
    dur = end - start
    print(f"Import sift_1m cost time: {dur} s")
    assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `create_table`

```
    db_obj.drop_table("sift_benchmark", ConflictType.Ignore)
    db_obj.create_table("sift_benchmark", {"col1": {"type": "vector,128,float"}})
    tab...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `current_dir`

```

current_dir = os.path.dirname(os.path.abspath(inspect.getfile(inspect.currentframe())))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `currentframe`

```

current_dir = os.path.dirname(os.path.abspath(inspect.getfile(inspect.currentframe())))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)


## D

### `Dur`

```
        dur = end - start
        print(f"Total Dur: {dur:.2f} s")
        print(f"Query Count: {len(xq)}")
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `data`

```
    assert infinity_obj
    db_obj = infinity_obj.get_database("default_db")
    assert db_obj
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `data_set`

```
    def __init__(self):
        self.all_data_sets = ["sift_1m", "gist_1m"]
        self.dataset_path_map = {}
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `data_set_idx`

```
            # take input from user
            data_set_idx = int(input("Enter data set: sift_1m(0), gist_1m(1), or exit(2).\n"))
            if data_...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `data_suffix`

```
        self.dataset_path_map = {}
        self.data_suffix = {"sift_1m": "/sift_base.fvecs", "gist_1m": "/gist_base.fvecs"}
        self.query_suffix...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `dataset_path_map`

```
        self.all_data_sets = ["sift_1m", "gist_1m"]
        self.dataset_path_map = {}
        self.data_suffix = {"sift_1m": "/sift_base.fvecs", "gis...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `db_obj`

```
    assert infinity_obj
    db_obj = infinity_obj.get_database("default_db")
    assert db_obj
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `def`

```

def infinity_import_sift_1m_no_index(path):
    infinity_obj = infinity.connect(LOCAL_HOST)
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `default_db`

```
    assert infinity_obj
    db_obj = infinity_obj.get_database("default_db")
    assert db_obj
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `dirname`

```

current_dir = os.path.dirname(os.path.abspath(inspect.getfile(inspect.currentframe())))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `drop_table`

```
    assert db_obj
    db_obj.drop_table("sift_benchmark", ConflictType.Ignore)
    db_obj.create_table("sift_benchmark", {"col1": {"type": "vector,128...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `dtype`

```
def ivecs_read(fname):
    a = np.fromfile(fname, dtype='int32')
    d = a[0]
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `dur`

```
    end = time.time()
    dur = end - start
    print(f"Import sift_1m cost time: {dur} s")
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)


## E

### `Enter`

```
    def infinity_benchmark_flat_knn(self, data_set):
        threads = int(input("Enter number of threads:\n"))
        rounds = int(input("Enter numb...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `ErrorCode`

```
from infinity.common import LOCAL_HOST, ConflictType
from infinity.errors import ErrorCode

```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `elif`

```
                break
            elif operation[0] == "i":
                if client_target == 0 or client_target == 1:
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `else`

```
                self.dataset_path_map[data_set] = input(f"Enter path for {data_set}:\n")
            else:
                new_path = input(f"Enter op...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `embedding_dim`

```
        self.query_top_k = {"sift_1m": 100, "gist_1m": 100}
        self.embedding_dim = {"sift_1m": 128, "gist_1m": 960}
        self.infinity_import...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `end`

```
    res = table_obj.import_data(path, {'file_type': 'fvecs'})
    end = time.time()
    dur = end - start
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `error_code`

```
    print(f"Import sift_1m cost time: {dur} s")
    assert res.error_code == ErrorCode.OK

```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `errors`

```
from infinity.common import LOCAL_HOST, ConflictType
from infinity.errors import ErrorCode

```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `exists`

```
    assert table_obj
    assert os.path.exists(path)
    start = time.time()
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `exit`

```
            # take input from user
            data_set_idx = int(input("Enter data set: sift_1m(0), gist_1m(1), or exit(2).\n"))
            if data_...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)


## F

### `FlatKNNBenchmark`

```

class FlatKNNBenchmark:
    def __init__(self):
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `faiss`

```
import numpy as np
import faiss

```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `faiss_benchmark_flat_knn`

```

    def faiss_benchmark_flat_knn_batch_query(self, data_set):
        xq = fvecs_read(self.dataset_path_map[data_set] + self.query_suffix[data_set])
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `faiss_benchmark_flat_knn_batch_query`

```

    def faiss_benchmark_flat_knn_batch_query(self, data_set):
        xq = fvecs_read(self.dataset_path_map[data_set] + self.query_suffix[data_set])
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `faiss_import`

```

    def faiss_import(self, data_set):
        start = time.time()
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `faiss_index`

```
                                              "gist_1m": infinity_import_gist_1m_no_index}
        self.faiss_index = {}

```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `file_type`

```
    start = time.time()
    res = table_obj.import_data(path, {'file_type': 'fvecs'})
    end = time.time()
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `float`

```
    db_obj.drop_table("sift_benchmark", ConflictType.Ignore)
    db_obj.create_table("sift_benchmark", {"col1": {"type": "vector,128,float"}})
    tab...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `float32`

```
def fvecs_read(fname):
    return ivecs_read(fname).view('float32')

```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `fname`

```

def ivecs_read(fname):
    a = np.fromfile(fname, dtype='int32')
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `for`

```
        total_I = []
        for i in range(len(xq)):
            start = time.time()
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `from`

```
import infinity
from infinity.common import LOCAL_HOST, ConflictType
from infinity.errors import ErrorCode
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `fromfile`

```
def ivecs_read(fname):
    a = np.fromfile(fname, dtype='int32')
    d = a[0]
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `fvecs`

```
    start = time.time()
    res = table_obj.import_data(path, {'file_type': 'fvecs'})
    end = time.time()
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `fvecs_read`

```

def fvecs_read(fname):
    return ivecs_read(fname).view('float32')
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)


## G

### `get_database`

```
    assert infinity_obj
    db_obj = infinity_obj.get_database("default_db")
    assert db_obj
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `get_table`

```
    db_obj.create_table("sift_benchmark", {"col1": {"type": "vector,128,float"}})
    table_obj = db_obj.get_table("sift_benchmark")
    assert table_...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `getfile`

```

current_dir = os.path.dirname(os.path.abspath(inspect.getfile(inspect.currentframe())))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `gist_1m`

```

def infinity_import_gist_1m_no_index(path):
    infinity_obj = infinity.connect(LOCAL_HOST)
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `gist_base`

```
        self.dataset_path_map = {}
        self.data_suffix = {"sift_1m": "/sift_base.fvecs", "gist_1m": "/gist_base.fvecs"}
        self.query_suffix...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `gist_benchmark`

```
    assert db_obj
    db_obj.drop_table("gist_benchmark", ConflictType.Ignore)
    db_obj.create_table("gist_benchmark", {"col1": {"type": "vector,960...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `gist_groundtruth`

```
        self.query_suffix = {"sift_1m": "/sift_query.fvecs", "gist_1m": "/gist_query.fvecs"}
        self.gt_suffix = {"sift_1m": "/sift_groundtruth.i...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `gist_query`

```
        self.data_suffix = {"sift_1m": "/sift_base.fvecs", "gist_1m": "/gist_base.fvecs"}
        self.query_suffix = {"sift_1m": "/sift_query.fvecs",...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `ground_truth_path`

```
        end = time.time()
        ground_truth_path = self.dataset_path_map[data_set] + self.gt_suffix[data_set]
        ground_truth_sets_1, ground_t...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `ground_truth_sets_1`

```
        ground_truth_path = self.dataset_path_map[data_set] + self.gt_suffix[data_set]
        ground_truth_sets_1, ground_truth_sets_10, ground_truth...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `ground_truth_sets_10`

```
        ground_truth_path = self.dataset_path_map[data_set] + self.gt_suffix[data_set]
        ground_truth_sets_1, ground_truth_sets_10, ground_truth...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `ground_truth_sets_100`

```
        ground_truth_path = self.dataset_path_map[data_set] + self.gt_suffix[data_set]
        ground_truth_sets_1, ground_truth_sets_10, ground_truth...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `gt_suffix`

```
        self.query_suffix = {"sift_1m": "/sift_query.fvecs", "gist_1m": "/gist_query.fvecs"}
        self.gt_suffix = {"sift_1m": "/sift_groundtruth.i...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)


## I

### `Ignore`

```
    assert db_obj
    db_obj.drop_table("sift_benchmark", ConflictType.Ignore)
    db_obj.create_table("sift_benchmark", {"col1": {"type": "vector,128...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `Import`

```
    dur = end - start
    print(f"Import sift_1m cost time: {dur} s")
    assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `IndexFlatL2`

```
        start = time.time()
        self.faiss_index[data_set] = faiss.IndexFlatL2(self.embedding_dim[data_set])
        print(self.faiss_index[data_s...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `Invalid`

```
            if data_set_idx > len(self.all_data_sets) or data_set_idx < 0:
                print(f"Invalid data set id: {data_set_idx}")
             ...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `import`

```
import os
import sys
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `import_data`

```
    start = time.time()
    res = table_obj.import_data(path, {'file_type': 'fvecs'})
    end = time.time()
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `infinity`

```
import time
import infinity
from infinity.common import LOCAL_HOST, ConflictType
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `infinity_benchmark_flat_knn`

```

    def infinity_benchmark_flat_knn(self, data_set):
        threads = int(input("Enter number of threads:\n"))
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `infinity_import`

```

def infinity_import_sift_1m_no_index(path):
    infinity_obj = infinity.connect(LOCAL_HOST)
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `infinity_import_data_func_map`

```
        self.embedding_dim = {"sift_1m": 128, "gist_1m": 960}
        self.infinity_import_data_func_map = {"sift_1m": infinity_import_sift_1m_no_inde...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `infinity_import_gist_1m_no_index`

```

def infinity_import_gist_1m_no_index(path):
    infinity_obj = infinity.connect(LOCAL_HOST)
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `infinity_import_sift_1m_no_index`

```

def infinity_import_sift_1m_no_index(path):
    infinity_obj = infinity.connect(LOCAL_HOST)
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `infinity_obj`

```
def infinity_import_sift_1m_no_index(path):
    infinity_obj = infinity.connect(LOCAL_HOST)
    assert infinity_obj
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `input`

```
    def infinity_benchmark_flat_knn(self, data_set):
        threads = int(input("Enter number of threads:\n"))
        rounds = int(input("Enter numb...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `insert`

```
parent_dir = os.path.dirname(current_dir)
sys.path.insert(0, parent_dir + "/legacy_benchmark")
from remote_benchmark_knn import benchmark, read_ground...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `inspect`

```
import sys
import inspect
import time
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `int`

```
    dur = end - start
    print(f"Import sift_1m cost time: {dur} s")
    assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `int32`

```
def ivecs_read(fname):
    a = np.fromfile(fname, dtype='int32')
    d = a[0]
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `is_trained`

```
        self.faiss_index[data_set] = faiss.IndexFlatL2(self.embedding_dim[data_set])
        print(self.faiss_index[data_set].is_trained)
        xb =...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `ivecs`

```

def ivecs_read(fname):
    a = np.fromfile(fname, dtype='int32')
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `ivecs_read`

```

def ivecs_read(fname):
    a = np.fromfile(fname, dtype='int32')
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)


## L

### `LOCAL_HOST`

```
import infinity
from infinity.common import LOCAL_HOST, ConflictType
from infinity.errors import ErrorCode
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `legacy_benchmark`

```
parent_dir = os.path.dirname(current_dir)
sys.path.insert(0, parent_dir + "/legacy_benchmark")
from remote_benchmark_knn import benchmark, read_ground...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `len`

```
        print(f"Total Dur: {dur:.2f} s")
        print(f"Query Count: {len(xq)}")
        print(f"QPS: {(len(xq) / dur):.2f}")
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `list`

```
            dur += this_dur
            total_I.append(list(I[0]))
        ground_truth_path = self.dataset_path_map[data_set] + self.gt_suffix[data_s...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)


## M

### `main_loop`

```

    def main_loop(self):
        while True:
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)


## N

### `new`

```
            else:
                new_path = input(f"Enter optional new path for {data_set}:\n")
                if new_path:
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `new_path`

```
            else:
                new_path = input(f"Enter optional new path for {data_set}:\n")
                if new_path:
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `not`

```
            data_set = self.all_data_sets[data_set_idx]
            if data_set not in self.dataset_path_map:
                self.dataset_path_map[da...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `ntotal`

```
        dur = end - start
        print(self.faiss_index[data_set].ntotal)
        print(f"faiss import cost time: {dur} s")
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `number`

```
    def infinity_benchmark_flat_knn(self, data_set):
        threads = int(input("Enter number of threads:\n"))
        rounds = int(input("Enter numb...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `numpy`

```
from remote_benchmark_knn import benchmark, read_groundtruth, calculate_recall_all
import numpy as np
import faiss
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)


## O

### `operation`

```

            operation = input("Enter operation: benchmark(b), import(i), or exit(e).\n")
            if operation[0] == "e":
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `optional`

```
            else:
                new_path = input(f"Enter optional new path for {data_set}:\n")
                if new_path:
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)


## P

### `parent_dir`

```
current_dir = os.path.dirname(os.path.abspath(inspect.getfile(inspect.currentframe())))
parent_dir = os.path.dirname(current_dir)
sys.path.insert(0, p...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `path`

```

current_dir = os.path.dirname(os.path.abspath(inspect.getfile(inspect.currentframe())))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `print`

```
    dur = end - start
    print(f"Import sift_1m cost time: {dur} s")
    assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)


## Q

### `QPS`

```
        print(f"Query Count: {len(xq)}")
        print(f"QPS: {(len(xq) / dur):.2f}")
        print(f"Recall@1: {recall_1}")
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `Query`

```
        print(f"Total Dur: {dur:.2f} s")
        print(f"Query Count: {len(xq)}")
        print(f"QPS: {(len(xq) / dur):.2f}")
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `query`

```
        self.data_suffix = {"sift_1m": "/sift_base.fvecs", "gist_1m": "/gist_base.fvecs"}
        self.query_suffix = {"sift_1m": "/sift_query.fvecs",...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `query_suffix`

```
        self.data_suffix = {"sift_1m": "/sift_base.fvecs", "gist_1m": "/gist_base.fvecs"}
        self.query_suffix = {"sift_1m": "/sift_query.fvecs",...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `query_top_k`

```
        self.gt_suffix = {"sift_1m": "/sift_groundtruth.ivecs", "gist_1m": "/gist_groundtruth.ivecs"}
        self.query_top_k = {"sift_1m": 100, "gis...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)


## R

### `Recall`

```
        print(f"QPS: {(len(xq) / dur):.2f}")
        print(f"Recall@1: {recall_1}")
        print(f"Recall@10: {recall_10}")
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `range`

```
        total_I = []
        for i in range(len(xq)):
            start = time.time()
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `read_groundtruth`

```
sys.path.insert(0, parent_dir + "/legacy_benchmark")
from remote_benchmark_knn import benchmark, read_groundtruth, calculate_recall_all
import numpy a...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `recall_1`

```
        ground_truth_sets_1, ground_truth_sets_10, ground_truth_sets_100 = read_groundtruth(ground_truth_path)
        recall_1, recall_10, recall_100...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `recall_10`

```
        ground_truth_sets_1, ground_truth_sets_10, ground_truth_sets_100 = read_groundtruth(ground_truth_path)
        recall_1, recall_10, recall_100...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `recall_100`

```
        ground_truth_sets_1, ground_truth_sets_10, ground_truth_sets_100 = read_groundtruth(ground_truth_path)
        recall_1, recall_10, recall_100...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `remote_benchmark_knn`

```
sys.path.insert(0, parent_dir + "/legacy_benchmark")
from remote_benchmark_knn import benchmark, read_groundtruth, calculate_recall_all
import numpy a...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `res`

```
    start = time.time()
    res = table_obj.import_data(path, {'file_type': 'fvecs'})
    end = time.time()
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `reshape`

```
    d = a[0]
    return a.reshape(-1, d + 1)[:, 1:].copy()

```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `return`

```
    d = a[0]
    return a.reshape(-1, d + 1)[:, 1:].copy()

```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `rounds`

```
        threads = int(input("Enter number of threads:\n"))
        rounds = int(input("Enter number of rounds:\n"))
        benchmark(threads, rounds,...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)


## S

### `search`

```
        start = time.time()
        D, I = self.faiss_index[data_set].search(xq, self.query_top_k[data_set])
        end = time.time()
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `self`

```
class FlatKNNBenchmark:
    def __init__(self):
        self.all_data_sets = ["sift_1m", "gist_1m"]
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `set`

```
    def __init__(self):
        self.all_data_sets = ["sift_1m", "gist_1m"]
        self.dataset_path_map = {}
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `sift_1m`

```

def infinity_import_sift_1m_no_index(path):
    infinity_obj = infinity.connect(LOCAL_HOST)
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `sift_base`

```
        self.dataset_path_map = {}
        self.data_suffix = {"sift_1m": "/sift_base.fvecs", "gist_1m": "/gist_base.fvecs"}
        self.query_suffix...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `sift_benchmark`

```
    assert db_obj
    db_obj.drop_table("sift_benchmark", ConflictType.Ignore)
    db_obj.create_table("sift_benchmark", {"col1": {"type": "vector,128...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `sift_groundtruth`

```
        self.query_suffix = {"sift_1m": "/sift_query.fvecs", "gist_1m": "/gist_query.fvecs"}
        self.gt_suffix = {"sift_1m": "/sift_groundtruth.i...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `sift_query`

```
        self.data_suffix = {"sift_1m": "/sift_base.fvecs", "gist_1m": "/gist_base.fvecs"}
        self.query_suffix = {"sift_1m": "/sift_query.fvecs",...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `start`

```
    assert os.path.exists(path)
    start = time.time()
    res = table_obj.import_data(path, {'file_type': 'fvecs'})
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `sys`

```
import os
import sys
import inspect
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)


## T

### `Total`

```
        dur = end - start
        print(f"Total Dur: {dur:.2f} s")
        print(f"Query Count: {len(xq)}")
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `True`

```
        rounds = int(input("Enter number of rounds:\n"))
        benchmark(threads, rounds, data_set, 200, True, self.dataset_path_map[data_set])

```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `table_obj`

```
    db_obj.create_table("sift_benchmark", {"col1": {"type": "vector,128,float"}})
    table_obj = db_obj.get_table("sift_benchmark")
    assert table_...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `take`

```
        while True:
            # take input from user
            data_set_idx = int(input("Enter data set: sift_1m(0), gist_1m(1), or exit(2).\n"))
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `target`

```

            client_target = int(input("Enter target: all(0), infinity(1), faiss(2), or exit(3).\n"))
            if client_target == 3:
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `the`

```
            if i == 10:
                print(f"the 10th query cost time: {this_dur} s")
            dur += this_dur
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `this_dur`

```
            end = time.time()
            this_dur = end - start
            if i == 10:
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `threads`

```
    def infinity_benchmark_flat_knn(self, data_set):
        threads = int(input("Enter number of threads:\n"))
        rounds = int(input("Enter numb...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `time`

```
import inspect
import time
import infinity
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `type`

```
    db_obj.drop_table("sift_benchmark", ConflictType.Ignore)
    db_obj.create_table("sift_benchmark", {"col1": {"type": "vector,128,float"}})
    tab...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)


## U

### `user`

```
        while True:
            # take input from user
            data_set_idx = int(input("Enter data set: sift_1m(0), gist_1m(1), or exit(2).\n"))
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)


## V

### `vector`

```
    db_obj.drop_table("sift_benchmark", ConflictType.Ignore)
    db_obj.create_table("sift_benchmark", {"col1": {"type": "vector,128,float"}})
    tab...
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)

### `view`

```
def fvecs_read(fname):
    return ivecs_read(fname).view('float32')

```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)


## W

### `while`

```
    def main_loop(self):
        while True:
            # take input from user
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)


## _

### `__init__`

```
class FlatKNNBenchmark:
    def __init__(self):
        self.all_data_sets = ["sift_1m", "gist_1m"]
```

[↑ Back to docs](flat_knn_interactive_benchmark_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
