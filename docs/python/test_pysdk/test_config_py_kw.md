# Keywords Index: test_config.py

**Source:** `python/test_pysdk/test_config.py`
**Total Keywords:** 69

---


## A

### `abspath`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_config_py_docs.md)

### `args`

```
            assert e.type == InfinityException
            assert e.value.args[0] == ErrorCode.DATA_TYPE_MISMATCH

```

[↑ Back to docs](test_config_py_docs.md)

### `assert`

```
        res = self.infinity_obj.show_config("log_level")
        assert res.error_code == ErrorCode.OK
        old_value = res.config_value
```

[↑ Back to docs](test_config_py_docs.md)


## C

### `Config`

```
            assert e.value.args[0] == ErrorCode.INVALID_COMMAND
            assert e.value.args[1] == "Invalid command: Config mem_index_capacity is r...
```

[↑ Back to docs](test_config_py_docs.md)

### `class`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_config_py_docs.md)

### `cleanup_interval`

```

        # cleanup_interval
        res = self.infinity_obj.show_config("cleanup_interval")
```

[↑ Back to docs](test_config_py_docs.md)

### `cls`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
    else:
```

[↑ Back to docs](test_config_py_docs.md)

### `command`

```
            assert e.value.args[0] == ErrorCode.INVALID_COMMAND
            assert e.value.args[1] == "Invalid command: Config mem_index_capacity is r...
```

[↑ Back to docs](test_config_py_docs.md)

### `common`

```
import infinity.index as index
from common import common_values
from infinity.common import InfinityException
```

[↑ Back to docs](test_config_py_docs.md)

### `common_values`

```
import infinity.index as index
from common import common_values
from infinity.common import InfinityException
```

[↑ Back to docs](test_config_py_docs.md)

### `config`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_config_py_docs.md)

### `config_value`

```
        assert res.error_code == ErrorCode.OK
        old_value = res.config_value

```

[↑ Back to docs](test_config_py_docs.md)

### `connect`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity.connect(uri)
    request.cls.uri = uri
```

[↑ Back to docs](test_config_py_docs.md)

### `current_dir`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_config_py_docs.md)


## D

### `DATA_TYPE_MISMATCH`

```
            assert e.type == InfinityException
            assert e.value.args[0] == ErrorCode.DATA_TYPE_MISMATCH

```

[↑ Back to docs](test_config_py_docs.md)

### `debug`

```

        res = self.infinity_obj.set_config("log_level", "debug")
        assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_config_py_docs.md)

### `def`

```
@pytest.fixture(scope="class")
def http(request):
    return request.config.getoption("--http")
```

[↑ Back to docs](test_config_py_docs.md)

### `dirname`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_config_py_docs.md)

### `disconnect`

```
    yield
    request.cls.infinity_obj.disconnect()

```

[↑ Back to docs](test_config_py_docs.md)


## E

### `ErrorCode`

```
from infinity.common import InfinityException
from infinity.errors import ErrorCode
import infinity
```

[↑ Back to docs](test_config_py_docs.md)

### `else`

```
        request.cls.infinity_obj = infinity_http()
    else:
        uri = common_values.TEST_LOCAL_HOST
```

[↑ Back to docs](test_config_py_docs.md)

### `error_code`

```
        res = self.infinity_obj.show_config("log_level")
        assert res.error_code == ErrorCode.OK
        old_value = res.config_value
```

[↑ Back to docs](test_config_py_docs.md)

### `errors`

```
from infinity.common import InfinityException
from infinity.errors import ErrorCode
import infinity
```

[↑ Back to docs](test_config_py_docs.md)


## F

### `fixture`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_config_py_docs.md)

### `from`

```
import infinity.index as index
from common import common_values
from infinity.common import InfinityException
```

[↑ Back to docs](test_config_py_docs.md)


## G

### `getoption`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_config_py_docs.md)


## H

### `http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http

```

[↑ Back to docs](test_config_py_docs.md)


## I

### `INVALID_COMMAND`

```
            assert e.type == InfinityException
            assert e.value.args[0] == ErrorCode.INVALID_COMMAND
            assert e.value.args[1] == "...
```

[↑ Back to docs](test_config_py_docs.md)

### `InfinityException`

```
from common import common_values
from infinity.common import InfinityException
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_config_py_docs.md)

### `Invalid`

```
            assert e.value.args[0] == ErrorCode.INVALID_COMMAND
            assert e.value.args[1] == "Invalid command: Config mem_index_capacity is r...
```

[↑ Back to docs](test_config_py_docs.md)

### `import`

```
import importlib
import sys
```

[↑ Back to docs](test_config_py_docs.md)

### `importlib`

```
import importlib
import sys
```

[↑ Back to docs](test_config_py_docs.md)

### `index`

