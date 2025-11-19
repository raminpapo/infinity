# Keywords Index: test_delete.py

**Source:** `python/test_pysdk/test_delete.py`
**Total Keywords:** 163

---


## A

### `abspath`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_delete_py_docs.md)

### `after`

```
            - delete from table_3 where c1 = 1
            - after:
                - (2, 20, 200)
```

[↑ Back to docs](test_delete_py_docs.md)

### `all`

```
            - 'table_3'
        expect: all operations successfully
        """
```

[↑ Back to docs](test_delete_py_docs.md)

### `and`

```
import time
import pandas as pd
import pytest
```

[↑ Back to docs](test_delete_py_docs.md)

### `apis`

```
        """
        target: test table delete apis
        method:
```

[↑ Back to docs](test_delete_py_docs.md)

### `args`

```
        assert e.type == InfinityException
        assert e.value.args[0] == ErrorCode.TABLE_NOT_EXIST

```

[↑ Back to docs](test_delete_py_docs.md)

### `array`

```
    @trace_expected_exceptions
    @pytest.mark.parametrize('column_types', common_values.types_array)
    @pytest.mark.parametrize('column_types_exam...
```

[↑ Back to docs](test_delete_py_docs.md)

### `assert`

```
             "c3": {"type": "int"}}, ConflictType.Error)
        assert table_obj is not None

```

[↑ Back to docs](test_delete_py_docs.md)

### `assert_frame_equal`

```
        res, extra_result = table_obj.output(["*"]).to_df()
        pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (2, 3, 4), 'c2': (20, 30, 4...
```

[↑ Back to docs](test_delete_py_docs.md)

### `astype`

```
        pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (2, 3, 4), 'c2': (20, 30, 40), 'c3': (200, 300, 400)})
                                ...
```

[↑ Back to docs](test_delete_py_docs.md)


## B

### `bool`

```
                                              "varchar",
                                              "bool",
                                       ...
```

[↑ Back to docs](test_delete_py_docs.md)


## C

### `ConflictType`

```
from infinity.errors import ErrorCode
from infinity.common import ConflictType, InfinityException
from common.utils import trace_expected_exceptions
```

[↑ Back to docs](test_delete_py_docs.md)

### `check`

```
        # delete
        # TODO: Detailed error information check
        with pytest.raises(Exception):
```

[↑ Back to docs](test_delete_py_docs.md)

### `class`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_delete_py_docs.md)

### `cls`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
    else:
```

[↑ Back to docs](test_delete_py_docs.md)

### `column_types`

```
    @trace_expected_exceptions
    @pytest.mark.parametrize('column_types', common_values.types_array)
    @pytest.mark.parametrize('column_types_exam...
```

[↑ Back to docs](test_delete_py_docs.md)

### `column_types_example`

```
    @pytest.mark.parametrize('column_types', common_values.types_array)
    @pytest.mark.parametrize('column_types_example', common_values.types_examp...
```

[↑ Back to docs](test_delete_py_docs.md)

### `common`

```
from numpy import dtype
from common import common_values
import infinity
```

[↑ Back to docs](test_delete_py_docs.md)

### `common_values`

```
from numpy import dtype
from common import common_values
import infinity
```

[↑ Back to docs](test_delete_py_docs.md)

### `config`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_delete_py_docs.md)

### `conflict_type`

```
        # infinity
        db_obj.drop_table(table_name="test_delete" + suffix, conflict_type=ConflictType.Ignore)
        table_obj = db_obj.create_t...
```

[↑ Back to docs](test_delete_py_docs.md)

### `connect`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity.connect(uri)
    request.cls.uri = uri
```

[↑ Back to docs](test_delete_py_docs.md)

### `constraints`

```
            "test_delete" + suffix,
            {"c1": {"type": "int", "constraints": ["primary key", "not null"]},
             "c2": {"type": "int"}...
```

[↑ Back to docs](test_delete_py_docs.md)

### `create`

```
        method:
        1. create tables
            - 'table_3'
```

[↑ Back to docs](test_delete_py_docs.md)

### `create_table`

```
        db_obj.drop_table(table_name="test_delete" + suffix, conflict_type=ConflictType.Ignore)
        table_obj = db_obj.create_table(
            "...
```

[↑ Back to docs](test_delete_py_docs.md)

### `current_dir`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_delete_py_docs.md)


## D

### `DataFrame`

```
        res, extra_result = table_obj.output(["*"]).to_df()
        pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (2, 3, 4), 'c2': (20, 30, 4...
```

[↑ Back to docs](test_delete_py_docs.md)

### `Detailed`

```
        # delete
        # TODO: Detailed error information check
        with pytest.raises(Exception):
```

[↑ Back to docs](test_delete_py_docs.md)

### `db_obj`

```
        """
        db_obj = self.infinity_obj.get_database("default_db")

```

[↑ Back to docs](test_delete_py_docs.md)

### `def`

```
@pytest.fixture(scope="class")
def http(request):
    return request.config.getoption("--http")
```

[↑ Back to docs](test_delete_py_docs.md)

### `default_db`

```
        """
        db_obj = self.infinity_obj.get_database("default_db")

```

[↑ Back to docs](test_delete_py_docs.md)

### `delete`

```

    def test_delete(self, suffix):
        """
```

[↑ Back to docs](test_delete_py_docs.md)

### `delete_res`

```

        delete_res, extra_result = table_obj.output(["*"]).to_df()
        print(delete_res)
```

[↑ Back to docs](test_delete_py_docs.md)

### `deleted_rows`

```
        assert res.error_code == ErrorCode.OK
        assert res.deleted_rows == 1

```

[↑ Back to docs](test_delete_py_docs.md)

### `dirname`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_delete_py_docs.md)

### `disconnect`

```
    yield
    request.cls.infinity_obj.disconnect()

```

[↑ Back to docs](test_delete_py_docs.md)

### `double`

```
    @pytest.mark.parametrize('column_types', ["int", "int8", "int16", "int32", "int64", "integer",
                                              "floa...
```

[↑ Back to docs](test_delete_py_docs.md)

### `drop`

```
            - after: empty
        4. drop tables
            - 'table_3'
```

[↑ Back to docs](test_delete_py_docs.md)

### `drop_table`

```
        # infinity
        db_obj.drop_table(table_name="test_delete" + suffix, conflict_type=ConflictType.Ignore)
        table_obj = db_obj.create_t...
```

[↑ Back to docs](test_delete_py_docs.md)

### `dtype`

```
import pytest
from numpy import dtype
from common import common_values
```

[↑ Back to docs](test_delete_py_docs.md)


## E

### `Error`

```
import infinity
from infinity.errors import ErrorCode
from infinity.common import ConflictType, InfinityException
```

[↑ Back to docs](test_delete_py_docs.md)

### `ErrorCode`

```
import infinity
from infinity.errors import ErrorCode
from infinity.common import ConflictType, InfinityException
```

[↑ Back to docs](test_delete_py_docs.md)

### `Exception`

```
from infinity.errors import ErrorCode
from infinity.common import ConflictType, InfinityException
from common.utils import trace_expected_exceptions
```

[↑ Back to docs](test_delete_py_docs.md)

### `else`

```
        request.cls.infinity_obj = infinity_http()
    else:
        uri = common_values.TEST_LOCAL_HOST
```

[↑ Back to docs](test_delete_py_docs.md)

### `empty`

```
            - delete from table_3
            - after: empty
        4. drop tables
```

[↑ Back to docs](test_delete_py_docs.md)

### `error`

```
import infinity
from infinity.errors import ErrorCode
from infinity.common import ConflictType, InfinityException
```

[↑ Back to docs](test_delete_py_docs.md)

### `error_code`

```
             {"c1": 4, "c2": 40, "c3": 400}])
        assert res.error_code == ErrorCode.OK

```

[↑ Back to docs](test_delete_py_docs.md)

### `errors`

```
import infinity
from infinity.errors import ErrorCode
from infinity.common import ConflictType, InfinityException
```

[↑ Back to docs](test_delete_py_docs.md)

### `except`

```
from infinity.common import ConflictType, InfinityException
from common.utils import trace_expected_exceptions

```

[↑ Back to docs](test_delete_py_docs.md)

### `expect`

```
from infinity.common import ConflictType, InfinityException
from common.utils import trace_expected_exceptions

```

[↑ Back to docs](test_delete_py_docs.md)

### `extra_result`

```

        res, extra_result = table_obj.output(["*"]).to_df()
        pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (2, 3, 4), 'c2': (20, 30, ...
```

[↑ Back to docs](test_delete_py_docs.md)


## F

### `filter_list`

```

    @pytest.mark.parametrize("filter_list", [
        "c1 > 10",
```

[↑ Back to docs](test_delete_py_docs.md)

### `fixture`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_delete_py_docs.md)

### `float`

```
    @pytest.mark.parametrize('column_types', ["int", "int8", "int16", "int32", "int64", "integer",
                                              "floa...
```

[↑ Back to docs](test_delete_py_docs.md)

### `float32`

```
    @pytest.mark.parametrize('column_types', ["int", "int8", "int16", "int32", "int64", "integer",
                                              "floa...
```

[↑ Back to docs](test_delete_py_docs.md)

### `float64`

```
    @pytest.mark.parametrize('column_types', ["int", "int8", "int16", "int32", "int64", "integer",
                                              "floa...
```

[↑ Back to docs](test_delete_py_docs.md)

### `for`

```
        db_obj = self.infinity_obj.get_database("default_db")
        for i in range(len(common_values.types_array)):
            db_obj.drop_table("t...
```

[↑ Back to docs](test_delete_py_docs.md)

### `format`

```
            res, extra_result = table_obj.output(["*"]).to_df()
            print("{}：{}".format(common_values.types_array[i], res))

```

[↑ Back to docs](test_delete_py_docs.md)

### `from`

```
import pytest
from numpy import dtype
from common import common_values
```

[↑ Back to docs](test_delete_py_docs.md)


## G

### `get_database`

```
        """
        db_obj = self.infinity_obj.get_database("default_db")

```

[↑ Back to docs](test_delete_py_docs.md)

### `get_table`

```
        with pytest.raises(InfinityException) as e:
            db_obj.get_table("test_delete_non_existent_table" + suffix).delete()
        assert e....
```

[↑ Back to docs](test_delete_py_docs.md)

### `getoption`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_delete_py_docs.md)


## H

### `http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http

```

[↑ Back to docs](test_delete_py_docs.md)


## I

### `Ignore`

```
        # infinity
        db_obj.drop_table(table_name="test_delete" + suffix, conflict_type=ConflictType.Ignore)
        table_obj = db_obj.create_t...
```

[↑ Back to docs](test_delete_py_docs.md)

### `InfinityException`

```
from infinity.errors import ErrorCode
from infinity.common import ConflictType, InfinityException
from common.utils import trace_expected_exceptions
```

[↑ Back to docs](test_delete_py_docs.md)

### `import`

```
import importlib
import sys
```

[↑ Back to docs](test_delete_py_docs.md)

### `importlib`

```
import importlib
import sys
```

[↑ Back to docs](test_delete_py_docs.md)

### `infinity`

```
from common import common_values
import infinity
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_delete_py_docs.md)

### `infinity_http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http

```

[↑ Back to docs](test_delete_py_docs.md)

### `infinity_obj`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
    else:
```

[↑ Back to docs](test_delete_py_docs.md)

### `information`

```
        # delete
        # TODO: Detailed error information check
        with pytest.raises(Exception):
```

[↑ Back to docs](test_delete_py_docs.md)

### `insert`

```
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http
```

[↑ Back to docs](test_delete_py_docs.md)

### `insert_res`

```
        table_obj.insert(values)
        insert_res, extra_result = table_obj.output(["*"]).to_df()
        print(insert_res)
```

[↑ Back to docs](test_delete_py_docs.md)

### `int`

```
            - 'table_3'
                - c1 int primary key
                - c2 int
```

[↑ Back to docs](test_delete_py_docs.md)

### `int16`

```
    @trace_expected_exceptions
    @pytest.mark.parametrize('column_types', ["int", "int8", "int16", "int32", "int64", "integer",
                    ...
```

[↑ Back to docs](test_delete_py_docs.md)

### `int32`

```
        pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (2, 3, 4), 'c2': (20, 30, 40), 'c3': (200, 300, 400)})
                                ...
```

[↑ Back to docs](test_delete_py_docs.md)

### `int64`

```
    @trace_expected_exceptions
    @pytest.mark.parametrize('column_types', ["int", "int8", "int16", "int32", "int64", "integer",
                    ...
```

[↑ Back to docs](test_delete_py_docs.md)

### `int8`

```
    @trace_expected_exceptions
    @pytest.mark.parametrize('column_types', ["int", "int8", "int16", "int32", "int64", "integer",
                    ...
```

[↑ Back to docs](test_delete_py_docs.md)

### `integer`

```
    @trace_expected_exceptions
    @pytest.mark.parametrize('column_types', ["int", "int8", "int16", "int32", "int64", "integer",
                    ...
```

[↑ Back to docs](test_delete_py_docs.md)


## K

### `key`

```
            - 'table_3'
                - c1 int primary key
                - c2 int
```

[↑ Back to docs](test_delete_py_docs.md)


## L

### `len`

```
        db_obj = self.infinity_obj.get_database("default_db")
        for i in range(len(common_values.types_array)):
            db_obj.drop_table("t...
```

[↑ Back to docs](test_delete_py_docs.md)


## M

### `mark`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_delete_py_docs.md)

### `method`

```
        target: test table delete apis
        method:
        1. create tables
```

[↑ Back to docs](test_delete_py_docs.md)


## N

### `None`

```
             "c3": {"type": "int"}}, ConflictType.Error)
        assert table_obj is not None

```

[↑ Back to docs](test_delete_py_docs.md)

### `node`

```
    def skip_setup_marker(self, request):
        request.node.skip_setup = True

```

[↑ Back to docs](test_delete_py_docs.md)

### `not`

```
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
```

[↑ Back to docs](test_delete_py_docs.md)

### `null`

```
            "test_delete" + suffix,
            {"c1": {"type": "int", "constraints": ["primary key", "not null"]},
             "c2": {"type": "int"}...
```

[↑ Back to docs](test_delete_py_docs.md)

### `numpy`

```
import os
import numpy as np
import time
```

[↑ Back to docs](test_delete_py_docs.md)


## O

### `operations`

```
            - 'table_3'
        expect: all operations successfully
        """
```

[↑ Back to docs](test_delete_py_docs.md)

### `output`

```

        res, extra_result = table_obj.output(["*"]).to_df()
        pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (2, 3, 4), 'c2': (20, 30, ...
```

[↑ Back to docs](test_delete_py_docs.md)


## P

### `pandas`

```
import time
import pandas as pd
import pytest
```

[↑ Back to docs](test_delete_py_docs.md)

### `param`

```
    @trace_expected_exceptions
    @pytest.mark.parametrize('column_types', common_values.types_array)
    @pytest.mark.parametrize('column_types_exam...
```

[↑ Back to docs](test_delete_py_docs.md)

### `parametrize`

```
    @trace_expected_exceptions
    @pytest.mark.parametrize('column_types', common_values.types_array)
    @pytest.mark.parametrize('column_types_exam...
```

[↑ Back to docs](test_delete_py_docs.md)

### `parent_dir`

```
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
```

[↑ Back to docs](test_delete_py_docs.md)

### `path`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_delete_py_docs.md)

### `pow`

```
                                              "vector, 3, float"])
    @pytest.mark.parametrize('column_types_example', [1, 127, 32767, 2147483647, po...
```

[↑ Back to docs](test_delete_py_docs.md)

### `primary`

```
            - 'table_3'
                - c1 int primary key
                - c2 int
```

[↑ Back to docs](test_delete_py_docs.md)

### `print`

```
            table_obj.insert([{"c1": column_types_example}])
            print("insert c1 = " + str(column_types_example))
        except Exception as...
```

[↑ Back to docs](test_delete_py_docs.md)

### `pytest`

```
import pandas as pd
import pytest
from numpy import dtype
```

[↑ Back to docs](test_delete_py_docs.md)


## R

### `raises`

```

        with pytest.raises(InfinityException) as e:
            db_obj.get_table("test_delete_non_existent_table" + suffix).delete()
```

[↑ Back to docs](test_delete_py_docs.md)

### `range`

```
        db_obj = self.infinity_obj.get_database("default_db")
        for i in range(len(common_values.types_array)):
            db_obj.drop_table("t...
```

[↑ Back to docs](test_delete_py_docs.md)

### `request`

```
@pytest.fixture(scope="class")
def http(request):
    return request.config.getoption("--http")
```

[↑ Back to docs](test_delete_py_docs.md)

### `res`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_delete_py_docs.md)

### `return`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_delete_py_docs.md)


## S

### `scope`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_delete_py_docs.md)

### `self`

```
    @pytest.fixture
    def skip_setup_marker(self, request):
        request.node.skip_setup = True
```

[↑ Back to docs](test_delete_py_docs.md)

### `setup_class`

```
@pytest.fixture(scope="class")
def setup_class(request, http):
    if http:
```

[↑ Back to docs](test_delete_py_docs.md)

### `skip_setup`

```
    @pytest.fixture
    def skip_setup_marker(self, request):
        request.node.skip_setup = True
```

[↑ Back to docs](test_delete_py_docs.md)

### `skip_setup_marker`

```
    @pytest.fixture
    def skip_setup_marker(self, request):
        request.node.skip_setup = True
```

[↑ Back to docs](test_delete_py_docs.md)

### `sleep`

```

        time.sleep(10)

```

[↑ Back to docs](test_delete_py_docs.md)

### `slow`

```

    @pytest.mark.slow
    def test_delete_inserted_long_before_data(self, suffix):
```

[↑ Back to docs](test_delete_py_docs.md)

### `str`

```
            "test_delete" + suffix,
            {"c1": {"type": "int", "constraints": ["primary key", "not null"]},
             "c2": {"type": "int"}...
```

[↑ Back to docs](test_delete_py_docs.md)

### `successfully`

```
            - 'table_3'
        expect: all operations successfully
        """
```

[↑ Back to docs](test_delete_py_docs.md)

### `suffix`

```
@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
class TestInfinity:
```

[↑ Back to docs](test_delete_py_docs.md)

### `sys`

```
import importlib
import sys
import os
```

[↑ Back to docs](test_delete_py_docs.md)


## T

### `TABLE_NOT_EXIST`

```
        assert e.type == InfinityException
        assert e.value.args[0] == ErrorCode.TABLE_NOT_EXIST

```

[↑ Back to docs](test_delete_py_docs.md)

### `TEST_LOCAL_HOST`

```
    if http:
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
```

[↑ Back to docs](test_delete_py_docs.md)

### `TODO`

```
        # delete
        # TODO: Detailed error information check
        with pytest.raises(Exception):
```

[↑ Back to docs](test_delete_py_docs.md)

### `TestInfinity`

```
@pytest.mark.usefixtures("suffix")
class TestInfinity:
    @pytest.fixture
```

[↑ Back to docs](test_delete_py_docs.md)

### `True`

```
    def skip_setup_marker(self, request):
        request.node.skip_setup = True

```

[↑ Back to docs](test_delete_py_docs.md)

### `table`

```
        """
        target: test table delete apis
        method:
```

[↑ Back to docs](test_delete_py_docs.md)

### `table_3`

```
        1. create tables
            - 'table_3'
                - c1 int primary key
```

[↑ Back to docs](test_delete_py_docs.md)

### `table_name`

```
        # infinity
        db_obj.drop_table(table_name="test_delete" + suffix, conflict_type=ConflictType.Ignore)
        table_obj = db_obj.create_t...
```

[↑ Back to docs](test_delete_py_docs.md)

### `table_obj`

```
        db_obj.drop_table(table_name="test_delete" + suffix, conflict_type=ConflictType.Ignore)
        table_obj = db_obj.create_table(
            "...
```

[↑ Back to docs](test_delete_py_docs.md)

### `tables`

```
        method:
        1. create tables
            - 'table_3'
```

[↑ Back to docs](test_delete_py_docs.md)

### `target`

```
        """
        target: test table delete apis
        method:
```

[↑ Back to docs](test_delete_py_docs.md)

### `test`

```
import pandas as pd
import pytest
from numpy import dtype
```

[↑ Back to docs](test_delete_py_docs.md)

### `test_delete`

```

    def test_delete(self, suffix):
        """
```

[↑ Back to docs](test_delete_py_docs.md)

### `test_delete_dropped_table`

```

    def test_delete_dropped_table(self, suffix):
        # connect
```

[↑ Back to docs](test_delete_py_docs.md)

### `test_delete_empty_table`

```

    def test_delete_empty_table(self, suffix):
        # connect
```

[↑ Back to docs](test_delete_py_docs.md)

### `test_delete_insert_data`

```

    def test_delete_insert_data(self, suffix):
        # connect
```

[↑ Back to docs](test_delete_py_docs.md)

### `test_delete_inserted_long_before_data`

```
    @pytest.mark.slow
    def test_delete_inserted_long_before_data(self, suffix):
        # connect
```

[↑ Back to docs](test_delete_py_docs.md)

### `test_delete_non_existent_table`

```

    def test_delete_non_existent_table(self, suffix):
        # connect
```

[↑ Back to docs](test_delete_py_docs.md)

### `test_delete_one_block_without_expression`

```

    def test_delete_one_block_without_expression(self, suffix):
        # connect
```

[↑ Back to docs](test_delete_py_docs.md)

### `test_delete_one_segment_without_expression`

```

    def test_delete_one_segment_without_expression(self, suffix):
        # connect
```

[↑ Back to docs](test_delete_py_docs.md)

### `test_delete_table_all_row_met_the_condition`

```
    @pytest.mark.parametrize('column_types_example', common_values.types_example_array)
    def test_delete_table_all_row_met_the_condition(self, colu...
```

[↑ Back to docs](test_delete_py_docs.md)

### `test_delete_table_no_rows_met_condition`

```

    def test_delete_table_no_rows_met_condition(self, suffix):
        # connect
```

[↑ Back to docs](test_delete_py_docs.md)

### `test_delete_table_with_one_block`

```

    def test_delete_table_with_one_block(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_delete_py_docs.md)

### `test_delete_table_with_one_segment`

```

    def test_delete_table_with_one_segment(self, suffix):
        # connect
```

[↑ Back to docs](test_delete_py_docs.md)

### `test_filter_expression`

```
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table("test_filter_expression" + suffix, ConflictType.Ignore)
      ...
```

[↑ Back to docs](test_delete_py_docs.md)

### `test_filter_with_invalid_expression`

```
    ])
    def test_filter_with_invalid_expression(self, filter_list, suffix):
        # connect
