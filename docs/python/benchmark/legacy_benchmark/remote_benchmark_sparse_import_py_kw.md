# Keywords Index: remote_benchmark_sparse_import.py

**Source:** `python/benchmark/legacy_benchmark/remote_benchmark_sparse_import.py`
**Total Keywords:** 149

---


## A

### `ANY`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `All`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `Apache`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `ArgumentParser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Benchmark Infinity")
    parser.add_argument(
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `add_argument`

```
    parser = argparse.ArgumentParser(description="Benchmark Infinity")
    parser.add_argument(
        "-d",
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `agreed`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `and`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `apache`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `applicable`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `argparse`

```

import argparse
import os
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `args`

```

    args = parser.parse_args()

```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `assert`

```
        infinity_obj = infinity.connect(LOCAL_INFINITY_PATH)
    assert infinity_obj

```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)


## B

### `BASIS`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `BMP`

```
            "col1",
            index.IndexType.BMP,
            {"block_size": str(block_size), "compress_type": "compress" if compress else "raww"}
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `Benchmark`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Benchmark Infinity")
    parser.add_argument(
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `base_full`

```
    elif data_set == "splade_full":
        import_path = data_dir + "/base_full.csr"
    else:
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `base_small`

```
    if data_set == "splade_small":
        import_path = data_dir + "/base_small.csr"
    elif data_set == "splade_1M":
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `benchmark`

```
    current_path = os.getcwd()
    data_dir = current_path + "/test/data/benchmark/splade"
    print(f"Data Dir: {data_dir}")
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `block_size`

```
        data_set: str,
        block_size: int,
        compress: bool,
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `bool`

```
        block_size: int,
        compress: bool,
        opt_topk: int,
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `bp_reorder`

```
        opt_topk: int,
        bp_reorder: bool,
        remote: bool,
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)


## C

### `CONDITIONS`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `Copyright`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `Create`

```
    dur = end - start
    print(f"Create index on splade cost time: {dur} s")

```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `col1`

```
    db_obj.create_table(
        "splade_benchmark", {"col1": {"type": "sparse,30109,float,int16"}}
    )
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `common`

```
from infinity import index
from infinity.common import LOCAL_HOST, LOCAL_INFINITY_PATH
from infinity.errors import ErrorCode
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `compliance`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `compress`

```
        block_size: int,
        compress: bool,
        opt_topk: int,
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `compress_type`

```
            index.IndexType.BMP,
            {"block_size": str(block_size), "compress_type": "compress" if compress else "raww"}
        )
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `connect`

```
    if remote:
        infinity_obj = infinity.connect(LOCAL_HOST)
    else:
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `copy`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `cost`