```
import polars as pl
import infinity.index as index
from common import common_values
```

[↑ Back to docs](test_config_py_docs.md)

### `infinity`

```
import polars as pl
import infinity.index as index
from common import common_values
```

[↑ Back to docs](test_config_py_docs.md)

### `infinity_http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http

```

[↑ Back to docs](test_config_py_docs.md)

### `infinity_obj`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
    else:
```

[↑ Back to docs](test_config_py_docs.md)

### `insert`

```
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http
```

[↑ Back to docs](test_config_py_docs.md)


## L

### `log_level`

```
    def test_set_config(self, suffix):
        # log_level
        res = self.infinity_obj.show_config("log_level")
```

[↑ Back to docs](test_config_py_docs.md)

### `lower`

```
        assert res.error_code == ErrorCode.OK
        assert res.config_value.lower() == "debug"

```

[↑ Back to docs](test_config_py_docs.md)


## M

### `mark`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_config_py_docs.md)

### `mem_index_capacity`

```
        with pytest.raises(InfinityException) as e:
            self.infinity_obj.set_config("mem_index_capacity", old_value + 1000)
            asser...
```

[↑ Back to docs](test_config_py_docs.md)


## N

### `not`

```
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
```

[↑ Back to docs](test_config_py_docs.md)


## O

### `old_value`

```
        assert res.error_code == ErrorCode.OK
        old_value = res.config_value

```

[↑ Back to docs](test_config_py_docs.md)

### `only`

```

        # read-only config
        with pytest.raises(InfinityException) as e:
```

[↑ Back to docs](test_config_py_docs.md)


## P

### `parent_dir`

```
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
```

[↑ Back to docs](test_config_py_docs.md)

### `path`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_config_py_docs.md)

### `polars`

```
import pytest
import polars as pl
import infinity.index as index
```

[↑ Back to docs](test_config_py_docs.md)

### `pytest`

```
import os
import pytest
import polars as pl
```

[↑ Back to docs](test_config_py_docs.md)


## R

### `raises`

```

        with pytest.raises(InfinityException) as e:
            self.infinity_obj.set_config("log_level", 1)
```

[↑ Back to docs](test_config_py_docs.md)

### `read`

```

        # read-only config
        with pytest.raises(InfinityException) as e:
```

[↑ Back to docs](test_config_py_docs.md)

### `request`

```
@pytest.fixture(scope="class")
def http(request):
    return request.config.getoption("--http")
```

[↑ Back to docs](test_config_py_docs.md)

### `res`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_config_py_docs.md)

### `return`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_config_py_docs.md)


## S

### `scope`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_config_py_docs.md)

### `self`

```
class TestInfinity:
    def test_set_config(self, suffix):
        # log_level
```

[↑ Back to docs](test_config_py_docs.md)

### `set_config`

```
class TestInfinity:
    def test_set_config(self, suffix):
        # log_level
```

[↑ Back to docs](test_config_py_docs.md)

### `setup_class`

```
@pytest.fixture(scope="class")
def setup_class(request, http):
    if http:
```

[↑ Back to docs](test_config_py_docs.md)

### `show_config`

```
        # log_level
        res = self.infinity_obj.show_config("log_level")
        assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_config_py_docs.md)

### `suffix`

```
@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
class TestInfinity:
```

[↑ Back to docs](test_config_py_docs.md)

### `sys`

```
import importlib
import sys
import os
```

[↑ Back to docs](test_config_py_docs.md)


## T

### `TEST_LOCAL_HOST`

```
    if http:
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
```

[↑ Back to docs](test_config_py_docs.md)

### `TestInfinity`

```
@pytest.mark.usefixtures("suffix")
class TestInfinity:
    def test_set_config(self, suffix):
```

[↑ Back to docs](test_config_py_docs.md)

### `test_set_config`

```
class TestInfinity:
    def test_set_config(self, suffix):
        # log_level
```

[↑ Back to docs](test_config_py_docs.md)

### `type`

```
            self.infinity_obj.set_config("log_level", 1)
            assert e.type == InfinityException
            assert e.value.args[0] == ErrorCod...
```

[↑ Back to docs](test_config_py_docs.md)


## U

### `uri`

```
    if http:
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
```

[↑ Back to docs](test_config_py_docs.md)

### `usefixtures`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_config_py_docs.md)


## V

### `value`

```
import infinity.index as index
from common import common_values
from infinity.common import InfinityException
```

[↑ Back to docs](test_config_py_docs.md)


## W

### `with`

```

        with pytest.raises(InfinityException) as e:
            self.infinity_obj.set_config("log_level", 1)
```

[↑ Back to docs](test_config_py_docs.md)


## Y

### `yield`

```
    request.cls.uri = uri
    yield
    request.cls.infinity_obj.disconnect()
```

[↑ Back to docs](test_config_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
