# Keywords Index: test_drop.py

**Source:** `python/restart_test/test_drop.py`
**Total Keywords:** 66

---


## A

### `all`

```
class TestDrop:
    # drop table will drop all wal before so delete will not be replayed
    def test_drop_and_replay(self, infinity_runner: InfinityR...
```

[↑ Back to docs](test_drop_py_docs.md)

### `assert`

```
            res = table_obj.insert([{"c1": i} for i in range(10)])
            assert res.error_code == ErrorCode.OK
            # wait flush
```

[↑ Back to docs](test_drop_py_docs.md)


## B

### `before`

```
class TestDrop:
    # drop table will drop all wal before so delete will not be replayed
    def test_drop_and_replay(self, infinity_runner: InfinityR...
```

[↑ Back to docs](test_drop_py_docs.md)


## C

### `ckp`

```

            # wait for the drop be flushed in delta ckp
            time.sleep(3)
```

[↑ Back to docs](test_drop_py_docs.md)

### `class`

```

class TestDrop:
    # drop table will drop all wal before so delete will not be replayed
```

[↑ Back to docs](test_drop_py_docs.md)

### `clear`

```
        uri = common_values.TEST_LOCAL_HOST
        infinity_runner.clear()

```

[↑ Back to docs](test_drop_py_docs.md)

### `common`

```
import infinity
from common import common_values
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
```

[↑ Back to docs](test_drop_py_docs.md)

### `common_values`

```
import infinity
from common import common_values
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
```

[↑ Back to docs](test_drop_py_docs.md)

### `config`

```
    def test_drop_and_replay(self, infinity_runner: InfinityRunner):
        config = "test/data/config/restart_test/test_drop/1.toml"
        uri = c...
```

[↑ Back to docs](test_drop_py_docs.md)

### `create_table`

```
            db_obj = infinity_obj.get_database("default_db")
            table_obj = db_obj.create_table("test_drop", {"c1": {"type": "int"}})

```

[↑ Back to docs](test_drop_py_docs.md)


## D

### `data`

```
    def test_drop_and_replay(self, infinity_runner: InfinityRunner):
        config = "test/data/config/restart_test/test_drop/1.toml"
        uri = c...
```

[↑ Back to docs](test_drop_py_docs.md)

### `db_obj`

```

            db_obj = infinity_obj.get_database("default_db")
            table_obj = db_obj.create_table("test_drop", {"c1": {"type": "int"}})
```

[↑ Back to docs](test_drop_py_docs.md)

### `decorator`

```
from common import common_values
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
import time
```

[↑ Back to docs](test_drop_py_docs.md)

### `def`

```
    # drop table will drop all wal before so delete will not be replayed
    def test_drop_and_replay(self, infinity_runner: InfinityRunner):
        ...
```

[↑ Back to docs](test_drop_py_docs.md)

### `default_db`

```

            db_obj = infinity_obj.get_database("default_db")
            table_obj = db_obj.create_table("test_drop", {"c1": {"type": "int"}})
```

[↑ Back to docs](test_drop_py_docs.md)

### `delete`

```
class TestDrop:
    # drop table will drop all wal before so delete will not be replayed
    def test_drop_and_replay(self, infinity_runner: InfinityR...
```

[↑ Back to docs](test_drop_py_docs.md)

### `delta`

```

            # wait for the drop be flushed in delta ckp
            time.sleep(3)
```

[↑ Back to docs](test_drop_py_docs.md)

### `drop`

```
class TestDrop:
    # drop table will drop all wal before so delete will not be replayed
    def test_drop_and_replay(self, infinity_runner: InfinityR...
```

[↑ Back to docs](test_drop_py_docs.md)

### `drop_table`

```

            db_obj.drop_table("test_drop")

```

[↑ Back to docs](test_drop_py_docs.md)


## E

### `ErrorCode`

```
import time
from infinity.errors import ErrorCode

```

[↑ Back to docs](test_drop_py_docs.md)

### `Exception`

```
                table_obj = db_obj.get_table("test_drop")
            except Exception as e:
                assert e.error_code == ErrorCode.TABLE_NO...
```

[↑ Back to docs](test_drop_py_docs.md)

### `error_code`

