# Keywords Index: test_insert_delete_update.py

**Source:** `python/parallel_test/test_insert_delete_update.py`
**Total Keywords:** 72

---


## A

### `append`

```
        for i in range(kNumThread):
            threads.append(Thread(target=random_exec, args=[connection_pool, end_time, i]))
        for i in range...
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `args`

```
        for i in range(kNumThread):
            threads.append(Thread(target=random_exec, args=[connection_pool, end_time, i]))
        for i in range...
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `assert`

```
        res = db_obj.drop_table(table_name, ConflictType.Ignore)
        assert res.error_code == ErrorCode.OK
        table_obj = db_obj.create_table...
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)


## C

### `ConflictType`

```
from threading import Thread
from infinity.common import ConflictType
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `ConnectionPool`

```
from infinity.errors import ErrorCode
from infinity.connection_pool import ConnectionPool
kRunningTime = 30
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `class`

```

class TestInsertDeleteUpdate:
    def test_insert_delete_update_parallel_vec(self, get_infinity_connection_pool):
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `common`

```
from threading import Thread
from infinity.common import ConflictType
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `connection_pool`

```
from infinity.errors import ErrorCode
from infinity.connection_pool import ConnectionPool
kRunningTime = 30
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `create_table`

```
        assert res.error_code == ErrorCode.OK
        table_obj = db_obj.create_table(table_name,
                                        {"tag": {"ty...
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)


## D

### `db_name`

```
        infinity_obj = connection_pool.get_conn()
        db_name = "default_db"
        table_name = "parallel_insert_delete_update_test"
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `db_obj`

```
        table_name = "parallel_insert_delete_update_test"
        db_obj = infinity_obj.get_database(db_name)
        res = db_obj.drop_table(table_na...
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `def`

```
class TestInsertDeleteUpdate:
    def test_insert_delete_update_parallel_vec(self, get_infinity_connection_pool):
        connection_pool = get_infini...
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `default_db`

```
        infinity_obj = connection_pool.get_conn()
        db_name = "default_db"
        table_name = "parallel_insert_delete_update_test"
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `delete`

```
class TestInsertDeleteUpdate:
    def test_insert_delete_update_parallel_vec(self, get_infinity_connection_pool):
        connection_pool = get_infini...
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `drop_table`

```
        db_obj = infinity_obj.get_database(db_name)
        res = db_obj.drop_table(table_name, ConflictType.Ignore)
        assert res.error_code == ...
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)


## E

### `Error`

```
from infinity.common import ConflictType
from infinity.errors import ErrorCode
from infinity.connection_pool import ConnectionPool
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `ErrorCode`

```
from infinity.common import ConflictType
from infinity.errors import ErrorCode
from infinity.connection_pool import ConnectionPool
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `Exception`

```
        table_obj.insert(value)
    except Exception as e:
        print(e)
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `elif`

```
            insert(table_obj)
        elif rand_v == 1:
            print(thread_id, "delete")
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `end_time`

```
        threads = []
        end_time = time.time() + kRunningTime
        for i in range(kNumThread):
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `error_code`

```
        res = db_obj.drop_table(table_name, ConflictType.Ignore)
        assert res.error_code == ErrorCode.OK
        table_obj = db_obj.create_table...
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `errors`

```
from infinity.common import ConflictType
from infinity.errors import ErrorCode
from infinity.connection_pool import ConnectionPool
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `except`

```
        table_obj.insert(value)
    except Exception as e:
        print(e)
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `extra_result`

```
        table_obj = db_obj.get_table(table_name)
        res, extra_result = table_obj.output(['*']).to_df()
        print(res)
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)


## F

### `float`

