# Keywords Index: test_index.py

**Source:** `python/test_cluster/test_index.py`
**Total Keywords:** 87

---


## A

### `add_node`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_index_py_docs.md)

### `and`

```
from numpy import dtype
import pandas as pd
import pytest
```

[↑ Back to docs](test_index_py_docs.md)

### `assert`

```
            # print(index_list1)
            assert len(index_list1) == 1 and index_list1[0]["index_name"] == index_name

```

[↑ Back to docs](test_index_py_docs.md)

### `assert_frame_equal`

```
            res1, extra_result = table_obj1.output(["*"]).filter("c1 < 3").to_df()
            pd.testing.assert_frame_equal(res1, res_gt)

```

[↑ Back to docs](test_index_py_docs.md)

### `astype`

```
                }
            ).astype({"c1": dtype("int32"), "c2": dtype("object")})
            res1, extra_result = table_obj1.output(["*"]).filter...
```

[↑ Back to docs](test_index_py_docs.md)


## C

### `ConflictType`

```
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
import infinity.index as index
```

[↑ Back to docs](test_index_py_docs.md)

### `check`

```

            print("check index in node2")
            infinity2 = cluster.client("node2")
```

[↑ Back to docs](test_index_py_docs.md)

### `class`

```

class TestIndex:
    def test1(self, cluster: InfinityCluster):
```

[↑ Back to docs](test_index_py_docs.md)

### `client`

```
            print("create index in node1")
            infinity1 = cluster.client("node1")
            db_obj1 = infinity1.get_database("default_db")
```

[↑ Back to docs](test_index_py_docs.md)

### `cluster`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
```

[↑ Back to docs](test_index_py_docs.md)

### `common`

```
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
import infinity.index as index
```

[↑ Back to docs](test_index_py_docs.md)

### `conf`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_index_py_docs.md)

### `create`

```

            print("create index in node1")
            infinity1 = cluster.client("node1")
