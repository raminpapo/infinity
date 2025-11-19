# Keywords Index: test_alter.py

**Source:** `python/test_pysdk/test_alter.py`
**Total Keywords:** 119

---


## A

### `abspath`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_alter_py_docs.md)

### `add_columns`

```

    def test_simple_add_columns(self):
        table_name = "test_add_column" + self.suffix
```

[↑ Back to docs](test_alter_py_docs.md)

### `and`

```
import infinity
import pandas as pd
from infinity.common import ConflictType
```

[↑ Back to docs](test_alter_py_docs.md)

### `assert`

```
        res = self.infinity_obj.disconnect()
        assert res.error_code == infinity.ErrorCode.OK

```

[↑ Back to docs](test_alter_py_docs.md)

### `assert_frame_equal`

```
        res, extra_result = table_obj.output(["*"]).to_df()
        pd.testing.assert_frame_equal(
            res,
```

[↑ Back to docs](test_alter_py_docs.md)

### `astype`

```
            res,
            pd.DataFrame({"c1": [1], "c2": [2]}).astype(
                {"c1": dtype("int32"), "c2": dtype("int32")}
```

[↑ Back to docs](test_alter_py_docs.md)

### `autouse`

```
class TestInfinity:
    @pytest.fixture(autouse=True)
    def setup_and_teardown(self, http, suffix):
```

[↑ Back to docs](test_alter_py_docs.md)


## B

### `Bloom`

```
                    "num": 2,
                    "body": "Office for Harmful Blooms",
                    "vec": [4.0, 4.2, 4.3, 4.5],
```

[↑ Back to docs](test_alter_py_docs.md)

### `Blooms`

```
                    "num": 2,
                    "body": "Office for Harmful Blooms",
                    "vec": [4.0, 4.2, 4.3, 4.5],
```

[↑ Back to docs](test_alter_py_docs.md)

### `Burton`

```
                    "num": 3,
                    "body": "A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howar...
```

[↑ Back to docs](test_alter_py_docs.md)

### `body`

```
                "num": {"type": "integer"},
                "body": {"type": "varchar"},
                "vec": {"type": "vector,4,float"},
```

[↑ Back to docs](test_alter_py_docs.md)


## C

### `COLUMN_NOT_EXIST`

```
        res = table_obj.drop_columns("c4")
        assert res.error_code == infinity.ErrorCode.COLUMN_NOT_EXIST

```

[↑ Back to docs](test_alter_py_docs.md)

### `ConflictType`

```
import pandas as pd
from infinity.common import ConflictType
import infinity.index as index
```

[↑ Back to docs](test_alter_py_docs.md)

### `class`

```

class TestInfinity:
    @pytest.fixture(autouse=True)
```

[↑ Back to docs](test_alter_py_docs.md)

### `column_name1`

```
            {
                "column_name1": {"type": "integer", "default": 0},
                "column_name2": {"type": "float", "default": 0.0},
```

[↑ Back to docs](test_alter_py_docs.md)

### `column_name2`

```
                "column_name1": {"type": "integer", "default": 0},
                "column_name2": {"type": "float", "default": 0.0},
                ...
```

[↑ Back to docs](test_alter_py_docs.md)

### `column_name3`

```
                "column_name2": {"type": "float", "default": 0.0},
                "column_name3": {"type": "varchar", "default": ""},
            }
```

[↑ Back to docs](test_alter_py_docs.md)

### `common`

```
import sys
from common import common_values
import infinity
```

[↑ Back to docs](test_alter_py_docs.md)

### `common_values`

```
import sys
from common import common_values
import infinity
```

[↑ Back to docs](test_alter_py_docs.md)

### `conceived`

```
                    "num": 3,
                    "body": "A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howar...
```

[↑ Back to docs](test_alter_py_docs.md)

### `connect`

```
            self.uri = common_values.TEST_LOCAL_HOST
            self.infinity_obj = infinity.connect(self.uri)

```

[↑ Back to docs](test_alter_py_docs.md)

### `create_index`

```

        res = table_obj.create_index(
            "index1", index.IndexInfo("c3", index.IndexType.FullText)
```

[↑ Back to docs](test_alter_py_docs.md)

