# Keywords Index: test_py_import.py

**Source:** `python/test_pysdk/test_py_import.py`
**Total Keywords:** 203

---


## A

### `abspath`

```
from common.utils import generate_big_int_csv, copy_data, generate_big_rows_csv, generate_big_columns_csv, generate_fvecs, generate_commas_enwiki
curr...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `all`

```
        method: connect server, create table, import data, search, drop table, disconnect
        expect: all operations successfully
        """
```

[↑ Back to docs](test_py_import_py_docs.md)

### `and`

```
        res, extra_result = table_obj.output(["count(*)"]).to_pl()
        assert res.height == 1 and res.width == 1 and res.item(0, 0) == data_size
 ...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `args`

```
            assert e.type == InfinityException
            assert e.value.args[0] == types[1]
            db_obj.drop_table("test_csv_with_different_d...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `assert`

```
        db_obj = self.infinity_obj.get_database("default_db")
        assert db_obj

```

[↑ Back to docs](test_py_import_py_docs.md)


## B

### `blankspace`

```

    @pytest.mark.parametrize("delimiter", [["blankspace", " "],
                                           ["commas", ","],
```

[↑ Back to docs](test_py_import_py_docs.md)

### `bool`

```
        "varchar",
        ("bool", ErrorCode.PARSER_ERROR)
    ])
```

[↑ Back to docs](test_py_import_py_docs.md)


## C

### `COLUMN_COUNT_MISMATCH`

```
        assert e.type == InfinityException
        assert e.value.args[0] == ErrorCode.COLUMN_COUNT_MISMATCH or e.value.args[0] == ErrorCode.IMPORT_FI...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `ConflictType`

```
from infinity.errors import ErrorCode
from infinity.common import ConflictType, InfinityException

```

[↑ Back to docs](test_py_import_py_docs.md)

### `check_data`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "embedding_int_dim3.csv",
                                             "data_dir": common_v...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `class`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_py_import_py_docs.md)

### `cls`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
    else:
```

[↑ Back to docs](test_py_import_py_docs.md)

### `columns`

```

from common.utils import generate_big_int_csv, copy_data, generate_big_rows_csv, generate_big_columns_csv, generate_fvecs, generate_commas_enwiki
cur...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `commas`

```

from common.utils import generate_big_int_csv, copy_data, generate_big_rows_csv, generate_big_columns_csv, generate_fvecs, generate_commas_enwiki
cur...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `common`

```
import pytest
from common import common_values
import infinity
```

[↑ Back to docs](test_py_import_py_docs.md)

### `common_values`

```
import pytest
from common import common_values
import infinity
```

[↑ Back to docs](test_py_import_py_docs.md)

### `config`

```
def http(request):
    return request.config.getoption("--http")
@pytest.fixture(scope="class")
```

[↑ Back to docs](test_py_import_py_docs.md)

### `connect`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity.connect(uri)
    request.cls.uri = uri
```

[↑ Back to docs](test_py_import_py_docs.md)

### `constraints`

```
                "type": "vector, 3, float",
                "constraints": ["primary key"],
                "default": [1.0, 2.0, 3.0],
```

[↑ Back to docs](test_py_import_py_docs.md)

### `copy_data`

```

from common.utils import generate_big_int_csv, copy_data, generate_big_rows_csv, generate_big_columns_csv, generate_fvecs, generate_commas_enwiki
cur...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `count`

```
        with open(test_csv_dir, 'r') as file:
            row_count = sum(1 for line in file)

```

[↑ Back to docs](test_py_import_py_docs.md)

### `create`

```
        target: test import data to remote server
        method: connect server, create table, import data, search, drop table, disconnect
        ex...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `create_table`

```
        db_obj.drop_table("test_import"+suffix, ConflictType.Ignore)
        table_obj = db_obj.create_table(
            "test_import"+suffix, {"c1":...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `csv`

```

from common.utils import generate_big_int_csv, copy_data, generate_big_rows_csv, generate_big_columns_csv, generate_fvecs, generate_commas_enwiki
cur...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `current_dir`

```
from common.utils import generate_big_int_csv, copy_data, generate_big_rows_csv, generate_big_columns_csv, generate_fvecs, generate_commas_enwiki
curr...
```

[↑ Back to docs](test_py_import_py_docs.md)


## D

### `data`

```

from common.utils import generate_big_int_csv, copy_data, generate_big_rows_csv, generate_big_columns_csv, generate_fvecs, generate_commas_enwiki
cur...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `data_dir`

```
    @pytest.mark.parametrize("check_data", [{"file_name": "embedding_int_dim3.csv",
                                             "data_dir": common_va...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `data_size`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    @pytest.mark.parametrize("data_size", [1, 81...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `db_obj`

```

        db_obj = self.infinity_obj.get_database("default_db")
        assert db_obj
```

[↑ Back to docs](test_py_import_py_docs.md)

### `def`

```
@pytest.fixture(scope="class")
def http(request):
    return request.config.getoption("--http")
```

[↑ Back to docs](test_py_import_py_docs.md)

### `default`

```

        db_obj = self.infinity_obj.get_database("default_db")
        assert db_obj
```

[↑ Back to docs](test_py_import_py_docs.md)

### `default_db`

```

        db_obj = self.infinity_obj.get_database("default_db")
        assert db_obj
```

[↑ Back to docs](test_py_import_py_docs.md)

### `delimiter`

```

    @pytest.mark.parametrize("delimiter", [["blankspace", " "],
                                           ["commas", ","],
```

[↑ Back to docs](test_py_import_py_docs.md)

### `dirname`

```
from common.utils import generate_big_int_csv, copy_data, generate_big_rows_csv, generate_big_columns_csv, generate_fvecs, generate_commas_enwiki
curr...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `disconnect`

```
    yield
    request.cls.infinity_obj.disconnect()

```

[↑ Back to docs](test_py_import_py_docs.md)

### `double`

```
        "int", "int8", "int16", "int32", "int64", "integer",
        "float", "float32", "double", "float64",
        "varchar",
```

[↑ Back to docs](test_py_import_py_docs.md)

### `drop`

```
        target: test import data to remote server
        method: connect server, create table, import data, search, drop table, disconnect
        ex...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `drop_table`

```
            copy_data("embedding_int_dim3.csv")
        db_obj.drop_table("test_import"+suffix, ConflictType.Ignore)
        table_obj = db_obj.create...
```

[↑ Back to docs](test_py_import_py_docs.md)


## E

### `Error`

```
import infinity
from infinity.errors import ErrorCode
from infinity.common import ConflictType, InfinityException
```

[↑ Back to docs](test_py_import_py_docs.md)

### `ErrorCode`

```
import infinity
from infinity.errors import ErrorCode
from infinity.common import ConflictType, InfinityException
```

[↑ Back to docs](test_py_import_py_docs.md)

### `Exception`

```
from infinity.errors import ErrorCode
from infinity.common import ConflictType, InfinityException

```

[↑ Back to docs](test_py_import_py_docs.md)

### `else`

```
        request.cls.infinity_obj = infinity_http()
    else:
        uri = common_values.TEST_LOCAL_HOST
```

[↑ Back to docs](test_py_import_py_docs.md)

### `embedding_int_dim3`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "embedding_int_dim3.csv",
                                             "data_dir": common_v...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `error_code`

```
        res = table_obj.import_data(test_csv_dir)
        assert res.error_code == ErrorCode.OK

```

[↑ Back to docs](test_py_import_py_docs.md)

### `errors`

```
import infinity
from infinity.errors import ErrorCode
from infinity.common import ConflictType, InfinityException
```

[↑ Back to docs](test_py_import_py_docs.md)

### `exists`

```
        test_csv_dir = common_values.TEST_TMP_DIR + "embedding_int_dim3.csv"
        assert os.path.exists(test_csv_dir)

```

[↑ Back to docs](test_py_import_py_docs.md)

### `expect`

```
        method: connect server, create table, import data, search, drop table, disconnect
        expect: all operations successfully
        """
