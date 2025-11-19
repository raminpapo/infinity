# Keywords Index: test_basic.py

**Source:** `python/test_pysdk/test_basic.py`
**Total Keywords:** 173

---


## A

### `abspath`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_basic_py_docs.md)

### `all`

```
        12.
        expect: all operations successfully
        """
```

[↑ Back to docs](test_basic_py_docs.md)

### `and`

```
import os
import pandas as pd
from numpy import dtype
```

[↑ Back to docs](test_basic_py_docs.md)

### `append`

```
            if db == "my_db"+suffix or db == "default_db":
                res_db_names.append(db)
        assert len(res_db_names) == 2
```

[↑ Back to docs](test_basic_py_docs.md)

### `assert`

```
        res = self.infinity_obj.disconnect()
        assert res.error_code == ErrorCode.OK

```

[↑ Back to docs](test_basic_py_docs.md)

### `assert_frame_equal`

```
        print(res)
        pd.testing.assert_frame_equal(res, pd.DataFrame({'(c1 + 0.1)': (1.1, 2.1)}).astype(
            {'(c1 + 0.1)': dtype('float...
```

[↑ Back to docs](test_basic_py_docs.md)

### `astype`

```
        print(res)
        pd.testing.assert_frame_equal(res, pd.DataFrame({'(c1 + 0.1)': (1.1, 2.1)}).astype(
            {'(c1 + 0.1)': dtype('float...
```

[↑ Back to docs](test_basic_py_docs.md)

### `autouse`

```
class TestInfinity:
    @pytest.fixture(autouse=True)
    def setup(self, http):
```

[↑ Back to docs](test_basic_py_docs.md)


## B

### `basic`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    def test_basic(self, check_data ,suffix):
  ...
```

[↑ Back to docs](test_basic_py_docs.md)


## C

### `ConflictType`

```
from infinity.errors import ErrorCode
from infinity.common import ConflictType

