# Keywords Index: test_database.py

**Source:** `python/test_cluster/test_database.py`
**Total Keywords:** 62

---


## A

### `add_node`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_database_py_docs.md)

### `append`

```
                if db_name.startswith("test_cluster_db_name") or db_name == "default_db":
                    res_dbs.append(db_name)
            asse...
```

[↑ Back to docs](test_database_py_docs.md)

### `assert`

```
                    res_dbs.append(db_name)
            assert len(res_dbs) == (db_count + 1)

```

[↑ Back to docs](test_database_py_docs.md)


## C

### `ConflictType`

```
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
from infinity.common import InfinityException
```

[↑ Back to docs](test_database_py_docs.md)

### `class`

```

class TestDatabase:
    def test_create_100_db(self, cluster: InfinityCluster):
```

[↑ Back to docs](test_database_py_docs.md)

### `client`

```

            infinity1 = cluster.client("node1")
            infinity2 = cluster.client("node2")
```

[↑ Back to docs](test_database_py_docs.md)

### `cluster`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
```

[↑ Back to docs](test_database_py_docs.md)

### `common`

```
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
from infinity.common import InfinityException
```

[↑ Back to docs](test_database_py_docs.md)

### `conf`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_database_py_docs.md)

### `create`

```
class TestDatabase:
    def test_create_100_db(self, cluster: InfinityCluster):
        with cluster:
```

[↑ Back to docs](test_database_py_docs.md)

### `create_database`

```
                print('create test_cluster_db_name' + str(i))
                infinity1.create_database('test_cluster_db_name' + str(i))

```

[↑ Back to docs](test_database_py_docs.md)


## D

### `db_count`

```

            db_count = 100
            for i in range(db_count):
