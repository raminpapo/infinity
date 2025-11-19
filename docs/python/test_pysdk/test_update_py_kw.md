# Keywords Index: test_update.py

**Source:** `python/test_pysdk/test_update.py`
**Total Keywords:** 170

---


## A

### `abspath`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_update_py_docs.md)

### `after`

```
            - update table_4 set c2 = 90, c3 = 900 where c1 = 1
            - after:
                - (1, 90, 900)
```

[↑ Back to docs](test_update_py_docs.md)

### `all`

```
            - 'table_4'
        expect: all operations successfully
        """
```

[↑ Back to docs](test_update_py_docs.md)

### `and`

```
import time
import pandas as pd
import pytest
```

[↑ Back to docs](test_update_py_docs.md)

### `apis`

```
        """
        target: test table update apis
        method:
```

[↑ Back to docs](test_update_py_docs.md)

### `args`

```
        assert e.type == InfinityException
        assert e.value.args[0] == ErrorCode.COLUMN_NOT_EXIST or e.value.args[0] == ErrorCode.SYNTAX_ERROR

```

[↑ Back to docs](test_update_py_docs.md)

### `assert`

```
                                     "c2": {"type": "int"}, "c3": {"type": "int"}}, ConflictType.Error)
        assert table_obj is not None

```

[↑ Back to docs](test_update_py_docs.md)

### `assert_frame_equal`

```
        res, extra_result = table_obj.output(["*"]).to_df()
        pd.testing.assert_frame_equal(res, pd.DataFrame(
            {'c1': (2, 3, 4, 1), ...
```

[↑ Back to docs](test_update_py_docs.md)

### `astype`

```
            {'c1': (2, 3, 4, 1), 'c2': (20, 30, 40, 90), 'c3': (200, 300, 400, 900)})
                                      .astype({'c1': dtype('int3...
```

[↑ Back to docs](test_update_py_docs.md)


## C

### `COLUMN_NOT_EXIST`

```
        assert e.type == InfinityException
        assert e.value.args[0] == ErrorCode.COLUMN_NOT_EXIST or e.value.args[0] == ErrorCode.SYNTAX_ERROR

```

[↑ Back to docs](test_update_py_docs.md)

### `ConflictType`

```
from infinity.errors import ErrorCode
from infinity.common import ConflictType, InfinityException, SparseVector
from common.utils import trace_expecte...
```

[↑ Back to docs](test_update_py_docs.md)

### `class`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_update_py_docs.md)

### `cls`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
    else:
```

[↑ Back to docs](test_update_py_docs.md)

### `common`

```
from numpy import dtype
from common import common_values
import infinity
```

[↑ Back to docs](test_update_py_docs.md)

### `common_values`

```
from numpy import dtype
from common import common_values
import infinity
```

[↑ Back to docs](test_update_py_docs.md)

### `config`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_update_py_docs.md)

### `conflict_type`

```

        db_obj.drop_table(table_name="test_update" + suffix, conflict_type=ConflictType.Ignore)

```

[↑ Back to docs](test_update_py_docs.md)

### `connect`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity.connect(uri)
    request.cls.uri = uri
```

[↑ Back to docs](test_update_py_docs.md)

### `constraints`

```
        table_obj = db_obj.create_table(
            "test_update" + suffix, {"c1": {"type": "int", "constraints": ["primary key", "not null"]},
     ...
```

[↑ Back to docs](test_update_py_docs.md)

### `content`

```
            "name": {"type": "varchar"},
            "content": {"type": "varchar"},
            "content_demo_dense": {"type": "vector,4,float"},
```

[↑ Back to docs](test_update_py_docs.md)

### `content_demo_dense`

```
            "content": {"type": "varchar"},
            "content_demo_dense": {"type": "vector,4,float"},
            "content_demo_sparse": {"type": ...
```

[↑ Back to docs](test_update_py_docs.md)

### `content_demo_sparse`

```
            "content_demo_dense": {"type": "vector,4,float"},
            "content_demo_sparse": {"type": "sparse,100,float,int"}
        })
```

[↑ Back to docs](test_update_py_docs.md)

### `count`

```

        res, extra_result = tb_obj.output(["count(*)"]).to_pl()
        assert res.height == 1 and res.width == 1 and res.item(0, 0) == 0
```

