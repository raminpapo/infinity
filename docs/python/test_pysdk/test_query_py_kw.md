# Keywords Index: test_query.py

**Source:** `python/test_pysdk/test_query.py`
**Total Keywords:** 114

---


## A

### `Algal`

```
        res = table.insert(
            [{"num": 2, "body": "publisher=US National Office for Harmful Algal Blooms", "vec": [4.0] * 5}])
        asser...
```

[↑ Back to docs](test_query_py_docs.md)

### `abspath`

```
from infinity.common import ConflictType
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_query_py_docs.md)

### `and`

```
        res = table.insert(
            [{"num": 1, "body": "undesirable, unnecessary, and harmful", "vec": [1.0] * 5}])
        assert res.error_code...
```

[↑ Back to docs](test_query_py_docs.md)

### `assert`

```
            [{"num": 1, "body": "undesirable, unnecessary, and harmful", "vec": [1.0] * 5}])
        assert res.error_code == ErrorCode.OK
        res...
```

[↑ Back to docs](test_query_py_docs.md)


## B

### `Blooms`

```
        res = table.insert(
            [{"num": 2, "body": "publisher=US National Office for Harmful Algal Blooms", "vec": [4.0] * 5}])
        asser...
```

[↑ Back to docs](test_query_py_docs.md)

### `body`

```
            "my_table", {
                "num": {"type": "integer"}, "body": {"type": "varchar"}, "vec": {"type": "vector,5,float"}},
            Con...
```

[↑ Back to docs](test_query_py_docs.md)

### `builder`

```
from infinity.remote_thrift.db import RemoteDatabase
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
from infinity.remote_...
```

[↑ Back to docs](test_query_py_docs.md)


## C

### `ConflictType`

```
from infinity.remote_thrift.table import RemoteTable
from infinity.common import ConflictType
current_dir = os.path.dirname(os.path.abspath(__file__))
```

[↑ Back to docs](test_query_py_docs.md)

### `Create`

```

        # Create a query builder
        query_builder = InfinityThriftQueryBuilder(table)
```

[↑ Back to docs](test_query_py_docs.md)

### `case`

```
        res = table.insert(
            [{"num": 3, "body": "in the case of plants, growth and chemical", "vec": [7.0] * 5}])
        assert res.error...
```

[↑ Back to docs](test_query_py_docs.md)

### `chemical`

```
        res = table.insert(
            [{"num": 3, "body": "in the case of plants, growth and chemical", "vec": [7.0] * 5}])
        assert res.error...
```

[↑ Back to docs](test_query_py_docs.md)

### `class`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_query_py_docs.md)

### `client`

```
from infinity.errors import ErrorCode
from infinity.remote_thrift.client import ThriftInfinityClient
from infinity.remote_thrift.db import RemoteDatab...
```

[↑ Back to docs](test_query_py_docs.md)

### `cls`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
    else:
```

[↑ Back to docs](test_query_py_docs.md)

### `common`

```
import pytest
from common import common_values
import infinity
```

[↑ Back to docs](test_query_py_docs.md)

### `common_values`

```
import pytest
from common import common_values
import infinity
```

[↑ Back to docs](test_query_py_docs.md)

### `config`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_query_py_docs.md)

### `conflict_type`

```
        db = RemoteDatabase(conn, "default_db")
        db.drop_table("my_table", conflict_type=ConflictType.Ignore)
        db.create_table(
```

[↑ Back to docs](test_query_py_docs.md)

### `conn`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity.connect(uri)
    request.cls.uri = uri
```

[↑ Back to docs](test_query_py_docs.md)

### `connect`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity.connect(uri)
    request.cls.uri = uri
```

[↑ Back to docs](test_query_py_docs.md)

### `create_index`

```

        res = table.create_index("my_index",
                                 index.IndexInfo("body",
```

[↑ Back to docs](test_query_py_docs.md)

### `create_table`

```
        db.drop_table("my_table", conflict_type=ConflictType.Ignore)
        db.create_table(
            "my_table", {
```

[↑ Back to docs](test_query_py_docs.md)

### `current_dir`