### `create_table`

```
        db_obj.drop_table(table_name, ConflictType.Ignore)
        table_obj = db_obj.create_table(
            table_name,
```

[↑ Back to docs](test_alter_py_docs.md)

### `current_dir`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_alter_py_docs.md)


## D

### `DUPLICATE_COLUMN_NAME`

```
        res = table_obj.add_columns({"c2": {"type": "varchar", "default": "default"}})
        assert res.error_code == infinity.ErrorCode.DUPLICATE_C...
```

[↑ Back to docs](test_alter_py_docs.md)

### `DataFrame`

```
            res,
            pd.DataFrame({"c1": [1], "c2": [2]}).astype(
                {"c1": dtype("int32"), "c2": dtype("int32")}
```

[↑ Back to docs](test_alter_py_docs.md)

### `data`

```
        table_name = "test_add_column" + self.suffix
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table(table_nam...
```

[↑ Back to docs](test_alter_py_docs.md)

### `db_obj`

```
        table_name = "test_add_column" + self.suffix
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table(table_nam...
```

[↑ Back to docs](test_alter_py_docs.md)

### `def`

```
    @pytest.fixture(autouse=True)
    def setup_and_teardown(self, http, suffix):
        if http:
```

[↑ Back to docs](test_alter_py_docs.md)

### `default`

```
        table_name = "test_add_column" + self.suffix
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table(table_nam...
```

[↑ Back to docs](test_alter_py_docs.md)

### `default_db`

```
        table_name = "test_add_column" + self.suffix
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table(table_nam...
```

[↑ Back to docs](test_alter_py_docs.md)

### `dirname`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_alter_py_docs.md)

### `disconnect`

```

        res = self.infinity_obj.disconnect()
        assert res.error_code == infinity.ErrorCode.OK
```

[↑ Back to docs](test_alter_py_docs.md)

### `done`

```

        print("test done")

```

[↑ Back to docs](test_alter_py_docs.md)

### `drop_columns`

```

    def test_simple_drop_columns(self):
        table_name = "test_drop_column" + self.suffix
```

[↑ Back to docs](test_alter_py_docs.md)

### `drop_table`

```
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table(table_name, ConflictType.Ignore)
        table_obj = db_obj.cr...
```

[↑ Back to docs](test_alter_py_docs.md)

### `dtype`

```
from numpy import dtype
import pytest
```

[↑ Back to docs](test_alter_py_docs.md)


## E

### `ErrorCode`

```
        res = self.infinity_obj.disconnect()
        assert res.error_code == infinity.ErrorCode.OK

```

[↑ Back to docs](test_alter_py_docs.md)

### `efficient`

```
                    "num": 3,
                    "body": "A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howar...
```

[↑ Back to docs](test_alter_py_docs.md)

### `element`

```
                    "num": 3,
                    "body": "A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howar...
```

[↑ Back to docs](test_alter_py_docs.md)

### `else`

```
            self.infinity_obj = infinity_http()
        else:
            self.uri = common_values.TEST_LOCAL_HOST
```

[↑ Back to docs](test_alter_py_docs.md)

### `error_code`

```
        res = self.infinity_obj.disconnect()
        assert res.error_code == infinity.ErrorCode.OK

```

[↑ Back to docs](test_alter_py_docs.md)

### `extra_result`

```

        res, extra_result = table_obj.output(["*"]).to_df()
        pd.testing.assert_frame_equal(
```

[↑ Back to docs](test_alter_py_docs.md)


## F

### `FullText`

```
        res = table_obj.create_index(
            "index1", index.IndexInfo("c3", index.IndexType.FullText)
        )
```

[↑ Back to docs](test_alter_py_docs.md)

### `filter`

```
                    "num": 3,
                    "body": "A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howar...
```

[↑ Back to docs](test_alter_py_docs.md)

### `fixture`

```
class TestInfinity:
    @pytest.fixture(autouse=True)
    def setup_and_teardown(self, http, suffix):
```

[↑ Back to docs](test_alter_py_docs.md)

### `float`

```
                "body": {"type": "varchar"},
                "vec": {"type": "vector,4,float"},
            },
```

[↑ Back to docs](test_alter_py_docs.md)

