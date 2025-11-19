# Keywords Index: elasticsearch_client.py

**Source:** `python/benchmark/clients/elasticsearch_client.py`
**Total Keywords:** 177

---


## A

### `Any`

```
from typing import Any
from elasticsearch import Elasticsearch, helpers
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `abspath`

```
        self.table_name = self.data["name"]
        self.path_prefix = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
        logging.get...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `actions`

```

    def upload_batch(self, actions: List):
        helpers.bulk(self.client, actions)
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `all`

```
        """
        The mode configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions.
    ...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `and`

```
        """
        Upload data and build indexes (parameters are parsed by __init__).
        """
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `append`

```
                    record = json.loads(line)
                    actions.append(
                        {
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `are`

```
        """
        The mode configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions.
    ...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)


## B

### `BaseClient`

```

from .base_client import BaseClient

```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `base_client`

```

from .base_client import BaseClient

```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `batch_size`

```
        self.client.indices.create(index=self.table_name, body=self.data["index"])
        batch_size = self.data["insert_batch_size"]
        dataset...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `body`

```
            self.client.indices.delete(index=self.table_name)
        self.client.indices.create(index=self.table_name, body=self.data["index"])
     ...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `bool`

```
    # https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-match-query.html
    def get_fulltext_query_content(self, query: str, ...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `build`

```
        """
        Upload data and build indexes (parameters are parsed by __init__).
        """
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `bulk`

```
    def upload_batch(self, actions: List):
        helpers.bulk(self.client, actions)

```

[↑ Back to docs](elasticsearch_client_py_docs.md)


## C

### `class`

```

class ElasticsearchClient(BaseClient):
    def __init__(self, conf_path: str) -> None:
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `client`

```

from .base_client import BaseClient

```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `client_id`

```

    def do_single_query(self, query_id, client_id) -> list[Any]:
        query = self.queries[query_id]
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `clients`

```

    def setup_clients(self, num_threads=1):
        self.clients = list()
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `conf_path`

```
class ElasticsearchClient(BaseClient):
    def __init__(self, conf_path: str) -> None:
        """
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `configuration`

```
        """
        The mode configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions.
    ...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `connection_url`

```
            self.data = json.load(f)
        self.client = Elasticsearch(self.data["connection_url"])
        self.table_name = self.data["name"]
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `continue`

```
                        )
                        continue
                    row_dict = {header: value for header, value in zip(headers, row)}
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `create`

```
            self.client.indices.delete(index=self.table_name)
        self.client.indices.create(index=self.table_name, body=self.data["index"])
     ...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `csv`

```
                    self.upload_batch(actions)
        elif ext == ".csv":
            custom_headers = []
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `current`

```
            ) as data_file:
                current_batch = []
                for i, line in enumerate(data_file):
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `current_batch`

```
            ) as data_file:
                current_batch = []
                for i, line in enumerate(data_file):
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `custom_headers`

```
        elif ext == ".csv":
            custom_headers = []
            headers = self.data["index"]["mappings"]["properties"]
```

[↑ Back to docs](elasticsearch_client_py_docs.md)


## D

### `data`

```
        with open(conf_path, "r") as f:
            self.data = json.load(f)
        self.client = Elasticsearch(self.data["connection_url"])
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `data_file`

```
                dataset_path, "r", encoding="utf-8", errors="replace"
            ) as data_file:
                current_batch = []
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `data_link`

```
        if not os.path.exists(dataset_path):
            self.download_data(self.data["data_link"], dataset_path)
        _, ext = os.path.splitext(da...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `data_path`

```
        batch_size = self.data["insert_batch_size"]
        dataset_path = os.path.join(self.path_prefix, self.data["data_path"])
        if not os.pa...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `dataset_path`

