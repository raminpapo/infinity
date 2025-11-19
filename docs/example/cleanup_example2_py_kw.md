# Keywords Index: cleanup_example2.py

**Source:** `example/cleanup_example2.py`
**Total Keywords:** 79

---


## A

### `abcdefghijklmnopqrstuvwxyzabcdefghijklmnopqrstuvwxyz`

```
                if i % 2 == 0:
                    yield [i, "abcdefghijklmnopqrstuvwxyzabcdefghijklmnopqrstuvwxyz"]
                else:
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `assert`

```
count_star = data_dict["count(star)"][0]
assert count_star == insert_n

```

[↑ Back to docs](cleanup_example2_py_docs.md)


## C

### `ConflictType`

```
# from common import common_values
from infinity.common import ConflictType
import pathlib
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `class`

```

class SimpleEmbeddingGenerator:
    def columns():
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `cleanup`

```

config = "test/data/config/restart_test/test_cleanup/1.toml"
data_dir = "/var/infinity/data"
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `columns`

```
class SimpleEmbeddingGenerator:
    def columns():
        return {"c1": {"type": "int"}, "c2": {"type": "vector,4,float"}}
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `common`

```
import time
# from common import common_values
from infinity.common import ConflictType
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `common_values`

```
import time
# from common import common_values
from infinity.common import ConflictType
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `config`

```

config = "test/data/config/restart_test/test_cleanup/1.toml"
data_dir = "/var/infinity/data"
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `connect`

```

infinity_obj = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))

```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `count`

```
table_obj = db_obj.get_table(table_name)
data_dict, _, _ = table_obj.output(["count(*)"]).to_result()
count_star = data_dict["count(star)"][0]
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `count_star`

```
data_dict, _, _ = table_obj.output(["count(*)"]).to_result()
count_star = data_dict["count(star)"][0]
assert count_star == insert_n
```

[↑ Back to docs](cleanup_example2_py_docs.md)


## D

### `data`

```

config = "test/data/config/restart_test/test_cleanup/1.toml"
data_dir = "/var/infinity/data"
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `data_dict`

```
table_obj = db_obj.get_table(table_name)
data_dict, _, _ = table_obj.output(["count(*)"]).to_result()
count_star = data_dict["count(star)"][0]
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `data_dir`

```
config = "test/data/config/restart_test/test_cleanup/1.toml"
data_dir = "/var/infinity/data"
table_name = "test_cleanup_index"
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `data_gen_factory`

```
indexes = SimpleEmbeddingGenerator.index()
data_gen_factory = SimpleEmbeddingGenerator.gen_factory()
columns = SimpleEmbeddingGenerator.columns()
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `db_obj`

```

db_obj = infinity_obj.get_database("default_db")
table_obj = db_obj.get_table(table_name)
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `def`

```
class SimpleEmbeddingGenerator:
    def columns():
        return {"c1": {"type": "int"}, "c2": {"type": "vector,4,float"}}
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `default_db`

```

db_obj = infinity_obj.get_database("default_db")
table_obj = db_obj.get_table(table_name)
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `drop_table`

```

db_obj.drop_table(table_name, ConflictType.Error)

```

[↑ Back to docs](cleanup_example2_py_docs.md)


## E

### `Error`

```
import pathlib
from infinity.errors import ErrorCode

```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `ErrorCode`

```
import pathlib
from infinity.errors import ErrorCode

```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `ExplainType`

```
import infinity
from infinity.table import ExplainType
from infinity import index
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `ef_construction`

```
                index.IndexType.Hnsw,
                {"M": "16", "ef_construction": "20", "metric": "l2"},
            )
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `else`

```
                    yield [i, "abcdefghijklmnopqrstuvwxyzabcdefghijklmnopqrstuvwxyz"]
                else:
                    yield [i, "test"]
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `errors`

```
import pathlib
from infinity.errors import ErrorCode

```

[↑ Back to docs](cleanup_example2_py_docs.md)


## F

### `FullText`

```
    def index():
        return [index.IndexInfo("c2", index.IndexType.FullText)]

```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `float`

```
    def columns():
        return {"c1": {"type": "int"}, "c2": {"type": "vector,4,float"}}

```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `for`

```
        def gen(insert: int):
            for i in range(insert):
                yield [i, [0.1, 0.2, 0.3, 0.4]]
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `from`

```
import infinity
from infinity.table import ExplainType
from infinity import index
```

[↑ Back to docs](cleanup_example2_py_docs.md)


## G

### `gen`

```

    def gen_factory():
        def gen(insert: int):
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `gen_factory`

```

    def gen_factory():
        def gen(insert: int):
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `get_database`

```

db_obj = infinity_obj.get_database("default_db")
table_obj = db_obj.get_table(table_name)
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `get_table`

```
db_obj = infinity_obj.get_database("default_db")
table_obj = db_obj.get_table(table_name)
data_dict, _, _ = table_obj.output(["count(*)"]).to_result()
```

[↑ Back to docs](cleanup_example2_py_docs.md)


## H

### `Hnsw`

```
                "c2",
                index.IndexType.Hnsw,
                {"M": "16", "ef_construction": "20", "metric": "l2"},