[↑ Back to docs](test_update_py_docs.md)

### `create`

```
        method:
        1. create tables
            - 'table_4'
```

[↑ Back to docs](test_update_py_docs.md)

### `create_table`

```
        # infinity
        table_obj = db_obj.create_table(
            "test_update" + suffix, {"c1": {"type": "int", "constraints": ["primary key", ...
```

[↑ Back to docs](test_update_py_docs.md)

### `current_dir`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_update_py_docs.md)


## D

### `DataFrame`

```
        res, extra_result = table_obj.output(["*"]).to_df()
        pd.testing.assert_frame_equal(res, pd.DataFrame(
            {'c1': (2, 3, 4, 1), ...
```

[↑ Back to docs](test_update_py_docs.md)

### `db_obj`

```
        """
        db_obj = self.infinity_obj.get_database("default_db")

```

[↑ Back to docs](test_update_py_docs.md)

### `def`

```
@pytest.fixture(scope="class")
def http(request):
    return request.config.getoption("--http")
```

[↑ Back to docs](test_update_py_docs.md)

### `default_db`

```
        """
        db_obj = self.infinity_obj.get_database("default_db")

```

[↑ Back to docs](test_update_py_docs.md)

### `delete`

```
            - (4, 40, 400)
        3. delete
            - update table_4 set c2 = 90, c3 = 900 where c1 = 1
```

[↑ Back to docs](test_update_py_docs.md)

### `delete_res`

```
        table_obj.delete("c1 = 1")
        delete_res, extra_result = table_obj.output(["*"]).to_df()
        print(delete_res)
```

[↑ Back to docs](test_update_py_docs.md)

### `dirname`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_update_py_docs.md)

### `disconnect`

```
    yield
    request.cls.infinity_obj.disconnect()

```

[↑ Back to docs](test_update_py_docs.md)

### `drop`

```
                - (4, 80, 800)
        4. drop tables
            - 'table_4'
```

[↑ Back to docs](test_update_py_docs.md)

### `drop_table`

```

        db_obj.drop_table(table_name="test_update" + suffix, conflict_type=ConflictType.Ignore)

```

[↑ Back to docs](test_update_py_docs.md)

### `dtype`

```
import pytest
from numpy import dtype
from common import common_values
```

[↑ Back to docs](test_update_py_docs.md)


## E

### `Error`

```
import infinity
from infinity.errors import ErrorCode
from infinity.common import ConflictType, InfinityException, SparseVector
```

[↑ Back to docs](test_update_py_docs.md)

### `ErrorCode`

```
import infinity
from infinity.errors import ErrorCode
from infinity.common import ConflictType, InfinityException, SparseVector
```

[↑ Back to docs](test_update_py_docs.md)

### `Exception`

```
from infinity.errors import ErrorCode
from infinity.common import ConflictType, InfinityException, SparseVector
from common.utils import trace_expecte...
```

[↑ Back to docs](test_update_py_docs.md)

### `else`

```
        request.cls.infinity_obj = infinity_http()
    else:
        uri = common_values.TEST_LOCAL_HOST
```

[↑ Back to docs](test_update_py_docs.md)

### `error_code`

```
             {"c1": 4, "c2": 40, "c3": 400}])
        assert res.error_code == ErrorCode.OK

```

[↑ Back to docs](test_update_py_docs.md)

### `errors`

```
import infinity
from infinity.errors import ErrorCode
from infinity.common import ConflictType, InfinityException, SparseVector
```

[↑ Back to docs](test_update_py_docs.md)

### `except`

```
from infinity.common import ConflictType, InfinityException, SparseVector
from common.utils import trace_expected_exceptions

```

[↑ Back to docs](test_update_py_docs.md)

### `expect`

```
from infinity.common import ConflictType, InfinityException, SparseVector
from common.utils import trace_expected_exceptions

```

[↑ Back to docs](test_update_py_docs.md)

### `extra_result`

```

        res, extra_result = table_obj.output(["*"]).to_df()
        pd.testing.assert_frame_equal(res, pd.DataFrame(
```

[↑ Back to docs](test_update_py_docs.md)


## F

### `filter_list`

```

    @pytest.mark.parametrize("filter_list", [
        "c1 > 10",
```