```
        table_obj = db_obj.create_table(table_name,
                                        {"tag": {"type": "int"}, "c1": {"type": "vector,4,float"}}...
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `for`

```
        end_time = time.time() + kRunningTime
        for i in range(kNumThread):
            threads.append(Thread(target=random_exec, args=[connecti...
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `from`

```
import random
from threading import Thread
from infinity.common import ConflictType
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)


## G

### `get_conn`

```
        connection_pool = get_infinity_connection_pool
        infinity_obj = connection_pool.get_conn()
        db_name = "default_db"
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `get_database`

```
        table_name = "parallel_insert_delete_update_test"
        db_obj = infinity_obj.get_database(db_name)
        res = db_obj.drop_table(table_na...
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `get_infinity_connection_pool`

```
class TestInsertDeleteUpdate:
    def test_insert_delete_update_parallel_vec(self, get_infinity_connection_pool):
        connection_pool = get_infini...
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `get_table`

```
        db_obj = infinity_obj.get_database(db_name)
        table_obj = db_obj.get_table(table_name)
        res, extra_result = table_obj.output(['*'...
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)


## I

### `Ignore`

```
        db_obj = infinity_obj.get_database(db_name)
        res = db_obj.drop_table(table_name, ConflictType.Ignore)
        assert res.error_code == ...
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `import`

```
import time

```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `infinity`

```
from threading import Thread
from infinity.common import ConflictType
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `infinity_obj`

```
        connection_pool = get_infinity_connection_pool
        infinity_obj = connection_pool.get_conn()
        db_name = "default_db"
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `insert`

```
class TestInsertDeleteUpdate:
    def test_insert_delete_update_parallel_vec(self, get_infinity_connection_pool):
        connection_pool = get_infini...
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `int`

```
        table_obj = db_obj.create_table(table_name,
                                        {"tag": {"type": "int"}, "c1": {"type": "vector,4,float"}}...
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)


## J

### `join`

```
        for i in range(len(threads)):
            threads[i].join()

```

[↑ Back to docs](test_insert_delete_update_py_docs.md)


## L

### `len`

```
            threads.append(Thread(target=random_exec, args=[connection_pool, end_time, i]))
        for i in range(len(threads)):
            threads[...
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)


## O

### `output`

```
        table_obj = db_obj.get_table(table_name)
        res, extra_result = table_obj.output(['*']).to_df()
        print(res)
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)


## P

### `parallel_insert_delete_update_test`

```
        db_name = "default_db"
        table_name = "parallel_insert_delete_update_test"
        db_obj = infinity_obj.get_database(db_name)
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `print`

```
        res, extra_result = table_obj.output(['*']).to_df()
        print(res)
        res = db_obj.drop_table(table_name, ConflictType.Error)
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `pytest`

```

import pytest
import random
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)


## R

### `rand_v`

```
    while time.time() < end_time:
        rand_v = random.randint(0, 4)
        if rand_v == 0:
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `randint`

```
        for i in range(100):
            value.append({"tag": random.randint(0, 9),
                          "c1": [random.random(), random.random(),...
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `random`

```
import pytest
import random
from threading import Thread
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `random_exec`

```
        for i in range(kNumThread):
            threads.append(Thread(target=random_exec, args=[connection_pool, end_time, i]))
        for i in range...
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `range`

```
        end_time = time.time() + kRunningTime
        for i in range(kNumThread):
            threads.append(Thread(target=random_exec, args=[connecti...
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `release_conn`

```
                                        {"tag": {"type": "int"}, "c1": {"type": "vector,4,float"}}, ConflictType.Error)
        connection_pool.releas...
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `res`

```
        db_obj = infinity_obj.get_database(db_name)
        res = db_obj.drop_table(table_name, ConflictType.Ignore)
        assert res.error_code == ...
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)


## S

### `search`

```

def search(table_obj):
    res, extra_result = table_obj.output(['*']).to_df()
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `self`

```
class TestInsertDeleteUpdate:
    def test_insert_delete_update_parallel_vec(self, get_infinity_connection_pool):
        connection_pool = get_infini...
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `start`

```
        for i in range(len(threads)):
            threads[i].start()
        for i in range(len(threads)):
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)


## T

### `TestInsertDeleteUpdate`

```

class TestInsertDeleteUpdate:
    def test_insert_delete_update_parallel_vec(self, get_infinity_connection_pool):
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `Thread`

```
import random
from threading import Thread
from infinity.common import ConflictType
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `table_name`

```
        db_name = "default_db"
        table_name = "parallel_insert_delete_update_test"
        db_obj = infinity_obj.get_database(db_name)
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `table_obj`

```
        assert res.error_code == ErrorCode.OK
        table_obj = db_obj.create_table(table_name,
                                        {"tag": {"ty...
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `tag`

```
        table_obj = db_obj.create_table(table_name,
                                        {"tag": {"type": "int"}, "c1": {"type": "vector,4,float"}}...
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `target`

```
        for i in range(kNumThread):
            threads.append(Thread(target=random_exec, args=[connection_pool, end_time, i]))
        for i in range...
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `test_insert_delete_update_parallel_vec`

```
class TestInsertDeleteUpdate:
    def test_insert_delete_update_parallel_vec(self, get_infinity_connection_pool):
        connection_pool = get_infini...
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `thread_id`

```

def random_exec(connection_pool: ConnectionPool, end_time, thread_id):
    infinity_obj = connection_pool.get_conn()
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `threading`

```
import random
from threading import Thread
from infinity.common import ConflictType
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `threads`

```

        threads = []
        end_time = time.time() + kRunningTime
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `time`

```
import time

```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `to_df`

```
        table_obj = db_obj.get_table(table_name)
        res, extra_result = table_obj.output(['*']).to_df()
        print(res)
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `try`

```
def insert(table_obj):
    try:
        value = []
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `type`

```
        table_obj = db_obj.create_table(table_name,
                                        {"tag": {"type": "int"}, "c1": {"type": "vector,4,float"}}...
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)


## U

### `updata`

```

def updata(table_obj):
    try:
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `update`

```
class TestInsertDeleteUpdate:
    def test_insert_delete_update_parallel_vec(self, get_infinity_connection_pool):
        connection_pool = get_infini...
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)


## V

### `value`

```
    try:
        value = []
        for i in range(100):
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)

### `vector`

```
        table_obj = db_obj.create_table(table_name,
                                        {"tag": {"type": "int"}, "c1": {"type": "vector,4,float"}}...
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)


## W

### `while`

```
    table_obj = db_obj.get_table(table_name)
    while time.time() < end_time:
        rand_v = random.randint(0, 4)
```

[↑ Back to docs](test_insert_delete_update_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
