# Keywords Index: test_memidx.py

**Source:** `python/restart_test/test_memidx.py`
**Total Keywords:** 224

---


## A

### `after`

```

            # new chunk index is generated after optimize for each index
            db1_dir = data_dir + "/db_2"
```

[↑ Back to docs](test_memidx_py_docs.md)

### `again`

```

            # trigger mem index dump again
            table_obj1.insert([{"c1": 4, "c2": [0.2, 0.1, 0.3, 0.4]} for i in range(6)])
```

[↑ Back to docs](test_memidx_py_docs.md)

### `and`

```

            # wait for the dump thread to start and memory index is reset
            time.sleep(5)
```

[↑ Back to docs](test_memidx_py_docs.md)

### `are`

```

            # after checkpoint (during restart) and cleanup, 2 old chunks of each index are removed
            db1_dir = data_dir + "/db_2"
```

[↑ Back to docs](test_memidx_py_docs.md)

### `assert`

```
            )
            assert res.error_code == infinity.ErrorCode.OK

```

[↑ Back to docs](test_memidx_py_docs.md)


## B

### `BLOCK_SIZE`

```
                    index.IndexType.BMP,
                    {"BLOCK_SIZE": "8", "COMPRESS_TYPE": "compress"},
                ),
```

[↑ Back to docs](test_memidx_py_docs.md)

### `BMP`

```
                    "c2",
                    index.IndexType.BMP,
                    {"BLOCK_SIZE": "8", "COMPRESS_TYPE": "compress"},
```

[↑ Back to docs](test_memidx_py_docs.md)

### `before`

```

        # config1 can hold 6 rows of hnsw mem index before dump
        # 1. recover by dumpindex wal & memindex recovery
```

[↑ Back to docs](test_memidx_py_docs.md)

### `bg_task`

```
            )
            infinity_obj.test_command("stuck dump by line bg_task for 3 second")
            table_obj.insert(
```

[↑ Back to docs](test_memidx_py_docs.md)

### `big`

```

            # big enough to trigger dump in part2 memindex recover, but no dump in part1
            table_obj.insert(
```

[↑ Back to docs](test_memidx_py_docs.md)

### `block_size`

```
                        "metric": "l2",
                        "block_size": "1",
                    },
```

[↑ Back to docs](test_memidx_py_docs.md)

### `but`

```
                {"c1": 4, "c2": "this is definitely not a test text"},
                {"c1": 5, "c2": "this is nothing but a test text"},
           ...
```

[↑ Back to docs](test_memidx_py_docs.md)


## C

### `COMPRESS_TYPE`

```
                    index.IndexType.BMP,
                    {"BLOCK_SIZE": "8", "COMPRESS_TYPE": "compress"},
                ),
```

[↑ Back to docs](test_memidx_py_docs.md)

### `ConflictType`

```
import pathlib
from infinity.common import ConflictType, SparseVector
import pytest
```

[↑ Back to docs](test_memidx_py_docs.md)

### `can`

```

        # config1 can hold 6 rows of hnsw mem index before dump
        # 1. recover by dumpindex wal & memindex recovery
```

[↑ Back to docs](test_memidx_py_docs.md)

### `catalog`

```
        data_dir = "/var/infinity/data"
        catalog_dir = "/var/infinity/data/catalog"

```

[↑ Back to docs](test_memidx_py_docs.md)

### `catalog_dir`

```
        data_dir = "/var/infinity/data"
        catalog_dir = "/var/infinity/data/catalog"

```

[↑ Back to docs](test_memidx_py_docs.md)

### `check`

```
            table_obj.insert([{"c1": 6, "c2": [0.3, 0.2, 0.1, 0.4]} for i in range(2)])
            # wait for memindex dump & checkpoint to dump
    ...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `checkpoint`

```
            table_obj.insert([{"c1": 6, "c2": [0.3, 0.2, 0.1, 0.4]} for i in range(2)])
            # wait for memindex dump & checkpoint to dump
    ...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `chunk`

```

            # 2 chunk indexes for each index
            db1_dir = data_dir + "/db_2"
```

[↑ Back to docs](test_memidx_py_docs.md)

### `chunks`

```

            # after checkpoint (during restart) and cleanup, 2 old chunks of each index are removed
            db1_dir = data_dir + "/db_2"
```

[↑ Back to docs](test_memidx_py_docs.md)

### `ckp`

```
            table_obj.insert([{"c1": 6, "c2": [0.3, 0.2, 0.1, 0.4]} for i in range(2)])
            # wait for memindex dump & checkpoint to dump
    ...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `class`

```

class TestMemIdx:
    def test_mem_hnsw(self, infinity_runner: InfinityRunner):
```

[↑ Back to docs](test_memidx_py_docs.md)

### `cleanup`

```
        def part3(infinity_obj):
            infinity_obj.cleanup()

```

[↑ Back to docs](test_memidx_py_docs.md)

### `clear`

```
        uri = common_values.TEST_LOCAL_HOST
        infinity_runner.clear()

```

[↑ Back to docs](test_memidx_py_docs.md)

### `cnt`

```
        data_dir = "/var/infinity/data"
        cnt = 0
        for path in pathlib.Path(data_dir).rglob("*.col"):
```

[↑ Back to docs](test_memidx_py_docs.md)

### `col`

```

    # recover cose hnsw from mmap column
    def test_mem_hnsw_cos(self, infinity_runner: InfinityRunner):
