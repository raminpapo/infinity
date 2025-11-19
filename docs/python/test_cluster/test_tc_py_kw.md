# Keywords Index: test_tc.py

**Source:** `python/test_cluster/test_tc.py`
**Total Keywords:** 110

---


## A

### `add_node`

```
    with cluster:
        cluster.add_node("node1", "conf/leader.toml")
        cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_tc_py_docs.md)

### `admin`

```
    tc1:
    n1: admin
    n2: admin
```

[↑ Back to docs](test_tc_py_docs.md)

### `alive`

```
        assert (res.node_role == "leader")
        assert (res.node_status == "alive")

```

[↑ Back to docs](test_tc_py_docs.md)

### `all`

```
    show table on n1 & n2;
    shutdown all nodes;
    '''
```

[↑ Back to docs](test_tc_py_docs.md)

### `and`

```
from numpy import dtype
import pandas as pd
import time
```

[↑ Back to docs](test_tc_py_docs.md)

### `assert`

```
        res = infinity1.show_node("node1")
        assert (res.node_name == "node1")
        assert (res.node_role == "leader")
```

[↑ Back to docs](test_tc_py_docs.md)

### `assert_frame_equal`

```
        res, extra_result = table1.output(["*"]).to_df()
        pd.testing.assert_frame_equal(res, res_gt)

```

[↑ Back to docs](test_tc_py_docs.md)

### `astype`

```
            }
        ).astype({"c1": dtype("int32"), "c2": dtype("object")})

```

[↑ Back to docs](test_tc_py_docs.md)


## C

### `ConflictType`

```
from infinity.common import InfinityException
from infinity.common import ConflictType

```

[↑ Back to docs](test_tc_py_docs.md)

### `check`

```
        assert (res.node_status == "lost connection")
        # reconnect leader and check the status
        cluster.set_admin("node2")
```

[↑ Back to docs](test_tc_py_docs.md)

### `client`

```
        cluster.set_leader("node1")
        infinity1 = cluster.client("node1")
        res = infinity1.show_node("node1")
```

[↑ Back to docs](test_tc_py_docs.md)

### `cluster`

```

from infinity_cluster import InfinityCluster
from numpy import dtype
```

[↑ Back to docs](test_tc_py_docs.md)

### `common`

```
from infinity.errors import ErrorCode
from infinity.common import InfinityException
from infinity.common import ConflictType
```

[↑ Back to docs](test_tc_py_docs.md)

### `conf`

```
    with cluster:
        cluster.add_node("node1", "conf/leader.toml")
        cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_tc_py_docs.md)

### `connection`

```
        assert (res.node_role == "leader")
        assert (res.node_status == "lost connection")
        # reconnect leader and check the status
```

[↑ Back to docs](test_tc_py_docs.md)

### `create`

```
    show node on n1 & n2->n1 leader, n2 follower;
    create table t1 on n1;
    insert data into t1 on n1;
```

[↑ Back to docs](test_tc_py_docs.md)

### `create_table`

```
        res = db1.drop_table(table_name, ConflictType.Ignore)
        table1 = db1.create_table(
            table_name, {"c1": {"type": "int"}, "c2":...
```

[↑ Back to docs](test_tc_py_docs.md)


## D

### `DataFrame`

```

        res_gt = pd.DataFrame(
            {
```

[↑ Back to docs](test_tc_py_docs.md)

### `data`

```
    create table t1 on n1;
    insert data into t1 on n1;
    select data t1 on n2;
```

[↑ Back to docs](test_tc_py_docs.md)

### `db1`

```
        table_name = "table1"
        db1 = infinity1.get_database("default_db")
        res = db1.drop_table(table_name, ConflictType.Ignore)
```

[↑ Back to docs](test_tc_py_docs.md)

### `db2`

```
        infinity2 = cluster.client("node2")
        db2 = infinity2.get_database("default_db")
        table2 = db2.get_table(table_name)
```

[↑ Back to docs](test_tc_py_docs.md)

### `def`

```

def test_tc1(cluster: InfinityCluster):
    '''
