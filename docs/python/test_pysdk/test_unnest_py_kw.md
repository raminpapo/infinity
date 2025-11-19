# Keywords Index: test_unnest.py

**Source:** `python/test_pysdk/test_unnest.py`
**Total Keywords:** 92

---


## A

### `Array`

```
from infinity.errors import ErrorCode
from infinity.common import ConflictType, SortType, Array

```

[↑ Back to docs](test_unnest_py_docs.md)

### `abspath`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_unnest_py_docs.md)

### `array`

```
        table_obj = db_obj.create_table(
            table_name, {"c1": {"type": "int"}, "c2": {"type": "array, int"}}
        )
```

[↑ Back to docs](test_unnest_py_docs.md)

### `assert_frame_equal`

```
        )
        pd.testing.assert_frame_equal(
            res.sort_values(by=res.columns.tolist()).reset_index(drop=True), gt
```

[↑ Back to docs](test_unnest_py_docs.md)

### `astype`

```
        res, extra_result = table_obj.output(["unnest(c2)"]).to_df()
        gt = pd.DataFrame({"unnest(c2)": [0, 0, 0, 1, 1, 2, 2, 2, 3, 3]}).astype(...
```

[↑ Back to docs](test_unnest_py_docs.md)


## C

### `ConflictType`

```
from infinity.errors import ErrorCode
from infinity.common import ConflictType, SortType, Array

```

[↑ Back to docs](test_unnest_py_docs.md)

### `class`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_unnest_py_docs.md)

### `cls`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
    else:
```

[↑ Back to docs](test_unnest_py_docs.md)

### `columns`

```
        pd.testing.assert_frame_equal(
            res.sort_values(by=res.columns.tolist()).reset_index(drop=True), gt
        )
```

[↑ Back to docs](test_unnest_py_docs.md)

### `common`

```
import pytest
from common import common_values
import infinity
```

[↑ Back to docs](test_unnest_py_docs.md)

### `common_values`

```
import pytest
from common import common_values
import infinity
```

[↑ Back to docs](test_unnest_py_docs.md)

### `config`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_unnest_py_docs.md)

### `conflict_type`

```
        table_name = "test_unnest" + suffix
        db_obj.drop_table(table_name, conflict_type=ConflictType.Ignore)
        table_obj = db_obj.create...
```

[↑ Back to docs](test_unnest_py_docs.md)

### `connect`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity.connect(uri)
    request.cls.uri = uri
```

[↑ Back to docs](test_unnest_py_docs.md)

### `copy_data`

```
from infinity_http import infinity_http
from common.utils import copy_data
from datetime import date, time, datetime
```

[↑ Back to docs](test_unnest_py_docs.md)

### `create_table`

```
        db_obj.drop_table(table_name, conflict_type=ConflictType.Ignore)
        table_obj = db_obj.create_table(
            table_name, {"c1": {"typ...
```

[↑ Back to docs](test_unnest_py_docs.md)

### `current_dir`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_unnest_py_docs.md)


## D

### `DataFrame`

```
        res, extra_result = table_obj.output(["unnest(c2)"]).to_df()
        gt = pd.DataFrame({"unnest(c2)": [0, 0, 0, 1, 1, 2, 2, 2, 3, 3]}).astype(...
```

[↑ Back to docs](test_unnest_py_docs.md)

### `date`

```
from common.utils import copy_data
from datetime import date, time, datetime

```

[↑ Back to docs](test_unnest_py_docs.md)

### `datetime`

```
from common.utils import copy_data
from datetime import date, time, datetime

```

[↑ Back to docs](test_unnest_py_docs.md)

### `db_obj`

```
    def test_unnest(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")

```

[↑ Back to docs](test_unnest_py_docs.md)

### `def`

```
@pytest.fixture(scope="class")
def http(request):
    return request.config.getoption("--http")
```

[↑ Back to docs](test_unnest_py_docs.md)

### `default_db`

```
    def test_unnest(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")

```

[↑ Back to docs](test_unnest_py_docs.md)

### `dirname`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_unnest_py_docs.md)

### `disconnect`

```
    yield
    request.cls.infinity_obj.disconnect()

```

[↑ Back to docs](test_unnest_py_docs.md)

### `dql`

```

    # test/sql/dql/unnest/test_unnest.slt
    @pytest.mark.usefixtures("skip_if_http")
```

[↑ Back to docs](test_unnest_py_docs.md)

### `drop`

```
        table_name = "test_unnest" + suffix
        db_obj.drop_table(table_name, conflict_type=ConflictType.Ignore)
        table_obj = db_obj.create...
```

[↑ Back to docs](test_unnest_py_docs.md)

### `drop_table`

```
        table_name = "test_unnest" + suffix
        db_obj.drop_table(table_name, conflict_type=ConflictType.Ignore)
        table_obj = db_obj.create...
```

[↑ Back to docs](test_unnest_py_docs.md)

### `dtype`