```

[↑ Back to docs](test_delete_py_docs.md)

### `test_filter_with_valid_expression`

```
    ])
    def test_filter_with_valid_expression(self, filter_list, suffix):
        # connect
```

[↑ Back to docs](test_delete_py_docs.md)

### `test_select_before_after_delete`

```

    def test_select_before_after_delete(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_delete_py_docs.md)

### `test_various_expression_in_where_clause`

```
                                                      np.array([1.1, 2.2, 3.3]), [1, 2, 3]])
    def test_various_expression_in_where_clause(self, col...
```

[↑ Back to docs](test_delete_py_docs.md)

### `testing`

```
        res, extra_result = table_obj.output(["*"]).to_df()
        pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (2, 3, 4), 'c2': (20, 30, 4...
```

[↑ Back to docs](test_delete_py_docs.md)

### `time`

```
import numpy as np
import time
import pandas as pd
```

[↑ Back to docs](test_delete_py_docs.md)

### `to_df`

```

        res, extra_result = table_obj.output(["*"]).to_df()
        pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (2, 3, 4), 'c2': (20, 30, ...
```

[↑ Back to docs](test_delete_py_docs.md)

### `trace_expected_exceptions`

```
from infinity.common import ConflictType, InfinityException
from common.utils import trace_expected_exceptions

```