```

[↑ Back to docs](test_basic_py_docs.md)

### `can`

```
        with pytest.raises(Exception,
                           match=f"DB name '{db_name}' is not valid. It should start with a letter and can conta...
```

[↑ Back to docs](test_basic_py_docs.md)

### `check_data`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "embedding_int_dim3.csv",
                                             "data_dir": common_v...
```

[↑ Back to docs](test_basic_py_docs.md)

### `class`

```
@pytest.mark.usefixtures("suffix")
class TestInfinity:
    @pytest.fixture(autouse=True)
```

[↑ Back to docs](test_basic_py_docs.md)

### `common`

```
import pytest
from common import common_values
import infinity
```

[↑ Back to docs](test_basic_py_docs.md)

### `common_values`

```
import pytest
from common import common_values
import infinity
```

[↑ Back to docs](test_basic_py_docs.md)

### `connect`

```
            self.uri = common_values.TEST_LOCAL_HOST
            self.infinity_obj = infinity.connect(self.uri)

```

[↑ Back to docs](test_basic_py_docs.md)

### `constraints`

```
        table_obj = db_obj.create_table(
            "my_table1"+suffix, {"c1": {"type": "int", "constraints": ["primary key"]}}, ConflictType.Error)
...
```

[↑ Back to docs](test_basic_py_docs.md)

### `contain`

```
        with pytest.raises(Exception,
                           match=f"DB name '{db_name}' is not valid. It should start with a letter and can conta...
```

[↑ Back to docs](test_basic_py_docs.md)

### `copy_data`

```
from infinity_http import infinity_http
from common.utils import copy_data
import importlib
```

[↑ Back to docs](test_basic_py_docs.md)

### `create`

```

    def test_create_db_with_invalid_name(self):
        """
```

[↑ Back to docs](test_basic_py_docs.md)

### `create_database`

```
                           match=f"DB name '{db_name}' is not valid. It should start with a letter and can contain only letters, numbers and underscor...
```

[↑ Back to docs](test_basic_py_docs.md)

### `create_index`

```

        res = table_obj.create_index("my_index",
                                     index.IndexInfo("c1",
```

[↑ Back to docs](test_basic_py_docs.md)

### `create_table`

```
        db_obj.drop_table("my_table1"+suffix, ConflictType.Ignore)
        table_obj = db_obj.create_table(
            "my_table1"+suffix, {"c1": {"t...
```

[↑ Back to docs](test_basic_py_docs.md)

### `csv`

```

test_csv_file = "embedding_int_dim3.csv"
test_export_csv_file = "export_embedding_int_dim3.csv"
```

[↑ Back to docs](test_basic_py_docs.md)

### `current_dir`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_basic_py_docs.md)


## D

### `DataFrame`

```
        print(res)
        pd.testing.assert_frame_equal(res, pd.DataFrame({'(c1 + 0.1)': (1.1, 2.1)}).astype(
            {'(c1 + 0.1)': dtype('float...
```

[↑ Back to docs](test_basic_py_docs.md)

### `data_dir`

```
    @pytest.mark.parametrize("check_data", [{"file_name": "embedding_int_dim3.csv",
                                             "data_dir": common_va...
```

[↑ Back to docs](test_basic_py_docs.md)

### `db_name`

```

        db_name = ""
        with pytest.raises(Exception,
```

[↑ Back to docs](test_basic_py_docs.md)

### `db_names`

```
        assert res.error_code == ErrorCode.OK
        for db_name in res.db_names:
            if db_name == "my_db"+suffix:
```

[↑ Back to docs](test_basic_py_docs.md)

### `db_obj`

```
        # infinity
        db_obj = self.infinity_obj.create_database("my_db"+suffix, ConflictType.Error)
        assert db_obj is not None
```

[↑ Back to docs](test_basic_py_docs.md)

### `def`

```
    @pytest.fixture(autouse=True)
    def setup(self, http):
        if http:
```

[↑ Back to docs](test_basic_py_docs.md)

### `default_db`

```
        for db in res.db_names:
            if db == "my_db"+suffix or db == "default_db":
                res_db_names.append(db)
```

[↑ Back to docs](test_basic_py_docs.md)

### `dirname`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_basic_py_docs.md)

### `disconnect`

```
    def teardown(self):
        res = self.infinity_obj.disconnect()
        assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_basic_py_docs.md)

### `drop`

```
        3. list db
        4. drop db
        5. get db
```

[↑ Back to docs](test_basic_py_docs.md)

### `drop_database`

```
            if db_name == "my_db"+suffix:
                self.infinity_obj.drop_database(db_name, ConflictType.Error)

```

[↑ Back to docs](test_basic_py_docs.md)

### `drop_index`

```

        res = table_obj.drop_index("my_index")
        assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_basic_py_docs.md)

### `drop_table`

```
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table("my_table1"+suffix, ConflictType.Ignore)
        table_obj = d...
```

[↑ Back to docs](test_basic_py_docs.md)

### `dtype`

```
import pandas as pd
from numpy import dtype
import pytest
```

[↑ Back to docs](test_basic_py_docs.md)


## E

### `Error`

```
import infinity.index as index
from infinity.errors import ErrorCode
from infinity.common import ConflictType
```

[↑ Back to docs](test_basic_py_docs.md)

### `ErrorCode`

```
import infinity.index as index
from infinity.errors import ErrorCode
from infinity.common import ConflictType
```

[↑ Back to docs](test_basic_py_docs.md)

### `Exception`

```
        db_name = ""
        with pytest.raises(Exception,
                           match=f"DB name '{db_name}' is not valid. It should start with a...
```

[↑ Back to docs](test_basic_py_docs.md)

### `ef_construction`

```
                                                         "m": "16",
                                                         "ef_construction": "200",...
```

[↑ Back to docs](test_basic_py_docs.md)

### `else`

```
            self.infinity_obj = infinity_http()
        else:
            self.uri = common_values.TEST_LOCAL_HOST
```

