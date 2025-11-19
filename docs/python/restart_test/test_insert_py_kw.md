# Keywords Index: test_insert.py

**Source:** `python/restart_test/test_insert.py`
**Total Keywords:** 156

---


## A

### `and`

```
                    stop_n != 0
                    and cur_insert_n - last_shutdown_insert_n >= insert_n // stop_n
                ):
```

[↑ Back to docs](test_insert_py_docs.md)

### `append`

```
                                data_line[col_name] = col_data
                            insert_data.append(data_line)
                        excep...
```

[↑ Back to docs](test_insert_py_docs.md)

### `args`

```

            t1 = RtnThread(target=insert_func, args=(table_obj,))
            t1.start()
```

[↑ Back to docs](test_insert_py_docs.md)

### `assert`

```
            # insert while shutdown might fail or success
            assert count_star in {cur_insert_n, cur_insert_n + last_insert_n}
            cu...
```

[↑ Back to docs](test_insert_py_docs.md)


## B

### `batch_size`

```
            nonlocal cur_insert_n, last_insert_n, shutdown, error
            batch_size = 10

```

[↑ Back to docs](test_insert_py_docs.md)

### `benchmark`

```
                EnwikiGenerator.columns(),
                EnwikiGenerator.gen_factory("test/data/benchmark/enwiki/enwiki-10w.csv"),
            ),
```

[↑ Back to docs](test_insert_py_docs.md)

### `break`

```
                        except StopIteration:
                            break
                    if len(insert_data) > 0:
```

[↑ Back to docs](test_insert_py_docs.md)


## C

### `ConflictType`

```
from common import common_values
from infinity.common import ConflictType
from infinity_runner import InfinityRunner, infinity_runner_decorator_factor...
```

[↑ Back to docs](test_insert_py_docs.md)

### `checkpoint`

```

    def _test_insert_checkpoint_inner(
        self, infinity_runner: InfinityRunner, test_n: int
```

[↑ Back to docs](test_insert_py_docs.md)

### `checkpoint_func`

```

            def checkpoint_func(infinity_obj):
                nonlocal stop_insert
```

[↑ Back to docs](test_insert_py_docs.md)

### `class`

```

class TestInsert:
    def insert_inner(
```

[↑ Back to docs](test_insert_py_docs.md)

### `clear`

```
        uri = common_values.TEST_LOCAL_HOST
        infinity_runner.clear()

```

[↑ Back to docs](test_insert_py_docs.md)

### `col_data`

```
                            data_line = {}
                            for col_name, col_data in zip(columns.keys(), data):
                          ...
```

[↑ Back to docs](test_insert_py_docs.md)

### `col_name`

```
                            data_line = {}
                            for col_name, col_data in zip(columns.keys(), data):
                          ...
```

[↑ Back to docs](test_insert_py_docs.md)

### `column_name`

```
            for idx in indexes:
                table_obj.create_index(f"idx_{idx.column_name}", idx)
        part1()
```

[↑ Back to docs](test_insert_py_docs.md)

### `columns`

```
        config: str,
        columns: dict,
        data_gen_factory,
```

[↑ Back to docs](test_insert_py_docs.md)

### `common`

```
import pytest
from common import common_values
from infinity.common import ConflictType
```

[↑ Back to docs](test_insert_py_docs.md)

### `common_values`

```
import pytest
from common import common_values
from infinity.common import ConflictType
```

[↑ Back to docs](test_insert_py_docs.md)

### `config`

```
        infinity_runner: InfinityRunner,
        config: str,
        columns: dict,
```

[↑ Back to docs](test_insert_py_docs.md)

### `count`

```

            data_dict, _, _ = table_obj.output(["count(*)"]).to_result()
            count_star = data_dict["count(star)"][0]
```

[↑ Back to docs](test_insert_py_docs.md)

### `count_star`

```
            data_dict, _, _ = table_obj.output(["count(*)"]).to_result()
            count_star = data_dict["count(star)"][0]

```

