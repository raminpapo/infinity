# Keywords Index: test_compact.py

**Source:** `python/restart_test/test_compact.py`
**Total Keywords:** 104

---


## A

### `assert`

```
            count_star = data_dict["count(star)"][0]
            assert count_star == import_num * 4
            assert len(table_obj.show_segments())...
```

[↑ Back to docs](test_compact_py_docs.md)


## B

### `Background`

```

            # Background compact is executed regularly
            for i in range(import_num):
```

[↑ Back to docs](test_compact_py_docs.md)

### `body`

```
                    "docdate": {"type": "varchar"},
                    "body": {"type": "varchar"},
                },
```

[↑ Back to docs](test_compact_py_docs.md)


## C

### `ConflictType`

```
from restart_util import *
from infinity.common import ConflictType

```

[↑ Back to docs](test_compact_py_docs.md)

### `class`

```

class TestCompact:
    def test_restart_after_compact_and_cleanup(self, infinity_runner: InfinityRunner):
```

[↑ Back to docs](test_compact_py_docs.md)

### `cleanup`

```
class TestCompact:
    def test_restart_after_compact_and_cleanup(self, infinity_runner: InfinityRunner):
        config = "test/data/config/restart_t...
```

[↑ Back to docs](test_compact_py_docs.md)

### `clear`

```
        uri = common_values.TEST_LOCAL_HOST
        infinity_runner.clear()

```

[↑ Back to docs](test_compact_py_docs.md)

### `col1`

```
                {
                    "col1": {"type": "int"},
                    "col2": {"type": "vector, 3, float"},
```

[↑ Back to docs](test_compact_py_docs.md)

### `col2`

```
                    "col1": {"type": "int"},
                    "col2": {"type": "vector, 3, float"},
                },
```

[↑ Back to docs](test_compact_py_docs.md)

### `column_name`

```
            for index_info in indexes:
                table_obj.create_index(f"idx_{index_info.column_name}", index_info)

```

[↑ Back to docs](test_compact_py_docs.md)

### `columns`

```

        columns = LChYDataGenerato.columns()
        indexes = LChYDataGenerato.index()
```

[↑ Back to docs](test_compact_py_docs.md)

### `common`

```
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from common import common_values
from restart_util import *
```

[↑ Back to docs](test_compact_py_docs.md)

### `common_values`

```
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from common import common_values
from restart_util import *
```

[↑ Back to docs](test_compact_py_docs.md)

### `compact`

```
class TestCompact:
    def test_restart_after_compact_and_cleanup(self, infinity_runner: InfinityRunner):
        config = "test/data/config/restart_t...
```

[↑ Back to docs](test_compact_py_docs.md)

### `config`

```
    def test_restart_after_compact_and_cleanup(self, infinity_runner: InfinityRunner):
        config = "test/data/config/restart_test/test_compact/1....
```

[↑ Back to docs](test_compact_py_docs.md)

### `config1`

```
    def test_compact_restart_repeatedly(self, infinity_runner: InfinityRunner):
        config1 = "test/data/config/restart_test/test_compact/1.toml"
...
```

[↑ Back to docs](test_compact_py_docs.md)

### `config2`

```
        config1 = "test/data/config/restart_test/test_compact/1.toml"
        config2 = "test/data/config/restart_test/test_compact/2.toml"

```

[↑ Back to docs](test_compact_py_docs.md)

### `count`

```
            table_obj.import_data(import_file, {"file_type": "jsonl"})
            data_dict, _, _ = table_obj.output(["count(*)"]).to_result()
      ...
```

[↑ Back to docs](test_compact_py_docs.md)

### `count_star`

```
            data_dict, _, _ = table_obj.output(["count(*)"]).to_result()
            count_star = data_dict["count(star)"][0]
            assert count...
```

[↑ Back to docs](test_compact_py_docs.md)

### `create_index`

```
            for index_info in indexes:
                table_obj.create_index(f"idx_{index_info.column_name}", index_info)

```

[↑ Back to docs](test_compact_py_docs.md)

### `create_table`

```
            db_obj.drop_table("test_compact", ConflictType.Ignore)
            table_obj = db_obj.create_table("test_compact", columns)
            ta...
```