[↑ Back to docs](test_update_py_docs.md)

### `fixture`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_update_py_docs.md)

### `float`

```

    @pytest.mark.parametrize("types", ["int", "float"])
    @pytest.mark.parametrize("types_example", [
```

[↑ Back to docs](test_update_py_docs.md)

### `for`

```
        db_obj = self.infinity_obj.get_database("default_db")
        for i in range(len(common_values.types_array)):
            db_obj.drop_table("t...
```

[↑ Back to docs](test_update_py_docs.md)

### `format`

```
                res, extra_result = tb_obj.output(["*"]).to_df()
                print("update type: {} \n {}".format(common_values.types_array[i], re...
```

[↑ Back to docs](test_update_py_docs.md)

### `from`

```
import pytest
from numpy import dtype
from common import common_values
```

[↑ Back to docs](test_update_py_docs.md)


## G

### `get_database`

```
        """
        db_obj = self.infinity_obj.get_database("default_db")

```

[↑ Back to docs](test_update_py_docs.md)

### `getoption`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_update_py_docs.md)

### `good`

```
                "id": 1,
                "name": "good",
                "content": "new content",
```

[↑ Back to docs](test_update_py_docs.md)


## H

### `height`

```
        res, extra_result = tb_obj.output(["count(*)"]).to_pl()
        assert res.height == 1 and res.width == 1 and res.item(0, 0) == 0

```

[↑ Back to docs](test_update_py_docs.md)

### `hello`

```
    @pytest.mark.parametrize("types", ["varchar"])
    @pytest.mark.parametrize("types_example_1", ["hello"])
    @pytest.mark.parametrize("types_exam...
```

[↑ Back to docs](test_update_py_docs.md)

### `http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http

```

[↑ Back to docs](test_update_py_docs.md)


## I

### `Ignore`

```

        db_obj.drop_table(table_name="test_update" + suffix, conflict_type=ConflictType.Ignore)

```

[↑ Back to docs](test_update_py_docs.md)

### `InfinityException`

```
from infinity.errors import ErrorCode
from infinity.common import ConflictType, InfinityException, SparseVector
from common.utils import trace_expecte...
```

[↑ Back to docs](test_update_py_docs.md)

### `import`

```
import sys
import os
```

[↑ Back to docs](test_update_py_docs.md)

### `infinity`

```
from common import common_values
import infinity
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_update_py_docs.md)

### `infinity_http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http

```

[↑ Back to docs](test_update_py_docs.md)

### `infinity_obj`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
    else:
```

[↑ Back to docs](test_update_py_docs.md)

### `insert`

```
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http
```

[↑ Back to docs](test_update_py_docs.md)

### `insert_res`

```
        table_obj.insert(values)
        insert_res, extra_result = table_obj.output(["*"]).to_df()
        print(insert_res)
```

[↑ Back to docs](test_update_py_docs.md)

### `int`

```
            - 'table_4'
                - c1 int primary key
                - c2 int
```

[↑ Back to docs](test_update_py_docs.md)

### `int32`

```
            {'c1': (2, 3, 4, 1), 'c2': (20, 30, 40, 90), 'c3': (200, 300, 400, 900)})
                                      .astype({'c1': dtype('int3...
```

[↑ Back to docs](test_update_py_docs.md)

### `integer`

```
        table_instance = db_obj.create_table("test_update_sparse_vector" + suffix, {
            "id": {"type": "integer"},
            "name": {"type...
```

[↑ Back to docs](test_update_py_docs.md)

### `item`

```
        res, extra_result = tb_obj.output(["count(*)"]).to_pl()
        assert res.height == 1 and res.width == 1 and res.item(0, 0) == 0

```

[↑ Back to docs](test_update_py_docs.md)


## K

### `key`

```
            - 'table_4'
                - c1 int primary key
                - c2 int
```

[↑ Back to docs](test_update_py_docs.md)


## L

### `len`

```
        db_obj = self.infinity_obj.get_database("default_db")
        for i in range(len(common_values.types_array)):
            db_obj.drop_table("t...
```

[↑ Back to docs](test_update_py_docs.md)


## M

### `mark`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_update_py_docs.md)

### `method`

```
        target: test table update apis
        method:
        1. create tables
```

[↑ Back to docs](test_update_py_docs.md)


