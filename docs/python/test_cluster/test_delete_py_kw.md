# Keywords Index: test_delete.py

**Source:** `python/test_cluster/test_delete.py`
**Total Keywords:** 74

---


## A

### `add_node`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_delete_py_docs.md)

### `assert`

```
                {"c1": 4, "c2": 40, "c3": 400}])
            assert res.error_code == ErrorCode.OK

```

[↑ Back to docs](test_delete_py_docs.md)

### `assert_frame_equal`

```
            res, extra_result = table_obj.output(["*"]).to_df()
            pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (2, 3, 4), 'c2': (2...
```

[↑ Back to docs](test_delete_py_docs.md)

### `astype`

```
            pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (2, 3, 4), 'c2': (20, 30, 40), 'c3': (200, 300, 400)})
                            ...
```

[↑ Back to docs](test_delete_py_docs.md)


## C

### `ConflictType`

```
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
from infinity.common import InfinityException
```

[↑ Back to docs](test_delete_py_docs.md)

### `class`

```

class TestDelete:
    def test_delete(self, cluster: InfinityCluster):
```

[↑ Back to docs](test_delete_py_docs.md)

### `client`

```

            infinity1 = cluster.client("node1")
            infinity2 = cluster.client("node2")
```

[↑ Back to docs](test_delete_py_docs.md)

