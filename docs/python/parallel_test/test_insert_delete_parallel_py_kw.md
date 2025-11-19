# Keywords Index: test_insert_delete_parallel.py

**Source:** `python/parallel_test/test_insert_delete_parallel.py`
**Total Keywords:** 94

---


## A

### `Append`

```
            except Exception as e:
                print(f"Append into table {table_name} failed. {e}")
            else:
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `acquire`

```
        start_i = 0
        lock.acquire()
        if count_num[0] < max_count and random.randint(0, 1) == 0:
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `and`

```
import pytest
import random
from threading import Thread, Lock
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `append`

```
        for i in range(kNumThread):
            threads.append(
                Thread(target=worker_thread, args=[connection_pool, count_num, i])
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `args`

```
            threads.append(
                Thread(target=worker_thread, args=[connection_pool, count_num, i])
            )
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `assert`

```
        res = db_obj.drop_table(table_name, ConflictType.Ignore)
        assert res.error_code == ErrorCode.OK
        table_obj = db_obj.create_table...
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)


## B

### `batch_size`

```

batch_size = 500
max_count = batch_size * 200
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `break`

```
                if count_num[0] == max_count:
                    break
                else:
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)


## C

### `ConflictType`

```
from threading import Thread, Lock
from infinity.common import ConflictType
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `ConnectionPool`

```
from infinity.errors import ErrorCode
from infinity.connection_pool import ConnectionPool

```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `choice`

```
    while True:
        choice = random.randint(0, 1)
        start_i = 0
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `class`

```

class TestInsertDeleteParallel:
    def test_insert_and_delete_parallel(self, get_infinity_connection_pool):
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `common`

```
from threading import Thread, Lock
from infinity.common import ConflictType
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `connection_pool`

```
from infinity.errors import ErrorCode
from infinity.connection_pool import ConnectionPool

```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `continue`

```
                else:
                    continue
            else:
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `count_num`

```

        count_num = [0]
        threads = []
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `create_index`

