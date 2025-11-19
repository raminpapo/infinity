# Keywords Index: restart_util.py

**Source:** `python/restart_test/restart_util.py`
**Total Keywords:** 112

---


## A

### `abcdefghijklmnopqrstuvwxyzabcdefghijklmnopqrstuvwxyz`

```
                if i % 2 == 0:
                    yield [i, "abcdefghijklmnopqrstuvwxyzabcdefghijklmnopqrstuvwxyz"]
                else:
```

[↑ Back to docs](restart_util_py_docs.md)

### `append`

```
                for k, v in sparse_data.items():
                    indices.append(int(k))
                    values.append(v)
```

[↑ Back to docs](restart_util_py_docs.md)

### `assert`

```
                    dim = int.from_bytes(buf, byteorder="little")
                    assert dim == 128
                    buf = f.read(128 * 4)
```

[↑ Back to docs](restart_util_py_docs.md)


## B

### `BMP`

```
                "sparse_vec",
                index.IndexType.BMP,
                {"block_size": "8", "compress_type": "compress"},
```

[↑ Back to docs](restart_util_py_docs.md)

### `base_data`

```
        with open(base_filepath, "r") as base_file:
            base_data = base_file.readlines()

```

[↑ Back to docs](restart_util_py_docs.md)

### `base_file`

```
    def import_file() -> str:
        base_filepath = "test/data/jsonl/test_table.jsonl"
        filepath = "test/data/jsonl/test_table_gen.jsonl"
```

[↑ Back to docs](restart_util_py_docs.md)

### `base_filepath`

```
    def import_file() -> str:
        base_filepath = "test/data/jsonl/test_table.jsonl"
        filepath = "test/data/jsonl/test_table_gen.jsonl"
```

[↑ Back to docs](restart_util_py_docs.md)

### `block_size`

```
                index.IndexType.BMP,
                {"block_size": "8", "compress_type": "compress"},
            ),
```

[↑ Back to docs](restart_util_py_docs.md)

### `body`

```
            "date": {"type": "varchar"},
            "body": {"type": "varchar"},
        }
```

[↑ Back to docs](restart_util_py_docs.md)

### `break`

```
                    if i >= insert_n:
                        break

```

[↑ Back to docs](restart_util_py_docs.md)

### `buf`

```
                while i < insert_n:
                    buf = f.read(4)
                    if len(buf) == 0:
```

[↑ Back to docs](restart_util_py_docs.md)

### `byteorder`

```
                        break
                    dim = int.from_bytes(buf, byteorder="little")
                    assert dim == 128
```

[↑ Back to docs](restart_util_py_docs.md)


## C

### `check`

```
    def gen_factory(data_path: str):
        # check data_path is jsonl file
        if not data_path.endswith(".jsonl"):
```

[↑ Back to docs](restart_util_py_docs.md)

### `class`

```

class SimpleEmbeddingGenerator:
    def columns():
```

[↑ Back to docs](restart_util_py_docs.md)

### `columns`

```
class SimpleEmbeddingGenerator:
    def columns():
        return {"c1": {"type": "int"}, "c2": {"type": "vector,4,float"}}
```

[↑ Back to docs](restart_util_py_docs.md)

### `common`

```
import numpy as np
from infinity.common import SparseVector

```

[↑ Back to docs](restart_util_py_docs.md)

### `compress`

```
                index.IndexType.BMP,
                {"block_size": "8", "compress_type": "compress"},
            ),
```

[↑ Back to docs](restart_util_py_docs.md)

### `compress_type`

```
                index.IndexType.BMP,
                {"block_size": "8", "compress_type": "compress"},
            ),
```

[↑ Back to docs](restart_util_py_docs.md)

### `content`

```
            "id": {"type": "varchar"},
            "content": {"type": "varchar"},
            "dense_vec": {"type": "vector, 1024, float"},
```

[↑ Back to docs](restart_util_py_docs.md)

### `convert_sparse`

```
        def gen(insert_n: int):
            def convert_sparse(sparse_data: dict[str, float]):
                indices = []
```

[↑ Back to docs](restart_util_py_docs.md)

### `csv`

```
from infinity import index
import csv
import json
```

