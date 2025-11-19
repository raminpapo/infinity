# Keywords Index: test_insert.py

**Source:** `python/test_cluster/test_insert.py`
**Total Keywords:** 92

---


## A

### `add_node`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_insert_py_docs.md)

### `assert`

```
            res, extra_result = table1.output(["*"]).to_df()
            pd.testing.assert_frame_equal(res, res_gt)

```

[↑ Back to docs](test_insert_py_docs.md)

### `assert_frame_equal`

```
            res, extra_result = table1.output(["*"]).to_df()
            pd.testing.assert_frame_equal(res, res_gt)

```

[↑ Back to docs](test_insert_py_docs.md)

### `astype`

```
                }
            ).astype({"c1": dtype("int32"), "c2": dtype("object")})

```

[↑ Back to docs](test_insert_py_docs.md)


## C

### `ConflictType`

```
from infinity.errors import ErrorCode
from infinity.common import ConflictType
import timeout_decorator
```

[↑ Back to docs](test_insert_py_docs.md)

### `class`

```

class TestInsert:
    def __test_inner_1(self, cluster: InfinityCluster):
```

[↑ Back to docs](test_insert_py_docs.md)

### `clear`

```
    #         print(e)
    #         mock_cluster.clear()
    #         raise
```

[↑ Back to docs](test_insert_py_docs.md)

### `client`

```

            infinity1 = cluster.client("node1")
            r = infinity1.list_databases()
```

[↑ Back to docs](test_insert_py_docs.md)

### `cluster`

```
import pandas as pd
from infinity_cluster import InfinityCluster
import pytest
```

[↑ Back to docs](test_insert_py_docs.md)

### `common`

```
from infinity.errors import ErrorCode
from infinity.common import ConflictType
import timeout_decorator
```

[↑ Back to docs](test_insert_py_docs.md)

### `conf`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_insert_py_docs.md)

### `create_table`

```
            res = db1.drop_table(table_name, ConflictType.Ignore)
            table1 = db1.create_table(
                table_name, {"c1": {"type": "...
```

[↑ Back to docs](test_insert_py_docs.md)


## D

### `DataFrame`

```

            res_gt = pd.DataFrame(
                {
```

[↑ Back to docs](test_insert_py_docs.md)

### `db1`

```
            table_name = "table1"
            db1 = infinity1.get_database("default_db")
            res = db1.drop_table(table_name, ConflictType.Ign...
```

[↑ Back to docs](test_insert_py_docs.md)

### `db2`

```
            infinity2 = cluster.client("node2")
            db2 = infinity2.get_database("default_db")
            table2 = db2.get_table(table_name)
```

[↑ Back to docs](test_insert_py_docs.md)

### `def`

```
class TestInsert:
    def __test_inner_1(self, cluster: InfinityCluster):
        with cluster:
```

[↑ Back to docs](test_insert_py_docs.md)

### `default_db`

```
            table_name = "table1"
            db1 = infinity1.get_database("default_db")
            res = db1.drop_table(table_name, ConflictType.Ign...
```

[↑ Back to docs](test_insert_py_docs.md)

### `disconnect`

```

    # read/write when leader/follower is disconnected
    # def test_insert_2(self, mock_cluster: MockInfinityCluster):
```

[↑ Back to docs](test_insert_py_docs.md)

### `disconnected`

```

    # read/write when leader/follower is disconnected
    # def test_insert_2(self, mock_cluster: MockInfinityCluster):
```

[↑ Back to docs](test_insert_py_docs.md)

### `drop_table`

```
            db1 = infinity1.get_database("default_db")
            res = db1.drop_table(table_name, ConflictType.Ignore)
            table1 = db1.crea...
```

[↑ Back to docs](test_insert_py_docs.md)

### `dtype`

```
from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_insert_py_docs.md)


## E

### `ErrorCode`

```
import time
from infinity.errors import ErrorCode
from infinity.common import ConflictType
```

[↑ Back to docs](test_insert_py_docs.md)

### `Exception`

```

    #         except Exception as e:
    #             pass
```

[↑ Back to docs](test_insert_py_docs.md)

### `else`

```
    #         raise
    #     else:
    #         mock_cluster.clear()
```

[↑ Back to docs](test_insert_py_docs.md)

### `error_code`

```
            res = db1.drop_table(table_name)
            assert res.error_code == ErrorCode.OK

```

[↑ Back to docs](test_insert_py_docs.md)

### `errors`

```
import time
from infinity.errors import ErrorCode
from infinity.common import ConflictType
```

[↑ Back to docs](test_insert_py_docs.md)

### `except`

```

    #         except Exception as e:
    #             pass
```

[↑ Back to docs](test_insert_py_docs.md)

### `extra_result`

```

            res, extra_result = table1.output(["*"]).to_df()
            pd.testing.assert_frame_equal(res, res_gt)
```

[↑ Back to docs](test_insert_py_docs.md)


## F

### `float`

```
            table1 = db1.create_table(
                table_name, {"c1": {"type": "int"}, "c2": {"type": "vector,4,float"}}
            )
