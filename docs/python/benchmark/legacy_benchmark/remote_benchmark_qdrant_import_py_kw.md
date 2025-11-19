# Keywords Index: remote_benchmark_qdrant_import.py

**Source:** `python/benchmark/legacy_benchmark/remote_benchmark_qdrant_import.py`
**Total Keywords:** 117

---


## A

### `Add`

```
                        id=data_id,
                        payload={},  # Add any additional payload if necessary
                        vector={
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `ArgumentParser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Benchmark Infinity")
    parser.add_argument(
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `add_argument`

```
    parser = argparse.ArgumentParser(description="Benchmark Infinity")
    parser.add_argument(
        "-d",
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `additional`

```
                        id=data_id,
                        payload={},  # Add any additional payload if necessary
                        vector={
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `any`

```
                        id=data_id,
                        payload={},  # Add any additional payload if necessary
                        vector={
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `append`

```
        for _ in range(nrow + 1):
            indptr.append(struct.unpack("q", f.read(8))[0])
        indices = []
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `argparse`

```
import argparse
import os
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `args`

```

    args = parser.parse_args()

```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `assert`

```

    assert os.path.exists(import_path)
    start = time.time()
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `at`

```

class SparseMatrix:
    nrow: int
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)


## B

### `Benchmark`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Benchmark Infinity")
    parser.add_argument(
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `base_full`

```
    elif data_set == "splade_full":
        import_path = data_dir + "/base_full.csr"
    else:
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `base_small`

```
    if data_set == "splade_small":
        import_path = data_dir + "/base_small.csr"
    elif data_set == "splade_1M":
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `benchmark`

```
    current_path = os.getcwd()
    data_dir = current_path + "/test/data/benchmark/splade"
    print(f"Data Dir: {data_dir}")
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `block_size`

```
    data_set: str,
    block_size: int,
    compress: bool,
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `bool`

```
    block_size: int,
    compress: bool,
    opt_topk: int,
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `bp_reorder`

```
    opt_topk: int,
    bp_reorder: bool,
    remote: bool,
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)


## C

### `class`

```

class SparseMatrix:
    nrow: int
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `clear`

```
            )
            points.clear()
            print(data_id)
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `client`

```

from qdrant_client import QdrantClient, models
from qdrant_client.models import PointStruct
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `collection_exists`

```

    if client.collection_exists("splade_benchmark_collection"):
        client.delete_collection("splade_benchmark_collection")
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `collection_name`

```
    client.create_collection(
        collection_name="splade_benchmark_collection",
        vectors_config={},
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `compress`

```
    block_size: int,
    compress: bool,
    opt_topk: int,
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `cost`

```
    dur = end - start
    print(f"Import splade cost time: {dur} s")

```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `create_collection`

```

    client.create_collection(
        collection_name="splade_benchmark_collection",
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `csr`

```

def csr_read_all(filename: str) -> SparseMatrix:
    if not os.path.exists(filename):
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `csr_read_all`

```

def csr_read_all(filename: str) -> SparseMatrix:
    if not os.path.exists(filename):
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `current_path`

```
):
    current_path = os.getcwd()
    data_dir = current_path + "/test/data/benchmark/splade"
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)


## D

### `Data`

```
    data_dir = current_path + "/test/data/benchmark/splade"
    print(f"Data Dir: {data_dir}")

```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `Dir`

```
    data_dir = current_path + "/test/data/benchmark/splade"
    print(f"Data Dir: {data_dir}")

```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `Distance`

```
from qdrant_client.models import PointStruct
from qdrant_client.models import Distance, VectorParams

```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `data`

```
    indices: list[int]
    data: list[float]

```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `data_dir`

```
    current_path = os.getcwd()
    data_dir = current_path + "/test/data/benchmark/splade"
    print(f"Data Dir: {data_dir}")
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `data_id`

```

    for data_id in range(data_mat.nrow):
        indices, values = data_mat.at(data_id)
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `data_mat`

```

    data_mat = csr_read_all(import_path)

```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `data_set`

```
def import_data(
    data_set: str,
    block_size: int,
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `def`

```

    def __init__(self, nrow, ncol, nnz, indptr, indices, data):
        self.nrow = nrow
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `default`

```
        type=str,
        default="splade_small",
        dest="data_set",
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `delete_collection`

```
    if client.collection_exists("splade_benchmark_collection"):
        client.delete_collection("splade_benchmark_collection")
    #print(client.coll...
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `description`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Benchmark Infinity")
    parser.add_argument(
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `dest`

```
        default="splade_small",
        dest="data_set",
    )
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `dur`

```
    end = time.time()
    dur = end - start
    print(f"Import splade cost time: {dur} s")
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)


## E

### `Exception`

```
    else:
        raise Exception("Invalid data set")
    print(f"Data Dir: {import_path}")
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `elif`

```
        import_path = data_dir + "/base_small.csr"
    elif data_set == "splade_1M":
        import_path = data_dir + "/base_1M.csr"
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `else`

```
        import_path = data_dir + "/base_full.csr"
    else:
        raise Exception("Invalid data set")
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `end`

```
    def at(self, i: int):
        start, end = self.indptr[i], self.indptr[i + 1]
        return self.indices[start:end], self.data[start:end]
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `exists`

```
def csr_read_all(filename: str) -> SparseMatrix:
    if not os.path.exists(filename):
        raise FileNotFoundError(f"{filename} not found")
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)


## F

### `FileNotFoundError`

```
    if not os.path.exists(filename):
        raise FileNotFoundError(f"{filename} not found")
    with open(filename, "rb") as f:
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `filename`

```

def csr_read_all(filename: str) -> SparseMatrix:
    if not os.path.exists(filename):
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `float`

```
    indices: list[int]
    data: list[float]

```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `for`

```
        indptr = []
        for _ in range(nrow + 1):
            indptr.append(struct.unpack("q", f.read(8))[0])
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `found`

```
    if not os.path.exists(filename):
        raise FileNotFoundError(f"{filename} not found")
    with open(filename, "rb") as f:
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `from`

```

from qdrant_client import QdrantClient, models
from qdrant_client.models import PointStruct
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)


## G

### `getcwd`

```
):
    current_path = os.getcwd()
    data_dir = current_path + "/test/data/benchmark/splade"
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)


## H

### `host`

```
    if remote:
        client = QdrantClient(host="localhost", port=6333)

```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)


