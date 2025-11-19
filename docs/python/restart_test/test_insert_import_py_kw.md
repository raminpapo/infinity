# Keywords Index: test_insert_import.py

**Source:** `python/restart_test/test_insert_import.py`
**Total Keywords:** 163

---


## A

### `abs_import_file`

```
                    else:
                        abs_import_file = os.path.abspath(import_file)
                        last_n = import_size
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `abspath`

```
                    else:
                        abs_import_file = os.path.abspath(import_file)
                        last_n = import_size
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `and`

```
from infinity.common import ConflictType
import random
from util import RtnThread
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `append`

```
                                    data_line[col_name] = col_data
                                insert_data.append(data_line)
                     ...
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `assert`

```
            # insert and import while shutdown might fail or success
            assert count_star in {cur_n, cur_n + last_n}
            cur_n = coun...
```

[↑ Back to docs](test_insert_import_py_docs.md)


## B

### `batch_size`

```

        insert_batch_size = 10
        import_rate = insert_batch_size / (import_size + insert_batch_size)
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `benchmark`

```
                EnwikiGenerator.index(),
                EnwikiGenerator.gen_factory("test/data/benchmark/enwiki/enwiki-10w.csv"),
                "te...
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `break`

```
                                insert_finish = True
                                break
                        if len(insert_data) > 0:
```

[↑ Back to docs](test_insert_import_py_docs.md)


## C

### `ConflictType`

```
from common import common_values
from infinity.common import ConflictType
import random
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `class`

```