```

[↑ Back to docs](test_insert_py_docs.md)

### `follower`

```
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")

```

[↑ Back to docs](test_insert_py_docs.md)

### `from`

```
from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_insert_py_docs.md)


## G

### `get_database`

```
            table_name = "table1"
            db1 = infinity1.get_database("default_db")
            res = db1.drop_table(table_name, ConflictType.Ign...
```

[↑ Back to docs](test_insert_py_docs.md)

### `get_table`

```
            db2 = infinity2.get_database("default_db")
            table2 = db2.get_table(table_name)
            res, extra_result = table2.output(["...
```

[↑ Back to docs](test_insert_py_docs.md)


## I

### `Ignore`

```
            db1 = infinity1.get_database("default_db")
            res = db1.drop_table(table_name, ConflictType.Ignore)
            table1 = db1.crea...
```

[↑ Back to docs](test_insert_py_docs.md)

### `InfinityCluster`

```
import pandas as pd
from infinity_cluster import InfinityCluster
import pytest
```

[↑ Back to docs](test_insert_py_docs.md)

### `import`

```
from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_insert_py_docs.md)

### `infinity`

```
import pandas as pd
from infinity_cluster import InfinityCluster
import pytest
```

[↑ Back to docs](test_insert_py_docs.md)

### `infinity1`

```

            infinity1 = cluster.client("node1")
            r = infinity1.list_databases()
```

[↑ Back to docs](test_insert_py_docs.md)

### `infinity2`

```

            infinity2 = cluster.client("node2")
            db2 = infinity2.get_database("default_db")
```

[↑ Back to docs](test_insert_py_docs.md)

### `infinity_cluster`

```
import pandas as pd
from infinity_cluster import InfinityCluster
import pytest
```

[↑ Back to docs](test_insert_py_docs.md)

### `init`

```
import pandas as pd
from infinity_cluster import InfinityCluster
import pytest
```

[↑ Back to docs](test_insert_py_docs.md)

### `insert`

```
            time.sleep(1)
            print("insert in node1")

```

[↑ Back to docs](test_insert_py_docs.md)

### `int`

```

            print("init nodes")

```

[↑ Back to docs](test_insert_py_docs.md)

### `int32`

```
                }
            ).astype({"c1": dtype("int32"), "c2": dtype("object")})

```

[↑ Back to docs](test_insert_py_docs.md)


## L

### `leader`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_insert_py_docs.md)

### `list_databases`

```
            infinity1 = cluster.client("node1")
            r = infinity1.list_databases()

```

[↑ Back to docs](test_insert_py_docs.md)


## M

### `MockInfinityCluster`

```
import timeout_decorator
from mocked_infinity_cluster import MockInfinityCluster

```

[↑ Back to docs](test_insert_py_docs.md)

### `mock_cluster`

```

    # def test_insert_12(self, mock_cluster: MockInfinityCluster):
    #     self.__test_inner_1(mock_cluster)
```

[↑ Back to docs](test_insert_py_docs.md)

### `mocked_infinity_cluster`

```
import timeout_decorator
from mocked_infinity_cluster import MockInfinityCluster

```

[↑ Back to docs](test_insert_py_docs.md)


## N

### `node1`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_insert_py_docs.md)

### `node2`

```
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")

```

[↑ Back to docs](test_insert_py_docs.md)

### `nodes`

```

            print("init nodes")

```

[↑ Back to docs](test_insert_py_docs.md)

### `noreturn_request`

```
    #             @timeout_decorator.timeout(1)
    #             def noreturn_request():
    #                 table1.insert([{"c1": 2, "c2": [5.0, 6...
```

[↑ Back to docs](test_insert_py_docs.md)

### `numpy`

```
from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_insert_py_docs.md)


## O

### `object`

```
                }
            ).astype({"c1": dtype("int32"), "c2": dtype("object")})

```

[↑ Back to docs](test_insert_py_docs.md)

### `output`

```

            res, extra_result = table1.output(["*"]).to_df()
            pd.testing.assert_frame_equal(res, res_gt)
```

[↑ Back to docs](test_insert_py_docs.md)


## P

### `pandas`

```
from numpy import dtype
import pandas as pd
from infinity_cluster import InfinityCluster
```

[↑ Back to docs](test_insert_py_docs.md)

### `pass`

```
    #         except Exception as e:
    #             pass
    #         mock_cluster.reconnect("node2")
```

[↑ Back to docs](test_insert_py_docs.md)

### `print`

```

            print("init nodes")

```

[↑ Back to docs](test_insert_py_docs.md)

### `pytest`

```
from infinity_cluster import InfinityCluster
import pytest
import time
```

[↑ Back to docs](test_insert_py_docs.md)


## R

### `raise`

```
    #         mock_cluster.clear()
    #         raise
    #     else:
```

[↑ Back to docs](test_insert_py_docs.md)

### `read`