### `cluster`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
```

[↑ Back to docs](test_delete_py_docs.md)

### `common`

```
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
from infinity.common import InfinityException
```

[↑ Back to docs](test_delete_py_docs.md)

### `conf`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_delete_py_docs.md)

### `conflict_type`

```

            db_obj.drop_table(table_name="test_delete", conflict_type=ConflictType.Ignore)
            res = db_obj.create_table(
```

[↑ Back to docs](test_delete_py_docs.md)

### `constraints`

```
                "test_delete",
                {"c1": {"type": "int", "constraints": ["primary key", "not null"]},
                "c2": {"type": "int...
```

[↑ Back to docs](test_delete_py_docs.md)

### `create_table`

```
            db_obj.drop_table(table_name="test_delete", conflict_type=ConflictType.Ignore)
            res = db_obj.create_table(
                "tes...
```

[↑ Back to docs](test_delete_py_docs.md)


## D

### `DataFrame`

```
            res, extra_result = table_obj.output(["*"]).to_df()
            pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (2, 3, 4), 'c2': (2...
```

[↑ Back to docs](test_delete_py_docs.md)

### `db_obj`

```

            db_obj = infinity1.get_database("default_db")

```

[↑ Back to docs](test_delete_py_docs.md)

### `db_obj_2`

```
            time.sleep(1)
            db_obj_2 = infinity2.get_database("default_db")
            table_obj_2 = db_obj_2.get_table("test_delete")
```

[↑ Back to docs](test_delete_py_docs.md)

### `def`

```
class TestDelete:
    def test_delete(self, cluster: InfinityCluster):
        with cluster:
```

[↑ Back to docs](test_delete_py_docs.md)

### `default_db`

```

            db_obj = infinity1.get_database("default_db")

```

[↑ Back to docs](test_delete_py_docs.md)

### `delete`

```
class TestDelete:
    def test_delete(self, cluster: InfinityCluster):
        with cluster:
```

[↑ Back to docs](test_delete_py_docs.md)

### `drop_table`

```

            db_obj.drop_table(table_name="test_delete", conflict_type=ConflictType.Ignore)
            res = db_obj.create_table(
```

[↑ Back to docs](test_delete_py_docs.md)

### `dtype`

```

from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_delete_py_docs.md)


## E

### `Error`

```
from infinity.common import InfinityException
from infinity.errors import ErrorCode

```

[↑ Back to docs](test_delete_py_docs.md)

### `ErrorCode`

```
from infinity.common import InfinityException
from infinity.errors import ErrorCode

```

[↑ Back to docs](test_delete_py_docs.md)

### `error_code`

```
                {"c1": 4, "c2": 40, "c3": 400}])
            assert res.error_code == ErrorCode.OK

```

[↑ Back to docs](test_delete_py_docs.md)

### `errors`

```
from infinity.common import InfinityException
from infinity.errors import ErrorCode

```

[↑ Back to docs](test_delete_py_docs.md)

### `except`

```
                table_obj_2.delete("c1 = 1")
            except InfinityException as e:
                print(e)
```

[↑ Back to docs](test_delete_py_docs.md)

### `extra_result`

```

            res, extra_result = table_obj.output(["*"]).to_df()
            pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (2, 3, 4), 'c2': (...
```

[↑ Back to docs](test_delete_py_docs.md)


## F

### `follower`

```
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")

```

[↑ Back to docs](test_delete_py_docs.md)

### `from`

```

from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_delete_py_docs.md)


## G

### `get_database`

```

            db_obj = infinity1.get_database("default_db")

```

[↑ Back to docs](test_delete_py_docs.md)

### `get_table`

```

            table_obj = db_obj.get_table("test_delete")

```

[↑ Back to docs](test_delete_py_docs.md)


## I

### `Ignore`

```

            db_obj.drop_table(table_name="test_delete", conflict_type=ConflictType.Ignore)
            res = db_obj.create_table(
```

[↑ Back to docs](test_delete_py_docs.md)

### `InfinityCluster`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
```

[↑ Back to docs](test_delete_py_docs.md)

### `InfinityException`

```
from infinity.common import ConflictType
from infinity.common import InfinityException
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_delete_py_docs.md)

### `import`

```
import time

```

[↑ Back to docs](test_delete_py_docs.md)

### `infinity`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
```

[↑ Back to docs](test_delete_py_docs.md)

### `infinity1`

```

            infinity1 = cluster.client("node1")
            infinity2 = cluster.client("node2")
```

[↑ Back to docs](test_delete_py_docs.md)

### `infinity2`

```
            infinity1 = cluster.client("node1")
            infinity2 = cluster.client("node2")

```

[↑ Back to docs](test_delete_py_docs.md)

### `infinity_cluster`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
```

[↑ Back to docs](test_delete_py_docs.md)

### `init`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
```

[↑ Back to docs](test_delete_py_docs.md)

### `insert`

```

            res = table_obj.insert(
                [{"c1": 1, "c2": 10, "c3": 100}, {"c1": 2, "c2": 20, "c3": 200}, {"c1": 3, "c2": 30, "c3": 300},
```

[↑ Back to docs](test_delete_py_docs.md)

### `int`

```

            print("init nodes")
            cluster.set_leader("node1")
```

[↑ Back to docs](test_delete_py_docs.md)

### `int32`

```
            pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (2, 3, 4), 'c2': (20, 30, 40), 'c3': (200, 300, 400)})
                            ...
```

[↑ Back to docs](test_delete_py_docs.md)


## K

### `key`

```
                "test_delete",
                {"c1": {"type": "int", "constraints": ["primary key", "not null"]},
                "c2": {"type": "int...
```

[↑ Back to docs](test_delete_py_docs.md)


## L

### `leader`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_delete_py_docs.md)


## N

### `node1`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_delete_py_docs.md)

### `node2`

```
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")

```

[↑ Back to docs](test_delete_py_docs.md)

### `nodes`

```

            print("init nodes")
            cluster.set_leader("node1")
```

[↑ Back to docs](test_delete_py_docs.md)

### `not`

```
                "test_delete",
                {"c1": {"type": "int", "constraints": ["primary key", "not null"]},
                "c2": {"type": "int...
```

[↑ Back to docs](test_delete_py_docs.md)

### `null`

```
                "test_delete",
                {"c1": {"type": "int", "constraints": ["primary key", "not null"]},
                "c2": {"type": "int...
```

[↑ Back to docs](test_delete_py_docs.md)

### `numpy`

```

from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_delete_py_docs.md)


## O

### `output`

```

            res, extra_result = table_obj.output(["*"]).to_df()
            pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (2, 3, 4), 'c2': (...
```

[↑ Back to docs](test_delete_py_docs.md)


## P

### `pandas`

```
from numpy import dtype
import pandas as pd
import pytest
```

[↑ Back to docs](test_delete_py_docs.md)

### `primary`

```
                "test_delete",
                {"c1": {"type": "int", "constraints": ["primary key", "not null"]},
                "c2": {"type": "int...
```

[↑ Back to docs](test_delete_py_docs.md)

### `print`

```

            print("init nodes")
            cluster.set_leader("node1")
```

[↑ Back to docs](test_delete_py_docs.md)

### `pytest`

```
import pandas as pd
import pytest
from infinity_cluster import InfinityCluster
```

[↑ Back to docs](test_delete_py_docs.md)


## R

### `res`

```
            db_obj.drop_table(table_name="test_delete", conflict_type=ConflictType.Ignore)
            res = db_obj.create_table(
                "tes...
```

[↑ Back to docs](test_delete_py_docs.md)


## S

### `self`

```
class TestDelete:
    def test_delete(self, cluster: InfinityCluster):
        with cluster:
```

[↑ Back to docs](test_delete_py_docs.md)

### `set_follower`

```
            cluster.set_leader("node1")
            cluster.set_follower("node2")
            time.sleep(1)
```

[↑ Back to docs](test_delete_py_docs.md)

### `set_leader`

```
            print("init nodes")
            cluster.set_leader("node1")
            cluster.set_follower("node2")
```

[↑ Back to docs](test_delete_py_docs.md)

### `sleep`

```
            cluster.set_follower("node2")
            time.sleep(1)

```

[↑ Back to docs](test_delete_py_docs.md)


## T

### `TestDelete`

```

class TestDelete:
    def test_delete(self, cluster: InfinityCluster):
```

[↑ Back to docs](test_delete_py_docs.md)

### `table_name`

```

            db_obj.drop_table(table_name="test_delete", conflict_type=ConflictType.Ignore)
            res = db_obj.create_table(
```

[↑ Back to docs](test_delete_py_docs.md)

### `table_obj`

```

            table_obj = db_obj.get_table("test_delete")

```

[↑ Back to docs](test_delete_py_docs.md)

### `table_obj_2`

```
            db_obj_2 = infinity2.get_database("default_db")
            table_obj_2 = db_obj_2.get_table("test_delete")
            res, extra_result ...
```

[↑ Back to docs](test_delete_py_docs.md)

### `test_delete`

```
class TestDelete:
    def test_delete(self, cluster: InfinityCluster):
        with cluster:
```

[↑ Back to docs](test_delete_py_docs.md)

### `test_delete_on_follower`

```

    def test_delete_on_follower(self, cluster: InfinityCluster):
        with cluster:
```

[↑ Back to docs](test_delete_py_docs.md)

### `testing`

```
            res, extra_result = table_obj.output(["*"]).to_df()
            pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (2, 3, 4), 'c2': (2...
```

[↑ Back to docs](test_delete_py_docs.md)

### `time`

```
import time

```

[↑ Back to docs](test_delete_py_docs.md)

### `to_df`

```

            res, extra_result = table_obj.output(["*"]).to_df()
            pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (2, 3, 4), 'c2': (...
```

[↑ Back to docs](test_delete_py_docs.md)

### `toml`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_delete_py_docs.md)

### `try`

```

            try:
                table_obj_2.delete("c1 = 1")
```

[↑ Back to docs](test_delete_py_docs.md)

### `type`

```

from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_delete_py_docs.md)


## W

### `with`

```
    def test_delete(self, cluster: InfinityCluster):
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
```

[↑ Back to docs](test_delete_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
