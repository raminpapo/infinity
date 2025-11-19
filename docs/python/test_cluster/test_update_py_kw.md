# Keywords Index: test_update.py

**Source:** `python/test_cluster/test_update.py`
**Total Keywords:** 76

---


## A

### `add_node`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_update_py_docs.md)

### `assert`

```
                                "c2": {"type": "int"}, "c3": {"type": "int"}}, ConflictType.Error)
            assert table_obj is not None

```

[↑ Back to docs](test_update_py_docs.md)

### `assert_frame_equal`

```
            res, extra_result = table_obj.output(["*"]).to_df()
            pd.testing.assert_frame_equal(res, pd.DataFrame(
                {'c1': (2...
```

[↑ Back to docs](test_update_py_docs.md)

### `astype`

```
                {'c1': (2, 3, 4, 1), 'c2': (20, 30, 40, 90), 'c3': (200, 300, 400, 900)})
                                        .astype({'c1': dtype...
```

[↑ Back to docs](test_update_py_docs.md)


## C

### `ConflictType`

```
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
from infinity.common import InfinityException
```

[↑ Back to docs](test_update_py_docs.md)

### `class`

```

class TestUpdate:
    def test_update(self, cluster: InfinityCluster):
```

[↑ Back to docs](test_update_py_docs.md)

### `client`

```

            infinity1 = cluster.client("node1")
            infinity2 = cluster.client("node2")
```

[↑ Back to docs](test_update_py_docs.md)

### `cluster`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
```

[↑ Back to docs](test_update_py_docs.md)

### `common`

```
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
from infinity.common import InfinityException
```

[↑ Back to docs](test_update_py_docs.md)

### `common_values`

```
from infinity.errors import ErrorCode
import common_values

```

[↑ Back to docs](test_update_py_docs.md)

### `conf`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_update_py_docs.md)

### `conflict_type`

```

            db_obj.drop_table(table_name="test_update", conflict_type=ConflictType.Ignore)

