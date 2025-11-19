# Keywords Index: test_table.py

**Source:** `python/test_pysdk/test_table.py`
**Total Keywords:** 272

---


## A

### `abspath`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_table_py_docs.md)

### `after`

```

    def test_after_disconnect_use_table(self, suffix):
        """
```

[↑ Back to docs](test_table_py_docs.md)

### `all`

```
        methods: create table at same time for 16 times
        expect: all operations successfully
        """
```

[↑ Back to docs](test_table_py_docs.md)

### `and`

```
from common.utils import trace_expected_exceptions
import random

```

[↑ Back to docs](test_table_py_docs.md)

### `apis`

```
        """
        target: test table apis
        method:
```

[↑ Back to docs](test_table_py_docs.md)

### `append`

```
            if tb_name.startswith("test_create_1k") and tb_name.endswith(suffix):
                res_tbs.append(tb_name)
        assert len(res_tbs) ...
```

[↑ Back to docs](test_table_py_docs.md)

### `args`

```
            assert e.type == InfinityException
            assert (e.value.args[0] == ErrorCode.INVALID_COLUMN_NAME
                    or e.value.arg...
```

[↑ Back to docs](test_table_py_docs.md)

### `assert`

```
                                            valid_option)
            assert table_obj is not None
            res = db_obj.drop_table("test_create_ta...
```

[↑ Back to docs](test_table_py_docs.md)


## B

### `bad_column`

```
                - c2 float
            - 'bad_column'      ❌
                - 123 int primary key
```

[↑ Back to docs](test_table_py_docs.md)

### `bool`

```
            - 'my_table'            √
                - c1 bool primary key
                - c2 int
```

[↑ Back to docs](test_table_py_docs.md)


## C

### `CONSTRAINTS`

```
        tb = db_obj.create_table(
            table_name, {"c1": {"TYPE": "int", "CONSTRAINTS": ["primary key"]}, "c2": {"TYPE": "float"}},
          ...
```

[↑ Back to docs](test_table_py_docs.md)

### `ConflictType`

```
from common import common_values
from infinity.common import ConflictType, InfinityException
import infinity
```

[↑ Back to docs](test_table_py_docs.md)

### `c10`

```
                - c9 double
                - c10 float64
                - c11 varchar
```

[↑ Back to docs](test_table_py_docs.md)

### `c11`

```
                - c10 float64
                - c11 varchar
                - c12 integer
```

[↑ Back to docs](test_table_py_docs.md)

### `c12`

```
                - c11 varchar
                - c12 integer
                - c13 int128 # invalid now
```

[↑ Back to docs](test_table_py_docs.md)

### `c13`

```
                - c12 integer
                - c13 int128 # invalid now
            - 'my_table'             ❌
```

[↑ Back to docs](test_table_py_docs.md)

### `cannot`

```

        # create table with same column name, dictionary cannot have same keys, the later item will override the previous one,
        # so the colum...
```

[↑ Back to docs](test_table_py_docs.md)

### `choice`

```
            col_name = f"c{i}"
            col_type = random.choice(common_values.types_array)
            columns[col_name] = {"type": col_type}
```

[↑ Back to docs](test_table_py_docs.md)

### `class`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_table_py_docs.md)

### `cls`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
    else:
```

[↑ Back to docs](test_table_py_docs.md)

### `col_name`

```
        for i in range(column_number):
            col_name = f"c{i}"
            col_type = random.choice(common_values.types_array)
```

[↑ Back to docs](test_table_py_docs.md)

### `col_type`

```
            col_name = f"c{i}"
            col_type = random.choice(common_values.types_array)
            columns[col_name] = {"type": col_type}
```

[↑ Back to docs](test_table_py_docs.md)

### `column`

```

    def test_table_with_valid_column_names(self, suffix):
        infinity_obj = infinity.connect(self.uri)
```

[↑ Back to docs](test_table_py_docs.md)

### `column_name`

```

    def test_table_with_valid_column_names(self, suffix):
        infinity_obj = infinity.connect(self.uri)
```

[↑ Back to docs](test_table_py_docs.md)

### `column_number`

```
    def test_table_with_various_column_types(self, suffix):
        column_number = 10000
        # connect
```

[↑ Back to docs](test_table_py_docs.md)

### `columns`

```

        res = table_obj.show_columns()
        print("\n")
