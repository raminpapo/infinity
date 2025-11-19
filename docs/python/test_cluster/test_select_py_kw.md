# Keywords Index: test_select.py

**Source:** `python/test_cluster/test_select.py`
**Total Keywords:** 70

---


## A

### `add_node`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_select_py_docs.md)

### `assert`

```
                 {"c1": 2, "c2": 2}, {"c1": 3, "c2": 3}])
            assert res.error_code == ErrorCode.OK

```

[↑ Back to docs](test_select_py_docs.md)

### `assert_frame_equal`

```
            res, extra_result = table_obj.output(["*"]).to_df()
            pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (-3, -2, -1, 0, 1, ...
```

[↑ Back to docs](test_select_py_docs.md)

### `astype`

```
                                                             'c2': (-3, -2, -1, 0, 1, 2, 3, -8, -7, -6, 7, 8, 9)})
                                   ...
```

[↑ Back to docs](test_select_py_docs.md)


## C

### `ConflictType`

```
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
from infinity.common import InfinityException
```

[↑ Back to docs](test_select_py_docs.md)

### `class`

```

class TestSelect:
    def test_select(self, cluster: InfinityCluster):
```

[↑ Back to docs](test_select_py_docs.md)

### `client`

```

            infinity1 = cluster.client("node1")
            infinity2 = cluster.client("node2")
```

[↑ Back to docs](test_select_py_docs.md)

### `cluster`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
```

[↑ Back to docs](test_select_py_docs.md)

### `common`

```
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
from infinity.common import InfinityException
```

[↑ Back to docs](test_select_py_docs.md)

### `common_values`

```
from infinity.errors import ErrorCode
import common_values