```

[↑ Back to docs](test_tc_py_docs.md)

### `default_db`

```
        table_name = "table1"
        db1 = infinity1.get_database("default_db")
        res = db1.drop_table(table_name, ConflictType.Ignore)
```

[↑ Back to docs](test_tc_py_docs.md)

### `drop`

```
    select data t1 on n1 and n2;
    drop t1 on n1;
    show table on n1 & n2;
```

[↑ Back to docs](test_tc_py_docs.md)

### `drop_table`

```
        db1 = infinity1.get_database("default_db")
        res = db1.drop_table(table_name, ConflictType.Ignore)
        table1 = db1.create_table(
```

[↑ Back to docs](test_tc_py_docs.md)

### `dtype`

```
from infinity_cluster import InfinityCluster
from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_tc_py_docs.md)


## E

### `ErrorCode`

```
import time
from infinity.errors import ErrorCode
from infinity.common import InfinityException
```

[↑ Back to docs](test_tc_py_docs.md)

### `error_code`

```
            print(e)
            assert (e.error_code == 7019)  # Not found node2

```

[↑ Back to docs](test_tc_py_docs.md)

### `errors`

```
import time
from infinity.errors import ErrorCode
from infinity.common import InfinityException
```

[↑ Back to docs](test_tc_py_docs.md)

### `except`

```
            table2.insert([{"c1": 1, "c2": [1.0, 2.0, 3.0, 4.0]}])
        except InfinityException as e:
            print(e)
```

[↑ Back to docs](test_tc_py_docs.md)

### `extra_result`

```

        res, extra_result = table1.output(["*"]).to_df()
        pd.testing.assert_frame_equal(res, res_gt)
```

[↑ Back to docs](test_tc_py_docs.md)


## F

### `fail`

```
    select data t1 on n2;
    try to insert data into t1 on n2; # fail
    n1->admin
```

[↑ Back to docs](test_tc_py_docs.md)

### `float`

```
        table1 = db1.create_table(
            table_name, {"c1": {"type": "int"}, "c2": {"type": "vector,4,float"}}
        )
```

[↑ Back to docs](test_tc_py_docs.md)

### `follower`

```
    show node->n1 leader;
    n2->follower
    show node on n1 & n2->n1 leader, n2 follower;
```

[↑ Back to docs](test_tc_py_docs.md)

### `for`

```
        )
        for i in range(10):
            table1.insert([{"c1": i, "c2": [1.0, 2.0, 3.0, 4.0]}])
```

[↑ Back to docs](test_tc_py_docs.md)

### `found`

```
            print(e)
            assert (e.error_code == 7019)  # Not found node2

```

[↑ Back to docs](test_tc_py_docs.md)

### `from`

```

from infinity_cluster import InfinityCluster
from numpy import dtype
```

[↑ Back to docs](test_tc_py_docs.md)


## G

### `get_database`

```
        table_name = "table1"
        db1 = infinity1.get_database("default_db")
        res = db1.drop_table(table_name, ConflictType.Ignore)
```

[↑ Back to docs](test_tc_py_docs.md)

### `get_table`

```
        db2 = infinity2.get_database("default_db")
        table2 = db2.get_table(table_name)
        res, extra_result = table2.output(["*"]).to_df()
```

[↑ Back to docs](test_tc_py_docs.md)


## I

### `Ignore`

```
        db1 = infinity1.get_database("default_db")
        res = db1.drop_table(table_name, ConflictType.Ignore)
        table1 = db1.create_table(
```

[↑ Back to docs](test_tc_py_docs.md)

### `InfinityCluster`

```

from infinity_cluster import InfinityCluster
from numpy import dtype
```

[↑ Back to docs](test_tc_py_docs.md)

### `InfinityException`

