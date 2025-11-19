# Keywords Index: quickwit_client.py

**Source:** `python/benchmark/clients/quickwit_client.py`
**Total Keywords:** 201

---


## A

### `Any`

```
from typing import Any
import json
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `abspath`

```
        self.table_name = self.data["name"]
        self.path_prefix = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
        logging.get...
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `actions`

```

    def upload_batch(self, actions: List):
        self.client.upload_batch(self.table_name, actions)
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `add`

```
            result = [
                # todo add _id
                (0, hit["sort"][0])
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `all`

```
        """
        The mode configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions.
    ...
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `and`

```
        """
        Upload data and build indexes (parameters are parsed by __init__).
        """
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `api`

```
        response = requests.post(
            f"{self.base_url}/api/v1/indexes",
            headers={"Content-Type": "application/yaml"},
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `append`

```
                    record = {self.data["vector_name"]: line}
                    actions.append(
                        {
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `application`

```
            f"{self.base_url}/api/v1/indexes",
            headers={"Content-Type": "application/yaml"},
            data=index_config,
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `are`

```
        """
        The mode configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions.
    ...
```

[↑ Back to docs](quickwit_client_py_docs.md)


## B

### `BaseClient`

```

from .base_client import BaseClient

```

[↑ Back to docs](quickwit_client_py_docs.md)

### `base_client`

```

from .base_client import BaseClient

```

[↑ Back to docs](quickwit_client_py_docs.md)

### `base_url`

```
class WrapQuickwitClient:
    def __init__(self, base_url):
        self.base_url = base_url
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `batch`

```

    def upload_batch(self, index, data):
        bulk_url = f"{self.base_url}/api/v1/{index}/ingest?commit=force"
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `batch_size`

```

        batch_size = self.data["insert_batch_size"]
        dataset_path = os.path.join(self.path_prefix, self.data["data_path"])
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `body`

```
                "query": {
                    "bool": {"must": [{"match": {"body": term}} for term in terms]}
                }
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `bool`

```

    def get_fulltext_query_content(self, query: str, is_and: bool = False) -> Any:
        ret = None
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `build`

```
        """
        Upload data and build indexes (parameters are parsed by __init__).
        """
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `bulk_request`

```
            with open(dataset_path, "r") as f:
                bulk_request = ""
                for i, line in enumerate(f):
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `bulk_url`

```
    def upload_batch(self, index, data):
        bulk_url = f"{self.base_url}/api/v1/{index}/ingest?commit=force"
        response = requests.post(bul...
```

[↑ Back to docs](quickwit_client_py_docs.md)


## C

### `Content`

```
            f"{self.base_url}/api/v1/indexes",
            headers={"Content-Type": "application/yaml"},
            data=index_config,
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `cannot`

```
        _, ext = os.path.splitext(dataset_path)
        # quickwit import data every batch cannot exceed 10MB
        MAX_DATA_SIZE = 10 * 1024 * 1024
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `class`

```

class WrapQuickwitClient:
    def __init__(self, base_url):
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `client`

```

from .base_client import BaseClient

```

[↑ Back to docs](quickwit_client_py_docs.md)

### `client_id`

```

    def do_single_query(self, query_id, client_id) -> list[Any]:
        query = self.queries[query_id]
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `clients`

```

    def setup_clients(self, num_threads=1):
        self.clients = list()
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `commit`

```
    def upload_batch(self, index, data):
        bulk_url = f"{self.base_url}/api/v1/{index}/ingest?commit=force"
        response = requests.post(bul...
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `conf_path`

```
class QuickwitClient(BaseClient):
    def __init__(self, conf_path: str) -> None:
        """
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `configuration`

```
        """
        The mode configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions.
    ...
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `connection_url`

```
            self.data = json.load(f)
        self.client = WrapQuickwitClient(base_url=self.data["connection_url"])
        self.table_name = self.dat...
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `continue`

```
                        )
                        continue
                    row_dict = {
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `create_index`

```

    def create_index(self, index_config):
        response = requests.post(
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `csv`

```
                    self.upload_batch(actions)
        elif ext == ".csv":
            custom_headers = []
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `custom_headers`

```
        elif ext == ".csv":
            custom_headers = []
            headers = self.data["index"]["doc_mapping"]["field_mappings"]
```

[↑ Back to docs](quickwit_client_py_docs.md)


## D

### `data`

```
            headers={"Content-Type": "application/yaml"},
            data=index_config,
        )
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `data_file`

```
                dataset_path, "r", encoding="utf-8", errors="replace"
            ) as data_file:
                bulk_request = ""
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `data_link`

```
        if not os.path.exists(dataset_path):
            self.download_data(self.data["data_link"], dataset_path)
        _, ext = os.path.splitext(da...
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `data_path`

```
        batch_size = self.data["insert_batch_size"]
        dataset_path = os.path.join(self.path_prefix, self.data["data_path"])
        if not os.pa...
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `dataset_path`

```
        batch_size = self.data["insert_batch_size"]
        dataset_path = os.path.join(self.path_prefix, self.data["data_path"])
        if not os.pa...
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `def`

```
class WrapQuickwitClient:
    def __init__(self, base_url):
        self.base_url = base_url
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `delete`

```

    def delete_index(self, index):
        response = requests.delete(f"{self.base_url}/api/v1/indexes/{index}")
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `delete_index`

```

    def delete_index(self, index):
        response = requests.delete(f"{self.base_url}/api/v1/indexes/{index}")
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `dirname`

```
        self.table_name = self.data["name"]
        self.path_prefix = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
        logging.get...
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `do_single_query`

```

    def do_single_query(self, query_id, client_id) -> list[Any]:
        query = self.queries[query_id]
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `doc_mapping`

```
            custom_headers = []
            headers = self.data["index"]["doc_mapping"]["field_mappings"]
            for key in headers:
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `document`

```
                    }
                    document = json.dumps(row_dict)
                    record_str = f"{document}\n"
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `download_data`

```
        if not os.path.exists(dataset_path):
            self.download_data(self.data["data_link"], dataset_path)
        _, ext = os.path.splitext(da...
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `dumps`

```
            headers={"Content-Type": "application/json"},
            data=json.dumps(query),
        )
```

[↑ Back to docs](quickwit_client_py_docs.md)


## E

### `elif`

```
            return True
        elif response.status_code == 404:
            return False
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `else`

```
            return response.json()
        else:
            response.raise_for_status()
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `encoding`

```
            with open(
                dataset_path, "r", encoding="utf-8", errors="replace"
            ) as data_file:
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `enumerate`

```
                bulk_request = ""
                for i, line in enumerate(f):
                    record = json.dumps(json.loads(line))
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `equal`

```
                        logging.info(
                            f"row = {i}, row_len = {len(row)}, not equal headers len, skip"
                    ...
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `error`

```
        elif response.status_code == 404:
            return {"error": "Index not found"}
        else:
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `errors`

```
            with open(
                dataset_path, "r", encoding="utf-8", errors="replace"
            ) as data_file:
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `every`

```
        _, ext = os.path.splitext(dataset_path)
        # quickwit import data every batch cannot exceed 10MB
        MAX_DATA_SIZE = 10 * 1024 * 1024
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `exceed`

```
        _, ext = os.path.splitext(dataset_path)
        # quickwit import data every batch cannot exceed 10MB
        MAX_DATA_SIZE = 10 * 1024 * 1024
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `exists`

```

    def index_exists(self, index):
        response = requests.get(f"{self.base_url}/api/v1/indexes/{index}")
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `ext`

```
        """
        The mode configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions.
    ...
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `extract`

```
        """
        The mode configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions.
    ...
```

[↑ Back to docs](quickwit_client_py_docs.md)


## F

### `False`

```
        elif response.status_code == 404:
            return False
        else:
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `File`

```
        elif ext == ".hdf5" and self.data["mode"] == "vector":
            with h5py.File(dataset_path, "r") as f:
                actions = []
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `field_mappings`

```
            custom_headers = []
            headers = self.data["index"]["doc_mapping"]["field_mappings"]
            for key in headers:
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `fields`

```
                    "query": {
                        "query_string": {"query": query, "fields": ["body"]}
                    },
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `file`

```
        """
        The mode configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions.
    ...
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `for`

```
        else:
            response.raise_for_status()

```

[↑ Back to docs](quickwit_client_py_docs.md)

### `force`

```
    def upload_batch(self, index, data):
        bulk_url = f"{self.base_url}/api/v1/{index}/ingest?commit=force"
        response = requests.post(bul...
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `format`

```
        else:
            raise TypeError("Unsupported data mode {}".format(self.data["mode"]))

```

[↑ Back to docs](quickwit_client_py_docs.md)

### `found`

```
        elif response.status_code == 404:
            return {"error": "Index not found"}
        else:
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `from`

```
from typing import Any
import json
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `fulltext`

```

    def get_fulltext_query_content(self, query: str, is_and: bool = False) -> Any:
        ret = None
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `functions`

```
        """
        The mode configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions.
    ...
```

[↑ Back to docs](quickwit_client_py_docs.md)


## G

### `get`

```
    def index_exists(self, index):
        response = requests.get(f"{self.base_url}/api/v1/indexes/{index}")
        if response.status_code == 200:
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `get_fulltext_query_content`

```

    def get_fulltext_query_content(self, query: str, is_and: bool = False) -> Any:
        ret = None
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `getsizeof`

```
                    if (
                        sys.getsizeof(bulk_request) + sys.getsizeof(record_str)
                        >= MAX_DATA_SIZE
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `group`

```
                    is_slop_phrase = True
                    slop = int(match.group(1))
            if is_phrase:
```

[↑ Back to docs](quickwit_client_py_docs.md)


## H

### `h5py`

```
import os
import h5py
import uuid
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `hdf5`

```
                    self.upload_batch(bulk_request)
        elif ext == ".hdf5" and self.data["mode"] == "vector":
            with h5py.File(dataset_...
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `header`

```
            f"{self.base_url}/api/v1/indexes",
            headers={"Content-Type": "application/yaml"},
            data=index_config,
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `headers`

```
            f"{self.base_url}/api/v1/indexes",
            headers={"Content-Type": "application/yaml"},
            data=index_config,
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `hex`

```
                            "_index": self.table_name,
                            "_id": uuid.UUID(int=i).hex,
                            "_source":...
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `hit`

```
                # todo add _id
                (0, hit["sort"][0])
                for hit in result["hits"]["hits"]
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `hits`

```
                (0, hit["sort"][0])
                for hit in result["hits"]["hits"]
            ]
```

[↑ Back to docs](quickwit_client_py_docs.md)


## I

### `Index`

```
        elif response.status_code == 404:
            return {"error": "Index not found"}
        else:
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `import`

```
from typing import Any
import json
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `index`

```

    def create_index(self, index_config):
        response = requests.post(
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `index_config`

```

    def create_index(self, index_config):
        response = requests.post(
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `index_config_path`

```

        index_config_path = os.path.join(
            self.path_prefix, self.data["index_config_path"]
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `index_exists`

```

    def index_exists(self, index):
        response = requests.get(f"{self.base_url}/api/v1/indexes/{index}")
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `indexes`

```
        response = requests.post(
            f"{self.base_url}/api/v1/indexes",
            headers={"Content-Type": "application/yaml"},
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `info`

```
                    if i % 1000000 == 0 and i != 0:
                        logging.info(f"row {i}")
                if len(bulk_request) != 0:
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `ingest`

```
    def upload_batch(self, index, data):
        bulk_url = f"{self.base_url}/api/v1/{index}/ingest?commit=force"
        response = requests.post(bul...
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `insert_batch_size`

```

        batch_size = self.data["insert_batch_size"]
        dataset_path = os.path.join(self.path_prefix, self.data["data_path"])
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `int`

```
                            "_index": self.table_name,
                            "_id": uuid.UUID(int=i).hex,
                            "_source":...
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `is_and`

```

    def get_fulltext_query_content(self, query: str, is_and: bool = False) -> Any:
        ret = None
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `is_phrase`

```
        else:
            is_phrase = False
            is_slop_phrase = False
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `is_slop_phrase`

```
            is_phrase = False
            is_slop_phrase = False
            slop = 0
```

[↑ Back to docs](quickwit_client_py_docs.md)


## J

### `join`

```

        index_config_path = os.path.join(
            self.path_prefix, self.data["index_config_path"]
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `json`

```
from typing import Any
import json
from typing import List
```

[↑ Back to docs](quickwit_client_py_docs.md)


## K

### `key`

```
            headers = self.data["index"]["doc_mapping"]["field_mappings"]
            for key in headers:
                custom_headers.append(key["n...
```

[↑ Back to docs](quickwit_client_py_docs.md)


## L

### `List`

```
import json
from typing import List
import os
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `len`

```
                        logging.info(f"row {i}")
                if len(bulk_request) != 0:
                    self.upload_batch(bulk_request)
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `line`

```
                bulk_request = ""
                for i, line in enumerate(f):
                    record = json.dumps(json.loads(line))
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `list`

```
    def setup_clients(self, num_threads=1):
        self.clients = list()
        for i in range(num_threads):
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `load`

```

    def upload_batch(self, index, data):
        bulk_url = f"{self.base_url}/api/v1/{index}/ingest?commit=force"
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `loads`

```
                for i, line in enumerate(f):
                    record = json.dumps(json.loads(line))
                    record_str = f"{record}\n"
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `logging`

```
import uuid
import logging
import requests
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `lstrip`

```
            slop = 0
            query = query.lstrip()
            if query.startswith('"'):
```

[↑ Back to docs](quickwit_client_py_docs.md)


## M

### `MAX_DATA_SIZE`

```
        # quickwit import data every batch cannot exceed 10MB
        MAX_DATA_SIZE = 10 * 1024 * 1024
        if ext == ".json":
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `match`

```
                "query": {
                    "bool": {"must": [{"match": {"body": term}} for term in terms]}
                }
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `match_phrase`

```
                        "query": {
                            "match_phrase": {"body": {"query": query, "slop": slop}}
                        },
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `mode`

```
        """
        The mode configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions.
    ...
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `must`

```
                "query": {
                    "bool": {"must": [{"match": {"body": term}} for term in terms]}
                }
```

[↑ Back to docs](quickwit_client_py_docs.md)


## N

### `None`

```
class QuickwitClient(BaseClient):
    def __init__(self, conf_path: str) -> None:
        """
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `name`

```
        self.client = WrapQuickwitClient(base_url=self.data["connection_url"])
        self.table_name = self.data["name"]
        self.path_prefix = ...
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `needed`

```
        """
        The mode configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions.
    ...
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `not`

```
        elif response.status_code == 404:
            return {"error": "Index not found"}
        else:
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `num_threads`

```

    def setup_clients(self, num_threads=1):
        self.clients = list()
```

[↑ Back to docs](quickwit_client_py_docs.md)


## O

### `open`

```
        BaseClient.__init__(self, conf_path)
        with open(conf_path, "r") as f:
            self.data = json.load(f)
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `other`

```
        """
        The mode configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions.
    ...
```

[↑ Back to docs](quickwit_client_py_docs.md)


## P

### `parameters`

```
        """
        The mode configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions.
    ...
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `parsed`

```
        """
        The mode configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions.
    ...
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `path`

```
class QuickwitClient(BaseClient):
    def __init__(self, conf_path: str) -> None:
        """
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `path_prefix`

```
        self.table_name = self.data["name"]
        self.path_prefix = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
        logging.get...
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `post`

```
    def create_index(self, index_config):
        response = requests.post(
            f"{self.base_url}/api/v1/indexes",
```

[↑ Back to docs](quickwit_client_py_docs.md)


## Q

### `QuickwitClient`

```

class WrapQuickwitClient:
    def __init__(self, base_url):
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `queries`

```
    def do_single_query(self, query_id, client_id) -> list[Any]:
        query = self.queries[query_id]
        client = self.clients[client_id]
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `query`

```

    def search(self, index, query):
        search_url = f"{self.base_url}/api/v1/_elastic/{index}/_search/"
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `query_id`

```

    def do_single_query(self, query_id, client_id) -> list[Any]:
        query = self.queries[query_id]
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `query_string`

```
                    "query": {
                        "query_string": {"query": query, "fields": ["body"]}
                    },
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `quickwit`

```
        self.path_prefix = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
        logging.getLogger("quickwit_transport").setLevel(loggin...
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `quickwit_transport`

```
        self.path_prefix = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
        logging.getLogger("quickwit_transport").setLevel(loggin...
```

[↑ Back to docs](quickwit_client_py_docs.md)


## R

### `raise`

```
        else:
            response.raise_for_status()

```

[↑ Back to docs](quickwit_client_py_docs.md)

### `raise_for_status`

```
        else:
            response.raise_for_status()

```

[↑ Back to docs](quickwit_client_py_docs.md)

### `range`

```
        self.clients = list()
        for i in range(num_threads):
            client = WrapQuickwitClient(self.data["connection_url"])
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `read`

```
        with open(index_config_path, "rb") as file:
            yaml_data = file.read()
            self.client.create_index(index_config=yaml_data)
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `record`

```
                for i, line in enumerate(f):
                    record = json.dumps(json.loads(line))
                    record_str = f"{record}\n"
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `record_str`

```
                    record = json.dumps(json.loads(line))
                    record_str = f"{record}\n"
                    if (
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `replace`

```
            with open(
                dataset_path, "r", encoding="utf-8", errors="replace"
            ) as data_file:
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `requests`

```
import logging
import requests
import sys
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `response`

```
    def create_index(self, index_config):
        response = requests.post(
            f"{self.base_url}/api/v1/indexes",
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `result`

```

            result = client.search(
                index=self.table_name,
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `ret`

```
        if response.status_code == 201:
            return response.json()
        else:
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `return`

```
        if response.status_code == 201:
            return response.json()
        else:
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `row`

```
                    if i % 1000000 == 0 and i != 0:
                        logging.info(f"row {i}")
                if len(bulk_request) != 0:
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `row_dict`

```
                        continue
                    row_dict = {
                        header["name"]: value for header, value in zip(headers, row)
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `row_len`

```
                        logging.info(
                            f"row = {i}, row_len = {len(row)}, not equal headers len, skip"
                    ...
```

[↑ Back to docs](quickwit_client_py_docs.md)


## S

### `search`

```

    def search(self, index, query):
        search_url = f"{self.base_url}/api/v1/_elastic/{index}/_search/"
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `search_url`

```
    def search(self, index, query):
        search_url = f"{self.base_url}/api/v1/_elastic/{index}/_search/"

```

[↑ Back to docs](quickwit_client_py_docs.md)

### `self`

```
class WrapQuickwitClient:
    def __init__(self, base_url):
        self.base_url = base_url
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `setup_clients`

```

    def setup_clients(self, num_threads=1):
        self.clients = list()
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `size`

```

        batch_size = self.data["insert_batch_size"]
        dataset_path = os.path.join(self.path_prefix, self.data["data_path"])
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `skip`

```
                        logging.info(
                            f"row = {i}, row_len = {len(row)}, not equal headers len, skip"
                    ...
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `slop`

```
            is_phrase = False
            is_slop_phrase = False
            slop = 0
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `sort`

```
                        },
                        "sort": ["_score"],
                        "size": self.data["topK"]
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `split`

```
            self.download_data(self.data["data_link"], dataset_path)
        _, ext = os.path.splitext(dataset_path)
        # quickwit import data ev...
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `splitext`

```
            self.download_data(self.data["data_link"], dataset_path)
        _, ext = os.path.splitext(dataset_path)
        # quickwit import data ev...
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `startswith`

```
            query = query.lstrip()
            if query.startswith('"'):
                is_phrase = True
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `status_code`

```
        )
        if response.status_code == 201:
            return response.json()
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `stored`

```
        """
        The mode configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions.
    ...
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `str`

```
class QuickwitClient(BaseClient):
    def __init__(self, conf_path: str) -> None:
        """
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `strip`

```
                for i, line in enumerate(data_file):
                    row = line.strip().split("\t")
                    if len(row) != len(headers...
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `sys`

```
import requests
import sys
import re
```

[↑ Back to docs](quickwit_client_py_docs.md)


## T

### `The`

```
        """
        The mode configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions.
    ...
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `True`

```
        if response.status_code == 200:
            return True
        elif response.status_code == 404:
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `Type`

```
            f"{self.base_url}/api/v1/indexes",
            headers={"Content-Type": "application/yaml"},
            data=index_config,
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `TypeError`

```
        else:
            raise TypeError("Unsupported file type")

```

[↑ Back to docs](quickwit_client_py_docs.md)

### `table_name`

```
        self.client = WrapQuickwitClient(base_url=self.data["connection_url"])
        self.table_name = self.data["name"]
        self.path_prefix = ...
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `term`

```
        if is_and:
            terms = query.split()
            ret = {
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `terms`

```
        if is_and:
            terms = query.split()
            ret = {
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `the`

```
        """
        The mode configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions.
    ...
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `then`

```
        """
        The mode configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions.
    ...
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `todo`

```
            result = [
                # todo add _id
                (0, hit["sort"][0])
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `train`

```
                actions = []
                for i, line in enumerate(f["train"]):
                    if i % batch_size == 0 and i != 0:
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `type`

```
        else:
            raise TypeError("Unsupported file type")

```

[↑ Back to docs](quickwit_client_py_docs.md)

### `typing`

```
from typing import Any
import json
```

[↑ Back to docs](quickwit_client_py_docs.md)


## U

### `UUID`

```
                            "_index": self.table_name,
                            "_id": uuid.UUID(int=i).hex,
                            "_source":...
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `Unsupported`

```
        else:
            raise TypeError("Unsupported file type")

```

[↑ Back to docs](quickwit_client_py_docs.md)

### `Upload`

```
        """
        Upload data and build indexes (parameters are parsed by __init__).
        """
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `upload`

```

    def upload_batch(self, index, data):
        bulk_url = f"{self.base_url}/api/v1/{index}/ingest?commit=force"
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `upload_batch`

```

    def upload_batch(self, index, data):
        bulk_url = f"{self.base_url}/api/v1/{index}/ingest?commit=force"
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `use`

```
        """
        The mode configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions.
    ...
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `utf`

```
            with open(
                dataset_path, "r", encoding="utf-8", errors="replace"
            ) as data_file:
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `uuid`

```
import h5py
import uuid
import logging
```

[↑ Back to docs](quickwit_client_py_docs.md)


## V

### `value`

```
                    row_dict = {
                        header["name"]: value for header, value in zip(headers, row)
                    }
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `vector`

```
                    self.upload_batch(bulk_request)
        elif ext == ".hdf5" and self.data["mode"] == "vector":
            with h5py.File(dataset_...
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `vector_name`

```
                        actions = []
                    record = {self.data["vector_name"]: line}
                    actions.append(
```

[↑ Back to docs](quickwit_client_py_docs.md)


## W

### `WARNING`

```
        self.path_prefix = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
        logging.getLogger("quickwit_transport").setLevel(loggin...
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `WrapQuickwitClient`

```

class WrapQuickwitClient:
    def __init__(self, base_url):
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `which`

```
        """
        The mode configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions.
    ...
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `with`

```
        BaseClient.__init__(self, conf_path)
        with open(conf_path, "r") as f:
            self.data = json.load(f)
```

[↑ Back to docs](quickwit_client_py_docs.md)


## Y

### `yaml`

```
            f"{self.base_url}/api/v1/indexes",
            headers={"Content-Type": "application/yaml"},
            data=index_config,
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `yaml_data`

```
        with open(index_config_path, "rb") as file:
            yaml_data = file.read()
            self.client.create_index(index_config=yaml_data)
```

[↑ Back to docs](quickwit_client_py_docs.md)


## Z

### `zip`

```
                    row_dict = {
                        header["name"]: value for header, value in zip(headers, row)
                    }
```

[↑ Back to docs](quickwit_client_py_docs.md)


## _

### `__init__`

```
class WrapQuickwitClient:
    def __init__(self, base_url):
        self.base_url = base_url
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `_elastic`

```
    def search(self, index, query):
        search_url = f"{self.base_url}/api/v1/_elastic/{index}/_search/"

```

[↑ Back to docs](quickwit_client_py_docs.md)

### `_id`

```
                            "_index": self.table_name,
                            "_id": uuid.UUID(int=i).hex,
                            "_source":...
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `_index`

```

    def create_index(self, index_config):
        response = requests.post(
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `_score`

```
                        },
                        "sort": ["_score"],
                        "size": self.data["topK"]
```

[↑ Back to docs](quickwit_client_py_docs.md)

### `_search`

```
    def search(self, index, query):
        search_url = f"{self.base_url}/api/v1/_elastic/{index}/_search/"

```

[↑ Back to docs](quickwit_client_py_docs.md)

### `_source`

```
                            "_id": uuid.UUID(int=i).hex,
                            "_source": record,
                        }
```

[↑ Back to docs](quickwit_client_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