```
        batch_size = self.data["insert_batch_size"]
        dataset_path = os.path.join(self.path_prefix, self.data["data_path"])
        if not os.pa...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `def`

```
class ElasticsearchClient(BaseClient):
    def __init__(self, conf_path: str) -> None:
        """
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `delete`

```
        if self.client.indices.exists(index=self.table_name):
            self.client.indices.delete(index=self.table_name)
        self.client.indice...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `dirname`

```
        self.table_name = self.data["name"]
        self.path_prefix = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
        logging.get...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `do_single_query`

```

    def do_single_query(self, query_id, client_id) -> list[Any]:
        query = self.queries[query_id]
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `download_data`

```
        if not os.path.exists(dataset_path):
            self.download_data(self.data["data_link"], dataset_path)
        _, ext = os.path.splitext(da...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `dsl`

```

    # https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-match-query.html
    def get_fulltext_query_content(self, query: str,...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)


## E

### `Elasticsearch`

```
from typing import Any
from elasticsearch import Elasticsearch, helpers
import json
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `ElasticsearchClient`

```

class ElasticsearchClient(BaseClient):
    def __init__(self, conf_path: str) -> None:
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `elastic`

```
from typing import Any
from elasticsearch import Elasticsearch, helpers
import json
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `elastic_transport`

```
        self.path_prefix = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
        logging.getLogger("elastic_transport").setLevel(logging...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `elasticsearch`

```
from typing import Any
from elasticsearch import Elasticsearch, helpers
import json
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `elif`

```
                    self.upload_batch(actions)
        elif ext == ".hdf5" and self.data["mode"] == "vector":
            with h5py.File(dataset_path,...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `else`

```
                    self.upload_batch(current_batch)
        else:
            raise TypeError("Unsupported file type")
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `encoding`

```
            with open(
                dataset_path, "r", encoding="utf-8", errors="replace"
            ) as data_file:
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `enumerate`

```
                actions = []
                for i, line in enumerate(f):
                    if i % batch_size == 0 and i != 0:
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `equal`

```
                        logging.info(
                            f"row = {i}, row_len = {len(row)}, not equal headers len, skip"
                    ...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `errors`

```
            with open(
                dataset_path, "r", encoding="utf-8", errors="replace"
            ) as data_file:
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `exists`

```
        """
        if self.client.indices.exists(index=self.table_name):
            self.client.indices.delete(index=self.table_name)
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `ext`

```
        """
        The mode configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions.
    ...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `extract`

```
        """
        The mode configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions.
    ...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)


## F

### `False`

```
    # https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-match-query.html
    def get_fulltext_query_content(self, query: str, ...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `File`

```
        elif ext == ".hdf5" and self.data["mode"] == "vector":
            with h5py.File(dataset_path, "r") as f:
                actions = []
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `field`

```
            knn = {
                "field": self.data["vector_name"],
                "query_vector": query,
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `file`

```
        """
        The mode configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions.
    ...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `for`

```
        """
        The mode configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions.
    ...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `forcemerge`

```

        self.client.indices.forcemerge(index=self.table_name, wait_for_completion=True)

```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `format`

```
        else:
            raise TypeError("Unsupported data mode {}".format(self.data["mode"]))

```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `from`

```
from typing import Any
from elasticsearch import Elasticsearch, helpers
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `fulltext`

```
    # https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-match-query.html
    def get_fulltext_query_content(self, query: str, ...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `functions`

```
        """
        The mode configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions.
    ...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)


## G

### `get_fulltext_query_content`

```
    # https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-match-query.html
    def get_fulltext_query_content(self, query: str, ...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `group`

```
                    is_slop_phrase = True
                    slop = int(match.group(1))
            if is_phrase:
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `guide`

```

    # https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-match-query.html
    def get_fulltext_query_content(self, query: str,...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)


## H

### `h5py`

```
import os
import h5py
import uuid
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `hdf5`

```
                    self.upload_batch(actions)
        elif ext == ".hdf5" and self.data["mode"] == "vector":
            with h5py.File(dataset_path,...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `header`

```
        elif ext == ".csv":
            custom_headers = []
            headers = self.data["index"]["mappings"]["properties"]
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `headers`

```
        elif ext == ".csv":
            custom_headers = []
            headers = self.data["index"]["mappings"]["properties"]
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `helpers`

```
from typing import Any
from elasticsearch import Elasticsearch, helpers
import json
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `hex`

```
                            "_index": self.table_name,
                            "_id": uuid.UUID(int=i).hex,
                            "_source":...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `hit`

```
            result = [
                (uuid.UUID(hex=hit["_id"]).int, hit["_score"])
                for hit in result["hits"]["hits"]
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `hits`

```
                (uuid.UUID(hex=hit["_id"]).int, hit["_score"])
                for hit in result["hits"]["hits"]
            ]
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `html`

```

    # https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-match-query.html
    def get_fulltext_query_content(self, query: str,...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `https`

```

    # https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-match-query.html
    def get_fulltext_query_content(self, query: str,...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)


## I

### `import`

```
from typing import Any
from elasticsearch import Elasticsearch, helpers
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `index`

```
        """
        Upload data and build indexes (parameters are parsed by __init__).
        """
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `indexes`

```
        """
        Upload data and build indexes (parameters are parsed by __init__).
        """
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `indices`

```
        """
        if self.client.indices.exists(index=self.table_name):
            self.client.indices.delete(index=self.table_name)
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `info`

