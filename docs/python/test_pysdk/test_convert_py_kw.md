# Keywords Index: test_convert.py

**Source:** `python/test_pysdk/test_convert.py`
**Total Keywords:** 105

---


## A

### `abspath`

```
from infinity.common import ConflictType, InfinityException
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(curr...
```

[↑ Back to docs](test_convert_py_docs.md)

### `add`

```
                          {"c1": 10000, "c2": 2.0}])
        # TODO add more filter function
        insert_res_df, extra_result = InfinityThriftQuery...
```

[↑ Back to docs](test_convert_py_docs.md)

### `and`

```

    @pytest.mark.parametrize("condition_list", ["c1 > 0.1 and c2 < 3.0",
                                                "c1 > 0.1 and c2 < 1.0",
```

[↑ Back to docs](test_convert_py_docs.md)

### `args`

```

        assert e.value.args[0] == ErrorCode.EMPTY_SELECT_FIELDS

```

[↑ Back to docs](test_convert_py_docs.md)

### `assert`

```
            self.infinity_obj = infinity.connect(self.uri)
        assert self.infinity_obj

```

[↑ Back to docs](test_convert_py_docs.md)

### `autouse`

```
class TestInfinity:
    @pytest.fixture(autouse=True)
    def setup(self, http):
```

[↑ Back to docs](test_convert_py_docs.md)


## C

### `ConflictType`

```
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
from infinity.common import ConflictType, InfinityException
current_dir = ...
```

[↑ Back to docs](test_convert_py_docs.md)

### `class`

```
@pytest.mark.usefixtures("suffix")
class TestInfinity:
    @pytest.fixture(autouse=True)
```

[↑ Back to docs](test_convert_py_docs.md)

### `common`

```
from infinity.errors import ErrorCode
from common import common_values
import infinity
```

[↑ Back to docs](test_convert_py_docs.md)

### `common_values`

```
from infinity.errors import ErrorCode
from common import common_values
import infinity
```

[↑ Back to docs](test_convert_py_docs.md)

### `condition_list`

```

    @pytest.mark.parametrize("condition_list", ["c1 > 0.1 and c2 < 3.0",
                                                "c1 > 0.1 and c2 < 1.0",
```

[↑ Back to docs](test_convert_py_docs.md)

### `connect`

```
            self.uri = common_values.TEST_LOCAL_HOST
            self.infinity_obj = infinity.connect(self.uri)
        assert self.infinity_obj
```

[↑ Back to docs](test_convert_py_docs.md)

### `create_table`

```
        db_obj.drop_table("test_to_pl"+suffix, ConflictType.Ignore)
        db_obj.create_table("test_to_pl"+suffix, {
            "c1": {"type": "int...
```

[↑ Back to docs](test_convert_py_docs.md)

### `current_dir`

```
from infinity.common import ConflictType, InfinityException
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(curr...
```

[↑ Back to docs](test_convert_py_docs.md)


## D

### `db_obj`

```
    def test_to_pl(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table("test_to_pl"+suffix, Conflic...
```

[↑ Back to docs](test_convert_py_docs.md)

### `def`

```
    @pytest.fixture(autouse=True)
    def setup(self, http):
        if http:
```

[↑ Back to docs](test_convert_py_docs.md)

### `default_db`

```
    def test_to_pl(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table("test_to_pl"+suffix, Conflic...
```

[↑ Back to docs](test_convert_py_docs.md)

### `dirname`

```
from infinity.common import ConflictType, InfinityException
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(curr...
```

[↑ Back to docs](test_convert_py_docs.md)

### `disconnect`

```
    def teardown(self):
        res = self.infinity_obj.disconnect()
        assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_convert_py_docs.md)

### `drop_table`

```
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table("test_to_pl"+suffix, ConflictType.Ignore)
        db_obj.creat...
```

[↑ Back to docs](test_convert_py_docs.md)


## E

### `EMPTY_SELECT_FIELDS`

```

        assert e.value.args[0] == ErrorCode.EMPTY_SELECT_FIELDS

