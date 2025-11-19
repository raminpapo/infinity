# Keywords Index: qdrant_client.py

**Source:** `python/benchmark/clients/qdrant_client.py`
**Total Keywords:** 167

---


## A

### `Add`

```
                        id=data_id,
                        payload={},  # Add any additional payload if necessary
                        vector={
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `Any`

```
import h5py
from typing import Any
import logging
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `abspath`

```

        self.path_prefix = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
        logging.getLogger("httpx").setLevel(logging.WARNING)
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `additional`

```
                        id=data_id,
                        payload={},  # Add any additional payload if necessary
                        vector={
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `and`

```
                for i, line in enumerate(f):
                    if i % batch_size == 0 and i != 0:
                        start_time = time.time()
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `any`

```
                        id=data_id,
                        payload={},  # Add any additional payload if necessary
                        vector={
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `append`

```
                    record = json.loads(line)
                    vectors.append(record[vector_name])
                    del record[vector_name]
```

[↑ Back to docs](qdrant_client_py_docs.md)


## B

### `BaseClient`

```

from .base_client import BaseClient
from .utils import  csr_read_all
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `Batch`

```
            collection_name=self.table_name,
            points=models.Batch(ids=ids, vectors=vectors, payloads=payloads),
            wait=True,
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `base_client`

```

from .base_client import BaseClient
from .utils import  csr_read_all
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `batch`

```
        vector_name = self.data["vector_name"]
        batch_size = self.data["insert_batch_size"]
        total_time = 0
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `batch_size`

```
        vector_name = self.data["vector_name"]
        batch_size = self.data["insert_batch_size"]
        total_time = 0
```

[↑ Back to docs](qdrant_client_py_docs.md)


## C

### `COSINE`

```
            if self.data["distance"] == "cosine":
                self.distance = Distance.COSINE
            elif self.data["distance"] == "L2":
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `class`

```

class QdrantClient(BaseClient):
    def __init__(self, conf_path: str) -> None:
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `clear`

```
                    )
                    points.clear()
                    print(data_id)
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `client`

```
from qdrant_client import QdrantClient as QC
from qdrant_client import models
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `client_id`

```

    def do_single_query(self, query_id, client_id) -> list[Any]:
        query = self.queries[query_id]
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `clients`

```

    def setup_clients(self, num_threads=1):
        self.clients = list()
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `collection_name`

```
        self.client.upsert(
            collection_name=self.table_name,
            points=models.Batch(ids=ids, vectors=vectors, payloads=payloads),
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `completed`

```
    def upload(self):
        # get the dataset (downloading is completed in run.py)
        if "vector_index" in self.data:
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `conf_path`

```
class QdrantClient(BaseClient):
    def __init__(self, conf_path: str) -> None:
        BaseClient.__init__(self, conf_path)
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `connection_url`

```
            self.data = json.load(f)
        self.client = QC(self.data["connection_url"])
        self.table_name = self.data["name"]
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `cosine`

```
        if "distance" in self.data:
            if self.data["distance"] == "cosine":
                self.distance = Distance.COSINE
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `create_payload_index`

```
            for field_name, field_schema in self.data["payload_index_schema"].items():
                self.client.create_payload_index(
             ...
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `csr`

```
from .base_client import BaseClient
from .utils import  csr_read_all

```

[↑ Back to docs](qdrant_client_py_docs.md)

### `csr_read_all`

```
from .base_client import BaseClient
from .utils import  csr_read_all

```

[↑ Back to docs](qdrant_client_py_docs.md)


## D

### `Distance`

```
from qdrant_client import models
from qdrant_client.models import VectorParams, Distance
import os
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `data`

```
        with open(conf_path, "r") as f:
            self.data = json.load(f)
        self.client = QC(self.data["connection_url"])
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `data_id`

```
            points = []
            for data_id in range(data_mat.nrow):
                indices, values = data_mat.at(data_id)
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `data_link`

```
        if not os.path.exists(dataset_path):
            self.download_data(self.data["data_link"], dataset_path)
        vector_name = self.data["vec...
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `data_mat`

```
        elif ext == ".csr":
            data_mat = csr_read_all(dataset_path)
            points = []
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `data_path`

```
                )
        dataset_path = os.path.join(self.path_prefix, self.data["data_path"])
        if not os.path.exists(dataset_path):
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `dataset`

```
    def upload(self):
        # get the dataset (downloading is completed in run.py)
        if "vector_index" in self.data:
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `dataset_path`

```
                )
        dataset_path = os.path.join(self.path_prefix, self.data["data_path"])
        if not os.path.exists(dataset_path):
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `def`

```
class QdrantClient(BaseClient):
    def __init__(self, conf_path: str) -> None:
        BaseClient.__init__(self, conf_path)
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `del`

```
from qdrant_client import QdrantClient as QC
from qdrant_client import models
from qdrant_client.models import VectorParams, Distance
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `dirname`

```

        self.path_prefix = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
        logging.getLogger("httpx").setLevel(logging.WARNING)
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `distance`

```
        self.table_name = self.data["name"]
        if "distance" in self.data:
            if self.data["distance"] == "cosine":
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `do_single_query`

```

    def do_single_query(self, query_id, client_id) -> list[Any]:
        query = self.queries[query_id]
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `download_data`

```
        if not os.path.exists(dataset_path):
            self.download_data(self.data["data_link"], dataset_path)
        vector_name = self.data["vec...
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `downloading`

```
    def upload(self):
        # get the dataset (downloading is completed in run.py)
        if "vector_index" in self.data:
```

[↑ Back to docs](qdrant_client_py_docs.md)


## E

### `EUCLID`

```
            elif self.data["distance"] == "L2":
                self.distance = Distance.EUCLID

```

[↑ Back to docs](qdrant_client_py_docs.md)

### `ef_construct`

```
                    m=hnsw_params.get("M", None),
                    ef_construct=hnsw_params.get("ef_construct", None),
                    full_sca...
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `elif`

```
                self.distance = Distance.COSINE
            elif self.data["distance"] == "L2":
                self.distance = Distance.EUCLID
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `else`

```
                )
        else:
            hnsw_config = None
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `end_time`

```
                        )
                        end_time = time.time()
                        total_time += end_time - start_time
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `enumerate`

```
                payloads = []
                for i, line in enumerate(f):
                    if i % batch_size == 0 and i != 0:
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `exists`

```
        dataset_path = os.path.join(self.path_prefix, self.data["data_path"])
        if not os.path.exists(dataset_path):
            self.download_d...
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `ext`

```
                sparse_vectors_config={
                    "text": models.SparseVectorParams(),
                },
```

[↑ Back to docs](qdrant_client_py_docs.md)


## F

### `False`

```
                limit=self.data.get("topK", 10),
                with_payload=False,
            )
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `File`

```
        elif ext == ".hdf5":
            with h5py.File(dataset_path) as f:
                vectors = []
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `field_name`

```
        if "payload_index_schema" in self.data:
            for field_name, field_schema in self.data["payload_index_schema"].items():
               ...
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `field_schema`

```
        if "payload_index_schema" in self.data:
            for field_name, field_schema in self.data["payload_index_schema"].items():
               ...
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `file`

```

        self.path_prefix = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
        logging.getLogger("httpx").setLevel(logging.WARNING)
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `for`

```
        if "payload_index_schema" in self.data:
            for field_name, field_schema in self.data["payload_index_schema"].items():
               ...
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `from`

```
from qdrant_client import QdrantClient as QC
from qdrant_client import models
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `full`

```
                    ef_construct=hnsw_params.get("ef_construct", None),
                    full_scan_threshold=hnsw_params.get("full_scan_threshold",...
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `full_scan_threshold`

```
                    ef_construct=hnsw_params.get("ef_construct", None),
                    full_scan_threshold=hnsw_params.get("full_scan_threshold",...
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `full_text_index_schema`

```
        # set full text index
        if "full_text_index_schema" in self.data:
            for field_name, schema in self.data["full_text_index_schem...
```

[↑ Back to docs](qdrant_client_py_docs.md)


## G

### `get`

```
        self.path_prefix = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
        logging.getLogger("httpx").setLevel(logging.WARNING)

```

[↑ Back to docs](qdrant_client_py_docs.md)


## H

### `HNSW`

```
            index_config = self.data["vector_index"]
            if index_config["type"] == "HNSW":
                hnsw_params = index_config["index_...
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `HnswConfigDiff`

```
                hnsw_params = index_config["index_params"]
                hnsw_config = models.HnswConfigDiff(
                    m=hnsw_params.get(...
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `h5py`

```
import json
import h5py
from typing import Any
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `hdf5`

```
                    total_time += end_time - start_time
        elif ext == ".hdf5":
            with h5py.File(dataset_path) as f:
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `hnsw_config`

```
                hnsw_params = index_config["index_params"]
                hnsw_config = models.HnswConfigDiff(
                    m=hnsw_params.get(...
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `hnsw_params`

```
            if index_config["type"] == "HNSW":
                hnsw_params = index_config["index_params"]
                hnsw_config = models.HnswCon...
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `httpx`

```
        self.path_prefix = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
        logging.getLogger("httpx").setLevel(logging.WARNING)

```

[↑ Back to docs](qdrant_client_py_docs.md)


## I

### `ids`

```

    def upload_bach(self, ids: list[int], vectors, payloads=None):
        self.client.upsert(
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `import`

```
from qdrant_client import QdrantClient as QC
from qdrant_client import models
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `index`

```
        # get the dataset (downloading is completed in run.py)
        if "vector_index" in self.data:
            index_config = self.data["vector_in...
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `index_config`

```
        if "vector_index" in self.data:
            index_config = self.data["vector_index"]
            if index_config["type"] == "HNSW":
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `index_params`

```
            if index_config["type"] == "HNSW":
                hnsw_params = index_config["index_params"]
                hnsw_config = models.HnswCon...
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `indices`

```
            for data_id in range(data_mat.nrow):
                indices, values = data_mat.at(data_id)
                if data_id % batch_size == 0 a...
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `insert_batch_size`

```
        vector_name = self.data["vector_name"]
        batch_size = self.data["insert_batch_size"]
        total_time = 0
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `int`

```

    def upload_bach(self, ids: list[int], vectors, payloads=None):
        self.client.upsert(
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `items`

```
        if "payload_index_schema" in self.data:
            for field_name, field_schema in self.data["payload_index_schema"].items():
               ...
```

[↑ Back to docs](qdrant_client_py_docs.md)


## J

### `join`

```
                )
        dataset_path = os.path.join(self.path_prefix, self.data["data_path"])
        if not os.path.exists(dataset_path):
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `json`

```
import time
import json
import h5py
```

[↑ Back to docs](qdrant_client_py_docs.md)


## L

### `len`

```
                    tokenizer=schema.get("tokenizer", None),
                    min_token_len=schema.get("min_token_len", None),
                    ...
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `limit`

```
                query_vector=query,
                limit=self.data.get("topK", 10),
                with_payload=False,
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `line`

```
                payloads = []
                for i, line in enumerate(f):
                    if i % batch_size == 0 and i != 0:
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `list`

```

    def upload_bach(self, ids: list[int], vectors, payloads=None):
        self.client.upsert(
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `load`

```
        with open(conf_path, "r") as f:
            self.data = json.load(f)
        self.client = QC(self.data["connection_url"])
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `loads`

```

    def upload_bach(self, ids: list[int], vectors, payloads=None):
        self.client.upsert(
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `logging`

```
from typing import Any
import logging

```

[↑ Back to docs](qdrant_client_py_docs.md)

### `lowercase`

```
                    max_token_len=schema.get("max_token_len", None),
                    lowercase=schema.get("lowercase", None),
                )
```

[↑ Back to docs](qdrant_client_py_docs.md)


## M

### `max_indexing_threads`

```
                    full_scan_threshold=hnsw_params.get("full_scan_threshold", None),
                    max_indexing_threads=hnsw_params.get("max_in...
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `max_token_len`

```
                    min_token_len=schema.get("min_token_len", None),
                    max_token_len=schema.get("max_token_len", None),
            ...
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `min_token_len`

```
                    tokenizer=schema.get("tokenizer", None),
                    min_token_len=schema.get("min_token_len", None),
                    ...
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `mode`

```
from qdrant_client import QdrantClient as QC
from qdrant_client import models
from qdrant_client.models import VectorParams, Distance
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `models`

```
from qdrant_client import QdrantClient as QC
from qdrant_client import models
from qdrant_client.models import VectorParams, Distance
```

[↑ Back to docs](qdrant_client_py_docs.md)


## N

### `NamedSparseVector`

```
                collection_name=self.table_name,
                query_vector=models.NamedSparseVector(
                    name="text",
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `None`

```
class QdrantClient(BaseClient):
    def __init__(self, conf_path: str) -> None:
        BaseClient.__init__(self, conf_path)
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `name`

```
        self.client = QC(self.data["connection_url"])
        self.table_name = self.data["name"]
        if "distance" in self.data:
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `necessary`

```
                        id=data_id,
                        payload={},  # Add any additional payload if necessary
                        vector={
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `next`

```
                        total_time += end_time - start_time
                        # reset vectors and payloads for the next batch
                  ...
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `not`

```
        dataset_path = os.path.join(self.path_prefix, self.data["data_path"])
        if not os.path.exists(dataset_path):
            self.download_d...
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `nrow`

```
            points = []
            for data_id in range(data_mat.nrow):
                indices, values = data_mat.at(data_id)
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `num_threads`

```

    def setup_clients(self, num_threads=1):
        self.clients = list()
```

[↑ Back to docs](qdrant_client_py_docs.md)


## O

### `on_disk`

```
                    max_indexing_threads=hnsw_params.get("max_indexing_threads", None),
                    on_disk=hnsw_params.get("on_disk", None),
...
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `open`

```
        BaseClient.__init__(self, conf_path)
        with open(conf_path, "r") as f:
            self.data = json.load(f)
```

[↑ Back to docs](qdrant_client_py_docs.md)


## P

### `PointStruct`

```
                else:
                    points.append(models.PointStruct(
                        id=data_id,
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `path`

```
class QdrantClient(BaseClient):
    def __init__(self, conf_path: str) -> None:
        BaseClient.__init__(self, conf_path)
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `path_prefix`

```

        self.path_prefix = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
        logging.getLogger("httpx").setLevel(logging.WARNING)
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `payload`

```

    def upload_bach(self, ids: list[int], vectors, payloads=None):
        self.client.upsert(
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `payload_index_schema`

```
        # set payload index
        if "payload_index_schema" in self.data:
            for field_name, field_schema in self.data["payload_index_schem...
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `payload_m`

```
                    on_disk=hnsw_params.get("on_disk", None),
                    payload_m=hnsw_params.get("payload_m", None),
                )
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `payloads`

```

    def upload_bach(self, ids: list[int], vectors, payloads=None):
        self.client.upsert(
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `points`

```
            collection_name=self.table_name,
            points=models.Batch(ids=ids, vectors=vectors, payloads=payloads),
            wait=True,
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `print`

```
                    points.clear()
                    print(data_id)
                else:
```

[↑ Back to docs](qdrant_client_py_docs.md)


## Q

### `QdrantClient`

```
from qdrant_client import QdrantClient as QC
from qdrant_client import models
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `qdrant_client`

```
from qdrant_client import QdrantClient as QC
from qdrant_client import models
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `queries`

```
    def do_single_query(self, query_id, client_id) -> list[Any]:
        query = self.queries[query_id]
        client = self.clients[client_id]
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `query`

```

    def do_single_query(self, query_id, client_id) -> list[Any]:
        query = self.queries[query_id]
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `query_id`

```

    def do_single_query(self, query_id, client_id) -> list[Any]:
        query = self.queries[query_id]
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `query_vector`

```
                collection_name=self.table_name,
                query_vector=query,
                limit=self.data.get("topK", 10),
```

[↑ Back to docs](qdrant_client_py_docs.md)


## R

### `raise`

```
        else:
            raise TypeError("Unsupported file type")

```

[↑ Back to docs](qdrant_client_py_docs.md)

### `range`

```
                        self.upload_bach(
                            list(range(i - batch_size, i)), vectors, payloads
                        )
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `record`

```
                        payloads = []
                    record = json.loads(line)
                    vectors.append(record[vector_name])
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `recreate_collection`

```
        if self.data["mode"] == "sparse_vector":
            self.client.recreate_collection(
                collection_name=self.table_name,
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `res`

```
                    ef_construct=hnsw_params.get("ef_construct", None),
                    full_scan_threshold=hnsw_params.get("full_scan_threshold",...
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `reset`

```
                        total_time += end_time - start_time
                        # reset vectors and payloads for the next batch
                  ...
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `return`

```
            raise TypeError("Unsupported type")
        return res

```

[↑ Back to docs](qdrant_client_py_docs.md)

### `run`

```
    def upload(self):
        # get the dataset (downloading is completed in run.py)
        if "vector_index" in self.data:
```

[↑ Back to docs](qdrant_client_py_docs.md)


## S

### `SparseVector`

```
                sparse_vectors_config={
                    "text": models.SparseVectorParams(),
                },
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `SparseVectorParams`

```
                sparse_vectors_config={
                    "text": models.SparseVectorParams(),
                },
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `schema`

```
        # set payload index
        if "payload_index_schema" in self.data:
            for field_name, field_schema in self.data["payload_index_schem...
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `search`

```
        if self.data["mode"] == "vector":
            res = client.search(
                collection_name=self.table_name,
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `self`

```
class QdrantClient(BaseClient):
    def __init__(self, conf_path: str) -> None:
        BaseClient.__init__(self, conf_path)
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `set`

```
        self.path_prefix = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
        logging.getLogger("httpx").setLevel(logging.WARNING)

```

[↑ Back to docs](qdrant_client_py_docs.md)

### `setup_clients`

```

    def setup_clients(self, num_threads=1):
        self.clients = list()
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `size`

```
                vectors_config=VectorParams(
                    size=self.data["vector_size"], distance=self.distance
                ),
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `sparse_vector`

```

        if self.data["mode"] == "sparse_vector":
            self.client.recreate_collection(
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `sparse_vectors_config`

```
                vectors_config={},
                sparse_vectors_config={
                    "text": models.SparseVectorParams(),
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `splitext`

```
        total_time = 0
        _, ext = os.path.splitext(dataset_path)
        if ext == ".json":
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `start_time`

```
                    if i % batch_size == 0 and i != 0:
                        start_time = time.time()
                        self.upload_bach(
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `str`

```
class QdrantClient(BaseClient):
    def __init__(self, conf_path: str) -> None:
        BaseClient.__init__(self, conf_path)
```

[↑ Back to docs](qdrant_client_py_docs.md)


## T

### `TextIndexParams`

```
            for field_name, schema in self.data["full_text_index_schema"].items():
                field_schema = models.TextIndexParams(
            ...
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `True`

```
            points=models.Batch(ids=ids, vectors=vectors, payloads=payloads),
            wait=True,
        )
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `TypeError`

```
        else:
            raise TypeError("Unsupported file type")

```

[↑ Back to docs](qdrant_client_py_docs.md)

### `table_name`

```
        self.client = QC(self.data["connection_url"])
        self.table_name = self.data["name"]
        if "distance" in self.data:
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `text`

```
                sparse_vectors_config={
                    "text": models.SparseVectorParams(),
                },
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `the`

```
    def upload(self):
        # get the dataset (downloading is completed in run.py)
        if "vector_index" in self.data:
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `time`

```
import os
import time
import json
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `tokenizer`

```
                    type="text",
                    tokenizer=schema.get("tokenizer", None),
                    min_token_len=schema.get("min_token_...
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `total_time`

```
        batch_size = self.data["insert_batch_size"]
        total_time = 0
        _, ext = os.path.splitext(dataset_path)
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `train`

```
                vectors = []
                for i, line in enumerate(f["train"]):
                    if i % batch_size == 0 and i != 0:
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `type`

```
            index_config = self.data["vector_index"]
            if index_config["type"] == "HNSW":
                hnsw_params = index_config["index_...
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `typing`

```
import h5py
from typing import Any
import logging
```

[↑ Back to docs](qdrant_client_py_docs.md)


## U

### `Unsupported`

```
        else:
            raise TypeError("Unsupported file type")

```

[↑ Back to docs](qdrant_client_py_docs.md)

### `upload`

```

    def upload_bach(self, ids: list[int], vectors, payloads=None):
        self.client.upsert(
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `upload_bach`

```

    def upload_bach(self, ids: list[int], vectors, payloads=None):
        self.client.upsert(
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `upsert`

```
    def upload_bach(self, ids: list[int], vectors, payloads=None):
        self.client.upsert(
            collection_name=self.table_name,
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `utils`

```
from .base_client import BaseClient
from .utils import  csr_read_all

```

[↑ Back to docs](qdrant_client_py_docs.md)


## V

### `VectorParams`

```
from qdrant_client import models
from qdrant_client.models import VectorParams, Distance
import os
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `values`

```
            for data_id in range(data_mat.nrow):
                indices, values = data_mat.at(data_id)
                if data_id % batch_size == 0 a...
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `vector`

```

    def upload_bach(self, ids: list[int], vectors, payloads=None):
        self.client.upsert(
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `vector_index`

```
        # get the dataset (downloading is completed in run.py)
        if "vector_index" in self.data:
            index_config = self.data["vector_in...
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `vector_name`

```
            self.download_data(self.data["data_link"], dataset_path)
        vector_name = self.data["vector_name"]
        batch_size = self.data["in...
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `vector_size`

```
                vectors_config=VectorParams(
                    size=self.data["vector_size"], distance=self.distance
                ),
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `vectors`

```

    def upload_bach(self, ids: list[int], vectors, payloads=None):
        self.client.upsert(
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `vectors_config`

```
                collection_name=self.table_name,
                vectors_config={},
                sparse_vectors_config={
```

[↑ Back to docs](qdrant_client_py_docs.md)


## W

### `WARNING`

```
        self.path_prefix = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
        logging.getLogger("httpx").setLevel(logging.WARNING)

```

[↑ Back to docs](qdrant_client_py_docs.md)

### `wait`

```
            points=models.Batch(ids=ids, vectors=vectors, payloads=payloads),
            wait=True,
        )
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `with`

```
        BaseClient.__init__(self, conf_path)
        with open(conf_path, "r") as f:
            self.data = json.load(f)
```

[↑ Back to docs](qdrant_client_py_docs.md)

### `with_payload`

```
                limit=self.data.get("topK", 10),
                with_payload=False,
            )
```

[↑ Back to docs](qdrant_client_py_docs.md)


## _

### `__init__`

```
class QdrantClient(BaseClient):
    def __init__(self, conf_path: str) -> None:
        BaseClient.__init__(self, conf_path)
```

[↑ Back to docs](qdrant_client_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