```

[↑ Back to docs](test_memidx_py_docs.md)

### `column`

```

    # recover cose hnsw from mmap column
    def test_mem_hnsw_cos(self, infinity_runner: InfinityRunner):
```

[↑ Back to docs](test_memidx_py_docs.md)

### `common`

```
import infinity
from common import common_values
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
```

[↑ Back to docs](test_memidx_py_docs.md)

### `common_values`

```
import infinity
from common import common_values
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
```

[↑ Back to docs](test_memidx_py_docs.md)

### `compress`

```
                    index.IndexType.BMP,
                    {"BLOCK_SIZE": "8", "COMPRESS_TYPE": "compress"},
                ),
```

[↑ Back to docs](test_memidx_py_docs.md)

### `config`

```
    def test_mem_hnsw(self, infinity_runner: InfinityRunner):
        config1 = "test/data/config/restart_test/test_memidx/1.toml"
        config2 = "...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `config1`

```
    def test_mem_hnsw(self, infinity_runner: InfinityRunner):
        config1 = "test/data/config/restart_test/test_memidx/1.toml"
        config2 = "...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `config2`

```
        config1 = "test/data/config/restart_test/test_memidx/1.toml"
        config2 = "test/data/config/restart_test/test_memidx/2.toml"
        conf...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `config3`

```
        config2 = "test/data/config/restart_test/test_memidx/2.toml"
        config3 = "test/data/config/restart_test/test_memidx/3.toml"
        uri ...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `conflict_type`

```

            infinity_obj.drop_database("db1", conflict_type=ConflictType.Ignore)
            db_obj1 = infinity_obj.create_database("db1")
```

[↑ Back to docs](test_memidx_py_docs.md)

### `cose`

```

    # recover cose hnsw from mmap column
    def test_mem_hnsw_cos(self, infinity_runner: InfinityRunner):
```

[↑ Back to docs](test_memidx_py_docs.md)

### `cosine`

```
                        "ef_construction": "20",
                        "metric": "cosine",
                        "block_size": "1",
```

[↑ Back to docs](test_memidx_py_docs.md)

### `count`

```

            data_dict, data_type_dict, _ = table_obj.output(["count(*)"]).to_result()
            # print(data_dict)
```

[↑ Back to docs](test_memidx_py_docs.md)

### `create_database`

```
            infinity_obj.drop_database("db1", conflict_type=ConflictType.Ignore)
            db_obj1 = infinity_obj.create_database("db1")
           ...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `create_index`

```
            )
            res = table_obj.create_index(
                "idx1",
```

[↑ Back to docs](test_memidx_py_docs.md)

### `create_table`

```
            db_obj = infinity_obj.get_database("default_db")
            table_obj = db_obj.create_table(
                "test_memidx1",
```

[↑ Back to docs](test_memidx_py_docs.md)


## D

### `data`

