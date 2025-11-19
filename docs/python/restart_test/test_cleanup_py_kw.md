# Keywords Index: test_cleanup.py

**Source:** `python/restart_test/test_cleanup.py`
**Total Keywords:** 164

---


## A

### `America`

```

            res = table_obj.output(["*"]).match_text("body^5", "America", 3).to_pl()

```

[↑ Back to docs](test_cleanup_py_docs.md)

### `abs_import_file`

```
        import_file = "test/data/csv/enwiki_9.csv"
        abs_import_file = os.path.abspath(import_file)

```

[↑ Back to docs](test_cleanup_py_docs.md)

### `abspath`

```
        import_file = "test/data/csv/enwiki_9.csv"
        abs_import_file = os.path.abspath(import_file)

```

[↑ Back to docs](test_cleanup_py_docs.md)

### `append`

```
            for dir in dropped_dirs_gen:
                dropped_dirs.append(dir)

```

[↑ Back to docs](test_cleanup_py_docs.md)

### `assert`

```
            dropped_dirs = pathlib.Path(data_dir).rglob(f"*tbl_{table_id}*")
            assert len(list(dropped_dirs)) == 0

```

[↑ Back to docs](test_cleanup_py_docs.md)


## B

### `body`

```
        table_name = "test_invalid_fulltext_cache2"
        index_name = "body_index"

```

[↑ Back to docs](test_cleanup_py_docs.md)

### `body_index`

```
        table_name = "test_invalid_fulltext_cache2"
        index_name = "body_index"

```

[↑ Back to docs](test_cleanup_py_docs.md)

### `bool`

```
        data_gen_factory,
        cleanup_flush: bool,
    ):
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `but`

```

# Test with cleanuped data but meta data not cleanuped
class TestCleanup:
```

[↑ Back to docs](test_cleanup_py_docs.md)


## C

### `ConflictType`

```
from common import common_values
from infinity.common import ConflictType
from restart_util import *
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `check`

```

            # check
            dropped_dirs = pathlib.Path(data_dir).rglob(f"*tbl_{table_id}*")
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `class`

```
# Test with cleanuped data but meta data not cleanuped
class TestCleanup:
    def file_num(self, path: str):
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `cleanup`