[↑ Back to docs](test_insert_py_docs.md)

### `create`

```
            db_obj = infinity_obj.get_database("default_db")
            db_obj.create_table("test_insert", columns, ConflictType.Error)
        part1...
```

[↑ Back to docs](test_insert_py_docs.md)

### `create_index`

```
            for idx in indexes:
                table_obj.create_index(f"idx_{idx.column_name}", idx)
        part1()
```

[↑ Back to docs](test_insert_py_docs.md)

### `create_table`

```
            db_obj = infinity_obj.get_database("default_db")
            db_obj.create_table("test_insert", columns, ConflictType.Error)
        part1...
```

[↑ Back to docs](test_insert_py_docs.md)

### `csv`

```
                EnwikiGenerator.columns(),
                EnwikiGenerator.gen_factory("test/data/benchmark/enwiki/enwiki-10w.csv"),
            ),
```

[↑ Back to docs](test_insert_py_docs.md)

### `cur_insert_n`

```

        cur_insert_n = 0
        last_insert_n = 0
```

[↑ Back to docs](test_insert_py_docs.md)


## D

### `data`

```
        columns: dict,
        data_gen_factory,
    ):
```

[↑ Back to docs](test_insert_py_docs.md)

### `data_dict`

```

            data_dict, _, _ = table_obj.output(["count(*)"]).to_result()
            count_star = data_dict["count(star)"][0]
```

[↑ Back to docs](test_insert_py_docs.md)

### `data_gen`

```
        columns: dict,
        data_gen_factory,
    ):
```

[↑ Back to docs](test_insert_py_docs.md)

### `data_gen_factory`

```
        columns: dict,
        data_gen_factory,
    ):
```

[↑ Back to docs](test_insert_py_docs.md)

### `data_line`

```
                            data = next(data_gen)
                            data_line = {}
                            for col_name, col_data in zip...
```

[↑ Back to docs](test_insert_py_docs.md)

### `db_obj`

```
            nonlocal cur_insert_n, last_insert_n
            db_obj = infinity_obj.get_database("default_db")
            table_obj = db_obj.get_table...
```

[↑ Back to docs](test_insert_py_docs.md)

### `decorator`

```
from infinity.common import ConflictType
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory, infinity_runner_decorator_fact...
```

[↑ Back to docs](test_insert_py_docs.md)

### `decorator2`

```
        decorator = infinity_runner_decorator_factory(config, uri, infinity_runner)
        decorator2 = infinity_runner_decorator_factory2(
         ...
```

[↑ Back to docs](test_insert_py_docs.md)

### `def`

```
class TestInsert:
    def insert_inner(
        self,
```

[↑ Back to docs](test_insert_py_docs.md)

### `default_db`

```
            nonlocal cur_insert_n, last_insert_n
            db_obj = infinity_obj.get_database("default_db")
            table_obj = db_obj.get_table...
```

[↑ Back to docs](test_insert_py_docs.md)

### `dict`

```
        config: str,
        columns: dict,
        data_gen_factory,
```

[↑ Back to docs](test_insert_py_docs.md)

### `done`

```
        create_table()
        print("create table done")
        for i in range(test_n):
```

[↑ Back to docs](test_insert_py_docs.md)

### `drop`

```
            db_obj = infinity_obj.get_database("default_db")
            db_obj.drop_table("test_insert", ConflictType.Error)
        part2()
```

[↑ Back to docs](test_insert_py_docs.md)

### `drop_table`

```
            db_obj = infinity_obj.get_database("default_db")
            db_obj.drop_table("test_insert", ConflictType.Error)
        part2()
```

[↑ Back to docs](test_insert_py_docs.md)


## E

### `EnwikiGenerator`

```
            (
                EnwikiGenerator.columns(),
                EnwikiGenerator.gen_factory("test/data/benchmark/enwiki/enwiki-10w.csv"),
```

[↑ Back to docs](test_insert_py_docs.md)

### `Error`

```
            db_obj = infinity_obj.get_database("default_db")
            db_obj.create_table("test_insert", columns, ConflictType.Error)
        part1...
```

