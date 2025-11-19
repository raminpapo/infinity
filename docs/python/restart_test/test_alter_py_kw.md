# Keywords Index: test_alter.py

**Source:** `python/restart_test/test_alter.py`
**Total Keywords:** 122

---


## A

### `add_columns`

```

            res = table_obj.add_columns(
                {"c4": {"type": "varchar", "default": "default"}}
```

[↑ Back to docs](test_alter_py_docs.md)

### `and`

```
from infinity.errors import ErrorCode
import pandas as pd
from numpy import dtype
```

[↑ Back to docs](test_alter_py_docs.md)

### `assert`

```
            )
            assert res.error_code == ErrorCode.OK

```

[↑ Back to docs](test_alter_py_docs.md)

### `assert_frame_equal`

```
            res, extra_result = table_obj.output(["*"]).to_df()
            pd.testing.assert_frame_equal(
                res,
```

[↑ Back to docs](test_alter_py_docs.md)

### `astype`

```
                    }
                ).astype(
                    {
```

[↑ Back to docs](test_alter_py_docs.md)

### `available`

```
        def part2(infinity_obj):
            time.sleep(1) # wait some time or match_text is not available

```

[↑ Back to docs](test_alter_py_docs.md)


## B

### `bool`

```
    def test_alter_complex(
        self, infinity_runner: InfinityRunner, flush: bool, flush_mid: bool
    ):
```

[↑ Back to docs](test_alter_py_docs.md)


## C

### `ConflictType`

```
from common import common_values
from infinity.common import ConflictType
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_alter_py_docs.md)

### `class`

```

class TestAlter:
    def test_alter_simple(self, infinity_runner: InfinityRunner):
```

[↑ Back to docs](test_alter_py_docs.md)

### `cleanup`

```

            infinity_obj.cleanup()

```

[↑ Back to docs](test_alter_py_docs.md)

### `clear`

```

        infinity_runner.clear()
        uri = common_values.TEST_LOCAL_HOST
