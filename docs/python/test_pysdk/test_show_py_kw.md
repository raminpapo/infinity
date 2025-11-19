# Keywords Index: test_show.py

**Source:** `python/test_pysdk/test_show.py`
**Total Keywords:** 168

---


## A

### `abspath`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_show_py_docs.md)

### `and`

```
        for db_name in dbs.db_names:
            if (db_name.startswith("test_show_database") and db_name.endswith(suffix)) or db_name == "default_db"...
```

[↑ Back to docs](test_show_py_docs.md)

### `append`

```
            if (db_name.startswith("test_show_database") and db_name.endswith(suffix)) or db_name == "default_db":
                res_dbs.append(db_n...
```

[↑ Back to docs](test_show_py_docs.md)

### `args`

```
        assert e.type == InfinityException
        assert e.value.args[0] == ErrorCode.INVALID_TABLE_NAME or e.value.args[0] == ErrorCode.INVALID_IDEN...
```

[↑ Back to docs](test_show_py_docs.md)

### `assert`

```
            db = self.infinity_obj.create_database('test_show_database' + str(i) + suffix)
            assert db

```

[↑ Back to docs](test_show_py_docs.md)


## B

### `body`

```
            "test_show_table" + suffix,
            {"num": {"type": "integer"}, "body": {"type": "varchar"}, "vec": {"type": "vector,5,float"}},
    ...
```

[↑ Back to docs](test_show_py_docs.md)


## C

### `Config`

```
            ConflictType.Error)
        with pl.Config(fmt_str_lengths=1000):
            res = table_obj.show_columns()
```

[↑ Back to docs](test_show_py_docs.md)

### `ConflictType`

```
from common import common_values
from infinity.common import ConflictType, InfinityException
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_show_py_docs.md)

### `check`

```
            print(res)
            # check the polars dataframe
            expected_data = [
```

[↑ Back to docs](test_show_py_docs.md)

### `class`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_show_py_docs.md)

### `cls`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
    else:
```

[↑ Back to docs](test_show_py_docs.md)

### `column_count`

```
        assert res.table_name == "test_show_table" + suffix
        assert res.column_count == 3
        assert res.segment_count == 0
```

[↑ Back to docs](test_show_py_docs.md)

### `columns`

```

    def test_show_columns(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_show_py_docs.md)

### `comment`

```
            print(res)
            assert res.columns == ["name", "type", "default", "comment"]
            assert len(res) == 3
```

[↑ Back to docs](test_show_py_docs.md)

### `comment2`

```
                    "default": "default text",
                    "comment": "comment2",
                },
```

[↑ Back to docs](test_show_py_docs.md)

### `comment3`

```
                },
                "vec": {"type": "vector,5,float", "comment": "comment3"},
            },
```

[↑ Back to docs](test_show_py_docs.md)

### `common`

```
import infinity.index as index
from common import common_values
from infinity.common import ConflictType, InfinityException
```

[↑ Back to docs](test_show_py_docs.md)

### `common_values`

```
import infinity.index as index
from common import common_values
from infinity.common import ConflictType, InfinityException
```

[↑ Back to docs](test_show_py_docs.md)

### `config`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_show_py_docs.md)

### `connect`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity.connect(uri)
    request.cls.uri = uri
```

[↑ Back to docs](test_show_py_docs.md)

### `create_database`

```
        for i in range(db_count):
            db = self.infinity_obj.create_database('test_show_database' + str(i) + suffix)
            assert db
```

[↑ Back to docs](test_show_py_docs.md)

### `create_index`

```
        for i in range(10):
            res = table_obj.create_index("my_index_" + str(i),
                                         index.IndexInfo("c...
```

[↑ Back to docs](test_show_py_docs.md)

### `create_table`

```
        db_obj.drop_table("test_show_table" + suffix, ConflictType.Ignore)
        db_obj.create_table(
            "test_show_table" + suffix,
```

[↑ Back to docs](test_show_py_docs.md)

### `current_dir`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_show_py_docs.md)


## D

### `DataFrame`