```
    dur = end - start
    print(f"Import splade cost time: {dur} s")
    assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `create_index`

```
    start = time.time()
    res = table_obj.create_index(
        "splade_index",
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `create_table`

```
    db_obj.drop_table("splade_benchmark")
    db_obj.create_table(
        "splade_benchmark", {"col1": {"type": "sparse,30109,float,int16"}}
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `csr`

```
    if data_set == "splade_small":
        import_path = data_dir + "/base_small.csr"
    elif data_set == "splade_1M":
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `current_path`

```
):
    current_path = os.getcwd()
    data_dir = current_path + "/test/data/benchmark/splade"
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)


## D

### `Data`

```
    data_dir = current_path + "/test/data/benchmark/splade"
    print(f"Data Dir: {data_dir}")

```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `Dir`

```
    data_dir = current_path + "/test/data/benchmark/splade"
    print(f"Data Dir: {data_dir}")

```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `data`

```

def import_data(
        data_set: str,
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `data_dir`

```
    current_path = os.getcwd()
    data_dir = current_path + "/test/data/benchmark/splade"
    print(f"Data Dir: {data_dir}")
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `data_set`

```
def import_data(
        data_set: str,
        block_size: int,
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `db_obj`

```

    db_obj = infinity_obj.get_database("default_db")
    assert db_obj
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `def`

```

def import_data(
        data_set: str,
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `default`

```

    db_obj = infinity_obj.get_database("default_db")
    assert db_obj
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `default_db`

```

    db_obj = infinity_obj.get_database("default_db")
    assert db_obj
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `description`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Benchmark Infinity")
    parser.add_argument(
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `dest`

```
        default="splade_small",
        dest="data_set",
    )
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `distributed`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `drop_table`

```
    assert db_obj
    db_obj.drop_table("splade_benchmark")
    db_obj.create_table(
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `dur`

```
    end = time.time()
    dur = end - start
    print(f"Import splade cost time: {dur} s")
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)


## E

### `ErrorCode`

```
from infinity.common import LOCAL_HOST, LOCAL_INFINITY_PATH
from infinity.errors import ErrorCode

```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `Exception`

```
    else:
        raise Exception("Invalid data set")

```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `either`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `elif`

```
        import_path = data_dir + "/base_small.csr"
    elif data_set == "splade_1M":
        import_path = data_dir + "/base_1M.csr"
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `else`

```
        import_path = data_dir + "/base_full.csr"
    else:
        raise Exception("Invalid data set")
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `end`

```
    res = table_obj.import_data(import_path, {"file_type": "csr"})
    end = time.time()
    dur = end - start
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `error_code`

```
    print(f"Import splade cost time: {dur} s")
    assert res.error_code == ErrorCode.OK

```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `errors`

```
from infinity.common import LOCAL_HOST, LOCAL_INFINITY_PATH
from infinity.errors import ErrorCode

```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `except`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `exists`

```

    assert os.path.exists(import_path)
    start = time.time()
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `express`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)


## F

### `file`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `file_type`

```
    start = time.time()
    res = table_obj.import_data(import_path, {"file_type": "csr"})
    end = time.time()
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `float`

```
    db_obj.create_table(
        "splade_benchmark", {"col1": {"type": "sparse,30109,float,int16"}}
    )
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `for`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `from`

```
import infinity
from infinity import index
from infinity.common import LOCAL_HOST, LOCAL_INFINITY_PATH
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)


## G

### `get_database`

```

    db_obj = infinity_obj.get_database("default_db")
    assert db_obj
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `get_table`

```
    )
    table_obj = db_obj.get_table("splade_benchmark")
    assert table_obj
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `getcwd`

```
):
    current_path = os.getcwd()
    data_dir = current_path + "/test/data/benchmark/splade"
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `governing`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)


## H

### `https`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)


## I

### `Import`

```
    dur = end - start
    print(f"Import splade cost time: {dur} s")
    assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `Inc`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `IndexInfo`

```
        "splade_index",
        index.IndexInfo(
            "col1",
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `IndexType`

```
            "col1",
            index.IndexType.BMP,
            {"block_size": str(block_size), "compress_type": "compress" if compress else "raww"}
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `InfiniFlow`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `Infinity`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Benchmark Infinity")
    parser.add_argument(
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `Invalid`

```
    else:
        raise Exception("Invalid data set")

```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `implied`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `import`

```

import argparse
import os
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `import_data`

```

def import_data(
        data_set: str,
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `import_path`

```
    if data_set == "splade_small":
        import_path = data_dir + "/base_small.csr"
    elif data_set == "splade_1M":
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `index`

```
import infinity
from infinity import index
from infinity.common import LOCAL_HOST, LOCAL_INFINITY_PATH
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `infinity`

```

import infinity
from infinity import index
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `infinity_obj`

```

    infinity_obj = None
    if remote:
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `int`

```
        data_set: str,
        block_size: int,
        compress: bool,
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `int16`

```
    db_obj.create_table(
        "splade_benchmark", {"col1": {"type": "sparse,30109,float,int16"}}
    )
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)


## K

### `KIND`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)


## L

### `LICENSE`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `LOCAL_HOST`

```
from infinity import index
from infinity.common import LOCAL_HOST, LOCAL_INFINITY_PATH
from infinity.errors import ErrorCode
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `LOCAL_INFINITY_PATH`

```
from infinity import index
from infinity.common import LOCAL_HOST, LOCAL_INFINITY_PATH
from infinity.errors import ErrorCode
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `License`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `Licensed`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `language`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `law`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `licenses`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `limitations`

```
# See the License for the specific language governing permissions and
# limitations under the License.

```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)


## M

### `may`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)


## N

### `None`

```

    infinity_obj = None
    if remote:
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `not`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)


## O

### `Optimize`

```
        dur = end - start
        print(f"Optimize index on splade cost time: {dur} s")

```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `obtain`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `opt_topk`

```
        compress: bool,
        opt_topk: int,
        bp_reorder: bool,
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `optimize`

```
            options["bp_reorder"] = ""
        res = table_obj.optimize("splade_index", options)
        assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `options`

```
        start = time.time()
        options = {}
        if opt_topk != 0:
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `org`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)


## P

### `parse_args`

```

    args = parser.parse_args()

```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `parser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Benchmark Infinity")
    parser.add_argument(
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `path`

```
):
    current_path = os.getcwd()
    data_dir = current_path + "/test/data/benchmark/splade"
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `permissions`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `print`

```
    data_dir = current_path + "/test/data/benchmark/splade"
    print(f"Data Dir: {data_dir}")

```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)


## R

### `raise`

```
    else:
        raise Exception("Invalid data set")

```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `raww`

```
            index.IndexType.BMP,
            {"block_size": str(block_size), "compress_type": "compress" if compress else "raww"}
        )
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `remote`

```
        bp_reorder: bool,
        remote: bool,
):
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `required`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `res`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `reserved`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `rights`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)