[↑ Back to docs](test_basic_py_docs.md)

### `embedding_int_dim3`

```

test_csv_file = "embedding_int_dim3.csv"
test_export_csv_file = "export_embedding_int_dim3.csv"
```

[↑ Back to docs](test_basic_py_docs.md)

### `empty`

```
        target: test db name limitation
        method: create db with empty name
        expect: create db fail with error message
```

[↑ Back to docs](test_basic_py_docs.md)

### `encode`

```
                                                         "metric": "l2",
                                                         "encode": "lvq"
    ...
```

[↑ Back to docs](test_basic_py_docs.md)

### `error`

```
import infinity.index as index
from infinity.errors import ErrorCode
from infinity.common import ConflictType
```

[↑ Back to docs](test_basic_py_docs.md)

### `error_code`

```
        res = self.infinity_obj.disconnect()
        assert res.error_code == ErrorCode.OK

```

[↑ Back to docs](test_basic_py_docs.md)

### `errors`

```
import infinity.index as index
from infinity.errors import ErrorCode
from infinity.common import ConflictType
```

[↑ Back to docs](test_basic_py_docs.md)

### `exists`

```

        assert os.path.exists(common_values.TEST_TMP_DIR + test_csv_file)

```

[↑ Back to docs](test_basic_py_docs.md)

### `expect`

```
        method: connect server
        expect: connect and disconnect successfully
        """
```

[↑ Back to docs](test_basic_py_docs.md)

### `export`

```
test_csv_file = "embedding_int_dim3.csv"
test_export_csv_file = "export_embedding_int_dim3.csv"
test_export_csv_file_part = "export_embedding_int_dim3...
```

[↑ Back to docs](test_basic_py_docs.md)

### `export_data`

```
            os.remove(test_export_csv_file_path)
        res = table_obj.export_data(test_export_csv_file_path, {"file_type": "csv"})
        assert r...
```

[↑ Back to docs](test_basic_py_docs.md)

### `export_embedding_int_dim3`

```
test_csv_file = "embedding_int_dim3.csv"
test_export_csv_file = "export_embedding_int_dim3.csv"
test_export_csv_file_part = "export_embedding_int_dim3...
```

[↑ Back to docs](test_basic_py_docs.md)

### `export_embedding_int_dim3_part`

```
test_export_csv_file = "export_embedding_int_dim3.csv"
test_export_csv_file_part = "export_embedding_int_dim3_part.csv"
test_export_jsonl_file = "expo...
```

[↑ Back to docs](test_basic_py_docs.md)

### `export_table_obj`

```
        db_obj.drop_table("my_table_export"+suffix, ConflictType.Ignore)
        export_table_obj = db_obj.create_table("my_table_export"+suffix,
    ...
```

[↑ Back to docs](test_basic_py_docs.md)

### `extra_result`

```
        # search
        res, extra_result = table_obj.output(["c1 + 0.1"]).to_df()
        print(res)
```

[↑ Back to docs](test_basic_py_docs.md)


## F

### `fail`

```
        method: create db with empty name
        expect: create db fail with error message
        """
```

[↑ Back to docs](test_basic_py_docs.md)

### `file_name`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "embedding_int_dim3.csv",
                                             "data_dir": common_v...
```

[↑ Back to docs](test_basic_py_docs.md)

### `file_type`

```
            os.remove(test_export_csv_file_path)
        res = table_obj.export_data(test_export_csv_file_path, {"file_type": "csv"})
        assert r...
```

[↑ Back to docs](test_basic_py_docs.md)

### `filter`

```
        res, extra_result = table_obj.output(
            ["*"]).filter("c1 > 1").to_df()
        print(res)
```

[↑ Back to docs](test_basic_py_docs.md)

### `fixture`

```

@pytest.mark.usefixtures("http")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_basic_py_docs.md)

### `float`

