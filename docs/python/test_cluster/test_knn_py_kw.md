# Keywords Index: test_knn.py

**Source:** `python/test_cluster/test_knn.py`
**Total Keywords:** 84

---


## A

### `add_node`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_knn_py_docs.md)

### `assert`

```
            print(f"import file: {test_csv_dir}")
            assert os.path.exists(test_csv_dir)
            if not os.path.exists(common_values.TEST...
```

[↑ Back to docs](test_knn_py_docs.md)


## C

### `ConflictType`

```
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
from infinity.common import InfinityException
```

[↑ Back to docs](test_knn_py_docs.md)

### `category_vector`

```
            "color_vector": {"type": "vector,4,float"},
            "category_vector": {"type": "vector,4,float"},
            "tag_vector": {"type": ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `class`

```

class TestKnn:
    def test_knn(self, cluster: InfinityCluster):
```

[↑ Back to docs](test_knn_py_docs.md)

### `client`

```

            infinity1 = cluster.client("node1")
            infinity2 = cluster.client("node2")
```

[↑ Back to docs](test_knn_py_docs.md)

### `cluster`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
```

[↑ Back to docs](test_knn_py_docs.md)

### `color_vector`

```
            "gender_vector": {"type": "vector,4,float"},
            "color_vector": {"type": "vector,4,float"},
            "category_vector": {"type...
```

[↑ Back to docs](test_knn_py_docs.md)

### `common`

```
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
from infinity.common import InfinityException
```

[↑ Back to docs](test_knn_py_docs.md)

### `common_values`

```
from infinity.errors import ErrorCode
import common_values

```

[↑ Back to docs](test_knn_py_docs.md)

### `conf`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_knn_py_docs.md)

### `create_table`

```
            db_obj.drop_table("test_knn", ConflictType.Ignore)
            table_obj = db_obj.create_table("test_knn", {
            "variant_id": {"t...
```

[↑ Back to docs](test_knn_py_docs.md)

### `csv`

```

            test_csv_dir = common_values.TEST_DATA_DIR + "csv/tmp_20240116.csv"
            print(f"import file: {test_csv_dir}")
```

[↑ Back to docs](test_knn_py_docs.md)


## D

### `db_obj`

```

            db_obj = infinity1.get_database("default_db")

```

[↑ Back to docs](test_knn_py_docs.md)

### `db_obj_2`

```
            time.sleep(1)
            db_obj_2 = infinity2.get_database("default_db")
            table_obj_2 = db_obj_2.get_table("test_knn")
```

[↑ Back to docs](test_knn_py_docs.md)

### `def`

```
class TestKnn:
    def test_knn(self, cluster: InfinityCluster):
        with cluster:
```

[↑ Back to docs](test_knn_py_docs.md)

### `default_db`

```

            db_obj = infinity1.get_database("default_db")

```

[↑ Back to docs](test_knn_py_docs.md)

### `drop_table`

```

            db_obj.drop_table("test_knn", ConflictType.Ignore)
            table_obj = db_obj.create_table("test_knn", {
```

[↑ Back to docs](test_knn_py_docs.md)

### `dtype`

```
import os
from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_knn_py_docs.md)


## E

### `Error`

```
from infinity.common import InfinityException
from infinity.errors import ErrorCode
import common_values
```

[↑ Back to docs](test_knn_py_docs.md)

### `ErrorCode`

```
from infinity.common import InfinityException
from infinity.errors import ErrorCode
import common_values
```

[↑ Back to docs](test_knn_py_docs.md)

### `error_code`

```
            res = table_obj.import_data(test_csv_dir, None)
            assert res.error_code == ErrorCode.OK

```

[↑ Back to docs](test_knn_py_docs.md)

### `errors`

```
from infinity.common import InfinityException
from infinity.errors import ErrorCode
import common_values
```

[↑ Back to docs](test_knn_py_docs.md)

### `exists`

```
            print(f"import file: {test_csv_dir}")
            assert os.path.exists(test_csv_dir)
            if not os.path.exists(common_values.TEST...
```

[↑ Back to docs](test_knn_py_docs.md)

### `extra_result`

```

            res, extra_result = table_obj.output(["variant_id", "_row_id"]).match_dense("gender_vector", [1.0] * 4, "float", "ip", 10).to_pl()
      ...
```

[↑ Back to docs](test_knn_py_docs.md)


## F

### `file`

```
            test_csv_dir = common_values.TEST_DATA_DIR + "csv/tmp_20240116.csv"
            print(f"import file: {test_csv_dir}")
            assert o...
```

[↑ Back to docs](test_knn_py_docs.md)

### `float`

```
            "variant_id": {"type": "varchar"},
            "gender_vector": {"type": "vector,4,float"},
            "color_vector": {"type": "vector,4...
```

[↑ Back to docs](test_knn_py_docs.md)

### `follower`

```
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")

```

[↑ Back to docs](test_knn_py_docs.md)

### `from`

```
import os
from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_knn_py_docs.md)


## G

### `gender_vector`

```
            "variant_id": {"type": "varchar"},
            "gender_vector": {"type": "vector,4,float"},
            "color_vector": {"type": "vector,4...
```

[↑ Back to docs](test_knn_py_docs.md)

### `get_database`

```

            db_obj = infinity1.get_database("default_db")

```

[↑ Back to docs](test_knn_py_docs.md)

### `get_table`

```
            db_obj_2 = infinity2.get_database("default_db")
            table_obj_2 = db_obj_2.get_table("test_knn")
            res, extra_result = t...
```

[↑ Back to docs](test_knn_py_docs.md)


## I

### `Ignore`

```

            db_obj.drop_table("test_knn", ConflictType.Ignore)
            table_obj = db_obj.create_table("test_knn", {
```

[↑ Back to docs](test_knn_py_docs.md)

### `InfinityCluster`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
```

[↑ Back to docs](test_knn_py_docs.md)

### `InfinityException`

```
from infinity.common import ConflictType
from infinity.common import InfinityException
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_knn_py_docs.md)