[↑ Back to docs](test_compact_py_docs.md)

### `csv`

```
        table_name = "test_compact1"
        dataset_path = "test/data/csv/enwiki_9.csv"
        import_options = {"delimiter": "\t", "file_type": "cs...
```

[↑ Back to docs](test_compact_py_docs.md)


## D

### `data`

```
    def test_restart_after_compact_and_cleanup(self, infinity_runner: InfinityRunner):
        config = "test/data/config/restart_test/test_compact/1....
```

[↑ Back to docs](test_compact_py_docs.md)

### `data_dict`

```
            table_obj.import_data(import_file, {"file_type": "jsonl"})
            data_dict, _, _ = table_obj.output(["count(*)"]).to_result()
      ...
```

[↑ Back to docs](test_compact_py_docs.md)

### `data_type_dict`

```
            table_obj = infinity_obj.get_database("default_db").get_table(table_name)
            data_dict, data_type_dict, _ = table_obj.output(["co...
```

[↑ Back to docs](test_compact_py_docs.md)

### `dataset_path`

```
        table_name = "test_compact1"
        dataset_path = "test/data/csv/enwiki_9.csv"
        import_options = {"delimiter": "\t", "file_type": "cs...
```

[↑ Back to docs](test_compact_py_docs.md)

### `db_obj`

```
        def part1(infinity_obj):
            db_obj = infinity_obj.get_database("default_db")
            db_obj.drop_table("test_compact", ConflictTy...
```

[↑ Back to docs](test_compact_py_docs.md)

### `decorator`

```
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from common import common_values
```

[↑ Back to docs](test_compact_py_docs.md)

### `decorator1`

```

        decorator1 = infinity_runner_decorator_factory(config1, uri, infinity_runner)
        decorator2 = infinity_runner_decorator_factory(config2,...
```

[↑ Back to docs](test_compact_py_docs.md)

### `decorator2`

```
        decorator1 = infinity_runner_decorator_factory(config1, uri, infinity_runner)
        decorator2 = infinity_runner_decorator_factory(config2, ...
```

[↑ Back to docs](test_compact_py_docs.md)

### `def`

```
class TestCompact:
    def test_restart_after_compact_and_cleanup(self, infinity_runner: InfinityRunner):
        config = "test/data/config/restart_t...
```

[↑ Back to docs](test_compact_py_docs.md)

### `default_db`

```
        def part1(infinity_obj):
            db_obj = infinity_obj.get_database("default_db")
            db_obj.drop_table("test_compact", ConflictTy...
```

[↑ Back to docs](test_compact_py_docs.md)

### `delimiter`

```
        dataset_path = "test/data/csv/enwiki_9.csv"
        import_options = {"delimiter": "\t", "file_type": "csv"}

```

[↑ Back to docs](test_compact_py_docs.md)

### `docdate`

```
                    "doctitle": {"type": "varchar"},
                    "docdate": {"type": "varchar"},
                    "body": {"type": "varchar...
```

[↑ Back to docs](test_compact_py_docs.md)

### `doctitle`

```
                {
                    "doctitle": {"type": "varchar"},
                    "docdate": {"type": "varchar"},
```

[↑ Back to docs](test_compact_py_docs.md)

### `drop_table`

```
            db_obj = infinity_obj.get_database("default_db")
            db_obj.drop_table("test_compact", ConflictType.Ignore)
            table_obj ...
```

[↑ Back to docs](test_compact_py_docs.md)


## E

### `embedding_int_dim3`

```
        table_name = "test_compact2"
        import_path = "test/data/csv/embedding_int_dim3.csv"
        import_num = 1000
```

[↑ Back to docs](test_compact_py_docs.md)

### `enwiki_9`

```
        table_name = "test_compact1"
        dataset_path = "test/data/csv/enwiki_9.csv"
        import_options = {"delimiter": "\t", "file_type": "cs...
```

[↑ Back to docs](test_compact_py_docs.md)

### `executed`

```

            # Background compact is executed regularly
            for i in range(import_num):
```

[↑ Back to docs](test_compact_py_docs.md)


## F

### `FullText`

```
            table_obj.create_index(
                "ft_index", index.IndexInfo("body", index.IndexType.FullText)
            )
```