```

[↑ Back to docs](test_index_py_docs.md)

### `create_index`

```
            )
            table_obj1.create_index(
                index_name, index.IndexInfo("c1", index.IndexType.Secondary)
```

[↑ Back to docs](test_index_py_docs.md)

### `create_table`

```

            table_obj1 = db_obj1.create_table(
                table_name, {"c1": {"type": "int"}, "c2": {"type": "varchar"}}
```

[↑ Back to docs](test_index_py_docs.md)


## D

### `DataFrame`

```
            )
            res_gt = pd.DataFrame(
                {
```

[↑ Back to docs](test_index_py_docs.md)

### `db_obj1`

```
            infinity1 = cluster.client("node1")
            db_obj1 = infinity1.get_database("default_db")
            db_obj1.drop_table(table_name, ...
```

[↑ Back to docs](test_index_py_docs.md)

### `db_obj2`

```
            infinity2 = cluster.client("node2")
            db_obj2 = infinity2.get_database("default_db")
            table_obj2 = db_obj2.get_table(...
```

[↑ Back to docs](test_index_py_docs.md)

### `def`

```
class TestIndex:
    def test1(self, cluster: InfinityCluster):
        with cluster:
```

[↑ Back to docs](test_index_py_docs.md)

### `default_db`

```
            infinity1 = cluster.client("node1")
            db_obj1 = infinity1.get_database("default_db")
            db_obj1.drop_table(table_name, ...
```

[↑ Back to docs](test_index_py_docs.md)

### `drop`

```
            db_obj1 = infinity1.get_database("default_db")
            db_obj1.drop_table(table_name, ConflictType.Ignore)

```

[↑ Back to docs](test_index_py_docs.md)

### `drop_index`

```
            print("drop index in node1 and check in node2")
            table_obj1.drop_index(index_name)
            time.sleep(1)
```

[↑ Back to docs](test_index_py_docs.md)

### `drop_table`

```
            db_obj1 = infinity1.get_database("default_db")
            db_obj1.drop_table(table_name, ConflictType.Ignore)

```

[↑ Back to docs](test_index_py_docs.md)

### `dtype`

```

from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_index_py_docs.md)


## E

### `extra_result`

```
            ).astype({"c1": dtype("int32"), "c2": dtype("object")})
            res1, extra_result = table_obj1.output(["*"]).filter("c1 < 3").to_df()...
```

[↑ Back to docs](test_index_py_docs.md)


## F

### `filter`

```
            ).astype({"c1": dtype("int32"), "c2": dtype("object")})
            res1, extra_result = table_obj1.output(["*"]).filter("c1 < 3").to_df()...
```

[↑ Back to docs](test_index_py_docs.md)

### `follower`

```
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")

```

[↑ Back to docs](test_index_py_docs.md)

### `from`

```

from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_index_py_docs.md)


## G

### `get_database`

```
            infinity1 = cluster.client("node1")
            db_obj1 = infinity1.get_database("default_db")
            db_obj1.drop_table(table_name, ...
```

[↑ Back to docs](test_index_py_docs.md)

### `get_table`

```
            db_obj2 = infinity2.get_database("default_db")
            table_obj2 = db_obj2.get_table(table_name)
            index_list2 = table_obj2...
```

[↑ Back to docs](test_index_py_docs.md)


## I

### `Ignore`

```
            db_obj1 = infinity1.get_database("default_db")
            db_obj1.drop_table(table_name, ConflictType.Ignore)

```

[↑ Back to docs](test_index_py_docs.md)

### `IndexInfo`

```
            table_obj1.create_index(
                index_name, index.IndexInfo("c1", index.IndexType.Secondary)
            )
```

[↑ Back to docs](test_index_py_docs.md)

### `IndexType`

```
            table_obj1.create_index(
                index_name, index.IndexInfo("c1", index.IndexType.Secondary)
            )
```

[↑ Back to docs](test_index_py_docs.md)

### `InfinityCluster`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
```

[↑ Back to docs](test_index_py_docs.md)

### `idx1`

```
            table_name = "test_index1"
            index_name = "idx1"

```

[↑ Back to docs](test_index_py_docs.md)

### `import`

```
import time

```

[↑ Back to docs](test_index_py_docs.md)

### `index`

```
from infinity.common import ConflictType
import infinity.index as index

```

[↑ Back to docs](test_index_py_docs.md)

### `index_list`

```
            )
            index_list1 = table_obj1.list_indexes().index_list
            # print(index_list1)
```

[↑ Back to docs](test_index_py_docs.md)

### `index_list1`

```
            )
            index_list1 = table_obj1.list_indexes().index_list
            # print(index_list1)
```

[↑ Back to docs](test_index_py_docs.md)

### `index_list2`

```
            table_obj2 = db_obj2.get_table(table_name)
            index_list2 = table_obj2.list_indexes().index_list
            # print(index_list2)
```

[↑ Back to docs](test_index_py_docs.md)

### `index_name`

```
            table_name = "test_index1"
            index_name = "idx1"

```

[↑ Back to docs](test_index_py_docs.md)

### `infinity`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
```

[↑ Back to docs](test_index_py_docs.md)

### `infinity1`

```
            print("create index in node1")
            infinity1 = cluster.client("node1")
            db_obj1 = infinity1.get_database("default_db")
```

[↑ Back to docs](test_index_py_docs.md)

### `infinity2`

```
            print("check index in node2")
            infinity2 = cluster.client("node2")
            db_obj2 = infinity2.get_database("default_db")
```

[↑ Back to docs](test_index_py_docs.md)

### `infinity_cluster`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
```

[↑ Back to docs](test_index_py_docs.md)

### `init`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
```

[↑ Back to docs](test_index_py_docs.md)

### `insert`

```

            print("insert in node1")
            table_obj1.insert(
```

[↑ Back to docs](test_index_py_docs.md)

### `int`

```

            print("init nodes")
            cluster.set_leader("node1")
```

[↑ Back to docs](test_index_py_docs.md)

### `int32`

```
                }
            ).astype({"c1": dtype("int32"), "c2": dtype("object")})
            res1, extra_result = table_obj1.output(["*"]).filter...
```

[↑ Back to docs](test_index_py_docs.md)


## L

### `leader`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_index_py_docs.md)

### `len`

```
            # print(index_list1)
            assert len(index_list1) == 1 and index_list1[0]["index_name"] == index_name

```

[↑ Back to docs](test_index_py_docs.md)

### `list_indexes`

```
            )
            index_list1 = table_obj1.list_indexes().index_list
            # print(index_list1)
```

[↑ Back to docs](test_index_py_docs.md)


## N

### `node1`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_index_py_docs.md)

### `node2`

```
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")

```

[↑ Back to docs](test_index_py_docs.md)

### `nodes`

```

            print("init nodes")
            cluster.set_leader("node1")
```

[↑ Back to docs](test_index_py_docs.md)

### `numpy`

```

from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_index_py_docs.md)


## O

### `object`

```
                }
            ).astype({"c1": dtype("int32"), "c2": dtype("object")})
            res1, extra_result = table_obj1.output(["*"]).filter...
```

[↑ Back to docs](test_index_py_docs.md)

### `output`

```
            ).astype({"c1": dtype("int32"), "c2": dtype("object")})
            res1, extra_result = table_obj1.output(["*"]).filter("c1 < 3").to_df()...
```

[↑ Back to docs](test_index_py_docs.md)


## P

### `pandas`

```
from numpy import dtype
import pandas as pd
import pytest
```

[↑ Back to docs](test_index_py_docs.md)

### `print`

```

            print("init nodes")
            cluster.set_leader("node1")
```

[↑ Back to docs](test_index_py_docs.md)

### `pytest`

```
import pandas as pd
import pytest
from infinity_cluster import InfinityCluster
```

[↑ Back to docs](test_index_py_docs.md)


## R

### `res1`

```
            ).astype({"c1": dtype("int32"), "c2": dtype("object")})
            res1, extra_result = table_obj1.output(["*"]).filter("c1 < 3").to_df()...
```

[↑ Back to docs](test_index_py_docs.md)

### `res2`

```
            time.sleep(1)
            res2, extra_result = table_obj2.output(["*"]).filter("c1 < 3").to_df()
            # print(res2)
```

[↑ Back to docs](test_index_py_docs.md)

### `res_gt`

```
            )
            res_gt = pd.DataFrame(
                {
```

[↑ Back to docs](test_index_py_docs.md)


## S

### `Secondary`

```
            table_obj1.create_index(
                index_name, index.IndexInfo("c1", index.IndexType.Secondary)
            )
```

[↑ Back to docs](test_index_py_docs.md)

### `select`

```

            print("select in node2")
            time.sleep(1)
```

[↑ Back to docs](test_index_py_docs.md)

### `self`

```
class TestIndex:
    def test1(self, cluster: InfinityCluster):
        with cluster:
```

[↑ Back to docs](test_index_py_docs.md)

### `set_follower`

```
            cluster.set_leader("node1")
            cluster.set_follower("node2")
            time.sleep(1)
```

[↑ Back to docs](test_index_py_docs.md)

### `set_leader`

```
            print("init nodes")
            cluster.set_leader("node1")
            cluster.set_follower("node2")
```

[↑ Back to docs](test_index_py_docs.md)

### `sleep`

```
            cluster.set_follower("node2")
            time.sleep(1)

```

[↑ Back to docs](test_index_py_docs.md)


## T

### `TestIndex`

```

class TestIndex:
    def test1(self, cluster: InfinityCluster):
```

[↑ Back to docs](test_index_py_docs.md)

### `table_name`

```

            table_name = "test_index1"
            index_name = "idx1"
```

[↑ Back to docs](test_index_py_docs.md)

### `table_obj1`

```

            table_obj1 = db_obj1.create_table(
                table_name, {"c1": {"type": "int"}, "c2": {"type": "varchar"}}
```

[↑ Back to docs](test_index_py_docs.md)

### `table_obj2`

```
            db_obj2 = infinity2.get_database("default_db")
            table_obj2 = db_obj2.get_table(table_name)
            index_list2 = table_obj2...
```

[↑ Back to docs](test_index_py_docs.md)

### `test1`

```
class TestIndex:
    def test1(self, cluster: InfinityCluster):
        with cluster:
```

[↑ Back to docs](test_index_py_docs.md)

### `test_index1`

```

            table_name = "test_index1"
            index_name = "idx1"
```

[↑ Back to docs](test_index_py_docs.md)

### `testing`

```
            res1, extra_result = table_obj1.output(["*"]).filter("c1 < 3").to_df()
            pd.testing.assert_frame_equal(res1, res_gt)

```

[↑ Back to docs](test_index_py_docs.md)

### `text1`

```
                [
                    {"c1": 1, "c2": "text1"},
                    {"c1": 2, "c2": "text2"},
```

[↑ Back to docs](test_index_py_docs.md)

### `text2`

```
                    {"c1": 1, "c2": "text1"},
                    {"c1": 2, "c2": "text2"},
                    {"c1": 3, "c2": "text3"},
```

[↑ Back to docs](test_index_py_docs.md)

### `text3`

```
                    {"c1": 2, "c2": "text2"},
                    {"c1": 3, "c2": "text3"},
                ]
```

[↑ Back to docs](test_index_py_docs.md)

### `time`

```
import time

```

[↑ Back to docs](test_index_py_docs.md)

### `to_df`

```
            ).astype({"c1": dtype("int32"), "c2": dtype("object")})
            res1, extra_result = table_obj1.output(["*"]).filter("c1 < 3").to_df()...
```

[↑ Back to docs](test_index_py_docs.md)

### `toml`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_index_py_docs.md)

### `type`

```

from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_index_py_docs.md)


## U

### `uninit`

```

            print("uninit cluster")
            db_obj1.drop_table(table_name)
```

[↑ Back to docs](test_index_py_docs.md)


## V

### `varchar`

```
            table_obj1 = db_obj1.create_table(
                table_name, {"c1": {"type": "int"}, "c2": {"type": "varchar"}}
            )
```

[↑ Back to docs](test_index_py_docs.md)


## W

### `with`

```
    def test1(self, cluster: InfinityCluster):
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
```

[↑ Back to docs](test_index_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
