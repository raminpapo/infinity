# Keywords Index: test_database.py

**Source:** `python/test_pysdk/test_database.py`
**Total Keywords:** 160

---


## A

### `abspath`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_database_py_docs.md)

### `all`

```
            - "default_db"
        expect: all operations successfully
        """
```

[↑ Back to docs](test_database_py_docs.md)

### `and`

```
            for db_name in dbs.db_names:
                if (db_name.startswith("test_pysdk") and db_name.endswith(suffix)) or db_name == "default_db"...
```

[↑ Back to docs](test_database_py_docs.md)

### `apis`

```
        """
        target: test table apis
        method:
```

[↑ Back to docs](test_database_py_docs.md)

### `append`

```
                    assert db_name in ['test_pysdk_test_repeatedly_create_drop_show_databases' + suffix, "default_db"]
                    res_dbs.app...
```

[↑ Back to docs](test_database_py_docs.md)

### `are`

```
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
```

[↑ Back to docs](test_database_py_docs.md)

### `args`

```
        assert e.type == InfinityException
        assert e.value.args[0] == ErrorCode.INVALID_IDENTIFIER_NAME

```

[↑ Back to docs](test_database_py_docs.md)

### `assert`

```
        db = self.infinity_obj.create_database(db_name)
        assert db

```

[↑ Back to docs](test_database_py_docs.md)


## C

### `ConflictType`

```
import pytest
from infinity.common import ConflictType, InfinityException
from common import common_values
```

[↑ Back to docs](test_database_py_docs.md)

### `can`

```

        # 3. get "default_db" db(using default), if not switch to default, my_database can't be dropped.
        db = self.infinity_obj.get_database(...
```

[↑ Back to docs](test_database_py_docs.md)

### `class`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_database_py_docs.md)

### `cls`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
    else:
```

[↑ Back to docs](test_database_py_docs.md)

### `common`

```
import pytest
from infinity.common import ConflictType, InfinityException
from common import common_values
```

[↑ Back to docs](test_database_py_docs.md)

### `common_values`

```
from infinity.common import ConflictType, InfinityException
from common import common_values
import infinity
```

[↑ Back to docs](test_database_py_docs.md)

### `config`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_database_py_docs.md)

### `conflict_type`

```

    @pytest.mark.parametrize("conflict_type", [ConflictType.Error,
                                               ConflictType.Ignore,
```

[↑ Back to docs](test_database_py_docs.md)

### `connect`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity.connect(uri)
    request.cls.uri = uri
```

[↑ Back to docs](test_database_py_docs.md)

### `create`

```
        method:
        1. create databases
            - 'my_database'         √
```

[↑ Back to docs](test_database_py_docs.md)

### `create_database`

```
        # infinity
        db = self.infinity_obj.create_database(db_name)
        assert db
```

[↑ Back to docs](test_database_py_docs.md)

### `current_dir`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_database_py_docs.md)


## D

### `DB_NOT_EXIST`

```
        assert e.type == InfinityException
        assert e.value.args[0] == ErrorCode.DB_NOT_EXIST

```

[↑ Back to docs](test_database_py_docs.md)

### `DEFAULT_DB`

```
        assert db._db_name == "default_db"
        db = self.infinity_obj.get_database("DEFAULT_DB")
        print(db)
```

[↑ Back to docs](test_database_py_docs.md)

### `DROPPING_USING_DB`

```
        assert e.type == InfinityException
        assert e.value.args[0] == ErrorCode.DROPPING_USING_DB

```

[↑ Back to docs](test_database_py_docs.md)

### `DUPLICATE_DATABASE_NAME`

```
        assert e.type == InfinityException
        assert e.value.args[0] == ErrorCode.DUPLICATE_DATABASE_NAME

```

[↑ Back to docs](test_database_py_docs.md)

### `dash`

```
            - 'my_database!@#'      ❌
            - 'my-database-dash'    ❌
            - '123_database'        ❌
```

[↑ Back to docs](test_database_py_docs.md)

### `database`

```
class TestInfinity:
    def _test_database(self, suffix):
        """
```

[↑ Back to docs](test_database_py_docs.md)

### `database_name`

```
    @pytest.mark.usefixtures("skip_if_http")
    def test_create_upper_database_name(self, suffix):
        db_upper_name = "MY_DATABASE" + suffix.upp...
```

[↑ Back to docs](test_database_py_docs.md)

### `databases`

```
        method:
        1. create databases
            - 'my_database'         √
```

[↑ Back to docs](test_database_py_docs.md)

### `db1`

```
        with pytest.raises(InfinityException) as e:
            self.infinity_obj.get_database("db1")
        assert e.type == InfinityException
```

[↑ Back to docs](test_database_py_docs.md)

### `db_lower_name`

```
        db_upper_name = "MY_DATABASE" + suffix.upper()
        db_lower_name = "my_database" + suffix.lower()
        self.infinity_obj.drop_database(...
```

[↑ Back to docs](test_database_py_docs.md)

### `db_name`

```

        db_name = "test_pysdk_my_database" + suffix

```

[↑ Back to docs](test_database_py_docs.md)

### `db_names`

```
            res_dbs = []
            for db_name in dbs.db_names:
                if (db_name.startswith("test_pysdk") and db_name.endswith(suffix)) o...
```

[↑ Back to docs](test_database_py_docs.md)

### `db_upper_name`

```
    def test_create_upper_database_name(self, suffix):
        db_upper_name = "MY_DATABASE" + suffix.upper()
        db_lower_name = "my_database" + ...
```

[↑ Back to docs](test_database_py_docs.md)

### `dbs`

```
            # 2.2 show database
            dbs = self.infinity_obj.list_databases()
            res_dbs = []
```

[↑ Back to docs](test_database_py_docs.md)

### `def`

```
@pytest.fixture(scope="class")
def http(request):
    return request.config.getoption("--http")
```

[↑ Back to docs](test_database_py_docs.md)

### `default`

```
            - 'my_database'
            - "default_db"
        3. drop databases
```

[↑ Back to docs](test_database_py_docs.md)

### `default_db`

```
            - 'my_database'
            - "default_db"
        3. drop databases
```

[↑ Back to docs](test_database_py_docs.md)

### `dirname`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_database_py_docs.md)

### `disconnect`

```
    yield
    request.cls.infinity_obj.disconnect()

```

[↑ Back to docs](test_database_py_docs.md)

### `drop`

```
            - "default_db"
        3. drop databases
            - 'my_database'
```

[↑ Back to docs](test_database_py_docs.md)

### `drop_database`

```

        self.infinity_obj.drop_database(db_name, ConflictType.Ignore)

```

[↑ Back to docs](test_database_py_docs.md)

### `dropped`

```
        2. show existent db
        3. show dropped db
        4. show invalid name db
```

[↑ Back to docs](test_database_py_docs.md)


## E

### `ERROR`

```
        with pytest.raises(InfinityException) as e:
            # with pytest.raises(Exception, match="ERROR:3021, Not existed entry*"):
            t...
```

[↑ Back to docs](test_database_py_docs.md)

### `Error`

```
import infinity
from infinity.errors import ErrorCode

```

[↑ Back to docs](test_database_py_docs.md)

### `ErrorCode`

```
import infinity
from infinity.errors import ErrorCode

```

[↑ Back to docs](test_database_py_docs.md)

### `Exception`

```
import pytest
from infinity.common import ConflictType, InfinityException
from common import common_values
```

[↑ Back to docs](test_database_py_docs.md)

### `else`

```
        request.cls.infinity_obj = infinity_http()
    else:
        uri = common_values.TEST_LOCAL_HOST
```

[↑ Back to docs](test_database_py_docs.md)

### `endswith`

```
            for db_name in dbs.db_names:
                if (db_name.startswith("test_pysdk") and db_name.endswith(suffix)) or db_name == "default_db"...
```

[↑ Back to docs](test_database_py_docs.md)

### `entry`

```
        with pytest.raises(InfinityException) as e:
            # with pytest.raises(Exception, match="ERROR:3021, Not existed entry*"):
            t...
```

[↑ Back to docs](test_database_py_docs.md)

### `error_code`

```
        res = self.infinity_obj.drop_database(db_name)
        assert res.error_code == ErrorCode.OK

```

[↑ Back to docs](test_database_py_docs.md)

### `errors`

```
import infinity
from infinity.errors import ErrorCode

```

[↑ Back to docs](test_database_py_docs.md)

### `existed`

```
        with pytest.raises(InfinityException) as e:
            # with pytest.raises(Exception, match="ERROR:3021, Not existed entry*"):
            t...
```

[↑ Back to docs](test_database_py_docs.md)

### `existent`

```
        method:
        1. show non-existent db
        2. show existent db
```

[↑ Back to docs](test_database_py_docs.md)

### `exists`

```

        # option: if not exists
        # other options are invalid
```

[↑ Back to docs](test_database_py_docs.md)

### `expect`

```
            - "default_db"
        expect: all operations successfully
        """
```

[↑ Back to docs](test_database_py_docs.md)


## F

### `fixture`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_database_py_docs.md)

### `for`

```
        # 2. create db with invalid name
        for db_name in common_values.invalid_name_array:
            with pytest.raises(InfinityException) as...
```

[↑ Back to docs](test_database_py_docs.md)

### `from`

```
import pytest
from infinity.common import ConflictType, InfinityException
from common import common_values
```

[↑ Back to docs](test_database_py_docs.md)


## G

### `get`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_database_py_docs.md)

### `get_database`

```
        with pytest.raises(InfinityException) as e:
            self.infinity_obj.get_database("db1")
        assert e.type == InfinityException
```

[↑ Back to docs](test_database_py_docs.md)

### `getoption`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_database_py_docs.md)


## H

### `http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http

```

[↑ Back to docs](test_database_py_docs.md)


## I

### `INVALID_CONFLICT_TYPE`

```
        assert e.type == InfinityException
        assert e.value.args[0] == ErrorCode.INVALID_CONFLICT_TYPE

```

[↑ Back to docs](test_database_py_docs.md)

### `INVALID_IDENTIFIER_NAME`

```
        assert e.type == InfinityException
        assert e.value.args[0] == ErrorCode.INVALID_IDENTIFIER_NAME

```

[↑ Back to docs](test_database_py_docs.md)

### `Ignore`

```

        self.infinity_obj.drop_database(db_name, ConflictType.Ignore)

```

[↑ Back to docs](test_database_py_docs.md)

### `InfinityException`

```
import pytest
from infinity.common import ConflictType, InfinityException
from common import common_values
```

[↑ Back to docs](test_database_py_docs.md)

### `import`

```
import sys
import os
```

[↑ Back to docs](test_database_py_docs.md)

### `infinity`

```
import pytest
from infinity.common import ConflictType, InfinityException
from common import common_values
```

[↑ Back to docs](test_database_py_docs.md)

### `infinity_http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http

```

[↑ Back to docs](test_database_py_docs.md)

### `infinity_obj`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
    else:
```

[↑ Back to docs](test_database_py_docs.md)

### `insert`

```
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http
```

[↑ Back to docs](test_database_py_docs.md)

### `invalid`

```

    def _test_create_database_invalid_name(self, suffix):
        """
```

[↑ Back to docs](test_database_py_docs.md)

### `invalid_name_array`

```
        # 2. create db with invalid name
        for db_name in common_values.invalid_name_array:
            with pytest.raises(InfinityException) as...
```

[↑ Back to docs](test_database_py_docs.md)


## J

### `join`

```

            thread1.join()
            thread2.join()
```

[↑ Back to docs](test_database_py_docs.md)


## L

### `len`

```
                    res_dbs.append(db_name)
            assert len(res_dbs) == 2

```

[↑ Back to docs](test_database_py_docs.md)

### `list`

```
            - ''                    ❌
        2. list databases
            - 'my_database'
```

[↑ Back to docs](test_database_py_docs.md)

### `list_databases`

```
            # 2.2 show database
            dbs = self.infinity_obj.list_databases()
            res_dbs = []
```

[↑ Back to docs](test_database_py_docs.md)

### `loop_count`

```
    def _test_repeatedly_create_drop_show_databases(self, suffix):
        loop_count = 100

```

[↑ Back to docs](test_database_py_docs.md)

### `lower`

```
        db_upper_name = "MY_DATABASE" + suffix.upper()
        db_lower_name = "my_database" + suffix.lower()
        self.infinity_obj.drop_database(...
```

[↑ Back to docs](test_database_py_docs.md)


## M

### `MY_DATABASE`

```
    def test_create_upper_database_name(self, suffix):
        db_upper_name = "MY_DATABASE" + suffix.upper()
        db_lower_name = "my_database" + ...
```

[↑ Back to docs](test_database_py_docs.md)

### `mark`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_database_py_docs.md)

### `match`

```
        with pytest.raises(InfinityException) as e:
            # with pytest.raises(Exception, match="ERROR:3021, Not existed entry*"):
            t...
```

[↑ Back to docs](test_database_py_docs.md)

### `method`

```
        target: test table apis
        method:
        1. create databases
```

[↑ Back to docs](test_database_py_docs.md)

### `my_database`

```
        1. create databases
            - 'my_database'         √
            - 'my_database!@#'      ❌
```

[↑ Back to docs](test_database_py_docs.md)


## N

### `Not`

```
        with pytest.raises(InfinityException) as e:
            # with pytest.raises(Exception, match="ERROR:3021, Not existed entry*"):
            t...
```

[↑ Back to docs](test_database_py_docs.md)

### `name`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_database_py_docs.md)

### `non`

```
        method:
        1. show non-existent db
        2. show existent db
```

[↑ Back to docs](test_database_py_docs.md)

### `not`

```
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
```

[↑ Back to docs](test_database_py_docs.md)


## O

### `operations`

```
            - "default_db"
        expect: all operations successfully
        """
```

[↑ Back to docs](test_database_py_docs.md)

### `option`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_database_py_docs.md)

### `options`

```
        # option: if not exists
        # other options are invalid
        with pytest.raises(InfinityException) as e:
```

[↑ Back to docs](test_database_py_docs.md)

### `other`

```
        # option: if not exists
        # other options are invalid
        with pytest.raises(InfinityException) as e:
```

[↑ Back to docs](test_database_py_docs.md)


## P

### `param`

```

    @pytest.mark.parametrize("conflict_type", [ConflictType.Error,
                                               ConflictType.Ignore,
```

[↑ Back to docs](test_database_py_docs.md)

### `parametrize`

```

    @pytest.mark.parametrize("conflict_type", [ConflictType.Error,
                                               ConflictType.Ignore,
```

[↑ Back to docs](test_database_py_docs.md)

### `parent_dir`

```
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
```

[↑ Back to docs](test_database_py_docs.md)

### `path`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_database_py_docs.md)

### `print`

```
        assert db
        print(db._db_name)

```

[↑ Back to docs](test_database_py_docs.md)

### `pytest`

```
import threading
import pytest
from infinity.common import ConflictType, InfinityException
```

[↑ Back to docs](test_database_py_docs.md)


## R

### `Replace`

```
    @pytest.mark.parametrize("conflict_type", [
        pytest.param(ConflictType.Replace),
        pytest.param(2),
```

[↑ Back to docs](test_database_py_docs.md)

### `raises`

```

        with pytest.raises(InfinityException) as e:
            self.infinity_obj.create_database("test_pysdk_my_database!@#")
```

[↑ Back to docs](test_database_py_docs.md)

### `range`

```

        for i in range(loop_count):
            # 2.1 create database:
```

[↑ Back to docs](test_database_py_docs.md)

### `request`

```
@pytest.fixture(scope="class")
def http(request):
    return request.config.getoption("--http")
```

[↑ Back to docs](test_database_py_docs.md)

### `res`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_database_py_docs.md)

### `res_dbs`

```
            dbs = self.infinity_obj.list_databases()
            res_dbs = []
            for db_name in dbs.db_names:
```

[↑ Back to docs](test_database_py_docs.md)

### `return`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_database_py_docs.md)


## S

### `scope`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_database_py_docs.md)

### `self`

```
class TestInfinity:
    def _test_database(self, suffix):
        """
```

[↑ Back to docs](test_database_py_docs.md)

### `server`

```

        1. connect server

```

[↑ Back to docs](test_database_py_docs.md)

### `setup_class`

```
@pytest.fixture(scope="class")
def setup_class(request, http):
    if http:
```

[↑ Back to docs](test_database_py_docs.md)

### `show`

```

    def _test_repeatedly_create_drop_show_databases(self, suffix):
        loop_count = 100
```

[↑ Back to docs](test_database_py_docs.md)

### `show_database`

```

    def _test_repeatedly_create_drop_show_databases(self, suffix):
        loop_count = 100
```

[↑ Back to docs](test_database_py_docs.md)

### `skip_if_http`

```

    @pytest.mark.usefixtures("skip_if_http")
    def test_create_upper_database_name(self, suffix):
```

[↑ Back to docs](test_database_py_docs.md)

### `start`

```
            for db_name in dbs.db_names:
                if (db_name.startswith("test_pysdk") and db_name.endswith(suffix)) or db_name == "default_db"...
```

[↑ Back to docs](test_database_py_docs.md)

### `startswith`

```
            for db_name in dbs.db_names:
                if (db_name.startswith("test_pysdk") and db_name.endswith(suffix)) or db_name == "default_db"...
```

[↑ Back to docs](test_database_py_docs.md)

### `string`

```
    @pytest.mark.parametrize("conflict_type", [pytest.param(1.1),
                                               pytest.param("#@$@!%string"),
       ...
```

[↑ Back to docs](test_database_py_docs.md)

### `successfully`

```
            - "default_db"
        expect: all operations successfully
        """
```

[↑ Back to docs](test_database_py_docs.md)

### `suffix`

```
@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
class TestInfinity:
```

[↑ Back to docs](test_database_py_docs.md)

### `switch`

```

        # 3. get "default_db" db(using default), if not switch to default, my_database can't be dropped.
        db = self.infinity_obj.get_database(...
```

[↑ Back to docs](test_database_py_docs.md)

### `sys`

```
import sys
import os
```

[↑ Back to docs](test_database_py_docs.md)


## T

### `TEST_LOCAL_HOST`

```
    if http:
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
```

[↑ Back to docs](test_database_py_docs.md)

### `TestInfinity`

```
@pytest.mark.usefixtures("suffix")
class TestInfinity:
    def _test_database(self, suffix):
```

[↑ Back to docs](test_database_py_docs.md)

### `Thread`

```

        thread1 = threading.Thread(target=self.infinity_obj.drop_database("test_get_drop_db_with_two_thread" + suffix),
                             ...
```

[↑ Back to docs](test_database_py_docs.md)

### `table`

```
        """
        target: test table apis
        method:
```

[↑ Back to docs](test_database_py_docs.md)

### `tables`

```
            - 'my_database'
        4. list tables:
            - "default_db"
```

[↑ Back to docs](test_database_py_docs.md)

### `target`

```
        """
        target: test table apis
        method:
```

[↑ Back to docs](test_database_py_docs.md)

### `test`

```
import threading
import pytest
from infinity.common import ConflictType, InfinityException
```

[↑ Back to docs](test_database_py_docs.md)

### `test_create_invalid_option`

```
    def test_create_with_invalid_option(self, conflict_type, suffix):
        self.infinity_obj.drop_database("test_create_invalid_option" + suffix, C...
```

[↑ Back to docs](test_database_py_docs.md)

### `test_create_option`

```
        # create db
        self.infinity_obj.drop_database("test_create_option" + suffix, ConflictType.Ignore)
        self.infinity_obj.create_datab...
```

[↑ Back to docs](test_database_py_docs.md)

### `test_create_same_db_in_different_threads`

```

    def _test_create_same_db_in_different_threads(self, suffix):
        # connect
```

[↑ Back to docs](test_database_py_docs.md)

### `test_create_upper_database_name`

```
    @pytest.mark.usefixtures("skip_if_http")
    def test_create_upper_database_name(self, suffix):
        db_upper_name = "MY_DATABASE" + suffix.upp...
```

[↑ Back to docs](test_database_py_docs.md)

### `test_create_with_invalid_option`

```
                                               ])
    def test_create_with_invalid_option(self, conflict_type, suffix):
        self.infinity_obj.drop...
```

[↑ Back to docs](test_database_py_docs.md)

### `test_create_with_valid_option`

```
                                               ])
    def test_create_with_valid_option(self, conflict_type, suffix):
        # create db
```

[↑ Back to docs](test_database_py_docs.md)

### `test_database`

```
class TestInfinity:
    def _test_database(self, suffix):
        """
```

[↑ Back to docs](test_database_py_docs.md)

### `test_drop_option`

```
    ])
    def test_drop_option_with_valid_option(self, conflict_type, suffix):
        # create db
```

[↑ Back to docs](test_database_py_docs.md)

### `test_drop_option_with_valid_option`

```
    ])
    def test_drop_option_with_valid_option(self, conflict_type, suffix):
        # create db
```

[↑ Back to docs](test_database_py_docs.md)

### `test_get_drop_db_with_two_thread`

```

    def _test_get_drop_db_with_two_threads(self, suffix):
        # connect
```

[↑ Back to docs](test_database_py_docs.md)

### `test_pysdk`

```

        db_name = "test_pysdk_my_database" + suffix

```

[↑ Back to docs](test_database_py_docs.md)

### `test_pysdk_my`

```

        db_name = "test_pysdk_my_database" + suffix

```

[↑ Back to docs](test_database_py_docs.md)

### `test_pysdk_my_database`

```

        db_name = "test_pysdk_my_database" + suffix

```

[↑ Back to docs](test_database_py_docs.md)

### `test_pysdk_test_repeatedly_create_drop_show_databases`

```
            # 2.1 create database:
            db = self.infinity_obj.create_database('test_pysdk_test_repeatedly_create_drop_show_databases' + suffix...
```

[↑ Back to docs](test_database_py_docs.md)

### `thread1`

```

        thread1 = threading.Thread(target=self.infinity_obj.drop_database("test_get_drop_db_with_two_thread" + suffix),
                             ...
```

[↑ Back to docs](test_database_py_docs.md)

### `thread2`

```
            # with pytest.raises(Exception, match="ERROR:3021, Not existed entry*"):
            thread2 = threading.Thread(
                target=se...
```

[↑ Back to docs](test_database_py_docs.md)

### `threading`

```
import os
import threading
import pytest
```

[↑ Back to docs](test_database_py_docs.md)

### `type`

```
            self.infinity_obj.create_database("test_pysdk_my_database!@#")
        assert e.type == InfinityException
        assert e.value.args[0] =...
```

[↑ Back to docs](test_database_py_docs.md)


## U

### `upper`

```
    @pytest.mark.usefixtures("skip_if_http")
    def test_create_upper_database_name(self, suffix):
        db_upper_name = "MY_DATABASE" + suffix.upp...
```

[↑ Back to docs](test_database_py_docs.md)

### `uri`

```
    if http:
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
```

[↑ Back to docs](test_database_py_docs.md)

### `usefixtures`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_database_py_docs.md)

### `using`

```

        # 2. get db(using db)
        db = self.infinity_obj.get_database(db_name)
```

[↑ Back to docs](test_database_py_docs.md)


## V

### `value`

```
from infinity.common import ConflictType, InfinityException
from common import common_values
import infinity
```

[↑ Back to docs](test_database_py_docs.md)


## W

### `with`

```

        with pytest.raises(InfinityException) as e:
            self.infinity_obj.create_database("test_pysdk_my_database!@#")
```

[↑ Back to docs](test_database_py_docs.md)


## Y

### `yield`

```
    request.cls.uri = uri
    yield
    request.cls.infinity_obj.disconnect()
```

[↑ Back to docs](test_database_py_docs.md)


## _

### `_db_name`

```
        assert db
        print(db._db_name)

```

[↑ Back to docs](test_database_py_docs.md)

### `_test_create_database_invalid_name`

```

    def _test_create_database_invalid_name(self, suffix):
        """
```

[↑ Back to docs](test_database_py_docs.md)

### `_test_create_same_db_in_different_threads`

```

    def _test_create_same_db_in_different_threads(self, suffix):
        # connect
```

[↑ Back to docs](test_database_py_docs.md)

### `_test_database`

```
class TestInfinity:
    def _test_database(self, suffix):
        """
```

[↑ Back to docs](test_database_py_docs.md)

### `_test_drop_database_with_invalid_name`

```

    def _test_drop_database_with_invalid_name(self, suffix):
        """
```

[↑ Back to docs](test_database_py_docs.md)

### `_test_drop_non_existent_db`

```

    def _test_drop_non_existent_db(self, suffix):

```

[↑ Back to docs](test_database_py_docs.md)

### `_test_get_db`

```

    def _test_get_db(self, suffix):
        """
```

[↑ Back to docs](test_database_py_docs.md)

### `_test_get_drop_db_with_two_threads`

```

    def _test_get_drop_db_with_two_threads(self, suffix):
        # connect
```

[↑ Back to docs](test_database_py_docs.md)

### `_test_repeatedly_create_drop_show_databases`

```

    def _test_repeatedly_create_drop_show_databases(self, suffix):
        loop_count = 100
```

[↑ Back to docs](test_database_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