```

    # read/write when leader/follower is disconnected
    # def test_insert_2(self, mock_cluster: MockInfinityCluster):
```

[↑ Back to docs](test_insert_py_docs.md)

### `reconnect`

```
    #             pass
    #         mock_cluster.reconnect("node2")

```

[↑ Back to docs](test_insert_py_docs.md)

### `remove_node`

```
    #         # reconnect follower
    #         mock_cluster.remove_node("node2")
    #         mock_cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_insert_py_docs.md)

### `res`

```
            db1 = infinity1.get_database("default_db")
            res = db1.drop_table(table_name, ConflictType.Ignore)
            table1 = db1.crea...
```

[↑ Back to docs](test_insert_py_docs.md)

### `res_gt`

```

            res_gt = pd.DataFrame(
                {
```

[↑ Back to docs](test_insert_py_docs.md)


## S

### `select`

```
            time.sleep(1)
            print("select in node2")

```

[↑ Back to docs](test_insert_py_docs.md)

### `self`

```
class TestInsert:
    def __test_inner_1(self, cluster: InfinityCluster):
        with cluster:
```

[↑ Back to docs](test_insert_py_docs.md)

### `set_follower`

```
            cluster.set_leader("node1")
            cluster.set_follower("node2")

```

[↑ Back to docs](test_insert_py_docs.md)

### `set_leader`

```

            cluster.set_leader("node1")
            cluster.set_follower("node2")
```

[↑ Back to docs](test_insert_py_docs.md)

### `sleep`

```

            time.sleep(1)
            print("insert in node1")
```

[↑ Back to docs](test_insert_py_docs.md)


## T

### `TestInsert`

```

class TestInsert:
    def __test_inner_1(self, cluster: InfinityCluster):
```

[↑ Back to docs](test_insert_py_docs.md)

### `table1`

```

            table_name = "table1"
            db1 = infinity1.get_database("default_db")
```

[↑ Back to docs](test_insert_py_docs.md)

### `table2`

```
            db2 = infinity2.get_database("default_db")
            table2 = db2.get_table(table_name)
            res, extra_result = table2.output(["...
```

[↑ Back to docs](test_insert_py_docs.md)

### `table_name`

```

            table_name = "table1"
            db1 = infinity1.get_database("default_db")
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_insert_11`

```

    def test_insert_11(self, cluster: InfinityCluster):
        self.__test_inner_1(cluster)
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_insert_12`

```

    # def test_insert_12(self, mock_cluster: MockInfinityCluster):
    #     self.__test_inner_1(mock_cluster)
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_insert_2`

```
    # read/write when leader/follower is disconnected
    # def test_insert_2(self, mock_cluster: MockInfinityCluster):
    #     with mock_cluster:
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_insert_3`

```

    # def test_insert_3(self, mock_cluster: MockInfinityCluster):
    #     try:
```

[↑ Back to docs](test_insert_py_docs.md)

### `testing`

```
            res, extra_result = table1.output(["*"]).to_df()
            pd.testing.assert_frame_equal(res, res_gt)

```

[↑ Back to docs](test_insert_py_docs.md)

### `time`

```
import pytest
import time
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_insert_py_docs.md)

### `timeout`

```
from infinity.common import ConflictType
import timeout_decorator
from mocked_infinity_cluster import MockInfinityCluster
```

[↑ Back to docs](test_insert_py_docs.md)

### `timeout_decorator`

```
from infinity.common import ConflictType
import timeout_decorator
from mocked_infinity_cluster import MockInfinityCluster
```

[↑ Back to docs](test_insert_py_docs.md)

### `to_df`

```

            res, extra_result = table1.output(["*"]).to_df()
            pd.testing.assert_frame_equal(res, res_gt)
```

[↑ Back to docs](test_insert_py_docs.md)

### `toml`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_insert_py_docs.md)

### `try`

```
    #         mock_cluster.disconnect("node2")
    #         try:

```

[↑ Back to docs](test_insert_py_docs.md)

### `type`

```
from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_insert_py_docs.md)


## V

### `vector`

```
            table1 = db1.create_table(
                table_name, {"c1": {"type": "int"}, "c2": {"type": "vector,4,float"}}
            )
```

[↑ Back to docs](test_insert_py_docs.md)


## W

### `when`

```

    # read/write when leader/follower is disconnected
    # def test_insert_2(self, mock_cluster: MockInfinityCluster):
```

[↑ Back to docs](test_insert_py_docs.md)

### `with`

```
    def __test_inner_1(self, cluster: InfinityCluster):
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
```

[↑ Back to docs](test_insert_py_docs.md)

### `write`

```

    # read/write when leader/follower is disconnected
    # def test_insert_2(self, mock_cluster: MockInfinityCluster):
```

[↑ Back to docs](test_insert_py_docs.md)


## _

### `__test_inner_1`

```
class TestInsert:
    def __test_inner_1(self, cluster: InfinityCluster):
        with cluster:
```

[↑ Back to docs](test_insert_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
