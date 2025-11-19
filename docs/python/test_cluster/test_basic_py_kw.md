# Keywords Index: test_basic.py

**Source:** `python/test_cluster/test_basic.py`
**Total Keywords:** 63

---


## A

### `add_node`

```
    with cluster:
        cluster.add_node("test", "conf/leader.toml")
        infinity1 = cluster.client("test")
```

[↑ Back to docs](test_basic_py_docs.md)

### `admin`

```

def test_admin(cluster: InfinityCluster):
    with cluster:
```

[↑ Back to docs](test_basic_py_docs.md)

### `assert`

```
        infinity1 = cluster.client("test")
        assert infinity1 is not None
        res = infinity1.show_current_node()
```

[↑ Back to docs](test_basic_py_docs.md)


## B

### `block_peer_net`

```

#         cluster.block_peer_net("node2")
#         time.sleep(0.1)
```

[↑ Back to docs](test_basic_py_docs.md)


## C

### `clear`

```

#     cluster.clear()

```

[↑ Back to docs](test_basic_py_docs.md)

### `client`

```
        cluster.add_node("test", "conf/leader.toml")
        infinity1 = cluster.client("test")
        assert infinity1 is not None
```

[↑ Back to docs](test_basic_py_docs.md)

### `cluster`

```
import pytest
from infinity_cluster import InfinityCluster
from mocked_infinity_cluster import MockInfinityCluster
```

[↑ Back to docs](test_basic_py_docs.md)

### `conf`

```
    with cluster:
        cluster.add_node("test", "conf/leader.toml")
        infinity1 = cluster.client("test")
```

[↑ Back to docs](test_basic_py_docs.md)

### `connect`

```

#         cluster.disconnect("node2")
#         time.sleep(0.1)
```

[↑ Back to docs](test_basic_py_docs.md)

### `create_database`

```

        test_client.create_database("db1")
        test_client.drop_database("db1")
```

[↑ Back to docs](test_basic_py_docs.md)


## D

### `DockerInfinityCluster`

```
# @pytest.mark.docker
# def test_docker(docker_cluster: DockerInfinityCluster):
#     cluster = docker_cluster
```

[↑ Back to docs](test_basic_py_docs.md)

### `db1`

```

        test_client.create_database("db1")
        test_client.drop_database("db1")
```

[↑ Back to docs](test_basic_py_docs.md)

### `db_names`

```
#     res = cluster.client("node1").list_databases()
#     print(res.db_names)

```

[↑ Back to docs](test_basic_py_docs.md)

### `def`

```

def test_admin(cluster: InfinityCluster):
    with cluster:
```

[↑ Back to docs](test_basic_py_docs.md)

### `disconnect`

```

#         cluster.disconnect("node2")
#         time.sleep(0.1)
```

[↑ Back to docs](test_basic_py_docs.md)

### `docker`

```

# @pytest.mark.docker
# def test_docker(docker_cluster: DockerInfinityCluster):
```

[↑ Back to docs](test_basic_py_docs.md)

### `docker_cluster`

```
# @pytest.mark.docker
# def test_docker(docker_cluster: DockerInfinityCluster):
#     cluster = docker_cluster
```

[↑ Back to docs](test_basic_py_docs.md)

### `drop_database`

```
        test_client.create_database("db1")
        test_client.drop_database("db1")

```

[↑ Back to docs](test_basic_py_docs.md)


## F

### `failed`

```

# # n1 admin, n2 admin, n2 connect n1 as follower-> failed, n2 connect n1 as learner-> failed
# # n1 leader, n2 follower, n3 connect n2 as follower->...
```

[↑ Back to docs](test_basic_py_docs.md)

### `follower`

```
        cluster.add_node("node1", "conf/leader.toml")
        cluster.add_node("node2", "conf/follower.toml")

```

[↑ Back to docs](test_basic_py_docs.md)

### `from`

```
import pytest
from infinity_cluster import InfinityCluster
from mocked_infinity_cluster import MockInfinityCluster
```

[↑ Back to docs](test_basic_py_docs.md)


## I

### `InfinityCluster`

```
import pytest
from infinity_cluster import InfinityCluster
from mocked_infinity_cluster import MockInfinityCluster
```

[↑ Back to docs](test_basic_py_docs.md)

### `import`

```
import time

```

[↑ Back to docs](test_basic_py_docs.md)

### `infinity1`

```
        cluster.add_node("test", "conf/leader.toml")
        infinity1 = cluster.client("test")
        assert infinity1 is not None
```

[↑ Back to docs](test_basic_py_docs.md)

### `infinity_cluster`

```
import pytest
from infinity_cluster import InfinityCluster
from mocked_infinity_cluster import MockInfinityCluster
```

[↑ Back to docs](test_basic_py_docs.md)

### `init`

```
import pytest
from infinity_cluster import InfinityCluster
from mocked_infinity_cluster import MockInfinityCluster
```

[↑ Back to docs](test_basic_py_docs.md)


## L

### `leader`

```
    with cluster:
        cluster.add_node("test", "conf/leader.toml")
        infinity1 = cluster.client("test")
```

[↑ Back to docs](test_basic_py_docs.md)

### `learner`

```

# # n1 admin, n2 admin, n2 connect n1 as follower-> failed, n2 connect n1 as learner-> failed
# # n1 leader, n2 follower, n3 connect n2 as follower->...
```

[↑ Back to docs](test_basic_py_docs.md)

### `list_databases`

```

#     res = cluster.client("node1").list_databases()
#     print(res.db_names)
```

[↑ Back to docs](test_basic_py_docs.md)


## M

### `MockInfinityCluster`

```
from infinity_cluster import InfinityCluster
from mocked_infinity_cluster import MockInfinityCluster
import time
```

