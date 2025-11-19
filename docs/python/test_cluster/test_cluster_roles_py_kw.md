# Keywords Index: test_cluster_roles.py

**Source:** `python/test_cluster/test_cluster_roles.py`
**Total Keywords:** 81

---


## A

### `add_node`

```
    with cluster:
        cluster.add_node("node1", "conf/leader.toml")
        cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `alive`

```
        res = node1_client.show_node("node1")
        expected = database_result(node_name="node1", node_role="leader", node_status="alive")
        a...
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `all`

```
    connect to a leader
    check all node in the cluster
    '''
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `and`

```
from numpy import dtype
import pandas as pd
import time
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `assert`

```
        expected = database_result(node_name="node1", node_role="leader", node_status="alive")
        assert res == expected

```

[↑ Back to docs](test_cluster_roles_py_docs.md)


## C

### `ConflictType`

```
from infinity.common import InfinityException
from infinity.common import ConflictType
from database_operations import do_some_operations_cluster, ins...
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `can`

```
    '''
    leader can't do:
    remove itself from the cluster
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `check`

```
    node2 try disconnect and then connect
    check the presence of node2
    '''
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `clear_instance`

```
from infinity.common import ConflictType
from database_operations import do_some_operations_cluster, instance_state, clear_instance
from infinity_http...
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `client`

```
        cluster.set_follower("node2")
        node1_client = cluster.client("node1")
        node2_client = cluster.client("node2")
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `cluster`

```
import pytest
from infinity_cluster import InfinityCluster
from numpy import dtype
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `common`

```
from infinity.errors import ErrorCode
from infinity.common import InfinityException
from infinity.common import ConflictType
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `conf`

```
    with cluster:
        cluster.add_node("node1", "conf/leader.toml")
        cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `connect`

```

    node2 try disconnect and then connect
    check the presence of node2
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `connecting`

```
    a follower/learner can't do:
    try to switch to follower/learner connecting to a non-leader node
    remove node
```

[↑ Back to docs](test_cluster_roles_py_docs.md)


## D

### `data`

```
from infinity.common import ConflictType
from database_operations import do_some_operations_cluster, instance_state, clear_instance
from infinity_http...
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `database_operations`

```
from infinity.common import ConflictType
from database_operations import do_some_operations_cluster, instance_state, clear_instance
from infinity_http...
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `database_result`

```
from database_operations import do_some_operations_cluster, instance_state, clear_instance
from infinity_http import database_result
import logging
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `def`

```

def test_leader(cluster : InfinityCluster):
    '''
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `directly`

```
    remove itself from the cluster
    switch directly to follower or learner
    '''
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `disconnect`

```

    node2 try disconnect and then connect
    check the presence of node2
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `do_some_operations_cluster`

```
from infinity.common import ConflictType
from database_operations import do_some_operations_cluster, instance_state, clear_instance
from infinity_http...
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `dtype`

```
from infinity_cluster import InfinityCluster
from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_cluster_roles_py_docs.md)


## E

### `ErrorCode`

```
import time
from infinity.errors import ErrorCode
from infinity.common import InfinityException
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `errors`

```
import time
from infinity.errors import ErrorCode
from infinity.common import InfinityException
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `expected`

```
        res = node1_client.show_node("node1")
        expected = database_result(node_name="node1", node_role="leader", node_status="alive")
        a...
```

[↑ Back to docs](test_cluster_roles_py_docs.md)


## F

### `follower`

```
    node1 leader
    node2 follower

```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `from`

```
import pytest
from infinity_cluster import InfinityCluster
from numpy import dtype
```

[↑ Back to docs](test_cluster_roles_py_docs.md)


## I

### `InfinityCluster`

```
import pytest
from infinity_cluster import InfinityCluster
from numpy import dtype
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `InfinityException`

```
from infinity.errors import ErrorCode
from infinity.common import InfinityException
from infinity.common import ConflictType
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `import`

```
import time

```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `infinity`

```
import pytest
from infinity_cluster import InfinityCluster
from numpy import dtype
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `infinity_cluster`

```
import pytest
from infinity_cluster import InfinityCluster
from numpy import dtype
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `infinity_http`

```
from database_operations import do_some_operations_cluster, instance_state, clear_instance
from infinity_http import database_result
import logging
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `instance_state`

```
from infinity.common import ConflictType
from database_operations import do_some_operations_cluster, instance_state, clear_instance
from infinity_http...
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `itself`

```
    leader can't do:
    remove itself from the cluster
    switch directly to follower or learner
```

[↑ Back to docs](test_cluster_roles_py_docs.md)


## L

### `leader`

```