```
import infinity.index as index
from numpy import dtype
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_unnest_py_docs.md)


## E

### `ErrorCode`

```
from numpy import dtype
from infinity.errors import ErrorCode
from infinity.common import ConflictType, SortType, Array
```

[↑ Back to docs](test_unnest_py_docs.md)

### `else`

```
        request.cls.infinity_obj = infinity_http()
    else:
        uri = common_values.TEST_LOCAL_HOST
```

[↑ Back to docs](test_unnest_py_docs.md)

### `errors`

```
from numpy import dtype
from infinity.errors import ErrorCode
from infinity.common import ConflictType, SortType, Array
```

[↑ Back to docs](test_unnest_py_docs.md)

### `extra_result`

```

        res, extra_result = table_obj.output(["unnest(c2)"]).to_df()
        gt = pd.DataFrame({"unnest(c2)": [0, 0, 0, 1, 1, 2, 2, 2, 3, 3]}).astype...
```

[↑ Back to docs](test_unnest_py_docs.md)


## F

### `filter`

```
        res, extra_result = (
            table_obj.output(["c1", "unnest(c2) as uc2"]).filter("c1 > 2").to_df()
        )
```

[↑ Back to docs](test_unnest_py_docs.md)

### `fixture`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_unnest_py_docs.md)

### `from`

```
import pytest
from common import common_values
import infinity
```

[↑ Back to docs](test_unnest_py_docs.md)


## G

### `get_database`

```
    def test_unnest(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")

```

[↑ Back to docs](test_unnest_py_docs.md)

### `getoption`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_unnest_py_docs.md)

### `group_by`

```
        res, extra_result = (
            table_obj.output(["unnest(c2) as uc2", "sum(c1)"]).group_by("uc2").to_df()
        )
```

[↑ Back to docs](test_unnest_py_docs.md)


## H

### `http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http
from common.utils import copy_data
```

[↑ Back to docs](test_unnest_py_docs.md)


## I

### `Ignore`

```
        table_name = "test_unnest" + suffix
        db_obj.drop_table(table_name, conflict_type=ConflictType.Ignore)
        table_obj = db_obj.create...
```

[↑ Back to docs](test_unnest_py_docs.md)

### `import`

```
import importlib
import sys
```

[↑ Back to docs](test_unnest_py_docs.md)

### `importlib`

```
import importlib
import sys
```

[↑ Back to docs](test_unnest_py_docs.md)

### `index`

```
import infinity
import infinity.index as index
from numpy import dtype
```

[↑ Back to docs](test_unnest_py_docs.md)

### `infinity`

```
from common import common_values
import infinity
import infinity.index as index
```

[↑ Back to docs](test_unnest_py_docs.md)

### `infinity_http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http
from common.utils import copy_data
```

[↑ Back to docs](test_unnest_py_docs.md)

### `infinity_obj`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
    else:
```

[↑ Back to docs](test_unnest_py_docs.md)

### `insert`

```
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http
```

[↑ Back to docs](test_unnest_py_docs.md)

### `int`

```
        table_obj = db_obj.create_table(
            table_name, {"c1": {"type": "int"}, "c2": {"type": "array, int"}}
        )
```

[↑ Back to docs](test_unnest_py_docs.md)

### `int32`

```
        gt = pd.DataFrame({"unnest(c2)": [0, 0, 0, 1, 1, 2, 2, 2, 3, 3]}).astype(
            dtype("int32")
        )
```

[↑ Back to docs](test_unnest_py_docs.md)

### `int64`

```
            }
        ).astype({"uc2": dtype("int32"), "sum(c1)": dtype("int64")})
        pd.testing.assert_frame_equal(
```

[↑ Back to docs](test_unnest_py_docs.md)


## M

### `mark`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_unnest_py_docs.md)


## N

### `not`

```
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
```

[↑ Back to docs](test_unnest_py_docs.md)

### `numpy`

```
import infinity.index as index
from numpy import dtype
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_unnest_py_docs.md)


## O

### `output`

```

        res, extra_result = table_obj.output(["unnest(c2)"]).to_df()
        gt = pd.DataFrame({"unnest(c2)": [0, 0, 0, 1, 1, 2, 2, 2, 3, 3]}).astype...
```

[↑ Back to docs](test_unnest_py_docs.md)


## P

### `pandas`

```
import os
import pandas as pd
import pytest
```

[↑ Back to docs](test_unnest_py_docs.md)

### `parent_dir`

```
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
```

[↑ Back to docs](test_unnest_py_docs.md)

### `path`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_unnest_py_docs.md)

### `pytest`

```
import pandas as pd
import pytest
from common import common_values
```

[↑ Back to docs](test_unnest_py_docs.md)


## R

### `request`

```
@pytest.fixture(scope="class")
def http(request):
    return request.config.getoption("--http")
```

[↑ Back to docs](test_unnest_py_docs.md)

### `res`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_unnest_py_docs.md)

### `reset_index`

```
        pd.testing.assert_frame_equal(
            res.sort_values(by=res.columns.tolist()).reset_index(drop=True), gt
        )
```

[↑ Back to docs](test_unnest_py_docs.md)

### `return`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_unnest_py_docs.md)


## S

### `SortType`

```
from infinity.errors import ErrorCode
from infinity.common import ConflictType, SortType, Array

```

[↑ Back to docs](test_unnest_py_docs.md)

### `scope`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_unnest_py_docs.md)

### `self`

```
    @pytest.mark.usefixtures("skip_if_http")
    def test_unnest(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_unnest_py_docs.md)

### `setup_class`

```
@pytest.fixture(scope="class")
def setup_class(request, http):
    if http:
```

[↑ Back to docs](test_unnest_py_docs.md)

### `skip_if_http`

```
    # test/sql/dql/unnest/test_unnest.slt
    @pytest.mark.usefixtures("skip_if_http")
    def test_unnest(self, suffix):
```

[↑ Back to docs](test_unnest_py_docs.md)

### `slt`

```

    # test/sql/dql/unnest/test_unnest.slt
    @pytest.mark.usefixtures("skip_if_http")
```

[↑ Back to docs](test_unnest_py_docs.md)

### `sort_values`

```
        pd.testing.assert_frame_equal(
            res.sort_values(by=res.columns.tolist()).reset_index(drop=True), gt
        )
```

[↑ Back to docs](test_unnest_py_docs.md)

### `sql`

```

    # test/sql/dql/unnest/test_unnest.slt
    @pytest.mark.usefixtures("skip_if_http")
```

[↑ Back to docs](test_unnest_py_docs.md)

### `suffix`

```
@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
class TestInfinity:
```

[↑ Back to docs](test_unnest_py_docs.md)

### `sum`

```
        res, extra_result = (
            table_obj.output(["unnest(c2) as uc2", "sum(c1)"]).group_by("uc2").to_df()
        )
```

[↑ Back to docs](test_unnest_py_docs.md)

### `sys`

```
import importlib
import sys
import os
```

[↑ Back to docs](test_unnest_py_docs.md)


## T

### `TEST_LOCAL_HOST`

```
    if http:
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
```

[↑ Back to docs](test_unnest_py_docs.md)

### `TestInfinity`

```
@pytest.mark.usefixtures("suffix")
class TestInfinity:

```

[↑ Back to docs](test_unnest_py_docs.md)

### `True`

```
        pd.testing.assert_frame_equal(
            res.sort_values(by=res.columns.tolist()).reset_index(drop=True), gt
        )
```

[↑ Back to docs](test_unnest_py_docs.md)

### `table_name`

```

        table_name = "test_unnest" + suffix
        db_obj.drop_table(table_name, conflict_type=ConflictType.Ignore)
```

[↑ Back to docs](test_unnest_py_docs.md)

### `table_obj`

```
        db_obj.drop_table(table_name, conflict_type=ConflictType.Ignore)
        table_obj = db_obj.create_table(
            table_name, {"c1": {"typ...
```

[↑ Back to docs](test_unnest_py_docs.md)

### `test`

```
import pandas as pd
import pytest
from common import common_values
```

[↑ Back to docs](test_unnest_py_docs.md)

### `test_unnest`

```

    # test/sql/dql/unnest/test_unnest.slt
    @pytest.mark.usefixtures("skip_if_http")
```

[↑ Back to docs](test_unnest_py_docs.md)

### `testing`

```
        )
        pd.testing.assert_frame_equal(
            res.sort_values(by=res.columns.tolist()).reset_index(drop=True), gt
```

[↑ Back to docs](test_unnest_py_docs.md)

### `time`

```
from common.utils import copy_data
from datetime import date, time, datetime

```

[↑ Back to docs](test_unnest_py_docs.md)

### `to_df`

```

        res, extra_result = table_obj.output(["unnest(c2)"]).to_df()
        gt = pd.DataFrame({"unnest(c2)": [0, 0, 0, 1, 1, 2, 2, 2, 3, 3]}).astype...
```

[↑ Back to docs](test_unnest_py_docs.md)

### `tolist`

```
        pd.testing.assert_frame_equal(
            res.sort_values(by=res.columns.tolist()).reset_index(drop=True), gt
        )
```

[↑ Back to docs](test_unnest_py_docs.md)

### `type`

```
import infinity.index as index
from numpy import dtype
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_unnest_py_docs.md)


## U

### `uc2`

```
        res, extra_result = (
            table_obj.output(["c1", "unnest(c2) as uc2"]).filter("c1 > 2").to_df()
        )
```

[↑ Back to docs](test_unnest_py_docs.md)

### `unnest`

```

    # test/sql/dql/unnest/test_unnest.slt
    @pytest.mark.usefixtures("skip_if_http")
```

[↑ Back to docs](test_unnest_py_docs.md)

### `uri`

```
    if http:
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
```

[↑ Back to docs](test_unnest_py_docs.md)

### `usefixtures`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_unnest_py_docs.md)

### `utils`

```
from infinity_http import infinity_http
from common.utils import copy_data
from datetime import date, time, datetime
```

[↑ Back to docs](test_unnest_py_docs.md)


## Y

### `yield`

```
    request.cls.uri = uri
    yield
    request.cls.infinity_obj.disconnect()
```

[↑ Back to docs](test_unnest_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
