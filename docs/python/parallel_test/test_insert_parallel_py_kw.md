# Keywords Index: test_insert_parallel.py

**Source:** `python/parallel_test/test_insert_parallel.py`
**Total Keywords:** 93

---


## A

### `append`

```
        for i in range(insert_thread_count):
            threads.append(
                Thread(target=insert_thread, args=[connection_pool, total_row...
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `args`

```
            threads.append(
                Thread(target=insert_thread, args=[connection_pool, total_row_count // insert_thread_count, i]))

```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `assert`

```
        res = db_obj.drop_table("parallel_insert_test", ConflictType.Ignore)
        assert res.error_code == ErrorCode.OK
        table_obj = db_obj....
```

[↑ Back to docs](test_insert_parallel_py_docs.md)


## C

### `ConflictType`

```
from threading import Thread, Lock
from infinity.common import ConflictType
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `ConnectionPool`

```
from infinity.errors import ErrorCode
from infinity.connection_pool import ConnectionPool

```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `c_double`

```
            "c_float": {"type": "float32"},
            "c_double": {"type": "float64"},
            "c_vector": {"type": "vector, 4, float"}
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `c_float`

```
            "c_int": {"type": "int32"},
            "c_float": {"type": "float32"},
            "c_double": {"type": "float64"},
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `c_int`

```
            "c_small_int": {"type": "int16"},
            "c_int": {"type": "int32"},
            "c_float": {"type": "float32"},
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `c_small_int`

```
            "c_tiny_int": {"type": "int8"},
            "c_small_int": {"type": "int16"},
            "c_int": {"type": "int32"},
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `c_tiny_int`

```
            "text": {"type": "varchar"},
            "c_tiny_int": {"type": "int8"},
            "c_small_int": {"type": "int16"},
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `c_vector`

```
            "c_double": {"type": "float64"},
            "c_vector": {"type": "vector, 4, float"}
        }, ConflictType.Error)
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `class`

```

class TestInsertParallel:
    def test_insert_parallel(self, get_infinity_connection_pool):
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `clear`

```
            table_obj.insert(value)
            value.clear()
        print(f"test_insert_one_thread: cost {time.time() - start_ts} s")
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `common`

```
from threading import Thread, Lock
from infinity.common import ConflictType
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `connection_pool`

```
from infinity.errors import ErrorCode
from infinity.connection_pool import ConnectionPool

```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `cost`

```
            threads[i].join()
        print(f"test_insert_parallel: cost {time.time() - start_ts} s")

```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `count`

```
    def test_insert_parallel(self, get_infinity_connection_pool):
        total_row_count = 500 * 40
        insert_thread_count = 8
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `count_num`

```

def insert_thread(connection_pool: ConnectionPool, count_num, thread_id):
    infinity_obj = connection_pool.get_conn()
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `count_star_count`

```
        total_row_count = 500 * 40
        count_star_count = 100
        insert_thread_count = 8
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `count_star_thread`

```
        insert_thread_count = 8
        count_star_thread_count = 4
        connection_pool = get_infinity_connection_pool
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `count_star_thread_count`

```
        insert_thread_count = 8
        count_star_thread_count = 4
        connection_pool = get_infinity_connection_pool
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `create_index`

```
        }, ConflictType.Error)
        table_obj.create_index("text_index", index.IndexInfo("text", index.IndexType.FullText))
        connection_pool...
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `create_table`

```
        assert res.error_code == ErrorCode.OK
        table_obj = db_obj.create_table("parallel_insert_test", {
            "id": {"type": "int64"},
```

[↑ Back to docs](test_insert_parallel_py_docs.md)


## D

### `db_obj`

```
        infinity_obj = connection_pool.get_conn()
        db_obj = infinity_obj.get_database("default_db")
        res = db_obj.drop_table("parallel_i...
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `def`

```
class TestInsertParallel:
    def test_insert_parallel(self, get_infinity_connection_pool):
        total_row_count = 500 * 40
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `default_db`

```
        infinity_obj = connection_pool.get_conn()
        db_obj = infinity_obj.get_database("default_db")
        res = db_obj.drop_table("parallel_i...
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `drop_table`

```
        db_obj = infinity_obj.get_database("default_db")
        res = db_obj.drop_table("parallel_insert_test", ConflictType.Ignore)
        assert r...
```

[↑ Back to docs](test_insert_parallel_py_docs.md)


## E

### `Error`

```
from infinity.common import ConflictType
from infinity.errors import ErrorCode
from infinity.connection_pool import ConnectionPool
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `ErrorCode`

```
from infinity.common import ConflictType
from infinity.errors import ErrorCode
from infinity.connection_pool import ConnectionPool
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `error_code`

```
        res = db_obj.drop_table("parallel_insert_test", ConflictType.Ignore)
        assert res.error_code == ErrorCode.OK
        table_obj = db_obj....
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `errors`

```
from infinity.common import ConflictType
from infinity.errors import ErrorCode
from infinity.connection_pool import ConnectionPool
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `extra_result`

```

        res, extra_result = table_obj.output(['*']).to_df()
        print(res)
```

[↑ Back to docs](test_insert_parallel_py_docs.md)


## F

### `FullText`

```
        }, ConflictType.Error)
        table_obj.create_index("text_index", index.IndexInfo("text", index.IndexType.FullText))
        connection_pool...
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `float`

```
            "c_int": {"type": "int32"},
            "c_float": {"type": "float32"},
            "c_double": {"type": "float64"},
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `float32`

```
            "c_int": {"type": "int32"},
            "c_float": {"type": "float32"},
            "c_double": {"type": "float64"},
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `float64`

```
            "c_float": {"type": "float32"},
            "c_double": {"type": "float64"},
            "c_vector": {"type": "vector, 4, float"}
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `for`

```
        threads = []
        for i in range(insert_thread_count):
            threads.append(
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `from`

```
import random
from threading import Thread, Lock
from infinity.common import ConflictType
```

[↑ Back to docs](test_insert_parallel_py_docs.md)


## G

### `get_conn`

```
        connection_pool = get_infinity_connection_pool
        infinity_obj = connection_pool.get_conn()
        db_obj = infinity_obj.get_database("d...
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `get_database`

```
        infinity_obj = connection_pool.get_conn()
        db_obj = infinity_obj.get_database("default_db")
        res = db_obj.drop_table("parallel_i...
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `get_infinity_connection_pool`

```
class TestInsertParallel:
    def test_insert_parallel(self, get_infinity_connection_pool):
        total_row_count = 500 * 40
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `get_table`

```
        db_obj = infinity_obj.get_database("default_db")
        table_obj = db_obj.get_table("parallel_insert_test")

```

[↑ Back to docs](test_insert_parallel_py_docs.md)


## I

### `Ignore`

```
        db_obj = infinity_obj.get_database("default_db")
        res = db_obj.drop_table("parallel_insert_test", ConflictType.Ignore)
        assert r...
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `IndexInfo`

```
        }, ConflictType.Error)
        table_obj.create_index("text_index", index.IndexInfo("text", index.IndexType.FullText))
        connection_pool...
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `IndexType`

```
        }, ConflictType.Error)
        table_obj.create_index("text_index", index.IndexInfo("text", index.IndexType.FullText))
        connection_pool...
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `import`

```
import time

```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `index`

```

import infinity.index as index
import pytest
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `infinity`

```

import infinity.index as index
import pytest
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `infinity_obj`

```
        connection_pool = get_infinity_connection_pool
        infinity_obj = connection_pool.get_conn()
        db_obj = infinity_obj.get_database("d...
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `insert`

```
class TestInsertParallel:
    def test_insert_parallel(self, get_infinity_connection_pool):
        total_row_count = 500 * 40
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `insert_thread`

```
        total_row_count = 500 * 40
        insert_thread_count = 8
        connection_pool = get_infinity_connection_pool
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `insert_thread_count`

```
        total_row_count = 500 * 40
        insert_thread_count = 8
        connection_pool = get_infinity_connection_pool
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `int16`

```
            "c_tiny_int": {"type": "int8"},
            "c_small_int": {"type": "int16"},
            "c_int": {"type": "int32"},
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `int32`

```
            "c_small_int": {"type": "int16"},
            "c_int": {"type": "int32"},
            "c_float": {"type": "float32"},
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `int64`

```
        table_obj = db_obj.create_table("parallel_insert_test", {
            "id": {"type": "int64"},
            "text": {"type": "varchar"},
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `int8`

```
            "text": {"type": "varchar"},
            "c_tiny_int": {"type": "int8"},
            "c_small_int": {"type": "int16"},
```

[↑ Back to docs](test_insert_parallel_py_docs.md)


## J

### `join`

```
        for i in range(len(threads)):
            threads[i].join()
        print(f"test_insert_parallel: cost {time.time() - start_ts} s")
```

[↑ Back to docs](test_insert_parallel_py_docs.md)


## L

### `Lock`

```
import random
from threading import Thread, Lock
from infinity.common import ConflictType
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `len`

```
        start_ts = time.time()
        for i in range(len(threads)):
            threads[i].start()
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `loop_count`

```

def count_star_thread(connection_pool: ConnectionPool, loop_count, thread_id):
    infinity_obj = connection_pool.get_conn()
```

[↑ Back to docs](test_insert_parallel_py_docs.md)


## O

### `output`

```

        res, extra_result = table_obj.output(['*']).to_df()
        print(res)
```

[↑ Back to docs](test_insert_parallel_py_docs.md)


## P

### `parallel_insert_test`

```
        db_obj = infinity_obj.get_database("default_db")
        res = db_obj.drop_table("parallel_insert_test", ConflictType.Ignore)
        assert r...
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `print`

```
            threads[i].join()
        print(f"test_insert_parallel: cost {time.time() - start_ts} s")

```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `pytest`

```
import infinity.index as index
import pytest
import random
```

[↑ Back to docs](test_insert_parallel_py_docs.md)


## R

### `random`

```
import pytest
import random
from threading import Thread, Lock
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `range`

```
        threads = []
        for i in range(insert_thread_count):
            threads.append(
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `release_conn`

```
        table_obj.create_index("text_index", index.IndexInfo("text", index.IndexType.FullText))
        connection_pool.release_conn(infinity_obj)

```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `res`

```
        db_obj = infinity_obj.get_database("default_db")
        res = db_obj.drop_table("parallel_insert_test", ConflictType.Ignore)
        assert r...
```

[↑ Back to docs](test_insert_parallel_py_docs.md)


## S

### `self`

```
class TestInsertParallel:
    def test_insert_parallel(self, get_infinity_connection_pool):
        total_row_count = 500 * 40
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `start`

```

        start_ts = time.time()
        for i in range(len(threads)):
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `start_ts`

```

        start_ts = time.time()
        for i in range(len(threads)):
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `str`

```
            value.append({"id": i,
                          "text": str(random.uniform(0, 10)),
                          "c_tiny_int": i,
```

[↑ Back to docs](test_insert_parallel_py_docs.md)


## T

### `TestInsertParallel`

```

class TestInsertParallel:
    def test_insert_parallel(self, get_infinity_connection_pool):
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `Thread`

```
import random
from threading import Thread, Lock
from infinity.common import ConflictType
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `table_obj`

```
        assert res.error_code == ErrorCode.OK
        table_obj = db_obj.create_table("parallel_insert_test", {
            "id": {"type": "int64"},
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `target`

```
            threads.append(
                Thread(target=insert_thread, args=[connection_pool, total_row_count // insert_thread_count, i]))

```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `test_insert_and_count_star_parallel`

```

    def test_insert_and_count_star_parallel(self, get_infinity_connection_pool):
        total_row_count = 500 * 40
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `test_insert_one_thread`

```

    def test_insert_one_thread(self, get_infinity_connection_pool):

```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `test_insert_parallel`

```
class TestInsertParallel:
    def test_insert_parallel(self, get_infinity_connection_pool):
        total_row_count = 500 * 40
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `text`

```
            "id": {"type": "int64"},
            "text": {"type": "varchar"},
            "c_tiny_int": {"type": "int8"},
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `text_index`

```
        }, ConflictType.Error)
        table_obj.create_index("text_index", index.IndexInfo("text", index.IndexType.FullText))
        connection_pool...
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `thread_id`

```

def insert_thread(connection_pool: ConnectionPool, count_num, thread_id):
    infinity_obj = connection_pool.get_conn()
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `threading`

```
import random
from threading import Thread, Lock
from infinity.common import ConflictType
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `threads`

```

        threads = []
        for i in range(insert_thread_count):
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `time`

```
import time

```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `to_df`

```

        res, extra_result = table_obj.output(['*']).to_df()
        print(res)
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `to_pl`

```
    for i in range(loop_count):
        table_obj.output(["count(*)"]).to_pl()

```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `total_row_count`

```
    def test_insert_parallel(self, get_infinity_connection_pool):
        total_row_count = 500 * 40
        insert_thread_count = 8
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `type`

```
        table_obj = db_obj.create_table("parallel_insert_test", {
            "id": {"type": "int64"},
            "text": {"type": "varchar"},
```

[↑ Back to docs](test_insert_parallel_py_docs.md)


## U

### `uniform`

```
            value.append({"id": i,
                          "text": str(random.uniform(0, 10)),
                          "c_tiny_int": i,
```

[↑ Back to docs](test_insert_parallel_py_docs.md)


## V

### `value`

```
        start_ts = time.time()
        value = []
        for i in range(total_row_count):
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `varchar`

```
            "id": {"type": "int64"},
            "text": {"type": "varchar"},
            "c_tiny_int": {"type": "int8"},
```

[↑ Back to docs](test_insert_parallel_py_docs.md)

### `vector`

```
            "c_double": {"type": "float64"},
            "c_vector": {"type": "vector, 4, float"}
        }, ConflictType.Error)
```

[↑ Back to docs](test_insert_parallel_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