```
from infinity.errors import ErrorCode
from infinity.common import InfinityException
from infinity.common import ConflictType
```

[↑ Back to docs](test_tc_py_docs.md)

### `import`

```
import time

```

[↑ Back to docs](test_tc_py_docs.md)

### `infinity`

```

from infinity_cluster import InfinityCluster
from numpy import dtype
```

[↑ Back to docs](test_tc_py_docs.md)

### `infinity1`

```
        cluster.set_leader("node1")
        infinity1 = cluster.client("node1")
        res = infinity1.show_node("node1")
```

[↑ Back to docs](test_tc_py_docs.md)

### `infinity2`

```
        cluster.set_follower("node2")
        infinity2 = cluster.client("node2")
        res = infinity1.show_node("node1")
```

[↑ Back to docs](test_tc_py_docs.md)

### `infinity3`

```

        infinity3 = cluster.client("node3")
        cluster.set_learner("node3")
```

[↑ Back to docs](test_tc_py_docs.md)

### `infinity4`

```

        infinity4 = cluster.client("node4")
        cluster.set_learner("node4")
```

[↑ Back to docs](test_tc_py_docs.md)

### `infinity_cluster`

```

from infinity_cluster import InfinityCluster
from numpy import dtype
```

[↑ Back to docs](test_tc_py_docs.md)

### `insert`

```
    create table t1 on n1;
    insert data into t1 on n1;
    select data t1 on n2;
```

[↑ Back to docs](test_tc_py_docs.md)

### `int`

```
    create table t1 on n1;
    insert data into t1 on n1;
    select data t1 on n2;
```

[↑ Back to docs](test_tc_py_docs.md)

### `int32`

```
            }
        ).astype({"c1": dtype("int32"), "c2": dtype("object")})

```

[↑ Back to docs](test_tc_py_docs.md)

### `into`

```
    create table t1 on n1;
    insert data into t1 on n1;
    select data t1 on n2;
```

[↑ Back to docs](test_tc_py_docs.md)


## L

### `leader`

```
    n2: admin
    n1->leader
    show node->n1 leader;
```

[↑ Back to docs](test_tc_py_docs.md)

### `learner`

```
    n2->follower
    n3->learner
    n4->learner
```

[↑ Back to docs](test_tc_py_docs.md)

### `learner2`

```
        cluster.add_node("node3", "conf/learner.toml")
        cluster.add_node("node4", "conf/learner2.toml")
        cluster.set_admin("node1")
```

[↑ Back to docs](test_tc_py_docs.md)

### `lost`

```
        assert (res.node_role == "leader")
        assert (res.node_status == "lost connection")
        # reconnect leader and check the status
```

[↑ Back to docs](test_tc_py_docs.md)


## N

### `Not`

```
            print(e)
            assert (e.error_code == 7019)  # Not found node2

```

[↑ Back to docs](test_tc_py_docs.md)

### `node`

```
    n1->leader
    show node->n1 leader;
    n2->follower
```

[↑ Back to docs](test_tc_py_docs.md)

### `node1`

```
    with cluster:
        cluster.add_node("node1", "conf/leader.toml")
        cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_tc_py_docs.md)

### `node2`

```
        cluster.add_node("node1", "conf/leader.toml")
        cluster.add_node("node2", "conf/follower.toml")