```
    def test_mem_hnsw(self, infinity_runner: InfinityRunner):
        config1 = "test/data/config/restart_test/test_memidx/1.toml"
        config2 = "...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `data_dict`

```
            table_obj = db_obj.get_table("test_memidx1")
            data_dict, data_type_dict, _ = (
                table_obj.output(["c1"])
```

[↑ Back to docs](test_memidx_py_docs.md)

### `data_dir`

```

        data_dir = "/var/infinity/data"
        cnt = 0
```

[↑ Back to docs](test_memidx_py_docs.md)

### `data_type_dict`

```
            table_obj = db_obj.get_table("test_memidx1")
            data_dict, data_type_dict, _ = (
                table_obj.output(["c1"])
```

[↑ Back to docs](test_memidx_py_docs.md)

### `db1`

```

            infinity_obj.drop_database("db1", conflict_type=ConflictType.Ignore)
            db_obj1 = infinity_obj.create_database("db1")
```

[↑ Back to docs](test_memidx_py_docs.md)

### `db1_dir`

```
            # 2 chunk indexes for each index
            db1_dir = data_dir + "/db_2"
            idx1_dirs = list(pathlib.Path(db1_dir).rglob(f"*chun...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `db2`

```

            infinity_obj.drop_database("db2", conflict_type=ConflictType.Ignore)
            db_obj2 = infinity_obj.create_database("db2")
```

[↑ Back to docs](test_memidx_py_docs.md)

### `db2_dir`

```
            assert len(idx1_dirs) == 2
            db2_dir = data_dir + "/db_3"
            idx2_dirs = list(pathlib.Path(db2_dir).rglob(f"*chunk*"))
```

[↑ Back to docs](test_memidx_py_docs.md)

### `db_2`

```
            # 2 chunk indexes for each index
            db1_dir = data_dir + "/db_2"
            idx1_dirs = list(pathlib.Path(db1_dir).rglob(f"*chun...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `db_3`

```
            assert len(idx1_dirs) == 2
            db2_dir = data_dir + "/db_3"
            idx2_dirs = list(pathlib.Path(db2_dir).rglob(f"*chunk*"))
```

[↑ Back to docs](test_memidx_py_docs.md)

### `db_obj`

```
        def part1(infinity_obj):
            db_obj = infinity_obj.get_database("default_db")
            table_obj = db_obj.create_table(
```

[↑ Back to docs](test_memidx_py_docs.md)

### `db_obj1`

```
            infinity_obj.drop_database("db1", conflict_type=ConflictType.Ignore)
            db_obj1 = infinity_obj.create_database("db1")
           ...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `db_obj2`

```
            infinity_obj.drop_database("db2", conflict_type=ConflictType.Ignore)
            db_obj2 = infinity_obj.create_database("db2")
           ...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `decorator`

```
from common import common_values
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from infinity import index
```

[↑ Back to docs](test_memidx_py_docs.md)

### `decorator1`

```

        decorator1 = infinity_runner_decorator_factory(config1, uri, infinity_runner)

```

[↑ Back to docs](test_memidx_py_docs.md)

### `decorator2`

```
        # 1. recover by dumpindex wal & memindex recovery
        decorator2 = infinity_runner_decorator_factory(config2, uri, infinity_runner)

```

[↑ Back to docs](test_memidx_py_docs.md)

### `decorator3`

```
        # 2. recover by delta ckp & dumpindex wal & memindex recovery
        decorator3 = infinity_runner_decorator_factory(config3, uri, infinity_ru...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `def`

```
class TestMemIdx:
    def test_mem_hnsw(self, infinity_runner: InfinityRunner):
        config1 = "test/data/config/restart_test/test_memidx/1.toml"
```

[↑ Back to docs](test_memidx_py_docs.md)

### `default_db`

```
        def part1(infinity_obj):
            db_obj = infinity_obj.get_database("default_db")
            table_obj = db_obj.create_table(
```

[↑ Back to docs](test_memidx_py_docs.md)

### `definitely`

```
            table_obj.insert([
                {"c1": 4, "c2": "this is definitely not a test text"},
                {"c1": 5, "c2": "this is nothing...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `delta`

```

        # 2. recover by delta ckp & dumpindex wal & memindex recovery
        decorator3 = infinity_runner_decorator_factory(config3, uri, infinity_r...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `dim`

```
            db_obj.drop_table(table_name, conflict_type=ConflictType.Ignore)
            dim = 100
            table_obj = db_obj.create_table(
```

[↑ Back to docs](test_memidx_py_docs.md)

### `done`

```
                )
            # wait for dump by line done
            # time.sleep(4)
```

[↑ Back to docs](test_memidx_py_docs.md)

### `drop_database`

```

            infinity_obj.drop_database("db1", conflict_type=ConflictType.Ignore)
            db_obj1 = infinity_obj.create_database("db1")
```

[↑ Back to docs](test_memidx_py_docs.md)

### `drop_table`

```

            db_obj.drop_table("test_memidx1")

```

[↑ Back to docs](test_memidx_py_docs.md)

### `dump`

```

            # wait for the dump thread to start and memory index is reset
            time.sleep(5)
```

[↑ Back to docs](test_memidx_py_docs.md)

### `dumpindex`

```
        # config1 can hold 6 rows of hnsw mem index before dump
        # 1. recover by dumpindex wal & memindex recovery
        decorator2 = infinit...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `during`

```

            # after checkpoint (during restart) and cleanup, 2 old chunks of each index are removed
            db1_dir = data_dir + "/db_2"
```

[↑ Back to docs](test_memidx_py_docs.md)


## E

### `ErrorCode`

```
            )
            assert res.error_code == infinity.ErrorCode.OK

```

[↑ Back to docs](test_memidx_py_docs.md)

### `each`

```

            # 2 chunk indexes for each index
            db1_dir = data_dir + "/db_2"
```

[↑ Back to docs](test_memidx_py_docs.md)

### `ef_construction`

```
                        "M": "16",
                        "ef_construction": "20",
                        "metric": "l2",
```

[↑ Back to docs](test_memidx_py_docs.md)

### `encode`

```
                        "block_size": "1",
                        "encode": "lvq",
                    },
```

[↑ Back to docs](test_memidx_py_docs.md)

### `enough`

```

            # big enough to trigger dump in part2 memindex recover, but no dump in part1
            table_obj.insert(
```

[↑ Back to docs](test_memidx_py_docs.md)

### `error_code`

```
            )
            assert res.error_code == infinity.ErrorCode.OK

```

[↑ Back to docs](test_memidx_py_docs.md)

### `exact`

```
            table_obj.insert([
                {"c1": 6, "c2": "this is the exact opposite of a test text"},
            ])
```

[↑ Back to docs](test_memidx_py_docs.md)


## F

### `FullText`

```
                    "c2",
                    index.IndexType.FullText,
                ),
```

[↑ Back to docs](test_memidx_py_docs.md)

### `filter`

```
            data_dict, data_type_dict, _ = (
                table_obj.output(["c1"]).filter("c2 >= 8192").to_result()
            )
```

[↑ Back to docs](test_memidx_py_docs.md)

### `float`

```
                "test_memidx1",
                {"c1": {"type": "int"}, "c2": {"type": "vector,4,float"}},
            )
```

[↑ Back to docs](test_memidx_py_docs.md)

### `flush_data`

```
            # dump by line submit here
            infinity_obj.flush_data()
            for i in range(100):
```

[↑ Back to docs](test_memidx_py_docs.md)

### `for`

```

            table_obj.insert([{"c1": 2, "c2": [0.1, 0.2, 0.3, -0.2]} for i in range(5)])
            table_obj.insert([{"c1": 4, "c2": [0.2, 0.1, 0.3...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `from`

```
import infinity
from common import common_values
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
```

[↑ Back to docs](test_memidx_py_docs.md)

### `fulltext`

```

        # config1 can hold 2 rows of identical fulltext mem index before dump
        # 1. recover by dumpindex wal & memindex recovery
```

[↑ Back to docs](test_memidx_py_docs.md)


## G

### `generated`

```

            # new chunk index is generated after optimize for each index
            db1_dir = data_dir + "/db_2"
```

[↑ Back to docs](test_memidx_py_docs.md)

### `get_database`

```
        def part1(infinity_obj):
            db_obj = infinity_obj.get_database("default_db")
            table_obj = db_obj.create_table(
```

[↑ Back to docs](test_memidx_py_docs.md)

### `get_table`

```
            db_obj = infinity_obj.get_database("default_db")
            table_obj = db_obj.get_table("test_memidx1")
            data_dict, data_type...
```

[↑ Back to docs](test_memidx_py_docs.md)


## H

### `Hnsw`

```
                    "c2",
                    index.IndexType.Hnsw,
                    {
```

[↑ Back to docs](test_memidx_py_docs.md)

### `hello`

```
            table_obj.insert(
                [{"c1": 1, "c2": "hello world. hello world. hello world."}]
            )
```

[↑ Back to docs](test_memidx_py_docs.md)

### `here`

```
            )
            # dump by line submit here
            infinity_obj.flush_data()
```

[↑ Back to docs](test_memidx_py_docs.md)

### `hnsw`

```
class TestMemIdx:
    def test_mem_hnsw(self, infinity_runner: InfinityRunner):
        config1 = "test/data/config/restart_test/test_memidx/1.toml"
```

[↑ Back to docs](test_memidx_py_docs.md)

### `hold`

```

        # config1 can hold 6 rows of hnsw mem index before dump
        # 1. recover by dumpindex wal & memindex recovery
```

[↑ Back to docs](test_memidx_py_docs.md)


## I

### `IVF`

```
                    "c2",
                    index.IndexType.IVF,
                    {
```

[↑ Back to docs](test_memidx_py_docs.md)

### `Ignore`

```

            infinity_obj.drop_database("db1", conflict_type=ConflictType.Ignore)
            db_obj1 = infinity_obj.create_database("db1")
```

[↑ Back to docs](test_memidx_py_docs.md)

### `IndexInfo`

```
                "idx1",
                index.IndexInfo(
                    "c2",
```

[↑ Back to docs](test_memidx_py_docs.md)

### `IndexType`

```
                    "c2",
                    index.IndexType.Hnsw,
                    {
```

[↑ Back to docs](test_memidx_py_docs.md)

### `InfinityRunner`

```
from common import common_values
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from infinity import index
```

[↑ Back to docs](test_memidx_py_docs.md)

### `identical`

```

        # config1 can hold 2 rows of identical fulltext mem index before dump
        # 1. recover by dumpindex wal & memindex recovery
```

[↑ Back to docs](test_memidx_py_docs.md)

### `idx1`

```
            table_obj = db_obj.create_table(
                "test_memidx1",
                {"c1": {"type": "int"}, "c2": {"type": "vector,4,float"}}...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `idx1_dirs`

```
            db1_dir = data_dir + "/db_2"
            idx1_dirs = list(pathlib.Path(db1_dir).rglob(f"*chunk*"))
            assert len(idx1_dirs) == 2
```

[↑ Back to docs](test_memidx_py_docs.md)

### `idx1_name`

```
        data_dir = "/var/infinity/data"
        idx1_name = "index1"
        idx2_name = "index2"
```

[↑ Back to docs](test_memidx_py_docs.md)

### `idx2`

```
        idx1_name = "index1"
        idx2_name = "index2"

```

[↑ Back to docs](test_memidx_py_docs.md)

### `idx2_dirs`

```
            db2_dir = data_dir + "/db_3"
            idx2_dirs = list(pathlib.Path(db2_dir).rglob(f"*chunk*"))
            assert len(idx2_dirs) == 2
```

[↑ Back to docs](test_memidx_py_docs.md)

### `idx2_name`

```
        idx1_name = "index1"
        idx2_name = "index2"

```

[↑ Back to docs](test_memidx_py_docs.md)

### `import`

```
import infinity
from common import common_values
```

[↑ Back to docs](test_memidx_py_docs.md)

### `indeed`

```
            table_obj.insert([
                {"c1": 3, "c2": "this is indeed a test text"},
            ])
```

[↑ Back to docs](test_memidx_py_docs.md)

### `index`

```
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from infinity import index
import time
```

[↑ Back to docs](test_memidx_py_docs.md)

### `index1`

```
        data_dir = "/var/infinity/data"
        idx1_name = "index1"
        idx2_name = "index2"
```

[↑ Back to docs](test_memidx_py_docs.md)

### `index2`

```
        idx1_name = "index1"
        idx2_name = "index2"

```

[↑ Back to docs](test_memidx_py_docs.md)

### `indexes`

```

            # 2 chunk indexes for each index
            db1_dir = data_dir + "/db_2"
```

[↑ Back to docs](test_memidx_py_docs.md)

### `indices`

```
        test_data = [
            {"c1": 1, "c2": SparseVector(indices=[0, 10, 20, 30, 40, 50, 60, 70, 80, 90],
                                      ...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `infinity`

```
import infinity
from common import common_values
```

[↑ Back to docs](test_memidx_py_docs.md)

### `infinity_obj`

```
        @decorator1
        def part1(infinity_obj):
            db_obj = infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_memidx_py_docs.md)

### `infinity_runner`

```
from common import common_values
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from infinity import index
```

[↑ Back to docs](test_memidx_py_docs.md)

### `infinity_runner_decorator_factory`

```
from common import common_values
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from infinity import index
```

[↑ Back to docs](test_memidx_py_docs.md)

### `insert`

```

            table_obj.insert([{"c1": 2, "c2": [0.1, 0.2, 0.3, -0.2]} for i in range(5)])
            table_obj.insert([{"c1": 4, "c2": [0.2, 0.1, 0.3...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `insert_n`

```

            insert_n = 8192 * 3
            for i in range(insert_n):
```

[↑ Back to docs](test_memidx_py_docs.md)

### `int`

```
                "test_memidx1",
                {"c1": {"type": "int"}, "c2": {"type": "vector,4,float"}},
            )
```

[↑ Back to docs](test_memidx_py_docs.md)

### `ivf`

```

    def test_mem_ivf(self, infinity_runner: InfinityRunner):
        config1 = "test/data/config/restart_test/test_memidx/1.toml"
```

[↑ Back to docs](test_memidx_py_docs.md)


## L

### `len`

```
            idx1_dirs = list(pathlib.Path(db1_dir).rglob(f"*chunk*"))
            assert len(idx1_dirs) == 2
            db2_dir = data_dir + "/db_3"
```

[↑ Back to docs](test_memidx_py_docs.md)

### `line`

```
            table_obj.insert([{"c1": 2, "c2": [0.1, 0.2, 0.3, -0.2]} for i in range(row_n)])
            # wait for 1024 lines to dump
            tim...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `lines`

```
            table_obj.insert([{"c1": 2, "c2": [0.1, 0.2, 0.3, -0.2]} for i in range(row_n)])
            # wait for 1024 lines to dump
            tim...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `list`

```
            db1_dir = data_dir + "/db_2"
            idx1_dirs = list(pathlib.Path(db1_dir).rglob(f"*chunk*"))
            assert len(idx1_dirs) == 2
```

[↑ Back to docs](test_memidx_py_docs.md)

### `lvq`

```
                        "block_size": "1",
                        "encode": "lvq",
                    },
```

[↑ Back to docs](test_memidx_py_docs.md)


## M

### `match_dense`

```
                table_obj.output(["c1"])
                .match_dense("c2", [0.3, 0.3, 0.2, 0.2], "float", "l2", 6)
                .to_result()
```

[↑ Back to docs](test_memidx_py_docs.md)

### `match_sparse`

```
                table_obj.output(["c1"])
                .match_sparse("c2", query_vector, "ip", 8)
                .to_result()
```

[↑ Back to docs](test_memidx_py_docs.md)

### `match_text`

```
                table_obj.output(["c1"])
                .match_text('c2', 'test text', 3)
                .to_result()
```

[↑ Back to docs](test_memidx_py_docs.md)

### `mem`

```
class TestMemIdx:
    def test_mem_hnsw(self, infinity_runner: InfinityRunner):
        config1 = "test/data/config/restart_test/test_memidx/1.toml"
```

[↑ Back to docs](test_memidx_py_docs.md)

### `memidx`

```
    def test_mem_hnsw(self, infinity_runner: InfinityRunner):
        config1 = "test/data/config/restart_test/test_memidx/1.toml"
        config2 = "...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `memindex`

```
        # config1 can hold 6 rows of hnsw mem index before dump
        # 1. recover by dumpindex wal & memindex recovery
        decorator2 = infinit...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `memory`

```

            # wait for the dump thread to start and memory index is reset
            time.sleep(5)
```

[↑ Back to docs](test_memidx_py_docs.md)

### `metric`

```
                        "ef_construction": "20",
                        "metric": "l2",
                        "block_size": "1",
```

[↑ Back to docs](test_memidx_py_docs.md)

### `mmap`

```

    # recover cose hnsw from mmap column
    def test_mem_hnsw_cos(self, infinity_runner: InfinityRunner):
```

[↑ Back to docs](test_memidx_py_docs.md)


## N

### `new`

```

            # new chunk index is generated after optimize for each index
            db1_dir = data_dir + "/db_2"
```

[↑ Back to docs](test_memidx_py_docs.md)

### `not`

```
    def test_mem_hnsw_cos(self, infinity_runner: InfinityRunner):
        # 100M quota in 7.toml not dump index when insert 1024 rows
        row_n = ...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `nothing`

```
                {"c1": 4, "c2": "this is definitely not a test text"},
                {"c1": 5, "c2": "this is nothing but a test text"},
           ...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `nprobe`

```
                table_obj.output(["c1"])
                .match_dense("c2", [0.3, 0.3, 0.2, 0.2], "float", "l2", 6, {"nprobe": "100"})
               ...
```

[↑ Back to docs](test_memidx_py_docs.md)


## O

### `old`

```

        # config1 can hold 6 rows of hnsw mem index before dump
        # 1. recover by dumpindex wal & memindex recovery
```

[↑ Back to docs](test_memidx_py_docs.md)

### `opposite`

```
            table_obj.insert([
                {"c1": 6, "c2": "this is the exact opposite of a test text"},
            ])
```

[↑ Back to docs](test_memidx_py_docs.md)

### `optimize`

```
            check()
            table_obj.optimize()
            check()
```

[↑ Back to docs](test_memidx_py_docs.md)

### `output`

```
            data_dict, data_type_dict, _ = (
                table_obj.output(["c1"])
                .match_dense("c2", [0.3, 0.3, 0.2, 0.2], "float"...
```

[↑ Back to docs](test_memidx_py_docs.md)


## P

### `Path`

```
        cnt = 0
        for path in pathlib.Path(data_dir).rglob("*.col"):
            print(path)
```

[↑ Back to docs](test_memidx_py_docs.md)

### `params`

```
        def part1(infinity_obj):
            params = {
                "M": "16",
```

[↑ Back to docs](test_memidx_py_docs.md)

### `part1`

```
        @decorator1
        def part1(infinity_obj):
            db_obj = infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_memidx_py_docs.md)

### `part2`

```
        @decorator2
        def part2(infinity_obj):
            time.sleep(5)
```

[↑ Back to docs](test_memidx_py_docs.md)

### `part3`

```
        @decorator3
        def part3(infinity_obj):
            time.sleep(5)
```

[↑ Back to docs](test_memidx_py_docs.md)

### `path`

```
import time
import pathlib
from infinity.common import ConflictType, SparseVector
```

[↑ Back to docs](test_memidx_py_docs.md)

### `pathlib`

```
import time
import pathlib
from infinity.common import ConflictType, SparseVector
```

[↑ Back to docs](test_memidx_py_docs.md)

### `print`

```
            )
            # print(data_dict["c1"])
            assert data_dict["c1"] == [4, 4, 4, 4, 4, 2]
```

[↑ Back to docs](test_memidx_py_docs.md)

### `pytest`

```
from infinity.common import ConflictType, SparseVector
import pytest

```

[↑ Back to docs](test_memidx_py_docs.md)


## Q

### `query_vector`

```
        ]
        query_vector = SparseVector(indices=[0, 20, 80], values=[1.0, 2.0, 3.0])

```

[↑ Back to docs](test_memidx_py_docs.md)

### `quota`

```
    def test_mem_hnsw_cos(self, infinity_runner: InfinityRunner):
        # 100M quota in 7.toml not dump index when insert 1024 rows
        row_n = ...
```

[↑ Back to docs](test_memidx_py_docs.md)


## R

### `range`

```

            table_obj.insert([{"c1": 2, "c2": [0.1, 0.2, 0.3, -0.2]} for i in range(5)])
            table_obj.insert([{"c1": 4, "c2": [0.2, 0.1, 0.3...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `record`

```
            table_obj.insert([{"c1": 2, "c2": [0.1, 0.2, 0.3, -0.2]} for i in range(51)])
            # trigger the dump by 52th record
            ta...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `recover`

```
        # config1 can hold 6 rows of hnsw mem index before dump
        # 1. recover by dumpindex wal & memindex recovery
        decorator2 = infinit...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `recovery`

```
        # config1 can hold 6 rows of hnsw mem index before dump
        # 1. recover by dumpindex wal & memindex recovery
        decorator2 = infinit...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `removed`

```

            # after checkpoint (during restart) and cleanup, 2 old chunks of each index are removed
            db1_dir = data_dir + "/db_2"
```

[↑ Back to docs](test_memidx_py_docs.md)

### `res`

```
    def test_mem_hnsw(self, infinity_runner: InfinityRunner):
        config1 = "test/data/config/restart_test/test_memidx/1.toml"
        config2 = "...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `reset`

```

            # wait for the dump thread to start and memory index is reset
            time.sleep(5)
```

[↑ Back to docs](test_memidx_py_docs.md)

### `restart`

```
    def test_mem_hnsw(self, infinity_runner: InfinityRunner):
        config1 = "test/data/config/restart_test/test_memidx/1.toml"
        config2 = "...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `restart_test`

```
    def test_mem_hnsw(self, infinity_runner: InfinityRunner):
        config1 = "test/data/config/restart_test/test_memidx/1.toml"
        config2 = "...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `return`

```
            print("Warning: memidx dump not triggered. skip this test")
            return

```

[↑ Back to docs](test_memidx_py_docs.md)

### `rglob`

```
        cnt = 0
        for path in pathlib.Path(data_dir).rglob("*.col"):
            print(path)
```

[↑ Back to docs](test_memidx_py_docs.md)

### `row_n`

```
        # 100M quota in 7.toml not dump index when insert 1024 rows
        row_n = 1024
        config1 = "test/data/config/restart_test/test_memidx/...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `rows`

```

        # config1 can hold 6 rows of hnsw mem index before dump
        # 1. recover by dumpindex wal & memindex recovery
```

[↑ Back to docs](test_memidx_py_docs.md)


## S

### `Secondary`

```
            table_obj.create_index(
                "idx1", index.IndexInfo("c2", index.IndexType.Secondary)
            )
```

[↑ Back to docs](test_memidx_py_docs.md)

### `SparseVector`

```
import pathlib
from infinity.common import ConflictType, SparseVector
import pytest
```

[↑ Back to docs](test_memidx_py_docs.md)

### `second`

```
            )
            infinity_obj.test_command("stuck dump by line bg_task for 3 second")
            table_obj.insert(
```

[↑ Back to docs](test_memidx_py_docs.md)

### `self`

```
class TestMemIdx:
    def test_mem_hnsw(self, infinity_runner: InfinityRunner):
        config1 = "test/data/config/restart_test/test_memidx/1.toml"
```

[↑ Back to docs](test_memidx_py_docs.md)

### `skip`

```
        if cnt != 2:
            print("Warning: memidx dump not triggered. skip this test")
            return
```

[↑ Back to docs](test_memidx_py_docs.md)

### `sleep`

```
            # wait for the dump thread to start and memory index is reset
            time.sleep(5)

```

[↑ Back to docs](test_memidx_py_docs.md)

### `sparse`

```
                "test_mem_bmp",
                {"c1": {"type": "int"}, "c2": {"type": "sparse,100,float,int"}},
            )
```

[↑ Back to docs](test_memidx_py_docs.md)

### `star`

```
    def test_mem_hnsw(self, infinity_runner: InfinityRunner):
        config1 = "test/data/config/restart_test/test_memidx/1.toml"
        config2 = "...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `start`

```
    def test_mem_hnsw(self, infinity_runner: InfinityRunner):
        config1 = "test/data/config/restart_test/test_memidx/1.toml"
        config2 = "...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `stuck`

```
            )
            infinity_obj.test_command("stuck dump by line bg_task for 3 second")
            table_obj.insert(
```

[↑ Back to docs](test_memidx_py_docs.md)

### `submit`

```
            )
            # dump by line submit here
            infinity_obj.flush_data()
```

[↑ Back to docs](test_memidx_py_docs.md)


## T

### `TEST_LOCAL_HOST`

```
        config3 = "test/data/config/restart_test/test_memidx/3.toml"
        uri = common_values.TEST_LOCAL_HOST
        infinity_runner.clear()
```

[↑ Back to docs](test_memidx_py_docs.md)

### `TestMemIdx`

```

class TestMemIdx:
    def test_mem_hnsw(self, infinity_runner: InfinityRunner):
```

[↑ Back to docs](test_memidx_py_docs.md)

### `table_name`

```

        table_name = "test_memidx3"

```

[↑ Back to docs](test_memidx_py_docs.md)

### `table_obj`

```
            db_obj = infinity_obj.get_database("default_db")
            table_obj = db_obj.create_table(
                "test_memidx1",
```

[↑ Back to docs](test_memidx_py_docs.md)

### `table_obj1`

```
            db_obj1 = infinity_obj.create_database("db1")
            table_obj1 = db_obj1.create_table(
                "test_memidx1",
```

[↑ Back to docs](test_memidx_py_docs.md)

### `table_obj2`

```
            db_obj2 = infinity_obj.create_database("db2")
            table_obj2 = db_obj2.create_table(
                "test_memidx2",
```

[↑ Back to docs](test_memidx_py_docs.md)

### `task`

```
        def part2(infinity_obj):
            time.sleep(1)  # wait dump task triggered

```

[↑ Back to docs](test_memidx_py_docs.md)

### `test`

```
from infinity.common import ConflictType, SparseVector
import pytest

```

[↑ Back to docs](test_memidx_py_docs.md)

### `test_command`

```
            )
            infinity_obj.test_command("stuck dump by line bg_task for 3 second")
            table_obj.insert(
```

[↑ Back to docs](test_memidx_py_docs.md)

### `test_data`

```

        test_data = [
            {"c1": 1, "c2": SparseVector(indices=[0, 10, 20, 30, 40, 50, 60, 70, 80, 90],
```

[↑ Back to docs](test_memidx_py_docs.md)

### `test_mem_bmp`

```

    def test_mem_bmp(self, infinity_runner: InfinityRunner):
        config1 = "test/data/config/restart_test/test_memidx/1.toml"
```

[↑ Back to docs](test_memidx_py_docs.md)

### `test_mem_hnsw`

```
class TestMemIdx:
    def test_mem_hnsw(self, infinity_runner: InfinityRunner):
        config1 = "test/data/config/restart_test/test_memidx/1.toml"
```

[↑ Back to docs](test_memidx_py_docs.md)

### `test_mem_hnsw_cos`

```
    # recover cose hnsw from mmap column
    def test_mem_hnsw_cos(self, infinity_runner: InfinityRunner):
        # 100M quota in 7.toml not dump ind...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `test_mem_indexer`

```

    def test_mem_indexer(self, infinity_runner: InfinityRunner):
        config1 = "test/data/config/restart_test/test_memidx/1.toml"
```

[↑ Back to docs](test_memidx_py_docs.md)

### `test_mem_ivf`

```

    def test_mem_ivf(self, infinity_runner: InfinityRunner):
        config1 = "test/data/config/restart_test/test_memidx/1.toml"
```

[↑ Back to docs](test_memidx_py_docs.md)

### `test_memidx`

```
    def test_mem_hnsw(self, infinity_runner: InfinityRunner):
        config1 = "test/data/config/restart_test/test_memidx/1.toml"
        config2 = "...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `test_memidx1`

```
            table_obj = db_obj.create_table(
                "test_memidx1",
                {"c1": {"type": "int"}, "c2": {"type": "vector,4,float"}}...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `test_memidx2`

```
            table_obj2 = db_obj2.create_table(
                "test_memidx2",
                {"c1": {"type": "int"}, "c2": {"type": "vector,4,float"...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `test_memidx3`

```

        table_name = "test_memidx3"

```

[↑ Back to docs](test_memidx_py_docs.md)

### `test_memidx4`

```

        table_name = "test_memidx4"

```

[↑ Back to docs](test_memidx_py_docs.md)

### `test_memidx5`

```
            table_obj = db_obj.create_table(
                "test_memidx5",
                {"c1": {"type": "int"}, "c2": {"type": "varchar"}},
```

[↑ Back to docs](test_memidx_py_docs.md)

### `test_memidx_recover2`

```

    def test_memidx_recover2(self, infinity_runner: InfinityRunner):
        infinity_runner.clear()
```

[↑ Back to docs](test_memidx_py_docs.md)

### `test_optimize_empty_index`

```

    def test_optimize_empty_index(self, infinity_runner: InfinityRunner):
        infinity_runner.clear()
```

[↑ Back to docs](test_memidx_py_docs.md)

### `test_optimize_from_different_database`

```

    def test_optimize_from_different_database(self, infinity_runner: InfinityRunner):
        infinity_runner.clear()
```

[↑ Back to docs](test_memidx_py_docs.md)

### `test_recover_memindex_with_dump`

```

    def test_recover_memindex_with_dump(self, infinity_runner: InfinityRunner):
        infinity_runner.clear()
```

[↑ Back to docs](test_memidx_py_docs.md)

### `test_tmp`

```

    def test_tmp(self, infinity_runner: InfinityRunner):
        infinity_runner.clear()
```

[↑ Back to docs](test_memidx_py_docs.md)

### `text`

```
            table_obj.insert([
                {"c1": 1, "c2": "this is a test text"},
                {"c1": 2, "c2": "this is not a test text"},
```

[↑ Back to docs](test_memidx_py_docs.md)

### `the`

```

            # wait for the dump thread to start and memory index is reset
            time.sleep(5)
```

[↑ Back to docs](test_memidx_py_docs.md)

### `this`

```
        if cnt != 2:
            print("Warning: memidx dump not triggered. skip this test")
            return
```

[↑ Back to docs](test_memidx_py_docs.md)

### `thread`

```

            # wait for the dump thread to start and memory index is reset
            time.sleep(5)
```

[↑ Back to docs](test_memidx_py_docs.md)

### `time`

```
from infinity import index
import time
import pathlib
```

[↑ Back to docs](test_memidx_py_docs.md)

### `to_result`

```
                .match_dense("c2", [0.3, 0.3, 0.2, 0.2], "float", "l2", 6)
                .to_result()
            )
```

[↑ Back to docs](test_memidx_py_docs.md)

### `toml`

```
    def test_mem_hnsw(self, infinity_runner: InfinityRunner):
        config1 = "test/data/config/restart_test/test_memidx/1.toml"
        config2 = "...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `trigger`

```
        if cnt != 2:
            print("Warning: memidx dump not triggered. skip this test")
            return
```

[↑ Back to docs](test_memidx_py_docs.md)

### `triggered`

```
        if cnt != 2:
            print("Warning: memidx dump not triggered. skip this test")
            return
```

[↑ Back to docs](test_memidx_py_docs.md)

### `type`

```
                "test_memidx1",
                {"c1": {"type": "int"}, "c2": {"type": "vector,4,float"}},
            )
```

[↑ Back to docs](test_memidx_py_docs.md)


## U

### `uri`

```
        config3 = "test/data/config/restart_test/test_memidx/3.toml"
        uri = common_values.TEST_LOCAL_HOST
        infinity_runner.clear()
```

[↑ Back to docs](test_memidx_py_docs.md)


## V

### `values`

```
import infinity
from common import common_values
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
```

[↑ Back to docs](test_memidx_py_docs.md)

### `var`

```

        data_dir = "/var/infinity/data"
        cnt = 0
```

[↑ Back to docs](test_memidx_py_docs.md)

### `varchar`

```
                "test_mem_indexer",
                {"c1": {"type": "int"}, "c2": {"type": "varchar"}},
            )
```

[↑ Back to docs](test_memidx_py_docs.md)

### `vector`

```
                "test_memidx1",
                {"c1": {"type": "int"}, "c2": {"type": "vector,4,float"}},
            )
```

[↑ Back to docs](test_memidx_py_docs.md)


## W

### `Warning`

```
        if cnt != 2:
            print("Warning: memidx dump not triggered. skip this test")
            return
```

[↑ Back to docs](test_memidx_py_docs.md)

### `wait`

```

            # wait for the dump thread to start and memory index is reset
            time.sleep(5)
```

[↑ Back to docs](test_memidx_py_docs.md)

### `wal`

```
        # config1 can hold 6 rows of hnsw mem index before dump
        # 1. recover by dumpindex wal & memindex recovery
        decorator2 = infinit...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `what`

```
            table_obj.insert([
                {"c1": 7, "c2": "what is this?"},
                {"c1": 8, "c2": "this is what?"},
```

[↑ Back to docs](test_memidx_py_docs.md)

### `when`

```
    def test_mem_hnsw_cos(self, infinity_runner: InfinityRunner):
        # 100M quota in 7.toml not dump index when insert 1024 rows
        row_n = ...
```

[↑ Back to docs](test_memidx_py_docs.md)

### `world`

```
            table_obj.insert(
                [{"c1": 1, "c2": "hello world. hello world. hello world."}]
            )
```

[↑ Back to docs](test_memidx_py_docs.md)


## Y

### `you`

```
                {"c1": 10, "c2": "what a this?"},
                {"c1": 11, "c2": "this is you!"},
            ])
```

[↑ Back to docs](test_memidx_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