```
            res = table_obj.insert([{"c1": i} for i in range(10)])
            assert res.error_code == ErrorCode.OK
            # wait flush
```

[↑ Back to docs](test_drop_py_docs.md)

### `errors`

```
import time
from infinity.errors import ErrorCode

```

[↑ Back to docs](test_drop_py_docs.md)

### `except`

```
                table_obj = db_obj.get_table("test_drop")
            except Exception as e:
                assert e.error_code == ErrorCode.TABLE_NO...
```

[↑ Back to docs](test_drop_py_docs.md)


## F

### `flush`

```
            assert res.error_code == ErrorCode.OK
            # wait flush
            time.sleep(2)
```

[↑ Back to docs](test_drop_py_docs.md)

### `flushed`

```

            # wait for the drop be flushed in delta ckp
            time.sleep(3)
```

[↑ Back to docs](test_drop_py_docs.md)

### `for`

```
class TestDrop:
    # drop table will drop all wal before so delete will not be replayed
    def test_drop_and_replay(self, infinity_runner: InfinityR...
```

[↑ Back to docs](test_drop_py_docs.md)

### `from`

```
import infinity
from common import common_values
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
```

[↑ Back to docs](test_drop_py_docs.md)


## G

### `get_database`

```

            db_obj = infinity_obj.get_database("default_db")
            table_obj = db_obj.create_table("test_drop", {"c1": {"type": "int"}})
```

[↑ Back to docs](test_drop_py_docs.md)

### `get_table`

```
            try:
                table_obj = db_obj.get_table("test_drop")
            except Exception as e:
```

[↑ Back to docs](test_drop_py_docs.md)


## I

### `InfinityRunner`

```
from common import common_values
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
import time
```

[↑ Back to docs](test_drop_py_docs.md)

### `import`

```
import infinity
from common import common_values
```

[↑ Back to docs](test_drop_py_docs.md)

### `infinity`

```
import infinity
from common import common_values
```

[↑ Back to docs](test_drop_py_docs.md)

### `infinity_obj`

```
        @decorator
        def part1(infinity_obj):

```

[↑ Back to docs](test_drop_py_docs.md)

### `infinity_runner`

```
from common import common_values
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
import time
```

[↑ Back to docs](test_drop_py_docs.md)

### `infinity_runner_decorator_factory`

```
from common import common_values
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
import time
```

[↑ Back to docs](test_drop_py_docs.md)

### `insert`

```

            res = table_obj.insert([{"c1": i} for i in range(10)])
            assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_drop_py_docs.md)

### `int`

```
            db_obj = infinity_obj.get_database("default_db")
            table_obj = db_obj.create_table("test_drop", {"c1": {"type": "int"}})

```

[↑ Back to docs](test_drop_py_docs.md)


## N

### `not`

```
class TestDrop:
    # drop table will drop all wal before so delete will not be replayed
    def test_drop_and_replay(self, infinity_runner: InfinityR...
```

[↑ Back to docs](test_drop_py_docs.md)

### `nothing`

```

        # replay nothing
        @decorator
```

[↑ Back to docs](test_drop_py_docs.md)


## P

### `part1`

```
        @decorator
        def part1(infinity_obj):

```

[↑ Back to docs](test_drop_py_docs.md)

### `part2`

```
        @decorator
        def part2(infinity_obj):

```

[↑ Back to docs](test_drop_py_docs.md)


## R

### `range`

```

            res = table_obj.insert([{"c1": i} for i in range(10)])
            assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_drop_py_docs.md)

### `replay`

```
class TestDrop:
    # drop table will drop all wal before so delete will not be replayed
    def test_drop_and_replay(self, infinity_runner: InfinityR...
```

[↑ Back to docs](test_drop_py_docs.md)

### `replayed`

```
class TestDrop:
    # drop table will drop all wal before so delete will not be replayed
    def test_drop_and_replay(self, infinity_runner: InfinityR...
```

[↑ Back to docs](test_drop_py_docs.md)

### `res`

```
    def test_drop_and_replay(self, infinity_runner: InfinityRunner):
        config = "test/data/config/restart_test/test_drop/1.toml"
        uri = c...
```