### `float32`

```
                    "vec": dtype("object"),
                    "column_name2": dtype("float32"),
                    "column_name3": dtype("object"),
```

[↑ Back to docs](test_alter_py_docs.md)

### `for`

```
                    "num": 2,
                    "body": "Office for Harmful Blooms",
                    "vec": [4.0, 4.2, 4.3, 4.5],
```

[↑ Back to docs](test_alter_py_docs.md)

### `from`

```
from numpy import dtype
import pytest
```

[↑ Back to docs](test_alter_py_docs.md)


## G

### `get_database`

```
        table_name = "test_add_column" + self.suffix
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table(table_nam...
```

[↑ Back to docs](test_alter_py_docs.md)


## H

### `Harmful`

```
                    "num": 2,
                    "body": "Office for Harmful Blooms",
                    "vec": [4.0, 4.2, 4.3, 4.5],
```

[↑ Back to docs](test_alter_py_docs.md)

### `Howard`

```
                    "num": 3,
                    "body": "A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howar...
```

[↑ Back to docs](test_alter_py_docs.md)

### `harmful`

```
                    "num": 1,
                    "body": "unnecessary and harmful",
                    "vec": [1.0, 1.2, 0.8, 0.9],
```

[↑ Back to docs](test_alter_py_docs.md)

### `http`

```
import importlib
from infinity_http import infinity_http

```

[↑ Back to docs](test_alter_py_docs.md)


## I

### `Ignore`

```
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table(table_name, ConflictType.Ignore)
        table_obj = db_obj.cr...
```

[↑ Back to docs](test_alter_py_docs.md)

### `IndexInfo`

```
        res = table_obj.create_index(
            "index1", index.IndexInfo("c3", index.IndexType.FullText)
        )
```

[↑ Back to docs](test_alter_py_docs.md)

### `IndexType`

```
        res = table_obj.create_index(
            "index1", index.IndexInfo("c3", index.IndexType.FullText)
        )
```

[↑ Back to docs](test_alter_py_docs.md)

### `import`

```
from numpy import dtype
import pytest
```

[↑ Back to docs](test_alter_py_docs.md)

### `importlib`

```
    sys.path.insert(0, parent_dir)
import importlib
from infinity_http import infinity_http
```

[↑ Back to docs](test_alter_py_docs.md)

### `index`

```
from infinity.common import ConflictType
import infinity.index as index

```

[↑ Back to docs](test_alter_py_docs.md)

### `index1`

```
        res = table_obj.create_index(
            "index1", index.IndexInfo("c3", index.IndexType.FullText)
        )
```

[↑ Back to docs](test_alter_py_docs.md)

### `infinity`

```
from common import common_values
import infinity
import pandas as pd
```

[↑ Back to docs](test_alter_py_docs.md)

### `infinity_http`

```
import importlib
from infinity_http import infinity_http

```

[↑ Back to docs](test_alter_py_docs.md)

### `infinity_obj`

```
            self.uri = common_values.TEST_LOCAL_HOST
            self.infinity_obj = infinity_http()
        else:
```

[↑ Back to docs](test_alter_py_docs.md)

### `insert`

```
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
import importlib
```

[↑ Back to docs](test_alter_py_docs.md)

### `int`

```
            {
                "c1": {"type": "int"},
                "c2": {"type": "int"},
```

[↑ Back to docs](test_alter_py_docs.md)

### `int32`

```
            pd.DataFrame({"c1": [1], "c2": [2]}).astype(
                {"c1": dtype("int32"), "c2": dtype("int32")}
            )
```

[↑ Back to docs](test_alter_py_docs.md)

### `integer`

```
            {
                "num": {"type": "integer"},
                "body": {"type": "varchar"},
```

[↑ Back to docs](test_alter_py_docs.md)


## M

### `member`

```
                    "num": 3,
                    "body": "A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howar...
```

[↑ Back to docs](test_alter_py_docs.md)


## N

### `NOT_SUPPORTED`

```
        res = table_obj.add_columns({"c3": {"type": "varchar"}})
        assert res.error_code == infinity.ErrorCode.NOT_SUPPORTED

```

[↑ Back to docs](test_alter_py_docs.md)

