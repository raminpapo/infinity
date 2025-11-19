# Keywords Index: test_admin.py

**Source:** `python/test_cluster/test_admin.py`
**Total Keywords:** 41

---


## A

### `add_node`

```
        logger.info("test_admin")
        cluster.add_node("test", "conf/leader.toml")
        infinity1 = cluster.client("test")
```

[↑ Back to docs](test_admin_py_docs.md)

### `admin`

```

def test_admin(cluster: InfinityCluster):
    with cluster:
```

[↑ Back to docs](test_admin_py_docs.md)

### `assert`

```
        infinity1 = cluster.client("test")
        assert infinity1 is not None
        res = infinity1.show_current_node()
```

[↑ Back to docs](test_admin_py_docs.md)


## C

### `client`

```
        cluster.add_node("test", "conf/leader.toml")
        infinity1 = cluster.client("test")
        assert infinity1 is not None
```

[↑ Back to docs](test_admin_py_docs.md)

### `cluster`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import InfinityException
```

[↑ Back to docs](test_admin_py_docs.md)

### `common`

```
from infinity_cluster import InfinityCluster
from infinity.common import InfinityException

```

[↑ Back to docs](test_admin_py_docs.md)

### `conf`

```
        logger.info("test_admin")
        cluster.add_node("test", "conf/leader.toml")
        infinity1 = cluster.client("test")
```

[↑ Back to docs](test_admin_py_docs.md)


## D

### `data`

```
        res = infinity1.show_admin_variables()
        logger.info(res.data)

```

[↑ Back to docs](test_admin_py_docs.md)

### `def`

```

def test_admin(cluster: InfinityCluster):
    with cluster:
```

[↑ Back to docs](test_admin_py_docs.md)


## F

### `from`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import InfinityException
```

[↑ Back to docs](test_admin_py_docs.md)


## I

### `InfinityCluster`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import InfinityException
```

[↑ Back to docs](test_admin_py_docs.md)

### `InfinityException`

```
from infinity_cluster import InfinityCluster
from infinity.common import InfinityException

```

[↑ Back to docs](test_admin_py_docs.md)

### `import`

```
import pytest
from infinity_cluster import InfinityCluster
```

[↑ Back to docs](test_admin_py_docs.md)

### `infinity`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import InfinityException
```

[↑ Back to docs](test_admin_py_docs.md)

### `infinity1`

```
        cluster.add_node("test", "conf/leader.toml")
        infinity1 = cluster.client("test")
        assert infinity1 is not None
```

[↑ Back to docs](test_admin_py_docs.md)

### `infinity_cluster`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import InfinityException
```

[↑ Back to docs](test_admin_py_docs.md)

### `info`

```
        logger = cluster.logger
        logger.info("test_admin")
        cluster.add_node("test", "conf/leader.toml")
```

[↑ Back to docs](test_admin_py_docs.md)


## L

### `leader`

```
        logger.info("test_admin")
        cluster.add_node("test", "conf/leader.toml")
        infinity1 = cluster.client("test")
```

[↑ Back to docs](test_admin_py_docs.md)

### `list_nodes`

```
        with pytest.raises(InfinityException) as e:
            infinity1.list_nodes()
        logger.info(e.value)
```

[↑ Back to docs](test_admin_py_docs.md)

### `logger`

```
    with cluster:
        logger = cluster.logger
        logger.info("test_admin")
```

[↑ Back to docs](test_admin_py_docs.md)


## N

### `None`

```
        infinity1 = cluster.client("test")
        assert infinity1 is not None
        res = infinity1.show_current_node()
```

[↑ Back to docs](test_admin_py_docs.md)

### `node_role`

```
        res = infinity1.show_current_node()
        logger.info(f'{res.node_role}, {res.node_status}')
        assert (res.node_role == "admin")
```

[↑ Back to docs](test_admin_py_docs.md)

### `node_status`

```
        res = infinity1.show_current_node()
        logger.info(f'{res.node_role}, {res.node_status}')
        assert (res.node_role == "admin")
```

[↑ Back to docs](test_admin_py_docs.md)

### `not`

```
        infinity1 = cluster.client("test")
        assert infinity1 is not None
        res = infinity1.show_current_node()
```

[↑ Back to docs](test_admin_py_docs.md)


## P

### `pytest`

```
import pytest
from infinity_cluster import InfinityCluster
```

[↑ Back to docs](test_admin_py_docs.md)


## R

### `raises`

```

        with pytest.raises(InfinityException) as e:
            infinity1.show_node('test')
```

[↑ Back to docs](test_admin_py_docs.md)

### `remove_node`

```

        cluster.remove_node("test")

```

[↑ Back to docs](test_admin_py_docs.md)

### `res`

```
        assert infinity1 is not None
        res = infinity1.show_current_node()
        logger.info(f'{res.node_role}, {res.node_status}')
```

[↑ Back to docs](test_admin_py_docs.md)


## S

### `show_admin_catalogs`

```

        res = infinity1.show_admin_catalogs()
        logger.info(res.data)
```

[↑ Back to docs](test_admin_py_docs.md)

### `show_admin_configs`

```

        res = infinity1.show_admin_configs()
        logger.info(res.data)
```

[↑ Back to docs](test_admin_py_docs.md)

### `show_admin_logs`

```

        res = infinity1.show_admin_logs()
        logger.info(res.data)
```

[↑ Back to docs](test_admin_py_docs.md)

### `show_admin_variables`

```

        res = infinity1.show_admin_variables()
        logger.info(res.data)
```

[↑ Back to docs](test_admin_py_docs.md)

### `show_current_node`

```
        assert infinity1 is not None
        res = infinity1.show_current_node()
        logger.info(f'{res.node_role}, {res.node_status}')
```

[↑ Back to docs](test_admin_py_docs.md)

### `show_node`

```
        with pytest.raises(InfinityException) as e:
            infinity1.show_node('test')
        logger.info(e.value)
```

[↑ Back to docs](test_admin_py_docs.md)

### `started`

```
        assert (res.node_role == "admin")
        assert (res.node_status == "started")

```

[↑ Back to docs](test_admin_py_docs.md)


## T

### `test`

```
import pytest
from infinity_cluster import InfinityCluster
```

[↑ Back to docs](test_admin_py_docs.md)

### `test_admin`

```

def test_admin(cluster: InfinityCluster):
    with cluster:
```

[↑ Back to docs](test_admin_py_docs.md)

### `test_admin_fail0`

```

def test_admin_fail0(cluster: InfinityCluster):
    with cluster:
```

[↑ Back to docs](test_admin_py_docs.md)

### `toml`

```
        logger.info("test_admin")
        cluster.add_node("test", "conf/leader.toml")
        infinity1 = cluster.client("test")
```

[↑ Back to docs](test_admin_py_docs.md)


## V

### `value`

```
            infinity1.show_node('test')
        logger.info(e.value)

```

[↑ Back to docs](test_admin_py_docs.md)


## W

### `with`

```
def test_admin(cluster: InfinityCluster):
    with cluster:
        logger = cluster.logger
```

[↑ Back to docs](test_admin_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