```

[↑ Back to docs](test_select_py_docs.md)

### `conf`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_select_py_docs.md)

### `constraints`

```
                "test_select", {
                    "c1": {"type": "int", "constraints": ["primary key", "not null"]},
                    "c2": {"ty...
```

[↑ Back to docs](test_select_py_docs.md)

### `create_table`

```
            db_obj.drop_table("test_select", ConflictType.Ignore)
            table_obj = db_obj.create_table(
                "test_select", {
```

[↑ Back to docs](test_select_py_docs.md)


## D

### `DataFrame`

```
            res, extra_result = table_obj.output(["*"]).to_df()
            pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (-3, -2, -1, 0, 1, ...
```

[↑ Back to docs](test_select_py_docs.md)

### `db_obj`

```

            db_obj = infinity1.get_database("default_db")

```

[↑ Back to docs](test_select_py_docs.md)

### `db_obj_2`

```
            time.sleep(1)
            db_obj_2 = infinity2.get_database("default_db")
            table_obj_2 = db_obj_2.get_table("test_select")
```

[↑ Back to docs](test_select_py_docs.md)

### `def`

```
class TestSelect:
    def test_select(self, cluster: InfinityCluster):
        with cluster:
```

[↑ Back to docs](test_select_py_docs.md)

### `default_db`

```

            db_obj = infinity1.get_database("default_db")

```

[↑ Back to docs](test_select_py_docs.md)

### `drop_table`

```

            db_obj.drop_table("test_select", ConflictType.Ignore)
            table_obj = db_obj.create_table(
```

[↑ Back to docs](test_select_py_docs.md)

### `dtype`

```
import os
from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_select_py_docs.md)


## E

### `Error`

```
from infinity.common import InfinityException
from infinity.errors import ErrorCode
import common_values
```

[↑ Back to docs](test_select_py_docs.md)

### `ErrorCode`

```
from infinity.common import InfinityException
from infinity.errors import ErrorCode
import common_values
```

[↑ Back to docs](test_select_py_docs.md)

### `error_code`

```
                 {"c1": 2, "c2": 2}, {"c1": 3, "c2": 3}])
            assert res.error_code == ErrorCode.OK

```

[↑ Back to docs](test_select_py_docs.md)

### `errors`

```
from infinity.common import InfinityException
from infinity.errors import ErrorCode
import common_values
```

[↑ Back to docs](test_select_py_docs.md)

### `extra_result`

```

            res, extra_result = table_obj.output(["*"]).to_df()
            pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (-3, -2, -1, 0, 1,...
```

[↑ Back to docs](test_select_py_docs.md)


## F

### `filter`

```
            res, extra_result = table_obj.output(
                ["c1 + c2"]).filter("c1 = 3").to_df()
            pd.testing.assert_frame_equal(res,...
```

[↑ Back to docs](test_select_py_docs.md)

### `follower`

```
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")

```

[↑ Back to docs](test_select_py_docs.md)

### `from`

```
import os
from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_select_py_docs.md)


## G

### `get_database`

```

            db_obj = infinity1.get_database("default_db")

```

[↑ Back to docs](test_select_py_docs.md)

### `get_table`

```
            db_obj_2 = infinity2.get_database("default_db")
            table_obj_2 = db_obj_2.get_table("test_select")
            res, extra_result ...
```

[↑ Back to docs](test_select_py_docs.md)


## I

### `Ignore`

```

            db_obj.drop_table("test_select", ConflictType.Ignore)
            table_obj = db_obj.create_table(
```

[↑ Back to docs](test_select_py_docs.md)

### `InfinityCluster`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
```

[↑ Back to docs](test_select_py_docs.md)

### `InfinityException`

```
from infinity.common import ConflictType
from infinity.common import InfinityException
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_select_py_docs.md)

### `import`

```
import time
import os
```

[↑ Back to docs](test_select_py_docs.md)

### `infinity`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
```

[↑ Back to docs](test_select_py_docs.md)

### `infinity1`

```

            infinity1 = cluster.client("node1")
            infinity2 = cluster.client("node2")
```

[↑ Back to docs](test_select_py_docs.md)

### `infinity2`

```
            infinity1 = cluster.client("node1")
            infinity2 = cluster.client("node2")

```

[↑ Back to docs](test_select_py_docs.md)

### `infinity_cluster`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
```

[↑ Back to docs](test_select_py_docs.md)

### `init`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
```

[↑ Back to docs](test_select_py_docs.md)

### `insert`

```

            res = table_obj.insert(
                [{"c1": -3, "c2": -3}, {"c1": -2, "c2": -2}, {"c1": -1, "c2": -1}, {"c1": 0, "c2": 0},
```

[↑ Back to docs](test_select_py_docs.md)

### `int`

```

            print("init nodes")
            cluster.set_leader("node1")
```

[↑ Back to docs](test_select_py_docs.md)

### `int32`

```
                                                             'c2': (-3, -2, -1, 0, 1, 2, 3, -8, -7, -6, 7, 8, 9)})
                                   ...
```

[↑ Back to docs](test_select_py_docs.md)


## K

### `key`

```
                "test_select", {
                    "c1": {"type": "int", "constraints": ["primary key", "not null"]},
                    "c2": {"ty...
```

[↑ Back to docs](test_select_py_docs.md)


## L

### `leader`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_select_py_docs.md)


## N

### `node1`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_select_py_docs.md)

### `node2`

```
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")

```

[↑ Back to docs](test_select_py_docs.md)

### `nodes`

```

            print("init nodes")
            cluster.set_leader("node1")
```

[↑ Back to docs](test_select_py_docs.md)

### `not`

```
                "test_select", {
                    "c1": {"type": "int", "constraints": ["primary key", "not null"]},
                    "c2": {"ty...
```

[↑ Back to docs](test_select_py_docs.md)

### `null`

```
                "test_select", {
                    "c1": {"type": "int", "constraints": ["primary key", "not null"]},
                    "c2": {"ty...
```

[↑ Back to docs](test_select_py_docs.md)

### `numpy`

```
import os
from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_select_py_docs.md)


## O

### `output`

```

            res, extra_result = table_obj.output(["*"]).to_df()
            pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (-3, -2, -1, 0, 1,...
```

[↑ Back to docs](test_select_py_docs.md)


## P

### `pandas`

```
from numpy import dtype
import pandas as pd
import pytest
```

[↑ Back to docs](test_select_py_docs.md)

### `primary`

```
                "test_select", {
                    "c1": {"type": "int", "constraints": ["primary key", "not null"]},
                    "c2": {"ty...
```

[↑ Back to docs](test_select_py_docs.md)

### `print`

```

            print("init nodes")
            cluster.set_leader("node1")
```

[↑ Back to docs](test_select_py_docs.md)

### `pytest`

```
import pandas as pd
import pytest
from infinity_cluster import InfinityCluster
```

[↑ Back to docs](test_select_py_docs.md)


## R

### `res`

```

            res = table_obj.insert(
                [{"c1": -3, "c2": -3}, {"c1": -2, "c2": -2}, {"c1": -1, "c2": -1}, {"c1": 0, "c2": 0},
```

[↑ Back to docs](test_select_py_docs.md)


## S

### `self`

```
class TestSelect:
    def test_select(self, cluster: InfinityCluster):
        with cluster:
```

[↑ Back to docs](test_select_py_docs.md)

### `set_follower`

```
            cluster.set_leader("node1")
            cluster.set_follower("node2")
            time.sleep(1)
```

[↑ Back to docs](test_select_py_docs.md)

### `set_leader`

```
            print("init nodes")
            cluster.set_leader("node1")
            cluster.set_follower("node2")
```

[↑ Back to docs](test_select_py_docs.md)

### `sleep`

```
            cluster.set_follower("node2")
            time.sleep(1)

```

[↑ Back to docs](test_select_py_docs.md)


## T

### `TestSelect`

```

class TestSelect:
    def test_select(self, cluster: InfinityCluster):
```

[↑ Back to docs](test_select_py_docs.md)

### `table_obj`

```
            db_obj.drop_table("test_select", ConflictType.Ignore)
            table_obj = db_obj.create_table(
                "test_select", {
```

[↑ Back to docs](test_select_py_docs.md)

### `table_obj_2`

```
            db_obj_2 = infinity2.get_database("default_db")
            table_obj_2 = db_obj_2.get_table("test_select")
            res, extra_result ...
```

[↑ Back to docs](test_select_py_docs.md)

### `test_select`

```
class TestSelect:
    def test_select(self, cluster: InfinityCluster):
        with cluster:
```

[↑ Back to docs](test_select_py_docs.md)

### `testing`

```
            res, extra_result = table_obj.output(["*"]).to_df()
            pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (-3, -2, -1, 0, 1, ...
```

[↑ Back to docs](test_select_py_docs.md)

### `time`

```
import time
import os
```

[↑ Back to docs](test_select_py_docs.md)

### `to_df`

```

            res, extra_result = table_obj.output(["*"]).to_df()
            pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (-3, -2, -1, 0, 1,...
```

[↑ Back to docs](test_select_py_docs.md)

### `toml`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_select_py_docs.md)

### `type`

```
import os
from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_select_py_docs.md)


## W

### `with`

```
    def test_select(self, cluster: InfinityCluster):
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
```

[↑ Back to docs](test_select_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
