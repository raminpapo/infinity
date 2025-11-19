# Keywords Index: test_ddl_and_insert_delete.py

**Source:** `python/parallel_test/test_ddl_and_insert_delete.py`
**Total Keywords:** 81

---


## A

### `append`

```
        for i in range(kNumThread):
            threads.append(Thread(target=random_exec, args=[connection_pool, end_time, i]))
        for i in range...
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `args`

```
        for i in range(kNumThread):
            threads.append(Thread(target=random_exec, args=[connection_pool, end_time, i]))
        for i in range...
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `assert`

```
        res = db_obj.drop_table(table_name, ConflictType.Ignore)
        assert res.error_code == ErrorCode.OK

```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)


## C

### `ConflictType`

```
from threading import Thread
from infinity.common import ConflictType
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `ConnectionPool`

```
from infinity.errors import ErrorCode
from infinity.connection_pool import ConnectionPool
from infinity.db import Database
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `class`

```

class TestInsertDeleteUpdate:
    def test_insert_delete_ddl_parallel(self, get_infinity_connection_pool):
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `common`

```
from threading import Thread
from infinity.common import ConflictType
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `connection_pool`

```
from infinity.errors import ErrorCode
from infinity.connection_pool import ConnectionPool
from infinity.db import Database
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `create_index`

```

def create_index(db_obj: Database):
    try:
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `create_table`

```

def create_table(db_obj: Database):
    try:
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)


## D

### `Database`

```
from infinity.connection_pool import ConnectionPool
from infinity.db import Database

```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `db_obj`

```
        infinity_obj = connection_pool.get_conn()
        db_obj = infinity_obj.get_database("default_db")
        res = db_obj.drop_table(table_name,...
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `def`

```
class TestInsertDeleteUpdate:
    def test_insert_delete_ddl_parallel(self, get_infinity_connection_pool):
        connection_pool = get_infinity_conn...
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `default_db`

```
        infinity_obj = connection_pool.get_conn()
        db_obj = infinity_obj.get_database("default_db")
        res = db_obj.drop_table(table_name,...
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `delete`

```

table_name = "parallel_insert_delete_ddl_test"
index_name = "c1 verctor index"
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `drop_index`

```

def drop_index(db_obj: Database):
    try:
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `drop_table`

```
        db_obj = infinity_obj.get_database("default_db")
        res = db_obj.drop_table(table_name, ConflictType.Ignore)
        assert res.error_cod...
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)


## E

### `Error`

```
from infinity.common import ConflictType
from infinity.errors import ErrorCode
from infinity.connection_pool import ConnectionPool
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `ErrorCode`

```
from infinity.common import ConflictType
from infinity.errors import ErrorCode
from infinity.connection_pool import ConnectionPool
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `Exception`

```
        db_obj.create_table(table_name, {"tag": {"type": "int"}, "c1": {"type": "vector,4,float"}}, ConflictType.Error)
    except Exception:
        ...
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `ef_construction`

```
                                   "M": "16",
                                   "ef_construction": "50",
                                   "metric":...
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `elif`

```
            create_table(db_obj)
        elif rand_v == 1:
            drop_table(db_obj)
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `else`

```
            delete(db_obj)
        else:
            update(db_obj)
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `end_time`

```
        threads = []
        end_time = time.time() + kRunningTime
        for i in range(kNumThread):
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `error_code`

```
        res = db_obj.drop_table(table_name, ConflictType.Ignore)
        assert res.error_code == ErrorCode.OK

```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `errors`

```
from infinity.common import ConflictType
from infinity.errors import ErrorCode
from infinity.connection_pool import ConnectionPool
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `except`

```
        db_obj.create_table(table_name, {"tag": {"type": "int"}, "c1": {"type": "vector,4,float"}}, ConflictType.Error)
    except Exception:
        ...
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `extra_result`

```
        table_obj.insert(value)
        res, extra_result = table_obj.output(['*']).to_df()
        print(res)
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)


## F

### `float`

```
    try:
        db_obj.create_table(table_name, {"tag": {"type": "int"}, "c1": {"type": "vector,4,float"}}, ConflictType.Error)
    except Exception:
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `for`

```
        end_time = time.time() + kRunningTime
        for i in range(kNumThread):
            threads.append(Thread(target=random_exec, args=[connecti...
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `from`

```
import random
from threading import Thread
from infinity.common import ConflictType
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)


## G

### `get_conn`

```

        infinity_obj = connection_pool.get_conn()
        db_obj = infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `get_database`

```
        infinity_obj = connection_pool.get_conn()
        db_obj = infinity_obj.get_database("default_db")
        res = db_obj.drop_table(table_name,...
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `get_infinity_connection_pool`

```
class TestInsertDeleteUpdate:
    def test_insert_delete_ddl_parallel(self, get_infinity_connection_pool):
        connection_pool = get_infinity_conn...
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `get_table`

```
    try:
        table_obj = db_obj.get_table(table_name)
        table_obj.create_index(index_name,
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)


## H

### `Hnsw`

```
        table_obj.create_index(index_name,
                               index.IndexInfo("c1", index.IndexType.Hnsw,{
                               ...
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)


## I

### `Ignore`

```
        db_obj = infinity_obj.get_database("default_db")
        res = db_obj.drop_table(table_name, ConflictType.Ignore)
        assert res.error_cod...
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `IndexInfo`

```
        table_obj.create_index(index_name,
                               index.IndexInfo("c1", index.IndexType.Hnsw,{
                               ...
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `IndexType`

```
        table_obj.create_index(index_name,
                               index.IndexInfo("c1", index.IndexType.Hnsw,{
                               ...
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `import`

```
import time
import infinity.index as index
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `index`

```
import time
import infinity.index as index
import random
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `index_name`

```
table_name = "parallel_insert_delete_ddl_test"
index_name = "c1 verctor index"

```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `infinity`

```
import time
import infinity.index as index
import random
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `infinity_obj`

```

        infinity_obj = connection_pool.get_conn()
        db_obj = infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `insert`

```

table_name = "parallel_insert_delete_ddl_test"
index_name = "c1 verctor index"
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `int`

```
    try:
        db_obj.create_table(table_name, {"tag": {"type": "int"}, "c1": {"type": "vector,4,float"}}, ConflictType.Error)
    except Exception:
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)


## J

### `join`

```
        for i in range(len(threads)):
            threads[i].join()

```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)


## L

### `len`

```
            threads.append(Thread(target=random_exec, args=[connection_pool, end_time, i]))
        for i in range(len(threads)):
            threads[...
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)


## M

### `metric`

```
                                   "ef_construction": "50",
                                   "metric": "l2"
                               }), Confl...
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)