### `import`

```
import time
import os
```

[↑ Back to docs](test_knn_py_docs.md)

### `import_data`

```
            }, ConflictType.Error)
            res = table_obj.import_data(test_csv_dir, None)
            assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_knn_py_docs.md)

### `infinity`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
```

[↑ Back to docs](test_knn_py_docs.md)

### `infinity1`

```

            infinity1 = cluster.client("node1")
            infinity2 = cluster.client("node2")
```

[↑ Back to docs](test_knn_py_docs.md)

### `infinity2`

```
            infinity1 = cluster.client("node1")
            infinity2 = cluster.client("node2")

```

[↑ Back to docs](test_knn_py_docs.md)

### `infinity_cluster`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
```

[↑ Back to docs](test_knn_py_docs.md)

### `init`

```
import pytest
from infinity_cluster import InfinityCluster
from infinity.common import ConflictType
```

[↑ Back to docs](test_knn_py_docs.md)


## L

### `leader`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_knn_py_docs.md)


## M

### `makedirs`

```
            if not os.path.exists(common_values.TEST_TMP_DIR):
                os.makedirs(common_values.TEST_TMP_DIR)

```

[↑ Back to docs](test_knn_py_docs.md)

### `match_dense`

```

            res, extra_result = table_obj.output(["variant_id", "_row_id"]).match_dense("gender_vector", [1.0] * 4, "float", "ip", 10).to_pl()
      ...
```

[↑ Back to docs](test_knn_py_docs.md)


## N

### `None`

```
            }, ConflictType.Error)
            res = table_obj.import_data(test_csv_dir, None)
            assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_knn_py_docs.md)

### `node1`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_knn_py_docs.md)

### `node2`

```
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")

```

[↑ Back to docs](test_knn_py_docs.md)

### `nodes`

```

            print("init nodes")
            cluster.set_leader("node1")
```

[↑ Back to docs](test_knn_py_docs.md)

### `not`

```
            assert os.path.exists(test_csv_dir)
            if not os.path.exists(common_values.TEST_TMP_DIR):
                os.makedirs(common_valu...
```

[↑ Back to docs](test_knn_py_docs.md)

### `numpy`

```
import os
from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_knn_py_docs.md)


## O

### `other_vector`

```
            "tag_vector": {"type": "vector,4,float"},
            "other_vector": {"type": "vector,4,float"},
            "query_is_recommend": {"type...
```

[↑ Back to docs](test_knn_py_docs.md)

### `output`

```

            res, extra_result = table_obj.output(["variant_id", "_row_id"]).match_dense("gender_vector", [1.0] * 4, "float", "ip", 10).to_pl()
      ...
```

[↑ Back to docs](test_knn_py_docs.md)


## P

### `pandas`

```
from numpy import dtype
import pandas as pd
import pytest
```

[↑ Back to docs](test_knn_py_docs.md)

### `path`

```
            print(f"import file: {test_csv_dir}")
            assert os.path.exists(test_csv_dir)
            if not os.path.exists(common_values.TEST...
```

[↑ Back to docs](test_knn_py_docs.md)

### `print`

```

            print("init nodes")
            cluster.set_leader("node1")
```

[↑ Back to docs](test_knn_py_docs.md)

### `pytest`

```
import pandas as pd
import pytest
from infinity_cluster import InfinityCluster
```

[↑ Back to docs](test_knn_py_docs.md)


## Q

### `query_color`

```
            "query_gender": {"type": "varchar"},
            "query_color": {"type": "varchar"},
            "query_price": {"type": "float"}
```

[↑ Back to docs](test_knn_py_docs.md)

### `query_gender`

```
            "query_is_recommend": {"type": "varchar"},
            "query_gender": {"type": "varchar"},
            "query_color": {"type": "varchar"}...
```

[↑ Back to docs](test_knn_py_docs.md)

### `query_is_recommend`

```
            "other_vector": {"type": "vector,4,float"},
            "query_is_recommend": {"type": "varchar"},
            "query_gender": {"type": "v...
```

[↑ Back to docs](test_knn_py_docs.md)

### `query_price`

```
            "query_color": {"type": "varchar"},
            "query_price": {"type": "float"}
            }, ConflictType.Error)
```

[↑ Back to docs](test_knn_py_docs.md)


## R

### `res`

```
            }, ConflictType.Error)
            res = table_obj.import_data(test_csv_dir, None)
            assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_knn_py_docs.md)


