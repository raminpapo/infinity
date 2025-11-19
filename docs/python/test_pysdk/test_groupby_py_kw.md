# Keywords Index: test_groupby.py

**Source:** `python/test_pysdk/test_groupby.py`
**Total Keywords:** 124

---


## A

### `Asc`

```
            .group_by("c3")
            .sort([["sum1", SortType.Asc], ["sum2", SortType.Asc]])
            .to_df()
```

[↑ Back to docs](test_groupby_py_docs.md)

### `abc`

```
            [
                {"c1": 1, "c2": 1.0, "c3": "abc"},
                {"c1": 2, "c2": 2.0, "c3": "abcdef"},
```

[↑ Back to docs](test_groupby_py_docs.md)

### `abcdef`

```
                {"c1": 1, "c2": 1.0, "c3": "abc"},
                {"c1": 2, "c2": 2.0, "c3": "abcdef"},
                {"c1": 3, "c2": 3.0, "c3": "a...
```

[↑ Back to docs](test_groupby_py_docs.md)

### `abcdefghi`

```
                {"c1": 2, "c2": 2.0, "c3": "abcdef"},
                {"c1": 3, "c2": 3.0, "c3": "abcdefghi"},
                {"c1": 1, "c2": 4.0, "c...
```

[↑ Back to docs](test_groupby_py_docs.md)

### `abcdefghijkl`

```
                {"c1": 3, "c2": 3.0, "c3": "abcdefghi"},
                {"c1": 1, "c2": 4.0, "c3": "abcdefghijkl"},
                {"c1": 2, "c2": 5...
```

[↑ Back to docs](test_groupby_py_docs.md)

### `abcdefghijklmno`

```
                {"c1": 1, "c2": 4.0, "c3": "abcdefghijkl"},
                {"c1": 2, "c2": 5.0, "c3": "abcdefghijklmno"},
                {"c1": 3, "...
```

[↑ Back to docs](test_groupby_py_docs.md)

### `abcdefghijklmnopqr`

```
                {"c1": 2, "c2": 5.0, "c3": "abcdefghijklmno"},
                {"c1": 3, "c2": 6.0, "c3": "abcdefghijklmnopqr"},
                {"c1"...
```

[↑ Back to docs](test_groupby_py_docs.md)

### `abcdefghijklmnopqrstu`

```
                {"c1": 3, "c2": 6.0, "c3": "abcdefghijklmnopqr"},
                {"c1": 1, "c2": 1.0, "c3": "abcdefghijklmnopqrstu"},
               ...
```

[↑ Back to docs](test_groupby_py_docs.md)

### `abcdefghijklmnopqrstuvwx`

```
                {"c1": 1, "c2": 1.0, "c3": "abcdefghijklmnopqrstu"},
                {"c1": 2, "c2": 2.0, "c3": "abcdefghijklmnopqrstuvwx"},
         ...
```

[↑ Back to docs](test_groupby_py_docs.md)

### `abcdefghijklmnopqrstuvwxyz`

```
                {"c1": 2, "c2": 2.0, "c3": "abcdefghijklmnopqrstuvwx"},
                {"c1": 3, "c2": 3.0, "c3": "abcdefghijklmnopqrstuvwxyz"},
    ...
```

[↑ Back to docs](test_groupby_py_docs.md)

### `abs`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_groupby_py_docs.md)

### `abspath`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_groupby_py_docs.md)

### `agg`

```

    # test/sql/dql/aggregate/test_groupby_aggtype.slt
    def test_groupby_aggtype(self, suffix):
```

[↑ Back to docs](test_groupby_py_docs.md)

### `aggregate`

```

    # test/sql/dql/aggregate/test_groupby_aggtype.slt
    def test_groupby_aggtype(self, suffix):
```

[↑ Back to docs](test_groupby_py_docs.md)

### `and`

```
import os
import pandas as pd
import pytest
```

[↑ Back to docs](test_groupby_py_docs.md)

### `assert`

```
        )
        pd.testing.assert_frame_equal(
            res.sort_values(by=res.columns.tolist()).reset_index(drop=True),
```

[↑ Back to docs](test_groupby_py_docs.md)

### `assert_frame_equal`

```
        )
        pd.testing.assert_frame_equal(
            res.sort_values(by=res.columns.tolist()).reset_index(drop=True),
```

[↑ Back to docs](test_groupby_py_docs.md)

### `astype`

```
        res, extra_result = table_obj.output(["c1", "sum(c2)"]).group_by("c1").to_df()
        gt = pd.DataFrame({"c1": (1, 2), "sum(c2)": (9.0, 6.0)}...
```