[↑ Back to docs](test_insert_py_docs.md)

### `Exception`

```
                        cur_insert_n = insert_n
                except Exception as e:
                    print(f"insert error at {cur_insert_n}")
```

[↑ Back to docs](test_insert_py_docs.md)

### `else`

```
                        table_obj.insert(insert_data)
                    else:
                        cur_insert_n = insert_n
```

[↑ Back to docs](test_insert_py_docs.md)

### `end`

```
                                data_line[col_name] = col_data
                            insert_data.append(data_line)
                        excep...
```

[↑ Back to docs](test_insert_py_docs.md)

### `enwiki`

```
                EnwikiGenerator.columns(),
                EnwikiGenerator.gen_factory("test/data/benchmark/enwiki/enwiki-10w.csv"),
            ),
```

[↑ Back to docs](test_insert_py_docs.md)

### `error`

```
        shutdown = False
        error = False

```

[↑ Back to docs](test_insert_py_docs.md)

### `except`

```
                            insert_data.append(data_line)
                        except StopIteration:
                            break
```

[↑ Back to docs](test_insert_py_docs.md)


## F

### `False`

```
        last_insert_n = 0
        shutdown = False
        error = False
```

[↑ Back to docs](test_insert_py_docs.md)

### `fail`

```

            # insert while shutdown might fail or success
            assert count_star in {cur_insert_n, cur_insert_n + last_insert_n}
```

[↑ Back to docs](test_insert_py_docs.md)

### `flush_data`

```
                    time.sleep(0.2)
                    infinity_obj.flush_data()
                    print("checkpoint")
```

[↑ Back to docs](test_insert_py_docs.md)

### `for`

```
                    # get `batch_size` data in data_gen one time
                    for i in range(batch_size):
                        try:
```

[↑ Back to docs](test_insert_py_docs.md)

### `from`

```
import pytest
from common import common_values
from infinity.common import ConflictType
```

[↑ Back to docs](test_insert_py_docs.md)

### `fvecs`

```
                SiftGenerator.gen_factory(
                    "test/data/benchmark/sift_1m/sift_base.fvecs"
                ),
```

[↑ Back to docs](test_insert_py_docs.md)


## G

### `gen_factory`

```
        columns: dict,
        data_gen_factory,
    ):
```

[↑ Back to docs](test_insert_py_docs.md)

### `get`

```
                try:
                    # get `batch_size` data in data_gen one time
                    for i in range(batch_size):
```

[↑ Back to docs](test_insert_py_docs.md)

### `get_conn`

```
        def part1(infinity_pool, test_i: int):
            infinity_obj = infinity_pool.get_conn()
            db_obj = infinity_obj.get_database("def...
```

[↑ Back to docs](test_insert_py_docs.md)

### `get_database`

```
            nonlocal cur_insert_n, last_insert_n
            db_obj = infinity_obj.get_database("default_db")
            table_obj = db_obj.get_table...
```

[↑ Back to docs](test_insert_py_docs.md)

### `get_table`

```
            db_obj = infinity_obj.get_database("default_db")
            table_obj = db_obj.get_table("test_insert")

```

[↑ Back to docs](test_insert_py_docs.md)


## I

### `IndexInfo`

```
        columns: dict,
        indexes: list[index.IndexInfo],
        data_gen_factory,
```

[↑ Back to docs](test_insert_py_docs.md)

### `InfinityRunner`

```
from infinity.common import ConflictType
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory, infinity_runner_decorator_fact...
```

[↑ Back to docs](test_insert_py_docs.md)

### `idx`

```
            table_obj = db_obj.create_table("test_insert", columns, ConflictType.Error)
            for idx in indexes:
                table_obj.crea...
```

[↑ Back to docs](test_insert_py_docs.md)

### `idx_`

```
            for idx in indexes:
                table_obj.create_index(f"idx_{idx.column_name}", idx)
        part1()
```

[↑ Back to docs](test_insert_py_docs.md)

