# Keywords Index: test_connection_pool.py

**Source:** `python/test_pysdk/test_connection_pool.py`
**Total Keywords:** 84

---


## A

### `abspath`

```
from infinity.errors import ErrorCode
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `assert`

```
            self.infinity_obj = infinity.connect(self.uri)
        assert self.infinity_obj

```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `autouse`

```
class TestInfinity:
    @pytest.fixture(autouse=True)
    def setup(self, http):
```

[↑ Back to docs](test_connection_pool_py_docs.md)


## C

### `ConflictType`

```
from infinity.connection_pool import ConnectionPool
from infinity.common import ConflictType

```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `ConnectionPool`

```
from common import common_values
from infinity.connection_pool import ConnectionPool
from infinity.common import ConflictType
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `class`

```
@pytest.mark.usefixtures("suffix")
class TestInfinity:
    @pytest.fixture(autouse=True)
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `cluster`

```

    #@pytest.mark.skip(reason = "cluster fail")
    @pytest.mark.usefixtures("skip_if_local_infinity")
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `common`

```
import pytest
from common import common_values
from infinity.connection_pool import ConnectionPool
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `common_values`

```
import pytest
from common import common_values
from infinity.connection_pool import ConnectionPool
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `conflict_type`

```

        infinity_obj.drop_database("my_database"+suffix, conflict_type=ConflictType.Ignore)
        db = infinity_obj.create_database("my_database"+s...
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `connect`

```
from common import common_values
from infinity.connection_pool import ConnectionPool
from infinity.common import ConflictType
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `connection`

```
from common import common_values
from infinity.connection_pool import ConnectionPool
from infinity.common import ConflictType
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `connection_pool`

```
from common import common_values
from infinity.connection_pool import ConnectionPool
from infinity.common import ConflictType
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `create_database`

```
        infinity_obj.drop_database("my_database"+suffix, conflict_type=ConflictType.Ignore)
        db = infinity_obj.create_database("my_database"+su...
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `created`

```
        infinity_obj = connection_pool.get_conn()
        _ = connection_pool.get_conn() # It's safe for user to not releasing (due to exception or so...
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `current_dir`

```
from infinity.errors import ErrorCode
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_connection_pool_py_docs.md)


## D

### `db_names`

```
        res = infinity_obj.list_databases()
        print(res.db_names)
        assert res is not None
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `def`

```
    @pytest.fixture(autouse=True)
    def setup(self, http):
        if http:
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `default_db`

```

        assert "default_db" in res.db_names
        assert "my_database"+suffix in res.db_names
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `destroy`

```
            assert "no exception when double release" == 0
        connection_pool.destroy()

```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `dirname`

```
from infinity.errors import ErrorCode
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `disconnect`

```
    def teardown(self):
        res = self.infinity_obj.disconnect()
        assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `double`

