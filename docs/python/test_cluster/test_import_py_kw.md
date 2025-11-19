# Keywords Index: test_import.py

**Source:** `python/test_cluster/test_import.py`
**Total Keywords:** 73

---


## A

### `add_node`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_import_py_docs.md)

### `assert`

```
            print(f"import file: {test_csv_dir}")
            assert os.path.exists(test_csv_dir)

```

[↑ Back to docs](test_import_py_docs.md)

### `assert_frame_equal`

```
            res, extra_result = table_obj1.output(["*"]).to_df()
            pd.testing.assert_frame_equal(res, res_gt)

```

[↑ Back to docs](test_import_py_docs.md)

### `astype`

```
                }
            ).astype({"c1": dtype("int32"), "c2": dtype("object")})

```

[↑ Back to docs](test_import_py_docs.md)


## C

### `ConflictType`

```
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
import common_values
```

[↑ Back to docs](test_import_py_docs.md)

### `class`

```

class TestImport:
    def test1(self, cluster: InfinityCluster):
```

[↑ Back to docs](test_import_py_docs.md)

### `client`

```

            infinity1 = cluster.client("node1")
            db_obj1 = infinity1.get_database("default_db")
```

[↑ Back to docs](test_import_py_docs.md)

### `cluster`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
```

[↑ Back to docs](test_import_py_docs.md)

### `common`

```
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
import common_values
```

[↑ Back to docs](test_import_py_docs.md)

### `common_values`

```
from infinity.common import ConflictType
import common_values