```

[↑ Back to docs](test_convert_py_docs.md)

### `Error`

```
import pytest
from infinity.errors import ErrorCode
from common import common_values
```

[↑ Back to docs](test_convert_py_docs.md)

### `ErrorCode`

```
import pytest
from infinity.errors import ErrorCode
from common import common_values
```

[↑ Back to docs](test_convert_py_docs.md)

### `Exception`

```
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
from infinity.common import ConflictType, InfinityException
current_dir = ...
```

[↑ Back to docs](test_convert_py_docs.md)

### `else`

```
            self.infinity_obj = infinity_http()
        else:
            self.uri = common_values.TEST_LOCAL_HOST
```

[↑ Back to docs](test_convert_py_docs.md)

### `error_code`

```
        res = self.infinity_obj.disconnect()
        assert res.error_code == ErrorCode.OK

```

[↑ Back to docs](test_convert_py_docs.md)

### `errors`

```
import pytest
from infinity.errors import ErrorCode
from common import common_values
```

[↑ Back to docs](test_convert_py_docs.md)

### `extra_result`

```
        print()
        res, extra_result = table_obj.output(["c1", "c2"]).to_pl()
        print(res)
```

[↑ Back to docs](test_convert_py_docs.md)


## F

### `filter`

```
    @pytest.mark.usefixtures("skip_if_http")
    @pytest.mark.parametrize("filter_list", [
        "c1 > 10",
```

[↑ Back to docs](test_convert_py_docs.md)

### `filter_list`

```
    @pytest.mark.usefixtures("skip_if_http")
    @pytest.mark.parametrize("filter_list", [
        "c1 > 10",
```

[↑ Back to docs](test_convert_py_docs.md)

### `fixture`

```

@pytest.mark.usefixtures("http")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_convert_py_docs.md)

### `float`

```
        db_obj.create_table("test_to_pl"+suffix, {
            "c1": {"type": "int"}, "c2": {"type": "float"}}, ConflictType.Error)

```

[↑ Back to docs](test_convert_py_docs.md)

### `from`

```
import pytest
from infinity.errors import ErrorCode
from common import common_values
```

[↑ Back to docs](test_convert_py_docs.md)

### `function`

```
    @pytest.mark.usefixtures("skip_if_local_infinity")
    def test_convert_test_output_with_valid_filter_function(self, filter_list, suffix):
       ...
```

[↑ Back to docs](test_convert_py_docs.md)


## G

### `get_database`

```
    def test_to_pl(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table("test_to_pl"+suffix, Conflic...
```

[↑ Back to docs](test_convert_py_docs.md)

### `get_table`

```

        table_obj = db_obj.get_table("test_to_pl"+suffix)
        table_obj.insert([{"c1": 1, "c2": 2}])
```

[↑ Back to docs](test_convert_py_docs.md)


## H

### `http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http

```

[↑ Back to docs](test_convert_py_docs.md)


## I

### `Ignore`

```
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table("test_to_pl"+suffix, ConflictType.Ignore)
        db_obj.creat...
```

[↑ Back to docs](test_convert_py_docs.md)

### `InfinityException`

```
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
from infinity.common import ConflictType, InfinityException
current_dir = ...
```

[↑ Back to docs](test_convert_py_docs.md)

### `InfinityThriftQueryBuilder`

```
import infinity
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
from infinity.common import ConflictType, InfinityExceptio...
```

[↑ Back to docs](test_convert_py_docs.md)

### `import`

```
import importlib
import sys
```

[↑ Back to docs](test_convert_py_docs.md)

### `importlib`

```
import importlib
import sys
```

[↑ Back to docs](test_convert_py_docs.md)

### `incompatible`

```

    # skipped tests using InfinityThriftQueryBuilder which is incompatible with local infinity
    @pytest.mark.usefixtures("skip_if_http")
```

[↑ Back to docs](test_convert_py_docs.md)

### `infinity`

```
import pytest
from infinity.errors import ErrorCode
from common import common_values
```

[↑ Back to docs](test_convert_py_docs.md)

### `infinity_embedded`

```
    def test_without_output_select_list(self, suffix):
        #from infinity_embedded.common import ConflictType, InfinityException
        # connect
```

[↑ Back to docs](test_convert_py_docs.md)

### `infinity_http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http

```

[↑ Back to docs](test_convert_py_docs.md)

### `infinity_obj`

```
            self.uri = common_values.TEST_LOCAL_HOST
            self.infinity_obj = infinity_http()
        else:
```

[↑ Back to docs](test_convert_py_docs.md)

### `insert`

```
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http
```

[↑ Back to docs](test_convert_py_docs.md)

### `insert_res_arrow`

```
            insert_res_df = table_obj.output([]).to_df()
            insert_res_arrow, extra_result = table_obj.output([]).to_arrow()
            inse...
```

[↑ Back to docs](test_convert_py_docs.md)

### `insert_res_df`

```
        with pytest.raises(InfinityException) as e:
            insert_res_df = table_obj.output([]).to_df()
            insert_res_arrow, extra_resul...
```

[↑ Back to docs](test_convert_py_docs.md)

### `insert_res_pl`

```
            insert_res_arrow, extra_result = table_obj.output([]).to_arrow()
            insert_res_pl, extra_result = table_obj.output([]).to_pl()
  ...
```

[↑ Back to docs](test_convert_py_docs.md)

### `int`

```
        db_obj.create_table("test_to_pl"+suffix, {
            "c1": {"type": "int"}, "c2": {"type": "float"}}, ConflictType.Error)

```

[↑ Back to docs](test_convert_py_docs.md)


## L

### `local`

```

    # skipped tests using InfinityThriftQueryBuilder which is incompatible with local infinity
    @pytest.mark.usefixtures("skip_if_http")
```

[↑ Back to docs](test_convert_py_docs.md)


## M

### `mark`

```

@pytest.mark.usefixtures("http")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_convert_py_docs.md)

### `more`

```
                          {"c1": 10000, "c2": 2.0}])
        # TODO add more filter function
        insert_res_df, extra_result = InfinityThriftQuery...
```

[↑ Back to docs](test_convert_py_docs.md)


## N

### `not`

```
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
```

[↑ Back to docs](test_convert_py_docs.md)


## O

### `output`

```
        print()
        res, extra_result = table_obj.output(["c1", "c2"]).to_pl()
        print(res)
```

[↑ Back to docs](test_convert_py_docs.md)


## P

### `param`

```

    @pytest.mark.parametrize("condition_list", ["c1 > 0.1 and c2 < 3.0",
                                                "c1 > 0.1 and c2 < 1.0",
```

[↑ Back to docs](test_convert_py_docs.md)

### `parametrize`

```

    @pytest.mark.parametrize("condition_list", ["c1 > 0.1 and c2 < 3.0",
                                                "c1 > 0.1 and c2 < 1.0",
```

[↑ Back to docs](test_convert_py_docs.md)

### `parent_dir`

```
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
```

[↑ Back to docs](test_convert_py_docs.md)

### `path`

```
from infinity.common import ConflictType, InfinityException
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(curr...
```

[↑ Back to docs](test_convert_py_docs.md)

### `print`

```
        table_obj.insert([{"c1": 1, "c2": 2}])
        print()
        res, extra_result = table_obj.output(["c1", "c2"]).to_pl()
```

[↑ Back to docs](test_convert_py_docs.md)

### `pytest`

```
import os
import pytest
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_convert_py_docs.md)


## Q

### `query_builder`

```
import infinity
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
from infinity.common import ConflictType, InfinityExceptio...
```

[↑ Back to docs](test_convert_py_docs.md)


## R

### `raises`

```

        with pytest.raises(InfinityException) as e:
            insert_res_df = table_obj.output([]).to_df()
```

[↑ Back to docs](test_convert_py_docs.md)

### `remote_thrift`

```
import infinity
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
from infinity.common import ConflictType, InfinityExceptio...
```

[↑ Back to docs](test_convert_py_docs.md)

### `res`

```

@pytest.mark.usefixtures("http")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_convert_py_docs.md)


## S

### `self`

```
    @pytest.fixture(autouse=True)
    def setup(self, http):
        if http:
```

[↑ Back to docs](test_convert_py_docs.md)

### `setup`

```
    @pytest.fixture(autouse=True)
    def setup(self, http):
        if http:
```

[↑ Back to docs](test_convert_py_docs.md)

### `skip_if_http`

```

    @pytest.mark.usefixtures("skip_if_http")
    def test_without_output_select_list(self, suffix):
```

[↑ Back to docs](test_convert_py_docs.md)

### `skip_if_local_infinity`

```
    ])
    @pytest.mark.usefixtures("skip_if_local_infinity")
    def test_convert_test_output_with_valid_filter_function(self, filter_list, suffix):
```

[↑ Back to docs](test_convert_py_docs.md)

### `skipped`

```

    # skipped tests using InfinityThriftQueryBuilder which is incompatible with local infinity
    @pytest.mark.usefixtures("skip_if_http")
```

[↑ Back to docs](test_convert_py_docs.md)

### `str`

```
        insert_res_df, extra_result = InfinityThriftQueryBuilder(table_obj).output(["*"]).filter(filter_list).to_pl()
        print(str(insert_res_df)...
```

[↑ Back to docs](test_convert_py_docs.md)

### `suffix`

```
@pytest.mark.usefixtures("http")
@pytest.mark.usefixtures("suffix")
class TestInfinity:
```

[↑ Back to docs](test_convert_py_docs.md)

### `sys`

```
import importlib
import sys
import os
```

[↑ Back to docs](test_convert_py_docs.md)


## T

### `TEST_LOCAL_HOST`

```
        if http:
            self.uri = common_values.TEST_LOCAL_HOST
            self.infinity_obj = infinity_http()
```

[↑ Back to docs](test_convert_py_docs.md)

### `TODO`

```
                          {"c1": 10000, "c2": 2.0}])
        # TODO add more filter function
        insert_res_df, extra_result = InfinityThriftQuery...
```

[↑ Back to docs](test_convert_py_docs.md)

### `TestInfinity`

```
@pytest.mark.usefixtures("suffix")
class TestInfinity:
    @pytest.fixture(autouse=True)
```

[↑ Back to docs](test_convert_py_docs.md)

### `True`

```
class TestInfinity:
    @pytest.fixture(autouse=True)
    def setup(self, http):
```

[↑ Back to docs](test_convert_py_docs.md)

### `table_obj`

```

        table_obj = db_obj.get_table("test_to_pl"+suffix)
        table_obj.insert([{"c1": 1, "c2": 2}])
```

[↑ Back to docs](test_convert_py_docs.md)

### `teardown`

```

    def teardown(self):
        res = self.infinity_obj.disconnect()
```

[↑ Back to docs](test_convert_py_docs.md)

### `test_convert_test_output_with_invalid_filter_function`

```
    ])
    def test_convert_test_output_with_invalid_filter_function(self, filter_list, suffix):
        # connect
```

[↑ Back to docs](test_convert_py_docs.md)

### `test_convert_test_output_with_valid_filter_function`

```
    @pytest.mark.usefixtures("skip_if_local_infinity")
    def test_convert_test_output_with_valid_filter_function(self, filter_list, suffix):
       ...
```

[↑ Back to docs](test_convert_py_docs.md)

### `test_convert_test_with_invalid_select_list_output`

```
                                                ])
    def test_convert_test_with_invalid_select_list_output(self, condition_list, suffix):
        # ...
```

[↑ Back to docs](test_convert_py_docs.md)

### `test_convert_test_with_valid_select_list_output`

```
                                                "*"])
    def test_convert_test_with_valid_select_list_output(self, condition_list, suffix):
        #...
```

[↑ Back to docs](test_convert_py_docs.md)

### `test_output_with_invalid_filter_function`

```
    ])
    def test_convert_test_output_with_invalid_filter_function(self, filter_list, suffix):
        # connect
```

[↑ Back to docs](test_convert_py_docs.md)

### `test_output_with_valid_filter_function`

```
    @pytest.mark.usefixtures("skip_if_local_infinity")
    def test_convert_test_output_with_valid_filter_function(self, filter_list, suffix):
       ...
```

[↑ Back to docs](test_convert_py_docs.md)

### `test_to_df`

```
        db_obj.drop_table("test_to_pa"+suffix, ConflictType.Error)
    def test_to_df(self, suffix):
        db_obj = self.infinity_obj.get_database("...
```

[↑ Back to docs](test_convert_py_docs.md)

### `test_to_pa`

```
        db_obj.drop_table("test_to_pl"+suffix, ConflictType.Error)
    def test_to_pa(self, suffix):
        db_obj = self.infinity_obj.get_database("...
```

[↑ Back to docs](test_convert_py_docs.md)

### `test_to_pl`

```

    def test_to_pl(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_convert_py_docs.md)

### `test_with_invalid_select_list_output`

```
                                                ])
    def test_convert_test_with_invalid_select_list_output(self, condition_list, suffix):
        # ...