```
                    if len(row) != len(headers):
                        logging.info(
                            f"row = {i}, row_len = {len(row)}, ...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `insert_batch_size`

```
        self.client.indices.create(index=self.table_name, body=self.data["index"])
        batch_size = self.data["insert_batch_size"]
        dataset...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `int`

```
                            "_index": self.table_name,
                            "_id": uuid.UUID(int=i).hex,
                            "_source":...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `is_and`

```
    # https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-match-query.html
    def get_fulltext_query_content(self, query: str, ...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `is_phrase`

```
        else:
            is_phrase = False
            is_slop_phrase = False
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `is_slop_phrase`

```
            is_phrase = False
            is_slop_phrase = False
            slop = 0
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `items`

```
            headers = self.data["index"]["mappings"]["properties"]
            for key, value in headers.items():
                custom_headers.appen...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)


## J

### `join`

```
        batch_size = self.data["insert_batch_size"]
        dataset_path = os.path.join(self.path_prefix, self.data["data_path"])
        if not os.pa...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `json`

```
from elasticsearch import Elasticsearch, helpers
import json
from typing import List
```

[↑ Back to docs](elasticsearch_client_py_docs.md)


## K

### `key`

```
            headers = self.data["index"]["mappings"]["properties"]
            for key, value in headers.items():
                custom_headers.appen...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `knn`

```
        if self.data["mode"] == "vector":
            knn = {
                "field": self.data["vector_name"],
```

[↑ Back to docs](elasticsearch_client_py_docs.md)


## L

### `List`

```
import json
from typing import List
import os
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `len`

```
                    row = line.strip().split("\t")
                    if len(row) != len(headers):
                        logging.info(
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `line`

```
                actions = []
                for i, line in enumerate(f):
                    if i % batch_size == 0 and i != 0:
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `list`

```
    def setup_clients(self, num_threads=1):
        self.clients = list()
        for i in range(num_threads):
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `load`

```
        with open(conf_path, "r") as f:
            self.data = json.load(f)
        self.client = Elasticsearch(self.data["connection_url"])
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `loads`

```
                        actions = []
                    record = json.loads(line)
                    actions.append(
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `logging`

```
import uuid
import logging
import re
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `lstrip`

```
            slop = 0
            query = query.lstrip()
            if query.startswith('"'):
```

[↑ Back to docs](elasticsearch_client_py_docs.md)


## M

### `mappings`

```
            custom_headers = []
            headers = self.data["index"]["mappings"]["properties"]
            for key, value in headers.items():
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `match`

```

    # https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-match-query.html
    def get_fulltext_query_content(self, query: str,...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `match_phrase`

```
                if is_slop_phrase:
                    ret = {"query": {"match_phrase": {"body": {"query": query, "slop": slop}}}}
                els...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `mode`

```
        """
        The mode configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions.
    ...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `must`

```
                "query": {
                    "bool": {"must": [{"match": {"body": term}} for term in terms]}
                }
```

[↑ Back to docs](elasticsearch_client_py_docs.md)


## N

### `None`

```
class ElasticsearchClient(BaseClient):
    def __init__(self, conf_path: str) -> None:
        """
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `name`

```
        self.client = Elasticsearch(self.data["connection_url"])
        self.table_name = self.data["name"]
        self.path_prefix = os.path.dirnam...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `needed`

```
        """
        The mode configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions.
    ...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `not`

```
        dataset_path = os.path.join(self.path_prefix, self.data["data_path"])
        if not os.path.exists(dataset_path):
            self.download_d...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `num_candidates`

```
                "k": self.data["topK"],
                "num_candidates": 200,
            }
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `num_threads`

```

    def setup_clients(self, num_threads=1):
        self.clients = list()
```

[↑ Back to docs](elasticsearch_client_py_docs.md)


## O

### `open`

```
        BaseClient.__init__(self, conf_path)
        with open(conf_path, "r") as f:
            self.data = json.load(f)
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `other`

```
        """
        The mode configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions.
    ...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)


## P

### `parameters`

```
        """
        The mode configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions.
    ...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `parsed`

```
        """
        The mode configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions.
    ...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `path`

```
class ElasticsearchClient(BaseClient):
    def __init__(self, conf_path: str) -> None:
        """
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `path_prefix`

```
        self.table_name = self.data["name"]
        self.path_prefix = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
        logging.get...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `properties`

```
            custom_headers = []
            headers = self.data["index"]["mappings"]["properties"]
            for key, value in headers.items():
```

[↑ Back to docs](elasticsearch_client_py_docs.md)


## Q

### `queries`

```
    def do_single_query(self, query_id, client_id) -> list[Any]:
        query = self.queries[query_id]
        client = self.clients[client_id]
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `query`

```

    # https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-match-query.html
    def get_fulltext_query_content(self, query: str,...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `query_id`

```

    def do_single_query(self, query_id, client_id) -> list[Any]:
        query = self.queries[query_id]
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `query_vector`

```
                "field": self.data["vector_name"],
                "query_vector": query,
                "k": self.data["topK"],
```

[↑ Back to docs](elasticsearch_client_py_docs.md)


## R

### `raise`

```
        else:
            raise TypeError("Unsupported file type")

```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `range`

```
        self.clients = list()
        for i in range(num_threads):
            client = Elasticsearch(self.data["connection_url"])
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `record`

```
                        actions = []
                    record = json.loads(line)
                    actions.append(
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `reference`

```

    # https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-match-query.html
    def get_fulltext_query_content(self, query: str,...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `replace`

```
            with open(
                dataset_path, "r", encoding="utf-8", errors="replace"
            ) as data_file:
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `result`

```
            }
            result = client.search(
                index=self.table_name,
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `ret`

```
    def get_fulltext_query_content(self, query: str, is_and: bool = False) -> Any:
        ret = None
        if is_and:
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `return`

```
                ret = {"query": {"match": {"body": query}}}
        return ret

```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `row`

```
                for i, line in enumerate(data_file):
                    row = line.strip().split("\t")
                    if len(row) != len(headers...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `row_dict`

```
                        continue
                    row_dict = {header: value for header, value in zip(headers, row)}
                    current_bat...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `row_len`

```
                        logging.info(
                            f"row = {i}, row_len = {len(row)}, not equal headers len, skip"
                    ...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)


## S

### `search`

```
from typing import Any
from elasticsearch import Elasticsearch, helpers
import json
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `self`

```
class ElasticsearchClient(BaseClient):
    def __init__(self, conf_path: str) -> None:
        """
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `setup_clients`

```

    def setup_clients(self, num_threads=1):
        self.clients = list()
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `size`

```
        self.client.indices.create(index=self.table_name, body=self.data["index"])
        batch_size = self.data["insert_batch_size"]
        dataset...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `skip`

```
                        logging.info(
                            f"row = {i}, row_len = {len(row)}, not equal headers len, skip"
                    ...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `slop`

```
            is_phrase = False
            is_slop_phrase = False
            slop = 0
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `source`

```
                            "_id": uuid.UUID(int=i).hex,
                            "_source": record,
                        }
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `split`

```
            self.download_data(self.data["data_link"], dataset_path)
        _, ext = os.path.splitext(dataset_path)
        if ext == ".json":
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `splitext`

```
            self.download_data(self.data["data_link"], dataset_path)
        _, ext = os.path.splitext(dataset_path)
        if ext == ".json":
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `startswith`

```
            query = query.lstrip()
            if query.startswith('"'):
                is_phrase = True
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `stored`

```
        """
        The mode configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions.
    ...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `str`

```
class ElasticsearchClient(BaseClient):
    def __init__(self, conf_path: str) -> None:
        """
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `strip`

```
                for i, line in enumerate(data_file):
                    row = line.strip().split("\t")
                    if len(row) != len(headers...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)


## T

### `The`

```
        """
        The mode configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions.
    ...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `True`

```

        self.client.indices.forcemerge(index=self.table_name, wait_for_completion=True)

```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `TypeError`

```
        else:
            raise TypeError("Unsupported file type")

```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `table_name`

```
        self.client = Elasticsearch(self.data["connection_url"])
        self.table_name = self.data["name"]
        self.path_prefix = os.path.dirnam...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `term`

```
        if is_and:
            terms = query.split()
            ret = {
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `terms`

```
        if is_and:
            terms = query.split()
            ret = {
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `the`

```
        """
        The mode configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions.
    ...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `then`

```
        """
        The mode configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions.
    ...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `train`

```
                actions = []
                for i, line in enumerate(f["train"]):
                    if i % batch_size == 0 and i != 0:
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `type`

```
        else:
            raise TypeError("Unsupported file type")

```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `typing`

```
from typing import Any
from elasticsearch import Elasticsearch, helpers
```

[↑ Back to docs](elasticsearch_client_py_docs.md)


## U

### `UUID`

```
                            "_index": self.table_name,
                            "_id": uuid.UUID(int=i).hex,
                            "_source":...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `Unsupported`

```
        else:
            raise TypeError("Unsupported file type")

```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `Upload`

```
        """
        Upload data and build indexes (parameters are parsed by __init__).
        """
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `upload`

```

    def upload_batch(self, actions: List):
        helpers.bulk(self.client, actions)
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `upload_batch`

```

    def upload_batch(self, actions: List):
        helpers.bulk(self.client, actions)
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `use`

```
        """
        The mode configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions.
    ...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `utf`

```
            with open(
                dataset_path, "r", encoding="utf-8", errors="replace"
            ) as data_file:
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `uuid`

```
import h5py
import uuid
import logging
```

[↑ Back to docs](elasticsearch_client_py_docs.md)


## V

### `value`

```
            headers = self.data["index"]["mappings"]["properties"]
            for key, value in headers.items():
                custom_headers.appen...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `vector`

```
                    self.upload_batch(actions)
        elif ext == ".hdf5" and self.data["mode"] == "vector":
            with h5py.File(dataset_path,...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `vector_name`

```
                        actions = []
                    record = {self.data["vector_name"]: line}
                    actions.append(
```

[↑ Back to docs](elasticsearch_client_py_docs.md)


## W

### `WARNING`

```
        self.path_prefix = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
        logging.getLogger("elastic_transport").setLevel(logging...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `wait_for_completion`

```

        self.client.indices.forcemerge(index=self.table_name, wait_for_completion=True)

```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `which`

```
        """
        The mode configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions.
    ...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `with`

```
        BaseClient.__init__(self, conf_path)
        with open(conf_path, "r") as f:
            self.data = json.load(f)
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `www`

```

    # https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-match-query.html
    def get_fulltext_query_content(self, query: str,...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)


## Z

### `zip`

```
                        continue
                    row_dict = {header: value for header, value in zip(headers, row)}
                    current_bat...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)


## _

### `__init__`

```
class ElasticsearchClient(BaseClient):
    def __init__(self, conf_path: str) -> None:
        """
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `_id`

```
                            "_index": self.table_name,
                            "_id": uuid.UUID(int=i).hex,
                            "_source":...
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `_index`

```
                        {
                            "_index": self.table_name,
                            "_id": uuid.UUID(int=i).hex,
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `_score`

```
                index=self.table_name,
                source=["_id", "_score"],
                knn=knn,
```

[↑ Back to docs](elasticsearch_client_py_docs.md)

### `_source`

```
                            "_id": uuid.UUID(int=i).hex,
                            "_source": record,
                        }
```

[↑ Back to docs](elasticsearch_client_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
