# Keywords Index: cleanup_example3.py

**Source:** `example/cleanup_example3.py`
**Total Keywords:** 76

---


## A

### `America`

```

res = table_obj.output(["*"]).match_text("body^5", "America", 3).to_pl()

```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `abs_import_file`

```
import_file = "test/data/csv/enwiki_9.csv"
abs_import_file = os.path.abspath(import_file)

```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `abspath`

```
import_file = "test/data/csv/enwiki_9.csv"
abs_import_file = os.path.abspath(import_file)

```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `append`

```
for dir in dropped_index_dirs_gen:
    dropped_index_dirs.append(dir)

```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `assert`

```
)
assert res.error_code == ErrorCode.OK

```

[↑ Back to docs](cleanup_example3_py_docs.md)


## B

### `body`

```
table_name = "test_invalid_fulltext_cache2"
index_name = "body_index"

```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `body_index`

```
table_name = "test_invalid_fulltext_cache2"
index_name = "body_index"

```

[↑ Back to docs](cleanup_example3_py_docs.md)


## C

### `ConflictType`

```
# from common import common_values
from infinity.common import ConflictType
import pathlib
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `cleanup`

```
infinity_obj.flush_data()
infinity_obj.cleanup()
time.sleep(1)
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `common`

```
import time
# from common import common_values
from infinity.common import ConflictType
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `common_values`

```
import time
# from common import common_values
from infinity.common import ConflictType
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `compaction`

```

# compaction need 4 segment in default config
for i in range(4):
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `config`

```

# compaction need 4 segment in default config
for i in range(4):
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `connect`

```

infinity_obj = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))

```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `create_index`

