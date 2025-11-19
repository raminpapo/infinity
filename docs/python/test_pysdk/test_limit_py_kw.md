# Keywords Index: test_limit.py

**Source:** `python/test_pysdk/test_limit.py`
**Total Keywords:** 111

---


## A

### `AND`

```
            .filter(
                "(doc_id IN ('f294ba5cd48711efaaa610ffe02aa993')) AND (knowledge_graph_kwd IN ('graph', 'mind_map'))"
           ...
```

[↑ Back to docs](test_limit_py_docs.md)

### `Asc`

```

        res, extra_res = table_obj.output(["c1", "c2"]).sort([["c2", SortType.Asc], ["c1", SortType.Desc]]).limit(3).option({"total_hits_count": True...
```

[↑ Back to docs](test_limit_py_docs.md)

### `abspath`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_limit_py_docs.md)

### `assert`

```

        assert table_obj is not None

```

[↑ Back to docs](test_limit_py_docs.md)

### `assert_frame_equal`

```
        res, extra_res = table_obj.output(["c1", "c2"]).limit(2).to_df()
        pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (-3, -2),
    ...
```

[↑ Back to docs](test_limit_py_docs.md)

### `astype`

```
                                                         'c2': (3, 2)})
                                      .astype({'c1': dtype('int32'), 'c2': dty...
```

[↑ Back to docs](test_limit_py_docs.md)


## B

### `batch_size`

```
            row_count = 8192
            batch_size = 128
            for i in range(0, row_count, batch_size):
```

[↑ Back to docs](test_limit_py_docs.md)


## C

### `ConflictType`

```
from infinity.errors import ErrorCode
from infinity.common import ConflictType, SortType

```

[↑ Back to docs](test_limit_py_docs.md)

### `class`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_limit_py_docs.md)

### `cls`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
    else:
```

[↑ Back to docs](test_limit_py_docs.md)

### `common`

```
import pytest
from common import common_values
import infinity
```

[↑ Back to docs](test_limit_py_docs.md)

### `common_values`

```
import pytest
from common import common_values
import infinity
```

[↑ Back to docs](test_limit_py_docs.md)

### `config`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_limit_py_docs.md)

### `connect`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity.connect(uri)
    request.cls.uri = uri
```

[↑ Back to docs](test_limit_py_docs.md)

### `constraints`

```
            "test_limit" + suffix, {
                "c1": {"type": "int", "constraints": ["primary key", "not null"]},
                "c2": {"type":...
```

[↑ Back to docs](test_limit_py_docs.md)

### `copy_data`

```
from infinity_http import infinity_http
from common.utils import copy_data
from datetime import date, time, datetime
```

[↑ Back to docs](test_limit_py_docs.md)

### `create_table`

```
        db_obj.drop_table("test_limit" + suffix, ConflictType.Ignore)
        table_obj = db_obj.create_table(
            "test_limit" + suffix, {
```

[↑ Back to docs](test_limit_py_docs.md)

### `create_timestamp_flt`

```
                "top_int": {"type": "int"},
                "create_timestamp_flt": {"type": "float"},
            },
```

[↑ Back to docs](test_limit_py_docs.md)

### `current_dir`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_limit_py_docs.md)


## D

### `DataFrame`

```
        res, extra_res = table_obj.output(["c1", "c2"]).limit(2).to_df()
        pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (-3, -2),
    ...
```

[↑ Back to docs](test_limit_py_docs.md)

### `Desc`

```

        res, extra_res = table_obj.output(["c1", "c2"]).sort([["c2", SortType.Asc], ["c1", SortType.Desc]]).limit(3).option({"total_hits_count": True...
```

[↑ Back to docs](test_limit_py_docs.md)

### `date`

```
from common.utils import copy_data
from datetime import date, time, datetime

```

[↑ Back to docs](test_limit_py_docs.md)

### `datetime`

```
from common.utils import copy_data
from datetime import date, time, datetime

```

[↑ Back to docs](test_limit_py_docs.md)

### `db_obj`

```
    def test_limit(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")

```

[↑ Back to docs](test_limit_py_docs.md)

### `def`

```
@pytest.fixture(scope="class")
def http(request):
    return request.config.getoption("--http")
```

[↑ Back to docs](test_limit_py_docs.md)

### `default`

```
    def test_limit(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")

```

[↑ Back to docs](test_limit_py_docs.md)

### `default_db`

```
    def test_limit(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")

```

[↑ Back to docs](test_limit_py_docs.md)