```
        with pl.Config(fmt_str_lengths=1000):
            res: pl.DataFrame = table_obj.show_columns()
            print(res)
```

[↑ Back to docs](test_show_py_docs.md)

### `database_name`

```
        assert res.error_code == ErrorCode.OK
        assert res.database_name == "default_db"
        assert res.table_name == "test_show_table" + su...
```

[↑ Back to docs](test_show_py_docs.md)

### `dataframe`

```
            print(res)
            # check the polars dataframe
            expected_data = [
```

[↑ Back to docs](test_show_py_docs.md)

### `db_count`

```
    def test_show_databases(self, suffix):
        db_count = 100

```

[↑ Back to docs](test_show_py_docs.md)

### `db_name`

```
        res_dbs = []
        for db_name in dbs.db_names:
            if (db_name.startswith("test_show_database") and db_name.endswith(suffix)) or db...
```

[↑ Back to docs](test_show_py_docs.md)

### `db_names`

```
        res_dbs = []
        for db_name in dbs.db_names:
            if (db_name.startswith("test_show_database") and db_name.endswith(suffix)) or db...
```

[↑ Back to docs](test_show_py_docs.md)

### `db_obj`

```
    def test_show_table(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table("test_show_table" + suf...
```

[↑ Back to docs](test_show_py_docs.md)

### `dbs`

```

        dbs = self.infinity_obj.list_databases()
        res_dbs = []
```

[↑ Back to docs](test_show_py_docs.md)

### `def`

```
@pytest.fixture(scope="class")
def http(request):
    return request.config.getoption("--http")
```

[↑ Back to docs](test_show_py_docs.md)

### `default`

```
        for db_name in dbs.db_names:
            if (db_name.startswith("test_show_database") and db_name.endswith(suffix)) or db_name == "default_db"...
```

[↑ Back to docs](test_show_py_docs.md)

### `default_db`

```
        for db_name in dbs.db_names:
            if (db_name.startswith("test_show_database") and db_name.endswith(suffix)) or db_name == "default_db"...
```

[↑ Back to docs](test_show_py_docs.md)

### `dict`

```
    def test_show_global_variable(self, suffix):
        var: dict = self.infinity_obj.show_global_variable("profile")
        assert var["error_code"...
```

[↑ Back to docs](test_show_py_docs.md)

### `dirname`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_show_py_docs.md)

### `disconnect`

```
    yield
    request.cls.infinity_obj.disconnect()

```

[↑ Back to docs](test_show_py_docs.md)

### `drop_database`

```
        for i in range(db_count):
            self.infinity_obj.drop_database('test_show_database' + str(i) + suffix, ConflictType.Ignore)

```

[↑ Back to docs](test_show_py_docs.md)

### `drop_index`

```
        for i in range(10):
            res = table_obj.drop_index(
                "my_index_" + str(i), ConflictType.Error)
```

[↑ Back to docs](test_show_py_docs.md)

### `drop_table`

```
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table("test_show_table" + suffix, ConflictType.Ignore)
        db_ob...
```

[↑ Back to docs](test_show_py_docs.md)


## E

### `Embedding`

```
                    "name": "vec",
                    "type": "Embedding(float,5)",
                    "default": "Null",
```

[↑ Back to docs](test_show_py_docs.md)

### `Error`

```
from infinity.common import ConflictType, InfinityException
from infinity.errors import ErrorCode
import infinity
```

[↑ Back to docs](test_show_py_docs.md)

### `ErrorCode`

```
from infinity.common import ConflictType, InfinityException
from infinity.errors import ErrorCode
import infinity
```

[↑ Back to docs](test_show_py_docs.md)

### `Exception`

```
from common import common_values
from infinity.common import ConflictType, InfinityException
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_show_py_docs.md)

### `ef_construction`

```
                                                             "m": "16",
                                                             "ef_construction"...
```

[↑ Back to docs](test_show_py_docs.md)

### `else`

```
        request.cls.infinity_obj = infinity_http()
    else:
        uri = common_values.TEST_LOCAL_HOST
```

[↑ Back to docs](test_show_py_docs.md)

### `endswith`

```
        for db_name in dbs.db_names:
            if (db_name.startswith("test_show_database") and db_name.endswith(suffix)) or db_name == "default_db"...
