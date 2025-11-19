# Keywords Index: infinity_client.py

**Source:** `python/benchmark/clients/infinity_client.py`
**Total Keywords:** 199

---


## A

### `Any`

```
import h5py
from typing import Any
import logging
```

[↑ Back to docs](infinity_client_py_docs.md)

### `abspath`

```
import os
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](infinity_client_py_docs.md)

### `action`

```
            with open(dataset_path, "r") as f:
                actions = []
                for i, line in enumerate(f):
```

[↑ Back to docs](infinity_client_py_docs.md)

### `actions`

```
            with open(dataset_path, "r") as f:
                actions = []
                for i, line in enumerate(f):
```

[↑ Back to docs](infinity_client_py_docs.md)

### `all`

```
        """
        The conf_path configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions....
```

[↑ Back to docs](infinity_client_py_docs.md)

### `alpha`

```
                self.data["topK"],
                {"alpha": str(self.data["alpha"]), "beta": str(self.data["beta"])},
            )
```

[↑ Back to docs](infinity_client_py_docs.md)

### `and`

```
parent_dir = os.path.dirname(current_dir)
grandparent_dir = os.path.dirname(parent_dir)
if grandparent_dir not in sys.path:
```

[↑ Back to docs](infinity_client_py_docs.md)

### `append`

```
            if value["type"] == "text":
                indexs.append(index.IndexInfo(key, index.IndexType.FullText))
            elif value["type"] =...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `are`

```
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
grandparent_dir = os.path.dirname(parent_dir)
```

[↑ Back to docs](infinity_client_py_docs.md)


## B

### `BMP`

```
                indexs.append(index.IndexInfo(key, index.IndexType.Hnsw, params))
            elif value["type"] == "BMP":
                params = {}
```

[↑ Back to docs](infinity_client_py_docs.md)

### `BaseClient`

```
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
from .base_client import BaseClient

```

[↑ Back to docs](infinity_client_py_docs.md)

### `base_client`

```
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
from .base_client import BaseClient

```

[↑ Back to docs](infinity_client_py_docs.md)

### `batch_size`

```
            self.download_data(self.data["data_link"], dataset_path)
        if "insert_batch_size" in self.data:
            batch_size = self.data["...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `beta`

```
                self.data["topK"],
                {"alpha": str(self.data["alpha"]), "beta": str(self.data["beta"])},
            )
```

[↑ Back to docs](infinity_client_py_docs.md)

### `body`

```
                    self.data['topK'],
                    {"default_field": "body"}
                )
```

[↑ Back to docs](infinity_client_py_docs.md)

### `build`

```
from infinity.common import SparseVector
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
from .base_client import BaseClie...
```

[↑ Back to docs](infinity_client_py_docs.md)


## C

### `ConflictType`

```
        db_obj = self.client.get_database("default_db")
        db_obj.drop_table(self.table_name, infinity.common.ConflictType.Ignore)
        db_obj...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `class`

```

class InfinityClient(BaseClient):
    def __init__(self, conf_path: str) -> None:
```

[↑ Back to docs](infinity_client_py_docs.md)

### `client`

```
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
from .base_client import BaseClient

```

[↑ Back to docs](infinity_client_py_docs.md)

### `client_id`

```

    def do_single_query(self, query_id, client_id) -> list[Any]:
        result = None
```

[↑ Back to docs](infinity_client_py_docs.md)

### `clients`

```

    def setup_clients(self, num_threads=1):
        host, port = self.data["host"].split(":")
```

[↑ Back to docs](infinity_client_py_docs.md)

### `col1`

```
            query_builder.match_sparse(
                list(self.data["schema"].keys())[0],#vector column name:col1
                SparseVector(**{"...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `column`

```
            query_builder.match_sparse(
                list(self.data["schema"].keys())[0],#vector column name:col1
                SparseVector(**{"...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `common`

```
from infinity import NetworkAddress
from infinity.common import SparseVector
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuild...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `conf_path`

```
class InfinityClient(BaseClient):
    def __init__(self, conf_path: str) -> None:
        """