[↑ Back to docs](test_compact_py_docs.md)

### `file_lines`

```
        kill_num = 1
        file_lines = 3

```

[↑ Back to docs](test_compact_py_docs.md)

### `file_type`

```
            table_obj = db_obj.create_table("test_compact", columns)
            table_obj.import_data(import_file, {"file_type": "jsonl"})
          ...
```

[↑ Back to docs](test_compact_py_docs.md)

### `float`

```
                    "col1": {"type": "int"},
                    "col2": {"type": "vector, 3, float"},
                },
```

[↑ Back to docs](test_compact_py_docs.md)

### `flush_data`

```
            assert len(table_obj.show_segments()) == 4
            infinity_obj.flush_data()
            table_obj.compact()
```

[↑ Back to docs](test_compact_py_docs.md)

### `for`

```
            table_obj.compact()
            for index_info in indexes:
                table_obj.create_index(f"idx_{index_info.column_name}", index_i...
```

[↑ Back to docs](test_compact_py_docs.md)

### `from`

```
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from common import common_values
```

[↑ Back to docs](test_compact_py_docs.md)

### `ft_index`

```
            table_obj.create_index(
                "ft_index", index.IndexInfo("body", index.IndexType.FullText)
            )
```

[↑ Back to docs](test_compact_py_docs.md)


## G

### `get_database`

```
        def part1(infinity_obj):
            db_obj = infinity_obj.get_database("default_db")
            db_obj.drop_table("test_compact", ConflictTy...
```

[↑ Back to docs](test_compact_py_docs.md)

### `get_table`

```
        def part2(infinity_obj):
            table_obj = infinity_obj.get_database("default_db").get_table("test_compact")
            data_dict, _, _...
```

[↑ Back to docs](test_compact_py_docs.md)


## I

### `Ignore`

```
            db_obj = infinity_obj.get_database("default_db")
            db_obj.drop_table("test_compact", ConflictType.Ignore)
            table_obj ...
```

[↑ Back to docs](test_compact_py_docs.md)

### `IndexInfo`

```
            table_obj.create_index(
                "ft_index", index.IndexInfo("body", index.IndexType.FullText)
            )
```

[↑ Back to docs](test_compact_py_docs.md)

### `IndexType`

```
            table_obj.create_index(
                "ft_index", index.IndexInfo("body", index.IndexType.FullText)
            )
```

[↑ Back to docs](test_compact_py_docs.md)

### `InfinityRunner`

```
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from common import common_values
```

[↑ Back to docs](test_compact_py_docs.md)

### `idx_`

```
            for index_info in indexes:
                table_obj.create_index(f"idx_{index_info.column_name}", index_info)

```

[↑ Back to docs](test_compact_py_docs.md)

### `import`

```
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from common import common_values
```

[↑ Back to docs](test_compact_py_docs.md)

### `import_data`

```
            table_obj = db_obj.create_table("test_compact", columns)
            table_obj.import_data(import_file, {"file_type": "jsonl"})
          ...
```

[↑ Back to docs](test_compact_py_docs.md)

### `import_file`

```
        indexes = LChYDataGenerato.index()
        import_file = LChYDataGenerato.import_file()
        import_num = 1000
```

[↑ Back to docs](test_compact_py_docs.md)

### `import_n`

```
        import_file = LChYDataGenerato.import_file()
        import_num = 1000

```

[↑ Back to docs](test_compact_py_docs.md)

### `import_num`

```
        import_file = LChYDataGenerato.import_file()
        import_num = 1000

```

[↑ Back to docs](test_compact_py_docs.md)

### `import_options`

```
        dataset_path = "test/data/csv/enwiki_9.csv"
        import_options = {"delimiter": "\t", "file_type": "csv"}

```

[↑ Back to docs](test_compact_py_docs.md)

### `import_path`

```
        table_name = "test_compact2"
        import_path = "test/data/csv/embedding_int_dim3.csv"
        import_num = 1000
```

[↑ Back to docs](test_compact_py_docs.md)

### `import_time`

```
        part1()
        import_time = 10

```

[↑ Back to docs](test_compact_py_docs.md)

### `index`