[↑ Back to docs](test_groupby_py_docs.md)

### `avg`

```

        # test agg avg
        res, extra_result = table_obj.output(["c1", "avg(c2)"]).group_by("c1").to_df()
```

[↑ Back to docs](test_groupby_py_docs.md)


## C

### `ConflictType`

```
from infinity.errors import ErrorCode
from infinity.common import ConflictType, SortType

```

[↑ Back to docs](test_groupby_py_docs.md)

### `char_length`

```
        res, extra_result = (
            table_obj.output(["c3", "char_length(c3)", "sum(c1)"])
            .group_by("c3")
```

[↑ Back to docs](test_groupby_py_docs.md)

### `class`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_groupby_py_docs.md)

### `cls`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
    else:
```

[↑ Back to docs](test_groupby_py_docs.md)

### `columns`

```
        pd.testing.assert_frame_equal(
            res.sort_values(by=res.columns.tolist()).reset_index(drop=True),
            gt.sort_values(by=gt.c...
```

[↑ Back to docs](test_groupby_py_docs.md)

### `common`

```
import pytest
from common import common_values
import infinity
```

[↑ Back to docs](test_groupby_py_docs.md)

### `common_values`

```
import pytest
from common import common_values
import infinity
```

[↑ Back to docs](test_groupby_py_docs.md)

### `config`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_groupby_py_docs.md)

### `connect`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity.connect(uri)
    request.cls.uri = uri
```

[↑ Back to docs](test_groupby_py_docs.md)

### `copy_data`

```
from infinity_http import infinity_http
from common.utils import copy_data
from datetime import date, time, datetime
```

[↑ Back to docs](test_groupby_py_docs.md)

### `count`

```

        # test agg count
        res, extra_result = table_obj.output(["c1", "count(*)"]).group_by("c1").to_df()
```

[↑ Back to docs](test_groupby_py_docs.md)

### `create_table`

```
        db_obj.drop_table(table_name, ConflictType.Ignore)
        table_obj = db_obj.create_table(
            table_name,
```

[↑ Back to docs](test_groupby_py_docs.md)

### `current_dir`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_groupby_py_docs.md)


## D

### `DataFrame`

```
        res, extra_result = table_obj.output(["c1", "sum(c2)"]).group_by("c1").to_df()
        gt = pd.DataFrame({"c1": (1, 2), "sum(c2)": (9.0, 6.0)}...
```

[↑ Back to docs](test_groupby_py_docs.md)

### `Desc`

```
            .group_by("c3")
            .sort([["c3", SortType.Desc]])
            .to_df()
```

[↑ Back to docs](test_groupby_py_docs.md)

### `date`

```
from common.utils import copy_data
from datetime import date, time, datetime

```

[↑ Back to docs](test_groupby_py_docs.md)

### `datetime`

```
from common.utils import copy_data
from datetime import date, time, datetime

```

[↑ Back to docs](test_groupby_py_docs.md)

### `db_obj`

```
    def test_groupby_aggtype(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")

```

[↑ Back to docs](test_groupby_py_docs.md)

### `def`

```
@pytest.fixture(scope="class")
def http(request):
    return request.config.getoption("--http")
```

[↑ Back to docs](test_groupby_py_docs.md)

### `default_db`

```
    def test_groupby_aggtype(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")

```

[↑ Back to docs](test_groupby_py_docs.md)

### `delete`

```

        table_obj.delete("c1 <= 1")

```

[↑ Back to docs](test_groupby_py_docs.md)

### `dirname`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_groupby_py_docs.md)

### `disconnect`

```
    yield
    request.cls.infinity_obj.disconnect()

```

[↑ Back to docs](test_groupby_py_docs.md)

### `dql`

```

    # test/sql/dql/aggregate/test_groupby_aggtype.slt
    def test_groupby_aggtype(self, suffix):
```

[↑ Back to docs](test_groupby_py_docs.md)

### `drop`

```
        table_name = "test_simple_groupby" + suffix
        db_obj.drop_table(table_name, ConflictType.Ignore)
        table_obj = db_obj.create_table...
```

[↑ Back to docs](test_groupby_py_docs.md)

### `drop_table`

```
        table_name = "test_simple_groupby" + suffix
        db_obj.drop_table(table_name, ConflictType.Ignore)
        table_obj = db_obj.create_table...
```

[↑ Back to docs](test_groupby_py_docs.md)

### `dtype`

```
import infinity.index as index
from numpy import dtype
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_groupby_py_docs.md)


## E

### `Error`

```
from numpy import dtype
from infinity.errors import ErrorCode
from infinity.common import ConflictType, SortType
```

[↑ Back to docs](test_groupby_py_docs.md)

### `ErrorCode`

```
from numpy import dtype
from infinity.errors import ErrorCode
from infinity.common import ConflictType, SortType
```

[↑ Back to docs](test_groupby_py_docs.md)

### `else`

```
        request.cls.infinity_obj = infinity_http()
    else:
        uri = common_values.TEST_LOCAL_HOST
```

[↑ Back to docs](test_groupby_py_docs.md)

### `error_code`

```
        res = db_obj.drop_table(table_name, ConflictType.Ignore)
        assert res.error_code == ErrorCode.OK

```

[↑ Back to docs](test_groupby_py_docs.md)

### `errors`

```
from numpy import dtype
from infinity.errors import ErrorCode
from infinity.common import ConflictType, SortType
```

[↑ Back to docs](test_groupby_py_docs.md)

### `extra_result`

```
        # test agg sum
        res, extra_result = table_obj.output(["c1", "sum(c2)"]).group_by("c1").to_df()
        gt = pd.DataFrame({"c1": (1, 2),...
```

[↑ Back to docs](test_groupby_py_docs.md)


## F

### `filter`

```
            table_obj.output(["c1", "c2", "sum(c3)"])
            .filter("c1 > 1")
            .group_by(["c1", "c2"])
```

[↑ Back to docs](test_groupby_py_docs.md)

### `fixture`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_groupby_py_docs.md)

### `float`

```
                "c1": {"type": "int"},
                "c2": {"type": "float"},
            },
```

[↑ Back to docs](test_groupby_py_docs.md)

### `float32`

```
        gt = pd.DataFrame({"c1": (1, 2), "min(c2)": (1.0, 2.0)}).astype(
            {"c1": dtype("int32"), "min(c2)": dtype("float32")}
        )
```

[↑ Back to docs](test_groupby_py_docs.md)

### `float64`

```
        gt = pd.DataFrame({"c1": (1, 2), "sum(c2)": (9.0, 6.0)}).astype(
            {"c1": dtype("int32"), "sum(c2)": dtype("float64")}
        )
```

[↑ Back to docs](test_groupby_py_docs.md)

### `from`

```
import pytest
from common import common_values
import infinity
```

[↑ Back to docs](test_groupby_py_docs.md)


## G

### `get_database`

```
    def test_groupby_aggtype(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")

```

[↑ Back to docs](test_groupby_py_docs.md)

### `getoption`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_groupby_py_docs.md)

### `group_by`

```
        # test agg sum
        res, extra_result = table_obj.output(["c1", "sum(c2)"]).group_by("c1").to_df()
        gt = pd.DataFrame({"c1": (1, 2),...
```

[↑ Back to docs](test_groupby_py_docs.md)


## H

### `having`

```
            .group_by("c3")
            .having("sum(c1) >= 2")
            .to_df()
```

[↑ Back to docs](test_groupby_py_docs.md)

### `http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http
from common.utils import copy_data
```

[↑ Back to docs](test_groupby_py_docs.md)


## I

### `Ignore`

```
        table_name = "test_simple_groupby" + suffix
        db_obj.drop_table(table_name, ConflictType.Ignore)
        table_obj = db_obj.create_table...
```

[↑ Back to docs](test_groupby_py_docs.md)

### `import`

```
import importlib
import sys
```

[↑ Back to docs](test_groupby_py_docs.md)

### `importlib`

```
import importlib
import sys
```

[↑ Back to docs](test_groupby_py_docs.md)

### `index`

```
import infinity
import infinity.index as index
from numpy import dtype
```

[↑ Back to docs](test_groupby_py_docs.md)

### `infinity`

```
from common import common_values
import infinity
import infinity.index as index
```

[↑ Back to docs](test_groupby_py_docs.md)

### `infinity_http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http
from common.utils import copy_data
```

[↑ Back to docs](test_groupby_py_docs.md)

### `infinity_obj`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
    else:
```

[↑ Back to docs](test_groupby_py_docs.md)

### `insert`

```
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http
```

[↑ Back to docs](test_groupby_py_docs.md)

### `int`

```
            {
                "c1": {"type": "int"},
                "c2": {"type": "float"},
```

[↑ Back to docs](test_groupby_py_docs.md)

### `int32`

```
        gt = pd.DataFrame({"c1": (1, 2), "sum(c2)": (9.0, 6.0)}).astype(
            {"c1": dtype("int32"), "sum(c2)": dtype("float64")}
        )
```

[↑ Back to docs](test_groupby_py_docs.md)

### `int64`

```
        gt = pd.DataFrame({"c1": (1, 2), "count(star)": (3, 2)}).astype(
            {"c1": dtype("int32"), "count(star)": dtype("int64")}
        )
```

[↑ Back to docs](test_groupby_py_docs.md)


## M

### `mark`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_groupby_py_docs.md)

### `max`

```

        # test agg max
        res, extra_result = table_obj.output(["c1", "max(c2)"]).group_by("c1").to_df()
```

[↑ Back to docs](test_groupby_py_docs.md)

### `min`

```

        # test agg min
        res, extra_result = table_obj.output(["c1", "min(c2)"]).group_by("c1").to_df()
```

[↑ Back to docs](test_groupby_py_docs.md)


## N

### `not`

```
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
```

[↑ Back to docs](test_groupby_py_docs.md)

### `numpy`

```
import infinity.index as index
from numpy import dtype
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_groupby_py_docs.md)


## O

### `object`

```
            {
                "c3": dtype("object"),
                "sum(c1)": dtype("int64"),
```

[↑ Back to docs](test_groupby_py_docs.md)

### `output`

```
        # test agg sum
        res, extra_result = table_obj.output(["c1", "sum(c2)"]).group_by("c1").to_df()
        gt = pd.DataFrame({"c1": (1, 2),...
```

[↑ Back to docs](test_groupby_py_docs.md)


## P

### `pandas`

```
import os
import pandas as pd
import pytest
```

[↑ Back to docs](test_groupby_py_docs.md)

### `parent_dir`

```
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
```

[↑ Back to docs](test_groupby_py_docs.md)

### `path`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_groupby_py_docs.md)

### `pytest`

```
import pandas as pd
import pytest
from common import common_values
```

[↑ Back to docs](test_groupby_py_docs.md)


## R

### `request`

```
@pytest.fixture(scope="class")
def http(request):
    return request.config.getoption("--http")
```

[↑ Back to docs](test_groupby_py_docs.md)

### `res`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_groupby_py_docs.md)

### `reset_index`

```
        pd.testing.assert_frame_equal(
            res.sort_values(by=res.columns.tolist()).reset_index(drop=True),
            gt.sort_values(by=gt.c...
```

[↑ Back to docs](test_groupby_py_docs.md)

### `return`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_groupby_py_docs.md)


## S

### `SortType`

```
from infinity.errors import ErrorCode
from infinity.common import ConflictType, SortType

```

[↑ Back to docs](test_groupby_py_docs.md)

### `scope`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_groupby_py_docs.md)

### `self`

```
    # test/sql/dql/aggregate/test_groupby_aggtype.slt
    def test_groupby_aggtype(self, suffix):
        db_obj = self.infinity_obj.get_database("def...
```

[↑ Back to docs](test_groupby_py_docs.md)

### `setup_class`

```
@pytest.fixture(scope="class")
def setup_class(request, http):
    if http:
```

[↑ Back to docs](test_groupby_py_docs.md)

### `slt`

```

    # test/sql/dql/aggregate/test_groupby_aggtype.slt
    def test_groupby_aggtype(self, suffix):
```

[↑ Back to docs](test_groupby_py_docs.md)

### `sort`

```
        pd.testing.assert_frame_equal(
            res.sort_values(by=res.columns.tolist()).reset_index(drop=True),
            gt.sort_values(by=gt.c...
```

[↑ Back to docs](test_groupby_py_docs.md)

### `sort_values`

```
        pd.testing.assert_frame_equal(
            res.sort_values(by=res.columns.tolist()).reset_index(drop=True),
            gt.sort_values(by=gt.c...
```

[↑ Back to docs](test_groupby_py_docs.md)

### `sql`

```

    # test/sql/dql/aggregate/test_groupby_aggtype.slt
    def test_groupby_aggtype(self, suffix):
```

[↑ Back to docs](test_groupby_py_docs.md)

### `star`

```
        res, extra_result = table_obj.output(["c1", "count(*)"]).group_by("c1").to_df()
        gt = pd.DataFrame({"c1": (1, 2), "count(star)": (3, 2)...
```

[↑ Back to docs](test_groupby_py_docs.md)

### `suffix`

```
@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
class TestInfinity:
```

[↑ Back to docs](test_groupby_py_docs.md)

### `sum`

```

        # test agg sum
        res, extra_result = table_obj.output(["c1", "sum(c2)"]).group_by("c1").to_df()
```

[↑ Back to docs](test_groupby_py_docs.md)

### `sum1`

```
        res, extra_result = (
            table_obj.output(["c3", "sum(c1) as sum1", "sum(c2) as sum2"])
            .group_by("c3")
```

[↑ Back to docs](test_groupby_py_docs.md)

### `sum2`

```
        res, extra_result = (
            table_obj.output(["c3", "sum(c1) as sum1", "sum(c2) as sum2"])
            .group_by("c3")
```

[↑ Back to docs](test_groupby_py_docs.md)

### `sys`

```
import importlib
import sys
import os
```

[↑ Back to docs](test_groupby_py_docs.md)


## T

### `TEST_LOCAL_HOST`

```
    if http:
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
```

[↑ Back to docs](test_groupby_py_docs.md)

### `TestInfinity`

```
@pytest.mark.usefixtures("suffix")
class TestInfinity:

```

[↑ Back to docs](test_groupby_py_docs.md)

### `True`

```
        pd.testing.assert_frame_equal(
            res.sort_values(by=res.columns.tolist()).reset_index(drop=True),
            gt.sort_values(by=gt.c...
```

[↑ Back to docs](test_groupby_py_docs.md)

### `table_name`

```

        table_name = "test_simple_groupby" + suffix
        db_obj.drop_table(table_name, ConflictType.Ignore)
```

[↑ Back to docs](test_groupby_py_docs.md)

### `table_obj`

```
        db_obj.drop_table(table_name, ConflictType.Ignore)
        table_obj = db_obj.create_table(
            table_name,
```

[↑ Back to docs](test_groupby_py_docs.md)

### `test`

```
import pandas as pd
import pytest
from common import common_values
```

[↑ Back to docs](test_groupby_py_docs.md)

### `test_groupby_aggtype`

```

    # test/sql/dql/aggregate/test_groupby_aggtype.slt
    def test_groupby_aggtype(self, suffix):
```

[↑ Back to docs](test_groupby_py_docs.md)

### `test_groupby_complex`

```

    # test/sql/dql/aggregate/test_groupby_complex.slt
    def test_groupby_complex(self, suffix):
```

[↑ Back to docs](test_groupby_py_docs.md)

### `test_groupby_datatype`

```

    # test/sql/dql/aggregate/test_groupby_datatype.slt
    def test_groupby_datatype(self, suffix):
```

[↑ Back to docs](test_groupby_py_docs.md)

### `test_simple_groupby`

```

        table_name = "test_simple_groupby" + suffix
        db_obj.drop_table(table_name, ConflictType.Ignore)
```

[↑ Back to docs](test_groupby_py_docs.md)

### `testing`

```
        )
        pd.testing.assert_frame_equal(
            res.sort_values(by=res.columns.tolist()).reset_index(drop=True),
```

[↑ Back to docs](test_groupby_py_docs.md)

### `time`

```
from common.utils import copy_data
from datetime import date, time, datetime

```

[↑ Back to docs](test_groupby_py_docs.md)

### `timestamp`

```
                "t": {"type": "time"},
                "ts": {"type": "timestamp"},
            },
```

[↑ Back to docs](test_groupby_py_docs.md)

### `to_df`

```
        # test agg sum
        res, extra_result = table_obj.output(["c1", "sum(c2)"]).group_by("c1").to_df()
        gt = pd.DataFrame({"c1": (1, 2),...
```

[↑ Back to docs](test_groupby_py_docs.md)

### `tolist`

```
        pd.testing.assert_frame_equal(
            res.sort_values(by=res.columns.tolist()).reset_index(drop=True),
            gt.sort_values(by=gt.c...
```

[↑ Back to docs](test_groupby_py_docs.md)

### `type`

```
import infinity.index as index
from numpy import dtype
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_groupby_py_docs.md)


## U

### `uri`

```
    if http:
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
```

[↑ Back to docs](test_groupby_py_docs.md)

### `usefixtures`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_groupby_py_docs.md)

### `utils`

```
from infinity_http import infinity_http
from common.utils import copy_data
from datetime import date, time, datetime
```

[↑ Back to docs](test_groupby_py_docs.md)


## V

### `varchar`

```
                "c2": {"type": "float"},
                "c3": {"type": "varchar"},
            },
```

[↑ Back to docs](test_groupby_py_docs.md)


## Y

### `yield`

```
    request.cls.uri = uri
    yield
    request.cls.infinity_obj.disconnect()
```

[↑ Back to docs](test_groupby_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
