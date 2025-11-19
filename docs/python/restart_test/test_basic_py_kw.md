# Keywords Index: test_basic.py

**Source:** `python/restart_test/test_basic.py`
**Total Keywords:** 34

---


## A

### `assert`

```
        db_obj = infinity_obj.create_database("my_db", ConflictType.Error)
        assert db_obj is not None
        res = infinity_obj.drop_database(...
```

[↑ Back to docs](test_basic_py_docs.md)


## C

### `ConflictType`

```
from common import common_values
from infinity.common import ConflictType
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_basic_py_docs.md)

### `clear`

```
def test_0(infinity_runner: InfinityRunner):
    infinity_runner.clear()
    uri = common_values.TEST_LOCAL_HOST
```

[↑ Back to docs](test_basic_py_docs.md)

### `common`

```
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from common import common_values
from infinity.common import ConflictTyp...
```

[↑ Back to docs](test_basic_py_docs.md)

### `common_values`

```
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from common import common_values
from infinity.common import ConflictTyp...
```

[↑ Back to docs](test_basic_py_docs.md)

### `create_database`

```
    def part(infinity_obj):
        db_obj = infinity_obj.create_database("my_db", ConflictType.Error)
        assert db_obj is not None
```

[↑ Back to docs](test_basic_py_docs.md)


## D

### `db_obj`

```
    def part(infinity_obj):
        db_obj = infinity_obj.create_database("my_db", ConflictType.Error)
        assert db_obj is not None
```

[↑ Back to docs](test_basic_py_docs.md)

### `decorator`

```
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from common import common_values
```

[↑ Back to docs](test_basic_py_docs.md)

### `def`

```

def test_0(infinity_runner: InfinityRunner):
    infinity_runner.clear()
```

[↑ Back to docs](test_basic_py_docs.md)

### `drop_database`

```
        assert db_obj is not None
        res = infinity_obj.drop_database("my_db", ConflictType.Error)
        assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_basic_py_docs.md)


## E

### `Error`

```
from infinity.common import ConflictType
from infinity.errors import ErrorCode

```

[↑ Back to docs](test_basic_py_docs.md)

### `ErrorCode`

```
from infinity.common import ConflictType
from infinity.errors import ErrorCode

```

[↑ Back to docs](test_basic_py_docs.md)

### `error_code`

```
        res = infinity_obj.drop_database("my_db", ConflictType.Error)
        assert res.error_code == ErrorCode.OK

```

[↑ Back to docs](test_basic_py_docs.md)

### `errors`

```
from infinity.common import ConflictType
from infinity.errors import ErrorCode

```

[↑ Back to docs](test_basic_py_docs.md)


## F

### `for`

```

    for i in range(2):
        print(f"start step: {i}")
```

[↑ Back to docs](test_basic_py_docs.md)

### `from`

```
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from common import common_values
```

[↑ Back to docs](test_basic_py_docs.md)


## I

### `InfinityRunner`

```
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from common import common_values
```

[↑ Back to docs](test_basic_py_docs.md)

### `import`

```
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from common import common_values
```

[↑ Back to docs](test_basic_py_docs.md)

### `infinity`

```
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from common import common_values
```

[↑ Back to docs](test_basic_py_docs.md)

### `infinity_obj`

```
    @decorator
    def part(infinity_obj):
        db_obj = infinity_obj.create_database("my_db", ConflictType.Error)
```

[↑ Back to docs](test_basic_py_docs.md)

### `infinity_runner`

```
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from common import common_values
```

[↑ Back to docs](test_basic_py_docs.md)

### `infinity_runner_decorator_factory`

```
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from common import common_values
```

[↑ Back to docs](test_basic_py_docs.md)


## M

### `my_db`

```
    def part(infinity_obj):
        db_obj = infinity_obj.create_database("my_db", ConflictType.Error)
        assert db_obj is not None
```

[↑ Back to docs](test_basic_py_docs.md)


## N

### `None`

```

    decorator = infinity_runner_decorator_factory(None, uri, infinity_runner)

```

[↑ Back to docs](test_basic_py_docs.md)

### `not`

```
        db_obj = infinity_obj.create_database("my_db", ConflictType.Error)
        assert db_obj is not None
        res = infinity_obj.drop_database(...
```

[↑ Back to docs](test_basic_py_docs.md)


## P

### `part`

```
    @decorator
    def part(infinity_obj):
        db_obj = infinity_obj.create_database("my_db", ConflictType.Error)
```

[↑ Back to docs](test_basic_py_docs.md)

### `print`

```
    for i in range(2):
        print(f"start step: {i}")
        part()
```

[↑ Back to docs](test_basic_py_docs.md)


## R

### `range`

```

    for i in range(2):
        print(f"start step: {i}")
```

[↑ Back to docs](test_basic_py_docs.md)

### `res`

```
        assert db_obj is not None
        res = infinity_obj.drop_database("my_db", ConflictType.Error)
        assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_basic_py_docs.md)


## S

### `start`

```
    for i in range(2):
        print(f"start step: {i}")
        part()
```

[↑ Back to docs](test_basic_py_docs.md)

### `step`

```
    for i in range(2):
        print(f"start step: {i}")
        part()
```

[↑ Back to docs](test_basic_py_docs.md)


## T

### `TEST_LOCAL_HOST`

```
    infinity_runner.clear()
    uri = common_values.TEST_LOCAL_HOST

```

[↑ Back to docs](test_basic_py_docs.md)

### `test_0`

```

def test_0(infinity_runner: InfinityRunner):
    infinity_runner.clear()
```

[↑ Back to docs](test_basic_py_docs.md)


## U

### `uri`

```
    infinity_runner.clear()
    uri = common_values.TEST_LOCAL_HOST

```

[↑ Back to docs](test_basic_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