```

[↑ Back to docs](cleanup_example2_py_docs.md)


## I

### `IndexInfo`

```
        return [
            index.IndexInfo(
                "c2",
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `IndexType`

```
                "c2",
                index.IndexType.Hnsw,
                {"M": "16", "ef_construction": "20", "metric": "l2"},
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `idx0`

```
table_name = "test_cleanup_index"
index_name = "idx0"
index_name2 = "idx1"
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `idx1`

```
index_name = "idx0"
index_name2 = "idx1"
table_id = 0
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `import`

```
import infinity
from infinity.table import ExplainType
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `index`

```
from infinity.table import ExplainType
from infinity import index
import sys
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `index2_id`

```
index_id = 1
index2_id = 2

```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `index_id`

```
table_id = 0
index_id = 1
index2_id = 2
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `index_name`

```
table_name = "test_cleanup_index"
index_name = "idx0"
index_name2 = "idx1"
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `index_name2`

```
index_name = "idx0"
index_name2 = "idx1"
table_id = 0
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `indexes`

```

indexes = SimpleEmbeddingGenerator.index()
data_gen_factory = SimpleEmbeddingGenerator.gen_factory()
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `infinity`

```
import infinity
from infinity.table import ExplainType
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `infinity_obj`

```

infinity_obj = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))

```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `insert`

```
    def gen_factory():
        def gen(insert: int):
            for i in range(insert):
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `insert_n`

```

insert_n = 100

```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `int`

```
    def columns():
        return {"c1": {"type": "int"}, "c2": {"type": "vector,4,float"}}

```

[↑ Back to docs](cleanup_example2_py_docs.md)


## M

### `metric`

```
                index.IndexType.Hnsw,
                {"M": "16", "ef_construction": "20", "metric": "l2"},
            )
```

[↑ Back to docs](cleanup_example2_py_docs.md)


## N

### `NetworkAddress`

```

infinity_obj = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))

```

[↑ Back to docs](cleanup_example2_py_docs.md)


## O

### `output`

```
table_obj = db_obj.get_table(table_name)
data_dict, _, _ = table_obj.output(["count(*)"]).to_result()
count_star = data_dict["count(star)"][0]
```

[↑ Back to docs](cleanup_example2_py_docs.md)


## P

### `pathlib`

```
from infinity.common import ConflictType
import pathlib
from infinity.errors import ErrorCode
```

[↑ Back to docs](cleanup_example2_py_docs.md)


## R

### `range`

```
        def gen(insert: int):
            for i in range(insert):
                yield [i, [0.1, 0.2, 0.3, 0.4]]
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `restart_test`

```

config = "test/data/config/restart_test/test_cleanup/1.toml"
data_dir = "/var/infinity/data"
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `return`

```
    def columns():
        return {"c1": {"type": "int"}, "c2": {"type": "vector,4,float"}}

```

[↑ Back to docs](cleanup_example2_py_docs.md)


## S

### `SimpleEmbeddingGenerator`

```

class SimpleEmbeddingGenerator:
    def columns():
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `SimpleTensorGenerator`

```

class SimpleTensorGenerator:
    def columns():
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `SimpleVarcharGenerator`

```

class SimpleVarcharGenerator:
    def columns():
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `star`

```

config = "test/data/config/restart_test/test_cleanup/1.toml"
data_dir = "/var/infinity/data"
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `sys`

```
from infinity import index
import sys
import os
```

[↑ Back to docs](cleanup_example2_py_docs.md)


## T

### `table`

```
import infinity
from infinity.table import ExplainType
from infinity import index
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `table_id`

```
index_name2 = "idx1"
table_id = 0
index_id = 1
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `table_name`

```
data_dir = "/var/infinity/data"
table_name = "test_cleanup_index"
index_name = "idx0"
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `table_obj`

```
db_obj = infinity_obj.get_database("default_db")
table_obj = db_obj.get_table(table_name)
data_dict, _, _ = table_obj.output(["count(*)"]).to_result()
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `tensor`

```
    def columns():
        return {"c1": {"type": "int"}, "c2": {"type": "tensor,4,float"}}

```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `test`

```
                else:
                    yield [i, "test"]

```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `test_cleanup`

```

config = "test/data/config/restart_test/test_cleanup/1.toml"
data_dir = "/var/infinity/data"
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `test_cleanup_index`

```
data_dir = "/var/infinity/data"
table_name = "test_cleanup_index"
index_name = "idx0"
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `time`

```
import os
import time
# from common import common_values
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `to_result`

```
table_obj = db_obj.get_table(table_name)
data_dict, _, _ = table_obj.output(["count(*)"]).to_result()
count_star = data_dict["count(star)"][0]
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `toml`

```

config = "test/data/config/restart_test/test_cleanup/1.toml"
data_dir = "/var/infinity/data"
```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `type`

```
    def columns():
        return {"c1": {"type": "int"}, "c2": {"type": "vector,4,float"}}

```

[↑ Back to docs](cleanup_example2_py_docs.md)


## V

### `var`

```
    def columns():
        return {"c1": {"type": "int"}, "c2": {"type": "varchar"}}

```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `varchar`

```
    def columns():
        return {"c1": {"type": "int"}, "c2": {"type": "varchar"}}

```

[↑ Back to docs](cleanup_example2_py_docs.md)

### `vector`

```
    def columns():
        return {"c1": {"type": "int"}, "c2": {"type": "vector,4,float"}}

```

[↑ Back to docs](cleanup_example2_py_docs.md)


## Y

### `yield`

```
            for i in range(insert):
                yield [i, [0.1, 0.2, 0.3, 0.4]]

```

[↑ Back to docs](cleanup_example2_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