## N

### `NOT_SUPPORTED_TYPE_CONVERSION`

```
        assert e.type == InfinityException
        assert e.value.args[0] == ErrorCode.NOT_SUPPORTED_TYPE_CONVERSION

```

[↑ Back to docs](test_update_py_docs.md)

### `None`

```
                                     "c2": {"type": "int"}, "c3": {"type": "int"}}, ConflictType.Error)
        assert table_obj is not None

```

[↑ Back to docs](test_update_py_docs.md)

### `name`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_update_py_docs.md)

### `new`

```
    ])
    def test_update_new_value(self, types, types_example, suffix):
        # connect
```

[↑ Back to docs](test_update_py_docs.md)

### `not`

```
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
```

[↑ Back to docs](test_update_py_docs.md)

### `null`

```
        table_obj = db_obj.create_table(
            "test_update" + suffix, {"c1": {"type": "int", "constraints": ["primary key", "not null"]},
     ...
```

[↑ Back to docs](test_update_py_docs.md)

### `numpy`

```
import pytest
from numpy import dtype
from common import common_values
```

[↑ Back to docs](test_update_py_docs.md)


## O

### `operations`

```
            - 'table_4'
        expect: all operations successfully
        """
```

[↑ Back to docs](test_update_py_docs.md)

### `output`

```

        res, extra_result = table_obj.output(["*"]).to_df()
        pd.testing.assert_frame_equal(res, pd.DataFrame(
```

[↑ Back to docs](test_update_py_docs.md)


## P

### `pandas`

```
import time
import pandas as pd
import pytest
```

[↑ Back to docs](test_update_py_docs.md)

### `param`

```

    @pytest.mark.parametrize("types", ["varchar"])
    @pytest.mark.parametrize("types_example_1", ["hello"])
```

[↑ Back to docs](test_update_py_docs.md)

### `parametrize`

```

    @pytest.mark.parametrize("types", ["varchar"])
    @pytest.mark.parametrize("types_example_1", ["hello"])
```

[↑ Back to docs](test_update_py_docs.md)

### `parent_dir`

```
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
```

[↑ Back to docs](test_update_py_docs.md)

### `path`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_update_py_docs.md)

### `primary`

```
            - 'table_4'
                - c1 int primary key
                - c2 int
```

[↑ Back to docs](test_update_py_docs.md)

### `print`

```
                res, extra_result = tb_obj.output(["*"]).to_df()
                print(res)
                print("insert c1 = " + str(common_values.t...
```

[↑ Back to docs](test_update_py_docs.md)

### `pytest`

```
import pandas as pd
import pytest
from numpy import dtype
```

[↑ Back to docs](test_update_py_docs.md)


## R

### `raises`

```

        with pytest.raises(InfinityException) as e:
            table_obj.update(None, {"c2": 90, "c3": 900})
```

[↑ Back to docs](test_update_py_docs.md)

### `range`

```
        db_obj = self.infinity_obj.get_database("default_db")
        for i in range(len(common_values.types_array)):
            db_obj.drop_table("t...
```

[↑ Back to docs](test_update_py_docs.md)

### `request`

```
@pytest.fixture(scope="class")
def http(request):
    return request.config.getoption("--http")
```

[↑ Back to docs](test_update_py_docs.md)

### `res`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_update_py_docs.md)

### `return`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_update_py_docs.md)


## S

### `SYNTAX_ERROR`

```
        assert e.type == InfinityException
        assert e.value.args[0] == ErrorCode.COLUMN_NOT_EXIST or e.value.args[0] == ErrorCode.SYNTAX_ERROR

```

[↑ Back to docs](test_update_py_docs.md)

### `SparseVector`

```
from infinity.errors import ErrorCode
from infinity.common import ConflictType, InfinityException, SparseVector
from common.utils import trace_expecte...
```

[↑ Back to docs](test_update_py_docs.md)

### `scope`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_update_py_docs.md)

### `self`

```
class TestInfinity:
    # def test_version(self):
    #     self.test_infinity_obj._test_version()
```

[↑ Back to docs](test_update_py_docs.md)

### `set`

```
@pytest.fixture(scope="class")
def setup_class(request, http):
    if http:
```

[↑ Back to docs](test_update_py_docs.md)