```
from infinity.common import ConflictType
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_query_py_docs.md)


## D

### `db_obj`

```
        # connect
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table("test_query_builder",
```

[↑ Back to docs](test_query_py_docs.md)

### `def`

```
@pytest.fixture(scope="class")
def http(request):
    return request.config.getoption("--http")
```

[↑ Back to docs](test_query_py_docs.md)

### `default_db`

```
        conn = ThriftInfinityClient(common_values.TEST_LOCAL_HOST)
        db = RemoteDatabase(conn, "default_db")
        db.drop_table("my_table", c...
```

[↑ Back to docs](test_query_py_docs.md)

### `dirname`

```
from infinity.common import ConflictType
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_query_py_docs.md)

### `disconnect`

```
    yield
    request.cls.infinity_obj.disconnect()

```

[↑ Back to docs](test_query_py_docs.md)

### `drop_index`

```
        print(res)
        res = table.drop_index("my_index", ConflictType.Error)
        assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_query_py_docs.md)

### `drop_table`

```
        db = RemoteDatabase(conn, "default_db")
        db.drop_table("my_table", conflict_type=ConflictType.Ignore)
        db.create_table(
```

[↑ Back to docs](test_query_py_docs.md)


## E

### `Error`

```
import infinity.index as index
from infinity.errors import ErrorCode
from infinity.remote_thrift.client import ThriftInfinityClient
```

[↑ Back to docs](test_query_py_docs.md)

### `ErrorCode`

```
import infinity.index as index
from infinity.errors import ErrorCode
from infinity.remote_thrift.client import ThriftInfinityClient
```

[↑ Back to docs](test_query_py_docs.md)

### `else`

```
        request.cls.infinity_obj = infinity_http()
    else:
        uri = common_values.TEST_LOCAL_HOST
```

[↑ Back to docs](test_query_py_docs.md)

### `error_code`

```
            [{"num": 1, "body": "undesirable, unnecessary, and harmful", "vec": [1.0] * 5}])
        assert res.error_code == ErrorCode.OK
        res...
```

[↑ Back to docs](test_query_py_docs.md)

### `errors`

```
import infinity.index as index
from infinity.errors import ErrorCode
from infinity.remote_thrift.client import ThriftInfinityClient
```

[↑ Back to docs](test_query_py_docs.md)

### `extra_result`

```
        query_builder.fusion(method='rrf', topn=10, fusion_params=None)
        res, extra_result = query_builder.to_df()
        print(res)
```

[↑ Back to docs](test_query_py_docs.md)


## F

### `FullText`

```
                                 index.IndexInfo("body",
                                                 index.IndexType.FullText),
                 ...
```

[↑ Back to docs](test_query_py_docs.md)

### `fixture`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_query_py_docs.md)

### `float`

```
            "my_table", {
                "num": {"type": "integer"}, "body": {"type": "varchar"}, "vec": {"type": "vector,5,float"}},
            Con...
```

[↑ Back to docs](test_query_py_docs.md)

### `for`

```
        res = table.insert(
            [{"num": 2, "body": "publisher=US National Office for Harmful Algal Blooms", "vec": [4.0] * 5}])
        asser...
```

[↑ Back to docs](test_query_py_docs.md)

### `from`

```
import pytest
from common import common_values
import infinity
```

[↑ Back to docs](test_query_py_docs.md)

### `fusion`

```
        query_builder.match_text('body', 'harmful', 2, None)
        query_builder.fusion(method='rrf', topn=10, fusion_params=None)
        res, extr...
```

[↑ Back to docs](test_query_py_docs.md)

### `fusion_params`

```
        query_builder.match_text('body', 'harmful', 2, None)
        query_builder.fusion(method='rrf', topn=10, fusion_params=None)
        res, extr...
```

[↑ Back to docs](test_query_py_docs.md)


## G

### `get_database`

```
        # connect
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table("test_query_builder",
```

[↑ Back to docs](test_query_py_docs.md)

### `getoption`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_query_py_docs.md)

### `growth`

```
        res = table.insert(
            [{"num": 3, "body": "in the case of plants, growth and chemical", "vec": [7.0] * 5}])
        assert res.error...
```

[↑ Back to docs](test_query_py_docs.md)


## H

### `Harmful`

```
        res = table.insert(
            [{"num": 2, "body": "publisher=US National Office for Harmful Algal Blooms", "vec": [4.0] * 5}])
        asser...
```

[↑ Back to docs](test_query_py_docs.md)

### `harmful`

```
        res = table.insert(
            [{"num": 1, "body": "undesirable, unnecessary, and harmful", "vec": [1.0] * 5}])
        assert res.error_code...
```

[↑ Back to docs](test_query_py_docs.md)

### `http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http

```

[↑ Back to docs](test_query_py_docs.md)


## I

### `Ignore`

```
        db = RemoteDatabase(conn, "default_db")
        db.drop_table("my_table", conflict_type=ConflictType.Ignore)
        db.create_table(
```

[↑ Back to docs](test_query_py_docs.md)

### `IndexInfo`

```
        res = table.create_index("my_index",
                                 index.IndexInfo("body",
                                                ...
```

[↑ Back to docs](test_query_py_docs.md)

### `IndexType`

```
                                 index.IndexInfo("body",
                                                 index.IndexType.FullText),
                 ...
```

[↑ Back to docs](test_query_py_docs.md)

### `InfinityThriftQueryBuilder`

```
from infinity.remote_thrift.db import RemoteDatabase
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
from infinity.remote_...
```

[↑ Back to docs](test_query_py_docs.md)

### `import`

```
import importlib
import sys
```

[↑ Back to docs](test_query_py_docs.md)

### `importlib`

```
import importlib
import sys
```

[↑ Back to docs](test_query_py_docs.md)

### `index`

```
import infinity
import infinity.index as index
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_query_py_docs.md)

### `infinity`

```
from common import common_values
import infinity
import infinity.index as index
```

[↑ Back to docs](test_query_py_docs.md)

### `infinity_http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http

```

[↑ Back to docs](test_query_py_docs.md)

### `infinity_obj`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
    else:
```

[↑ Back to docs](test_query_py_docs.md)

### `insert`

```
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http
```

[↑ Back to docs](test_query_py_docs.md)

### `int`

```
            "my_table", {
                "num": {"type": "integer"}, "body": {"type": "varchar"}, "vec": {"type": "vector,5,float"}},
            Con...
```

[↑ Back to docs](test_query_py_docs.md)

### `integer`

```
            "my_table", {
                "num": {"type": "integer"}, "body": {"type": "varchar"}, "vec": {"type": "vector,5,float"}},
            Con...
```

[↑ Back to docs](test_query_py_docs.md)


## M

### `mark`

```

@pytest.mark.usefixtures("setup_class")
class TestInfinity:
```

[↑ Back to docs](test_query_py_docs.md)

### `match_dense`

```
        query_builder.output(["num", "body"])
        query_builder.match_dense('vec', [3.0] * 5, 'float', 'ip', 2)
        query_builder.match_text('...
```

[↑ Back to docs](test_query_py_docs.md)

### `match_text`

```
        query_builder.match_dense('vec', [3.0] * 5, 'float', 'ip', 2)
        query_builder.match_text('body', 'harmful', 2, None)
        query_build...
```

[↑ Back to docs](test_query_py_docs.md)

### `method`

```
        query_builder.match_text('body', 'harmful', 2, None)
        query_builder.fusion(method='rrf', topn=10, fusion_params=None)
        res, extr...
```

[↑ Back to docs](test_query_py_docs.md)

### `my_index`

```

        res = table.create_index("my_index",
                                 index.IndexInfo("body",
```

[↑ Back to docs](test_query_py_docs.md)

### `my_table`

```
        db = RemoteDatabase(conn, "default_db")
        db.drop_table("my_table", conflict_type=ConflictType.Ignore)
        db.create_table(
```

[↑ Back to docs](test_query_py_docs.md)


## N

### `National`

```
        res = table.insert(
            [{"num": 2, "body": "publisher=US National Office for Harmful Algal Blooms", "vec": [4.0] * 5}])
        asser...
```

[↑ Back to docs](test_query_py_docs.md)

### `None`

```
        query_builder.match_dense('vec', [3.0] * 5, 'float', 'ip', 2)
        query_builder.match_text('body', 'harmful', 2, None)
        query_build...
```

[↑ Back to docs](test_query_py_docs.md)

### `not`

```
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
```

[↑ Back to docs](test_query_py_docs.md)

### `num`

```
            "my_table", {
                "num": {"type": "integer"}, "body": {"type": "varchar"}, "vec": {"type": "vector,5,float"}},
            Con...
```

[↑ Back to docs](test_query_py_docs.md)


## O

### `Office`

```
        res = table.insert(
            [{"num": 2, "body": "publisher=US National Office for Harmful Algal Blooms", "vec": [4.0] * 5}])
        asser...
```

[↑ Back to docs](test_query_py_docs.md)

### `output`

```
        query_builder = InfinityThriftQueryBuilder(table)
        query_builder.output(["num", "body"])
        query_builder.match_dense('vec', [3.0]...
```

[↑ Back to docs](test_query_py_docs.md)


## P

### `parent_dir`

```
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
```

[↑ Back to docs](test_query_py_docs.md)

### `path`

```
from infinity.common import ConflictType
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_query_py_docs.md)

### `plants`

```
        res = table.insert(
            [{"num": 3, "body": "in the case of plants, growth and chemical", "vec": [7.0] * 5}])
        assert res.error...
```

[↑ Back to docs](test_query_py_docs.md)

### `print`

```
        res, extra_result = query_builder.to_df()
        print(res)
        res = table.drop_index("my_index", ConflictType.Error)
```

[↑ Back to docs](test_query_py_docs.md)

### `publisher`

```
        res = table.insert(
            [{"num": 2, "body": "publisher=US National Office for Harmful Algal Blooms", "vec": [4.0] * 5}])
        asser...
```

[↑ Back to docs](test_query_py_docs.md)

### `pytest`

```
import os
import pytest
from common import common_values
```

[↑ Back to docs](test_query_py_docs.md)


## Q

### `query`

```
from infinity.remote_thrift.db import RemoteDatabase
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
from infinity.remote_...
```

[↑ Back to docs](test_query_py_docs.md)

### `query_builder`

```
from infinity.remote_thrift.db import RemoteDatabase
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
from infinity.remote_...
```

[↑ Back to docs](test_query_py_docs.md)


## R

### `RemoteDatabase`

```
from infinity.remote_thrift.client import ThriftInfinityClient
from infinity.remote_thrift.db import RemoteDatabase
from infinity.remote_thrift.query_...
```

[↑ Back to docs](test_query_py_docs.md)

### `RemoteTable`

```
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
from infinity.remote_thrift.table import RemoteTable
from infinity.common ...
```

[↑ Back to docs](test_query_py_docs.md)

### `remote_thrift`

```
from infinity.errors import ErrorCode
from infinity.remote_thrift.client import ThriftInfinityClient
from infinity.remote_thrift.db import RemoteDatab...
```

[↑ Back to docs](test_query_py_docs.md)

### `request`

```
@pytest.fixture(scope="class")
def http(request):
    return request.config.getoption("--http")
```

[↑ Back to docs](test_query_py_docs.md)

### `res`

```

@pytest.mark.usefixtures("setup_class")
class TestInfinity:
```

[↑ Back to docs](test_query_py_docs.md)

### `return`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_query_py_docs.md)

### `rrf`

```
        query_builder.match_text('body', 'harmful', 2, None)
        query_builder.fusion(method='rrf', topn=10, fusion_params=None)
        res, extr...
```

[↑ Back to docs](test_query_py_docs.md)


## S

### `scope`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_query_py_docs.md)

### `self`

```
    @pytest.mark.usefixtures("skip_if_http")
    def test_query(self):
        conn = ThriftInfinityClient(common_values.TEST_LOCAL_HOST)
```

[↑ Back to docs](test_query_py_docs.md)

### `setup_class`

```
@pytest.fixture(scope="class")
def setup_class(request, http):
    if http:
```

[↑ Back to docs](test_query_py_docs.md)

### `skip_if_http`

```
    @pytest.mark.usefixtures("skip_if_local_infinity")
    @pytest.mark.usefixtures("skip_if_http")
    def test_query(self):
```

[↑ Back to docs](test_query_py_docs.md)

### `skip_if_local_infinity`

```
class TestInfinity:
    @pytest.mark.usefixtures("skip_if_local_infinity")
    @pytest.mark.usefixtures("skip_if_http")
```

[↑ Back to docs](test_query_py_docs.md)

### `sys`

```
import importlib
import sys
import os
```

[↑ Back to docs](test_query_py_docs.md)


## T

### `TEST_LOCAL_HOST`

```
    if http:
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
```

[↑ Back to docs](test_query_py_docs.md)

### `TestInfinity`

```
@pytest.mark.usefixtures("setup_class")
class TestInfinity:
    @pytest.mark.usefixtures("skip_if_local_infinity")
```

[↑ Back to docs](test_query_py_docs.md)

### `ThriftInfinityClient`

```
from infinity.errors import ErrorCode
from infinity.remote_thrift.client import ThriftInfinityClient
from infinity.remote_thrift.db import RemoteDatab...
```

[↑ Back to docs](test_query_py_docs.md)

### `table`

```
from infinity.remote_thrift.query_builder import InfinityThriftQueryBuilder
from infinity.remote_thrift.table import RemoteTable
from infinity.common ...
```

[↑ Back to docs](test_query_py_docs.md)

### `table_obj`

```
                          conflict_type=ConflictType.Ignore)
        table_obj = db_obj.create_table(
            "test_query_builder", {"c1": {"type"...
```

[↑ Back to docs](test_query_py_docs.md)

### `test_query`

```
    @pytest.mark.usefixtures("skip_if_http")
    def test_query(self):
        conn = ThriftInfinityClient(common_values.TEST_LOCAL_HOST)
```

[↑ Back to docs](test_query_py_docs.md)

### `test_query_builder`

```
    @pytest.mark.usefixtures("skip_if_http")
    def test_query_builder(self):
        # connect
```

[↑ Back to docs](test_query_py_docs.md)

### `the`

```
        res = table.insert(
            [{"num": 3, "body": "in the case of plants, growth and chemical", "vec": [7.0] * 5}])
        assert res.error...
```

[↑ Back to docs](test_query_py_docs.md)

### `to_df`

```
        query_builder.fusion(method='rrf', topn=10, fusion_params=None)
        res, extra_result = query_builder.to_df()
        print(res)
```

[↑ Back to docs](test_query_py_docs.md)

### `topn`

```
        query_builder.match_text('body', 'harmful', 2, None)
        query_builder.fusion(method='rrf', topn=10, fusion_params=None)
        res, extr...
```

[↑ Back to docs](test_query_py_docs.md)

### `type`

```
        db = RemoteDatabase(conn, "default_db")
        db.drop_table("my_table", conflict_type=ConflictType.Ignore)
        db.create_table(
```

[↑ Back to docs](test_query_py_docs.md)


## U

### `undesirable`

```
        res = table.insert(
            [{"num": 1, "body": "undesirable, unnecessary, and harmful", "vec": [1.0] * 5}])
        assert res.error_code...
```

[↑ Back to docs](test_query_py_docs.md)

### `unnecessary`

```
        res = table.insert(
            [{"num": 1, "body": "undesirable, unnecessary, and harmful", "vec": [1.0] * 5}])
        assert res.error_code...
```

[↑ Back to docs](test_query_py_docs.md)

### `uri`

```
    if http:
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
```

[↑ Back to docs](test_query_py_docs.md)

### `usefixtures`

```

@pytest.mark.usefixtures("setup_class")
class TestInfinity:
```

[↑ Back to docs](test_query_py_docs.md)


## V

### `varchar`

```
            "my_table", {
                "num": {"type": "integer"}, "body": {"type": "varchar"}, "vec": {"type": "vector,5,float"}},
            Con...
```

[↑ Back to docs](test_query_py_docs.md)

### `vec`

```
            "my_table", {
                "num": {"type": "integer"}, "body": {"type": "varchar"}, "vec": {"type": "vector,5,float"}},
            Con...
```

[↑ Back to docs](test_query_py_docs.md)

### `vector`

```
            "my_table", {
                "num": {"type": "integer"}, "body": {"type": "varchar"}, "vec": {"type": "vector,5,float"}},
            Con...
```

[↑ Back to docs](test_query_py_docs.md)


## Y

### `yield`

```
    request.cls.uri = uri
    yield
    request.cls.infinity_obj.disconnect()
```

[↑ Back to docs](test_query_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