```
        )
        table_obj.create_index(
            "text_index", index.IndexInfo("text", index.IndexType.FullText)
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `create_table`

```
        assert res.error_code == ErrorCode.OK
        table_obj = db_obj.create_table(
            table_name, {"id": {"type": "int64"}, "text": {"typ...
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)


## D

### `Delete`

```

class TestInsertDeleteParallel:
    def test_insert_and_delete_parallel(self, get_infinity_connection_pool):
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `db_name`

```
        infinity_obj = connection_pool.get_conn()
        db_name = "default_db"
        table_name = "parallel_insert_delete_test"
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `db_obj`

```
        table_name = "parallel_insert_delete_test"
        db_obj = infinity_obj.get_database(db_name)
        res = db_obj.drop_table(table_name, Con...
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `def`

```
class TestInsertDeleteParallel:
    def test_insert_and_delete_parallel(self, get_infinity_connection_pool):
        connection_pool = get_infinity_co...
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `default_db`

```
        infinity_obj = connection_pool.get_conn()
        db_name = "default_db"
        table_name = "parallel_insert_delete_test"
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `delete`

```
class TestInsertDeleteParallel:
    def test_insert_and_delete_parallel(self, get_infinity_connection_pool):
        connection_pool = get_infinity_co...
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `delete_id`

```
                delete_index = random.randint(0, len(deleting_list) - 1)
                delete_id = deleting_list[delete_index]
                delet...
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `delete_index`

```
            else:
                delete_index = random.randint(0, len(deleting_list) - 1)
                delete_id = deleting_list[delete_index]
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `deleting_list`

```
lock = Lock()
deleting_list = []
kNumThread = 8
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `drop_table`

```
        db_obj = infinity_obj.get_database(db_name)
        res = db_obj.drop_table(table_name, ConflictType.Ignore)
        assert res.error_code == ...
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)


## E

### `Error`

```
from infinity.common import ConflictType
from infinity.errors import ErrorCode
from infinity.connection_pool import ConnectionPool
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `ErrorCode`

```
from infinity.common import ConflictType
from infinity.errors import ErrorCode
from infinity.connection_pool import ConnectionPool
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `Exception`

```
                table_obj.insert(value)
            except Exception as e:
                print(f"Append into table {table_name} failed. {e}")
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `else`

```
                print(f"Append into table {table_name} failed. {e}")
            else:
                lock.acquire()
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `error_code`

```
        res = db_obj.drop_table(table_name, ConflictType.Ignore)
        assert res.error_code == ErrorCode.OK
        table_obj = db_obj.create_table...
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `errors`

```
from infinity.common import ConflictType
from infinity.errors import ErrorCode
from infinity.connection_pool import ConnectionPool
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `except`

```
                table_obj.insert(value)
            except Exception as e:
                print(f"Append into table {table_name} failed. {e}")
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)


## F

### `FullText`

```
        table_obj.create_index(
            "text_index", index.IndexInfo("text", index.IndexType.FullText)
        )
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `failed`

```
            except Exception as e:
                print(f"Append into table {table_name} failed. {e}")
            else:
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `for`

```
        threads = []
        for i in range(kNumThread):
            threads.append(
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `from`

```
import random
from threading import Thread, Lock
from infinity.common import ConflictType
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)


## G

### `get_conn`

```
        connection_pool = get_infinity_connection_pool
        infinity_obj = connection_pool.get_conn()
        db_name = "default_db"
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `get_database`

```
        table_name = "parallel_insert_delete_test"
        db_obj = infinity_obj.get_database(db_name)
        res = db_obj.drop_table(table_name, Con...
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `get_infinity_connection_pool`

```
class TestInsertDeleteParallel:
    def test_insert_and_delete_parallel(self, get_infinity_connection_pool):
        connection_pool = get_infinity_co...
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `get_table`

```
    db_obj = infinity_obj.get_database(db_name)
    table_obj = db_obj.get_table(table_name)
    while True:
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)


## I

### `Ignore`

```
        db_obj = infinity_obj.get_database(db_name)
        res = db_obj.drop_table(table_name, ConflictType.Ignore)
        assert res.error_code == ...
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `IndexInfo`

```
        table_obj.create_index(
            "text_index", index.IndexInfo("text", index.IndexType.FullText)
        )
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `IndexType`

```
        table_obj.create_index(
            "text_index", index.IndexInfo("text", index.IndexType.FullText)
        )
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `import`

```
import time

```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `index`

```

import infinity.index as index
import pytest
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `infinity`

```

import infinity.index as index
import pytest
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `infinity_obj`

```
        connection_pool = get_infinity_connection_pool
        infinity_obj = connection_pool.get_conn()
        db_name = "default_db"
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `insert`

```
class TestInsertDeleteParallel:
    def test_insert_and_delete_parallel(self, get_infinity_connection_pool):
        connection_pool = get_infinity_co...
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `int64`

```
        table_obj = db_obj.create_table(
            table_name, {"id": {"type": "int64"}, "text": {"type": "varchar"}}, ConflictType.Error
        )
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `into`

```
            except Exception as e:
                print(f"Append into table {table_name} failed. {e}")
            else:
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)


## J

### `join`

```
        for i in range(len(threads)):
            threads[i].join()

```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)


## L

### `Lock`

```
import random
from threading import Thread, Lock
from infinity.common import ConflictType
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `len`

```
            )
        for i in range(len(threads)):
            threads[i].start()
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `lock`

```
max_count = batch_size * 200
lock = Lock()
deleting_list = []
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)


## M

### `max_count`

```
batch_size = 500
max_count = batch_size * 200
lock = Lock()
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)


## P

### `parallel_insert_delete_test`

```
        db_name = "default_db"
        table_name = "parallel_insert_delete_test"
        db_obj = infinity_obj.get_database(db_name)
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `pop`

```
                delete_id = deleting_list[delete_index]
                deleting_list.pop(delete_index)
                lock.release()
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `print`

```
            except Exception as e:
                print(f"Append into table {table_name} failed. {e}")
            else:
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `pytest`

```
import infinity.index as index
import pytest
import random
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)


## R

### `randint`

```
    while True:
        choice = random.randint(0, 1)
        start_i = 0
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `random`

```
import pytest
import random
from threading import Thread, Lock
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `range`