[↑ Back to docs](test_drop_py_docs.md)

### `restart_test`

```
    def test_drop_and_replay(self, infinity_runner: InfinityRunner):
        config = "test/data/config/restart_test/test_drop/1.toml"
        uri = c...
```

[↑ Back to docs](test_drop_py_docs.md)


## S

### `self`

```
    # drop table will drop all wal before so delete will not be replayed
    def test_drop_and_replay(self, infinity_runner: InfinityRunner):
        ...
```

[↑ Back to docs](test_drop_py_docs.md)

### `sleep`

```
            # wait flush
            time.sleep(2)

```

[↑ Back to docs](test_drop_py_docs.md)


## T

### `TABLE_NOT_EXIST`

```
            except Exception as e:
                assert e.error_code == ErrorCode.TABLE_NOT_EXIST

```

[↑ Back to docs](test_drop_py_docs.md)

### `TEST_LOCAL_HOST`

```
        config = "test/data/config/restart_test/test_drop/1.toml"
        uri = common_values.TEST_LOCAL_HOST
        infinity_runner.clear()
```

[↑ Back to docs](test_drop_py_docs.md)

### `TestDrop`

```

class TestDrop:
    # drop table will drop all wal before so delete will not be replayed
```

[↑ Back to docs](test_drop_py_docs.md)

### `table`

```
class TestDrop:
    # drop table will drop all wal before so delete will not be replayed
    def test_drop_and_replay(self, infinity_runner: InfinityR...
```

[↑ Back to docs](test_drop_py_docs.md)

### `table_obj`

```
            db_obj = infinity_obj.get_database("default_db")
            table_obj = db_obj.create_table("test_drop", {"c1": {"type": "int"}})

```

[↑ Back to docs](test_drop_py_docs.md)

### `test`

```
    # drop table will drop all wal before so delete will not be replayed
    def test_drop_and_replay(self, infinity_runner: InfinityRunner):
        ...
```

[↑ Back to docs](test_drop_py_docs.md)

### `test_drop`

```
    # drop table will drop all wal before so delete will not be replayed
    def test_drop_and_replay(self, infinity_runner: InfinityRunner):
        ...
```

[↑ Back to docs](test_drop_py_docs.md)

### `test_drop_and_replay`

```
    # drop table will drop all wal before so delete will not be replayed
    def test_drop_and_replay(self, infinity_runner: InfinityRunner):
        ...
```

[↑ Back to docs](test_drop_py_docs.md)

### `the`

```

            # wait for the drop be flushed in delta ckp
            time.sleep(3)
```

[↑ Back to docs](test_drop_py_docs.md)

### `time`

```
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
import time
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_drop_py_docs.md)

### `toml`

```
    def test_drop_and_replay(self, infinity_runner: InfinityRunner):
        config = "test/data/config/restart_test/test_drop/1.toml"
        uri = c...
```

[↑ Back to docs](test_drop_py_docs.md)

### `try`

```
            db_obj = infinity_obj.get_database("default_db")
            try:
                table_obj = db_obj.get_table("test_drop")
```

[↑ Back to docs](test_drop_py_docs.md)

### `type`

```
            db_obj = infinity_obj.get_database("default_db")
            table_obj = db_obj.create_table("test_drop", {"c1": {"type": "int"}})

```

[↑ Back to docs](test_drop_py_docs.md)


## U

### `uri`

```
        config = "test/data/config/restart_test/test_drop/1.toml"
        uri = common_values.TEST_LOCAL_HOST
        infinity_runner.clear()
```

[↑ Back to docs](test_drop_py_docs.md)


## W

### `wait`

```
            assert res.error_code == ErrorCode.OK
            # wait flush
            time.sleep(2)
```

[↑ Back to docs](test_drop_py_docs.md)

### `wal`

```
class TestDrop:
    # drop table will drop all wal before so delete will not be replayed
    def test_drop_and_replay(self, infinity_runner: InfinityR...
```

[↑ Back to docs](test_drop_py_docs.md)

### `will`

```
class TestDrop:
    # drop table will drop all wal before so delete will not be replayed
    def test_drop_and_replay(self, infinity_runner: InfinityR...
```

[↑ Back to docs](test_drop_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