### `dirname`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_limit_py_docs.md)

### `disconnect`

```
    yield
    request.cls.infinity_obj.disconnect()

```

[↑ Back to docs](test_limit_py_docs.md)

### `doc_id`

```
            {
                "doc_id": {"type": "varchar"},
                "knowledge_graph_kwd": {"type": "varchar", "default": ""},
```

[↑ Back to docs](test_limit_py_docs.md)

### `drop_table`

```
        # infinity
        db_obj.drop_table("test_limit" + suffix, ConflictType.Ignore)
        table_obj = db_obj.create_table(
```

[↑ Back to docs](test_limit_py_docs.md)

### `dtype`

```
import infinity.index as index
from numpy import dtype
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_limit_py_docs.md)


## E

### `Error`

```
from numpy import dtype
from infinity.errors import ErrorCode
from infinity.common import ConflictType, SortType
```

[↑ Back to docs](test_limit_py_docs.md)

### `ErrorCode`

```
from numpy import dtype
from infinity.errors import ErrorCode
from infinity.common import ConflictType, SortType
```

[↑ Back to docs](test_limit_py_docs.md)

### `else`

```
        request.cls.infinity_obj = infinity_http()
    else:
        uri = common_values.TEST_LOCAL_HOST
```

[↑ Back to docs](test_limit_py_docs.md)

### `error_code`

```
             {"c1": 2, "c2": 2}, {"c1": 3, "c2": 3}])
        assert res.error_code == ErrorCode.OK

```

[↑ Back to docs](test_limit_py_docs.md)

### `errors`

```
from numpy import dtype
from infinity.errors import ErrorCode
from infinity.common import ConflictType, SortType
```

[↑ Back to docs](test_limit_py_docs.md)

### `extra_res`

```

        res, extra_res = table_obj.output(["c1", "c2"]).limit(2).to_df()
        pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (-3, -2),