[↑ Back to docs](test_delete_py_docs.md)

### `try`

```
        table_obj = db_obj.get_table("test_delete_table_all_row_met_the_condition" + suffix)
        try:
            table_obj.insert([{"c1": column_...
```

[↑ Back to docs](test_delete_py_docs.md)

### `type`

```
import pytest
from numpy import dtype
from common import common_values
```

[↑ Back to docs](test_delete_py_docs.md)

### `types_array`

```
    @trace_expected_exceptions
    @pytest.mark.parametrize('column_types', common_values.types_array)
    @pytest.mark.parametrize('column_types_exam...
```

[↑ Back to docs](test_delete_py_docs.md)

### `types_example_array`

```
    @pytest.mark.parametrize('column_types', common_values.types_array)
    @pytest.mark.parametrize('column_types_example', common_values.types_examp...
```

[↑ Back to docs](test_delete_py_docs.md)


## U

### `uri`

```
    if http:
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
```

[↑ Back to docs](test_delete_py_docs.md)

### `usefixtures`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_delete_py_docs.md)

### `utils`

```
from infinity.common import ConflictType, InfinityException
from common.utils import trace_expected_exceptions

```

[↑ Back to docs](test_delete_py_docs.md)


## V

### `value`

```
from numpy import dtype
from common import common_values
import infinity
```

[↑ Back to docs](test_delete_py_docs.md)

### `values`

```
from numpy import dtype
from common import common_values
import infinity
```

[↑ Back to docs](test_delete_py_docs.md)

### `varchar`

```
                                              "float", "float32", "double", "float64",
                                              "varchar",
      ...
```

[↑ Back to docs](test_delete_py_docs.md)

### `vector`

```
                                              "bool",
                                              "vector, 3, float"])
    @pytest.mark.parametrize(...
```

[↑ Back to docs](test_delete_py_docs.md)


## W

### `where`

```
        3. delete
            - delete from table_3 where c1 = 1
            - after:
```

[↑ Back to docs](test_delete_py_docs.md)

### `with`

```

        with pytest.raises(InfinityException) as e:
            db_obj.get_table("test_delete_non_existent_table" + suffix).delete()
```

[↑ Back to docs](test_delete_py_docs.md)


## Y

### `yield`

```
    request.cls.uri = uri
    yield
    request.cls.infinity_obj.disconnect()
```

[↑ Back to docs](test_delete_py_docs.md)


## _

### `_row_id`

```
        pytest.param("c1"),
        pytest.param("_row_id"),
        pytest.param("*"),
```

[↑ Back to docs](test_delete_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