[↑ Back to docs](restart_util_py_docs.md)


## D

### `data`

```

    def gen_factory(data_path: str):
        # check data_path is jsonl file
```

[↑ Back to docs](restart_util_py_docs.md)

### `data_path`

```

    def gen_factory(data_path: str):
        # check data_path is jsonl file
```

[↑ Back to docs](restart_util_py_docs.md)

### `date`

```
            "title": {"type": "varchar"},
            "date": {"type": "varchar"},
            "body": {"type": "varchar"},
```

[↑ Back to docs](restart_util_py_docs.md)

### `def`

```
class SimpleEmbeddingGenerator:
    def columns():
        return {"c1": {"type": "int"}, "c2": {"type": "vector,4,float"}}
```

[↑ Back to docs](restart_util_py_docs.md)

### `delimiter`

```
                f = open(enwiki_path, "r")
                reader = csv.reader(f, delimiter="\t")
                for row in reader:
```

[↑ Back to docs](restart_util_py_docs.md)

### `dense_vec`

```
            "content": {"type": "varchar"},
            "dense_vec": {"type": "vector, 1024, float"},
            "sparse_vec": {"type": "sparse,25000...
```

[↑ Back to docs](restart_util_py_docs.md)

### `dict`

```
        def gen(insert_n: int):
            def convert_sparse(sparse_data: dict[str, float]):
                indices = []
```

[↑ Back to docs](restart_util_py_docs.md)

### `dim`

```
                        break
                    dim = int.from_bytes(buf, byteorder="little")
                    assert dim == 128
```

[↑ Back to docs](restart_util_py_docs.md)

### `dtype`

```
                    buf = f.read(128 * 4)
                    vec = np.frombuffer(buf, dtype=np.float32).tolist()
                    yield [vec]
```

[↑ Back to docs](restart_util_py_docs.md)


## E

### `EnwikiGenerator`

```

class EnwikiGenerator:
    def columns():
```

[↑ Back to docs](restart_util_py_docs.md)

### `ef_construction`

```
                index.IndexType.Hnsw,
                {"M": "16", "ef_construction": "20", "metric": "l2"},
            )
```

[↑ Back to docs](restart_util_py_docs.md)

### `else`

```
                    yield [i, "abcdefghijklmnopqrstuvwxyzabcdefghijklmnopqrstuvwxyz"]
                else:
                    yield [i, "test"]
```

[↑ Back to docs](restart_util_py_docs.md)

### `encode`

```
                {
                    "encode": "lvq",
                    "m": "16",
```

[↑ Back to docs](restart_util_py_docs.md)

### `endswith`

```
    def gen_factory(enwiki_path: str):
        if not enwiki_path.endswith(".csv"):
            raise ValueError("enwiki_path should be csv file")
```

[↑ Back to docs](restart_util_py_docs.md)

### `enwiki_path`

```

    def gen_factory(enwiki_path: str):
        if not enwiki_path.endswith(".csv"):
```

[↑ Back to docs](restart_util_py_docs.md)

### `exists`

```
        filepath = "test/data/jsonl/test_table_gen.jsonl"
        if os.path.exists(filepath):
            return filepath
```

[↑ Back to docs](restart_util_py_docs.md)


## F

### `FullText`

```
    def index():
        return [index.IndexInfo("c2", index.IndexType.FullText)]

```

[↑ Back to docs](restart_util_py_docs.md)

### `file`

```
        if not enwiki_path.endswith(".csv"):
            raise ValueError("enwiki_path should be csv file")

```

[↑ Back to docs](restart_util_py_docs.md)

### `filepath`

```
    def import_file() -> str:
        base_filepath = "test/data/jsonl/test_table.jsonl"
        filepath = "test/data/jsonl/test_table_gen.jsonl"
```

[↑ Back to docs](restart_util_py_docs.md)

### `float`

```
    def columns():
        return {"c1": {"type": "int"}, "c2": {"type": "vector,4,float"}}

```

[↑ Back to docs](restart_util_py_docs.md)

### `float32`

```
                    buf = f.read(128 * 4)
                    vec = np.frombuffer(buf, dtype=np.float32).tolist()
                    yield [vec]
```