class TestInsertImport:
    def insert_import_inner(
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `clear`

```
        uri = common_values.TEST_LOCAL_HOST
        infinity_runner.clear()

```

[↑ Back to docs](test_insert_import_py_docs.md)

### `col_data`

```
                                data_line = {}
                                for col_name, col_data in zip(columns.keys(), data):
                  ...
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `col_name`

```
                                data_line = {}
                                for col_name, col_data in zip(columns.keys(), data):
                  ...
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `column_name`

```
            for idx in indexes:
                table_obj.create_index(f"idx_{idx.column_name}", idx)

```

[↑ Back to docs](test_insert_import_py_docs.md)

### `columns`

```
        config: str,
        columns: dict,
        data_gen_factory,
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `common`

```
from restart_util import *
from common import common_values
from infinity.common import ConflictType
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `common_values`

```
from restart_util import *
from common import common_values
from infinity.common import ConflictType
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `config`

```
        total_n: int,
        config: str,
        columns: dict,
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `count`

```

            data_dict, _, _ = table_obj.output(["count(*)"]).to_result()
            count_star = data_dict["count(star)"][0]
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `count_star`

```
            data_dict, _, _ = table_obj.output(["count(*)"]).to_result()
            count_star = data_dict["count(star)"][0]
            # insert and...
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `create`

```
            db_obj = infinity_obj.get_database("default_db")
            db_obj.create_table("test_insert", columns, ConflictType.Error)

```

[↑ Back to docs](test_insert_import_py_docs.md)

### `create_index`

```
            for idx in indexes:
                table_obj.create_index(f"idx_{idx.column_name}", idx)

```

[↑ Back to docs](test_insert_import_py_docs.md)

### `create_table`

```
            db_obj = infinity_obj.get_database("default_db")
            db_obj.create_table("test_insert", columns, ConflictType.Error)

```

[↑ Back to docs](test_insert_import_py_docs.md)

### `csv`

```
                SimpleEmbeddingGenerator.gen_factory(),
                "test/data/csv/embedding_float_dim4.csv",
                4,
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `cur_n`

```

        cur_n = 0
        last_n = 0
```

[↑ Back to docs](test_insert_import_py_docs.md)


## D

### `data`

```
        columns: dict,
        data_gen_factory,
        import_file: str,
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `data_dict`

```

            data_dict, _, _ = table_obj.output(["count(*)"]).to_result()
            count_star = data_dict["count(star)"][0]
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `data_gen`

```
        columns: dict,
        data_gen_factory,
        import_file: str,
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `data_gen_factory`

```
        columns: dict,
        data_gen_factory,
        import_file: str,
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `data_line`

```
                                data = next(data_gen)
                                data_line = {}
                                for col_name, col...
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `db_obj`

```
            nonlocal cur_n, last_n
            db_obj = infinity_obj.get_database("default_db")
            table_obj = db_obj.get_table("test_insert"...
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `debug`

```
                if insert_finish:
                    logger.debug("insert finished")
                try:
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `decorator`

```
import pytest
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from restart_util import *
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `def`

```
class TestInsertImport:
    def insert_import_inner(
        self,
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `default_db`

```
            nonlocal cur_n, last_n
            db_obj = infinity_obj.get_database("default_db")
            table_obj = db_obj.get_table("test_insert"...
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `delimiter`

```
                99,
                {"file_type": "csv", "delimiter": "\t"},
            ),
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `dict`

```
        config: str,
        columns: dict,
        data_gen_factory,
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `drop`

```
            db_obj = infinity_obj.get_database("default_db")
            db_obj.drop_table("test_insert", ConflictType.Error)

```

[↑ Back to docs](test_insert_import_py_docs.md)

### `drop_table`

```
            db_obj = infinity_obj.get_database("default_db")
            db_obj.drop_table("test_insert", ConflictType.Error)

```

[↑ Back to docs](test_insert_import_py_docs.md)


## E

### `EnwikiGenerator`

```
            (
                EnwikiGenerator.columns(),
                EnwikiGenerator.index(),
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `Error`

```
            db_obj = infinity_obj.get_database("default_db")
            db_obj.create_table("test_insert", columns, ConflictType.Error)

```

[↑ Back to docs](test_insert_import_py_docs.md)

### `Exception`

```
                    write_i += 1
                except Exception as e:
                    logger.debug(f"insert/import {if_import} error at {cur_n}"...
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `else`

```
                            table_obj.insert(insert_data)
                        else:
                            cur_n = total_n
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `embedding_float_dim4`

```
                SimpleEmbeddingGenerator.gen_factory(),
                "test/data/csv/embedding_float_dim4.csv",
                4,
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `enwiki`

```
                EnwikiGenerator.index(),
                EnwikiGenerator.gen_factory("test/data/benchmark/enwiki/enwiki-10w.csv"),
                "te...
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `enwiki_99`

```
                EnwikiGenerator.gen_factory("test/data/benchmark/enwiki/enwiki-10w.csv"),
                "test/data/csv/enwiki_99.csv",
             ...
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `error`

```
        shutdown = False
        error = False

```

[↑ Back to docs](test_insert_import_py_docs.md)

### `except`

```
                                insert_data.append(data_line)
                            except StopIteration:
                                insert...
```

[↑ Back to docs](test_insert_import_py_docs.md)


## F

### `False`

```
        last_n = 0
        insert_finish = False
        shutdown = False
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `Finish`

```

        infinity_runner.logger.debug("Finish create table and index")

```

[↑ Back to docs](test_insert_import_py_docs.md)

### `fail`

```
            count_star = data_dict["count(star)"][0]
            # insert and import while shutdown might fail or success
            assert count_sta...
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `file_type`

```
                4,
                {"file_type": "csv"},
            ),
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `finished`

```
                if insert_finish:
                    logger.debug("insert finished")
                try:
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `for`

```
                        # get `batch_size` data in data_gen one time
                        for i in range(insert_batch_size):
                      ...
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `from`

```
import pytest
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from restart_util import *
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `fvecs`

```
                SiftGenerator.gen_factory(
                    "test/data/benchmark/sift_1m/sift_base.fvecs"
                ),
```

[↑ Back to docs](test_insert_import_py_docs.md)


## G

### `gen_factory`

```
        columns: dict,
        data_gen_factory,
        import_file: str,
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `get`

```
                        insert_data = []
                        # get `batch_size` data in data_gen one time
                        for i in range(i...
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `get_database`

```
            nonlocal cur_n, last_n
            db_obj = infinity_obj.get_database("default_db")
            table_obj = db_obj.get_table("test_insert"...
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `get_table`

```
            db_obj = infinity_obj.get_database("default_db")
            table_obj = db_obj.get_table("test_insert")

```

[↑ Back to docs](test_insert_import_py_docs.md)


## I

### `IndexInfo`

```
        columns: dict,
        indexes: list[index.IndexInfo],
        data_gen_factory,
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `InfinityRunner`

```
import pytest
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from restart_util import *
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `idx`

```
            table_obj = db_obj.create_table("test_insert", columns, ConflictType.Error)
            for idx in indexes:
                table_obj.crea...
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `idx_`

```
            for idx in indexes:
                table_obj.create_index(f"idx_{idx.column_name}", idx)

```

[↑ Back to docs](test_insert_import_py_docs.md)

### `if_import`

```
                r = random.randint(0, 100)
                if_import = r < import_rate * 100
                if insert_finish:
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `import`

```
import os
import threading
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `import_data`

```
                        last_n = import_size
                        table_obj.import_data(abs_import_file, import_options)
                        cu...
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `import_file`

```
        data_gen_factory,
        import_file: str,
        import_size: int,
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `import_options`

```
        import_size: int,
        import_options: dict,
    ):
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `import_rate`

```
        insert_batch_size = 10
        import_rate = insert_batch_size / (import_size + insert_batch_size)

```

[↑ Back to docs](test_insert_import_py_docs.md)

### `import_size`

```
        import_file: str,
        import_size: int,
        import_options: dict,
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `index`

```
    @pytest.mark.parametrize(
        "columns, indexes, data_gen_factory, import_file, import_size, import_options",
        [
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `indexes`

```
    @pytest.mark.parametrize(
        "columns, indexes, data_gen_factory, import_file, import_size, import_options",
        [
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `infinity`

```
import pytest
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from restart_util import *
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `infinity_obj`

```
        @decorator
        def part1(infinity_obj):
            nonlocal cur_n, last_n
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `infinity_runner`

```
import pytest
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from restart_util import *
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `infinity_runner_decorator_factory`

```
import pytest
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from restart_util import *
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `inner`

```
class TestInsertImport:
    def insert_import_inner(
        self,
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `insert`

```
class TestInsertImport:
    def insert_import_inner(
        self,
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `insert_batch_size`

```

        insert_batch_size = 10
        import_rate = insert_batch_size / (import_size + insert_batch_size)
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `insert_data`

```
                    if not if_import and not insert_finish:
                        insert_data = []
                        # get `batch_size` data i...
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `insert_finish`

```
        last_n = 0
        insert_finish = False
        shutdown = False
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `insert_import_func`

```

        def insert_import_func(table_obj):
            nonlocal cur_n, last_n, insert_finish, shutdown, error, write_i
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `insert_import_inner`

```
class TestInsertImport:
    def insert_import_inner(
        self,
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `int`

```
        infinity_runner: InfinityRunner,
        total_n: int,
        config: str,
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `interval_n`

```
        stop_n = 10
        interval_n = total_n // stop_n
        uri = common_values.TEST_LOCAL_HOST
```

[↑ Back to docs](test_insert_import_py_docs.md)


## J

### `join`

```
            insert_import_func(table_obj)
            t1.join()

```

[↑ Back to docs](test_insert_import_py_docs.md)

### `jsonl`

```
                LChYDataGenerato.index(),
                LChYDataGenerato.gen_factory("test/data/jsonl/test_table.jsonl"),
                LChYDataGe...
```

[↑ Back to docs](test_insert_import_py_docs.md)


## K

### `keys`

```
                                data_line = {}
                                for col_name, col_data in zip(columns.keys(), data):
                  ...
```

[↑ Back to docs](test_insert_import_py_docs.md)


## L

### `LChYDataGenerato`

```
            (
                LChYDataGenerato.columns(),
                LChYDataGenerato.index(),
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `Lock`

```

        lock = threading.Lock()

```

[↑ Back to docs](test_insert_import_py_docs.md)

### `last_n`

```
        cur_n = 0
        last_n = 0
        insert_finish = False
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `last_shutdown_n`

```
            shutdown = False
            last_shutdown_n = cur_n
            while not error:
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `len`

```
                                break
                        if len(insert_data) > 0:
                            last_n = len(insert_data)
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `list`

```
        columns: dict,
        indexes: list[index.IndexInfo],
        data_gen_factory,
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `lock`

```

        lock = threading.Lock()

```

[↑ Back to docs](test_insert_import_py_docs.md)

### `logger`

```

        logger = infinity_runner.logger
        write_i = 0
```

[↑ Back to docs](test_insert_import_py_docs.md)


## M

### `mark`

```

    @pytest.mark.slow
    @pytest.mark.parametrize(
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `might`

```
            count_star = data_dict["count(star)"][0]
            # insert and import while shutdown might fail or success
            assert count_sta...
```

[↑ Back to docs](test_insert_import_py_docs.md)


## N

### `next`

```
                            try:
                                data = next(data_gen)
                                data_line = {}
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `nonlocal`

```
        def insert_import_func(table_obj):
            nonlocal cur_n, last_n, insert_finish, shutdown, error, write_i

```

[↑ Back to docs](test_insert_import_py_docs.md)

### `not`

```
                try:
                    if not if_import and not insert_finish:
                        insert_data = []
```

[↑ Back to docs](test_insert_import_py_docs.md)


## O

### `one`

```
                        insert_data = []
                        # get `batch_size` data in data_gen one time
                        for i in range(i...
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `output`

```

            data_dict, _, _ = table_obj.output(["count(*)"]).to_result()
            count_star = data_dict["count(star)"][0]
```

[↑ Back to docs](test_insert_import_py_docs.md)


## P

### `parametrize`

```
    @pytest.mark.slow
    @pytest.mark.parametrize(
        "total_n, config",
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `part1`

```
        @decorator
        def part1(infinity_obj):
            nonlocal cur_n, last_n
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `part2`

```
        @decorator
        def part2(infinity_obj):
            db_obj = infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `path`

```
                    else:
                        abs_import_file = os.path.abspath(import_file)
                        last_n = import_size
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `pytest`

```
import time
import pytest
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
```

[↑ Back to docs](test_insert_import_py_docs.md)


## R

### `RtnThread`

```
import random
from util import RtnThread

```

[↑ Back to docs](test_insert_import_py_docs.md)

### `raise`

```
                            error = True
                            raise e
                    break
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `randint`

```
            while cur_n < total_n:
                r = random.randint(0, 100)
                if_import = r < import_rate * 100
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `random`

```
from infinity.common import ConflictType
import random
from util import RtnThread
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `range`

```
                        # get `batch_size` data in data_gen one time
                        for i in range(insert_batch_size):
                      ...
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `restart_test`

```
        [
            (10000, "test/data/config/restart_test/test_insert/4.toml"),
            (10000, "test/data/config/restart_test/test_insert/5.to...
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `restart_util`

```
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from restart_util import *
from common import common_values
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `return`

```
                    shutdown_time += 1
                    return
                logger.debug(f"cur_n inner: {cur_n}")
```

[↑ Back to docs](test_insert_import_py_docs.md)


## S

### `SiftGenerator`

```
            (
                SiftGenerator.columns(),
                SiftGenerator.index(),
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `SimpleEmbeddingGenerator`

```
            (
                SimpleEmbeddingGenerator.columns(),
                SimpleEmbeddingGenerator.gen_factory(),
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `SimpleTensorGenerator`

```
            (
                SimpleTensorGenerator.columns(),
                SimpleTensorGenerator.gen_factory(),
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `SimpleVarcharGenerator`

```
            (
                SimpleVarcharGenerator.columns(),
                SimpleVarcharGenerator.gen_factory(),
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `StopIteration`

```
                                insert_data.append(data_line)
                            except StopIteration:
                                insert...
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `self`

```
    def insert_import_inner(
        self,
        infinity_runner: InfinityRunner,
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `shutdown`

```
        insert_finish = False
        shutdown = False
        error = False
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `shutdown_func`

```

        def shutdown_func():
            nonlocal cur_n, shutdown_time, shutdown, error
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `shutdown_out`

```

        decorator = infinity_runner_decorator_factory(config, uri, infinity_runner, shutdown_out=True)

```

[↑ Back to docs](test_insert_import_py_docs.md)

### `shutdown_time`

```

        shutdown_time = 0

```

[↑ Back to docs](test_insert_import_py_docs.md)

### `sift_1m`

```
                SiftGenerator.gen_factory(
                    "test/data/benchmark/sift_1m/sift_base.fvecs"
                ),
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `sift_base`

```
                SiftGenerator.gen_factory(
                    "test/data/benchmark/sift_1m/sift_base.fvecs"
                ),
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `sift_query`

```
                ),
                "test/data/benchmark/sift_1m/sift_query.fvecs",
                10000,
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `sleep`

```
                logger.debug(f"cur_n inner: {cur_n}")
                time.sleep(0.1)

```

[↑ Back to docs](test_insert_import_py_docs.md)

### `slow`

```

    @pytest.mark.slow
    @pytest.mark.parametrize(
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `star`

```
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from restart_util import *
from common import common_values
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `start`

```
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from restart_util import *
from common import common_values
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `stop_n`

```

        stop_n = 10
        interval_n = total_n // stop_n
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `str`

```
        total_n: int,
        config: str,
        columns: dict,
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `success`

```
            count_star = data_dict["count(star)"][0]
            # insert and import while shutdown might fail or success
            assert count_sta...
```

[↑ Back to docs](test_insert_import_py_docs.md)


## T

### `TEST_LOCAL_HOST`

```
    ):
        uri = common_values.TEST_LOCAL_HOST

```

[↑ Back to docs](test_insert_import_py_docs.md)

### `TestInsertImport`

```

class TestInsertImport:
    def insert_import_inner(
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `True`

```

        decorator = infinity_runner_decorator_factory(config, uri, infinity_runner, shutdown_out=True)

```

[↑ Back to docs](test_insert_import_py_docs.md)

### `table`

```

        def insert_import_func(table_obj):
            nonlocal cur_n, last_n, insert_finish, shutdown, error, write_i
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `table_obj`

```

        def insert_import_func(table_obj):
            nonlocal cur_n, last_n, insert_finish, shutdown, error, write_i
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `target`

```

            t1 = RtnThread(target=shutdown_func)
            t1.start()
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `tensor_float_dim4`

```
                SimpleTensorGenerator.gen_factory(),
                "test/data/csv/tensor_float_dim4.csv",
                4,
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `test`

```
import time
import pytest
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `test_data_with_import`

```
    )
    def test_data_with_import(
        self,
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `test_index_with_import`

```
    )
    def test_index_with_import(
        self,
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `test_insert`

```
            db_obj = infinity_obj.get_database("default_db")
            table_obj = db_obj.get_table("test_insert")

```

[↑ Back to docs](test_insert_import_py_docs.md)

### `test_table`

```
                LChYDataGenerato.index(),
                LChYDataGenerato.gen_factory("test/data/jsonl/test_table.jsonl"),
                LChYDataGe...
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `threading`

```
import os
import threading
import time
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `time`

```
import threading
import time
import pytest
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `to_result`

```

            data_dict, _, _ = table_obj.output(["count(*)"]).to_result()
            count_star = data_dict["count(star)"][0]
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `toml`

```
        [
            (10000, "test/data/config/restart_test/test_insert/4.toml"),
            (10000, "test/data/config/restart_test/test_insert/5.to...
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `total_n`

```
        infinity_runner: InfinityRunner,
        total_n: int,
        config: str,
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `try`

```
                    logger.debug("insert finished")
                try:
                    if not if_import and not insert_finish:
```

[↑ Back to docs](test_insert_import_py_docs.md)


## U

### `uninit`

```
                        shutdown = True
                        infinity_runner.uninit()
                        logger.debug("shutdown infinity")
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `uri`

```
    ):
        uri = common_values.TEST_LOCAL_HOST

```

[↑ Back to docs](test_insert_import_py_docs.md)

### `util`

```
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from restart_util import *
from common import common_values
```

[↑ Back to docs](test_insert_import_py_docs.md)


## V

### `varchar`

```
                SimpleVarcharGenerator.gen_factory(),
                "test/data/csv/varchar.csv",
                4,
```

[↑ Back to docs](test_insert_import_py_docs.md)


## W

### `while`

```

            while cur_n < total_n:
                r = random.randint(0, 100)
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `with`

```
                    logger.debug(f"insert/import {if_import} error at {cur_n}")
                    with lock:
                        if not shutdown...
```

[↑ Back to docs](test_insert_import_py_docs.md)

### `write_i`

```
        logger = infinity_runner.logger
        write_i = 0

```

[↑ Back to docs](test_insert_import_py_docs.md)


## Z

### `zip`

```
                                data_line = {}
                                for col_name, col_data in zip(columns.keys(), data):
                  ...
```

[↑ Back to docs](test_insert_import_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
