# Keywords Index: test_member_change.py

**Source:** `python/test_cluster/test_member_change.py`
**Total Keywords:** 131

---


## A

### `add_node`

```
    with cluster:
        cluster.add_node("node1", "conf/leader.toml")
        cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_member_change_py_docs.md)

### `admin`

```
    
    n1 -> admin
    n2 -> leader
```

[↑ Back to docs](test_member_change_py_docs.md)

### `alive`

```
        assert (res.node_role == "leader")
        assert (res.node_status == "alive")

```

[↑ Back to docs](test_member_change_py_docs.md)

### `args`

```

            t1 = RtnThread(target=shutdown_leader, args=(insert_time_in_sec, leader_shutdown,))
            t1.start()
```

[↑ Back to docs](test_member_change_py_docs.md)

### `assert`

```
        res = node1_client.show_node("node1")
        assert (res.node_name == "node1")
        assert (res.node_role == "leader")
```

[↑ Back to docs](test_member_change_py_docs.md)

### `assert_frame_equal`

```
                expected = pd.DataFrame({"c1": list(range(insert_line))}, dtype="int32")
                pd.testing.assert_frame_equal(res, expected)

```

[↑ Back to docs](test_member_change_py_docs.md)


## B

### `bool`

```
@pytest.mark.parametrize("leader_shutdown", [False])
def test_cluster_shutdown_and_recover(cluster: InfinityCluster, kill: bool, leader_shutdown: bool...
```

[↑ Back to docs](test_member_change_py_docs.md)


## C

### `ConflictType`

```
from infinity.common import InfinityException
from infinity.common import ConflictType
from database_operations import do_some_operations_cluster, cle...
```

[↑ Back to docs](test_member_change_py_docs.md)

### `case`

```

# FIXME: when running multiple times without clear_instance, this test case will fail.
def test_cluster_leader_follower_change(cluster : InfinityClus...
```

[↑ Back to docs](test_member_change_py_docs.md)

### `clear`

```
from infinity.common import ConflictType
from database_operations import do_some_operations_cluster, clear_instance
from infinity_http import infinity...
```

[↑ Back to docs](test_member_change_py_docs.md)

### `clear_instance`

```
from infinity.common import ConflictType
from database_operations import do_some_operations_cluster, clear_instance
from infinity_http import infinity...
```

[↑ Back to docs](test_member_change_py_docs.md)

### `client`

```
        cluster.set_follower("node2")
        node1_client = cluster.client("node1")
        node2_client = cluster.client("node2")
```

[↑ Back to docs](test_member_change_py_docs.md)

### `cluster`

```
import pytest
from infinity_cluster import InfinityCluster
from numpy import dtype
```

[↑ Back to docs](test_member_change_py_docs.md)

### `common`

```
from infinity.errors import ErrorCode
from infinity.common import InfinityException
from infinity.common import ConflictType
```

[↑ Back to docs](test_member_change_py_docs.md)

### `conf`

```
    with cluster:
        cluster.add_node("node1", "conf/leader.toml")
        cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_member_change_py_docs.md)

### `create_table`

```
            )
            table_n1 = infinity_n1.get_database("default_db").create_table(
                table_name, {"c1": {"type": "int"}}
```

[↑ Back to docs](test_member_change_py_docs.md)


## D

### `DataFrame`

```
                logger.debug(f"test_i: {i}, verify data, node_name: {node_name}")
                expected = pd.DataFrame({"c1": list(range(insert_lin...
```

[↑ Back to docs](test_member_change_py_docs.md)

### `data`

```
from infinity.common import ConflictType
from database_operations import do_some_operations_cluster, clear_instance
from infinity_http import infinity...
```

[↑ Back to docs](test_member_change_py_docs.md)

### `database_operations`

```
from infinity.common import ConflictType
from database_operations import do_some_operations_cluster, clear_instance
from infinity_http import infinity...
```

[↑ Back to docs](test_member_change_py_docs.md)

### `debug`

```
                    cluster.remove_node(cluster.leader_name, kill=kill)
                    logger.debug(
                        f"test_i: {i}, shutd...
```

[↑ Back to docs](test_member_change_py_docs.md)

### `def`

```
# FIXME: when running multiple times without clear_instance, this test case will fail.
def test_cluster_leader_follower_change(cluster : InfinityClust...
```

[↑ Back to docs](test_member_change_py_docs.md)

### `default_db`

```
            infinity_n1 = cluster.client("node1")
            infinity_n1.get_database("default_db").drop_table(
                table_name, ConflictT...
```

[↑ Back to docs](test_member_change_py_docs.md)

### `do_some_operations_cluster`

```
from infinity.common import ConflictType
from database_operations import do_some_operations_cluster, clear_instance
from infinity_http import infinity...
```

[↑ Back to docs](test_member_change_py_docs.md)

### `does`

```
    n2 : follower
    n1 does operations
    
```

[↑ Back to docs](test_member_change_py_docs.md)

### `drop_table`

```
            infinity_n1 = cluster.client("node1")
            infinity_n1.get_database("default_db").drop_table(
                table_name, ConflictT...
```

[↑ Back to docs](test_member_change_py_docs.md)

### `dtype`

```
from infinity_cluster import InfinityCluster
from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_member_change_py_docs.md)


## E

### `ErrorCode`

```
import time
from infinity.errors import ErrorCode
from infinity.common import InfinityException
```

[↑ Back to docs](test_member_change_py_docs.md)

### `Exception`

```
from infinity.errors import ErrorCode
from infinity.common import InfinityException
from infinity.common import ConflictType
```

[↑ Back to docs](test_member_change_py_docs.md)

### `else`

```
            leader_name = cluster.leader_name
            follower_name = "node2" if leader_name == "node1" else "node1"
            infinity_leader: ...
```

[↑ Back to docs](test_member_change_py_docs.md)

### `errors`

```
import time
from infinity.errors import ErrorCode
from infinity.common import InfinityException
```

[↑ Back to docs](test_member_change_py_docs.md)

### `except`

```
                        table_leader.insert([data])
                    except Exception:
                        if not shutdown:
```

[↑ Back to docs](test_member_change_py_docs.md)

### `expected`

```
                logger.debug(f"test_i: {i}, verify data, node_name: {node_name}")
                expected = pd.DataFrame({"c1": list(range(insert_lin...
```

[↑ Back to docs](test_member_change_py_docs.md)

### `extra_result`

```
                table = infinity.get_database("default_db").get_table(table_name)
                res, extra_result = table.output(["*"]).to_df()
    ...
```

[↑ Back to docs](test_member_change_py_docs.md)


## F

### `FIXME`

```

# FIXME: when running multiple times without clear_instance, this test case will fail.
def test_cluster_leader_follower_change(cluster : InfinityClus...
```

[↑ Back to docs](test_member_change_py_docs.md)

### `False`

```

@pytest.mark.parametrize("kill", [False, True])
@pytest.mark.parametrize("leader_shutdown", [False])
```

[↑ Back to docs](test_member_change_py_docs.md)

### `fail`

```

# FIXME: when running multiple times without clear_instance, this test case will fail.
def test_cluster_leader_follower_change(cluster : InfinityClus...
```

[↑ Back to docs](test_member_change_py_docs.md)

### `follower`

```
# FIXME: when running multiple times without clear_instance, this test case will fail.
def test_cluster_leader_follower_change(cluster : InfinityClust...
```

[↑ Back to docs](test_member_change_py_docs.md)

### `follower_config`

```
                # restart leader as follower
                follower_config = (
                    "conf/leader.toml" if leader_name == "node1" else...
```

[↑ Back to docs](test_member_change_py_docs.md)

### `follower_name`

```
            leader_name = cluster.leader_name
            follower_name = "node2" if leader_name == "node1" else "node1"
            infinity_leader: ...
```

[↑ Back to docs](test_member_change_py_docs.md)

### `for`

```

        for i in range(shutdown_num):
            shutdown = False
```

[↑ Back to docs](test_member_change_py_docs.md)

### `from`

```
import pytest
from infinity_cluster import InfinityCluster
from numpy import dtype
```

[↑ Back to docs](test_member_change_py_docs.md)


## G

### `get_database`

```
            infinity_n1 = cluster.client("node1")
            infinity_n1.get_database("default_db").drop_table(
                table_name, ConflictT...
```

[↑ Back to docs](test_member_change_py_docs.md)

### `get_table`

```
                nonlocal insert_line
                table_leader = infinity_leader.get_database("default_db").get_table(
                    table_na...
```

[↑ Back to docs](test_member_change_py_docs.md)


## I

### `Ignore`

```
            infinity_n1.get_database("default_db").drop_table(
                table_name, ConflictType.Ignore
            )
```

[↑ Back to docs](test_member_change_py_docs.md)

### `InfinityCluster`

```
import pytest
from infinity_cluster import InfinityCluster
from numpy import dtype
```

[↑ Back to docs](test_member_change_py_docs.md)

### `InfinityException`

```
from infinity.errors import ErrorCode
from infinity.common import InfinityException
from infinity.common import ConflictType
```

[↑ Back to docs](test_member_change_py_docs.md)

### `import`

```
import threading
import time
```

[↑ Back to docs](test_member_change_py_docs.md)

### `infinity`

```
import pytest
from infinity_cluster import InfinityCluster
from numpy import dtype
```

[↑ Back to docs](test_member_change_py_docs.md)

### `infinity_cluster`

```
import pytest
from infinity_cluster import InfinityCluster
from numpy import dtype
```

[↑ Back to docs](test_member_change_py_docs.md)

### `infinity_http`

```
from database_operations import do_some_operations_cluster, clear_instance
from infinity_http import infinity_http
from database_operations import ins...
```

[↑ Back to docs](test_member_change_py_docs.md)

### `infinity_leader`

```
            follower_name = "node2" if leader_name == "node1" else "node1"
            infinity_leader: infinity_http = cluster.client(leader_name)

```

[↑ Back to docs](test_member_change_py_docs.md)

### `infinity_n1`

```
        def init():
            infinity_n1 = cluster.client("node1")
            infinity_n1.get_database("default_db").drop_table(
```

[↑ Back to docs](test_member_change_py_docs.md)

### `init`

```
import pytest
from infinity_cluster import InfinityCluster
from numpy import dtype
```

[↑ Back to docs](test_member_change_py_docs.md)

### `insert`

```

        insert_line = 0
        insert_time_in_sec = 3
```

[↑ Back to docs](test_member_change_py_docs.md)

### `insert_data`

```

            def insert_data():
                nonlocal insert_line
```

[↑ Back to docs](test_member_change_py_docs.md)

### `insert_line`

```

        insert_line = 0
        insert_time_in_sec = 3
```

[↑ Back to docs](test_member_change_py_docs.md)

### `insert_time_in_sec`

```
        insert_line = 0
        insert_time_in_sec = 3
        shutdown_num = 10
```

[↑ Back to docs](test_member_change_py_docs.md)

### `instance_state`

```
from infinity_http import infinity_http
from database_operations import instance_state
from util import RtnThread
```

[↑ Back to docs](test_member_change_py_docs.md)

### `int`

```
            table_n1 = infinity_n1.get_database("default_db").create_table(
                table_name, {"c1": {"type": "int"}}
            )
```

[↑ Back to docs](test_member_change_py_docs.md)

### `int32`

```
                logger.debug(f"test_i: {i}, verify data, node_name: {node_name}")
                expected = pd.DataFrame({"c1": list(range(insert_lin...
```

[↑ Back to docs](test_member_change_py_docs.md)


## J

### `join`

```
            insert_data()
            t1.join()

```

[↑ Back to docs](test_member_change_py_docs.md)


## K

### `kill`

```

@pytest.mark.parametrize("kill", [False, True])
@pytest.mark.parametrize("leader_shutdown", [False])
```

[↑ Back to docs](test_member_change_py_docs.md)


## L

### `leader`

```
# FIXME: when running multiple times without clear_instance, this test case will fail.
def test_cluster_leader_follower_change(cluster : InfinityClust...
```

[↑ Back to docs](test_member_change_py_docs.md)

### `leader_name`

```
            shutdown = False
            leader_name = cluster.leader_name
            follower_name = "node2" if leader_name == "node1" else "node1"
```

[↑ Back to docs](test_member_change_py_docs.md)

### `leader_shutdown`

```
@pytest.mark.parametrize("kill", [False, True])
@pytest.mark.parametrize("leader_shutdown", [False])
def test_cluster_shutdown_and_recover(cluster: In...
```

[↑ Back to docs](test_member_change_py_docs.md)

### `leader_state`

```
        node2_client = cluster.client("node2")
        leader_state = instance_state(node1_client)

```

[↑ Back to docs](test_member_change_py_docs.md)

### `list`

```
                logger.debug(f"test_i: {i}, verify data, node_name: {node_name}")
                expected = pd.DataFrame({"c1": list(range(insert_lin...
```

[↑ Back to docs](test_member_change_py_docs.md)

### `logger`

```
    with cluster:
        logger = cluster.logger

```

[↑ Back to docs](test_member_change_py_docs.md)


## M

### `mark`

```

@pytest.mark.parametrize("kill", [False, True])
@pytest.mark.parametrize("leader_shutdown", [False])
```

[↑ Back to docs](test_member_change_py_docs.md)

### `multiple`

```

# FIXME: when running multiple times without clear_instance, this test case will fail.
def test_cluster_leader_follower_change(cluster : InfinityClus...
```

[↑ Back to docs](test_member_change_py_docs.md)


## N

### `node1`

```
    with cluster:
        cluster.add_node("node1", "conf/leader.toml")
        cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_member_change_py_docs.md)

### `node1_client`

```
        cluster.set_follower("node2")
        node1_client = cluster.client("node1")
        node2_client = cluster.client("node2")
```

[↑ Back to docs](test_member_change_py_docs.md)

### `node2`

```
        cluster.add_node("node1", "conf/leader.toml")
        cluster.add_node("node2", "conf/follower.toml")

```

[↑ Back to docs](test_member_change_py_docs.md)

### `node2_client`

```
        node1_client = cluster.client("node1")
        node2_client = cluster.client("node2")
        leader_state = instance_state(node1_client)
```

[↑ Back to docs](test_member_change_py_docs.md)

### `node_name`

```
        res = node1_client.show_node("node1")
        assert (res.node_name == "node1")
        assert (res.node_role == "leader")
```

[↑ Back to docs](test_member_change_py_docs.md)

### `node_role`

```
        assert (res.node_name == "node1")
        assert (res.node_role == "leader")
        assert (res.node_status == "alive")
```

[↑ Back to docs](test_member_change_py_docs.md)

### `node_status`

```
        assert (res.node_role == "leader")
        assert (res.node_status == "alive")

```

[↑ Back to docs](test_member_change_py_docs.md)

### `nonlocal`

```
            def shutdown_leader(sleep: int, shutdown_leader: bool):
                nonlocal shutdown
                time.sleep(sleep)
```

[↑ Back to docs](test_member_change_py_docs.md)

### `not`

```
                )
                while not shutdown:
                    data = {"c1": insert_line}
```

[↑ Back to docs](test_member_change_py_docs.md)

### `numpy`

```
from infinity_cluster import InfinityCluster
from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_member_change_py_docs.md)


## O

### `operations`

```
from infinity.common import ConflictType
from database_operations import do_some_operations_cluster, clear_instance
from infinity_http import infinity...
```

[↑ Back to docs](test_member_change_py_docs.md)

### `output`

```
                table = infinity.get_database("default_db").get_table(table_name)
                res, extra_result = table.output(["*"]).to_df()
    ...
```

[↑ Back to docs](test_member_change_py_docs.md)


## P

### `pandas`

```
from numpy import dtype
import pandas as pd
import time
```

[↑ Back to docs](test_member_change_py_docs.md)

### `parametrize`

```

@pytest.mark.parametrize("kill", [False, True])
@pytest.mark.parametrize("leader_shutdown", [False])
```

[↑ Back to docs](test_member_change_py_docs.md)

### `pytest`

```

import pytest
from infinity_cluster import InfinityCluster
```

[↑ Back to docs](test_member_change_py_docs.md)


## R

### `RtnThread`

```
from database_operations import instance_state
from util import RtnThread

```

[↑ Back to docs](test_member_change_py_docs.md)

### `raise`

```
                        if not shutdown:
                            raise
                        else:
```

[↑ Back to docs](test_member_change_py_docs.md)

### `range`

```

        for i in range(shutdown_num):
            shutdown = False
```

[↑ Back to docs](test_member_change_py_docs.md)

### `remove_node`

```
        clear_instance(leader_state, node2_client)
        cluster.remove_node("node1")
        cluster.remove_node("node2")
```

[↑ Back to docs](test_member_change_py_docs.md)

### `res`

```

        res = node1_client.show_node("node1")
        assert (res.node_name == "node1")
```

[↑ Back to docs](test_member_change_py_docs.md)

### `restart`

```
                cluster.set_leader(follower_name)
                # restart leader as follower
                follower_config = (
```

[↑ Back to docs](test_member_change_py_docs.md)

### `running`

```

# FIXME: when running multiple times without clear_instance, this test case will fail.
def test_cluster_leader_follower_change(cluster : InfinityClus...
```

[↑ Back to docs](test_member_change_py_docs.md)


## S

### `set_admin`

```

        cluster.set_admin("node1")
        cluster.set_leader("node2")
```

[↑ Back to docs](test_member_change_py_docs.md)

### `set_follower`

```
        cluster.set_leader("node1")
        cluster.set_follower("node2")
        node1_client = cluster.client("node1")
```

[↑ Back to docs](test_member_change_py_docs.md)

### `set_leader`

```

        cluster.set_leader("node1")
        cluster.set_follower("node2")
```

[↑ Back to docs](test_member_change_py_docs.md)

### `shape`

```
                res, extra_result = table.output(["*"]).to_df()
                if res.shape[0] == insert_line + 1:
                    insert_line +=...
```

[↑ Back to docs](test_member_change_py_docs.md)

### `show_node`

```

        res = node1_client.show_node("node1")
        assert (res.node_name == "node1")
```

[↑ Back to docs](test_member_change_py_docs.md)

### `shutdown`

```
@pytest.mark.parametrize("kill", [False, True])
@pytest.mark.parametrize("leader_shutdown", [False])
def test_cluster_shutdown_and_recover(cluster: In...
```

[↑ Back to docs](test_member_change_py_docs.md)

### `shutdown_leader`

```

            def shutdown_leader(sleep: int, shutdown_leader: bool):
                nonlocal shutdown
```

[↑ Back to docs](test_member_change_py_docs.md)

### `shutdown_num`

```
        insert_time_in_sec = 3
        shutdown_num = 10

```

[↑ Back to docs](test_member_change_py_docs.md)

### `sleep`

```
        cluster.add_node("node2", "conf/follower.toml")
        time.sleep(0.5)
        cluster.set_leader("node1")
```

[↑ Back to docs](test_member_change_py_docs.md)

### `start`

```
            t1 = RtnThread(target=shutdown_leader, args=(insert_time_in_sec, leader_shutdown,))
            t1.start()
            insert_data()
```

[↑ Back to docs](test_member_change_py_docs.md)

### `str`

```

            def verify_data(node_name: str):
                nonlocal insert_line
```

[↑ Back to docs](test_member_change_py_docs.md)


## T

### `True`

```

@pytest.mark.parametrize("kill", [False, True])
@pytest.mark.parametrize("leader_shutdown", [False])
```

[↑ Back to docs](test_member_change_py_docs.md)

### `table`

```

        table_name = "test_cluster_leader_shutdown_and_recover_in_follower"

```

[↑ Back to docs](test_member_change_py_docs.md)

### `table_leader`

```
                nonlocal insert_line
                table_leader = infinity_leader.get_database("default_db").get_table(
                    table_na...
```

[↑ Back to docs](test_member_change_py_docs.md)

### `table_n1`

```
            )
            table_n1 = infinity_n1.get_database("default_db").create_table(
                table_name, {"c1": {"type": "int"}}
```

[↑ Back to docs](test_member_change_py_docs.md)

### `table_name`

```

        table_name = "test_cluster_leader_shutdown_and_recover_in_follower"

```

[↑ Back to docs](test_member_change_py_docs.md)

### `target`

```

            t1 = RtnThread(target=shutdown_leader, args=(insert_time_in_sec, leader_shutdown,))
            t1.start()
```

[↑ Back to docs](test_member_change_py_docs.md)

### `test`

```

import pytest
from infinity_cluster import InfinityCluster
```

[↑ Back to docs](test_member_change_py_docs.md)

### `test_cluster_leader_follower_change`

```
# FIXME: when running multiple times without clear_instance, this test case will fail.
def test_cluster_leader_follower_change(cluster : InfinityClust...
```

[↑ Back to docs](test_member_change_py_docs.md)

### `test_cluster_leader_shutdown_and_recover_in_follower`

```

        table_name = "test_cluster_leader_shutdown_and_recover_in_follower"

```

[↑ Back to docs](test_member_change_py_docs.md)

### `test_cluster_shutdown_and_recover`

```
@pytest.mark.parametrize("leader_shutdown", [False])
def test_cluster_shutdown_and_recover(cluster: InfinityCluster, kill: bool, leader_shutdown: bool...
```

[↑ Back to docs](test_member_change_py_docs.md)

### `test_i`

```
                    logger.debug(
                        f"test_i: {i}, shutdown leader {leader_name}, insert_line: {insert_line}"
                  ...
```

[↑ Back to docs](test_member_change_py_docs.md)

### `testing`

```
                expected = pd.DataFrame({"c1": list(range(insert_line))}, dtype="int32")
                pd.testing.assert_frame_equal(res, expected)

```

[↑ Back to docs](test_member_change_py_docs.md)

### `this`

```

# FIXME: when running multiple times without clear_instance, this test case will fail.
def test_cluster_leader_follower_change(cluster : InfinityClus...
```

[↑ Back to docs](test_member_change_py_docs.md)

### `threading`

```
import threading
import time
```

[↑ Back to docs](test_member_change_py_docs.md)

### `time`

```
import threading
import time

```

[↑ Back to docs](test_member_change_py_docs.md)

### `times`

```

# FIXME: when running multiple times without clear_instance, this test case will fail.
def test_cluster_leader_follower_change(cluster : InfinityClus...
```

[↑ Back to docs](test_member_change_py_docs.md)

### `to_df`

```
                table = infinity.get_database("default_db").get_table(table_name)
                res, extra_result = table.output(["*"]).to_df()
    ...
```

[↑ Back to docs](test_member_change_py_docs.md)

### `toml`

```
    with cluster:
        cluster.add_node("node1", "conf/leader.toml")
        cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_member_change_py_docs.md)

### `try`

```
                    data = {"c1": insert_line}
                    try:
                        table_leader.insert([data])
```

[↑ Back to docs](test_member_change_py_docs.md)

### `type`

```
from infinity_cluster import InfinityCluster
from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_member_change_py_docs.md)


## U

### `util`

```
from database_operations import instance_state
from util import RtnThread

```

[↑ Back to docs](test_member_change_py_docs.md)


## V

### `verify`

```

            def verify_data(node_name: str):
                nonlocal insert_line
```

[↑ Back to docs](test_member_change_py_docs.md)

### `verify_data`

```

            def verify_data(node_name: str):
                nonlocal insert_line
```

[↑ Back to docs](test_member_change_py_docs.md)


## W

### `when`

```

# FIXME: when running multiple times without clear_instance, this test case will fail.
def test_cluster_leader_follower_change(cluster : InfinityClus...
```

[↑ Back to docs](test_member_change_py_docs.md)

### `while`

```
                )
                while not shutdown:
                    data = {"c1": insert_line}
```

[↑ Back to docs](test_member_change_py_docs.md)

### `will`

```

# FIXME: when running multiple times without clear_instance, this test case will fail.
def test_cluster_leader_follower_change(cluster : InfinityClus...
```

[↑ Back to docs](test_member_change_py_docs.md)

### `with`

```

# FIXME: when running multiple times without clear_instance, this test case will fail.
def test_cluster_leader_follower_change(cluster : InfinityClus...
```

[↑ Back to docs](test_member_change_py_docs.md)

### `without`

```

# FIXME: when running multiple times without clear_instance, this test case will fail.
def test_cluster_leader_follower_change(cluster : InfinityClus...
```

[↑ Back to docs](test_member_change_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
