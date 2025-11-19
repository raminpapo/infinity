# Keywords Index: test_condition.py

**Source:** `python/test_pysdk/test_condition.py`
**Total Keywords:** 51

---


## A

### `abspath`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_condition_py_docs.md)

### `and`

```
            "c1 != 1",
            "c1 > 1 and c2 < 2 or c3 = 3.3",
            "-8 < c1 and c1 <= -7",
```

[↑ Back to docs](test_condition_py_docs.md)

### `assert`

```
            self.infinity_obj = infinity.connect(self.uri)
        assert self.infinity_obj

```

[↑ Back to docs](test_condition_py_docs.md)

### `autouse`

```
class TestInfinity:
    @pytest.fixture(autouse=True)
    def setup(self, http):
```

[↑ Back to docs](test_condition_py_docs.md)


## C

### `class`

```
@pytest.mark.usefixtures("suffix")
class TestInfinity:
    @pytest.fixture(autouse=True)
```

[↑ Back to docs](test_condition_py_docs.md)

### `common`

```
import pytest
from common import common_values
from sqlglot import condition
```

[↑ Back to docs](test_condition_py_docs.md)

### `common_values`

```
import pytest
from common import common_values
from sqlglot import condition
```

[↑ Back to docs](test_condition_py_docs.md)

### `cond`

```
from common import common_values
from sqlglot import condition
from infinity.remote_thrift.table import traverse_conditions
```

[↑ Back to docs](test_condition_py_docs.md)

### `cond_str`

```
    def test_condition(self):
        for cond_str in [
            "c1 = 1",
```

[↑ Back to docs](test_condition_py_docs.md)

### `condition`

```
from common import common_values
from sqlglot import condition
from infinity.remote_thrift.table import traverse_conditions
```

[↑ Back to docs](test_condition_py_docs.md)

### `connect`

```
            self.uri = common_values.TEST_LOCAL_HOST
            self.infinity_obj = infinity.connect(self.uri)
        assert self.infinity_obj
```

[↑ Back to docs](test_condition_py_docs.md)

### `current_dir`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_condition_py_docs.md)


## D

### `def`

```
    @pytest.fixture(autouse=True)
    def setup(self, http):
        if http:
```

[↑ Back to docs](test_condition_py_docs.md)

### `dirname`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_condition_py_docs.md)

### `disconnect`

```
    def teardown(self):
        res = self.infinity_obj.disconnect()
        assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_condition_py_docs.md)


## E

### `ErrorCode`

```
import infinity
from infinity.errors import ErrorCode

```

[↑ Back to docs](test_condition_py_docs.md)

### `else`

```
            self.infinity_obj = infinity_http()
        else:
            self.uri = common_values.TEST_LOCAL_HOST
```

[↑ Back to docs](test_condition_py_docs.md)

### `error_code`

```
        res = self.infinity_obj.disconnect()
        assert res.error_code == ErrorCode.OK

```

[↑ Back to docs](test_condition_py_docs.md)

### `errors`

```
import infinity
from infinity.errors import ErrorCode

```

[↑ Back to docs](test_condition_py_docs.md)


## F

### `fixture`

```

@pytest.mark.usefixtures("http")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_condition_py_docs.md)

### `for`

```
    def test_condition(self):
        for cond_str in [
            "c1 = 1",
```

[↑ Back to docs](test_condition_py_docs.md)

### `from`

```
import pytest
from common import common_values
from sqlglot import condition
```

[↑ Back to docs](test_condition_py_docs.md)


## H

### `http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http

```

[↑ Back to docs](test_condition_py_docs.md)


## I

### `import`

```
import sys
import os
```

[↑ Back to docs](test_condition_py_docs.md)

### `infinity`

```
from sqlglot import condition
from infinity.remote_thrift.table import traverse_conditions
import infinity
```

[↑ Back to docs](test_condition_py_docs.md)

### `infinity_http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http

```

[↑ Back to docs](test_condition_py_docs.md)

### `infinity_obj`

```
            self.uri = common_values.TEST_LOCAL_HOST
            self.infinity_obj = infinity_http()
        else:
```

[↑ Back to docs](test_condition_py_docs.md)

### `insert`

```
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http
```

[↑ Back to docs](test_condition_py_docs.md)


## M

### `mark`

```

@pytest.mark.usefixtures("http")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_condition_py_docs.md)


## N

### `NOT`

```
            "c1 IN (1,2,3)",
            "c1 NOT IN (1,2,3)",
        ]:
```

[↑ Back to docs](test_condition_py_docs.md)

### `not`

```
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
```

[↑ Back to docs](test_condition_py_docs.md)


## P

### `parent_dir`

```
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
```

[↑ Back to docs](test_condition_py_docs.md)

### `path`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_condition_py_docs.md)

### `print`

```
        ]:
            print(cond_str)
            cond = condition(cond_str)
```

[↑ Back to docs](test_condition_py_docs.md)

### `pytest`

```
import os
import pytest
from common import common_values
```

[↑ Back to docs](test_condition_py_docs.md)


## R

### `remote_thrift`

```
from sqlglot import condition
from infinity.remote_thrift.table import traverse_conditions
import infinity
```

[↑ Back to docs](test_condition_py_docs.md)

### `res`

```

@pytest.mark.usefixtures("http")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_condition_py_docs.md)


## S

### `self`

```
    @pytest.fixture(autouse=True)
    def setup(self, http):
        if http:
```

[↑ Back to docs](test_condition_py_docs.md)

### `setup`

```
    @pytest.fixture(autouse=True)
    def setup(self, http):
        if http:
```

[↑ Back to docs](test_condition_py_docs.md)

### `sqlglot`

```
from common import common_values
from sqlglot import condition
from infinity.remote_thrift.table import traverse_conditions
```

[↑ Back to docs](test_condition_py_docs.md)

### `suffix`

```
@pytest.mark.usefixtures("http")
@pytest.mark.usefixtures("suffix")
class TestInfinity:
```

[↑ Back to docs](test_condition_py_docs.md)

### `sys`

```
import sys
import os
```

[↑ Back to docs](test_condition_py_docs.md)


## T

### `TEST_LOCAL_HOST`

```
        if http:
            self.uri = common_values.TEST_LOCAL_HOST
            self.infinity_obj = infinity_http()
```

[↑ Back to docs](test_condition_py_docs.md)

### `TestInfinity`

```
@pytest.mark.usefixtures("suffix")
class TestInfinity:
    @pytest.fixture(autouse=True)
```

[↑ Back to docs](test_condition_py_docs.md)

### `True`

```
class TestInfinity:
    @pytest.fixture(autouse=True)
    def setup(self, http):
```

[↑ Back to docs](test_condition_py_docs.md)

### `table`

```
from sqlglot import condition
from infinity.remote_thrift.table import traverse_conditions
import infinity
```

[↑ Back to docs](test_condition_py_docs.md)

### `teardown`

```

    def teardown(self):
        res = self.infinity_obj.disconnect()
```

[↑ Back to docs](test_condition_py_docs.md)

### `test_condition`

```

    def test_condition(self):
        for cond_str in [
```

[↑ Back to docs](test_condition_py_docs.md)

### `traverse_conditions`

```
from sqlglot import condition
from infinity.remote_thrift.table import traverse_conditions
import infinity
```

[↑ Back to docs](test_condition_py_docs.md)


## U

### `uri`

```
        if http:
            self.uri = common_values.TEST_LOCAL_HOST
            self.infinity_obj = infinity_http()
```

[↑ Back to docs](test_condition_py_docs.md)

### `usefixtures`

```

@pytest.mark.usefixtures("http")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_condition_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