## I

### `Import`

```
    dur = end - start
    print(f"Import splade cost time: {dur} s")

```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `Infinity`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Benchmark Infinity")
    parser.add_argument(
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `Invalid`

```
    else:
        raise Exception("Invalid data set")
    print(f"Data Dir: {import_path}")
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `import`

```
import argparse
import os
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `import_data`

```

def import_data(
    data_set: str,
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `import_path`

```
    if data_set == "splade_small":
        import_path = data_dir + "/base_small.csr"
    elif data_set == "splade_1M":
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `indices`

```
    indptr: list[int]
    indices: list[int]
    data: list[float]
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `indptr`

```
    nnz: int
    indptr: list[int]
    indices: list[int]
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `int`

```
from qdrant_client import QdrantClient, models
from qdrant_client.models import PointStruct
from qdrant_client.models import Distance, VectorParams
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)


## L

### `len`

```

def csr_read_all(filename: str) -> SparseMatrix:
    if not os.path.exists(filename):
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `list`

```
    nnz: int
    indptr: list[int]
    indices: list[int]
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `localhost`

```
    if remote:
        client = QdrantClient(host="localhost", port=6333)

```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)


## M

### `models`

```

from qdrant_client import QdrantClient, models
from qdrant_client.models import PointStruct
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)


## N

### `ncol`

```
    nrow: int
    ncol: int
    nnz: int
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `necessary`

```
                        id=data_id,
                        payload={},  # Add any additional payload if necessary
                        vector={
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `nnz`

```
    ncol: int
    nnz: int
    indptr: list[int]
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `not`

```
def csr_read_all(filename: str) -> SparseMatrix:
    if not os.path.exists(filename):
        raise FileNotFoundError(f"{filename} not found")
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `nrow`

```
class SparseMatrix:
    nrow: int
    ncol: int
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)


## O

### `on_disk_payload`

```
        },
        on_disk_payload=True,
    )
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `open`

```
        raise FileNotFoundError(f"{filename} not found")
    with open(filename, "rb") as f:
        nrow = struct.unpack("q", f.read(8))[0]
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `opt_topk`

```
    compress: bool,
    opt_topk: int,
    bp_reorder: bool,
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)


## P

### `PointStruct`

```
from qdrant_client import QdrantClient, models
from qdrant_client.models import PointStruct
from qdrant_client.models import Distance, VectorParams
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `parse_args`

```

    args = parser.parse_args()