### `setup_class`

```
@pytest.fixture(scope="class")
def setup_class(request, http):
    if http:
```

[↑ Back to docs](test_update_py_docs.md)

### `skip_if_http`

```

    @pytest.mark.usefixtures("skip_if_http")
    def test_update_sparse_vector(self, suffix):
```

[↑ Back to docs](test_update_py_docs.md)

### `sleep`

```

        time.sleep(60)

```

[↑ Back to docs](test_update_py_docs.md)

### `slow`

```

    @pytest.mark.slow
    def test_update_inserted_long_before(self, suffix):
```

[↑ Back to docs](test_update_py_docs.md)

### `sparse`

```
    @pytest.mark.usefixtures("skip_if_http")
    def test_update_sparse_vector(self, suffix):
        # connect
```

[↑ Back to docs](test_update_py_docs.md)

### `str`

```
        table_obj = db_obj.create_table(
            "test_update" + suffix, {"c1": {"type": "int", "constraints": ["primary key", "not null"]},
     ...
```

[↑ Back to docs](test_update_py_docs.md)

### `successfully`

```
            - 'table_4'
        expect: all operations successfully
        """
```

[↑ Back to docs](test_update_py_docs.md)

### `suffix`

```
@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
class TestInfinity:
```

[↑ Back to docs](test_update_py_docs.md)

### `sys`

```
import sys
import os
```

[↑ Back to docs](test_update_py_docs.md)


## T

### `TABLE_NOT_EXIST`

```
        assert e.type == InfinityException
        assert e.value.args[0] == ErrorCode.TABLE_NOT_EXIST

```

[↑ Back to docs](test_update_py_docs.md)

### `TEST_LOCAL_HOST`

```
    if http:
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
```

[↑ Back to docs](test_update_py_docs.md)

### `TestInfinity`

```
@pytest.mark.usefixtures("suffix")
class TestInfinity:
    # def test_version(self):
```

[↑ Back to docs](test_update_py_docs.md)

### `table`

```
        """
        target: test table update apis
        method:
```

[↑ Back to docs](test_update_py_docs.md)

### `table_4`

```
        1. create tables
            - 'table_4'
                - c1 int primary key
```

[↑ Back to docs](test_update_py_docs.md)

### `table_instance`

```
        db_obj.drop_table("test_update_sparse_vector" + suffix, ConflictType.Ignore)
        table_instance = db_obj.create_table("test_update_sparse_...
```

[↑ Back to docs](test_update_py_docs.md)

### `table_name`

```

        db_obj.drop_table(table_name="test_update" + suffix, conflict_type=ConflictType.Ignore)

```

[↑ Back to docs](test_update_py_docs.md)

### `table_obj`

```
        # infinity
        table_obj = db_obj.create_table(
            "test_update" + suffix, {"c1": {"type": "int", "constraints": ["primary key", ...
```

[↑ Back to docs](test_update_py_docs.md)

### `tables`

```
        method:
        1. create tables
            - 'table_4'
```

[↑ Back to docs](test_update_py_docs.md)

### `target`

```
        """
        target: test table update apis
        method:
```

[↑ Back to docs](test_update_py_docs.md)

### `tb_obj`

```

        tb_obj = db_obj.create_table("test_update_empty_table" + suffix,
                                     {"c1": {"type": "int"}, "c2": {"type": ...
```

[↑ Back to docs](test_update_py_docs.md)

### `test`

```
import pandas as pd
import pytest
from numpy import dtype
```

[↑ Back to docs](test_update_py_docs.md)

### `test_filter_expression`

```
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table("test_filter_expression" + suffix, ConflictType.Ignore)
      ...
```

[↑ Back to docs](test_update_py_docs.md)

### `test_infinity_obj`

```
    # def test_version(self):
    #     self.test_infinity_obj._test_version()
    def test_update(self, suffix):
```

[↑ Back to docs](test_update_py_docs.md)

### `test_invalid_filter_expression`

```
    @pytest.mark.parametrize("types_example", [1, 1.333])
    def test_invalid_filter_expression(self, filter_list, types_example, suffix):
        # ...
```

[↑ Back to docs](test_update_py_docs.md)

### `test_update`

```
    #     self.test_infinity_obj._test_version()
    def test_update(self, suffix):
        """
```

