# Keywords Index: alter_table.py

**Source:** `example/alter_table.py`
**Total Keywords:** 47

---


## A

### `add_columns`

```

res = table_obj.add_columns({"c4": {"type": "varchar", "default": "tttt"}})
assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](alter_table_py_docs.md)

### `assert`

```
)
assert res.error_code == ErrorCode.OK

```

[↑ Back to docs](alter_table_py_docs.md)


## C

### `ConflictType`

```
# from common import common_values
from infinity.common import ConflictType
import pathlib
```

[↑ Back to docs](alter_table_py_docs.md)

### `common`

```
import time
# from common import common_values
from infinity.common import ConflictType
```

[↑ Back to docs](alter_table_py_docs.md)

### `common_values`

```
import time
# from common import common_values
from infinity.common import ConflictType
```

[↑ Back to docs](alter_table_py_docs.md)

### `connect`

```
table_name = "test_alter2"
infinity_obj = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))
db_obj = infinity_obj.get_database("def...
```

[↑ Back to docs](alter_table_py_docs.md)

### `create_index`

```
)
res = table_obj.create_index(
    "index1", index.IndexInfo("c3", index.IndexType.FullText)
```

[↑ Back to docs](alter_table_py_docs.md)

### `create_table`

```
db_obj.drop_table(table_name, ConflictType.Ignore)
table_obj = db_obj.create_table(
    table_name,
```

[↑ Back to docs](alter_table_py_docs.md)


## D

### `db_obj`

```
infinity_obj = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))
db_obj = infinity_obj.get_database("default_db")
db_obj.drop_table...
```

[↑ Back to docs](alter_table_py_docs.md)

### `default`

```
infinity_obj = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))
db_obj = infinity_obj.get_database("default_db")
db_obj.drop_table...
```

[↑ Back to docs](alter_table_py_docs.md)

### `default_db`

```
infinity_obj = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))
db_obj = infinity_obj.get_database("default_db")
db_obj.drop_table...
```

[↑ Back to docs](alter_table_py_docs.md)

### `drop_columns`

```

res = table_obj.drop_columns(["c2"])
assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](alter_table_py_docs.md)

### `drop_table`

```
db_obj = infinity_obj.get_database("default_db")
db_obj.drop_table(table_name, ConflictType.Ignore)
table_obj = db_obj.create_table(
```

[↑ Back to docs](alter_table_py_docs.md)


## E

### `ErrorCode`

```
import pathlib
from infinity.errors import ErrorCode

```

[↑ Back to docs](alter_table_py_docs.md)

### `ExplainType`

```
import infinity
from infinity.table import ExplainType
from infinity import index
```

[↑ Back to docs](alter_table_py_docs.md)

### `error_code`

```
)
assert res.error_code == ErrorCode.OK

```

[↑ Back to docs](alter_table_py_docs.md)

### `errors`

```
import pathlib
from infinity.errors import ErrorCode

```

[↑ Back to docs](alter_table_py_docs.md)


## F

### `FullText`

```
res = table_obj.create_index(
    "index1", index.IndexInfo("c3", index.IndexType.FullText)
)
```

[↑ Back to docs](alter_table_py_docs.md)

### `float`

```

res = table_obj.add_columns({"c2": {"type": "float", "default": 0.0}})
assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](alter_table_py_docs.md)

### `flush_data`

```

infinity_obj.flush_data()

