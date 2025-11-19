# Keywords Index: remote_benchmark_knn_import.py

**Source:** `python/benchmark/legacy_benchmark/remote_benchmark_knn_import.py`
**Total Keywords:** 167

---


## A

### `ANY`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `All`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `Apache`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `ArgumentParser`

```

    parser = argparse.ArgumentParser(description="Benchmark Infinity")

```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `add_argument`

```

    parser.add_argument("-d", "--data", type=str, default="sift_1m", dest="data_set")
    parser.add_argument("--m", type=int, default=16, dest="m")
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `agreed`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `and`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `apache`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `applicable`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `argparse`

```

import argparse
import os
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `args`

```

    args = parser.parse_args()

```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `assert`

```
    infinity_obj = infinity.connect(LOCAL_HOST)
    assert infinity_obj

```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)


## B

### `BASIS`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `Benchmark`

```

    parser = argparse.ArgumentParser(description="Benchmark Infinity")

```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `benchmark`

```
    assert db_obj
    table_name = f"sift_benchmark"
    db_obj.drop_table(table_name)
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `build`

```

def import_data(path, dataset: str, m: int, ef_construction: int, build_type: str, encode_type: str, compress_type: str):
    print(f"dataset: {datas...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `build_type`

```

def import_data(path, dataset: str, m: int, ef_construction: int, build_type: str, encode_type: str, compress_type: str):
    print(f"dataset: {datas...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)


## C

### `CONDITIONS`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `ConflictType`

```
from infinity import index
from infinity.common import LOCAL_HOST, ConflictType
from infinity.errors import ErrorCode
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `Copyright`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `Create`

```
    dur = end - start
    print(f"Create index on sift_1m cost time: {dur} s")

```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `client`

```
from infinity.errors import ErrorCode
from infinity.remote_thrift.client import ThriftInfinityClient
from infinity.remote_thrift.table import RemoteTa...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `col1`

```
    db_obj.drop_table(table_name)
    db_obj.create_table(table_name, {"col1": {"type": "vector,128,float"}})
    table_obj = db_obj.get_table(table_n...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `common`

```
from infinity import index
from infinity.common import LOCAL_HOST, ConflictType
from infinity.errors import ErrorCode
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `compliance`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `compress`

```

def import_data(path, dataset: str, m: int, ef_construction: int, build_type: str, encode_type: str, compress_type: str):
    print(f"dataset: {datas...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `compress_to_lvq`

```
    if compress_type == "lvq":
        res = table_obj.optimize("hnsw_index", {"compress_to_lvq": "true"})
    if compress_type == "rabitq":
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `compress_to_rabitq`

```
    if compress_type == "rabitq":
        res = table_obj.optimize("hnsw_index", {"compress_to_rabitq": "true"})

```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `compress_type`

```

def import_data(path, dataset: str, m: int, ef_construction: int, build_type: str, encode_type: str, compress_type: str):
    print(f"dataset: {datas...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `connect`

```
def import_sift_1m(path, m: int, ef_construction: int, build_type: str, encode_type: str, compress_type: str):
    infinity_obj = infinity.connect(LOC...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `copy`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `cost`

```
    dur = end - start
    print(f"Import sift_1m cost time: {dur} s")

```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `create_index`

```
    start = time.time()
    create_index(table_obj, m, ef_construction, build_type, encode_type, compress_type)
    end = time.time()
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `create_table`

```
    db_obj.drop_table(table_name)
    db_obj.create_table(table_name, {"col1": {"type": "vector,128,float"}})
    table_obj = db_obj.get_table(table_n...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `current_path`

```
if __name__ == "__main__":
    current_path = os.getcwd()

```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)


## D

### `Data`

```
    data_dir = current_path + "/test/data/benchmark/" + args.data_set
    print(f"Data Dir: {data_dir}")

```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `Dir`

```
    data_dir = current_path + "/test/data/benchmark/" + args.data_set
    print(f"Data Dir: {data_dir}")

```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `data`

```

def import_data(path, dataset: str, m: int, ef_construction: int, build_type: str, encode_type: str, compress_type: str):
    print(f"dataset: {datas...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `data_dir`

```

    data_dir = current_path + "/test/data/benchmark/" + args.data_set
    print(f"Data Dir: {data_dir}")
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `data_set`

```

    parser.add_argument("-d", "--data", type=str, default="sift_1m", dest="data_set")
    parser.add_argument("--m", type=int, default=16, dest="m")
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `dataset`

```

def import_data(path, dataset: str, m: int, ef_construction: int, build_type: str, encode_type: str, compress_type: str):
    print(f"dataset: {datas...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `db_obj`

```

    db_obj = infinity_obj.get_database("default_db")
    assert db_obj
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `def`

```

def import_data(path, dataset: str, m: int, ef_construction: int, build_type: str, encode_type: str, compress_type: str):
    print(f"dataset: {datas...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `default`

```

    db_obj = infinity_obj.get_database("default_db")
    assert db_obj
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `default_db`

```

    db_obj = infinity_obj.get_database("default_db")
    assert db_obj
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `description`

```

    parser = argparse.ArgumentParser(description="Benchmark Infinity")

```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `dest`

```

    parser.add_argument("-d", "--data", type=str, default="sift_1m", dest="data_set")
    parser.add_argument("--m", type=int, default=16, dest="m")
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `distributed`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `drop_index`

```
def create_index(table_obj, m: int, ef_construction: int, build_type: str, encode_type: str, compress_type: str):
    res = table_obj.drop_index("hnsw...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `drop_table`

```
    table_name = f"sift_benchmark"
    db_obj.drop_table(table_name)
    db_obj.create_table(table_name, {"col1": {"type": "vector,128,float"}})
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `dur`

```
    end = time.time()
    dur = end - start
    print(f"Import sift_1m cost time: {dur} s")
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)


## E

### `ErrorCode`

```
from infinity.common import LOCAL_HOST, ConflictType
from infinity.errors import ErrorCode
from infinity.remote_thrift.client import ThriftInfinityCli...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `Exception`

```
    else:
        raise Exception("Invalid data set")

```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `ef_construction`

```

def import_data(path, dataset: str, m: int, ef_construction: int, build_type: str, encode_type: str, compress_type: str):
    print(f"dataset: {datas...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `efc`

```
    parser.add_argument("--m", type=int, default=16, dest="m")
    parser.add_argument("--efc", type=int, default=200, dest="ef_construction")
    par...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `either`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `elif`

```
        import_sift_1m(path + "/sift_base.fvecs", m, ef_construction, build_type, encode_type, compress_type)
    elif dataset == "sift_10k":
        ...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `else`

```
        import_msmarco_1m(path + "/msmarco_base.fvecs", m, ef_construction, build_type, encode_type, compress_type)
    else:
        raise Exception(...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `encode`

```

def import_data(path, dataset: str, m: int, ef_construction: int, build_type: str, encode_type: str, compress_type: str):
    print(f"dataset: {datas...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `encode_type`

```

def import_data(path, dataset: str, m: int, ef_construction: int, build_type: str, encode_type: str, compress_type: str):
    print(f"dataset: {datas...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `end`

```
    res = table_obj.import_data(path, {"file_type": "fvecs"})
    end = time.time()
    dur = end - start
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `error_code`

```

    assert res.error_code == ErrorCode.OK

```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `errors`

```
from infinity.common import LOCAL_HOST, ConflictType
from infinity.errors import ErrorCode
from infinity.remote_thrift.client import ThriftInfinityCli...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `except`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `exists`

```

    assert os.path.exists(path)

```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `express`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)


## F

### `file`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `file_type`

```
    start = time.time()
    res = table_obj.import_data(path, {"file_type": "fvecs"})
    end = time.time()
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `float`

```
    db_obj.drop_table(table_name)
    db_obj.create_table(table_name, {"col1": {"type": "vector,128,float"}})
    table_obj = db_obj.get_table(table_n...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `for`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `from`

```
import infinity
from infinity import index
from infinity.common import LOCAL_HOST, ConflictType
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `fvecs`

```
    if dataset == "sift_1m":
        import_sift_1m(path + "/sift_base.fvecs", m, ef_construction, build_type, encode_type, compress_type)
    elif da...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)


## G

### `get_database`

```

    db_obj = infinity_obj.get_database("default_db")
    assert db_obj
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `get_table`

```
    db_obj.create_table(table_name, {"col1": {"type": "vector,128,float"}})
    table_obj = db_obj.get_table(table_name)
    assert table_obj
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `getcwd`

```
if __name__ == "__main__":
    current_path = os.getcwd()

```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `gist_1m`

```
        import_sift_1m(path + "/sift10k_base.fvecs", m, ef_construction, build_type, encode_type, compress_type)
    elif dataset == "gist_1m":
      ...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `gist_base`

```
    elif dataset == "gist_1m":
        import_gist_1m(path + "/gist_base.fvecs", m, ef_construction, build_type, encode_type, compress_type)
    elif ...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `gist_benchmark`

```
    assert db_obj
    table_name = f"gist_benchmark"
    db_obj.drop_table(table_name)
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `governing`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)


## H

### `Hnsw`

```
            "col1",
            index.IndexType.Hnsw,
            {
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `hnsw_index`

```
def create_index(table_obj, m: int, ef_construction: int, build_type: str, encode_type: str, compress_type: str):
    res = table_obj.drop_index("hnsw...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `https`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)


## I

### `Ignore`

```
def create_index(table_obj, m: int, ef_construction: int, build_type: str, encode_type: str, compress_type: str):
    res = table_obj.drop_index("hnsw...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `Import`

```
    dur = end - start
    print(f"Import sift_1m cost time: {dur} s")

```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `Inc`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `IndexInfo`

```
        "hnsw_index",
        index.IndexInfo(
            "col1",
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `IndexType`

```
            "col1",
            index.IndexType.Hnsw,
            {
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `InfiniFlow`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `Infinity`

```
from infinity.errors import ErrorCode
from infinity.remote_thrift.client import ThriftInfinityClient
from infinity.remote_thrift.table import RemoteTa...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `Invalid`

```
    else:
        raise Exception("Invalid data set")

```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `implied`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `import`

```

import argparse
import os
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `import_data`

```

def import_data(path, dataset: str, m: int, ef_construction: int, build_type: str, encode_type: str, compress_type: str):
    print(f"dataset: {datas...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `import_gist_1m`

```
    elif dataset == "gist_1m":
        import_gist_1m(path + "/gist_base.fvecs", m, ef_construction, build_type, encode_type, compress_type)
    elif ...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `import_msmarco_1m`

```
    elif dataset == "msmarco_1m":
        import_msmarco_1m(path + "/msmarco_base.fvecs", m, ef_construction, build_type, encode_type, compress_type)
...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `import_sift_1m`

```
    if dataset == "sift_1m":
        import_sift_1m(path + "/sift_base.fvecs", m, ef_construction, build_type, encode_type, compress_type)
    elif da...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `index`

```
import infinity
from infinity import index
from infinity.common import LOCAL_HOST, ConflictType
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `infinity`

```

import infinity
from infinity import index
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `infinity_obj`

```
def import_sift_1m(path, m: int, ef_construction: int, build_type: str, encode_type: str, compress_type: str):
    infinity_obj = infinity.connect(LOC...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `int`

```

def import_data(path, dataset: str, m: int, ef_construction: int, build_type: str, encode_type: str, compress_type: str):
    print(f"dataset: {datas...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)


## K

### `KIND`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)


## L

### `LICENSE`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `LOCAL_HOST`

```
from infinity import index
from infinity.common import LOCAL_HOST, ConflictType
from infinity.errors import ErrorCode
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `License`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `Licensed`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `language`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `law`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `licenses`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `limitations`

```
# See the License for the specific language governing permissions and
# limitations under the License.

```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `lsg`

```
    parser.add_argument("--efc", type=int, default=200, dest="ef_construction")
    parser.add_argument("-b", "--build", type=str, default="plain", de...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `lvq`

```

    if compress_type == "lvq":
        res = table_obj.optimize("hnsw_index", {"compress_to_lvq": "true"})
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)


## M

### `may`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `metric`

```
                "ef_construction": str(ef_construction),
                "metric": "l2",
                "build_type": build_type,
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `msmarco_1m`

```
        import_gist_1m(path + "/gist_base.fvecs", m, ef_construction, build_type, encode_type, compress_type)
    elif dataset == "msmarco_1m":
      ...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `msmarco_base`

```
    elif dataset == "msmarco_1m":
        import_msmarco_1m(path + "/msmarco_base.fvecs", m, ef_construction, build_type, encode_type, compress_type)
...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `msmarco_benchmark`

```
    assert db_obj
    table_name = f"msmarco_benchmark"
    db_obj.drop_table(table_name)
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)


## N

### `not`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)


## O

### `obtain`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `optimize`

```
    if compress_type == "lvq":
        res = table_obj.optimize("hnsw_index", {"compress_to_lvq": "true"})
    if compress_type == "rabitq":
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `org`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)


## P

### `parse_args`

```

    args = parser.parse_args()

```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `parser`

```

    parser = argparse.ArgumentParser(description="Benchmark Infinity")

```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `path`

```

def import_data(path, dataset: str, m: int, ef_construction: int, build_type: str, encode_type: str, compress_type: str):
    print(f"dataset: {datas...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `permissions`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `plain`

```
    parser.add_argument("--efc", type=int, default=200, dest="ef_construction")
    parser.add_argument("-b", "--build", type=str, default="plain", de...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `print`

```
def import_data(path, dataset: str, m: int, ef_construction: int, build_type: str, encode_type: str, compress_type: str):
    print(f"dataset: {datase...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)


## R

### `RemoteTable`

```
from infinity.remote_thrift.client import ThriftInfinityClient
from infinity.remote_thrift.table import RemoteTable

```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `rabitq`

```
        res = table_obj.optimize("hnsw_index", {"compress_to_lvq": "true"})
    if compress_type == "rabitq":
        res = table_obj.optimize("hnsw_i...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `raise`

```
    else:
        raise Exception("Invalid data set")

```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `remote_thrift`

```
from infinity.errors import ErrorCode
from infinity.remote_thrift.client import ThriftInfinityClient
from infinity.remote_thrift.table import RemoteTa...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `required`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `res`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `reserved`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `rights`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)


## S

### `See`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `set`

```

def import_data(path, dataset: str, m: int, ef_construction: int, build_type: str, encode_type: str, compress_type: str):
    print(f"dataset: {datas...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `sift10k_base`

```
    elif dataset == "sift_10k":
        import_sift_1m(path + "/sift10k_base.fvecs", m, ef_construction, build_type, encode_type, compress_type)
    e...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `sift_10k`

```
        import_sift_1m(path + "/sift_base.fvecs", m, ef_construction, build_type, encode_type, compress_type)
    elif dataset == "sift_10k":
        ...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `sift_1m`

```
    print(f"dataset: {dataset}, m: {m}, ef_construction: {ef_construction}")
    if dataset == "sift_1m":
        import_sift_1m(path + "/sift_base.fv...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `sift_base`

```
    if dataset == "sift_1m":
        import_sift_1m(path + "/sift_base.fvecs", m, ef_construction, build_type, encode_type, compress_type)
    elif da...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `sift_benchmark`

```
    assert db_obj
    table_name = f"sift_benchmark"
    db_obj.drop_table(table_name)
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `software`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `specific`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `start`

```

    start = time.time()
    res = table_obj.import_data(path, {"file_type": "fvecs"})
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `str`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)


## T

### `ThriftInfinityClient`

```
from infinity.errors import ErrorCode
from infinity.remote_thrift.client import ThriftInfinityClient
from infinity.remote_thrift.table import RemoteTa...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `table`

```
from infinity.remote_thrift.client import ThriftInfinityClient
from infinity.remote_thrift.table import RemoteTable

```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `table_name`

```
    assert db_obj
    table_name = f"sift_benchmark"
    db_obj.drop_table(table_name)
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `table_obj`

```
    db_obj.create_table(table_name, {"col1": {"type": "vector,128,float"}})
    table_obj = db_obj.get_table(table_name)
    assert table_obj
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `test`

```

    data_dir = current_path + "/test/data/benchmark/" + args.data_set
    print(f"Data Dir: {data_dir}")
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `the`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `this`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `time`

```
import os
import time

```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `true`

```
    if compress_type == "lvq":
        res = table_obj.optimize("hnsw_index", {"compress_to_lvq": "true"})
    if compress_type == "rabitq":
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `type`

```

def import_data(path, dataset: str, m: int, ef_construction: int, build_type: str, encode_type: str, compress_type: str):
    print(f"dataset: {datas...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)


## U

### `Unless`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `under`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `use`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)


## V

### `Version`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `vector`

```
    db_obj.drop_table(table_name)
    db_obj.create_table(table_name, {"col1": {"type": "vector,128,float"}})
    table_obj = db_obj.get_table(table_n...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)


## W

### `WARRANTIES`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `WITHOUT`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `with`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `writing`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `www`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)


## Y

### `You`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)

### `you`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](remote_benchmark_knn_import_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