```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `parser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Benchmark Infinity")
    parser.add_argument(
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `path`

```
def csr_read_all(filename: str) -> SparseMatrix:
    if not os.path.exists(filename):
        raise FileNotFoundError(f"{filename} not found")
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `payload`

```
        },
        on_disk_payload=True,
    )
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `points`

```

    points = []

```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `port`

```
import argparse
import os
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `print`

```
    data_dir = current_path + "/test/data/benchmark/splade"
    print(f"Data Dir: {data_dir}")

```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)


## Q

### `QdrantClient`

```

from qdrant_client import QdrantClient, models
from qdrant_client.models import PointStruct
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `qdrant_client`

```

from qdrant_client import QdrantClient, models
from qdrant_client.models import PointStruct
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)


## R

### `raise`

```
    if not os.path.exists(filename):
        raise FileNotFoundError(f"{filename} not found")
    with open(filename, "rb") as f:
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `range`

```
        indptr = []
        for _ in range(nrow + 1):
            indptr.append(struct.unpack("q", f.read(8))[0])
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `read`

```

def csr_read_all(filename: str) -> SparseMatrix:
    if not os.path.exists(filename):
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `remote`

```
    bp_reorder: bool,
    remote: bool,
):
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `return`

```
        start, end = self.indptr[i], self.indptr[i + 1]
        return self.indices[start:end], self.data[start:end]

```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)


## S

### `SparseMatrix`

```

class SparseMatrix:
    nrow: int
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `SparseVector`

```
        sparse_vectors_config={
            "text": models.SparseVectorParams(),
        },
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `SparseVectorParams`

```
        sparse_vectors_config={
            "text": models.SparseVectorParams(),
        },
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `self`

```

    def __init__(self, nrow, ncol, nnz, indptr, indices, data):
        self.nrow = nrow
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `set`

```
def import_data(
    data_set: str,
    block_size: int,
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `sparse_vectors_config`

```
        vectors_config={},
        sparse_vectors_config={
            "text": models.SparseVectorParams(),
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `splade`

```
    current_path = os.getcwd()
    data_dir = current_path + "/test/data/benchmark/splade"
    print(f"Data Dir: {data_dir}")
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `splade_benchmark_collection`

```

    if client.collection_exists("splade_benchmark_collection"):
        client.delete_collection("splade_benchmark_collection")
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `splade_full`

```
        import_path = data_dir + "/base_1M.csr"
    elif data_set == "splade_full":
        import_path = data_dir + "/base_full.csr"
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `splade_small`

```

    if data_set == "splade_small":
        import_path = data_dir + "/base_small.csr"
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `start`

```
    def at(self, i: int):
        start, end = self.indptr[i], self.indptr[i + 1]
        return self.indices[start:end], self.data[start:end]
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `str`

```
import time
import struct

```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `struct`

```
import time
import struct

```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)


## T

### `True`

```
        },
        on_disk_payload=True,
    )
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `test`

```
    current_path = os.getcwd()
    data_dir = current_path + "/test/data/benchmark/splade"
    print(f"Data Dir: {data_dir}")
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `text`

```
        sparse_vectors_config={
            "text": models.SparseVectorParams(),
        },
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `time`

```
import os
import time
import struct
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `type`

```
        "--data",
        type=str,
        default="splade_small",
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)


## U

### `unpack`

```
    with open(filename, "rb") as f:
        nrow = struct.unpack("q", f.read(8))[0]
        ncol = struct.unpack("q", f.read(8))[0]
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `upsert`

```
        if len(points) == 1024:
            client.upsert(
                collection_name="splade_benchmark_collection",
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)


## V

### `VectorParams`

```
from qdrant_client.models import PointStruct
from qdrant_client.models import Distance, VectorParams

```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `values`

```
    for data_id in range(data_mat.nrow):
        indices, values = data_mat.at(data_id)
        if len(points) == 1024:
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `vector`

```
        collection_name="splade_benchmark_collection",
        vectors_config={},
        sparse_vectors_config={
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)

### `vectors_config`

```
        collection_name="splade_benchmark_collection",
        vectors_config={},
        sparse_vectors_config={
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)


## W

### `with`

```
        raise FileNotFoundError(f"{filename} not found")
    with open(filename, "rb") as f:
        nrow = struct.unpack("q", f.read(8))[0]
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)


## _

### `__init__`

```

    def __init__(self, nrow, ncol, nnz, indptr, indices, data):
        self.nrow = nrow
```

[↑ Back to docs](remote_benchmark_qdrant_import_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