### `import`

```
import pytest
from common import common_values
```

[↑ Back to docs](test_insert_py_docs.md)

### `index`

```
    @pytest.mark.parametrize(
        "columns, indexes, data_gen_factory",
        [
```

[↑ Back to docs](test_insert_py_docs.md)

### `indexes`

```
    @pytest.mark.parametrize(
        "columns, indexes, data_gen_factory",
        [
```

[↑ Back to docs](test_insert_py_docs.md)

### `infinity`

```
from common import common_values
from infinity.common import ConflictType
from infinity_runner import InfinityRunner, infinity_runner_decorator_factor...
```

[↑ Back to docs](test_insert_py_docs.md)

### `infinity_obj`

```
        @decorator
        def part1(infinity_obj):
            nonlocal cur_insert_n, last_insert_n
```

[↑ Back to docs](test_insert_py_docs.md)

### `infinity_obj2`

```
            table_obj = db_obj.get_table("test_insert_checkpoint")
            infinity_obj2 = infinity_pool.get_conn()

```

[↑ Back to docs](test_insert_py_docs.md)

### `infinity_pool`

```
        @decorator2
        def part1(infinity_pool, test_i: int):
            infinity_obj = infinity_pool.get_conn()
```

[↑ Back to docs](test_insert_py_docs.md)

### `infinity_runner`

```
from infinity.common import ConflictType
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory, infinity_runner_decorator_fact...
```

[↑ Back to docs](test_insert_py_docs.md)

### `infinity_runner_decorator_factory`

```
from infinity.common import ConflictType
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory, infinity_runner_decorator_fact...
```

[↑ Back to docs](test_insert_py_docs.md)

### `infinity_runner_decorator_factory2`

```
from infinity.common import ConflictType
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory, infinity_runner_decorator_fact...
```

[↑ Back to docs](test_insert_py_docs.md)

### `inner`

```
class TestInsert:
    def insert_inner(
        self,
```

[↑ Back to docs](test_insert_py_docs.md)

### `insert`

```
class TestInsert:
    def insert_inner(
        self,
```

[↑ Back to docs](test_insert_py_docs.md)

### `insert_data`

```
            while cur_insert_n < insert_n:
                insert_data = []
                try:
```

[↑ Back to docs](test_insert_py_docs.md)

### `insert_func`

```

        def insert_func(table_obj):
            nonlocal cur_insert_n, last_insert_n, shutdown, error
```

[↑ Back to docs](test_insert_py_docs.md)

### `insert_inner`

```
class TestInsert:
    def insert_inner(
        self,
```

[↑ Back to docs](test_insert_py_docs.md)

### `insert_n`

```
        self,
        insert_n: int,
        infinity_runner: InfinityRunner,
```

[↑ Back to docs](test_insert_py_docs.md)

### `int`

```
        self,
        insert_n: int,
        infinity_runner: InfinityRunner,
```

[↑ Back to docs](test_insert_py_docs.md)


## J

### `join`

```
            insert_func(table_obj)
            t1.join()

```

[↑ Back to docs](test_insert_py_docs.md)

### `jsonl`

```
                LChYDataGenerato.columns(),
                LChYDataGenerato.gen_factory("test/data/jsonl/test_table.jsonl"),
            ),
```

[↑ Back to docs](test_insert_py_docs.md)


## K

### `keys`

```
                            data_line = {}
                            for col_name, col_data in zip(columns.keys(), data):
                          ...
```

[↑ Back to docs](test_insert_py_docs.md)


## L

### `LChYDataGenerato`

```
            (
                LChYDataGenerato.columns(),
                LChYDataGenerato.gen_factory("test/data/jsonl/test_table.jsonl"),
```

[↑ Back to docs](test_insert_py_docs.md)

### `last_insert_n`

```
        cur_insert_n = 0
        last_insert_n = 0
        shutdown = False
```

[↑ Back to docs](test_insert_py_docs.md)

### `last_shutdown_insert_n`