## O

### `output`

```
        table_obj.insert(value)
        res, extra_result = table_obj.output(['*']).to_df()
        print(res)
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)


## P

### `parallel_insert_delete_ddl_test`

```

table_name = "parallel_insert_delete_ddl_test"
index_name = "c1 verctor index"
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `print`

```
        res, extra_result = table_obj.output(['*']).to_df()
        print(res)
    except Exception:
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)


## R

### `rand_v`

```
    while time.time() < end_time:
        rand_v = random.randint(0, 99)
        if rand_v == 0:
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `randint`

```
        for i in range(100):
            value.append({"tag": random.randint(0, 9),
                          "c1": [random.random(), random.random(),...
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `random`

```
import infinity.index as index
import random
from threading import Thread
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `random_exec`

```
        for i in range(kNumThread):
            threads.append(Thread(target=random_exec, args=[connection_pool, end_time, i]))
        for i in range...
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `range`

```
        end_time = time.time() + kRunningTime
        for i in range(kNumThread):
            threads.append(Thread(target=random_exec, args=[connecti...
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `release_conn`

```
            update(db_obj)
    connection_pool.release_conn(infinity_obj)

```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `res`

```
        db_obj = infinity_obj.get_database("default_db")
        res = db_obj.drop_table(table_name, ConflictType.Ignore)
        assert res.error_cod...
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `return`

```
    except Exception:
        return

```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)


## S

### `self`

```
class TestInsertDeleteUpdate:
    def test_insert_delete_ddl_parallel(self, get_infinity_connection_pool):
        connection_pool = get_infinity_conn...
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `start`

```
        for i in range(len(threads)):
            threads[i].start()
        for i in range(len(threads)):
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)


## T

### `TestInsertDeleteUpdate`

```

class TestInsertDeleteUpdate:
    def test_insert_delete_ddl_parallel(self, get_infinity_connection_pool):
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `Thread`

```
import random
from threading import Thread
from infinity.common import ConflictType
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `table_name`

```

table_name = "parallel_insert_delete_ddl_test"
index_name = "c1 verctor index"
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `table_obj`

```
    try:
        table_obj = db_obj.get_table(table_name)
        table_obj.create_index(index_name,
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `tag`

```
    try:
        db_obj.create_table(table_name, {"tag": {"type": "int"}, "c1": {"type": "vector,4,float"}}, ConflictType.Error)
    except Exception:
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `target`

```
        for i in range(kNumThread):
            threads.append(Thread(target=random_exec, args=[connection_pool, end_time, i]))
        for i in range...
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `test_insert_delete_ddl_parallel`

```
class TestInsertDeleteUpdate:
    def test_insert_delete_ddl_parallel(self, get_infinity_connection_pool):
        connection_pool = get_infinity_conn...
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `thread_id`

```

def random_exec(connection_pool: ConnectionPool, end_time, thread_id):
    infinity_obj = connection_pool.get_conn()
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `threading`

```
import random
from threading import Thread
from infinity.common import ConflictType
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `threads`

```

        threads = []
        end_time = time.time() + kRunningTime
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `time`

```
import time
import infinity.index as index
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `to_df`

```
        table_obj.insert(value)
        res, extra_result = table_obj.output(['*']).to_df()
        print(res)
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `try`

```
def create_table(db_obj: Database):
    try:
        db_obj.create_table(table_name, {"tag": {"type": "int"}, "c1": {"type": "vector,4,float"}}, Confl...
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `type`

```
    try:
        db_obj.create_table(table_name, {"tag": {"type": "int"}, "c1": {"type": "vector,4,float"}}, ConflictType.Error)
    except Exception:
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)


## U

### `update`

```

def update(db_obj: Database):
    try:
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)


## V

### `value`

```
        table_obj = db_obj.get_table(table_name)
        value = []
        for i in range(100):
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `vector`

```
    try:
        db_obj.create_table(table_name, {"tag": {"type": "int"}, "c1": {"type": "vector,4,float"}}, ConflictType.Error)
    except Exception:
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)

### `verctor`

```
table_name = "parallel_insert_delete_ddl_test"
index_name = "c1 verctor index"

```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)


## W

### `while`

```
    db_obj = infinity_obj.get_database("default_db")
    while time.time() < end_time:
        rand_v = random.randint(0, 99)
```

[↑ Back to docs](test_ddl_and_insert_delete_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