```
        columns = LChYDataGenerato.columns()
        indexes = LChYDataGenerato.index()
        import_file = LChYDataGenerato.import_file()
```

[↑ Back to docs](test_compact_py_docs.md)

### `index_info`

```
            table_obj.compact()
            for index_info in indexes:
                table_obj.create_index(f"idx_{index_info.column_name}", index_i...
```

[↑ Back to docs](test_compact_py_docs.md)

### `indexes`

```
        columns = LChYDataGenerato.columns()
        indexes = LChYDataGenerato.index()
        import_file = LChYDataGenerato.import_file()
```

[↑ Back to docs](test_compact_py_docs.md)

### `infinity`

```
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from common import common_values
```

[↑ Back to docs](test_compact_py_docs.md)

### `infinity_obj`

```
        @decorator
        def part1(infinity_obj):
            db_obj = infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_compact_py_docs.md)

### `infinity_runner`

```
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from common import common_values
```

[↑ Back to docs](test_compact_py_docs.md)

### `infinity_runner_decorator_factory`

```
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from common import common_values
```

[↑ Back to docs](test_compact_py_docs.md)

### `int`

```
        table_name = "test_compact2"
        import_path = "test/data/csv/embedding_int_dim3.csv"
        import_num = 1000
```

[↑ Back to docs](test_compact_py_docs.md)


## J

### `jsonl`

```
            table_obj = db_obj.create_table("test_compact", columns)
            table_obj.import_data(import_file, {"file_type": "jsonl"})
          ...
```

[↑ Back to docs](test_compact_py_docs.md)


## K

### `kill_num`

```
        import_options = None
        kill_num = 1
        file_lines = 3
```

[↑ Back to docs](test_compact_py_docs.md)


## L

### `LChYDataGenerato`

```

        columns = LChYDataGenerato.columns()
        indexes = LChYDataGenerato.index()
```

[↑ Back to docs](test_compact_py_docs.md)

### `len`

```
            assert count_star == import_num * 4
            assert len(table_obj.show_segments()) == 4
            infinity_obj.flush_data()
```

[↑ Back to docs](test_compact_py_docs.md)


## N

### `None`

```
        import_num = 1000
        import_options = None
        kill_num = 1
```

[↑ Back to docs](test_compact_py_docs.md)

### `nonlocal`

```
        def part2(infinity_obj):
            nonlocal import_n
            table_obj = infinity_obj.get_database("default_db").get_table(table_name)
```

[↑ Back to docs](test_compact_py_docs.md)


## O

### `output`

```
            table_obj.import_data(import_file, {"file_type": "jsonl"})
            data_dict, _, _ = table_obj.output(["count(*)"]).to_result()
      ...
```

[↑ Back to docs](test_compact_py_docs.md)


## P

### `part1`

```
        @decorator
        def part1(infinity_obj):
            db_obj = infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_compact_py_docs.md)

### `part2`

```
        @decorator
        def part2(infinity_obj):
            table_obj = infinity_obj.get_database("default_db").get_table("test_compact")
```

[↑ Back to docs](test_compact_py_docs.md)

### `part3`

```
        @decorator1
        def part3(infinity_obj):
            nonlocal import_n
```

[↑ Back to docs](test_compact_py_docs.md)


## R

### `range`

```
            # Background compact is executed regularly
            for i in range(import_num):
                table_obj.import_data(import_path, impo...
```

[↑ Back to docs](test_compact_py_docs.md)

### `regularly`

```

            # Background compact is executed regularly
            for i in range(import_num):
```

[↑ Back to docs](test_compact_py_docs.md)

### `restart_test`

```
    def test_restart_after_compact_and_cleanup(self, infinity_runner: InfinityRunner):
        config = "test/data/config/restart_test/test_compact/1....
```

[↑ Back to docs](test_compact_py_docs.md)

### `restart_util`

```
from common import common_values
from restart_util import *
from infinity.common import ConflictType
```

[↑ Back to docs](test_compact_py_docs.md)


## S

### `self`

```
class TestCompact:
    def test_restart_after_compact_and_cleanup(self, infinity_runner: InfinityRunner):
        config = "test/data/config/restart_t...
```

[↑ Back to docs](test_compact_py_docs.md)