[↑ Back to docs](restart_util_py_docs.md)

### `for`

```
        def gen(insert: int):
            for i in range(insert):
                yield [i, [0.1, 0.2, 0.3, 0.4]]
```

[↑ Back to docs](restart_util_py_docs.md)

### `from`

```
import os
from infinity import index
import csv
```

[↑ Back to docs](restart_util_py_docs.md)

### `from_bytes`

```
                        break
                    dim = int.from_bytes(buf, byteorder="little")
                    assert dim == 128
```

[↑ Back to docs](restart_util_py_docs.md)

### `frombuffer`

```
                    buf = f.read(128 * 4)
                    vec = np.frombuffer(buf, dtype=np.float32).tolist()
                    yield [vec]
```

[↑ Back to docs](restart_util_py_docs.md)

### `fvecs`

```
    def gen_factory(sift_path: str):
        if not sift_path.endswith(".fvecs"):
            raise ValueError("sift_path should be fvecs file")
```

[↑ Back to docs](restart_util_py_docs.md)


## G

### `gen`

```

    def gen_factory():
        def gen(insert: int):
```

[↑ Back to docs](restart_util_py_docs.md)

### `gen_factory`

```

    def gen_factory():
        def gen(insert: int):
```

[↑ Back to docs](restart_util_py_docs.md)


## H

### `Hnsw`

```
                "c2",
                index.IndexType.Hnsw,
                {"M": "16", "ef_construction": "20", "metric": "l2"},
```

[↑ Back to docs](restart_util_py_docs.md)


## I

### `IndexInfo`

```
        return [
            index.IndexInfo(
                "c2",
```

[↑ Back to docs](restart_util_py_docs.md)

### `IndexType`

```
                "c2",
                index.IndexType.Hnsw,
                {"M": "16", "ef_construction": "20", "metric": "l2"},
```

[↑ Back to docs](restart_util_py_docs.md)

### `import`

```
import os
from infinity import index
```

[↑ Back to docs](restart_util_py_docs.md)

### `import_file`

```

    def import_file() -> str:
        base_filepath = "test/data/jsonl/test_table.jsonl"
```

[↑ Back to docs](restart_util_py_docs.md)

### `import_size`

```

    def import_size() -> int:
        return 1000
```

[↑ Back to docs](restart_util_py_docs.md)

### `index`

```
import os
from infinity import index
import csv
```

[↑ Back to docs](restart_util_py_docs.md)

### `indices`

```
            def convert_sparse(sparse_data: dict[str, float]):
                indices = []
                values = []
```

[↑ Back to docs](restart_util_py_docs.md)

### `infinity`

```
import os
from infinity import index
import csv
```

[↑ Back to docs](restart_util_py_docs.md)

### `insert`

```
    def gen_factory():
        def gen(insert: int):
            for i in range(insert):
```

[↑ Back to docs](restart_util_py_docs.md)

### `insert_n`

```

        def gen(insert_n: int):
            i = 0
```

[↑ Back to docs](restart_util_py_docs.md)

### `int`

```
    def columns():
        return {"c1": {"type": "int"}, "c2": {"type": "vector,4,float"}}

```

[↑ Back to docs](restart_util_py_docs.md)

### `items`

```
                values = []
                for k, v in sparse_data.items():
                    indices.append(int(k))
```

[↑ Back to docs](restart_util_py_docs.md)


## J

### `json`

```
import csv
import json
import numpy as np
```

[↑ Back to docs](restart_util_py_docs.md)

### `jsonl`

```
    def gen_factory(data_path: str):
        # check data_path is jsonl file
        if not data_path.endswith(".jsonl"):
```

[↑ Back to docs](restart_util_py_docs.md)


## L

### `LChYDataGenerato`

```

class LChYDataGenerato:
    def columns():
```

[↑ Back to docs](restart_util_py_docs.md)

### `len`

```
                    buf = f.read(4)
                    if len(buf) == 0:
                        break
```

[↑ Back to docs](restart_util_py_docs.md)

### `line`

```
                f = open(data_path, "r")
                for line in f:
                    data = json.loads(line)
```