```

[↑ Back to docs](alter_table_py_docs.md)

### `from`

```
import infinity
from infinity.table import ExplainType
from infinity import index
```

[↑ Back to docs](alter_table_py_docs.md)


## G

### `get_database`

```
infinity_obj = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))
db_obj = infinity_obj.get_database("default_db")
db_obj.drop_table...
```

[↑ Back to docs](alter_table_py_docs.md)


## I

### `Ignore`

```
db_obj = infinity_obj.get_database("default_db")
db_obj.drop_table(table_name, ConflictType.Ignore)
table_obj = db_obj.create_table(
```

[↑ Back to docs](alter_table_py_docs.md)

### `IndexInfo`

```
res = table_obj.create_index(
    "index1", index.IndexInfo("c3", index.IndexType.FullText)
)
```

[↑ Back to docs](alter_table_py_docs.md)

### `IndexType`

```
res = table_obj.create_index(
    "index1", index.IndexInfo("c3", index.IndexType.FullText)
)
```

[↑ Back to docs](alter_table_py_docs.md)

### `import`

```
import infinity
from infinity.table import ExplainType
```

[↑ Back to docs](alter_table_py_docs.md)

### `index`

```
from infinity.table import ExplainType
from infinity import index
import sys
```

[↑ Back to docs](alter_table_py_docs.md)

### `index1`

```
res = table_obj.create_index(
    "index1", index.IndexInfo("c3", index.IndexType.FullText)
)
```

[↑ Back to docs](alter_table_py_docs.md)

### `infinity`

```
import infinity
from infinity.table import ExplainType
```

[↑ Back to docs](alter_table_py_docs.md)

### `infinity_obj`

```
table_name = "test_alter2"
infinity_obj = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))
db_obj = infinity_obj.get_database("def...
```

[↑ Back to docs](alter_table_py_docs.md)

### `insert`

```

table_obj.insert([{"c1": 1, "c2": 2, "c3": "test"}])

```

[↑ Back to docs](alter_table_py_docs.md)

### `int`

```
    {
        "c1": {"type": "int"},
        "c2": {"type": "int"},
```

[↑ Back to docs](alter_table_py_docs.md)


## N

### `NetworkAddress`

```
table_name = "test_alter2"
infinity_obj = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))
db_obj = infinity_obj.get_database("def...
```

[↑ Back to docs](alter_table_py_docs.md)


## P

### `pathlib`

```
from infinity.common import ConflictType
import pathlib
from infinity.errors import ErrorCode
```

[↑ Back to docs](alter_table_py_docs.md)


## R

### `res`

```
table_name = "test_alter2"
infinity_obj = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))
db_obj = infinity_obj.get_database("def...
```

[↑ Back to docs](alter_table_py_docs.md)


## S

### `sys`

```
from infinity import index
import sys
import os
```

[↑ Back to docs](alter_table_py_docs.md)


## T

### `table`

```
import infinity
from infinity.table import ExplainType
from infinity import index
```

[↑ Back to docs](alter_table_py_docs.md)

### `table_name`

```

table_name = "test_alter2"
infinity_obj = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))
```

[↑ Back to docs](alter_table_py_docs.md)

### `table_obj`

```
db_obj.drop_table(table_name, ConflictType.Ignore)
table_obj = db_obj.create_table(
    table_name,
```

[↑ Back to docs](alter_table_py_docs.md)

### `test`

```

table_name = "test_alter2"
infinity_obj = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))
```

[↑ Back to docs](alter_table_py_docs.md)

### `test2`

```

table_obj.insert([{"c1": 2, "c3": "test2", "c4": "tttt2", "c2": 1.0}])

```

[↑ Back to docs](alter_table_py_docs.md)

### `test_alter2`

```

table_name = "test_alter2"
infinity_obj = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))
```

[↑ Back to docs](alter_table_py_docs.md)

### `time`

```
import os
import time
# from common import common_values
```

[↑ Back to docs](alter_table_py_docs.md)

### `tttt`

```

res = table_obj.add_columns({"c4": {"type": "varchar", "default": "tttt"}})
assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](alter_table_py_docs.md)

### `tttt2`

```

table_obj.insert([{"c1": 2, "c3": "test2", "c4": "tttt2", "c2": 1.0}])

```

[↑ Back to docs](alter_table_py_docs.md)

### `type`

```
    {
        "c1": {"type": "int"},
        "c2": {"type": "int"},
```

[↑ Back to docs](alter_table_py_docs.md)


## V

### `varchar`

```
        "c2": {"type": "int"},
        "c3": {"type": "varchar"},
    },
```

[↑ Back to docs](alter_table_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