```

[↑ Back to docs](test_tc_py_docs.md)

### `node3`

```
        cluster.add_node("node2", "conf/follower.toml")
        cluster.add_node("node3", "conf/learner.toml")
        cluster.add_node("node4", "conf...
```

[↑ Back to docs](test_tc_py_docs.md)

### `node4`

```
        cluster.add_node("node3", "conf/learner.toml")
        cluster.add_node("node4", "conf/learner2.toml")
        cluster.set_admin("node1")
```

[↑ Back to docs](test_tc_py_docs.md)

### `node_name`

```
        res = infinity1.show_node("node1")
        assert (res.node_name == "node1")
        assert (res.node_role == "leader")
```

[↑ Back to docs](test_tc_py_docs.md)

### `node_role`

```
        assert (res.node_name == "node1")
        assert (res.node_role == "leader")
        assert (res.node_status == "alive")
```

[↑ Back to docs](test_tc_py_docs.md)

### `node_status`

```
        assert (res.node_role == "leader")
        assert (res.node_status == "alive")

```

[↑ Back to docs](test_tc_py_docs.md)

### `nodes`

```
    show table on n1 & n2;
    shutdown all nodes;
    '''
```

[↑ Back to docs](test_tc_py_docs.md)

### `numpy`

```
from infinity_cluster import InfinityCluster
from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_tc_py_docs.md)


## O

### `object`

```
            }
        ).astype({"c1": dtype("int32"), "c2": dtype("object")})

```

[↑ Back to docs](test_tc_py_docs.md)

### `output`

```

        res, extra_result = table1.output(["*"]).to_df()
        pd.testing.assert_frame_equal(res, res_gt)
```

[↑ Back to docs](test_tc_py_docs.md)


## P

### `pandas`

```
from numpy import dtype
import pandas as pd
import time
```

[↑ Back to docs](test_tc_py_docs.md)

### `print`

```
        time.sleep(1)
        print("select in node2")

```

[↑ Back to docs](test_tc_py_docs.md)


## R

### `range`

```
        )
        for i in range(10):
            table1.insert([{"c1": i, "c2": [1.0, 2.0, 3.0, 4.0]}])
```

[↑ Back to docs](test_tc_py_docs.md)

### `reconnect`

```
        assert (res.node_status == "lost connection")
        # reconnect leader and check the status
        cluster.set_admin("node2")
```

[↑ Back to docs](test_tc_py_docs.md)

### `remove_node`

```
        time.sleep(1)
        cluster.remove_node("node2")
        cluster.remove_node("node1")
```

[↑ Back to docs](test_tc_py_docs.md)

### `res`

```
        infinity1 = cluster.client("node1")
        res = infinity1.show_node("node1")
        assert (res.node_name == "node1")
```

[↑ Back to docs](test_tc_py_docs.md)

### `res_gt`

```

        res_gt = pd.DataFrame(
            {
```

[↑ Back to docs](test_tc_py_docs.md)

### `rows`

```
    create table t1 on n1;
    insert several rows data;
    n2->follower
```

[↑ Back to docs](test_tc_py_docs.md)


## S

### `select`

```
    insert data into t1 on n1;
    select data t1 on n2;
    try to insert data into t1 on n2; # fail
```

[↑ Back to docs](test_tc_py_docs.md)

### `server`

```
        time.sleep(4)
        for server in [infinity1, infinity2, infinity3, infinity4]:
            res = server.show_node("node1")
```

[↑ Back to docs](test_tc_py_docs.md)

### `set_admin`

```

        cluster.set_admin("node1")
        time.sleep(1)
```

[↑ Back to docs](test_tc_py_docs.md)

### `set_follower`

```

        cluster.set_follower("node2")
        infinity2 = cluster.client("node2")
```

[↑ Back to docs](test_tc_py_docs.md)

### `set_leader`

```

        cluster.set_leader("node1")
        infinity1 = cluster.client("node1")
```

[↑ Back to docs](test_tc_py_docs.md)

### `set_learner`

```
        infinity3 = cluster.client("node3")
        cluster.set_learner("node3")

```

[↑ Back to docs](test_tc_py_docs.md)

### `several`

```
    create table t1 on n1;
    insert several rows data;
    n2->follower
```

[↑ Back to docs](test_tc_py_docs.md)

### `show`

```
    n1->leader
    show node->n1 leader;
    n2->follower
```

[↑ Back to docs](test_tc_py_docs.md)

### `show_node`

```
        infinity1 = cluster.client("node1")
        res = infinity1.show_node("node1")
        assert (res.node_name == "node1")
```

[↑ Back to docs](test_tc_py_docs.md)

### `show_table`

```
        try:
            db1.show_table(table_name)
        except InfinityException as e:
```

[↑ Back to docs](test_tc_py_docs.md)

### `shutdown`

```
    show table on n1 & n2;
    shutdown all nodes;
    '''
```

[↑ Back to docs](test_tc_py_docs.md)

### `sleep`

```

        time.sleep(1)
        print("select in node2")
```

[↑ Back to docs](test_tc_py_docs.md)

### `status`

```
        assert (res.node_role == "leader")
        assert (res.node_status == "alive")

```

[↑ Back to docs](test_tc_py_docs.md)


## T

### `table`

```
    show node on n1 & n2->n1 leader, n2 follower;
    create table t1 on n1;
    insert data into t1 on n1;
```

[↑ Back to docs](test_tc_py_docs.md)

### `table1`

```

        table_name = "table1"
        db1 = infinity1.get_database("default_db")
```

[↑ Back to docs](test_tc_py_docs.md)

### `table1_tc2`

```
        db1 = infinity1.get_database("default_db")
        table_name = "table1_tc2"
        db1.drop_table(table_name, ConflictType.Ignore)
```

[↑ Back to docs](test_tc_py_docs.md)

### `table2`

```
        db2 = infinity2.get_database("default_db")
        table2 = db2.get_table(table_name)
        res, extra_result = table2.output(["*"]).to_df()
```

[↑ Back to docs](test_tc_py_docs.md)

### `table_name`

```

        table_name = "table1"
        db1 = infinity1.get_database("default_db")
```

[↑ Back to docs](test_tc_py_docs.md)

### `tc1`

```

def test_tc1(cluster: InfinityCluster):
    '''
```

[↑ Back to docs](test_tc_py_docs.md)

### `tc2`

```

def test_tc2(cluster: InfinityCluster):
    '''
```

[↑ Back to docs](test_tc_py_docs.md)

### `test_tc1`

```

def test_tc1(cluster: InfinityCluster):
    '''
```

[↑ Back to docs](test_tc_py_docs.md)

### `test_tc2`

```

def test_tc2(cluster: InfinityCluster):
    '''
```

[↑ Back to docs](test_tc_py_docs.md)

### `testing`

```
        res, extra_result = table1.output(["*"]).to_df()
        pd.testing.assert_frame_equal(res, res_gt)

```

[↑ Back to docs](test_tc_py_docs.md)

### `the`

```
        assert (res.node_status == "lost connection")
        # reconnect leader and check the status
        cluster.set_admin("node2")
```

[↑ Back to docs](test_tc_py_docs.md)

### `time`

```
import time

```

[↑ Back to docs](test_tc_py_docs.md)

### `timeout`

```
    n1->admin
    show node on n2->n1 timeout, n2 follower;
    create table t2 on n2; # fail
```

[↑ Back to docs](test_tc_py_docs.md)

### `to_df`

```

        res, extra_result = table1.output(["*"]).to_df()
        pd.testing.assert_frame_equal(res, res_gt)
```

[↑ Back to docs](test_tc_py_docs.md)

### `toml`

```
    with cluster:
        cluster.add_node("node1", "conf/leader.toml")
        cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_tc_py_docs.md)

### `try`

```
    select data t1 on n2;
    try to insert data into t1 on n2; # fail
    n1->admin
```

[↑ Back to docs](test_tc_py_docs.md)

### `type`

```
from infinity_cluster import InfinityCluster
from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_tc_py_docs.md)


## V

### `vector`

```
        table1 = db1.create_table(
            table_name, {"c1": {"type": "int"}, "c2": {"type": "vector,4,float"}}
        )
```

[↑ Back to docs](test_tc_py_docs.md)


## W

### `with`

```
    '''
    with cluster:
        cluster.add_node("node1", "conf/leader.toml")
```

[↑ Back to docs](test_tc_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