[↑ Back to docs](restart_util_py_docs.md)

### `little`

```
                        break
                    dim = int.from_bytes(buf, byteorder="little")
                    assert dim == 128
```

[↑ Back to docs](restart_util_py_docs.md)

### `loads`

```
                for line in f:
                    data = json.loads(line)

```

[↑ Back to docs](restart_util_py_docs.md)

### `lvq`

```
                {
                    "encode": "lvq",
                    "m": "16",
```

[↑ Back to docs](restart_util_py_docs.md)


## M

### `makedirs`

```
        if not os.path.exists("test/data/jsonl"):
            os.makedirs("test/data/jsonl")
        with open(base_filepath, "r") as base_file:
```

[↑ Back to docs](restart_util_py_docs.md)

### `metric`

```
                index.IndexType.Hnsw,
                {"M": "16", "ef_construction": "20", "metric": "l2"},
            )
```

[↑ Back to docs](restart_util_py_docs.md)


## N

### `new_file`

```

        with open(filepath, "w") as new_file:
            for _ in range(100):
```

[↑ Back to docs](restart_util_py_docs.md)

### `not`

```
    def gen_factory(enwiki_path: str):
        if not enwiki_path.endswith(".csv"):
            raise ValueError("enwiki_path should be csv file")
```

[↑ Back to docs](restart_util_py_docs.md)

### `numpy`

```
import json
import numpy as np
from infinity.common import SparseVector
```

[↑ Back to docs](restart_util_py_docs.md)


## O

### `open`

```
            while i < insert_n:
                f = open(enwiki_path, "r")
                reader = csv.reader(f, delimiter="\t")
```

[↑ Back to docs](restart_util_py_docs.md)


## P

### `pass`

```
if __name__ == "__main__":
    pass

```

[↑ Back to docs](restart_util_py_docs.md)

### `path`

```

    def gen_factory(enwiki_path: str):
        if not enwiki_path.endswith(".csv"):
```

[↑ Back to docs](restart_util_py_docs.md)


## R

### `raise`

```
        if not enwiki_path.endswith(".csv"):
            raise ValueError("enwiki_path should be csv file")

```

[↑ Back to docs](restart_util_py_docs.md)

### `range`

```
        def gen(insert: int):
            for i in range(insert):
                yield [i, [0.1, 0.2, 0.3, 0.4]]
```

[↑ Back to docs](restart_util_py_docs.md)

### `read`

```
                f = open(enwiki_path, "r")
                reader = csv.reader(f, delimiter="\t")
                for row in reader:
```

[↑ Back to docs](restart_util_py_docs.md)

### `reader`

```
                f = open(enwiki_path, "r")
                reader = csv.reader(f, delimiter="\t")
                for row in reader:
```

[↑ Back to docs](restart_util_py_docs.md)

### `readlines`

```
        with open(base_filepath, "r") as base_file:
            base_data = base_file.readlines()

```

[↑ Back to docs](restart_util_py_docs.md)

### `return`

```
    def columns():
        return {"c1": {"type": "int"}, "c2": {"type": "vector,4,float"}}

```

[↑ Back to docs](restart_util_py_docs.md)

### `row`

```
                reader = csv.reader(f, delimiter="\t")
                for row in reader:
                    title = row[0]
```

[↑ Back to docs](restart_util_py_docs.md)


## S

### `SiftGenerator`

```

class SiftGenerator:
    def columns():
```

[↑ Back to docs](restart_util_py_docs.md)

### `SimpleEmbeddingGenerator`

```

class SimpleEmbeddingGenerator:
    def columns():
```

[↑ Back to docs](restart_util_py_docs.md)

### `SimpleTensorGenerator`

```

class SimpleTensorGenerator:
    def columns():
```

[↑ Back to docs](restart_util_py_docs.md)

### `SimpleVarcharGenerator`

```

class SimpleVarcharGenerator:
    def columns():
```

[↑ Back to docs](restart_util_py_docs.md)

### `SparseVector`

```
import numpy as np
from infinity.common import SparseVector

```

[↑ Back to docs](restart_util_py_docs.md)

### `should`

```
        if not enwiki_path.endswith(".csv"):
            raise ValueError("enwiki_path should be csv file")

```