### `show_segments`

```
            assert count_star == import_num * 4
            assert len(table_obj.show_segments()) == 4
            infinity_obj.flush_data()
```

[↑ Back to docs](test_compact_py_docs.md)

### `star`

```
from common import common_values
from restart_util import *
from infinity.common import ConflictType
```

[↑ Back to docs](test_compact_py_docs.md)


## T

### `TEST_LOCAL_HOST`

```
        config = "test/data/config/restart_test/test_compact/1.toml"
        uri = common_values.TEST_LOCAL_HOST
        infinity_runner.clear()
```

[↑ Back to docs](test_compact_py_docs.md)

### `TestCompact`

```

class TestCompact:
    def test_restart_after_compact_and_cleanup(self, infinity_runner: InfinityRunner):
```

[↑ Back to docs](test_compact_py_docs.md)

### `table_name`

```

        table_name = "test_compact1"
        dataset_path = "test/data/csv/enwiki_9.csv"
```

[↑ Back to docs](test_compact_py_docs.md)

### `table_obj`

```
            db_obj.drop_table("test_compact", ConflictType.Ignore)
            table_obj = db_obj.create_table("test_compact", columns)
            ta...
```

[↑ Back to docs](test_compact_py_docs.md)

### `test`

```
class TestCompact:
    def test_restart_after_compact_and_cleanup(self, infinity_runner: InfinityRunner):
        config = "test/data/config/restart_t...
```

[↑ Back to docs](test_compact_py_docs.md)

### `test_compact`

```
    def test_restart_after_compact_and_cleanup(self, infinity_runner: InfinityRunner):
        config = "test/data/config/restart_test/test_compact/1....
```

[↑ Back to docs](test_compact_py_docs.md)

### `test_compact1`

```

        table_name = "test_compact1"
        dataset_path = "test/data/csv/enwiki_9.csv"
```

[↑ Back to docs](test_compact_py_docs.md)

### `test_compact2`

```

        table_name = "test_compact2"
        import_path = "test/data/csv/embedding_int_dim3.csv"
```

[↑ Back to docs](test_compact_py_docs.md)

### `test_compact_restart_repeatedly`

```

    def test_compact_restart_repeatedly(self, infinity_runner: InfinityRunner):
        config1 = "test/data/config/restart_test/test_compact/1.toml"
```

[↑ Back to docs](test_compact_py_docs.md)

### `test_restart_after_compact_and_cleanup`

```
class TestCompact:
    def test_restart_after_compact_and_cleanup(self, infinity_runner: InfinityRunner):
        config = "test/data/config/restart_t...
```

[↑ Back to docs](test_compact_py_docs.md)

### `test_restart_compact_index`

```

    def test_restart_compact_index(self, infinity_runner: InfinityRunner):
        config = "test/data/config/restart_test/test_compact/1.toml"
```

[↑ Back to docs](test_compact_py_docs.md)

### `to_result`

```
            table_obj.import_data(import_file, {"file_type": "jsonl"})
            data_dict, _, _ = table_obj.output(["count(*)"]).to_result()
      ...
```

[↑ Back to docs](test_compact_py_docs.md)

### `toml`

```
    def test_restart_after_compact_and_cleanup(self, infinity_runner: InfinityRunner):
        config = "test/data/config/restart_test/test_compact/1....
```

[↑ Back to docs](test_compact_py_docs.md)

### `type`

```
            table_obj = db_obj.create_table("test_compact", columns)
            table_obj.import_data(import_file, {"file_type": "jsonl"})
          ...
```

[↑ Back to docs](test_compact_py_docs.md)


## U

### `uri`

```
        config = "test/data/config/restart_test/test_compact/1.toml"
        uri = common_values.TEST_LOCAL_HOST
        infinity_runner.clear()
```

[↑ Back to docs](test_compact_py_docs.md)


## V

### `varchar`

```
                {
                    "doctitle": {"type": "varchar"},
                    "docdate": {"type": "varchar"},
```

[↑ Back to docs](test_compact_py_docs.md)

### `vector`

```
                    "col1": {"type": "int"},
                    "col2": {"type": "vector, 3, float"},
                },
```

[↑ Back to docs](test_compact_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