```

[↑ Back to docs](test_show_py_docs.md)

### `equals`

```
            print(expected_df)
            assert res.equals(expected_df)

```

[↑ Back to docs](test_show_py_docs.md)

### `error_code`

```
            res = self.infinity_obj.drop_database('test_show_database' + str(i) + suffix, ConflictType.Error)
            assert res.error_code == Err...
```

[↑ Back to docs](test_show_py_docs.md)

### `errors`

```
from infinity.common import ConflictType, InfinityException
from infinity.errors import ErrorCode
import infinity
```

[↑ Back to docs](test_show_py_docs.md)

### `except`

```
            var = self.infinity_obj.show_global_variable("invalid_variable")
        except Exception as e:
            assert e.error_code == ErrorCo...
```

[↑ Back to docs](test_show_py_docs.md)

### `exception`

```
        else:
            raise Exception("Should raise exception")
```

[↑ Back to docs](test_show_py_docs.md)

### `expected_data`

```
            # check the polars dataframe
            expected_data = [
                {"name": "num", "type": "Integer", "default": "0", "comment": "...
```

[↑ Back to docs](test_show_py_docs.md)

### `expected_df`

```
            ]
            expected_df = pl.DataFrame(expected_data)
            print(expected_df)
```

[↑ Back to docs](test_show_py_docs.md)


## F

### `fixture`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_show_py_docs.md)

### `float`

```
            "test_show_table" + suffix,
            {"num": {"type": "integer"}, "body": {"type": "varchar"}, "vec": {"type": "vector,5,float"}},
    ...
```

[↑ Back to docs](test_show_py_docs.md)

### `fmt_str_lengths`

```
            ConflictType.Error)
        with pl.Config(fmt_str_lengths=1000):
            res = table_obj.show_columns()
```

[↑ Back to docs](test_show_py_docs.md)

### `for`

```

        for i in range(db_count):
            self.infinity_obj.drop_database('test_show_database' + str(i) + suffix, ConflictType.Ignore)