[↑ Back to docs](restart_util_py_docs.md)

### `sift_path`

```

    def gen_factory(sift_path: str):
        if not sift_path.endswith(".fvecs"):
```

[↑ Back to docs](restart_util_py_docs.md)

### `sparse`

```
            "dense_vec": {"type": "vector, 1024, float"},
            "sparse_vec": {"type": "sparse,250002,float,int"},
        }
```

[↑ Back to docs](restart_util_py_docs.md)

### `sparse_data`

```
        def gen(insert_n: int):
            def convert_sparse(sparse_data: dict[str, float]):
                indices = []
```

[↑ Back to docs](restart_util_py_docs.md)

### `sparse_vec`

```
            "dense_vec": {"type": "vector, 1024, float"},
            "sparse_vec": {"type": "sparse,250002,float,int"},
        }
```

[↑ Back to docs](restart_util_py_docs.md)

### `str`

```
                index.IndexType.Hnsw,
                {"M": "16", "ef_construction": "20", "metric": "l2"},
            )
```

[↑ Back to docs](restart_util_py_docs.md)


## T

### `tensor`

```
    def columns():
        return {"c1": {"type": "int"}, "c2": {"type": "tensor,4,float"}}

```

[↑ Back to docs](restart_util_py_docs.md)

### `test`

```
                else:
                    yield [i, "test"]

```

[↑ Back to docs](restart_util_py_docs.md)

### `test_table`

```
    def import_file() -> str:
        base_filepath = "test/data/jsonl/test_table.jsonl"
        filepath = "test/data/jsonl/test_table_gen.jsonl"
```

[↑ Back to docs](restart_util_py_docs.md)

### `test_table_gen`

```
        base_filepath = "test/data/jsonl/test_table.jsonl"
        filepath = "test/data/jsonl/test_table_gen.jsonl"
        if os.path.exists(filepat...
```

[↑ Back to docs](restart_util_py_docs.md)

### `title`

```
        return {
            "title": {"type": "varchar"},
            "date": {"type": "varchar"},
```

[↑ Back to docs](restart_util_py_docs.md)

### `tolist`

```
                    buf = f.read(128 * 4)
                    vec = np.frombuffer(buf, dtype=np.float32).tolist()
                    yield [vec]
```

[↑ Back to docs](restart_util_py_docs.md)

### `type`

```
    def columns():
        return {"c1": {"type": "int"}, "c2": {"type": "vector,4,float"}}

```

[↑ Back to docs](restart_util_py_docs.md)


## V

### `ValueError`

```
        if not enwiki_path.endswith(".csv"):
            raise ValueError("enwiki_path should be csv file")

```

[↑ Back to docs](restart_util_py_docs.md)

### `values`

```
                indices = []
                values = []
                for k, v in sparse_data.items():
```

[↑ Back to docs](restart_util_py_docs.md)

### `varchar`

```
    def columns():
        return {"c1": {"type": "int"}, "c2": {"type": "varchar"}}

```

[↑ Back to docs](restart_util_py_docs.md)

### `vec`

```
    def columns():
        return {"c1": {"type": "int"}, "c2": {"type": "vector,4,float"}}

```

[↑ Back to docs](restart_util_py_docs.md)

### `vector`

```
    def columns():
        return {"c1": {"type": "int"}, "c2": {"type": "vector,4,float"}}

```

[↑ Back to docs](restart_util_py_docs.md)


## W

### `while`

```
            i = 0
            while i < insert_n:
                f = open(enwiki_path, "r")
```

[↑ Back to docs](restart_util_py_docs.md)

### `with`

```
    def gen_factory(enwiki_path: str):
        if not enwiki_path.endswith(".csv"):
            raise ValueError("enwiki_path should be csv file")
```

[↑ Back to docs](restart_util_py_docs.md)

### `writelines`

```
            for _ in range(100):
                new_file.writelines(base_data)

```

[↑ Back to docs](restart_util_py_docs.md)


## Y

### `yield`

```
            for i in range(insert):
                yield [i, [0.1, 0.2, 0.3, 0.4]]

```

[↑ Back to docs](restart_util_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