```

[↑ Back to docs](test_py_import_py_docs.md)

### `extra_result`

```
        # search
        res, extra_result = table_obj.output(["c1"]).filter("c1 > 1").to_df()
        print(res)
```

[↑ Back to docs](test_py_import_py_docs.md)


## F

### `False`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    @pytest.mark.parametrize("has_header", [True...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `file`

```
from common.utils import generate_big_int_csv, copy_data, generate_big_rows_csv, generate_big_columns_csv, generate_fvecs, generate_commas_enwiki
curr...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `file_format`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    @pytest.mark.parametrize("file_format", ["cs...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `file_name`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "embedding_int_dim3.csv",
                                             "data_dir": common_v...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `file_type`

```
                                            {"c1": {"type": "vector,128,float"}}, ConflictType.Error)
            table_obj.import_data(common_values....
```

[↑ Back to docs](test_py_import_py_docs.md)

### `filter`

```
        # search
        res, extra_result = table_obj.output(["c1"]).filter("c1 > 1").to_df()
        print(res)
```

[↑ Back to docs](test_py_import_py_docs.md)

### `fixture`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_py_import_py_docs.md)

### `float`

```
            table_obj = db_obj.create_table("test_import_different_file_format_data"+suffix,
                                            {"c1": {"type...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `float32`

```
        "int", "int8", "int16", "int32", "int64", "integer",
        "float", "float32", "double", "float64",
        "varchar",
```

[↑ Back to docs](test_py_import_py_docs.md)

### `float64`

```
        "int", "int8", "int16", "int32", "int64", "integer",
        "float", "float32", "double", "float64",
        "varchar",
```

[↑ Back to docs](test_py_import_py_docs.md)

### `for`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    @pytest.mark.parametrize("file_format", ["cs...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `from`

```
import pytest
from common import common_values
import infinity
```

[↑ Back to docs](test_py_import_py_docs.md)

### `fvecs`

```

from common.utils import generate_big_int_csv, copy_data, generate_big_rows_csv, generate_big_columns_csv, generate_fvecs, generate_commas_enwiki
cur...
```

[↑ Back to docs](test_py_import_py_docs.md)


## G

### `generate_big_columns_csv`

```

from common.utils import generate_big_int_csv, copy_data, generate_big_rows_csv, generate_big_columns_csv, generate_fvecs, generate_commas_enwiki
cur...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `generate_big_int_csv`

```

from common.utils import generate_big_int_csv, copy_data, generate_big_rows_csv, generate_big_columns_csv, generate_fvecs, generate_commas_enwiki
cur...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `generate_big_rows_csv`

```

from common.utils import generate_big_int_csv, copy_data, generate_big_rows_csv, generate_big_columns_csv, generate_fvecs, generate_commas_enwiki
cur...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `generate_commas_enwiki`

```

from common.utils import generate_big_int_csv, copy_data, generate_big_rows_csv, generate_big_columns_csv, generate_fvecs, generate_commas_enwiki
cur...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `generate_fvecs`

```

from common.utils import generate_big_int_csv, copy_data, generate_big_rows_csv, generate_big_columns_csv, generate_fvecs, generate_commas_enwiki
cur...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `get_database`

```

        db_obj = self.infinity_obj.get_database("default_db")
        assert db_obj
```

[↑ Back to docs](test_py_import_py_docs.md)

### `getcwd`

```
            table_obj.import_data(
                os.getcwd() + common_values.TEST_DATA_DIR + file_format + "/pysdk_test." + file_format,
           ...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `getoption`

```
def http(request):
    return request.config.getoption("--http")
@pytest.fixture(scope="class")
```

[↑ Back to docs](test_py_import_py_docs.md)


## H

### `has_header`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    @pytest.mark.parametrize("has_header", [True...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `header`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    @pytest.mark.parametrize("has_header", [True...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `height`

```
        res, extra_result = table_obj.output(["count(*)"]).to_pl()
        assert res.height == 1 and res.width == 1 and res.item(0, 0) == data_size
 ...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http

```

[↑ Back to docs](test_py_import_py_docs.md)


## I

### `IMPORT_FILE_FORMAT_ERROR`

```
        assert e.type == InfinityException
        assert e.value.args[0] == ErrorCode.IMPORT_FILE_FORMAT_ERROR

```

[↑ Back to docs](test_py_import_py_docs.md)

### `Ignore`

```
            copy_data("embedding_int_dim3.csv")
        db_obj.drop_table("test_import"+suffix, ConflictType.Ignore)
        table_obj = db_obj.create...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `InfinityException`

```
from infinity.errors import ErrorCode
from infinity.common import ConflictType, InfinityException

```

[↑ Back to docs](test_py_import_py_docs.md)

### `import`

```
import importlib
import sys
```

[↑ Back to docs](test_py_import_py_docs.md)

### `import_data`

```

        res = table_obj.import_data(test_csv_dir)
        assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_py_import_py_docs.md)

### `import_options`

```
            table_obj.import_data(common_values.TEST_TMP_DIR + "pysdk_test_" + delimiter[0] + ".csv",
                                  import_options...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `importlib`

```
import importlib
import sys
```

[↑ Back to docs](test_py_import_py_docs.md)

### `indirect`

```
    @pytest.mark.parametrize("check_data", [{"file_name": "embedding_int_dim3.csv",
                                             "data_dir": common_va...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `infinity`

```
from common import common_values
import infinity
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_py_import_py_docs.md)

### `infinity_http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http

```

[↑ Back to docs](test_py_import_py_docs.md)

### `infinity_obj`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
    else:
```

[↑ Back to docs](test_py_import_py_docs.md)

### `insert`

```
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http
```

[↑ Back to docs](test_py_import_py_docs.md)

### `int`

```

from common.utils import generate_big_int_csv, copy_data, generate_big_rows_csv, generate_big_columns_csv, generate_fvecs, generate_commas_enwiki
cur...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `int16`

```
    @pytest.mark.parametrize("types", [
        "int", "int8", "int16", "int32", "int64", "integer",
        "float", "float32", "double", "float64",
```

[↑ Back to docs](test_py_import_py_docs.md)

### `int32`

```
    @pytest.mark.parametrize("types", [
        "int", "int8", "int16", "int32", "int64", "integer",
        "float", "float32", "double", "float64",
```

[↑ Back to docs](test_py_import_py_docs.md)

### `int64`

```
    @pytest.mark.parametrize("types", [
        "int", "int8", "int16", "int32", "int64", "integer",
        "float", "float32", "double", "float64",
```

[↑ Back to docs](test_py_import_py_docs.md)

### `int8`

```
    @pytest.mark.parametrize("types", [
        "int", "int8", "int16", "int32", "int64", "integer",
        "float", "float32", "double", "float64",
```

[↑ Back to docs](test_py_import_py_docs.md)

### `integer`

```
    @pytest.mark.parametrize("types", [
        "int", "int8", "int16", "int32", "int64", "integer",
        "float", "float32", "double", "float64",
```

[↑ Back to docs](test_py_import_py_docs.md)

### `isinstance`

```
        db_obj.drop_table("test_csv_with_different_delimiter"+suffix, ConflictType.Ignore)
        if not isinstance(types, tuple):
            table_...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `item`

```
        res, extra_result = table_obj.output(["count(*)"]).to_pl()
        assert res.height == 1 and res.width == 1 and res.item(0, 0) == data_size
 ...
```

[↑ Back to docs](test_py_import_py_docs.md)


## J

### `json`

```
    @pytest.mark.parametrize("file_format", ["csv",
                                             "json",
                                             ...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `jsonl`

```
                                             "json",
                                             "jsonl",
                                           ...
```

[↑ Back to docs](test_py_import_py_docs.md)


## K

### `key`

```
                "type": "vector, 3, float",
                "constraints": ["primary key"],
                "default": [1.0, 2.0, 3.0],
```

[↑ Back to docs](test_py_import_py_docs.md)


## L

### `len`

```
        assert res.height == 1 and res.width == 1 and res.item(0, 0) == 1024 * 8192
        assert len(table_obj.show_segments()) == 1
        assert ...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `line`

```
        with open(test_csv_dir, 'r') as file:
            row_count = sum(1 for line in file)

```

[↑ Back to docs](test_py_import_py_docs.md)


## M

### `mark`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_py_import_py_docs.md)

### `method`

```
        target: test import data to remote server
        method: connect server, create table, import data, search, drop table, disconnect
        ex...
```

[↑ Back to docs](test_py_import_py_docs.md)


## N

### `node`

```
    def skip_setup_marker(self, request):
        request.node.skip_setup = True

```

[↑ Back to docs](test_py_import_py_docs.md)

### `not`

```
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
```

[↑ Back to docs](test_py_import_py_docs.md)


## O

### `open`

```

        with open(test_csv_dir, 'r') as file:
            row_count = sum(1 for line in file)
```

[↑ Back to docs](test_py_import_py_docs.md)

### `operations`

```
        method: connect server, create table, import data, search, drop table, disconnect
        expect: all operations successfully
        """
```

[↑ Back to docs](test_py_import_py_docs.md)

### `output`

```
        # search
        res, extra_result = table_obj.output(["c1"]).filter("c1 > 1").to_df()
        print(res)
```

[↑ Back to docs](test_py_import_py_docs.md)


## P

### `PARSER_ERROR`

```
        "varchar",
        ("bool", ErrorCode.PARSER_ERROR)
    ])
```

[↑ Back to docs](test_py_import_py_docs.md)

### `param`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "embedding_int_dim3.csv",
                                             "data_dir": common_v...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `parametrize`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "embedding_int_dim3.csv",
                                             "data_dir": common_v...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `parent_dir`

```
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
```

[↑ Back to docs](test_py_import_py_docs.md)

### `path`

```
from common.utils import generate_big_int_csv, copy_data, generate_big_rows_csv, generate_big_columns_csv, generate_fvecs, generate_commas_enwiki
curr...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `primary`

```
                "type": "vector, 3, float",
                "constraints": ["primary key"],
                "default": [1.0, 2.0, 3.0],
```

[↑ Back to docs](test_py_import_py_docs.md)

### `print`

```
    def test_py_import(self):
        print("test_sdk")

```

[↑ Back to docs](test_py_import_py_docs.md)

### `pysdk_test`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "pysdk_test.fvecs",
                                             "data_dir": common_values....
```

[↑ Back to docs](test_py_import_py_docs.md)

### `pysdk_test_`

```
    ])
    @pytest.mark.parametrize("check_data", [{"file_name": "pysdk_test_blankspace.csv",
                                             "data_dir":...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `pysdk_test_big_columns`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "pysdk_test_big_columns.csv",
                                             "data_dir": comm...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `pysdk_test_big_int`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "pysdk_test_big_int.csv",
                                             "data_dir": common_v...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `pysdk_test_big_varchar_rows`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "pysdk_test_big_varchar_rows.csv",
                                             "data_dir":...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `pysdk_test_blankspace`

```
    ])
    @pytest.mark.parametrize("check_data", [{"file_name": "pysdk_test_blankspace.csv",
                                             "data_dir":...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `pysdk_test_commas`

```
                                             "data_dir": common_values.TEST_TMP_DIR},
                                            {"file_name": "pysdk...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `pysdk_test_default`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "pysdk_test_default.json",
                                             "data_dir": common_...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `pysdk_test_import_default`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "pysdk_test_import_default.csv",
                                             "data_dir": c...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `pysdk_test_import_with_different_size`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "pysdk_test_import_with_different_size.csv",
                                             "...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `pysdk_test_semicolons`

```
                                             "data_dir": common_values.TEST_TMP_DIR},
                                            {"file_name": "pysdk...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `pysdk_test_tabular`

```
                                             "data_dir": common_values.TEST_TMP_DIR},
                                            {"file_name": "pysdk...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `pysdk_test_varchar`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "pysdk_test_varchar.csv",
                                             "data_dir": common_v...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `pytest`

```
import os
import pytest
from common import common_values
```

[↑ Back to docs](test_py_import_py_docs.md)


## R

### `raises`

```

        with pytest.raises(Exception):
            table_obj.import_data(
```

[↑ Back to docs](test_py_import_py_docs.md)

### `range`

```
        db_obj.drop_table("test_import_exceeding_columns"+suffix, ConflictType.Ignore)
        columns = {"c" + str(i): {"type": "int"} for i in range...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `remote`

```
        """
        target: test import data to remote server
        method: connect server, create table, import data, search, drop table, disconnec...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `request`

```
@pytest.fixture(scope="class")
def http(request):
    return request.config.getoption("--http")
```

[↑ Back to docs](test_py_import_py_docs.md)

### `res`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_py_import_py_docs.md)

### `return`

```
def http(request):
    return request.config.getoption("--http")
@pytest.fixture(scope="class")
```

[↑ Back to docs](test_py_import_py_docs.md)

### `row_count`

```
        with open(test_csv_dir, 'r') as file:
            row_count = sum(1 for line in file)

```

[↑ Back to docs](test_py_import_py_docs.md)


## S

### `scope`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_py_import_py_docs.md)

### `search`

```
        target: test import data to remote server
        method: connect server, create table, import data, search, drop table, disconnect
        ex...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `self`

```
    @pytest.fixture
    def skip_setup_marker(self, request):
        request.node.skip_setup = True
```

[↑ Back to docs](test_py_import_py_docs.md)

### `semicolons`

```
                                           ["commas", ","],
                                           ["semicolons", ";"],
                          ...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `server`

```
        """
        target: test import data to remote server
        method: connect server, create table, import data, search, drop table, disconnec...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `setup_class`

```
@pytest.fixture(scope="class")
def setup_class(request, http):
    if http:
```

[↑ Back to docs](test_py_import_py_docs.md)

### `show_blocks`

```
        assert len(table_obj.show_segments()) == 1
        assert len(table_obj.show_blocks(0)) == 1024

```

[↑ Back to docs](test_py_import_py_docs.md)

### `show_segments`

```
        assert res.height == 1 and res.width == 1 and res.item(0, 0) == 1024 * 8192
        assert len(table_obj.show_segments()) == 1
        assert ...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `skip_setup`

```
    @pytest.fixture
    def skip_setup_marker(self, request):
        request.node.skip_setup = True
```

[↑ Back to docs](test_py_import_py_docs.md)

### `skip_setup_marker`

```
    @pytest.fixture
    def skip_setup_marker(self, request):
        request.node.skip_setup = True
```

[↑ Back to docs](test_py_import_py_docs.md)

### `str`

```
        db_obj.drop_table("test_import_exceeding_columns"+suffix, ConflictType.Ignore)
        columns = {"c" + str(i): {"type": "int"} for i in range...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `successfully`

```
        method: connect server, create table, import data, search, drop table, disconnect
        expect: all operations successfully
        """
```

[↑ Back to docs](test_py_import_py_docs.md)

### `suffix`

```
@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
class TestInfinity:
```

[↑ Back to docs](test_py_import_py_docs.md)

### `sum`

```
        with open(test_csv_dir, 'r') as file:
            row_count = sum(1 for line in file)

```

[↑ Back to docs](test_py_import_py_docs.md)

### `sys`

```
import importlib
import sys
import os
```

[↑ Back to docs](test_py_import_py_docs.md)


## T

### `TEST_DATA_DIR`

```
        else:
            print(common_values.TEST_DATA_DIR + file_format + "/pysdk_test." + file_format)
            table_obj.import_data(
```

[↑ Back to docs](test_py_import_py_docs.md)

### `TEST_LOCAL_HOST`

```
    if http:
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
```

[↑ Back to docs](test_py_import_py_docs.md)

### `TEST_TMP_DIR`

```
    @pytest.mark.parametrize("check_data", [{"file_name": "embedding_int_dim3.csv",
                                             "data_dir": common_va...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `TestInfinity`

```
@pytest.mark.usefixtures("suffix")
class TestInfinity:
    @pytest.fixture
```

[↑ Back to docs](test_py_import_py_docs.md)

### `True`

```
    def skip_setup_marker(self, request):
        request.node.skip_setup = True

```

[↑ Back to docs](test_py_import_py_docs.md)

### `table`

```
        target: test import data to remote server
        method: connect server, create table, import data, search, drop table, disconnect
        ex...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `table_name`

```
        file_name = "test_sdk_import_more_than_one_segment"
        table_name = f"{file_name}{suffix}"
        if not check_data:
```

[↑ Back to docs](test_py_import_py_docs.md)

### `table_obj`

```
        db_obj.drop_table("test_import"+suffix, ConflictType.Ignore)
        table_obj = db_obj.create_table(
            "test_import"+suffix, {"c1":...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `tabular`

```
                                           ["semicolons", ";"],
                                           pytest.param(["tabular", "\t"])
           ...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `target`

```
        """
        target: test import data to remote server
        method: connect server, create table, import data, search, drop table, disconnec...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `test`

```
import os
import pytest
from common import common_values
```

[↑ Back to docs](test_py_import_py_docs.md)

### `test_csv_dir`

```

        test_csv_dir = common_values.TEST_TMP_DIR + "embedding_int_dim3.csv"
        assert os.path.exists(test_csv_dir)
```

[↑ Back to docs](test_py_import_py_docs.md)

### `test_csv_with_different_delimiter`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    def test_csv_with_different_delimiter(self, ...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `test_csv_with_different_delimiter_more_than_one_character`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    def test_csv_with_different_delimiter_more_t...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `test_default`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "test_default.jsonl",
                                             "data_dir": common_value...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `test_empty`

```
                                        {"c1": {"type": "vector,128,float"}}, ConflictType.Error)
        table_obj.import_data(os.getcwd() + common_v...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `test_import`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    def test_import(self, check_data, suffix):
 ...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `test_import_10000_columns`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    def test_import_10000_columns(self, check_da...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `test_import_csv_file_with_default`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    def test_import_csv_file_with_default(self, ...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `test_import_csv_with_headers`

```
    @pytest.mark.parametrize("has_header", [True, False])
    def test_import_csv_with_headers(self, check_data, has_header, suffix):
        if not c...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `test_import_different_file_format_data`

```
                                             "fvecs"])
    def test_import_different_file_format_data(self, file_format, check_data, suffix):
        ...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `test_import_embedding_with_dimension_unmatch`

```
    @pytest.mark.parametrize("types", [pytest.param("vector, 2, int")])
    def test_import_embedding_with_dimension_unmatch(self, check_data, types, ...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `test_import_embedding_with_not_match_definition`

```
                                       "vector, 3, double"])
    def test_import_embedding_with_not_match_definition(self, check_data, types, suffix):...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `test_import_embedding_with_unmatched_elem_type`

```
                                       ])
    def test_import_embedding_with_unmatched_elem_type(self, check_data, types, suffix):
        if not chec...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `test_import_empty_file_csv`

```
    @pytest.mark.parametrize("file_format", ["csv", "csv", "csv"])
    def test_import_empty_file_csv(self, file_format, suffix):
        db_obj = sel...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `test_import_empty_file_fvecs`

```
    @pytest.mark.parametrize("file_format", ["fvecs", "fvecs", "fvecs"])
    def test_import_empty_file_fvecs(self, file_format, suffix):
        db_o...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `test_import_empty_file_jsonl`

```
    @pytest.mark.parametrize("file_format", ["jsonl", "jsonl", "jsonl"])
    def test_import_empty_file_jsonl(self, file_format, suffix):
        db_o...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `test_import_exceeding_columns`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    def test_import_exceeding_columns(self, chec...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `test_import_exceeding_rows`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    def test_import_exceeding_rows(self, check_d...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `test_import_format_unrecognized_data`

```
    @pytest.mark.parametrize("file_format", [pytest.param("txt")])
    def test_import_format_unrecognized_data(self, file_format, suffix):
        db...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `test_import_fvecs_table_with_more_columns`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    def test_import_fvecs_table_with_more_column...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `test_import_json_file_with_default`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    def test_import_json_file_with_default(self,...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `test_import_jsonl_file_with_default`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    def test_import_jsonl_file_with_default(self...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `test_import_more_than_one_segment`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    def test_import_more_than_one_segment(self, ...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `test_import_varchar_with_not_match_definition`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    def test_import_varchar_with_not_match_defin...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `test_import_with_different_size`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "pysdk_test_import_with_different_size.csv",
                                             "...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `test_py_import`

```

    def test_py_import(self):
        print("test_sdk")
```

[↑ Back to docs](test_py_import_py_docs.md)

### `test_sdk`

```
    def test_py_import(self):
        print("test_sdk")

```

[↑ Back to docs](test_py_import_py_docs.md)

### `test_sdk_import_more_than_one_segment`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "test_sdk_import_more_than_one_segment.csv",
                                             "...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `test_table_with_not_matched_columns`

```
    ])
    def test_table_with_not_matched_columns(self, columns, check_data, suffix):
        if not check_data:
```

[↑ Back to docs](test_py_import_py_docs.md)

### `to_df`

```
        # search
        res, extra_result = table_obj.output(["c1"]).filter("c1 > 1").to_df()
        print(res)
```

[↑ Back to docs](test_py_import_py_docs.md)

### `to_pl`

```
                              import_options={"header": has_header})
        res, extra_result = table_obj.output(["*"]).to_pl()
        print(res)
```

[↑ Back to docs](test_py_import_py_docs.md)

### `tuple`

```
        db_obj.drop_table("test_csv_with_different_delimiter"+suffix, ConflictType.Ignore)
        if not isinstance(types, tuple):
            table_...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `txt`

```

    @pytest.mark.parametrize("file_format", [pytest.param("txt")])
    def test_import_format_unrecognized_data(self, file_format, suffix):
```

[↑ Back to docs](test_py_import_py_docs.md)

### `type`

```
        table_obj = db_obj.create_table(
            "test_import"+suffix, {"c1": {"type": "int"}, "c2": {"type": "vector,3,int"}}, ConflictType.Error...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `types`

```
                                           ])
    @pytest.mark.parametrize("types", [
        "int", "int8", "int16", "int32", "int64", "integer",
```

[↑ Back to docs](test_py_import_py_docs.md)


## U

### `uri`

```
    if http:
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
```

[↑ Back to docs](test_py_import_py_docs.md)

### `usefixtures`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_py_import_py_docs.md)

### `utils`

```

from common.utils import generate_big_int_csv, copy_data, generate_big_rows_csv, generate_big_columns_csv, generate_fvecs, generate_commas_enwiki
cur...
```

[↑ Back to docs](test_py_import_py_docs.md)


## V

### `value`

```
import pytest
from common import common_values
import infinity
```

[↑ Back to docs](test_py_import_py_docs.md)

### `varchar`

```
        "float", "float32", "double", "float64",
        "varchar",
        ("bool", ErrorCode.PARSER_ERROR)
```

[↑ Back to docs](test_py_import_py_docs.md)

### `vector`

```
        table_obj = db_obj.create_table(
            "test_import"+suffix, {"c1": {"type": "int"}, "c2": {"type": "vector,3,int"}}, ConflictType.Error...
```

[↑ Back to docs](test_py_import_py_docs.md)


## W

### `width`

```
        res, extra_result = table_obj.output(["count(*)"]).to_pl()
        assert res.height == 1 and res.width == 1 and res.item(0, 0) == data_size
 ...
```

[↑ Back to docs](test_py_import_py_docs.md)

### `with`

```

        with pytest.raises(Exception):
            table_obj.import_data(
```

[↑ Back to docs](test_py_import_py_docs.md)


## Y

### `yield`

```
    request.cls.uri = uri
    yield
    request.cls.infinity_obj.disconnect()
```

[↑ Back to docs](test_py_import_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