```

[↑ Back to docs](test_convert_py_docs.md)

### `test_with_valid_select_list_output`

```
                                                "*"])
    def test_convert_test_with_valid_select_list_output(self, condition_list, suffix):
        #...
```

[↑ Back to docs](test_convert_py_docs.md)

### `test_without_output_select_list`

```
    @pytest.mark.usefixtures("skip_if_http")
    def test_without_output_select_list(self, suffix):
        #from infinity_embedded.common import Conf...
```

[↑ Back to docs](test_convert_py_docs.md)

### `tests`

```

    # skipped tests using InfinityThriftQueryBuilder which is incompatible with local infinity
    @pytest.mark.usefixtures("skip_if_http")
```

[↑ Back to docs](test_convert_py_docs.md)

### `to_arrow`

```
        print()
        res, extra_result = table_obj.output(["c1", "c2"]).to_arrow()
        print(res)
```

[↑ Back to docs](test_convert_py_docs.md)

### `to_df`

```
        db_obj.drop_table("test_to_pa"+suffix, ConflictType.Error)
    def test_to_df(self, suffix):
        db_obj = self.infinity_obj.get_database("...
```

[↑ Back to docs](test_convert_py_docs.md)

### `to_pl`

```

    def test_to_pl(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_convert_py_docs.md)

### `type`

```
        db_obj.create_table("test_to_pl"+suffix, {
            "c1": {"type": "int"}, "c2": {"type": "float"}}, ConflictType.Error)

```

[↑ Back to docs](test_convert_py_docs.md)


## U

### `uri`

```
        if http:
            self.uri = common_values.TEST_LOCAL_HOST
            self.infinity_obj = infinity_http()
```

[↑ Back to docs](test_convert_py_docs.md)

### `usefixtures`

```

@pytest.mark.usefixtures("http")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_convert_py_docs.md)

### `using`

```

    # skipped tests using InfinityThriftQueryBuilder which is incompatible with local infinity
    @pytest.mark.usefixtures("skip_if_http")
```

[↑ Back to docs](test_convert_py_docs.md)


## V

### `value`

```
from infinity.errors import ErrorCode
from common import common_values
import infinity
```

[↑ Back to docs](test_convert_py_docs.md)


## W

### `which`

```

    # skipped tests using InfinityThriftQueryBuilder which is incompatible with local infinity
    @pytest.mark.usefixtures("skip_if_http")
```

[↑ Back to docs](test_convert_py_docs.md)

### `with`

```
    @pytest.mark.usefixtures("skip_if_http")
    def test_without_output_select_list(self, suffix):
        #from infinity_embedded.common import Conf...
```

[↑ Back to docs](test_convert_py_docs.md)


## _

### `_row_id`

```
                                                "c1 = 0",
                                                "_row_id",
                                 ...
```

[↑ Back to docs](test_convert_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