```

# Test with cleanuped data but meta data not cleanuped
class TestCleanup:
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `cleanup_flush`

```
    )
    @pytest.mark.parametrize("cleanup_flush", [True, False])
    def test_cleanuped_data(
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `cleanuped`

```

# Test with cleanuped data but meta data not cleanuped
class TestCleanup:
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `clear`

```
        uri = common_values.TEST_LOCAL_HOST
        infinity_runner.clear()
        table_name = "test_cleanup"
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `cnt`

```
    def file_num(self, path: str):
        cnt = 0
        for p in pathlib.Path(path).rglob("*"):
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `column_data`

```
                data_line = {}
                for column_name, column_data in zip(columns.keys(), data):
                    data_line[column_name] =...
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `column_name`

```
                data_line = {}
                for column_name, column_data in zip(columns.keys(), data):
                    data_line[column_name] =...
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `columns`

```
    @pytest.mark.parametrize(
        "columns, data_gen_factory",
        [
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `common`

```
import pytest
from common import common_values
from infinity.common import ConflictType
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `common_values`

```
import pytest
from common import common_values
from infinity.common import ConflictType
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `compaction`

```

            # compaction need 4 segment in default config
            for i in range(4):
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `config`

```
    ):
        config = "test/data/config/restart_test/test_cleanup/1.toml"
        data_dir = "/var/infinity/data"
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `count`

```
            table_obj = db_obj.get_table(table_name)
            data_dict, _, _ = table_obj.output(["count(*)"]).to_result()
            count_star =...
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `count_star`

```
            data_dict, _, _ = table_obj.output(["count(*)"]).to_result()
            count_star = data_dict["count(star)"][0]
            assert count...
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `create_index`

```
            for idx in indexes:
                res = table_obj.create_index(index_name, idx)
                assert res.error_code == infinity.ErrorC...
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `create_table`

```
            db_obj.drop_table(table_name2, ConflictType.Ignore)
            table_obj = db_obj.create_table(table_name, columns, ConflictType.Error)
 ...
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `csv`

```
        uri = common_values.TEST_LOCAL_HOST
        import_file = "test/data/csv/enwiki_9.csv"
        abs_import_file = os.path.abspath(import_file)
```

[↑ Back to docs](test_cleanup_py_docs.md)


## D

### `data`

```

# Test with cleanuped data but meta data not cleanuped
class TestCleanup:
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `data_dict`

```
            table_obj = db_obj.get_table(table_name)
            data_dict, _, _ = table_obj.output(["count(*)"]).to_result()
            count_star =...
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `data_dir`

```
        config = "test/data/config/restart_test/test_cleanup/1.toml"
        data_dir = "/var/infinity/data"
        uri = common_values.TEST_LOCAL_HO...
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `data_gen`

```
    @pytest.mark.parametrize(
        "columns, data_gen_factory",
        [
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `data_gen_factory`

```
    @pytest.mark.parametrize(
        "columns, data_gen_factory",
        [
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `data_line`

```
            for data in data_gen:
                data_line = {}
                for column_name, column_data in zip(columns.keys(), data):
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `db_obj`

```
        def part1(infinity_obj):
            db_obj = infinity_obj.get_database("default_db")
            db_obj.drop_table(table_name, ConflictType.I...
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `decorator`

```
import time
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
import pytest
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `def`

```
class TestCleanup:
    def file_num(self, path: str):
        cnt = 0
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `default`

```
        def part1(infinity_obj):
            db_obj = infinity_obj.get_database("default_db")
            db_obj.drop_table(table_name, ConflictType.I...
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `default_db`

```
        def part1(infinity_obj):
            db_obj = infinity_obj.get_database("default_db")
            db_obj.drop_table(table_name, ConflictType.I...
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `delimiter`

```
            for i in range(4):
                table_obj.import_data(abs_import_file, {"delimiter": "\t"})

```

[↑ Back to docs](test_cleanup_py_docs.md)

### `dict`

```
        infinity_runner: InfinityRunner,
        columns: dict,
        data_gen_factory,
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `dir`

```
        for p in pathlib.Path(path).rglob("*"):
            if not p.is_dir():
                cnt += 1
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `docdate`

```
                    "doctitle": {"type": "varchar"},
                    "docdate": {"type": "varchar"},
                    "body": {"type": "varchar...
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `doctitle`

```
                {
                    "doctitle": {"type": "varchar"},
                    "docdate": {"type": "varchar"},
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `drop_index`

```

            res = table_obj.drop_index(index_name)
            assert res.error_code == infinity.ErrorCode.OK
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `drop_index_id`

```
            drop_index_name = "idx1_todrop"
            drop_index_id = 0

```

[↑ Back to docs](test_cleanup_py_docs.md)

### `drop_index_name`

```

            drop_index_name = "idx1_todrop"
            drop_index_id = 0
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `drop_table`

```
            db_obj = infinity_obj.get_database("default_db")
            db_obj.drop_table(table_name, ConflictType.Ignore)
            db_obj.drop_ta...
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `dropped_dirs`

```
            # check
            dropped_dirs = pathlib.Path(data_dir).rglob(f"*tbl_{table_id}*")
            assert len(list(dropped_dirs)) == 0
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `dropped_dirs_gen`

```
            dropped_dirs = []
            dropped_dirs_gen = pathlib.Path(data_dir).rglob(f"*idx_{index_id}*")
            for dir in dropped_dirs_gen...
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `dropped_index_dirs`

```
            infinity_obj.cleanup()
            dropped_index_dirs = pathlib.Path("/var/infinity/data").rglob(
                f"*idx_{drop_index_id}*"
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `dropped_index_dirs_gen`

```
            dropped_index_dirs = []
            dropped_index_dirs_gen = pathlib.Path(data_dir).rglob(f"*idx_{index_id}*")
            for dir in drop...
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `dump_index`

```

            res = table_obj.dump_index(index_name)
            assert res.error_code == infinity.ErrorCode.OK
```

[↑ Back to docs](test_cleanup_py_docs.md)


## E

### `Error`

```
import pathlib
from infinity.errors import ErrorCode

```

[↑ Back to docs](test_cleanup_py_docs.md)

### `ErrorCode`

```
import pathlib
from infinity.errors import ErrorCode

```

[↑ Back to docs](test_cleanup_py_docs.md)

### `else`

```
                infinity_obj.flush_data()
            else:
                infinity_obj.flush_data()
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `enwiki_9`

```
        uri = common_values.TEST_LOCAL_HOST
        import_file = "test/data/csv/enwiki_9.csv"
        abs_import_file = os.path.abspath(import_file)
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `error_code`

```
                res = table_obj.create_index(index_name, idx)
                assert res.error_code == infinity.ErrorCode.OK

```

[↑ Back to docs](test_cleanup_py_docs.md)

### `errors`

```
import pathlib
from infinity.errors import ErrorCode

```

[↑ Back to docs](test_cleanup_py_docs.md)


## F

### `False`

```
    )
    @pytest.mark.parametrize("cleanup_flush", [True, False])
    def test_cleanuped_data(
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `FullText`

```
            table_obj.create_index(
                drop_index_name, index.IndexInfo("c1", index.IndexType.FullText)
            )
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `fields`

```
                table_obj.output(["c1"])
                .match_text(fields="c1", matching_text="text1", topn=1)
                .to_result()
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `file_num`

```
class TestCleanup:
    def file_num(self, path: str):
        cnt = 0
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `files_num`

```

    def files_num(self, path_list: list[str]):
        cnt = 0
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `flush_data`

```
                infinity_obj.cleanup()
                infinity_obj.flush_data()
            else:
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `for`

```
        cnt = 0
        for p in pathlib.Path(path).rglob("*"):
            if not p.is_dir():
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `from`

```
import time
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
import pytest
```

[↑ Back to docs](test_cleanup_py_docs.md)


## G

### `gen_factory`

```
    @pytest.mark.parametrize(
        "columns, data_gen_factory",
        [
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `get_database`

```
        def part1(infinity_obj):
            db_obj = infinity_obj.get_database("default_db")
            db_obj.drop_table(table_name, ConflictType.I...
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `get_table`

```
            db_obj = infinity_obj.get_database("default_db")
            table_obj = db_obj.get_table(table_name)
            data_dict, _, _ = table_...
```

[↑ Back to docs](test_cleanup_py_docs.md)


## I

### `Ignore`

```
            db_obj = infinity_obj.get_database("default_db")
            db_obj.drop_table(table_name, ConflictType.Ignore)
            db_obj.drop_ta...
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `IndexInfo`

```
        columns: dict,
        indexes: list[index.IndexInfo],
        data_gen_factory,
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `IndexType`

```
            table_obj.create_index(
                drop_index_name, index.IndexInfo("c1", index.IndexType.FullText)
            )
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `InfinityRunner`

```
import time
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
import pytest
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `idx`

```
        table_name = "test_cleanup_index"
        index_name = "idx0"
        index_name2 = "idx1"
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `idx0`

```
        table_name = "test_cleanup_index"
        index_name = "idx0"
        index_name2 = "idx1"
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `idx1`

```
        index_name = "idx0"
        index_name2 = "idx1"
        table_id = 0
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `idx1_todrop`

```

            drop_index_name = "idx1_todrop"
            drop_index_id = 0
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `idx2`

```
            table_obj.create_index(
                "idx2", index.IndexInfo("c2", index.IndexType.FullText)
            )
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `idx_`

```
            dropped_dirs = []
            dropped_dirs_gen = pathlib.Path(data_dir).rglob(f"*idx_{index_id}*")
            for dir in dropped_dirs_gen...
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `import`

```
import os
import time
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `import_data`

```
            for i in range(4):
                table_obj.import_data(abs_import_file, {"delimiter": "\t"})

```

[↑ Back to docs](test_cleanup_py_docs.md)

### `import_file`

```
        uri = common_values.TEST_LOCAL_HOST
        import_file = "test/data/csv/enwiki_9.csv"
        abs_import_file = os.path.abspath(import_file)
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `index`

```
    @pytest.mark.parametrize(
        "columns, indexes, data_gen_factory",
        [
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `index2_id`

```
        index_id = 1
        index2_id = 2

```

[↑ Back to docs](test_cleanup_py_docs.md)

### `index_id`

```
        table_id = 0
        index_id = 1
        index2_id = 2
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `index_name`

```
        table_name = "test_cleanup_index"
        index_name = "idx0"
        index_name2 = "idx1"
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `index_name2`

```
        index_name = "idx0"
        index_name2 = "idx1"
        table_id = 0
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `indexes`

```
    @pytest.mark.parametrize(
        "columns, indexes, data_gen_factory",
        [
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `infinity`

```
import time
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
import pytest
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `infinity_obj`

```
        @decorator
        def part1(infinity_obj):
            db_obj = infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `infinity_runner`

```
import time
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
import pytest
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `infinity_runner_decorator_factory`

```
import time
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
import pytest
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `insert`

```

            insert_n = 100
            data_gen = data_gen_factory(insert_n)
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `insert_n`

```

            insert_n = 100
            data_gen = data_gen_factory(insert_n)
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `is_dir`

```
        for p in pathlib.Path(path).rglob("*"):
            if not p.is_dir():
                cnt += 1
```

[↑ Back to docs](test_cleanup_py_docs.md)


## K

### `keys`

```
                data_line = {}
                for column_name, column_data in zip(columns.keys(), data):
                    data_line[column_name] =...
```

[↑ Back to docs](test_cleanup_py_docs.md)


## L

### `len`

```
            dropped_dirs = pathlib.Path(data_dir).rglob(f"*tbl_{table_id}*")
            assert len(list(dropped_dirs)) == 0

```

[↑ Back to docs](test_cleanup_py_docs.md)

### `list`

```

    def files_num(self, path_list: list[str]):
        cnt = 0
```

[↑ Back to docs](test_cleanup_py_docs.md)


## M

### `mark`

```

    @pytest.mark.parametrize(
        "columns, data_gen_factory",
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `match_text`

```
                table_obj.output(["c1"])
                .match_text(fields="c1", matching_text="text1", topn=1)
                .to_result()
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `matching_text`

```
                table_obj.output(["c1"])
                .match_text(fields="c1", matching_text="text1", topn=1)
                .to_result()
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `meta`

```

# Test with cleanuped data but meta data not cleanuped
class TestCleanup:
```

[↑ Back to docs](test_cleanup_py_docs.md)


## N

### `need`

```

            # compaction need 4 segment in default config
            for i in range(4):
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `not`

```

# Test with cleanuped data but meta data not cleanuped
class TestCleanup:
```

[↑ Back to docs](test_cleanup_py_docs.md)


## O

### `output`

```
            table_obj = db_obj.get_table(table_name)
            data_dict, _, _ = table_obj.output(["count(*)"]).to_result()
            count_star =...
```

[↑ Back to docs](test_cleanup_py_docs.md)


## P

### `Path`

```
        cnt = 0
        for p in pathlib.Path(path).rglob("*"):
            if not p.is_dir():
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `parametrize`

```

    @pytest.mark.parametrize(
        "columns, data_gen_factory",
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `part1`

```
        @decorator
        def part1(infinity_obj):
            db_obj = infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `part2`

```
        @decorator
        def part2(infinity_obj):
            infinity_obj.cleanup()
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `path`

```
import infinity
import pathlib
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `path_list`

```

    def files_num(self, path_list: list[str]):
        cnt = 0
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `pathlib`

```
import infinity
import pathlib
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `pytest`

```
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
import pytest
from common import common_values
```

[↑ Back to docs](test_cleanup_py_docs.md)


## R

### `range`

```
            # compaction need 4 segment in default config
            for i in range(4):
                table_obj.import_data(abs_import_file, {"deli...
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `res`

```
from infinity.common import ConflictType
from restart_util import *
import infinity
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `restart_test`

```
    ):
        config = "test/data/config/restart_test/test_cleanup/1.toml"
        data_dir = "/var/infinity/data"
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `restart_util`

```
from infinity.common import ConflictType
from restart_util import *
import infinity
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `return`

```
                cnt += 1
        return cnt

```

[↑ Back to docs](test_cleanup_py_docs.md)

### `rglob`

```
        cnt = 0
        for p in pathlib.Path(path).rglob("*"):
            if not p.is_dir():
```

[↑ Back to docs](test_cleanup_py_docs.md)


## S

### `SimpleEmbeddingGenerator`

```
            (
                SimpleEmbeddingGenerator.columns(),
                SimpleEmbeddingGenerator.gen_factory(),
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `SimpleTensorGenerator`

```
            (
                SimpleTensorGenerator.columns(),
                SimpleTensorGenerator.gen_factory(),
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `SimpleVarcharGenerator`

```
            (
                SimpleVarcharGenerator.columns(),
                SimpleVarcharGenerator.gen_factory(),
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `segment`

```

            # compaction need 4 segment in default config
            for i in range(4):
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `self`

```
class TestCleanup:
    def file_num(self, path: str):
        cnt = 0
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `sleep`

```
            # wait for compaction
            time.sleep(3)
            infinity_obj.flush_data()
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `star`

```
from infinity.common import ConflictType
from restart_util import *
import infinity
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `str`

```
class TestCleanup:
    def file_num(self, path: str):
        cnt = 0
```

[↑ Back to docs](test_cleanup_py_docs.md)


## T

### `TEST_LOCAL_HOST`

```
        data_dir = "/var/infinity/data"
        uri = common_values.TEST_LOCAL_HOST
        infinity_runner.clear()
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `Test`

```

# Test with cleanuped data but meta data not cleanuped
class TestCleanup:
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `TestCleanup`

```
# Test with cleanuped data but meta data not cleanuped
class TestCleanup:
    def file_num(self, path: str):
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `True`

```
    )
    @pytest.mark.parametrize("cleanup_flush", [True, False])
    def test_cleanuped_data(
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `table2_id`

```
        table_id = 0
        table2_id = 1

```

[↑ Back to docs](test_cleanup_py_docs.md)

### `table_id`

```
        table_name2 = "test2_cleanup"
        table_id = 0
        table2_id = 1
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `table_name`

```
        infinity_runner.clear()
        table_name = "test_cleanup"
        table_name2 = "test2_cleanup"
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `table_name2`

```
        table_name = "test_cleanup"
        table_name2 = "test2_cleanup"
        table_id = 0
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `table_obj`

```
            db_obj.drop_table(table_name2, ConflictType.Ignore)
            table_obj = db_obj.create_table(table_name, columns, ConflictType.Error)
 ...
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `table_obj2`

```
            table_obj = db_obj.create_table(table_name, columns, ConflictType.Error)
            table_obj2 = db_obj.create_table(table_name2, columns...
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `tbl_`

```
            # check
            dropped_dirs = pathlib.Path(data_dir).rglob(f"*tbl_{table_id}*")
            assert len(list(dropped_dirs)) == 0
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `test`

```
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
import pytest
from common import common_values
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `test2_cleanup`

```
        table_name = "test_cleanup"
        table_name2 = "test2_cleanup"
        table_id = 0
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `test_cleanup`

```
    @pytest.mark.parametrize("cleanup_flush", [True, False])
    def test_cleanuped_data(
        self,
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `test_cleanup_index`

```
        infinity_runner.clear()
        table_name = "test_cleanup_index"
        index_name = "idx0"
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `test_cleanuped_data`

```
    @pytest.mark.parametrize("cleanup_flush", [True, False])
    def test_cleanuped_data(
        self,
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `test_cleanuped_index`

```
    )
    def test_cleanuped_index(
        self,
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `test_invalid_fulltext_cache`

```
    def test_invalidate_fulltext_cache(self, infinity_runner: InfinityRunner):
        table_name = "test_invalid_fulltext_cache"
        config = "te...
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `test_invalid_fulltext_cache2`

```
    def test_invalidate_fulltext_cache2(self, infinity_runner: InfinityRunner):
        table_name = "test_invalid_fulltext_cache2"
        index_name...
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `test_invalidate_fulltext_cache`

```

    def test_invalidate_fulltext_cache(self, infinity_runner: InfinityRunner):
        table_name = "test_invalid_fulltext_cache"
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `test_invalidate_fulltext_cache2`

```

    def test_invalidate_fulltext_cache2(self, infinity_runner: InfinityRunner):
        table_name = "test_invalid_fulltext_cache2"
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `text1`

```
            )
            table_obj.insert([{"c1": "text1", "c2": "text2"}])

```

[↑ Back to docs](test_cleanup_py_docs.md)

### `text2`

```
            )
            table_obj.insert([{"c1": "text1", "c2": "text2"}])

```

[↑ Back to docs](test_cleanup_py_docs.md)

### `time`

```
import os
import time
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `to_pl`

```

            res = table_obj.output(["*"]).match_text("body^5", "America", 3).to_pl()

```

[↑ Back to docs](test_cleanup_py_docs.md)

### `to_result`

```
            table_obj = db_obj.get_table(table_name)
            data_dict, _, _ = table_obj.output(["count(*)"]).to_result()
            count_star =...
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `toml`

```
    ):
        config = "test/data/config/restart_test/test_cleanup/1.toml"
        data_dir = "/var/infinity/data"
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `topn`

```
                table_obj.output(["c1"])
                .match_text(fields="c1", matching_text="text1", topn=1)
                .to_result()
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `type`

```
                {
                    "c1": {"type": "varchar"},
                    "c2": {"type": "varchar"},
```

[↑ Back to docs](test_cleanup_py_docs.md)


## U

### `uri`

```
        data_dir = "/var/infinity/data"
        uri = common_values.TEST_LOCAL_HOST
        infinity_runner.clear()
```

[↑ Back to docs](test_cleanup_py_docs.md)


## V

### `var`

```
        config = "test/data/config/restart_test/test_cleanup/1.toml"
        data_dir = "/var/infinity/data"
        uri = common_values.TEST_LOCAL_HO...
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `varchar`

```
                {
                    "c1": {"type": "varchar"},
                    "c2": {"type": "varchar"},
```

[↑ Back to docs](test_cleanup_py_docs.md)


## W

### `wait`

```

            # wait for compaction
            time.sleep(3)
```

[↑ Back to docs](test_cleanup_py_docs.md)

### `with`

```

# Test with cleanuped data but meta data not cleanuped
class TestCleanup:
```

[↑ Back to docs](test_cleanup_py_docs.md)


## Z

### `zip`

```
                data_line = {}
                for column_name, column_data in zip(columns.keys(), data):
                    data_line[column_name] =...
```

[↑ Back to docs](test_cleanup_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