```

[↑ Back to docs](test_database_py_docs.md)

### `db_name`

```
            for i in range(db_count):
                print('drop test_cluster_db_name' + str(i))
                infinity1.drop_database('test_cluste...
```

[↑ Back to docs](test_database_py_docs.md)

### `db_names`

```
            res_dbs = []
            for db_name in dbs.db_names:
                print('db name: ' + db_name)
```

[↑ Back to docs](test_database_py_docs.md)

### `dbs`

```
            time.sleep(1)
            dbs = infinity1.list_databases()
            res_dbs = []
```

[↑ Back to docs](test_database_py_docs.md)

### `def`

```
class TestDatabase:
    def test_create_100_db(self, cluster: InfinityCluster):
        with cluster:
```

[↑ Back to docs](test_database_py_docs.md)

### `default_db`

```
                print('db name: ' + db_name)
                if db_name.startswith("test_cluster_db_name") or db_name == "default_db":
               ...
```

[↑ Back to docs](test_database_py_docs.md)

### `drop`

```
            for i in range(db_count):
                print('drop test_cluster_db_name' + str(i))
                infinity1.drop_database('test_cluste...
```

[↑ Back to docs](test_database_py_docs.md)

### `drop_database`

```
                print('drop test_cluster_db_name' + str(i))
                infinity1.drop_database('test_cluster_db_name' + str(i), ConflictType.Igno...
```

[↑ Back to docs](test_database_py_docs.md)

### `dtype`

```

from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_database_py_docs.md)


## E

### `error_code`

```
                print(e)
                assert(e.error_code == 8007)

```

[↑ Back to docs](test_database_py_docs.md)

### `except`

```
                infinity2.create_database("test_cluster_follower_db")
            except InfinityException as e:
                print(e)
```

[↑ Back to docs](test_database_py_docs.md)


## F

### `follower`

```
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")

```

[↑ Back to docs](test_database_py_docs.md)

### `for`

```
            db_count = 100
            for i in range(db_count):
                print('drop test_cluster_db_name' + str(i))
```

[↑ Back to docs](test_database_py_docs.md)

### `from`

```

from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_database_py_docs.md)


## I

### `Ignore`

```
                print('drop test_cluster_db_name' + str(i))
                infinity1.drop_database('test_cluster_db_name' + str(i), ConflictType.Igno...
```

[↑ Back to docs](test_database_py_docs.md)

### `InfinityCluster`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
```

[↑ Back to docs](test_database_py_docs.md)

### `InfinityException`

```
from infinity.common import ConflictType
from infinity.common import InfinityException

```

[↑ Back to docs](test_database_py_docs.md)

### `import`

```
import time

```

[↑ Back to docs](test_database_py_docs.md)

### `infinity`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
```

[↑ Back to docs](test_database_py_docs.md)

### `infinity1`

```

            infinity1 = cluster.client("node1")
            infinity2 = cluster.client("node2")
```

[↑ Back to docs](test_database_py_docs.md)

### `infinity2`

```
            infinity1 = cluster.client("node1")
            infinity2 = cluster.client("node2")

```

[↑ Back to docs](test_database_py_docs.md)

### `infinity_cluster`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
```

[↑ Back to docs](test_database_py_docs.md)

### `init`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
```

[↑ Back to docs](test_database_py_docs.md)


## L

### `leader`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_database_py_docs.md)

### `len`

```
                    res_dbs.append(db_name)
            assert len(res_dbs) == (db_count + 1)

```

[↑ Back to docs](test_database_py_docs.md)

### `list_databases`

```
            time.sleep(1)
            dbs = infinity1.list_databases()
            res_dbs = []
```

[↑ Back to docs](test_database_py_docs.md)


## N

### `name`

```
            for i in range(db_count):
                print('drop test_cluster_db_name' + str(i))
                infinity1.drop_database('test_cluste...
```

[↑ Back to docs](test_database_py_docs.md)

### `node1`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_database_py_docs.md)

### `node2`

```
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")

```

[↑ Back to docs](test_database_py_docs.md)

### `nodes`

```

            print("init nodes")
            cluster.set_leader("node1")
```

[↑ Back to docs](test_database_py_docs.md)

### `numpy`

```

from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_database_py_docs.md)


## P

### `pandas`

```
from numpy import dtype
import pandas as pd
import pytest
```

[↑ Back to docs](test_database_py_docs.md)

### `print`

```

            print("init nodes")
            cluster.set_leader("node1")
```

[↑ Back to docs](test_database_py_docs.md)

### `pytest`

```
import pandas as pd
import pytest
from infinity_cluster import InfinityCluster
```

[↑ Back to docs](test_database_py_docs.md)


## R

### `range`

```
            db_count = 100
            for i in range(db_count):
                print('drop test_cluster_db_name' + str(i))
```

[↑ Back to docs](test_database_py_docs.md)

### `res_dbs`

```
            dbs = infinity1.list_databases()
            res_dbs = []
            for db_name in dbs.db_names:
```

[↑ Back to docs](test_database_py_docs.md)


## S

### `self`

```
class TestDatabase:
    def test_create_100_db(self, cluster: InfinityCluster):
        with cluster:
```

[↑ Back to docs](test_database_py_docs.md)

### `set_follower`

```
            cluster.set_leader("node1")
            cluster.set_follower("node2")
            time.sleep(1)
```

[↑ Back to docs](test_database_py_docs.md)

### `set_leader`

```
            print("init nodes")
            cluster.set_leader("node1")
            cluster.set_follower("node2")
```

[↑ Back to docs](test_database_py_docs.md)

### `sleep`

```
            cluster.set_follower("node2")
            time.sleep(1)

```

[↑ Back to docs](test_database_py_docs.md)

### `startswith`

```
                print('db name: ' + db_name)
                if db_name.startswith("test_cluster_db_name") or db_name == "default_db":
               ...
```

[↑ Back to docs](test_database_py_docs.md)

### `str`

```
            for i in range(db_count):
                print('drop test_cluster_db_name' + str(i))
                infinity1.drop_database('test_cluste...
```

[↑ Back to docs](test_database_py_docs.md)


## T

### `TestDatabase`

```

class TestDatabase:
    def test_create_100_db(self, cluster: InfinityCluster):
```

[↑ Back to docs](test_database_py_docs.md)

### `test_cluster_db_name`

```
            for i in range(db_count):
                print('drop test_cluster_db_name' + str(i))
                infinity1.drop_database('test_cluste...
```

[↑ Back to docs](test_database_py_docs.md)

### `test_cluster_follower_db`

```
            try:
                infinity2.create_database("test_cluster_follower_db")
            except InfinityException as e:
```

[↑ Back to docs](test_database_py_docs.md)

### `test_create_100_db`

```
class TestDatabase:
    def test_create_100_db(self, cluster: InfinityCluster):
        with cluster:
```

[↑ Back to docs](test_database_py_docs.md)

### `test_create_database_on_follower`

```

    def test_create_database_on_follower(self, cluster: InfinityCluster):
        with cluster:
```

[↑ Back to docs](test_database_py_docs.md)

### `time`

```
import time

```

[↑ Back to docs](test_database_py_docs.md)

### `toml`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_database_py_docs.md)

### `try`

```

            try:
                infinity2.create_database("test_cluster_follower_db")
```

[↑ Back to docs](test_database_py_docs.md)


## W

### `with`

```
    def test_create_100_db(self, cluster: InfinityCluster):
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
```

[↑ Back to docs](test_database_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