```

[↑ Back to docs](test_limit_py_docs.md)

### `extra_result`

```

        res, extra_result = (
            table_obj.output(["doc_id"])
```

[↑ Back to docs](test_limit_py_docs.md)


## F

### `f294ba5cd48711efaaa610ffe02aa993`

```
                        {
                            "doc_id": "f294ba5cd48711efaaa610ffe02aa993",
                            "knowledge_graph_kwd":...
```

[↑ Back to docs](test_limit_py_docs.md)

### `filter`

```
            .option({"total_hits_count": True})
            .filter(
                "(doc_id IN ('f294ba5cd48711efaaa610ffe02aa993')) AND (knowledge_...
```

[↑ Back to docs](test_limit_py_docs.md)

### `fixture`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_limit_py_docs.md)

### `float`

```
                "top_int": {"type": "int"},
                "create_timestamp_flt": {"type": "float"},
            },
```

[↑ Back to docs](test_limit_py_docs.md)

### `for`

```
        )
        for j in range(20):
            row_count = 8192
```

[↑ Back to docs](test_limit_py_docs.md)

### `from`

```
import pytest
from common import common_values
import infinity
```

[↑ Back to docs](test_limit_py_docs.md)


## G

### `get_database`

```
    def test_limit(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")

```

[↑ Back to docs](test_limit_py_docs.md)

### `get_table`

```

        table_obj = db_obj.get_table(table_name)

```

[↑ Back to docs](test_limit_py_docs.md)

### `getoption`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_limit_py_docs.md)

### `graph`

```
                "doc_id": {"type": "varchar"},
                "knowledge_graph_kwd": {"type": "varchar", "default": ""},
                "page_num_in...
```

[↑ Back to docs](test_limit_py_docs.md)


## H

### `http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http
from common.utils import copy_data
```

[↑ Back to docs](test_limit_py_docs.md)


## I

### `Ignore`

```
        # infinity
        db_obj.drop_table("test_limit" + suffix, ConflictType.Ignore)
        table_obj = db_obj.create_table(
```

[↑ Back to docs](test_limit_py_docs.md)

### `import`

```
import importlib
import sys
```

[↑ Back to docs](test_limit_py_docs.md)

### `importlib`

```
import importlib
import sys
```

[↑ Back to docs](test_limit_py_docs.md)

### `index`

```
import infinity
import infinity.index as index
from numpy import dtype
```

[↑ Back to docs](test_limit_py_docs.md)

### `infinity`

```
from common import common_values
import infinity
import infinity.index as index
```

[↑ Back to docs](test_limit_py_docs.md)

### `infinity_http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http
from common.utils import copy_data
```

[↑ Back to docs](test_limit_py_docs.md)

### `infinity_obj`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
    else:
```

[↑ Back to docs](test_limit_py_docs.md)

### `insert`

```
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http
```

[↑ Back to docs](test_limit_py_docs.md)

### `int`

```
            "test_limit" + suffix, {
                "c1": {"type": "int", "constraints": ["primary key", "not null"]},
                "c2": {"type":...
```

[↑ Back to docs](test_limit_py_docs.md)

### `int32`

```
                                                         'c2': (3, 2)})
                                      .astype({'c1': dtype('int32'), 'c2': dty...
```

[↑ Back to docs](test_limit_py_docs.md)


## K

### `key`

```
            "test_limit" + suffix, {
                "c1": {"type": "int", "constraints": ["primary key", "not null"]},
                "c2": {"type":...
```

[↑ Back to docs](test_limit_py_docs.md)

### `knowledge_graph_kwd`

```
                "doc_id": {"type": "varchar"},
                "knowledge_graph_kwd": {"type": "varchar", "default": ""},
                "page_num_in...
```

[↑ Back to docs](test_limit_py_docs.md)


## L

### `limit`

```
class TestInfinity:
    def test_limit(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_limit_py_docs.md)


## M

### `mark`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_limit_py_docs.md)

### `mind_map`

```
                                if j != 9
                                else ("graph" if i % 2 == 0 else "mind_map")
                            ),
```

[↑ Back to docs](test_limit_py_docs.md)


## N

### `None`

```

        assert table_obj is not None

```

[↑ Back to docs](test_limit_py_docs.md)

### `not`

```
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
```

[↑ Back to docs](test_limit_py_docs.md)

### `null`

```
            "test_limit" + suffix, {
                "c1": {"type": "int", "constraints": ["primary key", "not null"]},
                "c2": {"type":...
```

[↑ Back to docs](test_limit_py_docs.md)

### `numpy`

```
import infinity.index as index
from numpy import dtype
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_limit_py_docs.md)


## O

### `object`

```
            {"doc_id": ["f294ba5cd48711efaaa610ffe02aa993" for i in range(30)]}
        ).astype({"doc_id": dtype("object")})
        pd.testing.asser...
```

[↑ Back to docs](test_limit_py_docs.md)

### `offset`

```

        res, extra_res = table_obj.output(["c1", "c2"]).limit(2).offset(2).to_df()
        pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (-1...
```

[↑ Back to docs](test_limit_py_docs.md)

### `option`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_limit_py_docs.md)

### `output`

```

        res, extra_res = table_obj.output(["c1", "c2"]).limit(2).to_df()
        pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (-3, -2),
```

[↑ Back to docs](test_limit_py_docs.md)


## P

### `page_num_int`

```
                "knowledge_graph_kwd": {"type": "varchar", "default": ""},
                "page_num_int": {"type": "int"},
                "top_int":...
```

[↑ Back to docs](test_limit_py_docs.md)

### `pandas`

```
import os
import pandas as pd
import pytest
```

[↑ Back to docs](test_limit_py_docs.md)

### `parent_dir`

```
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
```

[↑ Back to docs](test_limit_py_docs.md)

### `path`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_limit_py_docs.md)

### `primary`

```
            "test_limit" + suffix, {
                "c1": {"type": "int", "constraints": ["primary key", "not null"]},
                "c2": {"type":...
```

[↑ Back to docs](test_limit_py_docs.md)

### `pytest`

```
import pandas as pd
import pytest
from common import common_values
```

[↑ Back to docs](test_limit_py_docs.md)


## R

### `ragspace_kb_bcc87f1cd48711ef8ed510ffe02aa993`

```

        table_name = "ragspace_kb_bcc87f1cd48711ef8ed510ffe02aa993" + suffix
        db_obj.drop_table(table_name, ConflictType.Ignore)
```

[↑ Back to docs](test_limit_py_docs.md)

### `range`

```
        )
        for j in range(20):
            row_count = 8192
```

[↑ Back to docs](test_limit_py_docs.md)

### `request`

```
@pytest.fixture(scope="class")
def http(request):
    return request.config.getoption("--http")
```

[↑ Back to docs](test_limit_py_docs.md)

### `res`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_limit_py_docs.md)

### `return`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_limit_py_docs.md)

### `row_count`

```
        for j in range(20):
            row_count = 8192
            batch_size = 128
```

[↑ Back to docs](test_limit_py_docs.md)


## S

### `SortType`

```
from infinity.errors import ErrorCode
from infinity.common import ConflictType, SortType

```

[↑ Back to docs](test_limit_py_docs.md)

### `scope`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_limit_py_docs.md)

### `self`

```
class TestInfinity:
    def test_limit(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_limit_py_docs.md)

### `setup_class`

```
@pytest.fixture(scope="class")
def setup_class(request, http):
    if http:
```

[↑ Back to docs](test_limit_py_docs.md)

### `skip_if_local_infinity`

```

    @pytest.mark.usefixtures("skip_if_local_infinity")
    def test_limit_2block(self, suffix):
```

[↑ Back to docs](test_limit_py_docs.md)

### `sort`

```

        res, extra_res = table_obj.output(["c1", "c2"]).sort([["c2", SortType.Asc], ["c1", SortType.Desc]]).limit(3).option({"total_hits_count": True...
```

[↑ Back to docs](test_limit_py_docs.md)

### `suffix`

```
@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
class TestInfinity:
```

[↑ Back to docs](test_limit_py_docs.md)

### `sys`

```
import importlib
import sys
import os
```

[↑ Back to docs](test_limit_py_docs.md)


## T

### `TEST_LOCAL_HOST`

```
    if http:
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
```

[↑ Back to docs](test_limit_py_docs.md)

### `TestInfinity`

```
@pytest.mark.usefixtures("suffix")
class TestInfinity:
    def test_limit(self, suffix):
```

[↑ Back to docs](test_limit_py_docs.md)

### `True`

```

        res, extra_res = table_obj.output(["c1", "c2"]).limit(2).offset(2).option({"total_hits_count": True}).to_df()
        assert extra_res['total...
```

[↑ Back to docs](test_limit_py_docs.md)

### `table_name`

```

        table_name = "ragspace_kb_bcc87f1cd48711ef8ed510ffe02aa993" + suffix
        db_obj.drop_table(table_name, ConflictType.Ignore)
```

[↑ Back to docs](test_limit_py_docs.md)

### `table_obj`

```
        db_obj.drop_table("test_limit" + suffix, ConflictType.Ignore)
        table_obj = db_obj.create_table(
            "test_limit" + suffix, {
```

[↑ Back to docs](test_limit_py_docs.md)

### `test_limit`

```
class TestInfinity:
    def test_limit(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_limit_py_docs.md)

### `test_limit_2block`

```
    @pytest.mark.usefixtures("skip_if_local_infinity")
    def test_limit_2block(self, suffix):
        db_obj = self.infinity_obj.get_database("defau...
```

[↑ Back to docs](test_limit_py_docs.md)

### `testing`

```
        res, extra_res = table_obj.output(["c1", "c2"]).limit(2).to_df()
        pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (-3, -2),
    ...
```

[↑ Back to docs](test_limit_py_docs.md)

### `time`

```
from common.utils import copy_data
from datetime import date, time, datetime

```

[↑ Back to docs](test_limit_py_docs.md)

### `to_df`

```

        res, extra_res = table_obj.output(["c1", "c2"]).limit(2).to_df()
        pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (-3, -2),
```

[↑ Back to docs](test_limit_py_docs.md)

### `top_int`

```
                "page_num_int": {"type": "int"},
                "top_int": {"type": "int"},
                "create_timestamp_flt": {"type": "float"}...
```

[↑ Back to docs](test_limit_py_docs.md)

### `total_hits_count`

```

        res, extra_res = table_obj.output(["c1", "c2"]).limit(2).offset(2).option({"total_hits_count": True}).to_df()
        assert extra_res['total...
```

[↑ Back to docs](test_limit_py_docs.md)

### `type`

```
import infinity.index as index
from numpy import dtype
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_limit_py_docs.md)


## U

### `uri`

```
    if http:
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
```

[↑ Back to docs](test_limit_py_docs.md)

### `usefixtures`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_limit_py_docs.md)

### `utils`

```
from infinity_http import infinity_http
from common.utils import copy_data
from datetime import date, time, datetime
```

[↑ Back to docs](test_limit_py_docs.md)


## V

### `varchar`

```
            {
                "doc_id": {"type": "varchar"},
                "knowledge_graph_kwd": {"type": "varchar", "default": ""},
```

[↑ Back to docs](test_limit_py_docs.md)


## Y

### `yield`

```
    request.cls.uri = uri
    yield
    request.cls.infinity_obj.disconnect()
```

[↑ Back to docs](test_limit_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