```
        table_obj = db_obj.create_table(
            "my_table2"+suffix, {"c1": {"type": "vector,1024,float"}}, ConflictType.Error)
        assert tab...
```

[↑ Back to docs](test_basic_py_docs.md)

### `float32`

```
        pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (2,), 'c2': (2.2,)}).astype(
            {'c1': dtype('int32'), 'c2': dtype('float32')}...
```

[↑ Back to docs](test_basic_py_docs.md)

### `float64`

```
        pd.testing.assert_frame_equal(res, pd.DataFrame({'(c1 + 0.1)': (1.1, 2.1)}).astype(
            {'(c1 + 0.1)': dtype('float64')}))

```

[↑ Back to docs](test_basic_py_docs.md)

### `for`

```
        assert res.error_code == ErrorCode.OK
        for db_name in res.db_names:
            if db_name == "my_db"+suffix:
```

[↑ Back to docs](test_basic_py_docs.md)

### `from`

```
import pandas as pd
from numpy import dtype
import pytest
```

[↑ Back to docs](test_basic_py_docs.md)


## G

### `get`

```
        """
        target: test connect and disconnect server ok
        method: connect server
```

[↑ Back to docs](test_basic_py_docs.md)

### `get_database`

```

        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table("my_table1"+suffix, ConflictType.Ignore)
```

[↑ Back to docs](test_basic_py_docs.md)

### `get_table`

```

        table_obj = db_obj.get_table("my_table2"+suffix)
        assert table_obj
```

[↑ Back to docs](test_basic_py_docs.md)


## H

### `Hnsw`

```
                                     index.IndexInfo("c1",
                                                     index.IndexType.Hnsw,
                ...
```

[↑ Back to docs](test_basic_py_docs.md)

### `http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http
from common.utils import copy_data
```

[↑ Back to docs](test_basic_py_docs.md)


## I

### `Ignore`

```
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table("my_table1"+suffix, ConflictType.Ignore)
        table_obj = d...