```

[↑ Back to docs](infinity_client_py_docs.md)

### `configuration`

```
        """
        The conf_path configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions....
```

[↑ Back to docs](infinity_client_py_docs.md)

### `connect`

```
        host, port = self.data["host"].split(":")
        self.client = infinity.connect(NetworkAddress(host, int(port)))
        self.table_name = se...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `continue`

```
                            )
                            continue
                        row_dict = {
```

[↑ Back to docs](infinity_client_py_docs.md)

### `create`

```
        db_obj.drop_table(self.table_name, infinity.common.ConflictType.Ignore)
        db_obj.create_table(self.table_name, self.data["schema"])
    ...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `create_index`

```
        for i, idx in enumerate(indexs):
            table_obj.create_index(f"index{i}", idx)

```

[↑ Back to docs](infinity_client_py_docs.md)

### `create_table`

```
        db_obj.drop_table(self.table_name, infinity.common.ConflictType.Ignore)
        db_obj.create_table(self.table_name, self.data["schema"])
    ...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `csr`

```
                        tb.insert(current_batch)
        elif ext == ".csr":
            if self.data["use_import"]:
```

[↑ Back to docs](infinity_client_py_docs.md)

### `csv`

```
                    table_obj.insert(actions)
        elif ext == ".csv":
            if self.data["use_import"]:
```

[↑ Back to docs](infinity_client_py_docs.md)

### `current_batch`

```
                ) as data_file:
                    current_batch = []
                    for i, line in enumerate(data_file):
```

[↑ Back to docs](infinity_client_py_docs.md)

### `current_dir`

```
import os
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](infinity_client_py_docs.md)

### `custom_headers`

```
            else:
                custom_headers = []
                headers = self.data["schema"]
```

[↑ Back to docs](infinity_client_py_docs.md)


## D

### `data`

```
        with open(conf_path, "r") as f:
            self.data = json.load(f)
        host, port = self.data["host"].split(":")
```

[↑ Back to docs](infinity_client_py_docs.md)

### `data_file`

```
                    dataset_path, "r", encoding="utf-8", errors="replace"
                ) as data_file:
                    current_batch = []
```

[↑ Back to docs](infinity_client_py_docs.md)

### `data_link`

```
        if not os.path.exists(dataset_path):
            self.download_data(self.data["data_link"], dataset_path)
        if "insert_batch_size" in se...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `data_mode`

```
        self.table_name = self.data["name"]
        self.data_mode = self.data["mode"]
        self.path_prefix = os.path.dirname(os.path.dirname(os.p...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `data_path`

```

        dataset_path = os.path.join(self.path_prefix, self.data["data_path"])
        if not os.path.exists(dataset_path):
```

[↑ Back to docs](infinity_client_py_docs.md)

### `dataset_path`

```

        dataset_path = os.path.join(self.path_prefix, self.data["data_path"])
        if not os.path.exists(dataset_path):
```

[↑ Back to docs](infinity_client_py_docs.md)

### `db_obj`

```
        """
        db_obj = self.client.get_database("default_db")
        db_obj.drop_table(self.table_name, infinity.common.ConflictType.Ignore)
```

[↑ Back to docs](infinity_client_py_docs.md)

### `def`

```
class InfinityClient(BaseClient):
    def __init__(self, conf_path: str) -> None:
        """
```

[↑ Back to docs](infinity_client_py_docs.md)

### `default_db`

```
        """
        db_obj = self.client.get_database("default_db")
        db_obj.drop_table(self.table_name, infinity.common.ConflictType.Ignore)
```

[↑ Back to docs](infinity_client_py_docs.md)

### `default_field`

```
                    self.data['topK'],
                    {"default_field": "body"}
                )
```

[↑ Back to docs](infinity_client_py_docs.md)

### `delimiter`

```
            if self.data["use_import"]:
                table_obj.import_data(dataset_path, import_options={"delimiter": "\t"})
            else:
```

[↑ Back to docs](infinity_client_py_docs.md)

### `dirname`

```
import os
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](infinity_client_py_docs.md)

### `do_single_query`

```

    def do_single_query(self, query_id, client_id) -> list[Any]:
        result = None
```