## S

### `See`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `set`

```
def import_data(
        data_set: str,
        block_size: int,
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `software`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `sparse`

```
    db_obj.create_table(
        "splade_benchmark", {"col1": {"type": "sparse,30109,float,int16"}}
    )
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `specific`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `splade`

```
    current_path = os.getcwd()
    data_dir = current_path + "/test/data/benchmark/splade"
    print(f"Data Dir: {data_dir}")
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `splade_benchmark`

```
    assert db_obj
    db_obj.drop_table("splade_benchmark")
    db_obj.create_table(
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `splade_full`

```
        import_path = data_dir + "/base_1M.csr"
    elif data_set == "splade_full":
        import_path = data_dir + "/base_full.csr"
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `splade_index`

```
    res = table_obj.create_index(
        "splade_index",
        index.IndexInfo(
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `splade_small`

```

    if data_set == "splade_small":
        import_path = data_dir + "/base_small.csr"
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `start`

```
    assert os.path.exists(import_path)
    start = time.time()
    res = table_obj.import_data(import_path, {"file_type": "csr"})
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `str`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)


## T

### `True`

```
    parser.add_argument("--block_size", type=int, default=8, dest="block_size")
    parser.add_argument("--compress", type=bool, default=True, dest="c...
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `table_obj`

```
    )
    table_obj = db_obj.get_table("splade_benchmark")
    assert table_obj
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `test`

```
    current_path = os.getcwd()
    data_dir = current_path + "/test/data/benchmark/splade"
    print(f"Data Dir: {data_dir}")
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `the`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `this`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `time`

```
import os
import time

```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `topk`

```
        compress: bool,
        opt_topk: int,
        bp_reorder: bool,
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `type`

```
    db_obj.create_table(
        "splade_benchmark", {"col1": {"type": "sparse,30109,float,int16"}}
    )
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)


## U

### `Unless`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `under`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `use`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)


## V

### `Version`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)


## W

### `WARRANTIES`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `WITHOUT`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `with`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `writing`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `www`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)


## Y

### `You`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)

### `you`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](remote_benchmark_sparse_import_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