```

[↑ Back to docs](test_basic_py_docs.md)

### `IndexInfo`

```
        res = table_obj.create_index("my_index",
                                     index.IndexInfo("c1",
                                          ...
```

[↑ Back to docs](test_basic_py_docs.md)

### `IndexType`

```
                                     index.IndexInfo("c1",
                                                     index.IndexType.Hnsw,
                ...
```

[↑ Back to docs](test_basic_py_docs.md)

### `import`

```
import sys
import os
```

[↑ Back to docs](test_basic_py_docs.md)

### `import_data`

```

        res = table_obj.import_data(common_values.TEST_TMP_DIR + test_csv_file)
        assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_basic_py_docs.md)

### `import_options`

```
        res = export_table_obj.import_data(common_values.TEST_TMP_DIR + suffix + test_export_jsonl_file,
                                           im...
```

[↑ Back to docs](test_basic_py_docs.md)

### `importlib`

```
from common.utils import copy_data
import importlib

```

[↑ Back to docs](test_basic_py_docs.md)

### `index`

```
import infinity
import infinity.index as index
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_basic_py_docs.md)

### `indirect`

```
    @pytest.mark.parametrize("check_data", [{"file_name": "embedding_int_dim3.csv",
                                             "data_dir": common_va...
```

[↑ Back to docs](test_basic_py_docs.md)

### `infinity`

```
from common import common_values
import infinity
import infinity.index as index
```

[↑ Back to docs](test_basic_py_docs.md)

### `infinity_http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http
from common.utils import copy_data
```

[↑ Back to docs](test_basic_py_docs.md)

### `infinity_obj`

```
            self.uri = common_values.TEST_LOCAL_HOST
            self.infinity_obj = infinity_http()
        else:
```

[↑ Back to docs](test_basic_py_docs.md)

### `insert`

```
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http
```

[↑ Back to docs](test_basic_py_docs.md)

### `int`

```

test_csv_file = "embedding_int_dim3.csv"
test_export_csv_file = "export_embedding_int_dim3.csv"
```

[↑ Back to docs](test_basic_py_docs.md)

### `int32`

```
        pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (2,), 'c2': (2.2,)}).astype(
            {'c1': dtype('int32'), 'c2': dtype('float32')}...
```

[↑ Back to docs](test_basic_py_docs.md)


## J

### `jsonl`

```
test_export_csv_file_part = "export_embedding_int_dim3_part.csv"
test_export_jsonl_file = "export_embedding_int_dim3.jsonl"
test_export_jsonl_file_par...
```

[↑ Back to docs](test_basic_py_docs.md)


## K

### `key`

```
        table_obj = db_obj.create_table(
            "my_table1"+suffix, {"c1": {"type": "int", "constraints": ["primary key"]}}, ConflictType.Error)
...
```

[↑ Back to docs](test_basic_py_docs.md)


## L

### `len`

```
                res_db_names.append(db)
        assert len(res_db_names) == 2

```

[↑ Back to docs](test_basic_py_docs.md)

### `letter`

```
        with pytest.raises(Exception,
                           match=f"DB name '{db_name}' is not valid. It should start with a letter and can conta...
```

[↑ Back to docs](test_basic_py_docs.md)

### `letters`

```
        with pytest.raises(Exception,
                           match=f"DB name '{db_name}' is not valid. It should start with a letter and can conta...
```

[↑ Back to docs](test_basic_py_docs.md)

### `limitation`

```
        """
        target: test db name limitation
        method: create db with empty name
```

[↑ Back to docs](test_basic_py_docs.md)

### `list`

```
        2. create db
        3. list db
        4. drop db
```

[↑ Back to docs](test_basic_py_docs.md)

### `list_databases`

```
        """
        res = self.infinity_obj.list_databases()
        assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_basic_py_docs.md)

### `list_tables`

```

        res = db_obj.list_tables()
        assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_basic_py_docs.md)

### `lvq`

```
                                                         "metric": "l2",
                                                         "encode": "lvq"
    ...
```

[↑ Back to docs](test_basic_py_docs.md)


## M

### `mark`

```

@pytest.mark.usefixtures("http")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_basic_py_docs.md)

### `match`

```
        with pytest.raises(Exception,
                           match=f"DB name '{db_name}' is not valid. It should start with a letter and can conta...
```

[↑ Back to docs](test_basic_py_docs.md)

### `message`

```
        method: create db with empty name
        expect: create db fail with error message
        """
```

[↑ Back to docs](test_basic_py_docs.md)

### `method`

```
        target: test connect and disconnect server ok
        method: connect server
        expect: connect and disconnect successfully
```

[↑ Back to docs](test_basic_py_docs.md)

### `metric`

```
                                                         "ef_construction": "200",
                                                         "metric": ...
```

[↑ Back to docs](test_basic_py_docs.md)

### `my_db`

```
        for db_name in res.db_names:
            if db_name == "my_db"+suffix:
                self.infinity_obj.drop_database(db_name, ConflictType.E...
```

[↑ Back to docs](test_basic_py_docs.md)

### `my_index`

```

        res = table_obj.create_index("my_index",
                                     index.IndexInfo("c1",
```

[↑ Back to docs](test_basic_py_docs.md)

### `my_table1`

```
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table("my_table1"+suffix, ConflictType.Ignore)
        table_obj = d...
```

[↑ Back to docs](test_basic_py_docs.md)

### `my_table2`

```
        # index
        db_obj.drop_table("my_table2"+suffix, ConflictType.Ignore)
        table_obj = db_obj.create_table(
```

[↑ Back to docs](test_basic_py_docs.md)

### `my_table3`

```
        # insert
        db_obj.drop_table("my_table3"+suffix, ConflictType.Ignore)
        table_obj = db_obj.create_table(
```

[↑ Back to docs](test_basic_py_docs.md)

### `my_table4`

```
        # import
        db_obj.drop_table("my_table4"+suffix, ConflictType.Ignore)
        table_obj = db_obj.create_table(
```

[↑ Back to docs](test_basic_py_docs.md)

### `my_table_export`

```

        db_obj.drop_table("my_table_export"+suffix, ConflictType.Ignore)
        export_table_obj = db_obj.create_table("my_table_export"+suffix,
```

[↑ Back to docs](test_basic_py_docs.md)


## N

### `None`

```
        db_obj = self.infinity_obj.create_database("my_db"+suffix, ConflictType.Error)
        assert db_obj is not None

```

[↑ Back to docs](test_basic_py_docs.md)

### `name`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_basic_py_docs.md)

### `not`

```
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
```

[↑ Back to docs](test_basic_py_docs.md)

### `numbers`

```
        with pytest.raises(Exception,
                           match=f"DB name '{db_name}' is not valid. It should start with a letter and can conta...
```

[↑ Back to docs](test_basic_py_docs.md)

### `numpy`

```
import pandas as pd
from numpy import dtype
import pytest
```

[↑ Back to docs](test_basic_py_docs.md)


## O

### `only`

```
        with pytest.raises(Exception,
                           match=f"DB name '{db_name}' is not valid. It should start with a letter and can conta...
```

[↑ Back to docs](test_basic_py_docs.md)

### `operation`

```
        """
        target: test basic operation
        method:
```

[↑ Back to docs](test_basic_py_docs.md)

### `operations`

```
        12.
        expect: all operations successfully
        """
```

[↑ Back to docs](test_basic_py_docs.md)

### `output`

```
        # search
        res, extra_result = table_obj.output(["c1 + 0.1"]).to_df()
        print(res)
```

[↑ Back to docs](test_basic_py_docs.md)


## P

### `pandas`

```
import os
import pandas as pd
from numpy import dtype
```

[↑ Back to docs](test_basic_py_docs.md)

### `parametrize`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "embedding_int_dim3.csv",
                                             "data_dir": common_v...
```

[↑ Back to docs](test_basic_py_docs.md)

### `parent_dir`

```
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
```

[↑ Back to docs](test_basic_py_docs.md)

### `path`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_basic_py_docs.md)

### `primary`

```
        table_obj = db_obj.create_table(
            "my_table1"+suffix, {"c1": {"type": "int", "constraints": ["primary key"]}}, ConflictType.Error)
...
```

[↑ Back to docs](test_basic_py_docs.md)

### `print`

```
        res, extra_result = table_obj.output(["c1 + 0.1"]).to_df()
        print(res)
        pd.testing.assert_frame_equal(res, pd.DataFrame({'(c1 + ...
```

[↑ Back to docs](test_basic_py_docs.md)

### `pytest`

```
from numpy import dtype
import pytest
from common import common_values
```

[↑ Back to docs](test_basic_py_docs.md)


## R

### `raises`

```
        db_name = ""
        with pytest.raises(Exception,
                           match=f"DB name '{db_name}' is not valid. It should start with a...
```

[↑ Back to docs](test_basic_py_docs.md)

### `remove`

```
        if os.path.exists(test_export_csv_file_path):
            os.remove(test_export_csv_file_path)
        res = table_obj.export_data(test_export...
```

[↑ Back to docs](test_basic_py_docs.md)

### `res`

```

@pytest.mark.usefixtures("http")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_basic_py_docs.md)

### `res_db_names`

```

        res_db_names = []
        for db in res.db_names:
```

[↑ Back to docs](test_basic_py_docs.md)


## S

### `search`

```
        9. drop index
        10. insert and search
        11. import and search
```

[↑ Back to docs](test_basic_py_docs.md)

### `self`

```
    @pytest.fixture(autouse=True)
    def setup(self, http):
        if http:
```

[↑ Back to docs](test_basic_py_docs.md)

### `server`

```
        """
        target: test connect and disconnect server ok
        method: connect server
```

[↑ Back to docs](test_basic_py_docs.md)

### `setup`

```
    @pytest.fixture(autouse=True)
    def setup(self, http):
        if http:
```

[↑ Back to docs](test_basic_py_docs.md)

### `should`

```
        with pytest.raises(Exception,
                           match=f"DB name '{db_name}' is not valid. It should start with a letter and can conta...
```

[↑ Back to docs](test_basic_py_docs.md)

### `start`

```
        with pytest.raises(Exception,
                           match=f"DB name '{db_name}' is not valid. It should start with a letter and can conta...
```

[↑ Back to docs](test_basic_py_docs.md)

### `successfully`

```
        method: connect server
        expect: connect and disconnect successfully
        """
```

[↑ Back to docs](test_basic_py_docs.md)

### `suffix`

```
@pytest.mark.usefixtures("http")
@pytest.mark.usefixtures("suffix")
class TestInfinity:
```

[↑ Back to docs](test_basic_py_docs.md)

### `sys`

```
import sys
import os
```

[↑ Back to docs](test_basic_py_docs.md)


## T

### `TEST_LOCAL_HOST`

```
        if http:
            self.uri = common_values.TEST_LOCAL_HOST
            self.infinity_obj = infinity_http()
```

[↑ Back to docs](test_basic_py_docs.md)

### `TEST_TMP_DIR`

```
    @pytest.mark.parametrize("check_data", [{"file_name": "embedding_int_dim3.csv",
                                             "data_dir": common_va...
```

[↑ Back to docs](test_basic_py_docs.md)

### `TestInfinity`

```
@pytest.mark.usefixtures("suffix")
class TestInfinity:
    @pytest.fixture(autouse=True)
```

[↑ Back to docs](test_basic_py_docs.md)

### `True`

```
class TestInfinity:
    @pytest.fixture(autouse=True)
    def setup(self, http):
```

[↑ Back to docs](test_basic_py_docs.md)

### `table`

```
        5. get db
        6. create table
        7. drop table
```

[↑ Back to docs](test_basic_py_docs.md)

### `table_obj`

```
        db_obj.drop_table("my_table1"+suffix, ConflictType.Ignore)
        table_obj = db_obj.create_table(
            "my_table1"+suffix, {"c1": {"t...
```

[↑ Back to docs](test_basic_py_docs.md)

### `target`

```
        """
        target: test connect and disconnect server ok
        method: connect server
```

[↑ Back to docs](test_basic_py_docs.md)

### `teardown`

```

    def teardown(self):
        res = self.infinity_obj.disconnect()
```

[↑ Back to docs](test_basic_py_docs.md)

### `test`

```
from numpy import dtype
import pytest
from common import common_values
```

[↑ Back to docs](test_basic_py_docs.md)

### `test_basic`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    def test_basic(self, check_data ,suffix):
  ...
```

[↑ Back to docs](test_basic_py_docs.md)

### `test_connection`

```
    #     self.test_infinity_obj._test_version()
    def test_connection(self):
        """
```

[↑ Back to docs](test_basic_py_docs.md)

### `test_create_db_with_invalid_name`

```

    def test_create_db_with_invalid_name(self):
        """
```

[↑ Back to docs](test_basic_py_docs.md)

### `test_csv_file`

```

test_csv_file = "embedding_int_dim3.csv"
test_export_csv_file = "export_embedding_int_dim3.csv"
```

[↑ Back to docs](test_basic_py_docs.md)

### `test_export_csv_file`

```
test_csv_file = "embedding_int_dim3.csv"
test_export_csv_file = "export_embedding_int_dim3.csv"
test_export_csv_file_part = "export_embedding_int_dim3...
```

[↑ Back to docs](test_basic_py_docs.md)

### `test_export_csv_file_part`

```
test_export_csv_file = "export_embedding_int_dim3.csv"
test_export_csv_file_part = "export_embedding_int_dim3_part.csv"
test_export_jsonl_file = "expo...
```

[↑ Back to docs](test_basic_py_docs.md)

### `test_export_csv_file_path`

```
        # export
        test_export_csv_file_path = common_values.TEST_TMP_DIR + suffix + test_export_csv_file
        if os.path.exists(test_export_...
```

[↑ Back to docs](test_basic_py_docs.md)

### `test_export_jsonl_file`

```
test_export_csv_file_part = "export_embedding_int_dim3_part.csv"
test_export_jsonl_file = "export_embedding_int_dim3.jsonl"
test_export_jsonl_file_par...
```

[↑ Back to docs](test_basic_py_docs.md)

### `test_export_jsonl_file_part`

```
test_export_jsonl_file = "export_embedding_int_dim3.jsonl"
test_export_jsonl_file_part = "export_embedding_int_dim3_part.jsonl"

```

[↑ Back to docs](test_basic_py_docs.md)

### `test_infinity_obj`

```
    # def test_version(self):
    #     self.test_infinity_obj._test_version()
    def test_connection(self):
```

[↑ Back to docs](test_basic_py_docs.md)

### `test_version`

```

    # def test_version(self):
    #     self.test_infinity_obj._test_version()
```

[↑ Back to docs](test_basic_py_docs.md)

### `testing`

```
        print(res)
        pd.testing.assert_frame_equal(res, pd.DataFrame({'(c1 + 0.1)': (1.1, 2.1)}).astype(
            {'(c1 + 0.1)': dtype('float...
```

[↑ Back to docs](test_basic_py_docs.md)

### `to_df`

```
        # search
        res, extra_result = table_obj.output(["c1 + 0.1"]).to_df()
        print(res)
```

[↑ Back to docs](test_basic_py_docs.md)

### `type`

```
import pandas as pd
from numpy import dtype
import pytest
```

[↑ Back to docs](test_basic_py_docs.md)


## U

### `underscores`

```
        with pytest.raises(Exception,
                           match=f"DB name '{db_name}' is not valid. It should start with a letter and can conta...
```

[↑ Back to docs](test_basic_py_docs.md)

### `uri`

```
        if http:
            self.uri = common_values.TEST_LOCAL_HOST
            self.infinity_obj = infinity_http()
```

[↑ Back to docs](test_basic_py_docs.md)

### `usefixtures`

```

@pytest.mark.usefixtures("http")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_basic_py_docs.md)

### `utils`

```
from infinity_http import infinity_http
from common.utils import copy_data
import importlib
```

[↑ Back to docs](test_basic_py_docs.md)


## V

### `valid`

```

    def test_create_db_with_invalid_name(self):
        """
```

[↑ Back to docs](test_basic_py_docs.md)

### `vector`

```
        table_obj = db_obj.create_table(
            "my_table2"+suffix, {"c1": {"type": "vector,1024,float"}}, ConflictType.Error)
        assert tab...
```

[↑ Back to docs](test_basic_py_docs.md)


## W

### `with`

```

    def test_create_db_with_invalid_name(self):
        """
```

[↑ Back to docs](test_basic_py_docs.md)


## _

### `_create_timestamp`

```
        res = table_obj.export_data(common_values.TEST_TMP_DIR + suffix + test_export_csv_file_part, {"file_type": "csv"},
                           ...
```

[↑ Back to docs](test_basic_py_docs.md)

### `_delete_timestamp`

```
        res = table_obj.export_data(common_values.TEST_TMP_DIR + suffix + test_export_csv_file_part, {"file_type": "csv"},
                           ...
```

[↑ Back to docs](test_basic_py_docs.md)

### `_row_id`

```
        res = table_obj.export_data(common_values.TEST_TMP_DIR + suffix + test_export_csv_file_part, {"file_type": "csv"},
                           ...
```

[↑ Back to docs](test_basic_py_docs.md)

### `_test_version`

```
    # def test_version(self):
    #     self.test_infinity_obj._test_version()
    def test_connection(self):
```

[↑ Back to docs](test_basic_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