```

[↑ Back to docs](test_show_py_docs.md)

### `from`

```
import infinity.index as index
from common import common_values
from infinity.common import ConflictType, InfinityException
```

[↑ Back to docs](test_show_py_docs.md)


## G

### `get_database`

```
    def test_show_table(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table("test_show_table" + suf...
```

[↑ Back to docs](test_show_py_docs.md)

### `getoption`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_show_py_docs.md)


## H

### `HNSW`

```
            assert res.error_code == ErrorCode.OK
            assert res.index_type == "HNSW"

```

[↑ Back to docs](test_show_py_docs.md)

### `Hnsw`

```
                                         index.IndexInfo("c1",
                                                         index.IndexType.Hnsw,
        ...
```

[↑ Back to docs](test_show_py_docs.md)

### `http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http

```

[↑ Back to docs](test_show_py_docs.md)


## I

### `INDEX_NOT_EXIST`

```
        assert e.type == InfinityException
        assert e.value.args[0] == ErrorCode.INVALID_INDEX_NAME or e.value.args[0] == ErrorCode.INDEX_NOT_EX...
```

[↑ Back to docs](test_show_py_docs.md)

### `INVALID_IDENTIFIER_NAME`

```
        assert e.type == InfinityException
        assert e.value.args[0] == ErrorCode.INVALID_TABLE_NAME or e.value.args[0] == ErrorCode.INVALID_IDEN...
```

[↑ Back to docs](test_show_py_docs.md)

### `INVALID_INDEX_NAME`

```
        assert e.type == InfinityException
        assert e.value.args[0] == ErrorCode.INVALID_INDEX_NAME or e.value.args[0] == ErrorCode.INDEX_NOT_EX...
```

[↑ Back to docs](test_show_py_docs.md)

### `INVALID_TABLE_NAME`

```
        assert e.type == InfinityException
        assert e.value.args[0] == ErrorCode.INVALID_TABLE_NAME or e.value.args[0] == ErrorCode.INVALID_IDEN...
```

[↑ Back to docs](test_show_py_docs.md)

### `Ignore`

```
        for i in range(db_count):
            self.infinity_obj.drop_database('test_show_database' + str(i) + suffix, ConflictType.Ignore)

```

[↑ Back to docs](test_show_py_docs.md)

### `IndexInfo`

```
            res = table_obj.create_index("my_index_" + str(i),
                                         index.IndexInfo("c1",
                        ...
```

[↑ Back to docs](test_show_py_docs.md)

### `IndexType`

```
                                         index.IndexInfo("c1",
                                                         index.IndexType.Hnsw,
        ...
```

[↑ Back to docs](test_show_py_docs.md)

### `InfinityException`

```
from common import common_values
from infinity.common import ConflictType, InfinityException
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_show_py_docs.md)

### `Integer`

```
            assert res["name"][0] == "num"
            assert res["type"][0] == "Integer"
            assert res["default"][0] == "Null"
```

[↑ Back to docs](test_show_py_docs.md)

### `Invalid`

```

    @pytest.mark.parametrize("table_name", [pytest.param("Invalid name"),
                                            pytest.param(1),
```

[↑ Back to docs](test_show_py_docs.md)

### `import`

```
import importlib
import sys
```

[↑ Back to docs](test_show_py_docs.md)

### `importlib`

```
import importlib
import sys
```

[↑ Back to docs](test_show_py_docs.md)

### `index`

```
import polars as pl
import infinity.index as index
from common import common_values
```

[↑ Back to docs](test_show_py_docs.md)

### `index_name`

```

    @pytest.mark.parametrize("index_name", [pytest.param("Invalid name"),
                                            pytest.param("not_exist_name"),
```

[↑ Back to docs](test_show_py_docs.md)

### `index_names`

```
        assert res.error_code == ErrorCode.OK
        assert res.index_names == ["my_index_" + str(i) for i in range(10)]

```

[↑ Back to docs](test_show_py_docs.md)

### `index_type`

```
            assert res.error_code == ErrorCode.OK
            assert res.index_type == "HNSW"

```

[↑ Back to docs](test_show_py_docs.md)

### `infinity`

```
import polars as pl
import infinity.index as index
from common import common_values
```

[↑ Back to docs](test_show_py_docs.md)

### `infinity_http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http

```

[↑ Back to docs](test_show_py_docs.md)

### `infinity_obj`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
    else:
```

[↑ Back to docs](test_show_py_docs.md)

### `insert`

```
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http
```

[↑ Back to docs](test_show_py_docs.md)

### `int`

```
            "test_show_table" + suffix,
            {"num": {"type": "integer"}, "body": {"type": "varchar"}, "vec": {"type": "vector,5,float"}},
    ...
```

[↑ Back to docs](test_show_py_docs.md)

### `integer`

```
            "test_show_table" + suffix,
            {"num": {"type": "integer"}, "body": {"type": "varchar"}, "vec": {"type": "vector,5,float"}},
    ...
```

[↑ Back to docs](test_show_py_docs.md)

### `invalid_variable`

```
        try:
            var = self.infinity_obj.show_global_variable("invalid_variable")
        except Exception as e:
```

[↑ Back to docs](test_show_py_docs.md)


## L

### `len`

```
                res_dbs.append(db_name)
        assert len(res_dbs) == (db_count + 1)
        res_dbs.sort()
```

[↑ Back to docs](test_show_py_docs.md)

### `list_databases`

```

        dbs = self.infinity_obj.list_databases()
        res_dbs = []
```

[↑ Back to docs](test_show_py_docs.md)

### `list_indexes`

```

        res = table_obj.list_indexes()
        assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_show_py_docs.md)


## M

### `mark`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_show_py_docs.md)

### `metric`

```
                                                             "ef_construction": "50",
                                                             "me...
```

[↑ Back to docs](test_show_py_docs.md)

### `my_index`

```
        for i in range(10):
            res = table_obj.create_index("my_index_" + str(i),
                                         index.IndexInfo("c...
```

[↑ Back to docs](test_show_py_docs.md)

### `my_index_`

```
        for i in range(10):
            res = table_obj.create_index("my_index_" + str(i),
                                         index.IndexInfo("c...
```

[↑ Back to docs](test_show_py_docs.md)


## N

### `NO_SUCH_SYSTEM_VAR`

```
        except Exception as e:
            assert e.error_code == ErrorCode.NO_SUCH_SYSTEM_VAR
        else:
```

[↑ Back to docs](test_show_py_docs.md)

### `None`

```
            {"c1": {"type": "vector,1024,float"}}, ConflictType.Error)
        assert table_obj is not None
        for i in range(10):
```

[↑ Back to docs](test_show_py_docs.md)

### `Null`

```
            assert res["type"][0] == "Integer"
            assert res["default"][0] == "Null"
            assert res["comment"][0] == ""
```

[↑ Back to docs](test_show_py_docs.md)

### `name`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_show_py_docs.md)

### `not`

```
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
```

[↑ Back to docs](test_show_py_docs.md)

### `not_exist_name`

```

    @pytest.mark.parametrize("table_name", [pytest.param("not_exist_name")])
    def test_show_not_exist_table(self, table_name, suffix):
```

[↑ Back to docs](test_show_py_docs.md)

### `num`

```
            "test_show_table" + suffix,
            {"num": {"type": "integer"}, "body": {"type": "varchar"}, "vec": {"type": "vector,5,float"}},
    ...
```

[↑ Back to docs](test_show_py_docs.md)


## P

### `param`

```

    @pytest.mark.parametrize("table_name", [pytest.param("Invalid name"),
                                            pytest.param(1),
```

[↑ Back to docs](test_show_py_docs.md)

### `parametrize`

```

    @pytest.mark.parametrize("table_name", [pytest.param("Invalid name"),
                                            pytest.param(1),
```

[↑ Back to docs](test_show_py_docs.md)

### `parent_dir`

```
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
```

[↑ Back to docs](test_show_py_docs.md)

### `path`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_show_py_docs.md)

### `polars`

```
import pytest
import polars as pl
import infinity.index as index
```

[↑ Back to docs](test_show_py_docs.md)

### `print`

```
            res = table_obj.show_columns()
            print(res)
            assert res.columns == ["name", "type", "default", "comment"]
```

[↑ Back to docs](test_show_py_docs.md)

### `profile`

```
    def test_show_global_variable(self, suffix):
        var: dict = self.infinity_obj.show_global_variable("profile")
        assert var["error_code"...
```

[↑ Back to docs](test_show_py_docs.md)

### `pytest`

```
import os
import pytest
import polars as pl
```

[↑ Back to docs](test_show_py_docs.md)


## R

### `raise`

```

        with pytest.raises(InfinityException) as e:
            db_obj.show_table(table_name)
```

[↑ Back to docs](test_show_py_docs.md)

### `raises`

```

        with pytest.raises(InfinityException) as e:
            db_obj.show_table(table_name)
```

[↑ Back to docs](test_show_py_docs.md)

### `range`

```

        for i in range(db_count):
            self.infinity_obj.drop_database('test_show_database' + str(i) + suffix, ConflictType.Ignore)
```

[↑ Back to docs](test_show_py_docs.md)

### `request`

```
@pytest.fixture(scope="class")
def http(request):
    return request.config.getoption("--http")
```

[↑ Back to docs](test_show_py_docs.md)

### `res`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_show_py_docs.md)

### `res_dbs`

```
        dbs = self.infinity_obj.list_databases()
        res_dbs = []
        for db_name in dbs.db_names:
```

[↑ Back to docs](test_show_py_docs.md)

### `result_cache`

```

        var = self.infinity_obj.show_global_variable("result_cache")
        assert var["error_code"] == ErrorCode.OK
```

[↑ Back to docs](test_show_py_docs.md)

### `return`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_show_py_docs.md)


## S

### `Should`

```
        else:
            raise Exception("Should raise exception")
```

[↑ Back to docs](test_show_py_docs.md)

### `scope`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_show_py_docs.md)

### `segment_count`

```
        assert res.column_count == 3
        assert res.segment_count == 0

```

[↑ Back to docs](test_show_py_docs.md)

### `self`

```
class TestInfinity:
    def test_show_databases(self, suffix):
        db_count = 100
```

[↑ Back to docs](test_show_py_docs.md)

### `setup_class`

```
@pytest.fixture(scope="class")
def setup_class(request, http):
    if http:
```

[↑ Back to docs](test_show_py_docs.md)

### `show_columns`

```

    def test_show_columns(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_show_py_docs.md)

### `show_current_node`

```

    def test_show_current_node(self, suffix):
        res = self.infinity_obj.show_current_node()
```

[↑ Back to docs](test_show_py_docs.md)

### `show_global_variable`

```
    @pytest.mark.usefixtures("skip_if_remote_infinity")
    def test_show_global_variable(self, suffix):
        var: dict = self.infinity_obj.show_gl...
```

[↑ Back to docs](test_show_py_docs.md)

### `show_index`

```

    def test_show_index(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_show_py_docs.md)

### `show_table`

```

    def test_show_table(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_show_py_docs.md)

### `skip_if_remote_infinity`

```

    @pytest.mark.usefixtures("skip_if_remote_infinity")
    def test_show_global_variable(self, suffix):
```

[↑ Back to docs](test_show_py_docs.md)

### `slow`

```

    @pytest.mark.slow
    def test_show_big_databases(self, suffix):
```

[↑ Back to docs](test_show_py_docs.md)

### `sort`

```
        assert len(res_dbs) == (db_count + 1)
        res_dbs.sort()
        assert res_dbs[0] == "default_db"
```

[↑ Back to docs](test_show_py_docs.md)

### `startswith`

```
        for db_name in dbs.db_names:
            if (db_name.startswith("test_show_database") and db_name.endswith(suffix)) or db_name == "default_db"...
```

[↑ Back to docs](test_show_py_docs.md)

### `str`

```
        for i in range(db_count):
            self.infinity_obj.drop_database('test_show_database' + str(i) + suffix, ConflictType.Ignore)

```

[↑ Back to docs](test_show_py_docs.md)

### `suffix`

```
@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
class TestInfinity:
```

[↑ Back to docs](test_show_py_docs.md)

### `sys`

```
import importlib
import sys
import os
```

[↑ Back to docs](test_show_py_docs.md)


## T

### `TABLE_NOT_EXIST`

```
        assert e.type == InfinityException
        assert e.value.args[0] == ErrorCode.TABLE_NOT_EXIST

```

[↑ Back to docs](test_show_py_docs.md)

### `TEST_LOCAL_HOST`

```
    if http:
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
```

[↑ Back to docs](test_show_py_docs.md)

### `TestInfinity`

```
@pytest.mark.usefixtures("suffix")
class TestInfinity:
    def test_show_databases(self, suffix):
```

[↑ Back to docs](test_show_py_docs.md)

### `True`

```
                                            pytest.param(1.1),
                                            pytest.param(True),
                       ...
```

[↑ Back to docs](test_show_py_docs.md)

### `table_name`

```
        assert res.database_name == "default_db"
        assert res.table_name == "test_show_table" + suffix
        assert res.column_count == 3
```

[↑ Back to docs](test_show_py_docs.md)

### `table_obj`

```
        db_obj.drop_table("test_show_index" + suffix, ConflictType.Ignore)
        table_obj = db_obj.create_table(
            "test_show_index" + su...
```

[↑ Back to docs](test_show_py_docs.md)

### `test_list_index`

```

    def test_list_index(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_show_py_docs.md)

### `test_show_big_databases`

```
    @pytest.mark.slow
    def test_show_big_databases(self, suffix):
        db_count = 10000
```

[↑ Back to docs](test_show_py_docs.md)

### `test_show_columns`

```

    def test_show_columns(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_show_py_docs.md)

### `test_show_columns_with_comment`

```

    def test_show_columns_with_comment(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_show_py_docs.md)

### `test_show_current_node`

```

    def test_show_current_node(self, suffix):
        res = self.infinity_obj.show_current_node()
```

[↑ Back to docs](test_show_py_docs.md)

### `test_show_database`

```
class TestInfinity:
    def test_show_databases(self, suffix):
        db_count = 100
```

[↑ Back to docs](test_show_py_docs.md)

### `test_show_databases`

```
class TestInfinity:
    def test_show_databases(self, suffix):
        db_count = 100
```

[↑ Back to docs](test_show_py_docs.md)

### `test_show_global_variable`

```
    @pytest.mark.usefixtures("skip_if_remote_infinity")
    def test_show_global_variable(self, suffix):
        var: dict = self.infinity_obj.show_gl...
```

[↑ Back to docs](test_show_py_docs.md)

### `test_show_index`

```

    def test_show_index(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_show_py_docs.md)

### `test_show_invalid_name_index`

```
                                            ])
    def test_show_invalid_name_index(self, index_name, suffix):
        db_obj = self.infinity_obj.get_...
```

[↑ Back to docs](test_show_py_docs.md)

### `test_show_invalid_table`

```
                                            ])
    def test_show_invalid_table(self, table_name, suffix):
        db_obj = self.infinity_obj.get_datab...
```

[↑ Back to docs](test_show_py_docs.md)

### `test_show_not_exist_table`

```
    @pytest.mark.parametrize("table_name", [pytest.param("not_exist_name")])
    def test_show_not_exist_table(self, table_name, suffix):
        db_o...
```

[↑ Back to docs](test_show_py_docs.md)

### `test_show_table`

```

    def test_show_table(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_show_py_docs.md)

### `text`

```
                    "type": "varchar",
                    "default": "default text",
                    "comment": "comment2",
```

[↑ Back to docs](test_show_py_docs.md)

### `the`

```
            print(res)
            # check the polars dataframe
            expected_data = [
```

[↑ Back to docs](test_show_py_docs.md)

### `try`

```

        try:
            var = self.infinity_obj.show_global_variable("invalid_variable")
```

[↑ Back to docs](test_show_py_docs.md)

### `type`

```
            "test_show_table" + suffix,
            {"num": {"type": "integer"}, "body": {"type": "varchar"}, "vec": {"type": "vector,5,float"}},
    ...
```

[↑ Back to docs](test_show_py_docs.md)


## U

### `uri`

```
    if http:
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
```

[↑ Back to docs](test_show_py_docs.md)

### `usefixtures`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_show_py_docs.md)


## V

### `Varchar`

```
                    "name": "body",
                    "type": "Varchar",
                    "default": "default text",
```

[↑ Back to docs](test_show_py_docs.md)

### `value`

```
import infinity.index as index
from common import common_values
from infinity.common import ConflictType, InfinityException
```

[↑ Back to docs](test_show_py_docs.md)

### `var`

```
            "test_show_table" + suffix,
            {"num": {"type": "integer"}, "body": {"type": "varchar"}, "vec": {"type": "vector,5,float"}},
    ...
```

[↑ Back to docs](test_show_py_docs.md)

### `varchar`

```
            "test_show_table" + suffix,
            {"num": {"type": "integer"}, "body": {"type": "varchar"}, "vec": {"type": "vector,5,float"}},
    ...
```

[↑ Back to docs](test_show_py_docs.md)

### `vec`

```
            "test_show_table" + suffix,
            {"num": {"type": "integer"}, "body": {"type": "varchar"}, "vec": {"type": "vector,5,float"}},
    ...
```

[↑ Back to docs](test_show_py_docs.md)

### `vector`

```
            "test_show_table" + suffix,
            {"num": {"type": "integer"}, "body": {"type": "varchar"}, "vec": {"type": "vector,5,float"}},
    ...
```

[↑ Back to docs](test_show_py_docs.md)


## W

### `with`

```
        for db_name in dbs.db_names:
            if (db_name.startswith("test_show_database") and db_name.endswith(suffix)) or db_name == "default_db"...
```

[↑ Back to docs](test_show_py_docs.md)


## Y

### `yield`

```
    request.cls.uri = uri
    yield
    request.cls.infinity_obj.disconnect()
```

[↑ Back to docs](test_show_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