```
        threads = []
        for i in range(kNumThread):
            threads.append(
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `release`

```
        )
        connection_pool.release_conn(infinity_obj)

```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `release_conn`

```
        )
        connection_pool.release_conn(infinity_obj)

```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `res`

```
        db_obj = infinity_obj.get_database(db_name)
        res = db_obj.drop_table(table_name, ConflictType.Ignore)
        assert res.error_code == ...
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)


## S

### `self`

```
class TestInsertDeleteParallel:
    def test_insert_and_delete_parallel(self, get_infinity_connection_pool):
        connection_pool = get_infinity_co...
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `start`

```
        for i in range(len(threads)):
            threads[i].start()
        for i in range(len(threads)):
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `start_i`

```
        choice = random.randint(0, 1)
        start_i = 0
        lock.acquire()
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `str`

```
            for i in range(start_i, start_i + batch_size):
                value.append({"id": i, "text": str(random.uniform(0, 10))})
            try...
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)


## T

### `TestInsertDeleteParallel`

```

class TestInsertDeleteParallel:
    def test_insert_and_delete_parallel(self, get_infinity_connection_pool):
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `Thread`

```
import random
from threading import Thread, Lock
from infinity.common import ConflictType
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `True`

```
    table_obj = db_obj.get_table(table_name)
    while True:
        choice = random.randint(0, 1)
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `table`

```
        db_name = "default_db"
        table_name = "parallel_insert_delete_test"
        db_obj = infinity_obj.get_database(db_name)
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `table_name`

```
        db_name = "default_db"
        table_name = "parallel_insert_delete_test"
        db_obj = infinity_obj.get_database(db_name)
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `table_obj`

```
        assert res.error_code == ErrorCode.OK
        table_obj = db_obj.create_table(
            table_name, {"id": {"type": "int64"}, "text": {"typ...
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `target`

```
            threads.append(
                Thread(target=worker_thread, args=[connection_pool, count_num, i])
            )
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `test_insert_and_delete_parallel`

```
class TestInsertDeleteParallel:
    def test_insert_and_delete_parallel(self, get_infinity_connection_pool):
        connection_pool = get_infinity_co...
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `test_insert_and_delete_with_index_parallel`

```

    def test_insert_and_delete_with_index_parallel(self, get_infinity_connection_pool):
        connection_pool = get_infinity_connection_pool
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `text`

```
        table_obj = db_obj.create_table(
            table_name, {"id": {"type": "int64"}, "text": {"type": "varchar"}}, ConflictType.Error
        )
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `text_index`

```
        table_obj.create_index(
            "text_index", index.IndexInfo("text", index.IndexType.FullText)
        )
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `thread_id`

```

def worker_thread(connection_pool: ConnectionPool, count_num, thread_id):
    infinity_obj = connection_pool.get_conn()
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `threading`

```
import random
from threading import Thread, Lock
from infinity.common import ConflictType
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `threads`

```
        count_num = [0]
        threads = []
        for i in range(kNumThread):
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `time`

```
import time

```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `try`

```
                value.append({"id": i, "text": str(random.uniform(0, 10))})
            try:
                table_obj.insert(value)
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `type`

```
        table_obj = db_obj.create_table(
            table_name, {"id": {"type": "int64"}, "text": {"type": "varchar"}}, ConflictType.Error
        )
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)


## U

### `uniform`

```
            for i in range(start_i, start_i + batch_size):
                value.append({"id": i, "text": str(random.uniform(0, 10))})
            try...
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)


## V

### `value`

```
            lock.release()
            value = []
            for i in range(start_i, start_i + batch_size):
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `varchar`

```
        table_obj = db_obj.create_table(
            table_name, {"id": {"type": "int64"}, "text": {"type": "varchar"}}, ConflictType.Error
        )
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)


## W

### `while`

```
    table_obj = db_obj.get_table(table_name)
    while True:
        choice = random.randint(0, 1)
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)

### `worker_thread`

```
            threads.append(
                Thread(target=worker_thread, args=[connection_pool, count_num, i])
            )
```

[↑ Back to docs](test_insert_delete_parallel_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