```

[↑ Back to docs](test_alter_py_docs.md)

### `col`

```

            res = table_obj.add_columns(
                {"c4": {"type": "varchar", "default": "default"}}
```

[↑ Back to docs](test_alter_py_docs.md)

### `column`

```

            res = table_obj.add_columns(
                {"c4": {"type": "varchar", "default": "default"}}
```

[↑ Back to docs](test_alter_py_docs.md)

### `column_dirs`

```

            dropped_column_dirs = pathlib.Path("/var/infinity/data").rglob("1.col")
            assert len(list(dropped_column_dirs)) == 0
```

[↑ Back to docs](test_alter_py_docs.md)

### `common`

```
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from common import common_values
from infinity.common import ConflictTyp...
```

[↑ Back to docs](test_alter_py_docs.md)

### `common_values`

```
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from common import common_values
from infinity.common import ConflictTyp...
```

[↑ Back to docs](test_alter_py_docs.md)

### `config`

```
        table_name = "test_alter1"
        config = "test/data/config/restart_test/test_alter/1.toml"

```

[↑ Back to docs](test_alter_py_docs.md)

### `contain`

```

            # contain "0.col" or "2.col"
            column_dirs = pathlib.Path(data_dir).rglob("[02].col")
```

[↑ Back to docs](test_alter_py_docs.md)

### `create_index`

```
            )
            res = table_obj.create_index(
                "index1", index.IndexInfo("c3", index.IndexType.FullText)
```

[↑ Back to docs](test_alter_py_docs.md)

### `create_table`

```
            db_obj.drop_table(table_name, ConflictType.Ignore)
            table_obj = db_obj.create_table(
                table_name,
```

[↑ Back to docs](test_alter_py_docs.md)


## D

### `DataFrame`

```
                res,
                pd.DataFrame(
                    {
```

[↑ Back to docs](test_alter_py_docs.md)

### `data`

```
        table_name = "test_alter1"
        config = "test/data/config/restart_test/test_alter/1.toml"

```

[↑ Back to docs](test_alter_py_docs.md)

### `data_dict`

```

            data_dict, _, _ = (
                table_obj.output(["c1"])
```

[↑ Back to docs](test_alter_py_docs.md)

### `data_dir`

```

        data_dir = "/var/infinity/data"

```

[↑ Back to docs](test_alter_py_docs.md)

### `db_obj`

```
        def part1(infinity_obj):
            db_obj = infinity_obj.get_database("default_db")
            db_obj.drop_table(table_name, ConflictType.I...
```

[↑ Back to docs](test_alter_py_docs.md)

### `decorator`

```
import pytest
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from common import common_values
```

[↑ Back to docs](test_alter_py_docs.md)

### `def`

```
class TestAlter:
    def test_alter_simple(self, infinity_runner: InfinityRunner):
        table_name = "test_alter1"
```

[↑ Back to docs](test_alter_py_docs.md)

### `default`

```
        def part1(infinity_obj):
            db_obj = infinity_obj.get_database("default_db")
            db_obj.drop_table(table_name, ConflictType.I...
```

[↑ Back to docs](test_alter_py_docs.md)

### `default_db`

```
        def part1(infinity_obj):
            db_obj = infinity_obj.get_database("default_db")
            db_obj.drop_table(table_name, ConflictType.I...
```

[↑ Back to docs](test_alter_py_docs.md)

### `drop_columns`

```

            res = table_obj.drop_columns(["c2"])
            assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_alter_py_docs.md)

### `drop_table`

```
            db_obj = infinity_obj.get_database("default_db")
            db_obj.drop_table(table_name, ConflictType.Ignore)
            table_obj = db...
```

[↑ Back to docs](test_alter_py_docs.md)

### `dropped_column_dirs`

```

            dropped_column_dirs = pathlib.Path("/var/infinity/data").rglob("1.col")
            assert len(list(dropped_column_dirs)) == 0
```

[↑ Back to docs](test_alter_py_docs.md)

### `dtype`

```
import pandas as pd
from numpy import dtype
import infinity.index as index
```

[↑ Back to docs](test_alter_py_docs.md)


## E

### `ErrorCode`

```
from infinity.common import ConflictType
from infinity.errors import ErrorCode
import pandas as pd
```

[↑ Back to docs](test_alter_py_docs.md)

### `error_code`

```
            )
            assert res.error_code == ErrorCode.OK

```

[↑ Back to docs](test_alter_py_docs.md)

### `errors`

```
from infinity.common import ConflictType
from infinity.errors import ErrorCode
import pandas as pd
```

[↑ Back to docs](test_alter_py_docs.md)

### `extra_result`

```

            res, extra_result = table_obj.output(["*"]).to_df()
            pd.testing.assert_frame_equal(
```

[↑ Back to docs](test_alter_py_docs.md)


## F

### `False`

```
        [
            (False, False),
            (True, False),
```

[↑ Back to docs](test_alter_py_docs.md)

### `FullText`

```
            res = table_obj.create_index(
                "index1", index.IndexInfo("c3", index.IndexType.FullText)
            )
```

[↑ Back to docs](test_alter_py_docs.md)

### `fields`

```
                table_obj.output(["c1"])
                .match_text(fields="c3", matching_text="test", topn=1)
                .to_result()
```

[↑ Back to docs](test_alter_py_docs.md)

### `file`

```
            dropped_column_dirs = pathlib.Path(data_dir).rglob("1.col")
            # find the column file with the column idx = 1
            assert ...
```

[↑ Back to docs](test_alter_py_docs.md)

### `find`

```
            dropped_column_dirs = pathlib.Path(data_dir).rglob("1.col")
            # find the column file with the column idx = 1
            assert ...
```

[↑ Back to docs](test_alter_py_docs.md)

### `float`

```

            res = table_obj.add_columns({"c2": {"type": "float", "default": 0.0}})
            assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_alter_py_docs.md)

### `float32`

```
                        "c4": dtype("object"),
                        "c2": dtype("float32"),
                        "c5": dtype("int32"),
```

[↑ Back to docs](test_alter_py_docs.md)

### `flush`

```
    @pytest.mark.parametrize(
        "flush, flush_mid",
        [
```

[↑ Back to docs](test_alter_py_docs.md)

### `flush_data`

```
            if flush and flush_mid:
                infinity_obj.flush_data()

```

[↑ Back to docs](test_alter_py_docs.md)

### `flush_mid`

```
    @pytest.mark.parametrize(
        "flush, flush_mid",
        [
```

[↑ Back to docs](test_alter_py_docs.md)

### `from`

```
from functools import wraps
import pathlib
```

[↑ Back to docs](test_alter_py_docs.md)

### `functools`

```
from functools import wraps
import pathlib
```

[↑ Back to docs](test_alter_py_docs.md)


## G

### `get_database`

```
        def part1(infinity_obj):
            db_obj = infinity_obj.get_database("default_db")
            db_obj.drop_table(table_name, ConflictType.I...
```

[↑ Back to docs](test_alter_py_docs.md)

### `get_table`

```
            db_obj = infinity_obj.get_database("default_db")
            table_obj = db_obj.get_table(table_name)

```

[↑ Back to docs](test_alter_py_docs.md)


## I

### `Ignore`

```
            db_obj = infinity_obj.get_database("default_db")
            db_obj.drop_table(table_name, ConflictType.Ignore)
            table_obj = db...
```

[↑ Back to docs](test_alter_py_docs.md)

### `IndexInfo`

```
            res = table_obj.create_index(
                "index1", index.IndexInfo("c3", index.IndexType.FullText)
            )
```

[↑ Back to docs](test_alter_py_docs.md)

### `IndexType`

```
            res = table_obj.create_index(
                "index1", index.IndexInfo("c3", index.IndexType.FullText)
            )
```

[↑ Back to docs](test_alter_py_docs.md)

### `InfinityRunner`

```
import pytest
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from common import common_values
```

[↑ Back to docs](test_alter_py_docs.md)

### `idx`

```
            dropped_column_dirs = pathlib.Path(data_dir).rglob("1.col")
            # find the column file with the column idx = 1
            assert ...
```

[↑ Back to docs](test_alter_py_docs.md)

### `import`

```
from functools import wraps
import pathlib
```

[↑ Back to docs](test_alter_py_docs.md)

### `index`

```
from numpy import dtype
import infinity.index as index

```

[↑ Back to docs](test_alter_py_docs.md)

### `index1`

```
            res = table_obj.create_index(
                "index1", index.IndexInfo("c3", index.IndexType.FullText)
            )
```

[↑ Back to docs](test_alter_py_docs.md)

### `index_names`

```
            res = table_obj.list_indexes()
            assert len(res.index_names) == 1

```

[↑ Back to docs](test_alter_py_docs.md)

### `infinity`

```
import pytest
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from common import common_values
```

[↑ Back to docs](test_alter_py_docs.md)

### `infinity_obj`

```
        @decorator
        def part1(infinity_obj):
            db_obj = infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_alter_py_docs.md)

### `infinity_runner`

```
import pytest
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from common import common_values
```

[↑ Back to docs](test_alter_py_docs.md)

### `infinity_runner_decorator_factory`

```
import pytest
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from common import common_values
```

[↑ Back to docs](test_alter_py_docs.md)

### `insert`

```

            table_obj.insert([{"c1": 1, "c2": 2, "c3": "test"}])

```

[↑ Back to docs](test_alter_py_docs.md)

### `int`

```
                {
                    "c1": {"type": "int"},
                    "c2": {"type": "int"},
```

[↑ Back to docs](test_alter_py_docs.md)

### `int32`

```
                    {
                        "c1": dtype("int32"),
                        "c3": dtype("object"),
```

[↑ Back to docs](test_alter_py_docs.md)


## L

### `len`

```
            dropped_column_dirs = pathlib.Path("/var/infinity/data").rglob("1.col")
            assert len(list(dropped_column_dirs)) == 0

```

[↑ Back to docs](test_alter_py_docs.md)

### `list`

```
            dropped_column_dirs = pathlib.Path("/var/infinity/data").rglob("1.col")
            assert len(list(dropped_column_dirs)) == 0

```

[↑ Back to docs](test_alter_py_docs.md)

### `list_indexes`

```

            res = table_obj.list_indexes()
            assert len(res.index_names) == 1
```

[↑ Back to docs](test_alter_py_docs.md)


## M

### `mark`

```

    @pytest.mark.parametrize(
        "flush, flush_mid",
```

[↑ Back to docs](test_alter_py_docs.md)

### `match_text`

```
        def part2(infinity_obj):
            time.sleep(1) # wait some time or match_text is not available

```

[↑ Back to docs](test_alter_py_docs.md)

### `matching_text`

```
                table_obj.output(["c1"])
                .match_text(fields="c3", matching_text="test", topn=1)
                .to_result()
```

[↑ Back to docs](test_alter_py_docs.md)


## N

### `not`

```
        def part2(infinity_obj):
            time.sleep(1) # wait some time or match_text is not available

```

[↑ Back to docs](test_alter_py_docs.md)

### `numpy`

```
import pandas as pd
from numpy import dtype
import infinity.index as index
```

[↑ Back to docs](test_alter_py_docs.md)


## O

### `object`

```
                        "c1": dtype("int32"),
                        "c3": dtype("object"),
                        "c4": dtype("object"),
```

[↑ Back to docs](test_alter_py_docs.md)

### `output`

```

            res, extra_result = table_obj.output(["*"]).to_df()
            pd.testing.assert_frame_equal(
```

[↑ Back to docs](test_alter_py_docs.md)


## P

### `Path`

```

            dropped_column_dirs = pathlib.Path("/var/infinity/data").rglob("1.col")
            assert len(list(dropped_column_dirs)) == 0
```

[↑ Back to docs](test_alter_py_docs.md)

### `pandas`

```
from infinity.errors import ErrorCode
import pandas as pd
from numpy import dtype
```

[↑ Back to docs](test_alter_py_docs.md)

### `parametrize`

```

    @pytest.mark.parametrize(
        "flush, flush_mid",
```

[↑ Back to docs](test_alter_py_docs.md)

### `part1`

```
        @decorator
        def part1(infinity_obj):
            db_obj = infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_alter_py_docs.md)

### `part2`

```
        @decorator
        def part2(infinity_obj):
            db_obj = infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_alter_py_docs.md)

### `pathlib`

```
from functools import wraps
import pathlib
import time
```

[↑ Back to docs](test_alter_py_docs.md)

### `pytest`

```
import time
import pytest
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
```

[↑ Back to docs](test_alter_py_docs.md)


## R

### `res`

```
        table_name = "test_alter1"
        config = "test/data/config/restart_test/test_alter/1.toml"

```

[↑ Back to docs](test_alter_py_docs.md)

### `restart_test`

```
        table_name = "test_alter1"
        config = "test/data/config/restart_test/test_alter/1.toml"

```

[↑ Back to docs](test_alter_py_docs.md)

### `rglob`

```

            dropped_column_dirs = pathlib.Path("/var/infinity/data").rglob("1.col")
            assert len(list(dropped_column_dirs)) == 0
```

[↑ Back to docs](test_alter_py_docs.md)


## S

### `self`

```
class TestAlter:
    def test_alter_simple(self, infinity_runner: InfinityRunner):
        table_name = "test_alter1"
```

[↑ Back to docs](test_alter_py_docs.md)

### `sleep`

```
        def part2(infinity_obj):
            time.sleep(1) # wait some time or match_text is not available

```

[↑ Back to docs](test_alter_py_docs.md)

### `some`

```
        def part2(infinity_obj):
            time.sleep(1) # wait some time or match_text is not available

```

[↑ Back to docs](test_alter_py_docs.md)


## T

### `TEST_LOCAL_HOST`

```
        infinity_runner.clear()
        uri = common_values.TEST_LOCAL_HOST

```

[↑ Back to docs](test_alter_py_docs.md)

### `TestAlter`

```

class TestAlter:
    def test_alter_simple(self, infinity_runner: InfinityRunner):
```

[↑ Back to docs](test_alter_py_docs.md)

### `True`

```
            (False, False),
            (True, False),
            (True, True),
```

[↑ Back to docs](test_alter_py_docs.md)

### `table_name`

```
    def test_alter_simple(self, infinity_runner: InfinityRunner):
        table_name = "test_alter1"
        config = "test/data/config/restart_test/t...
```

[↑ Back to docs](test_alter_py_docs.md)

### `table_obj`

```
            db_obj.drop_table(table_name, ConflictType.Ignore)
            table_obj = db_obj.create_table(
                table_name,
```

[↑ Back to docs](test_alter_py_docs.md)

### `test`

```
import time
import pytest
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
```

[↑ Back to docs](test_alter_py_docs.md)

### `test2`

```

            table_obj.insert([{"c1": 2, "c3": "test", "c4": "test2"}])

```

[↑ Back to docs](test_alter_py_docs.md)

### `test_alter`

```
class TestAlter:
    def test_alter_simple(self, infinity_runner: InfinityRunner):
        table_name = "test_alter1"
```

[↑ Back to docs](test_alter_py_docs.md)

### `test_alter1`

```
    def test_alter_simple(self, infinity_runner: InfinityRunner):
        table_name = "test_alter1"
        config = "test/data/config/restart_test/t...
```

[↑ Back to docs](test_alter_py_docs.md)

### `test_alter2`

```
        config = "test/data/config/restart_test/test_alter/1.toml"
        table_name = "test_alter2"

```

[↑ Back to docs](test_alter_py_docs.md)

### `test_alter3`

```
    def test_alter_cleanup_simple(self, infinity_runner: InfinityRunner):
        table_name = "test_alter3"
        config = "test/data/config/restar...
```

[↑ Back to docs](test_alter_py_docs.md)

### `test_alter4`

```
    def test_restart_after_alter_and_checkpoint(self, infinity_runner: InfinityRunner):
        table_name = "test_alter4"
        config = "test/data...
```

[↑ Back to docs](test_alter_py_docs.md)

### `test_alter_cleanup_simple`

```

    def test_alter_cleanup_simple(self, infinity_runner: InfinityRunner):
        table_name = "test_alter3"
```

[↑ Back to docs](test_alter_py_docs.md)

### `test_alter_complex`

```
    )
    def test_alter_complex(
        self, infinity_runner: InfinityRunner, flush: bool, flush_mid: bool
```

[↑ Back to docs](test_alter_py_docs.md)

### `test_alter_simple`

```
class TestAlter:
    def test_alter_simple(self, infinity_runner: InfinityRunner):
        table_name = "test_alter1"
```

[↑ Back to docs](test_alter_py_docs.md)

### `test_restart_after_alter_and_checkpoint`

```

    def test_restart_after_alter_and_checkpoint(self, infinity_runner: InfinityRunner):
        table_name = "test_alter4"
```

[↑ Back to docs](test_alter_py_docs.md)

### `testing`

```
            res, extra_result = table_obj.output(["*"]).to_df()
            pd.testing.assert_frame_equal(
                res,
```

[↑ Back to docs](test_alter_py_docs.md)

### `the`

```
            dropped_column_dirs = pathlib.Path(data_dir).rglob("1.col")
            # find the column file with the column idx = 1
            assert ...
```

[↑ Back to docs](test_alter_py_docs.md)

### `time`

```
import pathlib
import time
import pytest
```

[↑ Back to docs](test_alter_py_docs.md)

### `to_df`

```

            res, extra_result = table_obj.output(["*"]).to_df()
            pd.testing.assert_frame_equal(
```

[↑ Back to docs](test_alter_py_docs.md)

### `to_result`

```

            data, _, _ = table_obj.output(["*"]).to_result()
            assert len(data) == 5
```

[↑ Back to docs](test_alter_py_docs.md)

### `toml`

```
        table_name = "test_alter1"
        config = "test/data/config/restart_test/test_alter/1.toml"

```

[↑ Back to docs](test_alter_py_docs.md)

### `topn`

```
                table_obj.output(["c1"])
                .match_text(fields="c3", matching_text="test", topn=1)
                .to_result()
```

[↑ Back to docs](test_alter_py_docs.md)

### `tttt`

```

            res = table_obj.add_columns({"c4": {"type": "varchar", "default": "tttt"}})
            assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_alter_py_docs.md)

### `tttt2`

```

            table_obj.insert([{"c1": 2, "c3": "test2", "c4": "tttt2", "c2": 1.0}])

```

[↑ Back to docs](test_alter_py_docs.md)

### `type`

```
import pandas as pd
from numpy import dtype
import infinity.index as index
```

[↑ Back to docs](test_alter_py_docs.md)


## U

### `uri`

```
        infinity_runner.clear()
        uri = common_values.TEST_LOCAL_HOST

```

[↑ Back to docs](test_alter_py_docs.md)


## V

### `var`

```
                    "c2": {"type": "int"},
                    "c3": {"type": "varchar"},
                },
```

[↑ Back to docs](test_alter_py_docs.md)

### `varchar`

```
                    "c2": {"type": "int"},
                    "c3": {"type": "varchar"},
                },
```

[↑ Back to docs](test_alter_py_docs.md)


## W

### `wait`

```
        def part2(infinity_obj):
            time.sleep(1) # wait some time or match_text is not available

```

[↑ Back to docs](test_alter_py_docs.md)

### `with`

```
            dropped_column_dirs = pathlib.Path(data_dir).rglob("1.col")
            # find the column file with the column idx = 1
            assert ...
```

[↑ Back to docs](test_alter_py_docs.md)

### `wraps`

```
from functools import wraps
import pathlib
```

[↑ Back to docs](test_alter_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