```

[↑ Back to docs](test_table_py_docs.md)

### `commit`

```
        with concurrent.futures.ThreadPoolExecutor(max_workers=16) as executor:
            # commit task into processpool
            futures = [exec...
```

[↑ Back to docs](test_table_py_docs.md)

### `common`

```
import polars as pl
from common import common_values
from infinity.common import ConflictType, InfinityException
```

[↑ Back to docs](test_table_py_docs.md)

### `common_values`

```
import polars as pl
from common import common_values
from infinity.common import ConflictType, InfinityException
```

[↑ Back to docs](test_table_py_docs.md)

### `concurrent`

```
import os
import concurrent.futures
import pytest
```

[↑ Back to docs](test_table_py_docs.md)

### `config`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_table_py_docs.md)

### `conflict`

```
        """
        target: create/drop same table in different thread to test conflict
        methods: create table at same time for 16 times
```

[↑ Back to docs](test_table_py_docs.md)

### `connect`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity.connect(uri)
    request.cls.uri = uri
```

[↑ Back to docs](test_table_py_docs.md)

### `constraints`

```
        tb = db_obj.create_table(
            table_upper_name, {"c1": {"type": "int", "constraints": ["primary key"]}, "c2": {"type": "float"}},
    ...
```

[↑ Back to docs](test_table_py_docs.md)

### `create`

```
class TestInfinity:
    def test_create_table_with_valid_options(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_table_py_docs.md)

### `create_invalid_option`

```

        for invalid_option in common_values.create_invalid_option:
            with pytest.raises(InfinityException) as e:
```

[↑ Back to docs](test_table_py_docs.md)

### `create_table`

```
class TestInfinity:
    def test_create_table_with_valid_options(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_table_py_docs.md)

### `create_valid_option`

```

        for valid_option in common_values.create_valid_option:
            table_obj = db_obj.create_table("test_create_table_with_valid_options" + s...
```

[↑ Back to docs](test_table_py_docs.md)

### `created`

```
        """
        target: create created table, drop dropped table
        methods: create table ,drop table
```

[↑ Back to docs](test_table_py_docs.md)

### `current_dir`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_table_py_docs.md)


## D

### `DUPLICATE_TABLE_NAME`

```
        assert e.type == InfinityException
        assert e.value.args[0] == ErrorCode.DUPLICATE_TABLE_NAME

```

[↑ Back to docs](test_table_py_docs.md)

### `dash`

```
                - c2 float
            - 'my-table-dash'   ❌
                - c1 float primary key
```

[↑ Back to docs](test_table_py_docs.md)

### `database`

```
    def test_create_table_with_valid_options(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table("t...
```

[↑ Back to docs](test_table_py_docs.md)

### `db_obj`

```
    def test_create_table_with_valid_options(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table("t...
```

[↑ Back to docs](test_table_py_docs.md)

### `def`

```
@pytest.fixture(scope="class")
def http(request):
    return request.config.getoption("--http")
```

[↑ Back to docs](test_table_py_docs.md)

### `default_db`

```
    def test_create_table_with_valid_options(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table("t...
```

[↑ Back to docs](test_table_py_docs.md)

### `definition`

```
        # create table with same column name, dictionary cannot have same keys, the later item will override the previous one,
        # so the column...
```

[↑ Back to docs](test_table_py_docs.md)

### `dictionary`

```

        # create table with same column name, dictionary cannot have same keys, the later item will override the previous one,
        # so the colum...
```

[↑ Back to docs](test_table_py_docs.md)

### `different`

```
    @trace_expected_exceptions
    def test_create_or_drop_same_table_in_different_thread(self, suffix):
        """
```

[↑ Back to docs](test_table_py_docs.md)

### `dirname`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_table_py_docs.md)

### `disconnect`

```
    yield
    request.cls.infinity_obj.disconnect()

```

[↑ Back to docs](test_table_py_docs.md)

### `disconnection`

```
        """
        target: after disconnection, create / drop / show / list / get table
        methods:
```

[↑ Back to docs](test_table_py_docs.md)

### `double`

```
                - c8 float32
                - c9 double
                - c10 float64
```

[↑ Back to docs](test_table_py_docs.md)

### `drop`

```
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table("test_create_table_with_valid_options" + suffix, ConflictType....
```

[↑ Back to docs](test_table_py_docs.md)

### `drop_invalid_option`

```

        for invalid_option in common_values.drop_invalid_option:
            with pytest.raises(InfinityException) as e:
```

[↑ Back to docs](test_table_py_docs.md)

### `drop_table`

```
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table("test_create_table_with_valid_options" + suffix, ConflictType....
```

[↑ Back to docs](test_table_py_docs.md)

### `drop_valid_option`

```

        for valid_option in common_values.drop_valid_option:
            table_obj = db_obj.create_table("test_drop_table_with_valid_options" + suffi...
```

[↑ Back to docs](test_table_py_docs.md)

### `dropped`

```
        """
        target: create created table, drop dropped table
        methods: create table ,drop table
```

[↑ Back to docs](test_table_py_docs.md)


## E

### `EMPTY_COLUMN_NAME`

```
            assert (e.value.args[0] == ErrorCode.INVALID_COLUMN_NAME
                    or e.value.args[0] == ErrorCode.EMPTY_COLUMN_NAME)

```

[↑ Back to docs](test_table_py_docs.md)

### `Error`

```
import infinity
from infinity.errors import ErrorCode
from common.utils import trace_expected_exceptions
```

[↑ Back to docs](test_table_py_docs.md)

### `ErrorCode`

```
import infinity
from infinity.errors import ErrorCode
from common.utils import trace_expected_exceptions
```

[↑ Back to docs](test_table_py_docs.md)

### `Exception`

```
from common import common_values
from infinity.common import ConflictType, InfinityException
import infinity
```

[↑ Back to docs](test_table_py_docs.md)

### `else`

```
        request.cls.infinity_obj = infinity_http()
    else:
        uri = common_values.TEST_LOCAL_HOST
```

[↑ Back to docs](test_table_py_docs.md)

### `embedding`

```

    def _test_create_embedding_table(self, suffix):
        """
```

[↑ Back to docs](test_table_py_docs.md)

### `empty`

```

    def test_create_empty_column_table(self, suffix):
        """
```

[↑ Back to docs](test_table_py_docs.md)

### `endswith`

```
        for tb_name in tbs.table_names:
            if tb_name.startswith("test_create_1k") and tb_name.endswith(suffix):
                res_tbs.appe...
```

[↑ Back to docs](test_table_py_docs.md)

### `error_code`

```
            res = db_obj.drop_table("test_create_table_with_valid_options" + suffix, ConflictType.Error)
            assert res.error_code == ErrorCod...
```

[↑ Back to docs](test_table_py_docs.md)

### `errors`

```
import infinity
from infinity.errors import ErrorCode
from common.utils import trace_expected_exceptions
```

[↑ Back to docs](test_table_py_docs.md)

### `except`

```
from infinity.errors import ErrorCode
from common.utils import trace_expected_exceptions
import random
```

[↑ Back to docs](test_table_py_docs.md)

### `executor`

```
        # create table
        with concurrent.futures.ThreadPoolExecutor(max_workers=16) as executor:
            # commit task into processpool
```

[↑ Back to docs](test_table_py_docs.md)

### `expect`

```
from infinity.errors import ErrorCode
from common.utils import trace_expected_exceptions
import random
```

[↑ Back to docs](test_table_py_docs.md)

### `expected`

```
from infinity.errors import ErrorCode
from common.utils import trace_expected_exceptions
import random
```

[↑ Back to docs](test_table_py_docs.md)


## F

### `FLOAT`

```
        tb = db_obj.create_table(
            table_name, {"c1": {"type": "INT", "constraints": ["primary key"]}, "c2": {"type": "FLOAT"}},
          ...
```

[↑ Back to docs](test_table_py_docs.md)

### `Float`

```
        assert res["name"][0] == "c1"
        assert res["type"][0] == "Float"

```

[↑ Back to docs](test_table_py_docs.md)

### `finished`

```
                       range(16)]
            # wait all processes finished
            concurrent.futures.wait(futures)
```

[↑ Back to docs](test_table_py_docs.md)

### `fixture`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_table_py_docs.md)

### `float`

```
        # create table with same column name, dictionary cannot have same keys, the later item will override the previous one,
        # so the column...
```

[↑ Back to docs](test_table_py_docs.md)

### `float32`

```
                - c7 float
                - c8 float32
                - c9 double
```

[↑ Back to docs](test_table_py_docs.md)

### `float64`

```
                - c9 double
                - c10 float64
                - c11 varchar
```

[↑ Back to docs](test_table_py_docs.md)

### `for`

```

        for valid_option in common_values.create_valid_option:
            table_obj = db_obj.create_table("test_create_table_with_valid_options" + s...
```

[↑ Back to docs](test_table_py_docs.md)

### `from`

```
import polars as pl
from common import common_values
from infinity.common import ConflictType, InfinityException
```

[↑ Back to docs](test_table_py_docs.md)

### `futures`

```
import os
import concurrent.futures
import pytest
```

[↑ Back to docs](test_table_py_docs.md)


## G

### `get`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_table_py_docs.md)

### `get_database`

```
    def test_create_table_with_valid_options(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table("t...
```

[↑ Back to docs](test_table_py_docs.md)

### `get_table`

```
        # get table
        table_obj = db_obj.get_table(table_lower_name)
        assert table_obj is not None
```

[↑ Back to docs](test_table_py_docs.md)

### `getoption`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_table_py_docs.md)


## H

### `have`

```

        # create table with same column name, dictionary cannot have same keys, the later item will override the previous one,
        # so the colum...
```

[↑ Back to docs](test_table_py_docs.md)

### `http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http

```

[↑ Back to docs](test_table_py_docs.md)


## I

### `INT`

```
        tb = db_obj.create_table(
            table_name, {"c1": {"TYPE": "int", "CONSTRAINTS": ["primary key"]}, "c2": {"TYPE": "float"}},
          ...
```

[↑ Back to docs](test_table_py_docs.md)

### `INVALID_COLUMN_NAME`

```
            assert e.type == InfinityException
            assert (e.value.args[0] == ErrorCode.INVALID_COLUMN_NAME
                    or e.value.arg...
```

[↑ Back to docs](test_table_py_docs.md)

### `INVALID_CONFLICT_TYPE`

```
            assert e.type == InfinityException
            assert e.value.args[0] == ErrorCode.INVALID_CONFLICT_TYPE or e.value.args[
                ...
```

[↑ Back to docs](test_table_py_docs.md)

### `INVALID_CREATE_OPTION`

```
            assert e.value.args[0] == ErrorCode.INVALID_CONFLICT_TYPE or e.value.args[
                0] == ErrorCode.INVALID_CREATE_OPTION

```

[↑ Back to docs](test_table_py_docs.md)

### `INVALID_DROP_OPTION`

```
            assert e.value.args[0] == ErrorCode.INVALID_CONFLICT_TYPE or e.value.args[
                0] == ErrorCode.INVALID_DROP_OPTION

```

[↑ Back to docs](test_table_py_docs.md)

### `INVALID_IDENTIFIER_NAME`

```
        assert e.type == InfinityException
        assert (e.value.args[0] == ErrorCode.INVALID_TABLE_NAME or e.value.args[0] == ErrorCode.INVALID_IDE...
```

[↑ Back to docs](test_table_py_docs.md)

### `INVALID_TABLE_NAME`

```
        assert e.type == InfinityException
        assert e.value.args[0] == ErrorCode.INVALID_TABLE_NAME

```

[↑ Back to docs](test_table_py_docs.md)

### `Ignore`

```
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table("test_create_table_with_valid_options" + suffix, ConflictType....
```

[↑ Back to docs](test_table_py_docs.md)

### `InfinityException`

```
from common import common_values
from infinity.common import ConflictType, InfinityException
import infinity
```

[↑ Back to docs](test_table_py_docs.md)

### `import`

```
import sys
import os
```

[↑ Back to docs](test_table_py_docs.md)

### `infinity`

```
from common import common_values
from infinity.common import ConflictType, InfinityException
import infinity
```

[↑ Back to docs](test_table_py_docs.md)

### `infinity_http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http

```

[↑ Back to docs](test_table_py_docs.md)

### `infinity_obj`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
    else:
```

[↑ Back to docs](test_table_py_docs.md)

### `insert`

```
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http
```

[↑ Back to docs](test_table_py_docs.md)

### `int`

```
        for valid_option in common_values.create_valid_option:
            table_obj = db_obj.create_table("test_create_table_with_valid_options" + su...
```

[↑ Back to docs](test_table_py_docs.md)

### `int128`

```
                - c12 integer
                - c13 int128 # invalid now
            - 'my_table'             ❌
```

[↑ Back to docs](test_table_py_docs.md)

### `int16`

```
                - c3 int8
                - c4 int16
                - c5 int32
```

[↑ Back to docs](test_table_py_docs.md)

### `int32`

```
                - c4 int16
                - c5 int32
                - c6 int64
```

[↑ Back to docs](test_table_py_docs.md)

### `int64`

```
                - c5 int32
                - c6 int64
                - c7 float
```

[↑ Back to docs](test_table_py_docs.md)

### `int8`

```
                - c2 int
                - c3 int8
                - c4 int16
```

[↑ Back to docs](test_table_py_docs.md)

### `integer`

```
                - c11 varchar
                - c12 integer
                - c13 int128 # invalid now
```

[↑ Back to docs](test_table_py_docs.md)

### `into`

```
        with concurrent.futures.ThreadPoolExecutor(max_workers=16) as executor:
            # commit task into processpool
            futures = [exec...
```

[↑ Back to docs](test_table_py_docs.md)

### `invalid`

```

    def test_create_table_with_invalid_column_name_python(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_table_py_docs.md)

### `invalid_name_array`

```

        for column_name in common_values.invalid_name_array:
            with pytest.raises(InfinityException) as e:
```

[↑ Back to docs](test_table_py_docs.md)

### `invalid_option`

```

    def test_create_table_with_invalid_options(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_table_py_docs.md)

### `item`

```

        # create table with same column name, dictionary cannot have same keys, the later item will override the previous one,
        # so the colum...
```

[↑ Back to docs](test_table_py_docs.md)


## K

### `KEY`

```
        tb = db_obj.create_table(
            table_name, {"c1": {"type": "int", "constraints": ["PRIMARY KEY"]}, "c2": {"type": "float"}},
          ...
```

[↑ Back to docs](test_table_py_docs.md)

### `key`

```

        # create table with same column name, dictionary cannot have same keys, the later item will override the previous one,
        # so the colum...
```

[↑ Back to docs](test_table_py_docs.md)

### `keys`

```

        # create table with same column name, dictionary cannot have same keys, the later item will override the previous one,
        # so the colum...
```

[↑ Back to docs](test_table_py_docs.md)


## L

### `later`

```

        # create table with same column name, dictionary cannot have same keys, the later item will override the previous one,
        # so the colum...
```

[↑ Back to docs](test_table_py_docs.md)

### `len`

```
        print(res)
        assert len(res) == 1
        assert res["name"][0] == "c1"
```

[↑ Back to docs](test_table_py_docs.md)

### `list`

```

    def test_list_tables(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_table_py_docs.md)

### `list_tables`

```

    def test_list_tables(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_table_py_docs.md)

### `lower`

```
        db_obj = self.infinity_obj.get_database("default_db")
        table_lower_name = "test_table_my_table" + suffix.lower()
        db_obj.drop_ta...
```

[↑ Back to docs](test_table_py_docs.md)


## M

### `mark`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_table_py_docs.md)

### `max_workers`

```
        # create table
        with concurrent.futures.ThreadPoolExecutor(max_workers=16) as executor:
            # commit task into processpool
```

[↑ Back to docs](test_table_py_docs.md)

### `method`

```
        target: create/drop same table in different thread to test conflict
        methods: create table at same time for 16 times
        expect: al...
```

[↑ Back to docs](test_table_py_docs.md)

### `methods`

```
        target: create/drop same table in different thread to test conflict
        methods: create table at same time for 16 times
        expect: al...
```

[↑ Back to docs](test_table_py_docs.md)

### `my_table`

```
        db_obj = self.infinity_obj.get_database("default_db")
        table_lower_name = "test_table_my_table" + suffix.lower()
        db_obj.drop_ta...
```

[↑ Back to docs](test_table_py_docs.md)


## N

### `NOT_SUPPORTED`

```
        assert e.type == InfinityException
        assert e.value.args[0] == ErrorCode.NOT_SUPPORTED

```

[↑ Back to docs](test_table_py_docs.md)

### `NO_COLUMN_DEFINED`

```
        assert e.type == InfinityException
        assert e.value.args[0] == ErrorCode.NO_COLUMN_DEFINED

```

[↑ Back to docs](test_table_py_docs.md)

### `None`

```
                                            valid_option)
            assert table_obj is not None
            res = db_obj.drop_table("test_create_ta...
```

[↑ Back to docs](test_table_py_docs.md)

### `name`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_table_py_docs.md)

### `new_table_obj`

```

        new_table_obj = db_obj.get_table("test_rename_table_new" + suffix)
        assert new_table_obj is not None
```

[↑ Back to docs](test_table_py_docs.md)

### `not`

```
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
```

[↑ Back to docs](test_table_py_docs.md)

### `now`

```
                - c12 integer
                - c13 int128 # invalid now
            - 'my_table'             ❌
```

[↑ Back to docs](test_table_py_docs.md)


## O

### `one`

```
                                            valid_option)
            assert table_obj is not None
            res = db_obj.drop_table("test_create_ta...
```

[↑ Back to docs](test_table_py_docs.md)

### `operations`

```
        methods: create table at same time for 16 times
        expect: all operations successfully
        """
```

[↑ Back to docs](test_table_py_docs.md)

### `override`

```

        # create table with same column name, dictionary cannot have same keys, the later item will override the previous one,
        # so the colum...
```

[↑ Back to docs](test_table_py_docs.md)


## P

### `PRIMARY`

```
        tb = db_obj.create_table(
            table_name, {"c1": {"type": "int", "constraints": ["PRIMARY KEY"]}, "c2": {"type": "float"}},
          ...
```

[↑ Back to docs](test_table_py_docs.md)

### `parent_dir`

```
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
```

[↑ Back to docs](test_table_py_docs.md)

### `path`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_table_py_docs.md)

### `polars`

```
import pytest
import polars as pl
from common import common_values
```

[↑ Back to docs](test_table_py_docs.md)

### `previous`

```

        # create table with same column name, dictionary cannot have same keys, the later item will override the previous one,
        # so the colum...
```

[↑ Back to docs](test_table_py_docs.md)

### `primary`

```
        tb = db_obj.create_table(
            table_upper_name, {"c1": {"type": "int", "constraints": ["primary key"]}, "c2": {"type": "float"}},
    ...
```

[↑ Back to docs](test_table_py_docs.md)

### `print`

```
        res = table_obj.show_columns()
        print("\n")
        print(res)
```

[↑ Back to docs](test_table_py_docs.md)

### `processes`

```
                       range(16)]
            # wait all processes finished
            concurrent.futures.wait(futures)
```

[↑ Back to docs](test_table_py_docs.md)

### `processpool`

```
        with concurrent.futures.ThreadPoolExecutor(max_workers=16) as executor:
            # commit task into processpool
            futures = [exec...
```

[↑ Back to docs](test_table_py_docs.md)

### `pytest`

```
import concurrent.futures
import pytest
import polars as pl
```

[↑ Back to docs](test_table_py_docs.md)


## R

### `Replace`

```
                                    {"c" + str(i): {"type": "int"}},
                                    ConflictType.Replace)
        assert e.type =...
```

[↑ Back to docs](test_table_py_docs.md)

### `raises`

```
        for column_name in common_values.invalid_name_array:
            with pytest.raises(InfinityException) as e:
                db_obj.create_tab...
```

[↑ Back to docs](test_table_py_docs.md)

### `random`

```
from common.utils import trace_expected_exceptions
import random

```

[↑ Back to docs](test_table_py_docs.md)

### `range`

```
                       for i in
                       range(16)]
            # wait all processes finished
```

[↑ Back to docs](test_table_py_docs.md)

### `rename`

```

    def test_rename_table(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_table_py_docs.md)

### `request`

```
@pytest.fixture(scope="class")
def http(request):
    return request.config.getoption("--http")
```

[↑ Back to docs](test_table_py_docs.md)

### `res`

```
import os
import concurrent.futures
import pytest
```

[↑ Back to docs](test_table_py_docs.md)

### `res_tbs`

```
        tbs = db_obj.list_tables()
        res_tbs = []
        for tb_name in tbs.table_names:
```

[↑ Back to docs](test_table_py_docs.md)

### `return`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_table_py_docs.md)


## S

### `same`

```
    @trace_expected_exceptions
    def test_create_or_drop_same_table_in_different_thread(self, suffix):
        """
```

[↑ Back to docs](test_table_py_docs.md)

### `scope`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_table_py_docs.md)

### `self`

```
class TestInfinity:
    def test_create_table_with_valid_options(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_table_py_docs.md)

### `sent`

```
        # create table with same column name, dictionary cannot have same keys, the later item will override the previous one,
        # so the column...
```

[↑ Back to docs](test_table_py_docs.md)

### `setup_class`

```
@pytest.fixture(scope="class")
def setup_class(request, http):
    if http:
```

[↑ Back to docs](test_table_py_docs.md)

### `show`

```

        res = table_obj.show_columns()
        print("\n")
```

[↑ Back to docs](test_table_py_docs.md)

### `show_columns`

```

        res = table_obj.show_columns()
        print("\n")
```

[↑ Back to docs](test_table_py_docs.md)

### `show_table`

```
        with pytest.raises(InfinityException) as e:
            db_obj.show_table("test_after_disconnect_use_table" + suffix)
        assert e.type ==...
```

[↑ Back to docs](test_table_py_docs.md)

### `slow`

```

    @pytest.mark.slow
    def test_create_10k_table(self, suffix):
```

[↑ Back to docs](test_table_py_docs.md)

### `startswith`

```
        for tb_name in tbs.table_names:
            if tb_name.startswith("test_create_1k") and tb_name.endswith(suffix):
                res_tbs.appe...
```

[↑ Back to docs](test_table_py_docs.md)

### `str`

```
                db_obj.create_table("test_create_duplicated_table_with_replace_option" + suffix,
                                    {"c" + str(i): {"...
```

[↑ Back to docs](test_table_py_docs.md)

### `submit`

```
            # commit task into processpool
            futures = [executor.submit(db_obj.create_table(table_name, {"c1": {"type": "int"}}, ConflictTyp...
```

[↑ Back to docs](test_table_py_docs.md)

### `successfully`

```
        methods: create table at same time for 16 times
        expect: all operations successfully
        """
```

[↑ Back to docs](test_table_py_docs.md)

### `suffix`

```
@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
class TestInfinity:
```

[↑ Back to docs](test_table_py_docs.md)

### `sys`

```
import sys
import os
```

[↑ Back to docs](test_table_py_docs.md)


## T

### `TABLE_NOT_EXIST`

```
        assert e.type == InfinityException
        assert e.value.args[0] == ErrorCode.TABLE_NOT_EXIST

```

[↑ Back to docs](test_table_py_docs.md)

### `TEST_LOCAL_HOST`

```
    if http:
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
```

[↑ Back to docs](test_table_py_docs.md)

### `TEST_TABLE_MY_TABLE`

```

        table_upper_name = "TEST_TABLE_MY_TABLE" + suffix.upper()
        # create table
```

[↑ Back to docs](test_table_py_docs.md)

### `TYPE`

```
            assert e.type == InfinityException
            assert e.value.args[0] == ErrorCode.INVALID_CONFLICT_TYPE or e.value.args[
                ...
```

[↑ Back to docs](test_table_py_docs.md)

### `TestInfinity`

```
@pytest.mark.usefixtures("suffix")
class TestInfinity:
    def test_create_table_with_valid_options(self, suffix):
```

[↑ Back to docs](test_table_py_docs.md)

### `ThreadPoolExecutor`

```
        # create table
        with concurrent.futures.ThreadPoolExecutor(max_workers=16) as executor:
            # commit task into processpool
```

[↑ Back to docs](test_table_py_docs.md)

### `table`

```
class TestInfinity:
    def test_create_table_with_valid_options(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_table_py_docs.md)

### `table_lower_name`

```
        db_obj = self.infinity_obj.get_database("default_db")
        table_lower_name = "test_table_my_table" + suffix.lower()
        db_obj.drop_ta...
```

[↑ Back to docs](test_table_py_docs.md)

### `table_name`

```
        db_obj = infinity_obj.get_database("default_db")
        table_name = "test_table_with_valid_column_names" + suffix
        db_obj.drop_table(...
```

[↑ Back to docs](test_table_py_docs.md)

### `table_name1`

```

        table_name1 = "test_list_tables_1" + suffix
        table_name2 = "test_list_tables_2" + suffix
```

[↑ Back to docs](test_table_py_docs.md)

### `table_name2`

```
        table_name1 = "test_list_tables_1" + suffix
        table_name2 = "test_list_tables_2" + suffix
        db_obj.drop_table(table_name1, Conflic...
```

[↑ Back to docs](test_table_py_docs.md)

### `table_names`

```
        assert res.error_code == ErrorCode.OK
        assert table_name1 in res.table_names
        assert table_name2 in res.table_names
```

[↑ Back to docs](test_table_py_docs.md)

### `table_obj`

```
        for valid_option in common_values.create_valid_option:
            table_obj = db_obj.create_table("test_create_table_with_valid_options" + su...
```

[↑ Back to docs](test_table_py_docs.md)

### `table_upper_name`

```

        table_upper_name = "TEST_TABLE_MY_TABLE" + suffix.upper()
        # create table
```

[↑ Back to docs](test_table_py_docs.md)

### `tables`

```

    def test_list_tables(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_table_py_docs.md)

### `target`

```
        """
        target: create/drop same table in different thread to test conflict
        methods: create table at same time for 16 times
```

[↑ Back to docs](test_table_py_docs.md)

### `task`

```
        with concurrent.futures.ThreadPoolExecutor(max_workers=16) as executor:
            # commit task into processpool
            futures = [exec...
```

[↑ Back to docs](test_table_py_docs.md)

### `tb1`

```

        tb1 = db_obj.create_table(
            table_name1, {"c1": {"type": "int", "constraints": ["primary key"]}, "c2": {"type": "float"}},
```

[↑ Back to docs](test_table_py_docs.md)

### `tb2`

```

        tb2 = db_obj.create_table(
            table_name2, {"c1": {"type": "int"}},
```

[↑ Back to docs](test_table_py_docs.md)

### `tb_count`

```
        db_obj = infinity_obj.get_database("default_db")
        tb_count = 1000

```

[↑ Back to docs](test_table_py_docs.md)

### `tb_name`

```
        res_tbs = []
        for tb_name in tbs.table_names:
            if tb_name.startswith("test_create_1k") and tb_name.endswith(suffix):
```

[↑ Back to docs](test_table_py_docs.md)

### `tbs`

```

        tbs = db_obj.list_tables()
        res_tbs = []
```

[↑ Back to docs](test_table_py_docs.md)

### `tensor`

```

    def _test_create_tensor_table(self, suffix):
        """
```

[↑ Back to docs](test_table_py_docs.md)

### `tensorarray`

```

    def _test_create_tensorarray_table(self, suffix):
        """
```

[↑ Back to docs](test_table_py_docs.md)

### `test`

```
import concurrent.futures
import pytest
import polars as pl
```

[↑ Back to docs](test_table_py_docs.md)

### `test_after_disconnect_use_table`

```

    def test_after_disconnect_use_table(self, suffix):
        """
```

[↑ Back to docs](test_table_py_docs.md)

### `test_create_10k`

```
    @pytest.mark.slow
    def test_create_10k_table(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_table_py_docs.md)

### `test_create_10k_table`

```
    @pytest.mark.slow
    def test_create_10k_table(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_table_py_docs.md)

### `test_create_1K_table`

```

    def test_create_1K_table(self, suffix):
        infinity_obj = infinity.connect(self.uri)
```

[↑ Back to docs](test_table_py_docs.md)

### `test_create_1k`

```
        for i in range(tb_count):
            db_obj.drop_table("test_create_1k_table" + str(i) + suffix, ConflictType.Ignore)

```

[↑ Back to docs](test_table_py_docs.md)

### `test_create_1k_table`

```
        for i in range(tb_count):
            db_obj.drop_table("test_create_1k_table" + str(i) + suffix, ConflictType.Ignore)

```

[↑ Back to docs](test_table_py_docs.md)

### `test_create_drop_table`

```

    def _test_create_drop_table(self, suffix):
        """
```

[↑ Back to docs](test_table_py_docs.md)

### `test_create_duplicated_table_with_error_option`

```

    def test_create_duplicated_table_with_error_option(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_table_py_docs.md)

### `test_create_duplicated_table_with_ignore_option`

```

    def test_create_duplicated_table_with_ignore_option(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_table_py_docs.md)

### `test_create_duplicated_table_with_replace_option`

```

    def test_create_duplicated_table_with_replace_option(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_table_py_docs.md)

### `test_create_embedding_table`

```

    def _test_create_embedding_table(self, suffix):
        """
```

[↑ Back to docs](test_table_py_docs.md)

### `test_create_empty_column_table`

```

    def test_create_empty_column_table(self, suffix):
        """
```

[↑ Back to docs](test_table_py_docs.md)

### `test_create_or_drop_same_table_in_different_thread`

```
    @trace_expected_exceptions
    def test_create_or_drop_same_table_in_different_thread(self, suffix):
        """
```

[↑ Back to docs](test_table_py_docs.md)

### `test_create_same_name`

```

    def test_create_same_name_table(self, suffix):
        # connect
```

[↑ Back to docs](test_table_py_docs.md)

### `test_create_same_name_table`

```

    def test_create_same_name_table(self, suffix):
        # connect
```

[↑ Back to docs](test_table_py_docs.md)

### `test_create_table_with_invalid_column_name_python`

```

    def test_create_table_with_invalid_column_name_python(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_table_py_docs.md)

### `test_create_table_with_invalid_options`

```

    def test_create_table_with_invalid_options(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_table_py_docs.md)

### `test_create_table_with_upper_column_name`

```

    def test_create_table_with_upper_column_name(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_table_py_docs.md)

### `test_create_table_with_upper_constraint_name`

```

    def test_create_table_with_upper_constraint_name(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_table_py_docs.md)

### `test_create_table_with_upper_data_type_name`

```

    def test_create_table_with_upper_data_type_name(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_table_py_docs.md)

### `test_create_table_with_upper_param_name`

```

    def test_create_table_with_upper_param_name(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_table_py_docs.md)

### `test_create_table_with_valid_options`

```
class TestInfinity:
    def test_create_table_with_valid_options(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_table_py_docs.md)

### `test_create_tensor_table`

```

    def _test_create_tensor_table(self, suffix):
        """
```

[↑ Back to docs](test_table_py_docs.md)

### `test_create_tensorarray_table`

```

    def _test_create_tensorarray_table(self, suffix):
        """
```

[↑ Back to docs](test_table_py_docs.md)

### `test_create_upper_table_name`

```

    def test_create_upper_table_name(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_table_py_docs.md)

### `test_create_valid_type`

```

    def test_create_valid_type(self, suffix):
        # connect
```

[↑ Back to docs](test_table_py_docs.md)

### `test_create_varchar_table`

```

    def _test_create_varchar_table(self, suffix):
        """
```

[↑ Back to docs](test_table_py_docs.md)

### `test_drop_same_name`

```

    def test_drop_same_name_table(self, suffix):
        # connect
```

[↑ Back to docs](test_table_py_docs.md)

### `test_drop_same_name_table`

```

    def test_drop_same_name_table(self, suffix):
        # connect
```

[↑ Back to docs](test_table_py_docs.md)

### `test_drop_table_with_invalid_options`

```

    def test_drop_table_with_invalid_options(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_table_py_docs.md)

### `test_drop_table_with_valid_options`

```

    def test_drop_table_with_valid_options(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_table_py_docs.md)

### `test_infinity_obj`

```
    def test_table(self, suffix):
        # self.test_infinity_obj._test_version()
        self._test_table(suffix)
```

[↑ Back to docs](test_table_py_docs.md)

### `test_list_tables`

```

    def test_list_tables(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_table_py_docs.md)

### `test_list_tables_1`

```

        table_name1 = "test_list_tables_1" + suffix
        table_name2 = "test_list_tables_2" + suffix
```

[↑ Back to docs](test_table_py_docs.md)

### `test_list_tables_2`

```
        table_name1 = "test_list_tables_1" + suffix
        table_name2 = "test_list_tables_2" + suffix
        db_obj.drop_table(table_name1, Conflic...
```

[↑ Back to docs](test_table_py_docs.md)

### `test_rename_table`

```

    def test_rename_table(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_table_py_docs.md)

### `test_rename_table_new`

```
        db_obj.drop_table("test_rename_table" + suffix, ConflictType.Ignore)
        db_obj.drop_table("test_rename_table_new" + suffix, ConflictType....
```

[↑ Back to docs](test_table_py_docs.md)

### `test_same_column_name`

```

    def test_same_column_name(self, suffix):
        # connect
```

[↑ Back to docs](test_table_py_docs.md)

### `test_table`

```

    def test_table_with_valid_column_names(self, suffix):
        infinity_obj = infinity.connect(self.uri)
```

[↑ Back to docs](test_table_py_docs.md)

### `test_table_my_table`

```
        db_obj = self.infinity_obj.get_database("default_db")
        table_lower_name = "test_table_my_table" + suffix.lower()
        db_obj.drop_ta...
```

[↑ Back to docs](test_table_py_docs.md)

### `test_table_with_different_column_types`

```

    def _test_table_with_different_column_types(self, suffix):
        """
```

[↑ Back to docs](test_table_py_docs.md)

### `test_table_with_valid_column_names`

```

    def test_table_with_valid_column_names(self, suffix):
        infinity_obj = infinity.connect(self.uri)
```

[↑ Back to docs](test_table_py_docs.md)

### `test_table_with_various_column_types`

```

    def test_table_with_various_column_types(self, suffix):
        column_number = 10000
```

[↑ Back to docs](test_table_py_docs.md)

### `the`

```

        # create table with same column name, dictionary cannot have same keys, the later item will override the previous one,
        # so the colum...
```

[↑ Back to docs](test_table_py_docs.md)

### `thread`

```
    @trace_expected_exceptions
    def test_create_or_drop_same_table_in_different_thread(self, suffix):
        """
```

[↑ Back to docs](test_table_py_docs.md)

### `threadpool`

```
        with concurrent.futures.ThreadPoolExecutor(max_workers=16) as executor:
            # commit task into threadpool
            futures = [execu...
```

[↑ Back to docs](test_table_py_docs.md)

### `threads`

```
            futures = [executor.submit(db_obj.drop_table(table_name, ConflictType.Ignore), i) for i in range(16)]
            # wait all threads finis...
```

[↑ Back to docs](test_table_py_docs.md)

### `time`

```
        target: create/drop same table in different thread to test conflict
        methods: create table at same time for 16 times
        expect: al...
```

[↑ Back to docs](test_table_py_docs.md)

### `times`

```
        target: create/drop same table in different thread to test conflict
        methods: create table at same time for 16 times
        expect: al...
```

[↑ Back to docs](test_table_py_docs.md)

### `trace_expected_exceptions`

```
from infinity.errors import ErrorCode
from common.utils import trace_expected_exceptions
import random
```

[↑ Back to docs](test_table_py_docs.md)

### `try`

```

        try:
            tb = db_obj.create_table("test_create_drop_table" + suffix, {"c1": {"type": "int"}}, ConflictType.Error)
```

[↑ Back to docs](test_table_py_docs.md)

### `type`

```
        for valid_option in common_values.create_valid_option:
            table_obj = db_obj.create_table("test_create_table_with_valid_options" + su...
```

[↑ Back to docs](test_table_py_docs.md)

### `types`

```

        for type in common_values.types_array:
            table_obj = db_obj.create_table("test_create_valid_type" + suffix, {"c1": {"type": type}},
```

[↑ Back to docs](test_table_py_docs.md)

### `types_array`

```

        for type in common_values.types_array:
            table_obj = db_obj.create_table("test_create_valid_type" + suffix, {"c1": {"type": type}},
```

[↑ Back to docs](test_table_py_docs.md)


## U

### `upper`

```

    def test_create_upper_table_name(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_table_py_docs.md)

### `uri`

```
    if http:
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
```

[↑ Back to docs](test_table_py_docs.md)

### `usefixtures`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_table_py_docs.md)

### `utils`

```
from infinity.errors import ErrorCode
from common.utils import trace_expected_exceptions
import random
```

[↑ Back to docs](test_table_py_docs.md)


## V

### `valid`

```
class TestInfinity:
    def test_create_table_with_valid_options(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_table_py_docs.md)

### `valid_name_array`

```

        for column_name in common_values.valid_name_array:
            table_obj = db_obj.create_table(table_name, {column_name: {"type": "int"}}, Co...
```

[↑ Back to docs](test_table_py_docs.md)

### `valid_option`

```
class TestInfinity:
    def test_create_table_with_valid_options(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_table_py_docs.md)

### `value`

```
import polars as pl
from common import common_values
from infinity.common import ConflictType, InfinityException
```

[↑ Back to docs](test_table_py_docs.md)

### `varchar`

```

    def _test_create_varchar_table(self, suffix):
        """
```

[↑ Back to docs](test_table_py_docs.md)

### `vector`

```
        table_obj = db_obj.create_table(table_name, {
            "c1": {"type": "vector,128,float"}}, ConflictType.Error)
        assert table_obj is...
```

[↑ Back to docs](test_table_py_docs.md)


## W

### `wait`

```
                       range(16)]
            # wait all processes finished
            concurrent.futures.wait(futures)
```

[↑ Back to docs](test_table_py_docs.md)

### `will`

```

        # create table with same column name, dictionary cannot have same keys, the later item will override the previous one,
        # so the colum...
```

[↑ Back to docs](test_table_py_docs.md)

### `with`

```
class TestInfinity:
    def test_create_table_with_valid_options(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_table_py_docs.md)


## Y

### `yield`

```
    request.cls.uri = uri
    yield
    request.cls.infinity_obj.disconnect()
```

[↑ Back to docs](test_table_py_docs.md)


## _

### `_test_create_drop_table`

```

    def _test_create_drop_table(self, suffix):
        """
```

[↑ Back to docs](test_table_py_docs.md)

### `_test_create_embedding_table`

```

    def _test_create_embedding_table(self, suffix):
        """
```

[↑ Back to docs](test_table_py_docs.md)

### `_test_create_tensor_table`

```

    def _test_create_tensor_table(self, suffix):
        """
```

[↑ Back to docs](test_table_py_docs.md)

### `_test_create_tensorarray_table`

```

    def _test_create_tensorarray_table(self, suffix):
        """
```

[↑ Back to docs](test_table_py_docs.md)

### `_test_create_varchar_table`

```

    def _test_create_varchar_table(self, suffix):
        """
```

[↑ Back to docs](test_table_py_docs.md)

### `_test_table`

```

    def _test_table(self, suffix):
        """
```

[↑ Back to docs](test_table_py_docs.md)

### `_test_table_with_different_column_types`

```

    def _test_table_with_different_column_types(self, suffix):
        """
```

[↑ Back to docs](test_table_py_docs.md)

### `_test_version`

```
    def test_table(self, suffix):
        # self.test_infinity_obj._test_version()
        self._test_table(suffix)
```

[↑ Back to docs](test_table_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