```
        else:
            assert "no exception when double release" == 0
        connection_pool.destroy()
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `drop_database`

```

        infinity_obj.drop_database("my_database"+suffix, conflict_type=ConflictType.Ignore)
        db = infinity_obj.create_database("my_database"+s...
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `due`

```
        infinity_obj = connection_pool.get_conn()
        _ = connection_pool.get_conn() # It's safe for user to not releasing (due to exception or so...
```

[↑ Back to docs](test_connection_pool_py_docs.md)


## E

### `Error`

```
import infinity
from infinity.errors import ErrorCode
current_dir = os.path.dirname(os.path.abspath(__file__))
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `ErrorCode`

```
import infinity
from infinity.errors import ErrorCode
current_dir = os.path.dirname(os.path.abspath(__file__))
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `Exception`

```
            connection_pool.release_conn(infinity_obj)
        except Exception as e:
            print(e)
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `else`

```
            self.infinity_obj = infinity_http()
        else:
            self.uri = common_values.TEST_LOCAL_HOST
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `error_code`

```
        res = self.infinity_obj.disconnect()
        assert res.error_code == ErrorCode.OK

```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `errors`

```
import infinity
from infinity.errors import ErrorCode
current_dir = os.path.dirname(os.path.abspath(__file__))
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `except`

```
        infinity_obj = connection_pool.get_conn()
        _ = connection_pool.get_conn() # It's safe for user to not releasing (due to exception or so...
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `exception`

```
        infinity_obj = connection_pool.get_conn()
        _ = connection_pool.get_conn() # It's safe for user to not releasing (due to exception or so...
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `external_infinity_obj`

```

        external_infinity_obj = infinity.connect(self.uri)
        connection_pool.release_conn(external_infinity_obj)
```

[↑ Back to docs](test_connection_pool_py_docs.md)


## F

### `fail`

```

    #@pytest.mark.skip(reason = "cluster fail")
    @pytest.mark.usefixtures("skip_if_local_infinity")
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `fixture`

```

@pytest.mark.usefixtures("http")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `for`

```
        infinity_obj = connection_pool.get_conn()
        _ = connection_pool.get_conn() # It's safe for user to not releasing (due to exception or so...
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `free_pool_`

```
        connection_pool = ConnectionPool(uri=self.uri, max_size=8)
        assert len(connection_pool.free_pool_) == 8

```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `from`

```
import pytest
from common import common_values
from infinity.connection_pool import ConnectionPool
```

[↑ Back to docs](test_connection_pool_py_docs.md)


## G

### `get_conn`

```

        infinity_obj = connection_pool.get_conn()
        _ = connection_pool.get_conn() # It's safe for user to not releasing (due to exception or s...
```

[↑ Back to docs](test_connection_pool_py_docs.md)


## H

### `http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http

```

[↑ Back to docs](test_connection_pool_py_docs.md)


## I

### `Ignore`

```

        infinity_obj.drop_database("my_database"+suffix, conflict_type=ConflictType.Ignore)
        db = infinity_obj.create_database("my_database"+s...
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `import`

```
import sys
import os
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `infinity`

```
from common import common_values
from infinity.connection_pool import ConnectionPool
from infinity.common import ConflictType
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `infinity_http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http

```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `infinity_obj`

```
            self.uri = common_values.TEST_LOCAL_HOST
            self.infinity_obj = infinity_http()
        else:
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `insert`

```
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http
```

[↑ Back to docs](test_connection_pool_py_docs.md)


## L

### `len`

```
        connection_pool = ConnectionPool(uri=self.uri, max_size=8)
        assert len(connection_pool.free_pool_) == 8

```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `list_databases`

```

        res = infinity_obj.list_databases()
        print(res.db_names)
```

[↑ Back to docs](test_connection_pool_py_docs.md)


## M

### `mark`

```

@pytest.mark.usefixtures("http")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `max_size`

```
    def test_connection_pool(self, suffix):
        connection_pool = ConnectionPool(uri=self.uri, max_size=8)
        assert len(connection_pool.free...
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `my_database`

```

        infinity_obj.drop_database("my_database"+suffix, conflict_type=ConflictType.Ignore)
        db = infinity_obj.create_database("my_database"+s...
```

[↑ Back to docs](test_connection_pool_py_docs.md)


## N

### `None`

```
        print(res.db_names)
        assert res is not None

```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `not`

```
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
```

[↑ Back to docs](test_connection_pool_py_docs.md)


## O

### `other`

```
        infinity_obj = connection_pool.get_conn()
        _ = connection_pool.get_conn() # It's safe for user to not releasing (due to exception or so...
```

[↑ Back to docs](test_connection_pool_py_docs.md)


## P

### `parent_dir`

```
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `path`

```
from infinity.errors import ErrorCode
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `print`

```
        res = infinity_obj.list_databases()
        print(res.db_names)
        assert res is not None
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `pytest`

```
import os
import pytest
from common import common_values
```

[↑ Back to docs](test_connection_pool_py_docs.md)


## R

### `reason`

```

    #@pytest.mark.skip(reason = "cluster fail")
    @pytest.mark.usefixtures("skip_if_local_infinity")
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `reasons`

```
        infinity_obj = connection_pool.get_conn()
        _ = connection_pool.get_conn() # It's safe for user to not releasing (due to exception or so...
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `release`

```

        connection_pool.release_conn(infinity_obj)
        assert len(connection_pool.free_pool_) == 6
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `release_conn`

```

        connection_pool.release_conn(infinity_obj)
        assert len(connection_pool.free_pool_) == 6
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `releasing`

```
        infinity_obj = connection_pool.get_conn()
        _ = connection_pool.get_conn() # It's safe for user to not releasing (due to exception or so...
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `res`

```

@pytest.mark.usefixtures("http")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_connection_pool_py_docs.md)


## S

### `safe`

```
        infinity_obj = connection_pool.get_conn()
        _ = connection_pool.get_conn() # It's safe for user to not releasing (due to exception or so...
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `self`

```
    @pytest.fixture(autouse=True)
    def setup(self, http):
        if http:
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `setup`

```
    @pytest.fixture(autouse=True)
    def setup(self, http):
        if http:
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `skip`

```

    #@pytest.mark.skip(reason = "cluster fail")
    @pytest.mark.usefixtures("skip_if_local_infinity")
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `skip_if_local_infinity`

```
    #@pytest.mark.skip(reason = "cluster fail")
    @pytest.mark.usefixtures("skip_if_local_infinity")
    def test_connection_pool(self, suffix):
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `some`

```
        infinity_obj = connection_pool.get_conn()
        _ = connection_pool.get_conn() # It's safe for user to not releasing (due to exception or so...
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `sort`

```

        res.db_names.sort()

```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `suffix`

```
@pytest.mark.usefixtures("http")
@pytest.mark.usefixtures("suffix")
class TestInfinity:
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `sys`

```
import sys
import os
```

[↑ Back to docs](test_connection_pool_py_docs.md)


## T

### `TEST_LOCAL_HOST`

```
        if http:
            self.uri = common_values.TEST_LOCAL_HOST
            self.infinity_obj = infinity_http()
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `TestInfinity`

```
@pytest.mark.usefixtures("suffix")
class TestInfinity:
    @pytest.fixture(autouse=True)
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `True`

```
class TestInfinity:
    @pytest.fixture(autouse=True)
    def setup(self, http):
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `teardown`

```

    def teardown(self):
        res = self.infinity_obj.disconnect()
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `test_connection_pool`

```
    @pytest.mark.usefixtures("skip_if_local_infinity")
    def test_connection_pool(self, suffix):
        connection_pool = ConnectionPool(uri=self.u...
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `try`

```

        try:
            connection_pool.release_conn(infinity_obj)
```

[↑ Back to docs](test_connection_pool_py_docs.md)


## U

### `uri`

```
        if http:
            self.uri = common_values.TEST_LOCAL_HOST
            self.infinity_obj = infinity_http()
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `usefixtures`

```

@pytest.mark.usefixtures("http")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_connection_pool_py_docs.md)

### `user`

```
        infinity_obj = connection_pool.get_conn()
        _ = connection_pool.get_conn() # It's safe for user to not releasing (due to exception or so...
```

[↑ Back to docs](test_connection_pool_py_docs.md)


## W

### `when`

```
        else:
            assert "no exception when double release" == 0
        connection_pool.destroy()
```

[↑ Back to docs](test_connection_pool_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