```
            shutdown = False
            last_shutdown_insert_n = cur_insert_n
            while not error:
```

[↑ Back to docs](test_insert_py_docs.md)

### `len`

```
                            break
                    if len(insert_data) > 0:
                        last_insert_n = len(insert_data)
```

[↑ Back to docs](test_insert_py_docs.md)

### `line_num`

```
        )
        line_num = 0

```

[↑ Back to docs](test_insert_py_docs.md)

### `list`

```
        columns: dict,
        indexes: list[index.IndexInfo],
        data_gen_factory,
```

[↑ Back to docs](test_insert_py_docs.md)


## M

### `mark`

```

    @pytest.mark.slow
    @pytest.mark.parametrize(
```

[↑ Back to docs](test_insert_py_docs.md)

### `might`

```

            # insert while shutdown might fail or success
            assert count_star in {cur_insert_n, cur_insert_n + last_insert_n}
```

[↑ Back to docs](test_insert_py_docs.md)


## N

### `next`

```
                        try:
                            data = next(data_gen)
                            data_line = {}
```

[↑ Back to docs](test_insert_py_docs.md)

### `nonlocal`

```
        def insert_func(table_obj):
            nonlocal cur_insert_n, last_insert_n, shutdown, error
            batch_size = 10
```

[↑ Back to docs](test_insert_py_docs.md)

### `not`

```
                    print(f"insert error at {cur_insert_n}")
                    if not shutdown:
                        error = True
```

[↑ Back to docs](test_insert_py_docs.md)


## O

### `one`

```
                try:
                    # get `batch_size` data in data_gen one time
                    for i in range(batch_size):
```

[↑ Back to docs](test_insert_py_docs.md)

### `output`

```

            data_dict, _, _ = table_obj.output(["count(*)"]).to_result()
            count_star = data_dict["count(star)"][0]
```

[↑ Back to docs](test_insert_py_docs.md)


## P

### `parametrize`

```
    @pytest.mark.slow
    @pytest.mark.parametrize(
        "insert_n, config",
```

[↑ Back to docs](test_insert_py_docs.md)

### `part1`

```
        @decorator
        def part1(infinity_obj):
            nonlocal cur_insert_n, last_insert_n
```

[↑ Back to docs](test_insert_py_docs.md)

### `part2`

```
        @decorator
        def part2(infinity_obj):
            db_obj = infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_insert_py_docs.md)

### `pass`

```
if __name__ == "__main__":
    pass

```

[↑ Back to docs](test_insert_py_docs.md)

### `print`

```
                except Exception as e:
                    print(f"insert error at {cur_insert_n}")
                    if not shutdown:
```

[↑ Back to docs](test_insert_py_docs.md)

### `pytest`

```
import pytest
from common import common_values
```

[↑ Back to docs](test_insert_py_docs.md)


## R

### `RtnThread`

```
from restart_util import *
from util import RtnThread

```

[↑ Back to docs](test_insert_py_docs.md)

### `raise`

```
                        error = True
                        raise e
                    break
```

[↑ Back to docs](test_insert_py_docs.md)

### `range`

```
                    # get `batch_size` data in data_gen one time
                    for i in range(batch_size):
                        try:
```

[↑ Back to docs](test_insert_py_docs.md)

### `restart_test`

```
        [
            (100000, "test/data/config/restart_test/test_insert/1.toml"),
            # (1000000, "test/data/config/restart_test/test_insert...
```

[↑ Back to docs](test_insert_py_docs.md)

### `restart_util`

```
import threading
from restart_util import *
from util import RtnThread
```

[↑ Back to docs](test_insert_py_docs.md)

### `return`

```
                    shutdown_time += 1
                    return
                print(f"cur_insert_n inner: {cur_insert_n}")
```

[↑ Back to docs](test_insert_py_docs.md)


## S

### `SiftGenerator`

```
            (
                SiftGenerator.columns(),
                SiftGenerator.gen_factory(
```

[↑ Back to docs](test_insert_py_docs.md)

### `SimpleEmbeddingGenerator`

```
            (
                SimpleEmbeddingGenerator.columns(),
                SimpleEmbeddingGenerator.gen_factory(),
```

[↑ Back to docs](test_insert_py_docs.md)

### `SimpleTensorGenerator`

```
            (
                SimpleTensorGenerator.columns(),
                SimpleTensorGenerator.gen_factory(),
```

[↑ Back to docs](test_insert_py_docs.md)

### `SimpleVarcharGenerator`

```
            (
                SimpleVarcharGenerator.columns(),
                SimpleVarcharGenerator.gen_factory(),
```

[↑ Back to docs](test_insert_py_docs.md)

### `StopIteration`

```
                            insert_data.append(data_line)
                        except StopIteration:
                            break
```

[↑ Back to docs](test_insert_py_docs.md)

### `self`

```
    def insert_inner(
        self,
        insert_n: int,
```

[↑ Back to docs](test_insert_py_docs.md)

### `shutdown`

```
        last_insert_n = 0
        shutdown = False
        error = False
```

[↑ Back to docs](test_insert_py_docs.md)

### `shutdown_func`

```

        def shutdown_func():
            nonlocal cur_insert_n, shutdown_time, shutdown, error
```

[↑ Back to docs](test_insert_py_docs.md)

### `shutdown_out`

```

        decorator = infinity_runner_decorator_factory(config, uri, infinity_runner, shutdown_out=True)

```

[↑ Back to docs](test_insert_py_docs.md)

### `shutdown_time`

```

        shutdown_time = 0

```

[↑ Back to docs](test_insert_py_docs.md)

### `sift_1m`

```
                SiftGenerator.gen_factory(
                    "test/data/benchmark/sift_1m/sift_base.fvecs"
                ),
```

[↑ Back to docs](test_insert_py_docs.md)

### `sift_base`

```
                SiftGenerator.gen_factory(
                    "test/data/benchmark/sift_1m/sift_base.fvecs"
                ),
```

[↑ Back to docs](test_insert_py_docs.md)

### `sleep`

```
                print(f"cur_insert_n inner: {cur_insert_n}")
                time.sleep(0.1)

```

[↑ Back to docs](test_insert_py_docs.md)

### `slow`

```

    @pytest.mark.slow
    @pytest.mark.parametrize(
```

[↑ Back to docs](test_insert_py_docs.md)

### `star`

```
import threading
from restart_util import *
from util import RtnThread
```

[↑ Back to docs](test_insert_py_docs.md)

### `start`

```
import threading
from restart_util import *
from util import RtnThread
```

[↑ Back to docs](test_insert_py_docs.md)

### `stop_insert`

```

            stop_insert = False

```

[↑ Back to docs](test_insert_py_docs.md)

### `stop_n`

```

        stop_n = 10
        uri = common_values.TEST_LOCAL_HOST
```

[↑ Back to docs](test_insert_py_docs.md)

### `str`

```
        infinity_runner: InfinityRunner,
        config: str,
        columns: dict,
```

[↑ Back to docs](test_insert_py_docs.md)

### `success`

```

            # insert while shutdown might fail or success
            assert count_star in {cur_insert_n, cur_insert_n + last_insert_n}
```

[↑ Back to docs](test_insert_py_docs.md)


## T

### `TEST_LOCAL_HOST`

```
    ):
        uri = common_values.TEST_LOCAL_HOST
        data_gen = data_gen_factory(insert_n)
```

[↑ Back to docs](test_insert_py_docs.md)

### `TestInsert`

```

class TestInsert:
    def insert_inner(
```

[↑ Back to docs](test_insert_py_docs.md)

### `Thread`

```
from restart_util import *
from util import RtnThread

```

[↑ Back to docs](test_insert_py_docs.md)

### `True`

```

        decorator = infinity_runner_decorator_factory(config, uri, infinity_runner, shutdown_out=True)

```

[↑ Back to docs](test_insert_py_docs.md)

### `table`

```

        def insert_func(table_obj):
            nonlocal cur_insert_n, last_insert_n, shutdown, error
```

[↑ Back to docs](test_insert_py_docs.md)

### `table_obj`

```

        def insert_func(table_obj):
            nonlocal cur_insert_n, last_insert_n, shutdown, error
```

[↑ Back to docs](test_insert_py_docs.md)

### `target`

```

            t1 = threading.Thread(target=shutdown_func)
            t1.start()
```

[↑ Back to docs](test_insert_py_docs.md)

### `test`

```
import pytest
from common import common_values
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_data`

```
    )
    def test_data(
        self,
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_i`

```
            db_obj = infinity_obj.get_database("default_db")
            table_obj = db_obj.get_table("test_insert")

```

[↑ Back to docs](test_insert_py_docs.md)

### `test_index`

```
    )
    def test_index(
        self,
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_insert`

```
            db_obj = infinity_obj.get_database("default_db")
            table_obj = db_obj.get_table("test_insert")

```

[↑ Back to docs](test_insert_py_docs.md)

### `test_insert_checkpoint`

```

    def _test_insert_checkpoint_inner(
        self, infinity_runner: InfinityRunner, test_n: int
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_insert_checkpoint_slow`

```
    @pytest.mark.slow
    def test_insert_checkpoint_slow(self, infinity_runner: InfinityRunner):
        self._test_insert_checkpoint_inner(infinity_...
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_n`

```
    def _test_insert_checkpoint_inner(
        self, infinity_runner: InfinityRunner, test_n: int
    ):
```

[↑ Back to docs](test_insert_py_docs.md)

### `test_table`

```
                LChYDataGenerato.columns(),
                LChYDataGenerato.gen_factory("test/data/jsonl/test_table.jsonl"),
            ),
```

[↑ Back to docs](test_insert_py_docs.md)

### `threading`

```
import time
import threading
from restart_util import *
```

[↑ Back to docs](test_insert_py_docs.md)

### `time`

```
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory, infinity_runner_decorator_factory2
import time
import threading
```

[↑ Back to docs](test_insert_py_docs.md)

### `to_result`

```

            data_dict, _, _ = table_obj.output(["count(*)"]).to_result()
            count_star = data_dict["count(star)"][0]
```

[↑ Back to docs](test_insert_py_docs.md)

### `toml`

```
        [
            (100000, "test/data/config/restart_test/test_insert/1.toml"),
            # (1000000, "test/data/config/restart_test/test_insert...
```

[↑ Back to docs](test_insert_py_docs.md)

### `try`

```
                insert_data = []
                try:
                    # get `batch_size` data in data_gen one time
```

[↑ Back to docs](test_insert_py_docs.md)

### `type`

```
            db_obj = infinity_obj.get_database("default_db")
            db_obj.create_table("test_insert_checkpoint", {"c1": {"type": "int"}})

```

[↑ Back to docs](test_insert_py_docs.md)


## U

### `uninit`

```
                    shutdown = True
                    infinity_runner.uninit()
                    print("shutdown infinity")
```

[↑ Back to docs](test_insert_py_docs.md)

### `uri`

```
    ):
        uri = common_values.TEST_LOCAL_HOST
        data_gen = data_gen_factory(insert_n)
```

[↑ Back to docs](test_insert_py_docs.md)

### `util`

```
import threading
from restart_util import *
from util import RtnThread
```

[↑ Back to docs](test_insert_py_docs.md)


## W

### `while`

```

            while cur_insert_n < insert_n:
                insert_data = []
```

[↑ Back to docs](test_insert_py_docs.md)


## Z

### `zip`

```
                            data_line = {}
                            for col_name, col_data in zip(columns.keys(), data):
                          ...
```

[↑ Back to docs](test_insert_py_docs.md)


## _

### `_test_insert_checkpoint_inner`

```

    def _test_insert_checkpoint_inner(
        self, infinity_runner: InfinityRunner, test_n: int
```

[↑ Back to docs](test_insert_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
