# Keywords Index: test_export.py

**Source:** `python/test_cluster/test_export.py`
**Total Keywords:** 91

---


## A

### `add_node`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_export_py_docs.md)

### `assert`

```
            print(f"import file: {test_csv_dir}")
            assert os.path.exists(test_csv_dir)
            if not os.path.exists(common_values.TEST...
```

[↑ Back to docs](test_export_py_docs.md)


## B

### `body`

```
            db_obj.drop_table("test_export_csv", ConflictType.Ignore)
            table_obj = db_obj.create_table("test_export_csv", {"doctitle": {"ty...
```

[↑ Back to docs](test_export_py_docs.md)


## C

### `ConflictType`

```
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
from infinity.common import InfinityException
```

[↑ Back to docs](test_export_py_docs.md)

### `class`

```

class TestExport:
    def test_export_csv(self, cluster: InfinityCluster):
```

[↑ Back to docs](test_export_py_docs.md)

### `client`

```

            infinity1 = cluster.client("node1")
            infinity2 = cluster.client("node2")
```

[↑ Back to docs](test_export_py_docs.md)

### `cluster`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
```

[↑ Back to docs](test_export_py_docs.md)

### `common`

```
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
from infinity.common import InfinityException
```

[↑ Back to docs](test_export_py_docs.md)

### `common_values`

```
from infinity.errors import ErrorCode
import common_values

```

[↑ Back to docs](test_export_py_docs.md)

### `conf`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_export_py_docs.md)

### `count_lines`

```

def count_lines(file_path: str):
    with open(file_path, 'r') as file:
```

[↑ Back to docs](test_export_py_docs.md)

### `create_table`

```
            db_obj.drop_table("test_export_csv", ConflictType.Ignore)
            table_obj = db_obj.create_table("test_export_csv", {"doctitle": {"ty...
```

[↑ Back to docs](test_export_py_docs.md)

### `csv`

```
class TestExport:
    def test_export_csv(self, cluster: InfinityCluster):
        with cluster:
```

[↑ Back to docs](test_export_py_docs.md)


## D

### `db_obj`

```

            db_obj = infinity1.get_database("default_db")

```

[↑ Back to docs](test_export_py_docs.md)

### `db_obj_2`

```
            time.sleep(1)
            db_obj_2 = infinity2.get_database("default_db")
            table_obj_2 = db_obj_2.get_table("test_export_csv")
```

[↑ Back to docs](test_export_py_docs.md)

### `def`

```

def count_lines(file_path: str):
    with open(file_path, 'r') as file:
```

[↑ Back to docs](test_export_py_docs.md)

### `default_db`

```

            db_obj = infinity1.get_database("default_db")

```

[↑ Back to docs](test_export_py_docs.md)

### `delete_file`

```

def delete_file(file_path: str):
    if os.path.exists(file_path):
```

[↑ Back to docs](test_export_py_docs.md)

### `delimiter`

```
            table_obj = db_obj.create_table("test_export_csv", {"doctitle": {"type": "varchar"}, "docdate": {"type": "varchar"}, "body": {"type": "var...
```

[↑ Back to docs](test_export_py_docs.md)

### `docdate`

```
            db_obj.drop_table("test_export_csv", ConflictType.Ignore)
            table_obj = db_obj.create_table("test_export_csv", {"doctitle": {"ty...
```

[↑ Back to docs](test_export_py_docs.md)

### `doctitle`

```
            db_obj.drop_table("test_export_csv", ConflictType.Ignore)
            table_obj = db_obj.create_table("test_export_csv", {"doctitle": {"ty...
```

[↑ Back to docs](test_export_py_docs.md)

### `drop_table`

```

            db_obj.drop_table("test_export_csv", ConflictType.Ignore)
            table_obj = db_obj.create_table("test_export_csv", {"doctitle": {"t...
```

[↑ Back to docs](test_export_py_docs.md)

### `dtype`

```
import os
from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_export_py_docs.md)


## E

### `Error`

```
from infinity.common import InfinityException
from infinity.errors import ErrorCode
import common_values
```

[↑ Back to docs](test_export_py_docs.md)

### `ErrorCode`

```
from infinity.common import InfinityException
from infinity.errors import ErrorCode
import common_values
```

[↑ Back to docs](test_export_py_docs.md)

### `enwiki_embedding_9999`

```

            test_csv_dir = common_values.TEST_DATA_DIR + "csv/enwiki_embedding_9999.csv"
            print(f"import file: {test_csv_dir}")
```

[↑ Back to docs](test_export_py_docs.md)

### `error_code`

```
            res = table_obj.import_data(test_csv_dir, import_options={"file_type": "csv", "delimiter" : "\t"})
            assert res.error_code == Er...
```

[↑ Back to docs](test_export_py_docs.md)

### `errors`

```
from infinity.common import InfinityException
from infinity.errors import ErrorCode
import common_values
```

[↑ Back to docs](test_export_py_docs.md)

### `exists`

```
def delete_file(file_path: str):
    if os.path.exists(file_path):
        os.remove(file_path)
```

[↑ Back to docs](test_export_py_docs.md)

### `export_data`

```
            test_export_csv_file_path = common_values.TEST_TMP_DIR + "leader_" +"test_export_csv.csv"
            res = table_obj.export_data(test_exp...
```

[↑ Back to docs](test_export_py_docs.md)


## F

### `file`

```

def count_lines(file_path: str):
    with open(file_path, 'r') as file:
```

[↑ Back to docs](test_export_py_docs.md)

### `file_path`

```

def count_lines(file_path: str):
    with open(file_path, 'r') as file:
```

[↑ Back to docs](test_export_py_docs.md)

### `file_type`

```
            table_obj = db_obj.create_table("test_export_csv", {"doctitle": {"type": "varchar"}, "docdate": {"type": "varchar"}, "body": {"type": "var...
```

[↑ Back to docs](test_export_py_docs.md)

### `float`

```
            db_obj.drop_table("test_export_csv", ConflictType.Ignore)
            table_obj = db_obj.create_table("test_export_csv", {"doctitle": {"ty...
```

[↑ Back to docs](test_export_py_docs.md)

### `follower`

```
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")

```

[↑ Back to docs](test_export_py_docs.md)

### `follower_`

```
            table_obj_2 = db_obj_2.get_table("test_export_csv")
            test_export_csv_file_path = common_values.TEST_TMP_DIR + "follower_" +"tes...
```

[↑ Back to docs](test_export_py_docs.md)

### `from`

```
import os
from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_export_py_docs.md)


## G

### `get_database`

```

            db_obj = infinity1.get_database("default_db")

```

[↑ Back to docs](test_export_py_docs.md)

### `get_table`

```
            db_obj_2 = infinity2.get_database("default_db")
            table_obj_2 = db_obj_2.get_table("test_export_csv")
            test_export_cs...
```

[↑ Back to docs](test_export_py_docs.md)


## I

### `Ignore`

```

            db_obj.drop_table("test_export_csv", ConflictType.Ignore)
            table_obj = db_obj.create_table("test_export_csv", {"doctitle": {"t...
```

[↑ Back to docs](test_export_py_docs.md)

### `InfinityCluster`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
```

[↑ Back to docs](test_export_py_docs.md)

### `InfinityException`

```
from infinity.common import ConflictType
from infinity.common import InfinityException
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_export_py_docs.md)

### `import`

```
import time
import os
```

[↑ Back to docs](test_export_py_docs.md)

### `import_data`

```
            table_obj = db_obj.create_table("test_export_csv", {"doctitle": {"type": "varchar"}, "docdate": {"type": "varchar"}, "body": {"type": "var...
```

[↑ Back to docs](test_export_py_docs.md)

### `import_options`

```
            table_obj = db_obj.create_table("test_export_csv", {"doctitle": {"type": "varchar"}, "docdate": {"type": "varchar"}, "body": {"type": "var...
```

[↑ Back to docs](test_export_py_docs.md)

### `infinity`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
```

[↑ Back to docs](test_export_py_docs.md)

### `infinity1`

```

            infinity1 = cluster.client("node1")
            infinity2 = cluster.client("node2")
```

[↑ Back to docs](test_export_py_docs.md)

### `infinity2`

```
            infinity1 = cluster.client("node1")
            infinity2 = cluster.client("node2")

```

[↑ Back to docs](test_export_py_docs.md)

### `infinity_cluster`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
```

[↑ Back to docs](test_export_py_docs.md)

### `init`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
```

[↑ Back to docs](test_export_py_docs.md)

### `integer`

```
            db_obj.drop_table("test_export_csv", ConflictType.Ignore)
            table_obj = db_obj.create_table("test_export_csv", {"doctitle": {"ty...
```

[↑ Back to docs](test_export_py_docs.md)


## L

### `leader`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_export_py_docs.md)

### `leader_`

```
            assert res.error_code == ErrorCode.OK
            test_export_csv_file_path = common_values.TEST_TMP_DIR + "leader_" +"test_export_csv.csv...
```

[↑ Back to docs](test_export_py_docs.md)

### `len`

```
        lines = file.readlines()
    return len(lines)

```

[↑ Back to docs](test_export_py_docs.md)

### `lines`

```

def count_lines(file_path: str):
    with open(file_path, 'r') as file:
```

[↑ Back to docs](test_export_py_docs.md)


## M

### `makedirs`

```
            if not os.path.exists(common_values.TEST_TMP_DIR):
                os.makedirs(common_values.TEST_TMP_DIR)

```

[↑ Back to docs](test_export_py_docs.md)


## N

### `node1`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_export_py_docs.md)

### `node2`

```
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")

```

[↑ Back to docs](test_export_py_docs.md)

### `nodes`

```

            print("init nodes")
            cluster.set_leader("node1")
```

[↑ Back to docs](test_export_py_docs.md)

### `not`

```
            assert os.path.exists(test_csv_dir)
            if not os.path.exists(common_values.TEST_TMP_DIR):
                os.makedirs(common_valu...
```

[↑ Back to docs](test_export_py_docs.md)

### `num`

```
import os
from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_export_py_docs.md)

### `numpy`

```
import os
from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_export_py_docs.md)


## O

### `open`

```
def count_lines(file_path: str):
    with open(file_path, 'r') as file:
        lines = file.readlines()
```

[↑ Back to docs](test_export_py_docs.md)


## P

### `pandas`

```
from numpy import dtype
import pandas as pd
import pytest
```

[↑ Back to docs](test_export_py_docs.md)

### `path`

```

def count_lines(file_path: str):
    with open(file_path, 'r') as file:
```

[↑ Back to docs](test_export_py_docs.md)

### `print`

```

            print("init nodes")
            cluster.set_leader("node1")
```

[↑ Back to docs](test_export_py_docs.md)

### `pytest`

```
import pandas as pd
import pytest
from infinity_cluster import InfinityCluster
```

[↑ Back to docs](test_export_py_docs.md)


## R

### `readlines`

```
    with open(file_path, 'r') as file:
        lines = file.readlines()
    return len(lines)
```

[↑ Back to docs](test_export_py_docs.md)

### `remove`

```
    if os.path.exists(file_path):
        os.remove(file_path)

```

[↑ Back to docs](test_export_py_docs.md)

### `res`

```
            table_obj = db_obj.create_table("test_export_csv", {"doctitle": {"type": "varchar"}, "docdate": {"type": "varchar"}, "body": {"type": "var...
```

[↑ Back to docs](test_export_py_docs.md)

### `return`

```
        lines = file.readlines()
    return len(lines)

```

[↑ Back to docs](test_export_py_docs.md)


## S

### `self`

```
class TestExport:
    def test_export_csv(self, cluster: InfinityCluster):
        with cluster:
```

[↑ Back to docs](test_export_py_docs.md)

### `set_follower`

```
            cluster.set_leader("node1")
            cluster.set_follower("node2")
            time.sleep(1)
```

[↑ Back to docs](test_export_py_docs.md)

### `set_leader`

```
            print("init nodes")
            cluster.set_leader("node1")
            cluster.set_follower("node2")
```

[↑ Back to docs](test_export_py_docs.md)

### `sleep`

```
            cluster.set_follower("node2")
            time.sleep(1)

```

[↑ Back to docs](test_export_py_docs.md)

### `str`

```

def count_lines(file_path: str):
    with open(file_path, 'r') as file:
```

[↑ Back to docs](test_export_py_docs.md)


## T

### `TEST_DATA_DIR`

```

            test_csv_dir = common_values.TEST_DATA_DIR + "csv/enwiki_embedding_9999.csv"
            print(f"import file: {test_csv_dir}")
```

[↑ Back to docs](test_export_py_docs.md)

### `TEST_TMP_DIR`

```
            assert os.path.exists(test_csv_dir)
            if not os.path.exists(common_values.TEST_TMP_DIR):
                os.makedirs(common_valu...
```

[↑ Back to docs](test_export_py_docs.md)

### `TestExport`

```

class TestExport:
    def test_export_csv(self, cluster: InfinityCluster):
```

[↑ Back to docs](test_export_py_docs.md)

### `table_obj`

```
            db_obj.drop_table("test_export_csv", ConflictType.Ignore)
            table_obj = db_obj.create_table("test_export_csv", {"doctitle": {"ty...
```

[↑ Back to docs](test_export_py_docs.md)

### `table_obj_2`

```
            db_obj_2 = infinity2.get_database("default_db")
            table_obj_2 = db_obj_2.get_table("test_export_csv")
            test_export_cs...
```

[↑ Back to docs](test_export_py_docs.md)

### `test_csv_dir`

```

            test_csv_dir = common_values.TEST_DATA_DIR + "csv/enwiki_embedding_9999.csv"
            print(f"import file: {test_csv_dir}")
```

[↑ Back to docs](test_export_py_docs.md)

### `test_export_csv`

```
class TestExport:
    def test_export_csv(self, cluster: InfinityCluster):
        with cluster:
```

[↑ Back to docs](test_export_py_docs.md)

### `test_export_csv_file_path`

```
            assert res.error_code == ErrorCode.OK
            test_export_csv_file_path = common_values.TEST_TMP_DIR + "leader_" +"test_export_csv.csv...
```

[↑ Back to docs](test_export_py_docs.md)

### `time`

```
import time
import os
```

[↑ Back to docs](test_export_py_docs.md)

### `toml`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_export_py_docs.md)

### `type`

```
import os
from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_export_py_docs.md)


## V

### `varchar`

```
            db_obj.drop_table("test_export_csv", ConflictType.Ignore)
            table_obj = db_obj.create_table("test_export_csv", {"doctitle": {"ty...
```

[↑ Back to docs](test_export_py_docs.md)

### `vec`

```
            db_obj.drop_table("test_export_csv", ConflictType.Ignore)
            table_obj = db_obj.create_table("test_export_csv", {"doctitle": {"ty...
```

[↑ Back to docs](test_export_py_docs.md)

### `vector`

```
            db_obj.drop_table("test_export_csv", ConflictType.Ignore)
            table_obj = db_obj.create_table("test_export_csv", {"doctitle": {"ty...
```

[↑ Back to docs](test_export_py_docs.md)


## W

### `with`

```
def count_lines(file_path: str):
    with open(file_path, 'r') as file:
        lines = file.readlines()
```

[↑ Back to docs](test_export_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
