# Keywords Index: test_export.py

**Source:** `python/test_pysdk/test_export.py`
**Total Keywords:** 115

---


## A

### `abspath`

```
    generate_commas_enwiki, read_fvecs_file
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_export_py_docs.md)

### `assert`

```
        res = table_obj.import_data(test_csv_dir, import_options={"file_type": "csv", "delimiter" : "\t"})
        assert res.error_code == ErrorCode....
```

[↑ Back to docs](test_export_py_docs.md)


## B

### `body`

```
        db_obj.drop_table("test_export_csv"+suffix, ConflictType.Ignore)
        table_obj = db_obj.create_table("test_export_csv"+suffix, {"doctitle"...
```

[↑ Back to docs](test_export_py_docs.md)


## C

### `ConflictType`

```
from infinity.errors import ErrorCode
from infinity.common import ConflictType, InfinityException

```

[↑ Back to docs](test_export_py_docs.md)

### `class`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_export_py_docs.md)

### `cls`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
    else:
```

[↑ Back to docs](test_export_py_docs.md)

### `common`

```
import pytest
from common import common_values
import infinity
```

[↑ Back to docs](test_export_py_docs.md)

### `common_values`

```
import pytest
from common import common_values
import infinity
```

[↑ Back to docs](test_export_py_docs.md)

### `config`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_export_py_docs.md)

### `connect`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity.connect(uri)
    request.cls.uri = uri
```

[↑ Back to docs](test_export_py_docs.md)

### `copy_data`

```

from common.utils import generate_big_int_csv, copy_data, generate_big_rows_csv, generate_big_columns_csv, generate_fvecs, \
    generate_commas_enwi...
```

[↑ Back to docs](test_export_py_docs.md)

### `count`

```

def count_lines(file_path: str):
    with open(file_path, 'r') as file:
```

[↑ Back to docs](test_export_py_docs.md)

### `count_lines`

```

def count_lines(file_path: str):
    with open(file_path, 'r') as file:
```

[↑ Back to docs](test_export_py_docs.md)

### `create_table`

```
        db_obj.drop_table("test_export_csv"+suffix, ConflictType.Ignore)
        table_obj = db_obj.create_table("test_export_csv"+suffix, {"doctitle"...
```

[↑ Back to docs](test_export_py_docs.md)

### `csv`

```

from common.utils import generate_big_int_csv, copy_data, generate_big_rows_csv, generate_big_columns_csv, generate_fvecs, \
    generate_commas_enwi...
```

[↑ Back to docs](test_export_py_docs.md)

### `current_dir`

```
    generate_commas_enwiki, read_fvecs_file
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_export_py_docs.md)


## D

### `db_obj`

```

        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table("test_export_csv"+suffix, ConflictType.Ignore)
```

[↑ Back to docs](test_export_py_docs.md)

### `def`

```
@pytest.fixture(scope="class")
def http(request):
    return request.config.getoption("--http")
```

[↑ Back to docs](test_export_py_docs.md)

### `default_db`

```

        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table("test_export_csv"+suffix, ConflictType.Ignore)
```

[↑ Back to docs](test_export_py_docs.md)

### `delete_file`

```

def delete_file(file_path: str):
    if os.path.exists(file_path):
```

[↑ Back to docs](test_export_py_docs.md)

### `delimiter`

```
        table_obj = db_obj.create_table("test_export_csv"+suffix, {"doctitle": {"type": "varchar"}, "docdate": {"type": "varchar"}, "body": {"type": "...
```

[↑ Back to docs](test_export_py_docs.md)

### `dirname`

```
    generate_commas_enwiki, read_fvecs_file
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_export_py_docs.md)

### `disconnect`

```
    yield
    request.cls.infinity_obj.disconnect()

```

[↑ Back to docs](test_export_py_docs.md)

### `docdate`

```
        db_obj.drop_table("test_export_csv"+suffix, ConflictType.Ignore)
        table_obj = db_obj.create_table("test_export_csv"+suffix, {"doctitle"...
```

[↑ Back to docs](test_export_py_docs.md)

### `doctitle`

```
        db_obj.drop_table("test_export_csv"+suffix, ConflictType.Ignore)
        table_obj = db_obj.create_table("test_export_csv"+suffix, {"doctitle"...
```

[↑ Back to docs](test_export_py_docs.md)

### `drop_table`

```
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table("test_export_csv"+suffix, ConflictType.Ignore)
        table_o...
```

[↑ Back to docs](test_export_py_docs.md)


## E

### `Error`

```
import infinity
from infinity.errors import ErrorCode
from infinity.common import ConflictType, InfinityException
```

[↑ Back to docs](test_export_py_docs.md)

### `ErrorCode`

```
import infinity
from infinity.errors import ErrorCode
from infinity.common import ConflictType, InfinityException
```

[↑ Back to docs](test_export_py_docs.md)

### `else`

```
        request.cls.infinity_obj = infinity_http()
    else:
        uri = common_values.TEST_LOCAL_HOST
```

[↑ Back to docs](test_export_py_docs.md)

### `enwiki_embedding_9999`

```
    def test_export_csv(self, suffix):
        file_name = "enwiki_embedding_9999.csv"
        copy_data(file_name)
```

[↑ Back to docs](test_export_py_docs.md)

### `error_code`

```
        res = table_obj.import_data(test_csv_dir, import_options={"file_type": "csv", "delimiter" : "\t"})
        assert res.error_code == ErrorCode....
```

[↑ Back to docs](test_export_py_docs.md)

### `errors`

```
import infinity
from infinity.errors import ErrorCode
from infinity.common import ConflictType, InfinityException
```

[↑ Back to docs](test_export_py_docs.md)

### `exists`

```
def delete_file(file_path: str):
    if os.path.exists(file_path):
        os.remove(file_path)
```

[↑ Back to docs](test_export_py_docs.md)

### `export_data`

```
        delete_file(test_export_csv_file_path)
        res = table_obj.export_data(test_export_csv_file_path, {"file_type": "csv", "delimiter" : "\t"}...
```

[↑ Back to docs](test_export_py_docs.md)

### `extra_result`

```
        assert res.error_code == ErrorCode.OK
        res, extra_result = table_obj.output(["count(*)"]).to_pl()
        print(res)
```

[↑ Back to docs](test_export_py_docs.md)


## F

### `file`

```
from common.utils import generate_big_int_csv, copy_data, generate_big_rows_csv, generate_big_columns_csv, generate_fvecs, \
    generate_commas_enwik...
```

[↑ Back to docs](test_export_py_docs.md)

### `file_name`

```
    def test_export_csv(self, suffix):
        file_name = "enwiki_embedding_9999.csv"
        copy_data(file_name)
```

[↑ Back to docs](test_export_py_docs.md)

### `file_path`

```

def count_lines(file_path: str):
    with open(file_path, 'r') as file:
```

[↑ Back to docs](test_export_py_docs.md)

### `file_type`

```
        table_obj = db_obj.create_table("test_export_csv"+suffix, {"doctitle": {"type": "varchar"}, "docdate": {"type": "varchar"}, "body": {"type": "...
```

[↑ Back to docs](test_export_py_docs.md)

### `fixture`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_export_py_docs.md)

### `float`

```
        db_obj.drop_table("test_export_csv"+suffix, ConflictType.Ignore)
        table_obj = db_obj.create_table("test_export_csv"+suffix, {"doctitle"...
```

[↑ Back to docs](test_export_py_docs.md)

### `from`

```
import pytest
from common import common_values
import infinity
```

[↑ Back to docs](test_export_py_docs.md)

### `fvecs`

```

from common.utils import generate_big_int_csv, copy_data, generate_big_rows_csv, generate_big_columns_csv, generate_fvecs, \
    generate_commas_enwi...
```

[↑ Back to docs](test_export_py_docs.md)


## G

### `generate_big_columns_csv`

```

from common.utils import generate_big_int_csv, copy_data, generate_big_rows_csv, generate_big_columns_csv, generate_fvecs, \
    generate_commas_enwi...
```

[↑ Back to docs](test_export_py_docs.md)

### `generate_big_int_csv`

```

from common.utils import generate_big_int_csv, copy_data, generate_big_rows_csv, generate_big_columns_csv, generate_fvecs, \
    generate_commas_enwi...
```

[↑ Back to docs](test_export_py_docs.md)

### `generate_big_rows_csv`

```

from common.utils import generate_big_int_csv, copy_data, generate_big_rows_csv, generate_big_columns_csv, generate_fvecs, \
    generate_commas_enwi...
```

[↑ Back to docs](test_export_py_docs.md)

### `generate_commas_enwiki`

```
from common.utils import generate_big_int_csv, copy_data, generate_big_rows_csv, generate_big_columns_csv, generate_fvecs, \
    generate_commas_enwik...
```

[↑ Back to docs](test_export_py_docs.md)

### `generate_fvecs`

```

from common.utils import generate_big_int_csv, copy_data, generate_big_rows_csv, generate_big_columns_csv, generate_fvecs, \
    generate_commas_enwi...
```

[↑ Back to docs](test_export_py_docs.md)

### `get_database`

```

        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table("test_export_csv"+suffix, ConflictType.Ignore)
```

[↑ Back to docs](test_export_py_docs.md)

### `getoption`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_export_py_docs.md)


## H

### `http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http

```

[↑ Back to docs](test_export_py_docs.md)


## I

### `Ignore`

```
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table("test_export_csv"+suffix, ConflictType.Ignore)
        table_o...
```

[↑ Back to docs](test_export_py_docs.md)

### `InfinityException`

```
from infinity.errors import ErrorCode
from infinity.common import ConflictType, InfinityException

```

[↑ Back to docs](test_export_py_docs.md)

### `import`

```
import importlib
import sys
```

[↑ Back to docs](test_export_py_docs.md)

### `import_data`

```
        table_obj = db_obj.create_table("test_export_csv"+suffix, {"doctitle": {"type": "varchar"}, "docdate": {"type": "varchar"}, "body": {"type": "...
```

[↑ Back to docs](test_export_py_docs.md)

### `import_options`

```
        table_obj = db_obj.create_table("test_export_csv"+suffix, {"doctitle": {"type": "varchar"}, "docdate": {"type": "varchar"}, "body": {"type": "...
```

[↑ Back to docs](test_export_py_docs.md)

### `importlib`

```
import importlib
import sys
```

[↑ Back to docs](test_export_py_docs.md)

### `infinity`

```
from common import common_values
import infinity
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_export_py_docs.md)

### `infinity_http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http

```

[↑ Back to docs](test_export_py_docs.md)

### `infinity_obj`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
    else:
```

[↑ Back to docs](test_export_py_docs.md)

### `insert`

```
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http
```

[↑ Back to docs](test_export_py_docs.md)

### `integer`

```
        db_obj.drop_table("test_export_csv"+suffix, ConflictType.Ignore)
        table_obj = db_obj.create_table("test_export_csv"+suffix, {"doctitle"...
```

[↑ Back to docs](test_export_py_docs.md)


## J

### `jsonl`

```

    def test_export_jsonl(self, suffix):
        file_name = "enwiki_embedding_9999.csv"
```

[↑ Back to docs](test_export_py_docs.md)


## L

### `len`

```
        lines = file.readlines()
    return len(lines)

```

[↑ Back to docs](test_export_py_docs.md)

### `limit`

```
        table_obj = db_obj.create_table("test_export_csv"+suffix, {"doctitle": {"type": "varchar"}, "docdate": {"type": "varchar"}, "body": {"type": "...
```

[↑ Back to docs](test_export_py_docs.md)

### `lines`

```

def count_lines(file_path: str):
    with open(file_path, 'r') as file:
```

[↑ Back to docs](test_export_py_docs.md)


## M

### `mark`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_export_py_docs.md)


## N

### `node`

```
    def skip_setup_marker(self, request):
        request.node.skip_setup = True

```

[↑ Back to docs](test_export_py_docs.md)

### `not`

```
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
```

[↑ Back to docs](test_export_py_docs.md)

### `num`

```
        db_obj.drop_table("test_export_csv"+suffix, ConflictType.Ignore)
        table_obj = db_obj.create_table("test_export_csv"+suffix, {"doctitle"...
```

[↑ Back to docs](test_export_py_docs.md)


## O

### `offset`

```

        res = table_obj.export_data(test_export_csv_file_path, {"file_type": "csv", "delimiter" : "\t", "offset": 1000})
        assert res.error_cod...
```

[↑ Back to docs](test_export_py_docs.md)

### `open`

```
def count_lines(file_path: str):
    with open(file_path, 'r') as file:
        lines = file.readlines()
```

[↑ Back to docs](test_export_py_docs.md)

### `output`

```
        assert res.error_code == ErrorCode.OK
        res, extra_result = table_obj.output(["count(*)"]).to_pl()
        print(res)
```

[↑ Back to docs](test_export_py_docs.md)


## P

### `parent_dir`

```
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
```

[↑ Back to docs](test_export_py_docs.md)

### `part1`

```

        assert count_lines(test_export_csv_file_path+".part1") == 500
        delete_file(test_export_csv_file_path+".part1")
```

[↑ Back to docs](test_export_py_docs.md)

### `path`

```
    generate_commas_enwiki, read_fvecs_file
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_export_py_docs.md)

### `print`

```
        res, extra_result = table_obj.output(["count(*)"]).to_pl()
        print(res)

```

[↑ Back to docs](test_export_py_docs.md)

### `pytest`

```
import os
import pytest
from common import common_values
```

[↑ Back to docs](test_export_py_docs.md)


## R

### `read_fvecs_file`

```
from common.utils import generate_big_int_csv, copy_data, generate_big_rows_csv, generate_big_columns_csv, generate_fvecs, \
    generate_commas_enwik...
```

[↑ Back to docs](test_export_py_docs.md)

### `readlines`

```
    with open(file_path, 'r') as file:
        lines = file.readlines()
    return len(lines)
```

[↑ Back to docs](test_export_py_docs.md)

### `remove`

```
    if os.path.exists(file_path):
        os.remove(file_path)

```

[↑ Back to docs](test_export_py_docs.md)

### `request`

```
@pytest.fixture(scope="class")
def http(request):
    return request.config.getoption("--http")
```

[↑ Back to docs](test_export_py_docs.md)

### `res`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_export_py_docs.md)

### `return`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_export_py_docs.md)

### `row_limit`

```

        res = table_obj.export_data(test_export_csv_file_path, {"file_type": "csv", "delimiter" : "\t", "offset": 1000, "limit": 2000, "row_limit": 1...
```

[↑ Back to docs](test_export_py_docs.md)


## S

### `scope`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_export_py_docs.md)

### `self`

```
    @pytest.fixture
    def skip_setup_marker(self, request):
        request.node.skip_setup = True
```

[↑ Back to docs](test_export_py_docs.md)

### `setup_class`

```
@pytest.fixture(scope="class")
def setup_class(request, http):
    if http:
```

[↑ Back to docs](test_export_py_docs.md)

### `skip_setup`

```
    @pytest.fixture
    def skip_setup_marker(self, request):
        request.node.skip_setup = True
```

[↑ Back to docs](test_export_py_docs.md)

### `skip_setup_marker`

```
    @pytest.fixture
    def skip_setup_marker(self, request):
        request.node.skip_setup = True
```

[↑ Back to docs](test_export_py_docs.md)

### `str`

```

def count_lines(file_path: str):
    with open(file_path, 'r') as file:
```

[↑ Back to docs](test_export_py_docs.md)

### `suffix`

```
@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
class TestInfinity:
```

[↑ Back to docs](test_export_py_docs.md)

### `sys`

```
import importlib
import sys
import os
```

[↑ Back to docs](test_export_py_docs.md)


## T

### `TEST_LOCAL_HOST`

```
    if http:
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
```

[↑ Back to docs](test_export_py_docs.md)

### `TEST_TMP_DIR`

```

        test_csv_dir = common_values.TEST_TMP_DIR + file_name

```

[↑ Back to docs](test_export_py_docs.md)

### `TestInfinity`

```
@pytest.mark.usefixtures("suffix")
class TestInfinity:
    @pytest.fixture
```

[↑ Back to docs](test_export_py_docs.md)

### `True`

```
    def skip_setup_marker(self, request):
        request.node.skip_setup = True

```

[↑ Back to docs](test_export_py_docs.md)

### `table_obj`

```
        db_obj.drop_table("test_export_csv"+suffix, ConflictType.Ignore)
        table_obj = db_obj.create_table("test_export_csv"+suffix, {"doctitle"...
```

[↑ Back to docs](test_export_py_docs.md)

### `test_csv_dir`

```

        test_csv_dir = common_values.TEST_TMP_DIR + file_name

```

[↑ Back to docs](test_export_py_docs.md)

### `test_export_csv`

```

    def test_export_csv(self, suffix):
        file_name = "enwiki_embedding_9999.csv"
```

[↑ Back to docs](test_export_py_docs.md)

### `test_export_csv_file_path`

```

        test_export_csv_file_path = common_values.TEST_TMP_DIR + suffix +"test_export_csv.csv"
        delete_file(test_export_csv_file_path)
```

[↑ Back to docs](test_export_py_docs.md)

### `test_export_fvecs`

```

    def test_export_fvecs(self, suffix):
        file_name = "enwiki_embedding_9999.csv"
```

[↑ Back to docs](test_export_py_docs.md)

### `test_export_fvecs_file_path`

```

        test_export_fvecs_file_path = common_values.TEST_TMP_DIR + suffix + "test_export_fvecs.fvecs"
        delete_file(test_export_fvecs_file_path...
```

[↑ Back to docs](test_export_py_docs.md)

### `test_export_jsonl`

```

    def test_export_jsonl(self, suffix):
        file_name = "enwiki_embedding_9999.csv"
```

[↑ Back to docs](test_export_py_docs.md)

### `test_export_jsonl_file_path`

```

        test_export_jsonl_file_path = common_values.TEST_TMP_DIR + suffix + "test_export_jsonl.jsonl"
        delete_file(test_export_jsonl_file_path...
```

[↑ Back to docs](test_export_py_docs.md)

### `to_pl`

```
        assert res.error_code == ErrorCode.OK
        res, extra_result = table_obj.output(["count(*)"]).to_pl()
        print(res)
```

[↑ Back to docs](test_export_py_docs.md)

### `type`

```
        db_obj.drop_table("test_export_csv"+suffix, ConflictType.Ignore)
        table_obj = db_obj.create_table("test_export_csv"+suffix, {"doctitle"...
```

[↑ Back to docs](test_export_py_docs.md)


## U

### `uri`

```
    if http:
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
```

[↑ Back to docs](test_export_py_docs.md)

### `usefixtures`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_export_py_docs.md)

### `utils`

```

from common.utils import generate_big_int_csv, copy_data, generate_big_rows_csv, generate_big_columns_csv, generate_fvecs, \
    generate_commas_enwi...
```

[↑ Back to docs](test_export_py_docs.md)


## V

### `varchar`

```
        db_obj.drop_table("test_export_csv"+suffix, ConflictType.Ignore)
        table_obj = db_obj.create_table("test_export_csv"+suffix, {"doctitle"...
```

[↑ Back to docs](test_export_py_docs.md)

### `vec`

```

from common.utils import generate_big_int_csv, copy_data, generate_big_rows_csv, generate_big_columns_csv, generate_fvecs, \
    generate_commas_enwi...
```

[↑ Back to docs](test_export_py_docs.md)

### `vector`

```
        db_obj.drop_table("test_export_csv"+suffix, ConflictType.Ignore)
        table_obj = db_obj.create_table("test_export_csv"+suffix, {"doctitle"...
```

[↑ Back to docs](test_export_py_docs.md)


## W

### `with`

```
def count_lines(file_path: str):
    with open(file_path, 'r') as file:
        lines = file.readlines()
```

[↑ Back to docs](test_export_py_docs.md)


## Y

### `yield`

```
    request.cls.uri = uri
    yield
    request.cls.infinity_obj.disconnect()
```

[↑ Back to docs](test_export_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