[↑ Back to docs](test_update_py_docs.md)

### `test_update_all_row_is_met_the_condition`

```
    @trace_expected_exceptions
    def test_update_all_row_is_met_the_condition(self, suffix):

```

[↑ Back to docs](test_update_py_docs.md)

### `test_update_before_delete`

```

    def test_update_before_delete(self, suffix):
        # connect
```

[↑ Back to docs](test_update_py_docs.md)

### `test_update_dropped_table`

```

    def test_update_dropped_table(self, suffix):
        # connect
```

[↑ Back to docs](test_update_py_docs.md)

### `test_update_embedding`

```

    def test_update_embedding(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_update_py_docs.md)

### `test_update_empty_table`

```
    @trace_expected_exceptions
    def test_update_empty_table(self, suffix):

```

[↑ Back to docs](test_update_py_docs.md)

### `test_update_inserted_long_before`

```
    @pytest.mark.slow
    def test_update_inserted_long_before(self, suffix):
        # connect
```

[↑ Back to docs](test_update_py_docs.md)

### `test_update_invalid_value`

```
    @pytest.mark.parametrize("types_example_2", [[1, 2, 3]])
    def test_update_invalid_value_1(self, types, types_example_1, types_example_2, suffix...
```

[↑ Back to docs](test_update_py_docs.md)

### `test_update_invalid_value_1`

```
    @pytest.mark.parametrize("types_example_2", [[1, 2, 3]])
    def test_update_invalid_value_1(self, types, types_example_1, types_example_2, suffix...
```

[↑ Back to docs](test_update_py_docs.md)

### `test_update_invalid_value_2`

```
    ])
    def test_update_invalid_value_2(self, types, types_example, suffix):
        # connect
```

[↑ Back to docs](test_update_py_docs.md)

### `test_update_new_value`

```
    ])
    def test_update_new_value(self, types, types_example, suffix):
        # connect
```

[↑ Back to docs](test_update_py_docs.md)

### `test_update_no_row_is_met_the_condition`

```
    @trace_expected_exceptions
    def test_update_no_row_is_met_the_condition(self, suffix):

```

[↑ Back to docs](test_update_py_docs.md)

### `test_update_sparse_vector`

```
    @pytest.mark.usefixtures("skip_if_http")
    def test_update_sparse_vector(self, suffix):
        # connect
```

[↑ Back to docs](test_update_py_docs.md)

### `test_update_table_with_one_block`

```
    @trace_expected_exceptions
    def test_update_table_with_one_block(self, suffix):
        # connect
```

[↑ Back to docs](test_update_py_docs.md)

### `test_update_table_with_two_blocks`

```

    def test_update_table_with_two_blocks(self, suffix):
        # connect
```

[↑ Back to docs](test_update_py_docs.md)

### `test_valid_filter_expression`

```
    @pytest.mark.parametrize("types_example", [1, 1.333])
    def test_valid_filter_expression(self, filter_list, types_example, suffix):
        # co...
```

[↑ Back to docs](test_update_py_docs.md)

### `test_version`

```
class TestInfinity:
    # def test_version(self):
    #     self.test_infinity_obj._test_version()