### `None`

```
        )
        assert table_obj is not None

```

[↑ Back to docs](test_alter_py_docs.md)

### `not`

```
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
```

[↑ Back to docs](test_alter_py_docs.md)

### `num`

```
from numpy import dtype
import pytest
```

[↑ Back to docs](test_alter_py_docs.md)

### `numpy`

```
from numpy import dtype
import pytest
```

[↑ Back to docs](test_alter_py_docs.md)


## O

### `Office`

```
                    "num": 2,
                    "body": "Office for Harmful Blooms",
                    "vec": [4.0, 4.2, 4.3, 4.5],
```

[↑ Back to docs](test_alter_py_docs.md)

### `object`

```
            pd.DataFrame({"c1": [1], "c2": [2], "c3": ["default"]}).astype(
                {"c1": dtype("int32"), "c2": dtype("int32"), "c3": dtype("...
```

[↑ Back to docs](test_alter_py_docs.md)

### `output`

```

        res, extra_result = table_obj.output(["*"]).to_df()
        pd.testing.assert_frame_equal(
```

[↑ Back to docs](test_alter_py_docs.md)


## P

### `pandas`

```
import infinity
import pandas as pd
from infinity.common import ConflictType
```

[↑ Back to docs](test_alter_py_docs.md)

### `parent_dir`

```
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
```

[↑ Back to docs](test_alter_py_docs.md)

### `path`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_alter_py_docs.md)

### `print`

```
        result, extra_result = table_obj.output(["*"]).to_df()
        print(result)
        pd.testing.assert_frame_equal(
```

[↑ Back to docs](test_alter_py_docs.md)

### `probabilistic`

```
                    "num": 3,
                    "body": "A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howar...
```

[↑ Back to docs](test_alter_py_docs.md)

### `pytest`

```
from numpy import dtype
import pytest
import os
```

[↑ Back to docs](test_alter_py_docs.md)


## R

### `res`

```

        res = self.infinity_obj.disconnect()
        assert res.error_code == infinity.ErrorCode.OK
```

[↑ Back to docs](test_alter_py_docs.md)

### `result`

```

        res, extra_result = table_obj.output(["*"]).to_df()
        pd.testing.assert_frame_equal(
```

[↑ Back to docs](test_alter_py_docs.md)


## S

### `self`

```
    @pytest.fixture(autouse=True)
    def setup_and_teardown(self, http, suffix):
        if http:
```

[↑ Back to docs](test_alter_py_docs.md)

### `set`

```
    @pytest.fixture(autouse=True)
    def setup_and_teardown(self, http, suffix):
        if http:
```

[↑ Back to docs](test_alter_py_docs.md)

### `setup_and_teardown`

```
    @pytest.fixture(autouse=True)
    def setup_and_teardown(self, http, suffix):
        if http:
```

[↑ Back to docs](test_alter_py_docs.md)

### `space`

```
                    "num": 3,
                    "body": "A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howar...
```

[↑ Back to docs](test_alter_py_docs.md)

### `structure`

```
                    "num": 3,
                    "body": "A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howar...
```

[↑ Back to docs](test_alter_py_docs.md)

### `suffix`

```
    @pytest.fixture(autouse=True)
    def setup_and_teardown(self, http, suffix):
        if http:
```

[↑ Back to docs](test_alter_py_docs.md)

### `sys`

```
import os
import sys
from common import common_values
```

[↑ Back to docs](test_alter_py_docs.md)


## T

### `TEST_LOCAL_HOST`

```
        if http:
            self.uri = common_values.TEST_LOCAL_HOST
            self.infinity_obj = infinity_http()
```

[↑ Back to docs](test_alter_py_docs.md)

### `TestInfinity`

```

class TestInfinity:
    @pytest.fixture(autouse=True)
```

[↑ Back to docs](test_alter_py_docs.md)

### `True`

```
class TestInfinity:
    @pytest.fixture(autouse=True)
    def setup_and_teardown(self, http, suffix):
```

[↑ Back to docs](test_alter_py_docs.md)

### `table_name`

```
    def test_simple_add_columns(self):
        table_name = "test_add_column" + self.suffix
        db_obj = self.infinity_obj.get_database("default_d...
```