```

[↑ Back to docs](test_import_py_docs.md)

### `conf`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_import_py_docs.md)

### `create_table`

```
            db_obj1.drop_table(table_name, ConflictType.Ignore)
            table_obj1 = db_obj1.create_table(
                table_name, {"c1": {"ty...
```

[↑ Back to docs](test_import_py_docs.md)

### `csv`

```

            test_csv_dir = common_values.TEST_DATA_DIR + "csv/embedding_int_dim3.csv"
            print(f"import file: {test_csv_dir}")
```

[↑ Back to docs](test_import_py_docs.md)


## D

### `DataFrame`

```

            res_gt = pd.DataFrame(
                {
```

[↑ Back to docs](test_import_py_docs.md)

### `db_obj1`

```
            infinity1 = cluster.client("node1")
            db_obj1 = infinity1.get_database("default_db")
            db_obj1.drop_table(table_name, ...
```

[↑ Back to docs](test_import_py_docs.md)

### `db_obj2`

```
            infinity2 = cluster.client("node2")
            db_obj2 = infinity2.get_database("default_db")
            table_obj2 = db_obj2.get_table(...
```

[↑ Back to docs](test_import_py_docs.md)

### `def`

```
class TestImport:
    def test1(self, cluster: InfinityCluster):
        with cluster:
```

[↑ Back to docs](test_import_py_docs.md)

### `default_db`

```
            infinity1 = cluster.client("node1")
            db_obj1 = infinity1.get_database("default_db")
            db_obj1.drop_table(table_name, ...
```

[↑ Back to docs](test_import_py_docs.md)

### `drop_table`

```
            db_obj1 = infinity1.get_database("default_db")
            db_obj1.drop_table(table_name, ConflictType.Ignore)
            table_obj1 = db...
```

[↑ Back to docs](test_import_py_docs.md)

### `dtype`

```

from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_import_py_docs.md)


## E

### `embedding_int_dim3`

```

            test_csv_dir = common_values.TEST_DATA_DIR + "csv/embedding_int_dim3.csv"
            print(f"import file: {test_csv_dir}")
```

[↑ Back to docs](test_import_py_docs.md)

### `error_code`

```
            res = table_obj1.import_data(test_csv_dir)
            assert res.error_code == 0

```

[↑ Back to docs](test_import_py_docs.md)

### `exists`

```
            print(f"import file: {test_csv_dir}")
            assert os.path.exists(test_csv_dir)

```

[↑ Back to docs](test_import_py_docs.md)

### `extra_result`

```

            res, extra_result = table_obj1.output(["*"]).to_df()
            pd.testing.assert_frame_equal(res, res_gt)
```

[↑ Back to docs](test_import_py_docs.md)


## F

### `file`

```
            test_csv_dir = common_values.TEST_DATA_DIR + "csv/embedding_int_dim3.csv"
            print(f"import file: {test_csv_dir}")
            as...
```

[↑ Back to docs](test_import_py_docs.md)

### `follower`

```
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")

```

[↑ Back to docs](test_import_py_docs.md)

### `from`

```

from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_import_py_docs.md)


## G

### `get_database`

```
            infinity1 = cluster.client("node1")
            db_obj1 = infinity1.get_database("default_db")
            db_obj1.drop_table(table_name, ...
```

[↑ Back to docs](test_import_py_docs.md)

### `get_table`

```
            db_obj2 = infinity2.get_database("default_db")
            table_obj2 = db_obj2.get_table(table_name)
            res, extra_result = tabl...
```

[↑ Back to docs](test_import_py_docs.md)


## I

### `Ignore`

```
            db_obj1 = infinity1.get_database("default_db")
            db_obj1.drop_table(table_name, ConflictType.Ignore)
            table_obj1 = db...
```

[↑ Back to docs](test_import_py_docs.md)

### `InfinityCluster`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
```

[↑ Back to docs](test_import_py_docs.md)

### `import`

```
import os
import time
```

[↑ Back to docs](test_import_py_docs.md)

### `import_data`

```

            res = table_obj1.import_data(test_csv_dir)
            assert res.error_code == 0
```

[↑ Back to docs](test_import_py_docs.md)

### `infinity`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
```

[↑ Back to docs](test_import_py_docs.md)

### `infinity1`

```

            infinity1 = cluster.client("node1")
            db_obj1 = infinity1.get_database("default_db")
```

[↑ Back to docs](test_import_py_docs.md)

### `infinity2`

```

            infinity2 = cluster.client("node2")
            db_obj2 = infinity2.get_database("default_db")
```

[↑ Back to docs](test_import_py_docs.md)

### `infinity_cluster`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
```

[↑ Back to docs](test_import_py_docs.md)

### `init`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
```

[↑ Back to docs](test_import_py_docs.md)

### `int`

```

            print("init nodes")

```

[↑ Back to docs](test_import_py_docs.md)

### `int32`

```
                }
            ).astype({"c1": dtype("int32"), "c2": dtype("object")})

```

[↑ Back to docs](test_import_py_docs.md)


## L

### `leader`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_import_py_docs.md)


## N

### `node1`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_import_py_docs.md)

### `node2`

```
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")

```

[↑ Back to docs](test_import_py_docs.md)

### `nodes`

```

            print("init nodes")

```

[↑ Back to docs](test_import_py_docs.md)

### `numpy`

```

from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_import_py_docs.md)


## O

### `object`

```
                }
            ).astype({"c1": dtype("int32"), "c2": dtype("object")})

```

[↑ Back to docs](test_import_py_docs.md)

### `output`

```

            res, extra_result = table_obj1.output(["*"]).to_df()
            pd.testing.assert_frame_equal(res, res_gt)
```

[↑ Back to docs](test_import_py_docs.md)


## P

### `pandas`

```
from numpy import dtype
import pandas as pd
import pytest
```

[↑ Back to docs](test_import_py_docs.md)

### `path`

```
            print(f"import file: {test_csv_dir}")
            assert os.path.exists(test_csv_dir)

```

[↑ Back to docs](test_import_py_docs.md)

### `print`

```

            print("init nodes")

```

[↑ Back to docs](test_import_py_docs.md)

### `pytest`

```
import pandas as pd
import pytest
from infinity_cluster import InfinityCluster
```

[↑ Back to docs](test_import_py_docs.md)


## R

### `res`

```

            res = table_obj1.import_data(test_csv_dir)
            assert res.error_code == 0
```

[↑ Back to docs](test_import_py_docs.md)

### `res_gt`

```

            res_gt = pd.DataFrame(
                {
```

[↑ Back to docs](test_import_py_docs.md)


## S

### `select`

```
            time.sleep(1)
            print("select in node2")

```

[↑ Back to docs](test_import_py_docs.md)

### `self`

```
class TestImport:
    def test1(self, cluster: InfinityCluster):
        with cluster:
```

[↑ Back to docs](test_import_py_docs.md)

### `set_follower`

```
            cluster.set_leader("node1")
            cluster.set_follower("node2")

```

[↑ Back to docs](test_import_py_docs.md)

### `set_leader`

```

            cluster.set_leader("node1")
            cluster.set_follower("node2")
```

[↑ Back to docs](test_import_py_docs.md)

### `sleep`

```

            time.sleep(1)
            print("import in node1")
```

[↑ Back to docs](test_import_py_docs.md)


## T

### `TEST_DATA_DIR`

```

            test_csv_dir = common_values.TEST_DATA_DIR + "csv/embedding_int_dim3.csv"
            print(f"import file: {test_csv_dir}")
```

[↑ Back to docs](test_import_py_docs.md)

### `TestImport`

```

class TestImport:
    def test1(self, cluster: InfinityCluster):
```

[↑ Back to docs](test_import_py_docs.md)

### `table_name`

```
            print("import in node1")
            table_name = "test_import1"

```

[↑ Back to docs](test_import_py_docs.md)

### `table_obj1`

```
            db_obj1.drop_table(table_name, ConflictType.Ignore)
            table_obj1 = db_obj1.create_table(
                table_name, {"c1": {"ty...
```

[↑ Back to docs](test_import_py_docs.md)

### `table_obj2`

```
            db_obj2 = infinity2.get_database("default_db")
            table_obj2 = db_obj2.get_table(table_name)
            res, extra_result = tabl...
```

[↑ Back to docs](test_import_py_docs.md)

### `test1`

```
class TestImport:
    def test1(self, cluster: InfinityCluster):
        with cluster:
```

[↑ Back to docs](test_import_py_docs.md)

### `test_csv_dir`

```

            test_csv_dir = common_values.TEST_DATA_DIR + "csv/embedding_int_dim3.csv"
            print(f"import file: {test_csv_dir}")
```

[↑ Back to docs](test_import_py_docs.md)

### `test_import1`

```
            print("import in node1")
            table_name = "test_import1"

```

[↑ Back to docs](test_import_py_docs.md)

### `testing`

```
            res, extra_result = table_obj1.output(["*"]).to_df()
            pd.testing.assert_frame_equal(res, res_gt)

```

[↑ Back to docs](test_import_py_docs.md)

### `time`

```
import os
import time

```

[↑ Back to docs](test_import_py_docs.md)

### `to_df`

```

            res, extra_result = table_obj1.output(["*"]).to_df()
            pd.testing.assert_frame_equal(res, res_gt)
```

[↑ Back to docs](test_import_py_docs.md)

### `toml`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_import_py_docs.md)

### `type`

```

from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_import_py_docs.md)


## V

### `vector`

```
            table_obj1 = db_obj1.create_table(
                table_name, {"c1": {"type": "int"}, "c2": {"type": "vector,3,int"}}
            )
```

[↑ Back to docs](test_import_py_docs.md)


## W

### `with`

```
    def test1(self, cluster: InfinityCluster):
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
```

[↑ Back to docs](test_import_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