```

[↑ Back to docs](test_update_py_docs.md)

### `testing`

```
        res, extra_result = table_obj.output(["*"]).to_df()
        pd.testing.assert_frame_equal(res, pd.DataFrame(
            {'c1': (2, 3, 4, 1), ...
```

[↑ Back to docs](test_update_py_docs.md)

### `time`

```
import os
import time
import pandas as pd
```

[↑ Back to docs](test_update_py_docs.md)

### `to_df`

```

        res, extra_result = table_obj.output(["*"]).to_df()
        pd.testing.assert_frame_equal(res, pd.DataFrame(
```

[↑ Back to docs](test_update_py_docs.md)

### `to_pl`

```

        res, extra_result = tb_obj.output(["count(*)"]).to_pl()
        assert res.height == 1 and res.width == 1 and res.item(0, 0) == 0
```

[↑ Back to docs](test_update_py_docs.md)

### `trace_expected_exceptions`

```
from infinity.common import ConflictType, InfinityException, SparseVector
from common.utils import trace_expected_exceptions

```

[↑ Back to docs](test_update_py_docs.md)

### `try`

```

            try:
                tb_obj.insert([{"c1": common_values.types_example_array[i],
```

[↑ Back to docs](test_update_py_docs.md)

### `type`

```
import pytest
from numpy import dtype
from common import common_values
```

[↑ Back to docs](test_update_py_docs.md)

### `types`

```
        db_obj = self.infinity_obj.get_database("default_db")
        for i in range(len(common_values.types_array)):
            db_obj.drop_table("t...
```

[↑ Back to docs](test_update_py_docs.md)

### `types_array`

```
        db_obj = self.infinity_obj.get_database("default_db")
        for i in range(len(common_values.types_array)):
            db_obj.drop_table("t...
```

[↑ Back to docs](test_update_py_docs.md)

### `types_example`

```
            try:
                tb_obj.insert([{"c1": common_values.types_example_array[i],
                                "c2": common_values.types...
```

[↑ Back to docs](test_update_py_docs.md)

### `types_example_1`

```
    @pytest.mark.parametrize("types", ["varchar"])
    @pytest.mark.parametrize("types_example_1", ["hello"])
    @pytest.mark.parametrize("types_exam...
```

[↑ Back to docs](test_update_py_docs.md)

### `types_example_2`

```
    @pytest.mark.parametrize("types_example_1", ["hello"])
    @pytest.mark.parametrize("types_example_2", [[1, 2, 3]])
    def test_update_invalid_va...
```

[↑ Back to docs](test_update_py_docs.md)

### `types_example_array`

```
            try:
                tb_obj.insert([{"c1": common_values.types_example_array[i],
                                "c2": common_values.types...
```

[↑ Back to docs](test_update_py_docs.md)


## U

### `update`

```
    #     self.test_infinity_obj._test_version()
    def test_update(self, suffix):
        """
```

[↑ Back to docs](test_update_py_docs.md)

### `update_res`

```
        table_obj.update("c1 = 1", {"c2": 20})
        update_res, extra_result = table_obj.output(["*"]).to_df()
        print(update_res)
```

[↑ Back to docs](test_update_py_docs.md)

### `uri`

```
    if http:
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
```

[↑ Back to docs](test_update_py_docs.md)

### `usefixtures`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_update_py_docs.md)

### `utils`

```
from infinity.common import ConflictType, InfinityException, SparseVector
from common.utils import trace_expected_exceptions

```

[↑ Back to docs](test_update_py_docs.md)


## V

### `value`

```
from numpy import dtype
from common import common_values
import infinity
```

[↑ Back to docs](test_update_py_docs.md)

### `values`

```
from numpy import dtype
from common import common_values
import infinity
```

[↑ Back to docs](test_update_py_docs.md)

### `varchar`

```

    @pytest.mark.parametrize("types", ["varchar"])
    @pytest.mark.parametrize("types_example_1", ["hello"])
```

[↑ Back to docs](test_update_py_docs.md)

### `vector`

```
    @pytest.mark.usefixtures("skip_if_http")
    def test_update_sparse_vector(self, suffix):
        # connect
```

[↑ Back to docs](test_update_py_docs.md)


## W

### `where`

```
        3. delete
            - update table_4 set c2 = 90, c3 = 900 where c1 = 1
            - after:
```

[↑ Back to docs](test_update_py_docs.md)

### `width`

```
        res, extra_result = tb_obj.output(["count(*)"]).to_pl()
        assert res.height == 1 and res.width == 1 and res.item(0, 0) == 0

```

[↑ Back to docs](test_update_py_docs.md)

### `with`

```

        with pytest.raises(InfinityException) as e:
            table_obj.update(None, {"c2": 90, "c3": 900})
```

[↑ Back to docs](test_update_py_docs.md)


## Y

### `yield`

```
    request.cls.uri = uri
    yield
    request.cls.infinity_obj.disconnect()
```

[↑ Back to docs](test_update_py_docs.md)


## _

### `_row_id`

```
        pytest.param("c1"),
        pytest.param("_row_id"),
        pytest.param("*"),
```

[↑ Back to docs](test_update_py_docs.md)

### `_test_version`

```
    # def test_version(self):
    #     self.test_infinity_obj._test_version()
    def test_update(self, suffix):
```

[↑ Back to docs](test_update_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