```
)
res = table_obj.create_index(
    index_name, index.IndexInfo("body", index.IndexType.FullText)
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `create_table`

```
db_obj.drop_table(table_name, ConflictType.Ignore)
table_obj = db_obj.create_table(
    table_name,
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `csv`

```
data_dir = "/var/infinity/data"
import_file = "test/data/csv/enwiki_9.csv"
abs_import_file = os.path.abspath(import_file)
```

[↑ Back to docs](cleanup_example3_py_docs.md)


## D

### `data`

```

data_dir = "/var/infinity/data"
import_file = "test/data/csv/enwiki_9.csv"
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `data_dir`

```

data_dir = "/var/infinity/data"
import_file = "test/data/csv/enwiki_9.csv"
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `db_obj`

```

db_obj = infinity_obj.get_database("default_db")
db_obj.drop_table(table_name, ConflictType.Ignore)
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `default`

```

db_obj = infinity_obj.get_database("default_db")
db_obj.drop_table(table_name, ConflictType.Ignore)
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `default_db`

```

db_obj = infinity_obj.get_database("default_db")
db_obj.drop_table(table_name, ConflictType.Ignore)
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `delimiter`

```
for i in range(4):
    table_obj.import_data(abs_import_file, {"delimiter": "\t"})

```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `dir`

```

data_dir = "/var/infinity/data"
import_file = "test/data/csv/enwiki_9.csv"
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `docdate`

```
        "doctitle": {"type": "varchar"},
        "docdate": {"type": "varchar"},
        "body": {"type": "varchar"},
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `doctitle`

```
    {
        "doctitle": {"type": "varchar"},
        "docdate": {"type": "varchar"},
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `drop_table`

```
db_obj = infinity_obj.get_database("default_db")
db_obj.drop_table(table_name, ConflictType.Ignore)
table_obj = db_obj.create_table(
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `dropped_index_dirs`

```
index_id = 1
dropped_index_dirs = []
dropped_index_dirs_gen = pathlib.Path(data_dir).rglob(f"*idx_{index_id}*")
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `dropped_index_dirs_gen`

```
dropped_index_dirs = []
dropped_index_dirs_gen = pathlib.Path(data_dir).rglob(f"*idx_{index_id}*")
for dir in dropped_index_dirs_gen:
```

[↑ Back to docs](cleanup_example3_py_docs.md)


## E

### `Error`

```
import pathlib
from infinity.errors import ErrorCode

```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `ErrorCode`

```
import pathlib
from infinity.errors import ErrorCode

```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `ExplainType`

```
import infinity
from infinity.table import ExplainType
from infinity import index
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `enwiki_9`

```
data_dir = "/var/infinity/data"
import_file = "test/data/csv/enwiki_9.csv"
abs_import_file = os.path.abspath(import_file)
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `error_code`

```
)
assert res.error_code == ErrorCode.OK

```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `errors`

```
import pathlib
from infinity.errors import ErrorCode

```

[↑ Back to docs](cleanup_example3_py_docs.md)


## F

### `FullText`

```
res = table_obj.create_index(
    index_name, index.IndexInfo("body", index.IndexType.FullText)
)
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `flush_data`

```
time.sleep(3)
infinity_obj.flush_data()
infinity_obj.cleanup()
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `for`

```
# compaction need 4 segment in default config
for i in range(4):
    table_obj.import_data(abs_import_file, {"delimiter": "\t"})
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `from`

```
import infinity
from infinity.table import ExplainType
from infinity import index
```

[↑ Back to docs](cleanup_example3_py_docs.md)


## G

### `get_database`

```

db_obj = infinity_obj.get_database("default_db")
db_obj.drop_table(table_name, ConflictType.Ignore)
```

[↑ Back to docs](cleanup_example3_py_docs.md)


## I

### `Ignore`

```
db_obj = infinity_obj.get_database("default_db")
db_obj.drop_table(table_name, ConflictType.Ignore)
table_obj = db_obj.create_table(
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `IndexInfo`

```
res = table_obj.create_index(
    index_name, index.IndexInfo("body", index.IndexType.FullText)
)
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `IndexType`

```
res = table_obj.create_index(
    index_name, index.IndexInfo("body", index.IndexType.FullText)
)
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `idx_`

```
dropped_index_dirs = []
dropped_index_dirs_gen = pathlib.Path(data_dir).rglob(f"*idx_{index_id}*")
for dir in dropped_index_dirs_gen:
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `import`

```
import infinity
from infinity.table import ExplainType
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `import_data`

```
for i in range(4):
    table_obj.import_data(abs_import_file, {"delimiter": "\t"})

```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `import_file`

```
data_dir = "/var/infinity/data"
import_file = "test/data/csv/enwiki_9.csv"
abs_import_file = os.path.abspath(import_file)
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `index`

```
from infinity.table import ExplainType
from infinity import index
import sys
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `index_id`

```

index_id = 1
dropped_index_dirs = []
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `index_name`

```
table_name = "test_invalid_fulltext_cache2"
index_name = "body_index"

```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `infinity`

```
import infinity
from infinity.table import ExplainType
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `infinity_obj`

```

infinity_obj = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))

```

[↑ Back to docs](cleanup_example3_py_docs.md)


## M

### `match_text`

```

res = table_obj.output(["*"]).match_text("body^5", "America", 3).to_pl()

```

[↑ Back to docs](cleanup_example3_py_docs.md)


## N

### `NetworkAddress`

```

infinity_obj = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))

```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `need`

```

# compaction need 4 segment in default config
for i in range(4):
```

[↑ Back to docs](cleanup_example3_py_docs.md)


## O

### `output`

```

res = table_obj.output(["*"]).match_text("body^5", "America", 3).to_pl()

```

[↑ Back to docs](cleanup_example3_py_docs.md)


## P

### `Path`

```
dropped_index_dirs = []
dropped_index_dirs_gen = pathlib.Path(data_dir).rglob(f"*idx_{index_id}*")
for dir in dropped_index_dirs_gen:
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `path`

```
from infinity.common import ConflictType
import pathlib
from infinity.errors import ErrorCode
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `pathlib`

```
from infinity.common import ConflictType
import pathlib
from infinity.errors import ErrorCode
```

[↑ Back to docs](cleanup_example3_py_docs.md)


## R

### `range`

```
# compaction need 4 segment in default config
for i in range(4):
    table_obj.import_data(abs_import_file, {"delimiter": "\t"})
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `res`

```

infinity_obj = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))

```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `rglob`

```
dropped_index_dirs = []
dropped_index_dirs_gen = pathlib.Path(data_dir).rglob(f"*idx_{index_id}*")
for dir in dropped_index_dirs_gen:
```

[↑ Back to docs](cleanup_example3_py_docs.md)


## S

### `segment`

```

# compaction need 4 segment in default config
for i in range(4):
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `sleep`

```
# wait for compaction
time.sleep(3)
infinity_obj.flush_data()
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `sys`

```
from infinity import index
import sys
import os
```

[↑ Back to docs](cleanup_example3_py_docs.md)


## T

### `table`

```
import infinity
from infinity.table import ExplainType
from infinity import index
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `table_name`

```

table_name = "test_invalid_fulltext_cache2"
index_name = "body_index"
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `table_obj`

```
db_obj.drop_table(table_name, ConflictType.Ignore)
table_obj = db_obj.create_table(
    table_name,
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `test`

```

table_name = "test_invalid_fulltext_cache2"
index_name = "body_index"
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `test_invalid_fulltext_cache2`

```

table_name = "test_invalid_fulltext_cache2"
index_name = "body_index"
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `time`

```
import os
import time
# from common import common_values
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `to_pl`

```

res = table_obj.output(["*"]).match_text("body^5", "America", 3).to_pl()

```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `type`

```
    {
        "doctitle": {"type": "varchar"},
        "docdate": {"type": "varchar"},
```

[↑ Back to docs](cleanup_example3_py_docs.md)


## V

### `var`

```

data_dir = "/var/infinity/data"
import_file = "test/data/csv/enwiki_9.csv"
```

[↑ Back to docs](cleanup_example3_py_docs.md)

### `varchar`

```
    {
        "doctitle": {"type": "varchar"},
        "docdate": {"type": "varchar"},
```

[↑ Back to docs](cleanup_example3_py_docs.md)


## W

### `wait`

```

# wait for compaction
time.sleep(3)
```

[↑ Back to docs](cleanup_example3_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
