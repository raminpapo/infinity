# Keywords Index: test_insert.py

**Source:** `python/test_pysdk/test_insert.py`
**Total Keywords:** 309

---


## A

### `ABC`

```
                                        {"num": {"type": "integer", "default": 33},
                                         "body": {"type": "varchar...
```

[↑ Back to docs](test_insert_py_docs.md)

### `Array`

```
import infinity.index as index
from infinity.common import ConflictType, InfinityException, SparseVector, Array
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_insert_py_docs.md)

### `abspath`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_insert_py_docs.md)

### `adf`

```
    @pytest.mark.parametrize("batch", [10, 1024])
    @pytest.mark.parametrize("types", [(1, False), (1.1, False), ("1#$@!adf", False), ([1, 2, 3], Tr...
```

[↑ Back to docs](test_insert_py_docs.md)

### `adsf`

```
        # [1],
        # (1, "adsf"),
        # {"1": 1}
```

[↑ Back to docs](test_insert_py_docs.md)

### `aligned`

```

    # insert primitive data type not aligned with table definition
    @pytest.mark.parametrize("types", ["vector,16384,float"])
```

[↑ Back to docs](test_insert_py_docs.md)

### `all`

```
            - insert into table_2 (c1) values(3)            √
        3. select all
            - 1, 2
```

[↑ Back to docs](test_insert_py_docs.md)

### `and`

```
import os
import pandas as pd
import pytest
```

[↑ Back to docs](test_insert_py_docs.md)

### `apis`

```
        """
        target: test table insert apis
        method:
```

[↑ Back to docs](test_insert_py_docs.md)

### `append`

```
                for line in file:
                    data.append(json.loads(line))
            return data
```

[↑ Back to docs](test_insert_py_docs.md)

### `args`

```
            assert exception.type == InfinityException
            assert exception.value.args[0] == "Insert batch row limit shouldn\'t more than 8193...
```

[↑ Back to docs](test_insert_py_docs.md)

### `array`

```
        pd.testing.assert_frame_equal(res, pd.DataFrame(
            {'c1': [np.array(x).astype(np.float16).tolist() for x in embedding_insert_float]}...
```

[↑ Back to docs](test_insert_py_docs.md)

### `assert`

```
            ConflictType.Error)
        assert table_obj is not None

```

[↑ Back to docs](test_insert_py_docs.md)

### `assert_frame_equal`

```
        res, extra_result = table_obj.output(["*"]).to_df()
        pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (0, 1, 2, 3, 4), 'c2': (0, ...
```

[↑ Back to docs](test_insert_py_docs.md)

### `astype`

```
        pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (0, 1, 2, 3, 4), 'c2': (0, 1, 2, 3, 4)})
                                      .astype(...
```

[↑ Back to docs](test_insert_py_docs.md)


## B

### `batch`

```
            assert exception.type == InfinityException
            assert exception.value.args[0] == "Insert batch row limit shouldn\'t more than 8193...
```

[↑ Back to docs](test_insert_py_docs.md)

### `bfloat16`

```

    def _test_insert_float16_bfloat16(self, suffix):
        """
```

[↑ Back to docs](test_insert_py_docs.md)

### `big`

```

    def _test_insert_big_varchar(self, suffix):
        """
```

[↑ Back to docs](test_insert_py_docs.md)

### `body`

```
                                        {"num": {"type": "integer", "default": 33},
                                         "body": {"type": "varchar...
```

[↑ Back to docs](test_insert_py_docs.md)

### `bool`

```

    def _test_insert_bool(self, suffix):
        """
```

[↑ Back to docs](test_insert_py_docs.md)


## C

### `ConflictType`

```
import infinity.index as index
from infinity.common import ConflictType, InfinityException, SparseVector, Array
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_insert_py_docs.md)

### `c10`

```
            "c9": {"type": "float32", "default": 1.0},  # Same as float
            "c10": {"type": "double", "default": 1.0},
            "c11": {"ty...
```

[↑ Back to docs](test_insert_py_docs.md)

### `c11`

```
            "c10": {"type": "double", "default": 1.0},
            "c11": {"type": "float64", "default": 1.0},  # Same as double
            "c12": {"...
```

[↑ Back to docs](test_insert_py_docs.md)

### `c12`

```
            "c11": {"type": "float64", "default": 1.0},  # Same as double
            "c12": {"type": "bool", "default": False}
        })
```

[↑ Back to docs](test_insert_py_docs.md)

### `check`

```
        values = [{"c1": 1, "c2": 1}]
        # check whether throw exception TABLE_NOT_EXIST
        with pytest.raises(InfinityException) as e:
```

[↑ Back to docs](test_insert_py_docs.md)

### `class`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_insert_py_docs.md)

### `cls`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
    else:
```

[↑ Back to docs](test_insert_py_docs.md)

### `column`

```
        """
        target: test insert bool column
        method: create table with bool column
```

[↑ Back to docs](test_insert_py_docs.md)

### `column_name`

```

    @pytest.mark.parametrize("column_name", [
        "c2",
```

[↑ Back to docs](test_insert_py_docs.md)

### `column_types`

```

    @pytest.mark.parametrize('column_types', ["varchar"])
    @pytest.mark.parametrize('column_types_example', [[1, 2, 3], [1, 2, 3, 4, 5, 6, 7, 8, 9...
```

[↑ Back to docs](test_insert_py_docs.md)

### `column_types_example`

```
    @pytest.mark.parametrize('column_types', ["varchar"])
    @pytest.mark.parametrize('column_types_example', [[1, 2, 3], [1, 2, 3, 4, 5, 6, 7, 8, 9,...
```

[↑ Back to docs](test_insert_py_docs.md)

### `common`

```
from numpy import dtype
from common import common_values
import infinity
```

[↑ Back to docs](test_insert_py_docs.md)

### `common_values`

```
from numpy import dtype
from common import common_values
import infinity
```

[↑ Back to docs](test_insert_py_docs.md)

### `config`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_insert_py_docs.md)

### `conflict_type`

```
        db_obj.drop_table(table_name="table_2" + suffix,
                          conflict_type=ConflictType.Ignore)
        # infinity
```

[↑ Back to docs](test_insert_py_docs.md)

### `connect`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity.connect(uri)
    request.cls.uri = uri
```

[↑ Back to docs](test_insert_py_docs.md)

### `constraints`

```
            "table_2" + suffix, {
                "c1": {"type": "int", "constraints": ["primary key", "not null"]},
                "c2": {"type": "i...
```

[↑ Back to docs](test_insert_py_docs.md)

### `content`

```
            "id": {"type": "varchar"},
            "content": {"type": "varchar"},
            "dense_vec": {"type": "vector, 1024, float"},
```

[↑ Back to docs](test_insert_py_docs.md)

### `cost`

```
                    end = time.time()
                    print(f"ID: {global_idx}@{local_idx}, cost: {end - start}s")
                    data = data...
```

[↑ Back to docs](test_insert_py_docs.md)

### `count`

```
        print(insert_res)
        res, extra_result = table_obj.output(["count(*)"]).to_pl()
        assert res.height == 1 and res.width == 1 and res...
```

[↑ Back to docs](test_insert_py_docs.md)

### `create`

```
        method:
        1. create tables
            - 'table_2'
```

[↑ Back to docs](test_insert_py_docs.md)

### `create_index`

```
        # create index
        table_obj.create_index("my_index_1",
                               index.IndexInfo("c1",
```

[↑ Back to docs](test_insert_py_docs.md)

### `create_table`

```
        # infinity
        table_obj = db_obj.create_table(
            "table_2" + suffix, {
```

[↑ Back to docs](test_insert_py_docs.md)

### `current_dir`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_insert_py_docs.md)


## D

### `DEF`

```
        assert table_obj
        res = table_obj.insert([{"body": "", "vec": [1.0]}, {"vec": [2.0], "body": "DEF"}, {"vec": [4.0]}])
        assert re...
```

[↑ Back to docs](test_insert_py_docs.md)

### `DataFrame`

```
        res, extra_result = table_obj.output(["*"]).to_df()
        pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (0, 1, 2, 3, 4), 'c2': (0, ...
```

[↑ Back to docs](test_insert_py_docs.md)

### `data`

```
        """
        db_obj = self.infinity_obj.get_database("default_db")

```

[↑ Back to docs](test_insert_py_docs.md)

### `data_array`

```

        data_array = read_jsonl("./test/data/jsonl/test_table.jsonl")
        loop_count: int = total_row_count // len(data_array)
```

[↑ Back to docs](test_insert_py_docs.md)

### `db_obj`

```
        """
        db_obj = self.infinity_obj.get_database("default_db")

```

[↑ Back to docs](test_insert_py_docs.md)

### `def`

```
@pytest.fixture(scope="class")
def http(request):
    return request.config.getoption("--http")
```

[↑ Back to docs](test_insert_py_docs.md)

### `default`

```
        """
        db_obj = self.infinity_obj.get_database("default_db")

```

[↑ Back to docs](test_insert_py_docs.md)

### `default_db`

```
        """
        db_obj = self.infinity_obj.get_database("default_db")

```

[↑ Back to docs](test_insert_py_docs.md)

### `definition`

```

    # insert primitive data type not aligned with table definition
    @pytest.mark.parametrize("types", ["vector,16384,float"])
```

[↑ Back to docs](test_insert_py_docs.md)

### `dense_vec`

```
            "content": {"type": "varchar"},
            "dense_vec": {"type": "vector, 1024, float"},
            "sparse_vec": {"type": "sparse,25000...
```

[↑ Back to docs](test_insert_py_docs.md)

### `dimension`

```
        """
        target: test insert embedding with big dimension
        method: create table with embedding column
```

[↑ Back to docs](test_insert_py_docs.md)

### `dirname`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_insert_py_docs.md)

### `disconnect`

```
    yield
    request.cls.infinity_obj.disconnect()

```

[↑ Back to docs](test_insert_py_docs.md)

### `double`

```
            "c9": {"type": "float32", "default": 1.0},  # Same as float
            "c10": {"type": "double", "default": 1.0},
            "c11": {"ty...
```

[↑ Back to docs](test_insert_py_docs.md)

### `drop`

```
            - 3, null
        4. drop tables
            - 'table_2'
```

[↑ Back to docs](test_insert_py_docs.md)

### `drop_index`

```

        res = table_obj.drop_index("my_index_1", ConflictType.Error)
        assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_insert_py_docs.md)

### `drop_table`

```

        db_obj.drop_table(table_name="table_2" + suffix,
                          conflict_type=ConflictType.Ignore)
```

[↑ Back to docs](test_insert_py_docs.md)

### `dtype`

```
import numpy as np
from numpy import dtype
from common import common_values
```

[↑ Back to docs](test_insert_py_docs.md)

### `duplicated`

```

                # each 1000, a duplicated row is generated
                if local_idx == 9 and global_idx % 1000 == 0:
```

[↑ Back to docs](test_insert_py_docs.md)


## E

### `Error`

```
from infinity.common import ConflictType, InfinityException, SparseVector, Array
from infinity.errors import ErrorCode

```

[↑ Back to docs](test_insert_py_docs.md)

### `ErrorCode`

```
from infinity.common import ConflictType, InfinityException, SparseVector, Array
from infinity.errors import ErrorCode

```

[↑ Back to docs](test_insert_py_docs.md)

### `Exception`

```
import infinity.index as index
from infinity.common import ConflictType, InfinityException, SparseVector, Array
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_insert_py_docs.md)

### `each`

```

                # each 1000, a duplicated row is generated
                if local_idx == 9 and global_idx % 1000 == 0:
```

[↑ Back to docs](test_insert_py_docs.md)

### `ef_construction`

```
                                                   "M": "16",
                                                   "ef_construction": "50",
            ...
```

[↑ Back to docs](test_insert_py_docs.md)

### `elapsed`

```
            if loop_idx % 1000 == 0 and loop_idx != 0:
                elapsed = time.time() - start
                print(f"Insert {loop_idx} times, ...
```

[↑ Back to docs](test_insert_py_docs.md)

### `else`

```
        request.cls.infinity_obj = infinity_http()
    else:
        uri = common_values.TEST_LOCAL_HOST
```

[↑ Back to docs](test_insert_py_docs.md)

### `embedding`

```

    def _test_insert_embedding(self, suffix):
        """
```

[↑ Back to docs](test_insert_py_docs.md)

### `embedding_insert_float`

```

        embedding_insert_float = [[1.1, 2.2, 3.3], [4.4, 5.5, 6.6], [7.7, 8.8, 9.9], [-7.7, -8.8, -9.9]]
        db_obj.drop_table("test_insert_embed...
```

[↑ Back to docs](test_insert_py_docs.md)

### `end`

```
                for line in file:
                    data.append(json.loads(line))
            return data
```

[↑ Back to docs](test_insert_py_docs.md)

### `enumerate`

```
            insert_data = []
            for local_idx, data in enumerate(data_array):

```

[↑ Back to docs](test_insert_py_docs.md)

### `error_code`

```
        res = table_obj.insert([{"c1": 0, "c2": 0}])
        assert res.error_code == ErrorCode.OK

```

[↑ Back to docs](test_insert_py_docs.md)

### `errors`

```
from infinity.common import ConflictType, InfinityException, SparseVector, Array
from infinity.errors import ErrorCode

```

[↑ Back to docs](test_insert_py_docs.md)

### `example`

```
        res = table_obj.insert([{"c1": Array(Array(Array("hello", "world"), Array("!")), Array(
            Array("Hi! This is an example of long text...
```

[↑ Back to docs](test_insert_py_docs.md)

### `exception`

```

        with pytest.raises(InfinityException) as exception:
            table_obj.insert(values)
```

[↑ Back to docs](test_insert_py_docs.md)

### `expect`

```
            - 'table_2'
        expect: all operations successfully
        """
```

[↑ Back to docs](test_insert_py_docs.md)

### `expected`

```
        method: create table with bool column
        expected: ok
        """
```

[↑ Back to docs](test_insert_py_docs.md)

### `extra_result`

```

        res, extra_result = table_obj.output(["*"]).to_df()
        pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (0, 1, 2, 3, 4), 'c2': (0,...
```

[↑ Back to docs](test_insert_py_docs.md)


## F

### `False`

```
        assert table_obj
        res = table_obj.insert([{"c1": -1, "c2": True}, {"c1": 2, "c2": False}])
        assert res.error_code == ErrorCode.O...
```

[↑ Back to docs](test_insert_py_docs.md)

### `file`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_insert_py_docs.md)

### `file_path`

```
        import time
        def read_jsonl(file_path):
            data = []
```

[↑ Back to docs](test_insert_py_docs.md)

### `fixture`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_insert_py_docs.md)

### `float`

```
        table_obj = db_obj.create_table("python_test_bool_insert" + suffix,
                                        {"c1": {"type": "float"}, "c2": {"...
```

[↑ Back to docs](test_insert_py_docs.md)

### `float16`

```

    def _test_insert_float16_bfloat16(self, suffix):
        """
```

[↑ Back to docs](test_insert_py_docs.md)

### `float32`

```
        pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (-1, 2), 'c2': (True, False)}).astype(
            {'c1': dtype('float32'), 'c2': dtype...
```

[↑ Back to docs](test_insert_py_docs.md)

### `float64`

```
            "c10": {"type": "double", "default": 1.0},
            "c11": {"type": "float64", "default": 1.0},  # Same as double
            "c12": {"...
```

[↑ Back to docs](test_insert_py_docs.md)

### `for`

```
        assert table_obj
        for i in range(100):
            res = table_obj.insert([{"c1": "test_insert_big_varchar" * 1000}])
```

[↑ Back to docs](test_insert_py_docs.md)

### `from`

```
import numpy as np
from numpy import dtype
from common import common_values
```

[↑ Back to docs](test_insert_py_docs.md)


## G

### `generated`

```

                # each 1000, a duplicated row is generated
                if local_idx == 9 and global_idx % 1000 == 0:
```

[↑ Back to docs](test_insert_py_docs.md)

### `get`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_insert_py_docs.md)

### `get_database`

```
        """
        db_obj = self.infinity_obj.get_database("default_db")

```

[↑ Back to docs](test_insert_py_docs.md)

### `get_table`

```
        db_obj.create_table("test_insert_embedding_2" + suffix, {"c1": {"type": "vector,3,float"}}, ConflictType.Error)
        table_obj = db_obj.get...
```

[↑ Back to docs](test_insert_py_docs.md)

### `getoption`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_insert_py_docs.md)

### `global_idx`

```
        start = time.time()
        for global_idx in range(loop_count):
            insert_data = []
```

[↑ Back to docs](test_insert_py_docs.md)


## H

### `HTTP`

```
        if suffix == '_http':
            pytest.skip("HTTP not support array type")
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_insert_py_docs.md)

### `Hnsw`

```
                               index.IndexInfo("c1",
                                               index.IndexType.Hnsw,
                            ...
```

[↑ Back to docs](test_insert_py_docs.md)

### `height`

```
        res, extra_result = table_obj.output(["count(*)"]).to_pl()
        assert res.height == 1 and res.width == 1 and res.item(0, 0) == 1

```

[↑ Back to docs](test_insert_py_docs.md)

### `hello`

```
        assert table_obj
        res = table_obj.insert([{"c1": Array(Array(Array("hello", "world"), Array("!")), Array(
            Array("Hi! This i...
```

[↑ Back to docs](test_insert_py_docs.md)

### `hr_data_mix`

```
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table("hr_data_mix" + suffix, ConflictType.Ignore)
        table_obj...
```

[↑ Back to docs](test_insert_py_docs.md)

### `http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http

```

[↑ Back to docs](test_insert_py_docs.md)


## I

### `INSERT_WITHOUT_VALUES`

```
        assert e.type == InfinityException
        # assert e.value.args[0] == ErrorCode.INSERT_WITHOUT_VALUES

```

[↑ Back to docs](test_insert_py_docs.md)

### `IVF`

```
                               index.IndexInfo("c1",
                                               index.IndexType.IVF,
                             ...
```

[↑ Back to docs](test_insert_py_docs.md)

### `Ignore`

```
        db_obj.drop_table(table_name="table_2" + suffix,
                          conflict_type=ConflictType.Ignore)
        # infinity
```

[↑ Back to docs](test_insert_py_docs.md)

### `IndexInfo`

```
        table_obj.create_index("my_index_1",
                               index.IndexInfo("c1",
                                               index...
```

[↑ Back to docs](test_insert_py_docs.md)

### `IndexType`

```
                               index.IndexInfo("c1",
                                               index.IndexType.Hnsw,
                            ...
```

[↑ Back to docs](test_insert_py_docs.md)

### `InfinityException`

```
import infinity.index as index
from infinity.common import ConflictType, InfinityException, SparseVector, Array
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_insert_py_docs.md)

### `Insert`

```
            assert exception.type == InfinityException
            assert exception.value.args[0] == "Insert batch row limit shouldn\'t more than 8193...
```

[↑ Back to docs](test_insert_py_docs.md)

### `import`

```
import importlib
import sys
```

[↑ Back to docs](test_insert_py_docs.md)

### `importlib`

```
import importlib
import sys
```

[↑ Back to docs](test_insert_py_docs.md)

### `index`

```
import infinity
import infinity.index as index
from infinity.common import ConflictType, InfinityException, SparseVector, Array
```

[↑ Back to docs](test_insert_py_docs.md)

### `indices`

```
        assert table_obj
        res = table_obj.insert([{"c1": SparseVector(**{"indices": [10, 20, 30], "values": [1.1, 2.2, 3.3]})}])
        assert...
```

[↑ Back to docs](test_insert_py_docs.md)

### `infinity`

```
from common import common_values
import infinity
import infinity.index as index
```

[↑ Back to docs](test_insert_py_docs.md)

### `infinity_http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http

```

[↑ Back to docs](test_insert_py_docs.md)

### `infinity_obj`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
    else:
```

[↑ Back to docs](test_insert_py_docs.md)

### `insert`

```
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http
```

[↑ Back to docs](test_insert_py_docs.md)

### `insert_data`

```

    def _test_insert_data_into_non_existent_table(self, suffix):
        # connect
```

[↑ Back to docs](test_insert_py_docs.md)

### `insert_res`

```
        table_obj.insert(values)
        insert_res, extra_result = table_obj.output(["*"]).to_pl()
        print(insert_res)
```

[↑ Back to docs](test_insert_py_docs.md)

### `int`

```
            - 'table_2'
                - c1 int primary key
                - c2 int null
```

[↑ Back to docs](test_insert_py_docs.md)

### `int16`

```
            "c1": {"type": "int8", "default": 0},
            "c2": {"type": "int16", "default": 0},
            "c3": {"type": "int", "default": 0},
```

[↑ Back to docs](test_insert_py_docs.md)

### `int32`

```
        pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (0, 1, 2, 3, 4), 'c2': (0, 1, 2, 3, 4)})
                                      .astype(...
```

[↑ Back to docs](test_insert_py_docs.md)

### `int64`

```
            "c5": {"type": "integer", "default": 0},  # Same as int
            "c6": {"type": "int64", "default": 0},
            "c7": {"type": "var...
```

[↑ Back to docs](test_insert_py_docs.md)

### `int8`

```
        table_instance = db_obj.create_table("python_test_bool_insert_default" + suffix, {
            "c1": {"type": "int8", "default": 0},
         ...
```

[↑ Back to docs](test_insert_py_docs.md)

### `integer`

```
            "c4": {"type": "int32", "default": 0},  # Same as int
            "c5": {"type": "integer", "default": 0},  # Same as int
            "c6"...
```

[↑ Back to docs](test_insert_py_docs.md)

### `into`

```
        2. insert
            - insert into table_2 (c1, c2) values(1, 2)     √
            - insert into table_2 (c2, c1) values(1, 2)     √
```

[↑ Back to docs](test_insert_py_docs.md)

### `item`

```
        res, extra_result = table_obj.output(["count(*)"]).to_pl()
        assert res.height == 1 and res.width == 1 and res.item(0, 0) == 1

```

[↑ Back to docs](test_insert_py_docs.md)

### `items`

```
                values = []
                for key, value in data['sparse_vec'].items():
                    indices.append(int(key))
```

[↑ Back to docs](test_insert_py_docs.md)


## J

### `json`

```

        import json
        import time
```

[↑ Back to docs](test_insert_py_docs.md)

### `jsonl`

```
        import time
        def read_jsonl(file_path):
            data = []
```

[↑ Back to docs](test_insert_py_docs.md)


## K

### `key`

```
            - 'table_2'
                - c1 int primary key
                - c2 int null
```

[↑ Back to docs](test_insert_py_docs.md)


## L

### `len`

```
        """
        target: test insert varchar with big length
        method: create table with varchar column
```

[↑ Back to docs](test_insert_py_docs.md)

### `length`

```
        """
        target: test insert varchar with big length
        method: create table with varchar column
```

[↑ Back to docs](test_insert_py_docs.md)

### `limit`

```
            assert exception.type == InfinityException
            assert exception.value.args[0] == "Insert batch row limit shouldn\'t more than 8193...
```

[↑ Back to docs](test_insert_py_docs.md)

### `line`

```
            with open(file_path, 'r') as file:
                for line in file:
                    data.append(json.loads(line))
```

[↑ Back to docs](test_insert_py_docs.md)

### `loads`

```
                for line in file:
                    data.append(json.loads(line))
            return data
```

[↑ Back to docs](test_insert_py_docs.md)

### `local_idx`

```
            insert_data = []
            for local_idx, data in enumerate(data_array):

```

[↑ Back to docs](test_insert_py_docs.md)

### `long`

```
        res = table_obj.insert([{"c1": Array(Array(Array("hello", "world"), Array("!")), Array(
            Array("Hi! This is an example of long text...
```

[↑ Back to docs](test_insert_py_docs.md)

### `loop_count`

```
        data_array = read_jsonl("./test/data/jsonl/test_table.jsonl")
        loop_count: int = total_row_count // len(data_array)

```

[↑ Back to docs](test_insert_py_docs.md)

### `loop_idx`

```
        start = time.time()
        for loop_idx in range(loop_count):
            if loop_idx % 1000 == 0 and loop_idx != 0:
```

[↑ Back to docs](test_insert_py_docs.md)


## M

### `mark`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_insert_py_docs.md)

### `method`

```
        target: test table insert apis
        method:
        1. create tables
```

[↑ Back to docs](test_insert_py_docs.md)

### `metric`

```
                                                   "ef_construction": "50",
                                                   "metric": "l2"
        ...
```

[↑ Back to docs](test_insert_py_docs.md)

### `more`

```
            assert exception.type == InfinityException
            assert exception.value.args[0] == "Insert batch row limit shouldn\'t more than 8193...
```

[↑ Back to docs](test_insert_py_docs.md)

### `multivector`

```

    def _test_insert_multivector(self, suffix):
        """
```

[↑ Back to docs](test_insert_py_docs.md)

### `my_index`

```
        # create index
        table_obj.create_index("my_index_1",
                               index.IndexInfo("c1",
```

[↑ Back to docs](test_insert_py_docs.md)

### `my_index_1`

```
        # create index
        table_obj.create_index("my_index_1",
                               index.IndexInfo("c1",
```

[↑ Back to docs](test_insert_py_docs.md)

### `my_index_2`

```

        table_obj.create_index("my_index_2",
                               index.IndexInfo("c1",
```

[↑ Back to docs](test_insert_py_docs.md)


## N

### `NOT_SUPPORTED`

```
        assert e.type == InfinityException
        assert e.value.args[0] == ErrorCode.NOT_SUPPORTED

```

[↑ Back to docs](test_insert_py_docs.md)

### `None`

```
            ConflictType.Error)
        assert table_obj is not None

```

[↑ Back to docs](test_insert_py_docs.md)

### `not`

```
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
```

[↑ Back to docs](test_insert_py_docs.md)

### `null`

```
                - c1 int primary key
                - c2 int null
        2. insert
```

[↑ Back to docs](test_insert_py_docs.md)

### `num`

```
import pytest
import numpy as np
from numpy import dtype
```

[↑ Back to docs](test_insert_py_docs.md)

### `numpy`

```
import pytest
import numpy as np
from numpy import dtype
```

[↑ Back to docs](test_insert_py_docs.md)


## O

### `object`

```
            {'c1': dtype('int8'), 'c2': dtype('int16'), 'c3': dtype('int32'), 'c4': dtype('int32'),
             'c5': dtype('int32'), 'c6': dtype('in...
```

[↑ Back to docs](test_insert_py_docs.md)

### `open`

```
            data = []
            with open(file_path, 'r') as file:
                for line in file:
```

[↑ Back to docs](test_insert_py_docs.md)

### `operations`

```
            - 'table_2'
        expect: all operations successfully
        """
```

[↑ Back to docs](test_insert_py_docs.md)

### `output`

```

        res, extra_result = table_obj.output(["*"]).to_df()
        pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (0, 1, 2, 3, 4), 'c2': (0,...
```

[↑ Back to docs](test_insert_py_docs.md)


## P

### `pandas`

```
import os
import pandas as pd
import pytest
```

[↑ Back to docs](test_insert_py_docs.md)

### `parametrize`

```

    @pytest.mark.parametrize("types", ["vector,16384,int", "vector,16384,float"])
    @pytest.mark.parametrize("types_examples", [[{"c1": [1] * 16384...
```

[↑ Back to docs](test_insert_py_docs.md)

### `parent_dir`

```
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
```

[↑ Back to docs](test_insert_py_docs.md)

### `pass`

```
        assert res.error_code == ErrorCode.OK
        pass

```

[↑ Back to docs](test_insert_py_docs.md)

### `path`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_insert_py_docs.md)

### `pow`

```

    @pytest.mark.parametrize("values", [[{"c1": pow(2, 63) - 1, "c2": pow(2, 63) - 1}]])
    def test_insert_with_exceeding_invalid_value_range(self,...
```

[↑ Back to docs](test_insert_py_docs.md)

### `primary`

```
            - 'table_2'
                - c1 int primary key
                - c2 int null
```

[↑ Back to docs](test_insert_py_docs.md)

### `primitive`

```

    # insert primitive data type not aligned with table definition
    @pytest.mark.parametrize("types", ["vector,16384,float"])
```

[↑ Back to docs](test_insert_py_docs.md)

### `print`

```
        res, extra_result = table_obj.output(["*"]).to_df()
        print(res)
        pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (-1, 2),...
```

[↑ Back to docs](test_insert_py_docs.md)

### `pytest`

```
import pandas as pd
import pytest
import numpy as np
```

[↑ Back to docs](test_insert_py_docs.md)

### `python_test_bool_insert`

```
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table("python_test_bool_insert" + suffix, ConflictType.Ignore)
     ...
```

[↑ Back to docs](test_insert_py_docs.md)

### `python_test_bool_insert_default`

```
        assert res.error_code == ErrorCode.OK
        db_obj.drop_table("python_test_bool_insert_default" + suffix, ConflictType.Ignore)
        table...
```

[↑ Back to docs](test_insert_py_docs.md)

### `python_test_fp16_bf16`

```
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table("python_test_fp16_bf16" + suffix, ConflictType.Ignore)
       ...
```

[↑ Back to docs](test_insert_py_docs.md)

### `python_test_insert_rows_mismatch`

```
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table("python_test_insert_rows_mismatch" + suffix, ConflictType.Igno...
```

[↑ Back to docs](test_insert_py_docs.md)


## R

### `raises`

```

        with pytest.raises(InfinityException) as exception:
            table_obj.insert(values)
```

[↑ Back to docs](test_insert_py_docs.md)

### `range`

```
        assert table_obj
        for i in range(100):
            res = table_obj.insert([{"c1": "test_insert_big_varchar" * 1000}])
```

[↑ Back to docs](test_insert_py_docs.md)

### `read_jsonl`

```
        import time
        def read_jsonl(file_path):
            data = []
```

[↑ Back to docs](test_insert_py_docs.md)

### `request`

```
@pytest.fixture(scope="class")
def http(request):
    return request.config.getoption("--http")
```

[↑ Back to docs](test_insert_py_docs.md)

### `res`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_insert_py_docs.md)

### `return`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_insert_py_docs.md)

### `row`

```
            assert exception.type == InfinityException
            assert exception.value.args[0] == "Insert batch row limit shouldn\'t more than 8193...
```

[↑ Back to docs](test_insert_py_docs.md)


## S

### `SYNTAX_ERROR`

```
        assert e.type == InfinityException
        assert e.value.args[0] == ErrorCode.SYNTAX_ERROR

```

[↑ Back to docs](test_insert_py_docs.md)

### `Same`

```
            "c3": {"type": "int", "default": 0},
            "c4": {"type": "int32", "default": 0},  # Same as int
            "c5": {"type": "integer...
```

[↑ Back to docs](test_insert_py_docs.md)

### `Secondary`

```
                               index.IndexInfo("c1",
                                               index.IndexType.Secondary),
                      ...
```

[↑ Back to docs](test_insert_py_docs.md)

### `SparseVector`

```
import infinity.index as index
from infinity.common import ConflictType, InfinityException, SparseVector, Array
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_insert_py_docs.md)

### `sadf`

```
        "c2",
        "$%#$sadf",
        # 1,
```

[↑ Back to docs](test_insert_py_docs.md)

### `scope`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_insert_py_docs.md)

### `select`

```
            - insert into table_2 (c1) values(3)            √
        3. select all
            - 1, 2
```

[↑ Back to docs](test_insert_py_docs.md)

### `self`

```
class TestInfinity:
    def _test_insert_basic(self, suffix):
        """
```

[↑ Back to docs](test_insert_py_docs.md)

### `setup_class`

```
@pytest.fixture(scope="class")
def setup_class(request, http):
    if http:
```

[↑ Back to docs](test_insert_py_docs.md)

### `shouldn`

```
            assert exception.type == InfinityException
            assert exception.value.args[0] == "Insert batch row limit shouldn\'t more than 8193...
```

[↑ Back to docs](test_insert_py_docs.md)

### `skip`

```
        if suffix == '_http':
            pytest.skip("HTTP not support array type")
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_insert_py_docs.md)

### `slow`

```

    @pytest.mark.slow
    def test_insert_with_large_data(self, suffix):
```

[↑ Back to docs](test_insert_py_docs.md)

### `sparse`

```

    def _test_insert_sparse(self, suffix):
        """
```

[↑ Back to docs](test_insert_py_docs.md)

### `sparse_vec`

```
            "dense_vec": {"type": "vector, 1024, float"},
            "sparse_vec": {"type": "sparse,250002,float,int"},
        })
```

[↑ Back to docs](test_insert_py_docs.md)

### `start`

```

        start = time.time()
        for global_idx in range(loop_count):
```

[↑ Back to docs](test_insert_py_docs.md)

### `successfully`

```
            - 'table_2'
        expect: all operations successfully
        """
```

[↑ Back to docs](test_insert_py_docs.md)

### `suffix`

```
@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
class TestInfinity:
```

[↑ Back to docs](test_insert_py_docs.md)

### `support`

```
        if suffix == '_http':
            pytest.skip("HTTP not support array type")
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_insert_py_docs.md)

### `sys`

```
import importlib
import sys
import os
```

[↑ Back to docs](test_insert_py_docs.md)


## T

### `TABLE_NOT_EXIST`

```
        values = [{"c1": 1, "c2": 1}]
        # check whether throw exception TABLE_NOT_EXIST
        with pytest.raises(InfinityException) as e:
```

[↑ Back to docs](test_insert_py_docs.md)

### `TEST_LOCAL_HOST`

```
    if http:
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
```

[↑ Back to docs](test_insert_py_docs.md)

### `TestInfinity`

```
@pytest.mark.usefixtures("suffix")
class TestInfinity:
    def _test_insert_basic(self, suffix):
```

[↑ Back to docs](test_insert_py_docs.md)

### `This`

```
        res = table_obj.insert([{"c1": Array(Array(Array("hello", "world"), Array("!")), Array(
            Array("Hi! This is an example of long text...
```

[↑ Back to docs](test_insert_py_docs.md)

### `Tom`

```
        assert table_instance
        res = table_instance.insert({"c1": 1, "c7": "Tom"})
        assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_insert_py_docs.md)

### `True`

```
        assert table_obj
        res = table_obj.insert([{"c1": -1, "c2": True}, {"c1": 2, "c2": False}])
        assert res.error_code == ErrorCode.O...
```

[↑ Back to docs](test_insert_py_docs.md)

### `table`

```
        """
        target: test table insert apis
        method:
```

[↑ Back to docs](test_insert_py_docs.md)

### `table_2`

```
        1. create tables
            - 'table_2'
                - c1 int primary key
```

[↑ Back to docs](test_insert_py_docs.md)

### `table_instance`

```
        db_obj.drop_table("python_test_bool_insert_default" + suffix, ConflictType.Ignore)
        table_instance = db_obj.create_table("python_test_b...
```

[↑ Back to docs](test_insert_py_docs.md)

### `table_name`

```

        db_obj.drop_table(table_name="table_2" + suffix,
                          conflict_type=ConflictType.Ignore)
```

[↑ Back to docs](test_insert_py_docs.md)

### `table_obj`

```
        # infinity
        table_obj = db_obj.create_table(
            "table_2" + suffix, {
```

[↑ Back to docs](test_insert_py_docs.md)

### `tables`

```
        method:
        1. create tables
            - 'table_2'
```

[↑ Back to docs](test_insert_py_docs.md)

### `target`

```
        """
        target: test table insert apis
        method:
```

[↑ Back to docs](test_insert_py_docs.md)

### `tensor`

```

    def _test_insert_tensor(self, suffix):
        """
```

[↑ Back to docs](test_insert_py_docs.md)

### `tensor_array`

```

    def _test_insert_tensor_array(self, suffix):
        """
```

[↑ Back to docs](test_insert_py_docs.md)

### `tensorarray`

```
        db_obj.drop_table("test_insert_tensor_array" + suffix, ConflictType.Ignore)
        table_obj = db_obj.create_table("test_insert_tensor_array"...
```

[↑ Back to docs](test_insert_py_docs.md)

### `test`

```
import pandas as pd
import pytest
import numpy as np
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_batch_insert`

```

    def _test_batch_insert(self, suffix):
        # connect
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_batch_insert_with_invalid_column_count`

```
    @pytest.mark.parametrize("batch", [10, 1024])
    def test_batch_insert_with_invalid_column_count(self, batch, suffix):
        # connect
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_batch_insert_within_limit`

```
    @pytest.mark.parametrize("batch", [10, 1024, 2048, 8192])
    def test_batch_insert_within_limit(self, batch, suffix):
        # connect
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_infinity_obj`

```
    def test_insert(self, suffix):
        # self.test_infinity_obj._test_version()
        self._test_insert_basic(suffix)
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_insert`

```
class TestInfinity:
    def _test_insert_basic(self, suffix):
        """
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_insert_array`

```

    def _test_insert_array(self, suffix):
        """
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_insert_array_varchar`

```

    def _test_insert_array_varchar(self, suffix):
        """
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_insert_big_embedding`

```

    def _test_insert_big_embedding(self, suffix):
        """
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_insert_big_embedding_float`

```

    def _test_insert_big_embedding_float(self, suffix):
        """
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_insert_big_embedding_various_type`

```
                                                ])
    def test_insert_big_embedding_various_type(self, types, types_examples, suffix):
        db_obj...
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_insert_big_varchar`

```

    def _test_insert_big_varchar(self, suffix):
        """
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_insert_data_into_index_created_table`

```

    def _test_insert_data_into_index_created_table(self, suffix):
        # connect
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_insert_data_into_non_existent_table`

```

    def _test_insert_data_into_non_existent_table(self, suffix):
        # connect
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_insert_data_not_aligned_with_table_definition`

```
    @pytest.mark.parametrize("types_example", [1, 1, 6, 'hello', True])
    def test_insert_data_not_aligned_with_table_definition(self, types, types_...
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_insert_embedding`

```

    def _test_insert_embedding(self, suffix):
        """
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_insert_embedding_2`

```
        embedding_insert_float = [[1.1, 2.2, 3.3], [4.4, 5.5, 6.6], [7.7, 8.8, 9.9], [-7.7, -8.8, -9.9]]
        db_obj.drop_table("test_insert_embedd...
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_insert_embedding_3`

```

        db_obj.drop_table("test_insert_embedding_3" + suffix, ConflictType.Ignore)
        db_obj.create_table("test_insert_embedding_3" + suffix, {"...
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_insert_embedding_4`

```

        db_obj.drop_table("test_insert_embedding_4" + suffix, ConflictType.Ignore)
        db_obj.create_table("test_insert_embedding_4" + suffix, {"...
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_insert_empty_into_table`

```
    @pytest.mark.parametrize("types", common_values.types_array)
    def test_insert_empty_into_table(self, types, suffix):
        # connect
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_insert_exceed_block_size`

```

    def _test_insert_exceed_block_size(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_insert_multivector`

```

    def _test_insert_multivector(self, suffix):
        """
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_insert_multivector_2`

```

        db_obj.drop_table("test_insert_multivector_2" + suffix, ConflictType.Ignore)
        db_obj.create_table("test_insert_multivector_2" + suffix...
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_insert_no_match_column`

```
    ])
    def test_insert_no_match_column(self, column_name, suffix):
        # connect
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_insert_rows_mismatch`

```

    def test_insert_rows_mismatch(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_insert_sparse`

```

    def _test_insert_sparse(self, suffix):
        """
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_insert_table_with_10000_columns`

```

    def _test_insert_table_with_10000_columns(self, suffix):
        # connect
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_insert_tensor`

```

    def _test_insert_tensor(self, suffix):
        """
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_insert_tensor_2`

```

        db_obj.drop_table("test_insert_tensor_2" + suffix, ConflictType.Ignore)
        db_obj.create_table("test_insert_tensor_2" + suffix, {"c1": {...
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_insert_tensor_array`

```

    def _test_insert_tensor_array(self, suffix):
        """
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_insert_varchar`

```

    def _test_insert_varchar(self, suffix):
        """
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_insert_with_exceeding_invalid_value_range`

```
    @pytest.mark.parametrize("values", [[{"c1": pow(2, 63) - 1, "c2": pow(2, 63) - 1}]])
    def test_insert_with_exceeding_invalid_value_range(self, ...
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_insert_with_index_large_data`

```
    @pytest.mark.slow
    def test_insert_with_index_large_data(self, suffix):
        total_row_count = 9000000
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_insert_with_invalid_column_count`

```
        db_obj.drop_table(
            "test_insert_with_invalid_column_count" + suffix, ConflictType.Ignore)
        table_obj = db_obj.create_table(...
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_insert_with_invalid_data_type`

```
    @pytest.mark.parametrize("types", [(1, False), (1.1, False), ("1#$@!adf", False), ([1, 2, 3], True)])
    def test_insert_with_invalid_data_type(s...
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_insert_with_large_data`

```
    @pytest.mark.slow
    def test_insert_with_large_data(self, suffix):
        total_row_count = 1000000
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_insert_with_not_matched_columns`

```
    @pytest.mark.parametrize("values", [[{"c1": 1}], [{"c1": 1, "c2": 1, "c3": 1}]])
    def test_insert_with_not_matched_columns(self, values, suffix...
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_insert_zero_column`

```

    def _test_insert_zero_column(self, suffix):
        # connect
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_table`

```

        data_array = read_jsonl("./test/data/jsonl/test_table.jsonl")
        loop_count: int = total_row_count // len(data_array)
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_table_2000`

```

        data_array = read_jsonl("./test/data/jsonl/test_table_2000.jsonl")
        loop_count: int = total_row_count // len(data_array)
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_various_insert_types`

```
    @pytest.mark.parametrize('column_types_example', [[1, 2, 3], [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]])
    def test_various_insert_types(self, column_type...
```

[↑ Back to docs](test_insert_py_docs.md)

### `testing`

```
        res, extra_result = table_obj.output(["*"]).to_df()
        pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (0, 1, 2, 3, 4), 'c2': (0, ...
```

[↑ Back to docs](test_insert_py_docs.md)

### `text`

```
        res = table_obj.insert([{"c1": Array(Array(Array("hello", "world"), Array("!")), Array(
            Array("Hi! This is an example of long text...
```

[↑ Back to docs](test_insert_py_docs.md)

### `than`

```
            assert exception.type == InfinityException
            assert exception.value.args[0] == "Insert batch row limit shouldn\'t more than 8193...
```

[↑ Back to docs](test_insert_py_docs.md)

### `throw`

```
        values = [{"c1": 1, "c2": 1}]
        # check whether throw exception TABLE_NOT_EXIST
        with pytest.raises(InfinityException) as e:
```

[↑ Back to docs](test_insert_py_docs.md)

### `time`

```
        import json
        import time
        def read_jsonl(file_path):
```

[↑ Back to docs](test_insert_py_docs.md)

### `times`

```
                elapsed = time.time() - start
                print(f"Insert {loop_idx} times, cost: {elapsed:.2f}s")
            table_obj.insert(ins...
```

[↑ Back to docs](test_insert_py_docs.md)

### `tmp_bf16`

```
        print(res)
        tmp_bf16 = np.array(embedding_insert_float).astype('<f4')
        tmp_bf16.view('<i2')[:, ::2] = 0
```

[↑ Back to docs](test_insert_py_docs.md)

### `to_df`

```

        res, extra_result = table_obj.output(["*"]).to_df()
        pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (0, 1, 2, 3, 4), 'c2': (0,...
```

[↑ Back to docs](test_insert_py_docs.md)

### `to_pl`

```
        table_obj.insert(values)
        insert_res, extra_result = table_obj.output(["*"]).to_pl()
        print(insert_res)
```

[↑ Back to docs](test_insert_py_docs.md)

### `tolist`

```
        pd.testing.assert_frame_equal(res, pd.DataFrame(
            {'c1': [np.array(x).astype(np.float16).tolist() for x in embedding_insert_float]}...
```

[↑ Back to docs](test_insert_py_docs.md)

### `total_row_count`

```
    def test_insert_with_large_data(self, suffix):
        total_row_count = 1000000

```

[↑ Back to docs](test_insert_py_docs.md)

### `type`

```
import numpy as np
from numpy import dtype
from common import common_values
```

[↑ Back to docs](test_insert_py_docs.md)

### `types`

```

    @pytest.mark.parametrize("types", ["vector,16384,int", "vector,16384,float"])
    @pytest.mark.parametrize("types_examples", [[{"c1": [1] * 16384...
```

[↑ Back to docs](test_insert_py_docs.md)

### `types_array`

```

    @pytest.mark.parametrize("types", common_values.types_array)
    def test_insert_empty_into_table(self, types, suffix):
```

[↑ Back to docs](test_insert_py_docs.md)

### `types_example`

```
    @pytest.mark.parametrize("types", ["vector,16384,int", "vector,16384,float"])
    @pytest.mark.parametrize("types_examples", [[{"c1": [1] * 16384}...
```

[↑ Back to docs](test_insert_py_docs.md)

### `types_examples`

```
    @pytest.mark.parametrize("types", ["vector,16384,int", "vector,16384,float"])
    @pytest.mark.parametrize("types_examples", [[{"c1": [1] * 16384}...
```

[↑ Back to docs](test_insert_py_docs.md)


## U

### `uri`

```
    if http:
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
```

[↑ Back to docs](test_insert_py_docs.md)

### `usefixtures`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_insert_py_docs.md)


## V

### `value`

```
from numpy import dtype
from common import common_values
import infinity
```

[↑ Back to docs](test_insert_py_docs.md)

### `values`

```
from numpy import dtype
from common import common_values
import infinity
```

[↑ Back to docs](test_insert_py_docs.md)

### `varchar`

```
            "c6": {"type": "int64", "default": 0},
            "c7": {"type": "varchar"},
            "c8": {"type": "float", "default": 1.0},
```

[↑ Back to docs](test_insert_py_docs.md)

### `vec`

```
        db_obj.drop_table("test_insert_embedding" + suffix, ConflictType.Ignore)
        table_obj = db_obj.create_table("test_insert_embedding" + suf...
```

[↑ Back to docs](test_insert_py_docs.md)

### `vector`

```
        db_obj.drop_table("test_insert_embedding" + suffix, ConflictType.Ignore)
        table_obj = db_obj.create_table("test_insert_embedding" + suf...
```

[↑ Back to docs](test_insert_py_docs.md)

### `view`

```
        tmp_bf16 = np.array(embedding_insert_float).astype('<f4')
        tmp_bf16.view('<i2')[:, ::2] = 0
        pd.testing.assert_frame_equal(res, ...
```

[↑ Back to docs](test_insert_py_docs.md)


## W

### `whether`

```
        values = [{"c1": 1, "c2": 1}]
        # check whether throw exception TABLE_NOT_EXIST
        with pytest.raises(InfinityException) as e:
```

[↑ Back to docs](test_insert_py_docs.md)

### `width`

```
        res, extra_result = table_obj.output(["count(*)"]).to_pl()
        assert res.height == 1 and res.width == 1 and res.item(0, 0) == 1

```

[↑ Back to docs](test_insert_py_docs.md)

### `with`

```
        target: test insert bool column
        method: create table with bool column
        expected: ok
```

[↑ Back to docs](test_insert_py_docs.md)

### `within`

```

    # batch insert, within limit
    @pytest.mark.parametrize("batch", [10, 1024, 2048, 8192])
```

[↑ Back to docs](test_insert_py_docs.md)

### `world`

```
        assert table_obj
        res = table_obj.insert([{"c1": Array(Array(Array("hello", "world"), Array("!")), Array(
            Array("Hi! This i...
```

[↑ Back to docs](test_insert_py_docs.md)


## Y

### `yield`

```
    request.cls.uri = uri
    yield
    request.cls.infinity_obj.disconnect()
```

[↑ Back to docs](test_insert_py_docs.md)


## _

### `_http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http

```

[↑ Back to docs](test_insert_py_docs.md)

### `_test_batch_insert`

```

    def _test_batch_insert(self, suffix):
        # connect
```

[↑ Back to docs](test_insert_py_docs.md)

### `_test_insert_array`

```

    def _test_insert_array(self, suffix):
        """
```

[↑ Back to docs](test_insert_py_docs.md)

### `_test_insert_array_varchar`

```

    def _test_insert_array_varchar(self, suffix):
        """
```

[↑ Back to docs](test_insert_py_docs.md)

### `_test_insert_basic`

```
class TestInfinity:
    def _test_insert_basic(self, suffix):
        """
```

[↑ Back to docs](test_insert_py_docs.md)

### `_test_insert_big_embedding`

```

    def _test_insert_big_embedding(self, suffix):
        """
```

[↑ Back to docs](test_insert_py_docs.md)

### `_test_insert_big_embedding_float`

```

    def _test_insert_big_embedding_float(self, suffix):
        """
```

[↑ Back to docs](test_insert_py_docs.md)

### `_test_insert_big_varchar`

```

    def _test_insert_big_varchar(self, suffix):
        """
```

[↑ Back to docs](test_insert_py_docs.md)

### `_test_insert_bool`

```

    def _test_insert_bool(self, suffix):
        """
```

[↑ Back to docs](test_insert_py_docs.md)

### `_test_insert_data_into_index_created_table`

```

    def _test_insert_data_into_index_created_table(self, suffix):
        # connect
```

[↑ Back to docs](test_insert_py_docs.md)

### `_test_insert_data_into_non_existent_table`

```

    def _test_insert_data_into_non_existent_table(self, suffix):
        # connect
```

[↑ Back to docs](test_insert_py_docs.md)

### `_test_insert_embedding`

```

    def _test_insert_embedding(self, suffix):
        """
```

[↑ Back to docs](test_insert_py_docs.md)

### `_test_insert_exceed_block_size`

```

    def _test_insert_exceed_block_size(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_insert_py_docs.md)

### `_test_insert_float16_bfloat16`

```

    def _test_insert_float16_bfloat16(self, suffix):
        """
```

[↑ Back to docs](test_insert_py_docs.md)

### `_test_insert_multivector`

```

    def _test_insert_multivector(self, suffix):
        """
```

[↑ Back to docs](test_insert_py_docs.md)

### `_test_insert_sparse`

```

    def _test_insert_sparse(self, suffix):
        """
```

[↑ Back to docs](test_insert_py_docs.md)

### `_test_insert_table_with_10000_columns`

```

    def _test_insert_table_with_10000_columns(self, suffix):
        # connect
```

[↑ Back to docs](test_insert_py_docs.md)

### `_test_insert_tensor`

```

    def _test_insert_tensor(self, suffix):
        """
```

[↑ Back to docs](test_insert_py_docs.md)

### `_test_insert_tensor_array`

```

    def _test_insert_tensor_array(self, suffix):
        """
```

[↑ Back to docs](test_insert_py_docs.md)

### `_test_insert_varchar`

```

    def _test_insert_varchar(self, suffix):
        """
```

[↑ Back to docs](test_insert_py_docs.md)

### `_test_insert_zero_column`

```

    def _test_insert_zero_column(self, suffix):
        # connect
```

[↑ Back to docs](test_insert_py_docs.md)

### `_test_read_after_shutdown`

```

    def _test_read_after_shutdown(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_insert_py_docs.md)

### `_test_version`

```
    def test_insert(self, suffix):
        # self.test_infinity_obj._test_version()
        self._test_insert_basic(suffix)
```

[↑ Back to docs](test_insert_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