[↑ Back to docs](test_basic_py_docs.md)

### `mark`

```

# @pytest.mark.docker
# def test_docker(docker_cluster: DockerInfinityCluster):
```

[↑ Back to docs](test_basic_py_docs.md)

### `mock_cluster`

```

# def test_mock(mock_cluster: MockInfinityCluster):
#     cluster = mock_cluster
```

[↑ Back to docs](test_basic_py_docs.md)

### `mocked_infinity_cluster`

```
from infinity_cluster import InfinityCluster
from mocked_infinity_cluster import MockInfinityCluster
import time
```

[↑ Back to docs](test_basic_py_docs.md)


## N

### `None`

```
        infinity1 = cluster.client("test")
        assert infinity1 is not None
        res = infinity1.show_current_node()
```

[↑ Back to docs](test_basic_py_docs.md)

### `node1`

```
    with cluster:
        cluster.add_node("node1", "conf/leader.toml")
        cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_basic_py_docs.md)

### `node2`

```
        cluster.add_node("node1", "conf/leader.toml")
        cluster.add_node("node2", "conf/follower.toml")

```

[↑ Back to docs](test_basic_py_docs.md)

### `node_name`

```
        res = infinity1.show_current_node()
        print(res.node_name)
        assert (res.node_role == "admin")
```

[↑ Back to docs](test_basic_py_docs.md)

### `node_role`

```
        print(res.node_name)
        assert (res.node_role == "admin")

```

[↑ Back to docs](test_basic_py_docs.md)

### `nodes`

```

#     print("init nodes")

```

[↑ Back to docs](test_basic_py_docs.md)

### `not`

```
        infinity1 = cluster.client("test")
        assert infinity1 is not None
        res = infinity1.show_current_node()
```

[↑ Back to docs](test_basic_py_docs.md)


## P

### `print`

```
        res = infinity1.show_current_node()
        print(res.node_name)
        assert (res.node_role == "admin")
```

[↑ Back to docs](test_basic_py_docs.md)

### `pytest`

```

import pytest
from infinity_cluster import InfinityCluster
```

[↑ Back to docs](test_basic_py_docs.md)

### `pytest_parallel_infinity_conf`

```
    with cluster:
        cluster.add_node("test", "conf/pytest_parallel_infinity_conf.toml")
        cluster.set_standalone("test")
```

[↑ Back to docs](test_basic_py_docs.md)


## R

### `reconnect`

```
#         time.sleep(0.1)
#         cluster.reconnect("node2")

```

[↑ Back to docs](test_basic_py_docs.md)

### `remove`

```

        cluster.remove_node("node2")
        cluster.remove_node("node1")
```

[↑ Back to docs](test_basic_py_docs.md)

### `remove_node`

```

        cluster.remove_node("node2")
        cluster.remove_node("node1")
```

[↑ Back to docs](test_basic_py_docs.md)

### `res`

```
        assert infinity1 is not None
        res = infinity1.show_current_node()
        print(res.node_name)
```

[↑ Back to docs](test_basic_py_docs.md)

### `restore_peer_net`

```
#         time.sleep(0.1)
#         cluster.restore_peer_net("node2")

```

[↑ Back to docs](test_basic_py_docs.md)


## S

### `set_follower`

```
        cluster.set_leader("node1")
        cluster.set_follower("node2")

```

[↑ Back to docs](test_basic_py_docs.md)

### `set_leader`

```

        cluster.set_leader("node1")
        cluster.set_follower("node2")
```

[↑ Back to docs](test_basic_py_docs.md)

### `set_standalone`

```
        cluster.add_node("test", "conf/pytest_parallel_infinity_conf.toml")
        cluster.set_standalone("test")
        test_client = cluster.clien...
```

[↑ Back to docs](test_basic_py_docs.md)

### `show_current_node`

```
        assert infinity1 is not None
        res = infinity1.show_current_node()
        print(res.node_name)
```

[↑ Back to docs](test_basic_py_docs.md)

### `sleep`

```

        time.sleep(1)

```

[↑ Back to docs](test_basic_py_docs.md)


## T

### `test`

```

import pytest
from infinity_cluster import InfinityCluster
```

[↑ Back to docs](test_basic_py_docs.md)

### `test_0`

```

def test_0(cluster: InfinityCluster):
    with cluster:
```

[↑ Back to docs](test_basic_py_docs.md)

### `test_admin`

```

def test_admin(cluster: InfinityCluster):
    with cluster:
```

[↑ Back to docs](test_basic_py_docs.md)

### `test_client`

```
        cluster.set_standalone("test")
        test_client = cluster.client("test")
        assert test_client is not None
```

[↑ Back to docs](test_basic_py_docs.md)

### `test_docker`

```
# @pytest.mark.docker
# def test_docker(docker_cluster: DockerInfinityCluster):
#     cluster = docker_cluster
```

[↑ Back to docs](test_basic_py_docs.md)

### `test_mock`

```

# def test_mock(mock_cluster: MockInfinityCluster):
#     cluster = mock_cluster
```

[↑ Back to docs](test_basic_py_docs.md)

### `test_standalone`

```

def test_standalone(cluster: InfinityCluster):
    with cluster:
```

[↑ Back to docs](test_basic_py_docs.md)

### `time`

```
import time

```

[↑ Back to docs](test_basic_py_docs.md)

### `toml`

```
    with cluster:
        cluster.add_node("test", "conf/leader.toml")
        infinity1 = cluster.client("test")
```

[↑ Back to docs](test_basic_py_docs.md)


## W

### `with`

```
def test_admin(cluster: InfinityCluster):
    with cluster:
        cluster.add_node("test", "conf/leader.toml")
```

[↑ Back to docs](test_basic_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
