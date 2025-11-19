# Keywords Index: test_infinity.py

**Source:** `python/test_pysdk/test_infinity.py`
**Total Keywords:** 51

---


## A

### `abspath`

```
from common import common_values
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_infinity_py_docs.md)

### `assert`

```
            self.infinity_obj = infinity.connect(self.uri)
        assert self.infinity_obj

```

[↑ Back to docs](test_infinity_py_docs.md)

### `autouse`

```
class TestInfinity:
    @pytest.fixture(autouse=True)
    def setup(self, http):
```

[↑ Back to docs](test_infinity_py_docs.md)


## C

### `class`

```
@pytest.mark.usefixtures("http")
class TestInfinity:
    @pytest.fixture(autouse=True)
```

[↑ Back to docs](test_infinity_py_docs.md)

### `client`

```
from infinity.errors import ErrorCode
from infinity.remote_thrift.client import ThriftInfinityClient
from common import common_values
```

[↑ Back to docs](test_infinity_py_docs.md)

### `common`

```
from infinity.remote_thrift.client import ThriftInfinityClient
from common import common_values
current_dir = os.path.dirname(os.path.abspath(__file__...
```

[↑ Back to docs](test_infinity_py_docs.md)

### `common_values`

```
from infinity.remote_thrift.client import ThriftInfinityClient
from common import common_values
current_dir = os.path.dirname(os.path.abspath(__file__...
```

[↑ Back to docs](test_infinity_py_docs.md)

### `connect`

```
            self.uri = common_values.TEST_LOCAL_HOST
            self.infinity_obj = infinity.connect(self.uri)
        assert self.infinity_obj
```

[↑ Back to docs](test_infinity_py_docs.md)

### `current_dir`

```
from common import common_values
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_infinity_py_docs.md)


## D

### `database_res`

```
        infinity_obj = ThriftInfinityClient(common_values.TEST_LOCAL_HOST)
        database_res = infinity_obj.get_database("default_db")
        prin...
```

[↑ Back to docs](test_infinity_py_docs.md)

### `db_names`

```
        database_res = self.infinity_obj.list_databases()
        assert "default_db" in database_res.db_names

```

[↑ Back to docs](test_infinity_py_docs.md)

### `def`

```
    @pytest.fixture(autouse=True)
    def setup(self, http):
        if http:
```

[↑ Back to docs](test_infinity_py_docs.md)

### `default_db`

```
        infinity_obj = ThriftInfinityClient(common_values.TEST_LOCAL_HOST)
        database_res = infinity_obj.get_database("default_db")
        prin...
```

[↑ Back to docs](test_infinity_py_docs.md)

### `dirname`

```
from common import common_values
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_infinity_py_docs.md)

### `disconnect`

```
    def teardown(self):
        self.infinity_obj.disconnect()

```

[↑ Back to docs](test_infinity_py_docs.md)


## E

### `ErrorCode`

```
import infinity
from infinity.errors import ErrorCode
from infinity.remote_thrift.client import ThriftInfinityClient
```

[↑ Back to docs](test_infinity_py_docs.md)

### `else`

```
            self.infinity_obj = infinity_http()
        else:
            self.uri = common_values.TEST_LOCAL_HOST
```

[↑ Back to docs](test_infinity_py_docs.md)

### `error_code`

```
        print(type(database_res))
        assert database_res.error_code == ErrorCode.OK
        # disconnect
```

[↑ Back to docs](test_infinity_py_docs.md)

### `errors`

```
import infinity
from infinity.errors import ErrorCode
from infinity.remote_thrift.client import ThriftInfinityClient
```

[↑ Back to docs](test_infinity_py_docs.md)


## F

### `fixture`

```

@pytest.mark.usefixtures("http")
class TestInfinity:
```

[↑ Back to docs](test_infinity_py_docs.md)

### `from`

```
import infinity
from infinity.errors import ErrorCode
from infinity.remote_thrift.client import ThriftInfinityClient
```

[↑ Back to docs](test_infinity_py_docs.md)


## G

### `get_database`

```
        infinity_obj = ThriftInfinityClient(common_values.TEST_LOCAL_HOST)
        database_res = infinity_obj.get_database("default_db")
        prin...
```

[↑ Back to docs](test_infinity_py_docs.md)


## H

### `http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http

```

[↑ Back to docs](test_infinity_py_docs.md)


## I

### `import`

```
import sys
import os
```

[↑ Back to docs](test_infinity_py_docs.md)

### `infinity`

```
import pytest
import infinity
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_infinity_py_docs.md)

### `infinity_http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http

```

[↑ Back to docs](test_infinity_py_docs.md)

### `infinity_obj`

```
            self.uri = common_values.TEST_LOCAL_HOST
            self.infinity_obj = infinity_http()
        else:
```

[↑ Back to docs](test_infinity_py_docs.md)

### `insert`

```
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http
```

[↑ Back to docs](test_infinity_py_docs.md)


## L

### `list_databases`

```
    def test_list_infinity(self):
        database_res = self.infinity_obj.list_databases()
        assert "default_db" in database_res.db_names
```

[↑ Back to docs](test_infinity_py_docs.md)


## M

### `mark`

```

@pytest.mark.usefixtures("http")
class TestInfinity:
```

[↑ Back to docs](test_infinity_py_docs.md)


## N

### `not`

```
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
```

[↑ Back to docs](test_infinity_py_docs.md)


## P

### `parent_dir`

```
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
```

[↑ Back to docs](test_infinity_py_docs.md)

### `path`

```
from common import common_values
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_infinity_py_docs.md)

### `print`

```
        database_res = infinity_obj.get_database("default_db")
        print(type(database_res))
        assert database_res.error_code == ErrorCode.O...
```

[↑ Back to docs](test_infinity_py_docs.md)

### `pytest`

```
import os
import pytest
import infinity
```

[↑ Back to docs](test_infinity_py_docs.md)


## R

### `remote_thrift`

```
from infinity.errors import ErrorCode
from infinity.remote_thrift.client import ThriftInfinityClient
from common import common_values
```

[↑ Back to docs](test_infinity_py_docs.md)

### `res`

```

@pytest.mark.usefixtures("http")
class TestInfinity:
```

[↑ Back to docs](test_infinity_py_docs.md)


## S

### `self`

```
    @pytest.fixture(autouse=True)
    def setup(self, http):
        if http:
```

[↑ Back to docs](test_infinity_py_docs.md)

### `setup`

```
    @pytest.fixture(autouse=True)
    def setup(self, http):
        if http:
```

[↑ Back to docs](test_infinity_py_docs.md)

### `skip_if_local_infinity`

```

    @pytest.mark.usefixtures("skip_if_local_infinity")
    def test_get_infinity(self):
```

[↑ Back to docs](test_infinity_py_docs.md)

### `sys`

```
import sys
import os
```

[↑ Back to docs](test_infinity_py_docs.md)


## T

### `TEST_LOCAL_HOST`

```
        if http:
            self.uri = common_values.TEST_LOCAL_HOST
            self.infinity_obj = infinity_http()
```

[↑ Back to docs](test_infinity_py_docs.md)

### `TestInfinity`

```
@pytest.mark.usefixtures("http")
class TestInfinity:
    @pytest.fixture(autouse=True)
```

[↑ Back to docs](test_infinity_py_docs.md)

### `ThriftInfinityClient`

```
from infinity.errors import ErrorCode
from infinity.remote_thrift.client import ThriftInfinityClient
from common import common_values
```

[↑ Back to docs](test_infinity_py_docs.md)

### `True`

```
class TestInfinity:
    @pytest.fixture(autouse=True)
    def setup(self, http):
```

[↑ Back to docs](test_infinity_py_docs.md)

### `teardown`

```

    def teardown(self):
        self.infinity_obj.disconnect()
```

[↑ Back to docs](test_infinity_py_docs.md)

### `test_get_infinity`

```
    @pytest.mark.usefixtures("skip_if_local_infinity")
    def test_get_infinity(self):
        infinity_obj = ThriftInfinityClient(common_values.TEST...
```

[↑ Back to docs](test_infinity_py_docs.md)

### `test_list_infinity`

```

    def test_list_infinity(self):
        database_res = self.infinity_obj.list_databases()
```

[↑ Back to docs](test_infinity_py_docs.md)

### `type`

```
        database_res = infinity_obj.get_database("default_db")
        print(type(database_res))
        assert database_res.error_code == ErrorCode.O...
```

[↑ Back to docs](test_infinity_py_docs.md)


## U

### `uri`

```
        if http:
            self.uri = common_values.TEST_LOCAL_HOST
            self.infinity_obj = infinity_http()
```

[↑ Back to docs](test_infinity_py_docs.md)

### `usefixtures`

```

@pytest.mark.usefixtures("http")
class TestInfinity:
```

[↑ Back to docs](test_infinity_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