[↑ Back to docs](infinity_client_py_docs.md)

### `download_data`

```
        if not os.path.exists(dataset_path):
            self.download_data(self.data["data_link"], dataset_path)
        if "insert_batch_size" in se...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `drop_table`

```
        db_obj = self.client.get_database("default_db")
        db_obj.drop_table(self.table_name, infinity.common.ConflictType.Ignore)
        db_obj...
```

[↑ Back to docs](infinity_client_py_docs.md)


## E

### `elif`

```
                indexs.append(index.IndexInfo(key, index.IndexType.FullText))
            elif value["type"] == "HNSW":
                params = {}
```

[↑ Back to docs](infinity_client_py_docs.md)

### `else`

```
                table_obj.import_data(dataset_path, import_options={"delimiter": "\t"})
            else:
                custom_headers = []
```

[↑ Back to docs](infinity_client_py_docs.md)

### `encoding`

```
                with open(
                    dataset_path, "r", encoding="utf-8", errors="replace"
                ) as data_file:
```

[↑ Back to docs](infinity_client_py_docs.md)

### `enumerate`

```
        indexs = self._parse_index_schema(self.data["index"])
        for i, idx in enumerate(indexs):
            table_obj.create_index(f"index{i}",...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `equal`

```
                            logging.info(
                                f"row = {i}, row_len = {len(row)}, not equal headers len, skip"
            ...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `errors`

```
                with open(
                    dataset_path, "r", encoding="utf-8", errors="replace"
                ) as data_file:
```

[↑ Back to docs](infinity_client_py_docs.md)

### `exists`

```
        dataset_path = os.path.join(self.path_prefix, self.data["data_path"])
        if not os.path.exists(dataset_path):
            self.download_d...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `ext`

```
        """
        The conf_path configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions....
```

[↑ Back to docs](infinity_client_py_docs.md)

### `extra_result`

```
        if self.data_mode == "vector":
            res, res_type, extra_result = (
                table_obj.output(["_row_id"])
```

[↑ Back to docs](infinity_client_py_docs.md)

### `extract`

```
        """
        The conf_path configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions....
```

[↑ Back to docs](infinity_client_py_docs.md)


## F

### `File`

```
        elif ext == ".hdf5":
            with h5py.File(dataset_path, "r") as f:
                actions = []
```

[↑ Back to docs](infinity_client_py_docs.md)

### `FullText`

```
            if value["type"] == "text":
                indexs.append(index.IndexInfo(key, index.IndexType.FullText))
            elif value["type"] =...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `feature`

```
            batch_size = self.data["insert_batch_size"]
        features = list(self.data["schema"].keys())
        _, ext = os.path.splitext(dataset_...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `features`

```
            batch_size = self.data["insert_batch_size"]
        features = list(self.data["schema"].keys())
        _, ext = os.path.splitext(dataset_...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `file`

```
import os
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](infinity_client_py_docs.md)

### `file_type`

```
            if self.data["use_import"]:
                table_obj.import_data(dataset_path, {"file_type": "csr"})
        else:
```

[↑ Back to docs](infinity_client_py_docs.md)

### `float`

```
                    query,
                    "float",
                    self.data["metric_type"],
```

[↑ Back to docs](infinity_client_py_docs.md)

### `for`

```
        """
        The conf_path configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions....
```

[↑ Back to docs](infinity_client_py_docs.md)

### `from`

```

from infinity_http import infinity_http
import json
```

[↑ Back to docs](infinity_client_py_docs.md)

### `fulltext`

```
            result = res["ROW_ID"]
        elif self.data_mode == "fulltext":
            res, res_type, extra_result = (
```

[↑ Back to docs](infinity_client_py_docs.md)

### `functions`

```
        """
        The conf_path configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions....
```

[↑ Back to docs](infinity_client_py_docs.md)


## G

### `get`

```
        """
        db_obj = self.client.get_database("default_db")
        db_obj.drop_table(self.table_name, infinity.common.ConflictType.Ignore)
```

[↑ Back to docs](infinity_client_py_docs.md)

### `get_database`

```
        """
        db_obj = self.client.get_database("default_db")
        db_obj.drop_table(self.table_name, infinity.common.ConflictType.Ignore)
```

[↑ Back to docs](infinity_client_py_docs.md)

### `get_table`

```
        db_obj.create_table(self.table_name, self.data["schema"])
        table_obj = db_obj.get_table(self.table_name)
        # create index
```

[↑ Back to docs](infinity_client_py_docs.md)

### `grandparent_dir`

```
parent_dir = os.path.dirname(current_dir)
grandparent_dir = os.path.dirname(parent_dir)
if grandparent_dir not in sys.path:
```

[↑ Back to docs](infinity_client_py_docs.md)


## H

### `HNSW`

```
                indexs.append(index.IndexInfo(key, index.IndexType.FullText))
            elif value["type"] == "HNSW":
                params = {}
```

[↑ Back to docs](infinity_client_py_docs.md)

### `Hnsw`

```
                    params[param] = str(v)
                indexs.append(index.IndexInfo(key, index.IndexType.Hnsw, params))
            elif value["t...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `h5py`

```
import os
import h5py
from typing import Any
```

[↑ Back to docs](infinity_client_py_docs.md)

### `hdf5`

```
                    table_obj.insert(actions)
        elif ext == ".hdf5":
            with h5py.File(dataset_path, "r") as f:
```

[↑ Back to docs](infinity_client_py_docs.md)

### `header`

```
            else:
                custom_headers = []
                headers = self.data["schema"]
```

[↑ Back to docs](infinity_client_py_docs.md)

### `headers`

```
            else:
                custom_headers = []
                headers = self.data["schema"]
```

[↑ Back to docs](infinity_client_py_docs.md)

### `host`

```
            self.data = json.load(f)
        host, port = self.data["host"].split(":")
        self.client = infinity.connect(NetworkAddress(host, int...
```

[↑ Back to docs](infinity_client_py_docs.md)


## I

### `Ignore`

```
        db_obj = self.client.get_database("default_db")
        db_obj.drop_table(self.table_name, infinity.common.ConflictType.Ignore)
        db_obj...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `IndexInfo`

```
            if value["type"] == "text":
                indexs.append(index.IndexInfo(key, index.IndexType.FullText))
            elif value["type"] =...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `IndexType`

```
            if value["type"] == "text":
                indexs.append(index.IndexInfo(key, index.IndexType.FullText))
            elif value["type"] =...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `InfinityClient`

```

class InfinityClient(BaseClient):
    def __init__(self, conf_path: str) -> None:
```

[↑ Back to docs](infinity_client_py_docs.md)

### `InfinityHttpClient`

```

        #inf_http_client = InfinityHttpClient("default_db", self.table_name)
        inf_http_client = infinity_http()
```

[↑ Back to docs](infinity_client_py_docs.md)

### `InfinityThriftQueryBuilder`

```
from infinity.common import SparseVector
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
from .base_client import BaseClie...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `idx`

```
        indexs = self._parse_index_schema(self.data["index"])
        for i, idx in enumerate(indexs):
            table_obj.create_index(f"index{i}",...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `import`

```
import sys
import os
```

[↑ Back to docs](infinity_client_py_docs.md)

### `import_data`

```
            if self.data["use_import"]:
                table_obj.import_data(dataset_path, import_options={"delimiter": "\t"})
            else:
```

[↑ Back to docs](infinity_client_py_docs.md)

### `import_options`

```
            if self.data["use_import"]:
                table_obj.import_data(dataset_path, import_options={"delimiter": "\t"})
            else:
```

[↑ Back to docs](infinity_client_py_docs.md)

### `index`

```
import infinity
import infinity.index as index
from infinity import NetworkAddress
```

[↑ Back to docs](infinity_client_py_docs.md)

### `index_schema`

```

    def _parse_index_schema(self, index_schema):
        indexs = []
```

[↑ Back to docs](infinity_client_py_docs.md)

### `indexes`

```
        """
        Upload data and build indexes (parameters are parsed by __init__).
        """
```

[↑ Back to docs](infinity_client_py_docs.md)

### `indexs`

```
    def _parse_index_schema(self, index_schema):
        indexs = []
        for key, value in index_schema.items():
```

[↑ Back to docs](infinity_client_py_docs.md)

### `indices`

```
        elif self.data_mode == "sparse_vector":
            indices, values = self.queries[query_id]
            query_builder = InfinityThriftQueryBu...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `inf_http_client`

```

        #inf_http_client = InfinityHttpClient("default_db", self.table_name)
        inf_http_client = infinity_http()
```

[↑ Back to docs](infinity_client_py_docs.md)

### `infinity`

```

from infinity_http import infinity_http
import json
```

[↑ Back to docs](infinity_client_py_docs.md)

### `infinity_http`

```

from infinity_http import infinity_http
import json
```

[↑ Back to docs](infinity_client_py_docs.md)

### `info`

```
                        if i % 100000 == 0:
                            logging.info(f"row {i}")
                        if len(row) != len(headers):
```

[↑ Back to docs](infinity_client_py_docs.md)

### `insert`

```
if grandparent_dir not in sys.path:
    sys.path.insert(0, grandparent_dir)
print(sys.path)
```

[↑ Back to docs](infinity_client_py_docs.md)

### `insert_batch_size`

```
            self.download_data(self.data["data_link"], dataset_path)
        if "insert_batch_size" in self.data:
            batch_size = self.data["...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `int`

```
    sys.path.insert(0, grandparent_dir)
print(sys.path)

```

[↑ Back to docs](infinity_client_py_docs.md)

### `items`

```
        indexs = []
        for key, value in index_schema.items():
            if value["type"] == "text":
```

[↑ Back to docs](infinity_client_py_docs.md)


## J

### `join`

```

        dataset_path = os.path.join(self.path_prefix, self.data["data_path"])
        if not os.path.exists(dataset_path):
```

[↑ Back to docs](infinity_client_py_docs.md)

### `json`

```
from infinity_http import infinity_http
import json
import os
```

[↑ Back to docs](infinity_client_py_docs.md)


## K

### `key`

```
        indexs = []
        for key, value in index_schema.items():
            if value["type"] == "text":
```

[↑ Back to docs](infinity_client_py_docs.md)

### `keys`

```
            batch_size = self.data["insert_batch_size"]
        features = list(self.data["schema"].keys())
        _, ext = os.path.splitext(dataset_...
```

[↑ Back to docs](infinity_client_py_docs.md)


## L

### `len`

```
                            logging.info(f"row {i}")
                        if len(row) != len(headers):
                            logging.info(
```

[↑ Back to docs](infinity_client_py_docs.md)

### `line`

```
                actions = []
                for i, line in enumerate(f):
                    if i % batch_size == 0 and i != 0:
```

[↑ Back to docs](infinity_client_py_docs.md)

### `list`

```
        self.path_prefix = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
        self.table_objs = list()

```

[↑ Back to docs](infinity_client_py_docs.md)

### `load`

```
        with open(conf_path, "r") as f:
            self.data = json.load(f)
        host, port = self.data["host"].split(":")
```

[↑ Back to docs](infinity_client_py_docs.md)

### `loads`

```
                        actions = []
                    record = json.loads(line)
                    action = {}
```

[↑ Back to docs](infinity_client_py_docs.md)

### `logging`

```
from typing import Any
import logging

```

[↑ Back to docs](infinity_client_py_docs.md)


## M

### `match_dense`

```
                table_obj.output(["_row_id"])
                .match_dense(
                    self.data["vector_name"],
```

[↑ Back to docs](infinity_client_py_docs.md)

### `match_sparse`

```
            query_builder.output(["_row_id"])
            query_builder.match_sparse(
                list(self.data["schema"].keys())[0],#vector colu...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `match_text`

```
                table_obj.output(["_row_id", "_score"])
                .match_text(
                    "",
```

[↑ Back to docs](infinity_client_py_docs.md)

### `metric_type`

```
                    "float",
                    self.data["metric_type"],
                    self.data["topK"],
```

[↑ Back to docs](infinity_client_py_docs.md)

### `mode`

```
        self.table_name = self.data["name"]
        self.data_mode = self.data["mode"]
        self.path_prefix = os.path.dirname(os.path.dirname(os.p...
```

[↑ Back to docs](infinity_client_py_docs.md)


## N

### `NetworkAddress`

```
import infinity.index as index
from infinity import NetworkAddress
from infinity.common import SparseVector
```

[↑ Back to docs](infinity_client_py_docs.md)

### `None`

```
class InfinityClient(BaseClient):
    def __init__(self, conf_path: str) -> None:
        """
```

[↑ Back to docs](infinity_client_py_docs.md)

### `name`

```
import os
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](infinity_client_py_docs.md)

### `needed`

```
        """
        The conf_path configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions....
```

[↑ Back to docs](infinity_client_py_docs.md)

### `not`

```
grandparent_dir = os.path.dirname(parent_dir)
if grandparent_dir not in sys.path:
    sys.path.insert(0, grandparent_dir)
```

[↑ Back to docs](infinity_client_py_docs.md)

### `num_threads`

```

    def setup_clients(self, num_threads=1):
        host, port = self.data["host"].split(":")
```

[↑ Back to docs](infinity_client_py_docs.md)


## O

### `open`

```
        BaseClient.__init__(self, conf_path)
        with open(conf_path, "r") as f:
            self.data = json.load(f)
```

[↑ Back to docs](infinity_client_py_docs.md)

### `other`

```
        """
        The conf_path configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions....
```

[↑ Back to docs](infinity_client_py_docs.md)

### `output`

```
            res, res_type, extra_result = (
                table_obj.output(["_row_id"])
                .match_dense(
```

[↑ Back to docs](infinity_client_py_docs.md)


## P

### `param`

```
        """
        The conf_path configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions....
```

[↑ Back to docs](infinity_client_py_docs.md)

### `parameters`

```
        """
        The conf_path configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions....
```

[↑ Back to docs](infinity_client_py_docs.md)

### `params`

```
            elif value["type"] == "HNSW":
                params = {}
                for param, v in value["params"].items():
```

[↑ Back to docs](infinity_client_py_docs.md)

### `parent_dir`

```
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
grandparent_dir = os.path.dirname(parent_dir)
```

[↑ Back to docs](infinity_client_py_docs.md)

### `parsed`

```
        """
        The conf_path configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions....
```

[↑ Back to docs](infinity_client_py_docs.md)

### `path`

```
import os
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](infinity_client_py_docs.md)

### `path_prefix`

```
        self.data_mode = self.data["mode"]
        self.path_prefix = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
        self.table_o...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `port`

```
import sys
import os
```

[↑ Back to docs](infinity_client_py_docs.md)

### `print`

```
    sys.path.insert(0, grandparent_dir)
print(sys.path)

```

[↑ Back to docs](infinity_client_py_docs.md)


## Q

### `queries`

```
        result = None
        query = self.queries[query_id]
        table_obj = self.table_objs[client_id]
```

[↑ Back to docs](infinity_client_py_docs.md)

### `query`

```
from infinity.common import SparseVector
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
from .base_client import BaseClie...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `query_builder`

```
from infinity.common import SparseVector
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
from .base_client import BaseClie...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `query_id`

```

    def do_single_query(self, query_id, client_id) -> list[Any]:
        result = None
```

[↑ Back to docs](infinity_client_py_docs.md)


## R

### `ROW_ID`

```
            )
            result = res["ROW_ID"]
        elif self.data_mode == "fulltext":
```

[↑ Back to docs](infinity_client_py_docs.md)

### `raise`

```
        else:
            raise TypeError("Unsupport file type!")

```

[↑ Back to docs](infinity_client_py_docs.md)

### `range`

```
        self.clients = list()
        for i in range(num_threads):
            client = infinity.connect(NetworkAddress(host, int(port)))
```

[↑ Back to docs](infinity_client_py_docs.md)

### `record`

```
                        actions = []
                    record = json.loads(line)
                    action = {}
```

[↑ Back to docs](infinity_client_py_docs.md)

### `remote_thrift`

```
from infinity.common import SparseVector
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
from .base_client import BaseClie...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `replace`

```
                with open(
                    dataset_path, "r", encoding="utf-8", errors="replace"
                ) as data_file:
```

[↑ Back to docs](infinity_client_py_docs.md)

### `res`

```
import infinity.index as index
from infinity import NetworkAddress
from infinity.common import SparseVector
```

[↑ Back to docs](infinity_client_py_docs.md)

### `res_type`

```
        if self.data_mode == "vector":
            res, res_type, extra_result = (
                table_obj.output(["_row_id"])
```

[↑ Back to docs](infinity_client_py_docs.md)

### `result`

```
    def do_single_query(self, query_id, client_id) -> list[Any]:
        result = None
        query = self.queries[query_id]
```

[↑ Back to docs](infinity_client_py_docs.md)

### `return`

```
                indexs.append(index.IndexInfo(key, index.IndexType.BMP, params))
        return indexs

```

[↑ Back to docs](infinity_client_py_docs.md)

### `row`

```
                    for i, line in enumerate(data_file):
                        row = line.strip().split("\t")
                        if i % 100000 ...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `row_dict`

```
                            continue
                        row_dict = {
                            header: value for header, value in zip(headers, ...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `row_len`

```
                            logging.info(
                                f"row = {i}, row_len = {len(row)}, not equal headers len, skip"
            ...
```

[↑ Back to docs](infinity_client_py_docs.md)


## S

### `SCORE`

```
            )
            result = list(zip(res["ROW_ID"], res["SCORE"]))
        elif self.data_mode == "sparse_vector":
```

[↑ Back to docs](infinity_client_py_docs.md)

### `SparseVector`

```
from infinity import NetworkAddress
from infinity.common import SparseVector
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuild...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `schema`

```

    def _parse_index_schema(self, index_schema):
        indexs = []
```

[↑ Back to docs](infinity_client_py_docs.md)

### `self`

```
class InfinityClient(BaseClient):
    def __init__(self, conf_path: str) -> None:
        """
```

[↑ Back to docs](infinity_client_py_docs.md)

### `setup_clients`

```

    def setup_clients(self, num_threads=1):
        host, port = self.data["host"].split(":")
```

[↑ Back to docs](infinity_client_py_docs.md)

### `skip`

```
                            logging.info(
                                f"row = {i}, row_len = {len(row)}, not equal headers len, skip"
            ...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `sparse_vector`

```
            result = list(zip(res["ROW_ID"], res["SCORE"]))
        elif self.data_mode == "sparse_vector":
            indices, values = self.queries...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `split`

```
            self.data = json.load(f)
        host, port = self.data["host"].split(":")
        self.client = infinity.connect(NetworkAddress(host, int...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `splitext`

```
        features = list(self.data["schema"].keys())
        _, ext = os.path.splitext(dataset_path)
        if ext == ".json":
```

[↑ Back to docs](infinity_client_py_docs.md)

### `stored`

```
        """
        The conf_path configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions....
```

[↑ Back to docs](infinity_client_py_docs.md)

### `str`

```
class InfinityClient(BaseClient):
    def __init__(self, conf_path: str) -> None:
        """
```

[↑ Back to docs](infinity_client_py_docs.md)

### `strip`

```
                    for i, line in enumerate(data_file):
                        row = line.strip().split("\t")
                        if i % 100000 ...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `sys`

```
import sys
import os
```

[↑ Back to docs](infinity_client_py_docs.md)


## T

### `The`

```
        """
        The conf_path configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions....
```

[↑ Back to docs](infinity_client_py_docs.md)

### `TypeError`

```
        else:
            raise TypeError("Unsupport file type!")

```

[↑ Back to docs](infinity_client_py_docs.md)

### `table_name`

```
        self.client = infinity.connect(NetworkAddress(host, int(port)))
        self.table_name = self.data["name"]
        self.data_mode = self.data...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `table_obj`

```
        self.path_prefix = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
        self.table_objs = list()

```

[↑ Back to docs](infinity_client_py_docs.md)

### `table_objs`

```
        self.path_prefix = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
        self.table_objs = list()

```

[↑ Back to docs](infinity_client_py_docs.md)

### `text`

```
        for key, value in index_schema.items():
            if value["type"] == "text":
                indexs.append(index.IndexInfo(key, index.Index...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `the`

```
        """
        The conf_path configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions....
```

[↑ Back to docs](infinity_client_py_docs.md)

### `then`

```
        """
        The conf_path configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions....
```

[↑ Back to docs](infinity_client_py_docs.md)

### `to_result`

```
                )
                .to_result()
            )
```

[↑ Back to docs](infinity_client_py_docs.md)

### `tolist`

```
                        actions = []
                    record = {self.data["vector_name"]: line.tolist()}
                    actions.append(record)
```

[↑ Back to docs](infinity_client_py_docs.md)

### `train`

```
                # line is vector
                for i, line in enumerate(f["train"]):
                    if i % batch_size == 0 and i != 0:
```

[↑ Back to docs](infinity_client_py_docs.md)

### `type`

```
        for key, value in index_schema.items():
            if value["type"] == "text":
                indexs.append(index.IndexInfo(key, index.Index...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `typing`

```
import h5py
from typing import Any
import logging
```

[↑ Back to docs](infinity_client_py_docs.md)


## U

### `Unsupport`

```
        else:
            raise TypeError("Unsupport file type!")

```

[↑ Back to docs](infinity_client_py_docs.md)

### `Upload`

```
        """
        Upload data and build indexes (parameters are parsed by __init__).
        """
```

[↑ Back to docs](infinity_client_py_docs.md)

### `upload`

```

    def upload(self):
        """
```

[↑ Back to docs](infinity_client_py_docs.md)

### `use`

```
        """
        The conf_path configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions....
```

[↑ Back to docs](infinity_client_py_docs.md)

### `use_import`

```
        elif ext == ".csv":
            if self.data["use_import"]:
                table_obj.import_data(dataset_path, import_options={"delimiter": "...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `utf`

```
                with open(
                    dataset_path, "r", encoding="utf-8", errors="replace"
                ) as data_file:
```

[↑ Back to docs](infinity_client_py_docs.md)


## V

### `value`

```
        indexs = []
        for key, value in index_schema.items():
            if value["type"] == "text":
```

[↑ Back to docs](infinity_client_py_docs.md)

### `values`

```
        elif self.data_mode == "sparse_vector":
            indices, values = self.queries[query_id]
            query_builder = InfinityThriftQueryBu...
```

[↑ Back to docs](infinity_client_py_docs.md)

### `vector`

```
                actions = []
                # line is vector
                for i, line in enumerate(f["train"]):
```

[↑ Back to docs](infinity_client_py_docs.md)

### `vector_name`

```
                        actions = []
                    record = {self.data["vector_name"]: line.tolist()}
                    actions.append(record)
```

[↑ Back to docs](infinity_client_py_docs.md)


## W

### `which`

```
        """
        The conf_path configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions....
```

[↑ Back to docs](infinity_client_py_docs.md)

### `with`

```
        BaseClient.__init__(self, conf_path)
        with open(conf_path, "r") as f:
            self.data = json.load(f)
```

[↑ Back to docs](infinity_client_py_docs.md)


## Z

### `zip`

```
                        row_dict = {
                            header: value for header, value in zip(headers, row)
                        }
```

[↑ Back to docs](infinity_client_py_docs.md)


## _

### `__init__`

```
class InfinityClient(BaseClient):
    def __init__(self, conf_path: str) -> None:
        """
```

[↑ Back to docs](infinity_client_py_docs.md)

### `_parse_index_schema`

```

    def _parse_index_schema(self, index_schema):
        indexs = []
```

[↑ Back to docs](infinity_client_py_docs.md)

### `_row_id`

```
            res, res_type, extra_result = (
                table_obj.output(["_row_id"])
                .match_dense(
```

[↑ Back to docs](infinity_client_py_docs.md)

### `_score`

```
            res, res_type, extra_result = (
                table_obj.output(["_row_id", "_score"])
                .match_text(
```

[↑ Back to docs](infinity_client_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