## S

### `self`

```
class TestKnn:
    def test_knn(self, cluster: InfinityCluster):
        with cluster:
```

[↑ Back to docs](test_knn_py_docs.md)

### `set_follower`

```
            cluster.set_leader("node1")
            cluster.set_follower("node2")
            time.sleep(1)
```

[↑ Back to docs](test_knn_py_docs.md)

### `set_leader`

```
            print("init nodes")
            cluster.set_leader("node1")
            cluster.set_follower("node2")
```

[↑ Back to docs](test_knn_py_docs.md)

### `sleep`

```
            cluster.set_follower("node2")
            time.sleep(1)

```

[↑ Back to docs](test_knn_py_docs.md)


## T

### `TEST_DATA_DIR`

```

            test_csv_dir = common_values.TEST_DATA_DIR + "csv/tmp_20240116.csv"
            print(f"import file: {test_csv_dir}")
```

[↑ Back to docs](test_knn_py_docs.md)

### `TEST_TMP_DIR`

```
            assert os.path.exists(test_csv_dir)
            if not os.path.exists(common_values.TEST_TMP_DIR):
                os.makedirs(common_valu...
```

[↑ Back to docs](test_knn_py_docs.md)

### `TestKnn`

```

class TestKnn:
    def test_knn(self, cluster: InfinityCluster):
```

[↑ Back to docs](test_knn_py_docs.md)

### `table_obj`

```
            db_obj.drop_table("test_knn", ConflictType.Ignore)
            table_obj = db_obj.create_table("test_knn", {
            "variant_id": {"t...
```

[↑ Back to docs](test_knn_py_docs.md)

### `table_obj_2`

```
            db_obj_2 = infinity2.get_database("default_db")
            table_obj_2 = db_obj_2.get_table("test_knn")
            res, extra_result = t...
```

[↑ Back to docs](test_knn_py_docs.md)

### `tag_vector`

```
            "category_vector": {"type": "vector,4,float"},
            "tag_vector": {"type": "vector,4,float"},
            "other_vector": {"type": ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_csv_dir`

```

            test_csv_dir = common_values.TEST_DATA_DIR + "csv/tmp_20240116.csv"
            print(f"import file: {test_csv_dir}")
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_knn`

```
class TestKnn:
    def test_knn(self, cluster: InfinityCluster):
        with cluster:
```

[↑ Back to docs](test_knn_py_docs.md)

### `time`

```
import time
import os
```

[↑ Back to docs](test_knn_py_docs.md)

### `tmp_20240116`

```

            test_csv_dir = common_values.TEST_DATA_DIR + "csv/tmp_20240116.csv"
            print(f"import file: {test_csv_dir}")
```

[↑ Back to docs](test_knn_py_docs.md)

### `to_pl`

```

            res, extra_result = table_obj.output(["variant_id", "_row_id"]).match_dense("gender_vector", [1.0] * 4, "float", "ip", 10).to_pl()
      ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `toml`

```
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
            cluster.add_node("node2", "conf/follower.toml")
```

[↑ Back to docs](test_knn_py_docs.md)

### `type`

```
import os
from numpy import dtype
import pandas as pd
```

[↑ Back to docs](test_knn_py_docs.md)


## V

### `varchar`

```
            table_obj = db_obj.create_table("test_knn", {
            "variant_id": {"type": "varchar"},
            "gender_vector": {"type": "vector...
```

[↑ Back to docs](test_knn_py_docs.md)

### `variant_id`

```
            table_obj = db_obj.create_table("test_knn", {
            "variant_id": {"type": "varchar"},
            "gender_vector": {"type": "vector...
```

[↑ Back to docs](test_knn_py_docs.md)

### `vector`

```
            "variant_id": {"type": "varchar"},
            "gender_vector": {"type": "vector,4,float"},
            "color_vector": {"type": "vector,4...
```

[↑ Back to docs](test_knn_py_docs.md)


## W

### `with`

```
    def test_knn(self, cluster: InfinityCluster):
        with cluster:
            cluster.add_node("node1", "conf/leader.toml")
```

[↑ Back to docs](test_knn_py_docs.md)


## _

### `_row_id`

```

            res, extra_result = table_obj.output(["variant_id", "_row_id"]).match_dense("gender_vector", [1.0] * 4, "float", "ip", 10).to_pl()
      ...
```

[↑ Back to docs](test_knn_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