def test_leader(cluster : InfinityCluster):
    '''
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `leader_addr`

```

        leader_ip, leader_port = cluster.leader_addr()
        node2_client.set_role_follower("node2", f"{leader_ip}:{leader_port}")
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `leader_ip`

```

        leader_ip, leader_port = cluster.leader_addr()
        node2_client.set_role_follower("node2", f"{leader_ip}:{leader_port}")
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `leader_port`

```

        leader_ip, leader_port = cluster.leader_addr()
        node2_client.set_role_follower("node2", f"{leader_ip}:{leader_port}")
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `leader_state`

```
        cluster.set_follower("node2")
        leader_state = instance_state(node1_client)

```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `learner`

```
    remove itself from the cluster
    switch directly to follower or learner
    '''
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `logging`

```
from infinity_http import database_result
import logging

```

[↑ Back to docs](test_cluster_roles_py_docs.md)


## N

### `node`

```
    '''
    node1 leader
    node2 follower
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `node1`

```
    '''
    node1 leader
    node2 follower
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `node1_client`

```
        cluster.set_follower("node2")
        node1_client = cluster.client("node1")
        node2_client = cluster.client("node2")
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `node2`

```
    node1 leader
    node2 follower

```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `node2_client`

```
        node1_client = cluster.client("node1")
        node2_client = cluster.client("node2")

```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `node_name`

```
        res = node1_client.show_node("node1")
        expected = database_result(node_name="node1", node_role="leader", node_status="alive")
        a...
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `node_role`

```
        res = node1_client.show_node("node1")
        expected = database_result(node_name="node1", node_role="leader", node_status="alive")
        a...
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `node_status`

```
        res = node1_client.show_node("node1")
        expected = database_result(node_name="node1", node_role="leader", node_status="alive")
        a...
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `non`

```
    a follower/learner can't do:
    try to switch to follower/learner connecting to a non-leader node
    remove node
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `numpy`

```
from infinity_cluster import InfinityCluster
from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_cluster_roles_py_docs.md)


## P

### `pandas`

```
from numpy import dtype
import pandas as pd
import time
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `presence`

```
    node2 try disconnect and then connect
    check the presence of node2
    '''
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `pytest`

```

import pytest
from infinity_cluster import InfinityCluster
```

[↑ Back to docs](test_cluster_roles_py_docs.md)


## R

### `raises`

```
        node1_client.remove_node("node2")
        with pytest.raises(InfinityException) as e:
            node1_client.show_node("node2")
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `remove`

```

        node1_client.remove_node("node2")
        with pytest.raises(InfinityException) as e:
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `remove_node`

```

        node1_client.remove_node("node2")
        with pytest.raises(InfinityException) as e:
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `res`

```
from database_operations import do_some_operations_cluster, instance_state, clear_instance
from infinity_http import database_result
import logging
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `res1`

```

        res1 = node1_client.show_nodes()
        res2 = node2_client.show_nodes()
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `res2`

```
        res1 = node1_client.show_nodes()
        res2 = node2_client.show_nodes()
        assert res1 == res2
```

[↑ Back to docs](test_cluster_roles_py_docs.md)


## S

### `set_follower`

```
        cluster.set_leader("node1")
        cluster.set_follower("node2")
        node1_client = cluster.client("node1")
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `set_leader`

```

        cluster.set_leader("node1")
        cluster.set_follower("node2")
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `set_role_follower`

```
        leader_ip, leader_port = cluster.leader_addr()
        node2_client.set_role_follower("node2", f"{leader_ip}:{leader_port}")

```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `show_node`

```

        res = node1_client.show_node("node1")
        expected = database_result(node_name="node1", node_role="leader", node_status="alive")
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `show_nodes`

```

        res1 = node1_client.show_nodes()
        res2 = node2_client.show_nodes()
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `switch`

```
    remove itself from the cluster
    switch directly to follower or learner
    '''
```

[↑ Back to docs](test_cluster_roles_py_docs.md)


## T

### `test_followerlearner`

```

def test_followerlearner(cluster : InfinityCluster):
    '''
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `test_followerlearner_failed`

```

def test_followerlearner_failed(cluster : InfinityCluster):
    '''
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `test_leader`

```

def test_leader(cluster : InfinityCluster):
    '''
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `test_leader_failed`

```

def test_leader_failed(cluster : InfinityCluster):
    '''
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `the`

```

    node2 try disconnect and then connect
    check the presence of node2
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `then`

```

    node2 try disconnect and then connect
    check the presence of node2
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `time`

```
import time

```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `toml`

```
    with cluster:
        cluster.add_node("node1", "conf/leader.toml")
        cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `tries`

```
    remove node
    tries to write data
    '''
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `try`

```

    node2 try disconnect and then connect
    check the presence of node2
```

[↑ Back to docs](test_cluster_roles_py_docs.md)


## V

### `ValueError`

```

        with pytest.raises(ValueError) as e:
            cluster.set_follower("node2")
```

[↑ Back to docs](test_cluster_roles_py_docs.md)


## W

### `with`

```
    '''
    with cluster:
        cluster.add_node("node1", "conf/leader.toml")
```

[↑ Back to docs](test_cluster_roles_py_docs.md)

### `write`

```
    remove node
    tries to write data
    '''
```

[↑ Back to docs](test_cluster_roles_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