```

[↑ Back to docs](test_update_py_docs.md)

### `constraints`

```
            table_obj = db_obj.create_table(
                "test_update", {"c1": {"type": "int", "constraints": ["primary key", "not null"]},
      ...
```

[↑ Back to docs](test_update_py_docs.md)

### `create_table`

```

            table_obj = db_obj.create_table(
                "test_update", {"c1": {"type": "int", "constraints": ["primary key", "not null"]},
```

[↑ Back to docs](test_update_py_docs.md)


## D

### `DataFrame`

```
            res, extra_result = table_obj.output(["*"]).to_df()
            pd.testing.assert_frame_equal(res, pd.DataFrame(
                {'c1': (2...
```

[↑ Back to docs](test_update_py_docs.md)

### `db_obj`

```

            db_obj = infinity1.get_database("default_db")

```

[↑ Back to docs](test_update_py_docs.md)

### `db_obj_2`

```
            time.sleep(1)
            db_obj_2 = infinity2.get_database("default_db")
            table_obj_2 = db_obj_2.get_table("test_update")
```

[↑ Back to docs](test_update_py_docs.md)

### `def`

```
class TestUpdate:
    def test_update(self, cluster: InfinityCluster):
        with cluster:
```

[↑ Back to docs](test_update_py_docs.md)

### `default_db`

```

            db_obj = infinity1.get_database("default_db")

```

[↑ Back to docs](test_update_py_docs.md)

### `drop_table`

```

            db_obj.drop_table(table_name="test_update", conflict_type=ConflictType.Ignore)

```

[↑ Back to docs](test_update_py_docs.md)

### `dtype`

```
import os
from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_update_py_docs.md)


## E

### `Error`

```
from infinity.common import InfinityException
from infinity.errors import ErrorCode
import common_values
```

[↑ Back to docs](test_update_py_docs.md)

### `ErrorCode`

```
from infinity.common import InfinityException
from infinity.errors import ErrorCode
import common_values
```

[↑ Back to docs](test_update_py_docs.md)

### `error_code`

```
                {"c1": 4, "c2": 40, "c3": 400}])
            assert res.error_code == ErrorCode.OK

```

[↑ Back to docs](test_update_py_docs.md)

### `errors`

```
from infinity.common import InfinityException
from infinity.errors import ErrorCode
import common_values
```

[↑ Back to docs](test_update_py_docs.md)

### `except`

```
                table_obj_2.update("c1 = 1", {"c2": 90, "c3": 900})
            except InfinityException as e:
                print(e)
```

[↑ Back to docs](test_update_py_docs.md)

### `extra_result`

```

            res, extra_result = table_obj.output(["*"]).to_df()
            pd.testing.assert_frame_equal(res, pd.DataFrame(
```

[↑ Back to docs](test_update_py_docs.md)


## F

### `follower`

```
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")

```

[↑ Back to docs](test_update_py_docs.md)

### `from`

```
import os
from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_update_py_docs.md)


## G

### `get_database`

```

            db_obj = infinity1.get_database("default_db")

```

[↑ Back to docs](test_update_py_docs.md)

### `get_table`

```
            db_obj_2 = infinity2.get_database("default_db")
            table_obj_2 = db_obj_2.get_table("test_update")
            res, extra_result ...
```

[↑ Back to docs](test_update_py_docs.md)


## I

### `Ignore`

```

            db_obj.drop_table(table_name="test_update", conflict_type=ConflictType.Ignore)

```

[↑ Back to docs](test_update_py_docs.md)

### `InfinityCluster`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
```

[↑ Back to docs](test_update_py_docs.md)

### `InfinityException`

```
from infinity.common import ConflictType
from infinity.common import InfinityException
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_update_py_docs.md)

### `import`

```
import time
import os
```

[↑ Back to docs](test_update_py_docs.md)

### `infinity`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
```

[↑ Back to docs](test_update_py_docs.md)

### `infinity1`

```

            infinity1 = cluster.client("node1")
            infinity2 = cluster.client("node2")
```

[↑ Back to docs](test_update_py_docs.md)

### `infinity2`

```
            infinity1 = cluster.client("node1")
            infinity2 = cluster.client("node2")

```

[↑ Back to docs](test_update_py_docs.md)

### `infinity_cluster`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
```

[↑ Back to docs](test_update_py_docs.md)

### `init`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
```

[↑ Back to docs](test_update_py_docs.md)

### `insert`

```

            res = table_obj.insert(
                [{"c1": 1, "c2": 10, "c3": 100}, {"c1": 2, "c2": 20, "c3": 200}, {"c1": 3, "c2": 30, "c3": 300},
```

[↑ Back to docs](test_update_py_docs.md)

### `int`

```

            print("init nodes")
            cluster.set_leader("node1")
```

[↑ Back to docs](test_update_py_docs.md)

### `int32`

```
                {'c1': (2, 3, 4, 1), 'c2': (20, 30, 40, 90), 'c3': (200, 300, 400, 900)})
                                        .astype({'c1': dtype...
```

[↑ Back to docs](test_update_py_docs.md)


## K

### `key`

```
            table_obj = db_obj.create_table(
                "test_update", {"c1": {"type": "int", "constraints": ["primary key", "not null"]},
      ...
```

[↑ Back to docs](test_update_py_docs.md)


## L

### `leader`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_update_py_docs.md)


## N

### `None`

```
                                "c2": {"type": "int"}, "c3": {"type": "int"}}, ConflictType.Error)
            assert table_obj is not None

```

[↑ Back to docs](test_update_py_docs.md)

### `node1`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_update_py_docs.md)

### `node2`

```
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")

```

[↑ Back to docs](test_update_py_docs.md)

### `nodes`

```

            print("init nodes")
            cluster.set_leader("node1")
```

[↑ Back to docs](test_update_py_docs.md)

### `not`

```
            table_obj = db_obj.create_table(
                "test_update", {"c1": {"type": "int", "constraints": ["primary key", "not null"]},
      ...
```

[↑ Back to docs](test_update_py_docs.md)

### `null`

```
            table_obj = db_obj.create_table(
                "test_update", {"c1": {"type": "int", "constraints": ["primary key", "not null"]},
      ...
```

[↑ Back to docs](test_update_py_docs.md)

### `numpy`

```
import os
from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_update_py_docs.md)


## O

### `output`

```

            res, extra_result = table_obj.output(["*"]).to_df()
            pd.testing.assert_frame_equal(res, pd.DataFrame(
```

[↑ Back to docs](test_update_py_docs.md)


## P

### `pandas`

```
from numpy import dtype
import pandas as pd
import pytest
```

[↑ Back to docs](test_update_py_docs.md)

### `primary`

```
            table_obj = db_obj.create_table(
                "test_update", {"c1": {"type": "int", "constraints": ["primary key", "not null"]},
      ...
```

[↑ Back to docs](test_update_py_docs.md)

### `print`

```

            print("init nodes")
            cluster.set_leader("node1")
```

[↑ Back to docs](test_update_py_docs.md)

### `pytest`

```
import pandas as pd
import pytest
from infinity_cluster import InfinityCluster
```

[↑ Back to docs](test_update_py_docs.md)


## R

### `res`

```

            res = table_obj.insert(
                [{"c1": 1, "c2": 10, "c3": 100}, {"c1": 2, "c2": 20, "c3": 200}, {"c1": 3, "c2": 30, "c3": 300},
```

[↑ Back to docs](test_update_py_docs.md)


## S

### `self`

```
class TestUpdate:
    def test_update(self, cluster: InfinityCluster):
        with cluster:
```

[↑ Back to docs](test_update_py_docs.md)

### `set_follower`

```
            cluster.set_leader("node1")
            cluster.set_follower("node2")
            time.sleep(1)
```

[↑ Back to docs](test_update_py_docs.md)

### `set_leader`

```
            print("init nodes")
            cluster.set_leader("node1")
            cluster.set_follower("node2")
```

[↑ Back to docs](test_update_py_docs.md)

### `sleep`

```
            cluster.set_follower("node2")
            time.sleep(1)

```

[↑ Back to docs](test_update_py_docs.md)


## T

### `TestUpdate`

```

class TestUpdate:
    def test_update(self, cluster: InfinityCluster):
```

[↑ Back to docs](test_update_py_docs.md)

### `table_name`

```

            db_obj.drop_table(table_name="test_update", conflict_type=ConflictType.Ignore)

```

[↑ Back to docs](test_update_py_docs.md)

### `table_obj`

```

            table_obj = db_obj.create_table(
                "test_update", {"c1": {"type": "int", "constraints": ["primary key", "not null"]},
```

[↑ Back to docs](test_update_py_docs.md)

### `table_obj_2`

```
            db_obj_2 = infinity2.get_database("default_db")
            table_obj_2 = db_obj_2.get_table("test_update")
            res, extra_result ...
```

[↑ Back to docs](test_update_py_docs.md)

### `test_update`

```
class TestUpdate:
    def test_update(self, cluster: InfinityCluster):
        with cluster:
```

[↑ Back to docs](test_update_py_docs.md)

### `test_update_on_follower`

```

    def test_update_on_follower(self, cluster: InfinityCluster):
        with cluster:
```

[↑ Back to docs](test_update_py_docs.md)

### `testing`

```
            res, extra_result = table_obj.output(["*"]).to_df()
            pd.testing.assert_frame_equal(res, pd.DataFrame(
                {'c1': (2...
```

[↑ Back to docs](test_update_py_docs.md)

### `time`

```
import time
import os
```

[↑ Back to docs](test_update_py_docs.md)

### `to_df`

```

            res, extra_result = table_obj.output(["*"]).to_df()
            pd.testing.assert_frame_equal(res, pd.DataFrame(
```

[↑ Back to docs](test_update_py_docs.md)

### `toml`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_update_py_docs.md)

### `try`

```
            table_obj_2 = db_obj_2.get_table("test_update")
            try:
                table_obj_2.update("c1 = 1", {"c2": 90, "c3": 900})
```

[↑ Back to docs](test_update_py_docs.md)

### `type`

```
import os
from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_update_py_docs.md)


## U

### `update`

```
class TestUpdate:
    def test_update(self, cluster: InfinityCluster):
        with cluster:
```

[↑ Back to docs](test_update_py_docs.md)


## W

### `with`

```
    def test_update(self, cluster: InfinityCluster):
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
```

[↑ Back to docs](test_update_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