[↑ Back to docs](test_alter_py_docs.md)

### `table_obj`

```
        db_obj.drop_table(table_name, ConflictType.Ignore)
        table_obj = db_obj.create_table(
            table_name,
```

[↑ Back to docs](test_alter_py_docs.md)

### `test`

```
from numpy import dtype
import pytest
import os
```

[↑ Back to docs](test_alter_py_docs.md)

### `test2`

```

        table_obj.insert([{"c1": 2, "c3": "test2"}])

```

[↑ Back to docs](test_alter_py_docs.md)

### `test_add_column`

```
    def test_simple_add_columns(self):
        table_name = "test_add_column" + self.suffix
        db_obj = self.infinity_obj.get_database("default_d...
```

[↑ Back to docs](test_alter_py_docs.md)

### `test_add_drop_column_with_index`

```

    def test_add_drop_column_with_index(self):
        table_name = "test_add_drop_column_with_index" + self.suffix
```

[↑ Back to docs](test_alter_py_docs.md)

### `test_drop_column`

```
    def test_simple_drop_columns(self):
        table_name = "test_drop_column" + self.suffix
        db_obj = self.infinity_obj.get_database("default...
```

[↑ Back to docs](test_alter_py_docs.md)

### `test_insert_after_drop_columns`

```

    def test_insert_after_drop_columns(self):
        table_name = "testing_table" + self.suffix
```

[↑ Back to docs](test_alter_py_docs.md)

### `test_simple_add_columns`

```

    def test_simple_add_columns(self):
        table_name = "test_add_column" + self.suffix
```

[↑ Back to docs](test_alter_py_docs.md)

### `test_simple_drop_columns`

```

    def test_simple_drop_columns(self):
        table_name = "test_drop_column" + self.suffix
```

[↑ Back to docs](test_alter_py_docs.md)

### `testing`

```
        res, extra_result = table_obj.output(["*"]).to_df()
        pd.testing.assert_frame_equal(
            res,
```

[↑ Back to docs](test_alter_py_docs.md)

### `testing_table`

```
    def test_insert_after_drop_columns(self):
        table_name = "testing_table" + self.suffix
        db_obj = self.infinity_obj.get_database("defa...
```

[↑ Back to docs](test_alter_py_docs.md)

### `that`

```
                    "num": 3,
                    "body": "A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howar...
```

[↑ Back to docs](test_alter_py_docs.md)

### `to_df`

```

        res, extra_result = table_obj.output(["*"]).to_df()
        pd.testing.assert_frame_equal(
```

[↑ Back to docs](test_alter_py_docs.md)

### `type`

```
from numpy import dtype
import pytest
```

[↑ Back to docs](test_alter_py_docs.md)


## U

### `unnecessary`

```
                    "num": 1,
                    "body": "unnecessary and harmful",
                    "vec": [1.0, 1.2, 0.8, 0.9],
```

[↑ Back to docs](test_alter_py_docs.md)

### `uri`

```
        if http:
            self.uri = common_values.TEST_LOCAL_HOST
            self.infinity_obj = infinity_http()
```

[↑ Back to docs](test_alter_py_docs.md)

### `used`

```
                    "num": 3,
                    "body": "A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howar...
```

[↑ Back to docs](test_alter_py_docs.md)


## V

### `varchar`

```

        res = table_obj.add_columns({"c2": {"type": "varchar", "default": "default"}})
        assert res.error_code == infinity.ErrorCode.DUPLICATE_...
```

[↑ Back to docs](test_alter_py_docs.md)

### `vec`

```
                "body": {"type": "varchar"},
                "vec": {"type": "vector,4,float"},
            },
```

[↑ Back to docs](test_alter_py_docs.md)

### `vector`

```
                "body": {"type": "varchar"},
                "vec": {"type": "vector,4,float"},
            },
```

[↑ Back to docs](test_alter_py_docs.md)


## W

### `whether`

```
                    "num": 3,
                    "body": "A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howar...
```

[↑ Back to docs](test_alter_py_docs.md)


## Y

### `yield`

```
        self.suffix = suffix
        yield

```

[↑ Back to docs](test_alter_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
