# Keywords Index: test_single_node.py

**Source:** `python/test_cluster/test_single_node.py`
**Total Keywords:** 40

---


## A

### `add_node`

```
    with cluster:
        cluster.add_node("test", "conf/leader.toml")
        test_client = cluster.client("test")
```

[↑ Back to docs](test_single_node_py_docs.md)

### `admin`

```

def test_admin2standalone(cluster: InfinityCluster):
    '''
```

[↑ Back to docs](test_single_node_py_docs.md)

### `alive`

```
        assert test_client.show_node("test").node_name == "test"
        assert test_client.show_node("test").node_status == "alive"
        do_some_o...
```

[↑ Back to docs](test_single_node_py_docs.md)

### `assert`

```
        test_client = cluster.client("test")
        assert test_client.show_current_node().node_role == "admin"

```

[↑ Back to docs](test_single_node_py_docs.md)


## C

### `clear_instance`

```
import time
from database_operations import do_some_operations, instance_state, clear_instance

```

[↑ Back to docs](test_single_node_py_docs.md)

### `client`

```
        cluster.add_node("test", "conf/leader.toml")
        test_client = cluster.client("test")
        assert test_client.show_current_node().node_...
```

[↑ Back to docs](test_single_node_py_docs.md)

### `cluster`

```
from infinity_cluster import InfinityCluster
import time
```

[↑ Back to docs](test_single_node_py_docs.md)

### `conf`

```
    with cluster:
        cluster.add_node("test", "conf/leader.toml")
        test_client = cluster.client("test")
```

[↑ Back to docs](test_single_node_py_docs.md)


## D

### `database_operations`

```
import time
from database_operations import do_some_operations, instance_state, clear_instance

```

[↑ Back to docs](test_single_node_py_docs.md)

### `def`

```

def test_admin2standalone(cluster: InfinityCluster):
    '''
```

[↑ Back to docs](test_single_node_py_docs.md)

### `do_some_operations`

```
import time
from database_operations import do_some_operations, instance_state, clear_instance

```

[↑ Back to docs](test_single_node_py_docs.md)


## F

### `from`

```
from infinity_cluster import InfinityCluster
import time
```

[↑ Back to docs](test_single_node_py_docs.md)


## I

### `InfinityCluster`

```
from infinity_cluster import InfinityCluster
import time
```

[↑ Back to docs](test_single_node_py_docs.md)

### `import`

```
from infinity_cluster import InfinityCluster
import time
```

[↑ Back to docs](test_single_node_py_docs.md)

### `infinity_cluster`

```
from infinity_cluster import InfinityCluster
import time
```

[↑ Back to docs](test_single_node_py_docs.md)

### `infinity_conf`

```
    with cluster:
        cluster.add_node("test", "conf/infinity_conf.toml")
        test_client = cluster.client("test")
```

[↑ Back to docs](test_single_node_py_docs.md)

### `infinity_minio_conf`

```
    with cluster:
        cluster.add_node("test", "conf/infinity_minio_conf.toml")
        test_client = cluster.client("test")
```

[↑ Back to docs](test_single_node_py_docs.md)

### `instance_state`

```
import time
from database_operations import do_some_operations, instance_state, clear_instance

```

[↑ Back to docs](test_single_node_py_docs.md)


## L

### `leader`

```
    with cluster:
        cluster.add_node("test", "conf/leader.toml")
        test_client = cluster.client("test")
```

[↑ Back to docs](test_single_node_py_docs.md)


## N

### `node_name`

```
        assert test_client.show_node("test").node_role == "leader"
        assert test_client.show_node("test").node_name == "test"
        assert tes...
```

[↑ Back to docs](test_single_node_py_docs.md)

### `node_role`

```
        test_client = cluster.client("test")
        assert test_client.show_current_node().node_role == "admin"

```

[↑ Back to docs](test_single_node_py_docs.md)

### `node_status`

```
        assert test_client.show_node("test").node_name == "test"
        assert test_client.show_node("test").node_status == "alive"
        do_some_o...
```

[↑ Back to docs](test_single_node_py_docs.md)


## O

### `operations`

```
import time
from database_operations import do_some_operations, instance_state, clear_instance

```

[↑ Back to docs](test_single_node_py_docs.md)


## R

### `remove_node`

```
        clear_instance(state, test_client)
        cluster.remove_node("test")

```

[↑ Back to docs](test_single_node_py_docs.md)


## S

### `set_admin`

```

        cluster.set_admin("test") 
        assert test_client.show_current_node().node_role == "admin"
```

[↑ Back to docs](test_single_node_py_docs.md)

### `set_leader`

```

        cluster.set_leader("test")
        assert test_client.show_node("test").node_role == "leader"
```

[↑ Back to docs](test_single_node_py_docs.md)

### `set_standalone`

```

        cluster.set_standalone("test")
        state = instance_state(test_client)
```

[↑ Back to docs](test_single_node_py_docs.md)

### `show_current_node`

```
        test_client = cluster.client("test")
        assert test_client.show_current_node().node_role == "admin"

```

[↑ Back to docs](test_single_node_py_docs.md)

### `show_node`

```
        cluster.set_leader("test")
        assert test_client.show_node("test").node_role == "leader"
        assert test_client.show_node("test").nod...
```

[↑ Back to docs](test_single_node_py_docs.md)

### `standalone`

```

def test_admin2standalone(cluster: InfinityCluster):
    '''
```

[↑ Back to docs](test_single_node_py_docs.md)

### `state`

```
import time
from database_operations import do_some_operations, instance_state, clear_instance

```

[↑ Back to docs](test_single_node_py_docs.md)


## T

### `test`

```

def test_admin2standalone(cluster: InfinityCluster):
    '''
```

[↑ Back to docs](test_single_node_py_docs.md)

### `test_admin2standalone`

```

def test_admin2standalone(cluster: InfinityCluster):
    '''
```

[↑ Back to docs](test_single_node_py_docs.md)

### `test_admin2standalone2admin2leader`

```

def test_admin2standalone2admin2leader(cluster: InfinityCluster):
    '''
```

[↑ Back to docs](test_single_node_py_docs.md)

### `test_client`

```
        cluster.add_node("test", "conf/leader.toml")
        test_client = cluster.client("test")
        assert test_client.show_current_node().node_...
```

[↑ Back to docs](test_single_node_py_docs.md)

### `test_standalone2admin`

```

def test_standalone2admin(cluster: InfinityCluster):
    '''
```

[↑ Back to docs](test_single_node_py_docs.md)

### `test_standalone2admin2leader2admin`

```

def test_standalone2admin2leader2admin(cluster: InfinityCluster):
    '''
```

[↑ Back to docs](test_single_node_py_docs.md)

### `time`

```
from infinity_cluster import InfinityCluster
import time
from database_operations import do_some_operations, instance_state, clear_instance
```

[↑ Back to docs](test_single_node_py_docs.md)

### `toml`

```
    with cluster:
        cluster.add_node("test", "conf/leader.toml")
        test_client = cluster.client("test")
```

[↑ Back to docs](test_single_node_py_docs.md)


## W

### `with`

```
    '''
    with cluster:
        cluster.add_node("test", "conf/leader.toml")
```

[↑ Back to docs](test_single_node_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
