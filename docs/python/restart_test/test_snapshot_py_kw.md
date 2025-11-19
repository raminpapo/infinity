# Keywords Index: test_snapshot.py

**Source:** `python/restart_test/test_snapshot.py`
**Total Keywords:** 300

---


## A

### `Add`

```
            
            # Add more data after snapshot
            table_obj.insert([
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `Another`

```

        # Phase 3: Another restart to verify snapshot persistence
        decorator3 = infinity_runner_decorator_factory(config3, uri, infinity_runne...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `Available`

```
                snapshot_names = [s.name for s in snapshots_res.snapshots]
                print(f"Available snapshots: {snapshot_names}")
           ...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `across`

```
    def test_snapshot_basic_restart(self, infinity_runner: InfinityRunner):
        """Test basic snapshot creation and restoration across restarts"""...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `after`

```
            
            # Add more data after snapshot
            table_obj.insert([
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `all`

```
                return f(infinity_obj, *args, **kwargs)
            finally:
                # Don't try to disconnect since the process might be kill...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `amount`

```
    def test_snapshot_large_data(self, infinity_runner: InfinityRunner):
        """Test snapshot with large amount of data"""
        config1 = "test...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `and`

```
    def test_snapshot_basic_restart(self, infinity_runner: InfinityRunner):
        """Test basic snapshot creation and restoration across restarts"""...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `append`

```
                    vector = [float(j) / 100.0 for j in range(128)]
                    data.append({
                        "c1": row_id,
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `args`

```
    def decorator(f):
        def wrapper(*args, **kwargs):
            infinity_runner.init(config_path)
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `assert`

```
            )
            assert res.error_code == infinity.ErrorCode.OK
            
```

[↑ Back to docs](test_snapshot_py_docs.md)


## B

### `BLOCK_SIZE`

```
            table_obj.create_index("idx_bmp", index.IndexInfo("c4", index.IndexType.BMP, {
                "BLOCK_SIZE": "8", "COMPRESS_TYPE": "compre...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `BMP`

```
            }))
            table_obj.create_index("idx_bmp", index.IndexInfo("c4", index.IndexType.BMP, {
                "BLOCK_SIZE": "8", "COMPRES...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `basic`

```
class TestSnapshot:
    def test_snapshot_basic_restart(self, infinity_runner: InfinityRunner):
        """Test basic snapshot creation and restoratio...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `batch`

```
            # Insert large amount of data
            batch_size = 1000
            for batch in range(10):  # 10,000 rows total
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `batch_size`

```
            # Insert large amount of data
            batch_size = 1000
            for batch in range(10):  # 10,000 rows total
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `bit`

```
            
            # Wait a bit for snapshot to start, then kill the process
            time.sleep(0.5)
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `block_size`

```
            table_obj.create_index("idx_hnsw", index.IndexInfo("c3", index.IndexType.Hnsw, {
                "M": "16", "ef_construction": "20", "metr...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `break`

```
                        print(f"Insert error: {e}")
                        break
            
```

[↑ Back to docs](test_snapshot_py_docs.md)


## C

### `COMPRESS_TYPE`

```
            table_obj.create_index("idx_bmp", index.IndexInfo("c4", index.IndexType.BMP, {
                "BLOCK_SIZE": "8", "COMPRESS_TYPE": "compre...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `Check`

```
            
            # Check if snapshot was created successfully
            snapshots_res = infinity_obj.list_snapshots()
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `Clean`

```
            
            # Clean up
            infinity_obj.drop_snapshot("snapshot1")
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `ConflictType`

```
import pathlib
from infinity.common import ConflictType, SparseVector
import pytest
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `Create`

```
            
            # Create index
            res = table_obj.create_index(
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `Creating`

```
            # Create snapshot
            print("Creating snapshot...")
            res = db_obj.create_table_snapshot("large_snap", "test_snapshot_la...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `check`

```

        # Phase 2: Restart and check what happened
        decorator2 = infinity_runner_decorator_factory(config2, uri, infinity_runner)
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `class`

```

class TestSnapshot:
    def test_snapshot_basic_restart(self, infinity_runner: InfinityRunner):
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `clean`

```
                # Don't try to disconnect since the process might be killed
                # Just clean up the process
                try:
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `clear`

```
        uri = common_values.TEST_LOCAL_HOST
        infinity_runner.clear()

```

[↑ Back to docs](test_snapshot_py_docs.md)

### `common`

```
import infinity
from common import common_values
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `common_values`

```
import infinity
from common import common_values
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `complete`

```
            
            # Wait for operations to complete
            time.sleep(2)
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `completed`

```
            import threading
            snapshot_completed = False
            snapshot_error = None
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `compress`

```
            table_obj.create_index("idx_bmp", index.IndexInfo("c4", index.IndexType.BMP, {
                "BLOCK_SIZE": "8", "COMPRESS_TYPE": "compre...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `concurrent`

```
    def test_snapshot_during_operations(self, infinity_runner: InfinityRunner):
        """Test snapshot creation during concurrent operations"""
    ...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `concurrent_data_`

```
                            "c1": i,
                            "c2": f"concurrent_data_{i}",
                            "c3": [float(i)/10, float(i...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `concurrent_snap`

```
                try:
                    res = db_obj.create_table_snapshot("concurrent_snap", "test_snapshot_concurrent")
                    print(f...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `conditions`

```
    def test_snapshot_error_recovery(self, infinity_runner: InfinityRunner):
        """Test snapshot operations during error conditions"""
        co...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `config`

```
def infinity_runner_decorator_factory_interrupted(
        config_path: str | None,
        uri: str,
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `config1`

```
        """Test basic snapshot creation and restoration across restarts"""
        config1 = "test/data/config/restart_test/test_snapshot/1.toml"
    ...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `config2`

```
        config1 = "test/data/config/restart_test/test_snapshot/1.toml"
        config2 = "test/data/config/restart_test/test_snapshot/2.toml"
        ...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `config3`

```
        config2 = "test/data/config/restart_test/test_snapshot/2.toml"
        config3 = "test/data/config/restart_test/test_snapshot/3.toml"
        ...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `config_path`

```
def infinity_runner_decorator_factory_interrupted(
        config_path: str | None,
        uri: str,
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `connect`

```
            infinity_runner.init(config_path)
            infinity_obj = infinity_runner.connect(uri)
            try:
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `constraints`

```
                {
                    "c1": {"type": "int", "constraints": ["primary key"]},
                    "c2": {"type": "varchar"},
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `correct`

```
            
            # Verify restored data is correct
            data_dict, _, _ = table_obj.output(["c1", "c2", "c3"]).to_result()
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `count`

```
            # Verify original table has all data (3 original + 2 new)
            data_dict, _, _ = table_obj.output(["count(*)"]).to_result()
       ...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `create`

```
            db_obj = infinity_obj.get_database("default_db")
            table_obj = db_obj.create_table(
                "test_snapshot1",
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `create_index`

```
            # Create index
            res = table_obj.create_index(
                "idx1",
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `create_snapshot`

```
            
            def create_snapshot():
                nonlocal snapshot_completed, snapshot_error
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `create_table`

```
            db_obj = infinity_obj.get_database("default_db")
            table_obj = db_obj.create_table(
                "test_snapshot1",
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `create_table_snapshot`

```
            # Create snapshot
            res = db_obj.create_table_snapshot("snapshot1", "test_snapshot1")
            assert res.error_code == infin...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `created`

```
            
            # Check if snapshot was created successfully
            snapshots_res = infinity_obj.list_snapshots()
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `creation`

```
    def test_snapshot_basic_restart(self, infinity_runner: InfinityRunner):
        """Test basic snapshot creation and restoration across restarts"""...
```

[↑ Back to docs](test_snapshot_py_docs.md)


## D

### `Don`

```
            finally:
                # Don't try to disconnect since the process might be killed
                # Just clean up the process
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `Drop`

```
            
            # Drop original table
            db_obj.drop_table("test_snapshot1", ConflictType.Error)
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `Duplicate`

```
                # Should not reach here
                assert False, "Duplicate snapshot creation should fail"
            except Exception as e:
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `data`

```
        """Test basic snapshot creation and restoration across restarts"""
        config1 = "test/data/config/restart_test/test_snapshot/1.toml"
    ...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `data_1`

```
            table_obj.insert([
                {"c1": 1, "c2": "data_1", "c3": [0.1, 0.2, 0.3, 0.4]},
                {"c1": 2, "c2": "data_2", "c3": ...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `data_2`

```
                {"c1": 1, "c2": "data_1", "c3": [0.1, 0.2, 0.3, 0.4]},
                {"c1": 2, "c2": "data_2", "c3": [0.2, 0.3, 0.4, 0.5]}
         ...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `data_3`

```
                {"c1": 2, "c2": "data_2", "c3": 2.2},
                {"c1": 3, "c2": "data_3", "c3": 3.3}
            ])
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `data_dict`

```
            # Verify original table has all data (3 original + 2 new)
            data_dict, _, _ = table_obj.output(["count(*)"]).to_result()
       ...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `db_obj`

```
        def part1(infinity_obj):
            db_obj = infinity_obj.get_database("default_db")
            table_obj = db_obj.create_table(
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `decorator`

```
from common import common_values
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from infinity import index
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `decorator1`

```

        decorator1 = infinity_runner_decorator_factory(config1, uri, infinity_runner)

```

[↑ Back to docs](test_snapshot_py_docs.md)

### `decorator2`

```
        # Phase 2: Restart and verify snapshot persistence
        decorator2 = infinity_runner_decorator_factory(config2, uri, infinity_runner)

```

[↑ Back to docs](test_snapshot_py_docs.md)

### `decorator3`

```
        # Phase 3: Another restart to verify snapshot persistence
        decorator3 = infinity_runner_decorator_factory(config3, uri, infinity_runner...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `def`

```

def infinity_runner_decorator_factory_interrupted(
        config_path: str | None,
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `default_db`

```
        def part1(infinity_obj):
            db_obj = infinity_obj.get_database("default_db")
            table_obj = db_obj.create_table(
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `despite`

```
                if "interrupted_snap" in snapshot_names:
                    print("Snapshot was created despite interruption")
                    # ...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `disconnect`

```
            finally:
                # Don't try to disconnect since the process might be killed
                # Just clean up the process
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `drop_snapshot`

```
            # Clean up
            infinity_obj.drop_snapshot("snapshot1")
            db_obj.drop_table("test_snapshot1", ConflictType.Error)
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `drop_table`

```
            # Drop original table
            db_obj.drop_table("test_snapshot1", ConflictType.Error)
            
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `due`

```
                else:
                    print("Snapshot was not created due to interruption")
            
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `duplicate`

```
            
            # Try to create duplicate snapshot (should fail)
            try:
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `during`

```

    def test_snapshot_during_operations(self, infinity_runner: InfinityRunner):
        """Test snapshot creation during concurrent operations"""
```

[↑ Back to docs](test_snapshot_py_docs.md)


## E

### `Error`

```
            )
            assert res.error_code == infinity.ErrorCode.OK
            
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `ErrorCode`

```
            )
            assert res.error_code == infinity.ErrorCode.OK
            
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `Exception`

```
                    infinity_runner.uninit(kill=False, timeout=5)
                except Exception:
                    pass
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `Expected`

```
            except Exception as e:
                # Expected error
                pass
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `ef_construction`

```
            table_obj.create_index("idx_hnsw", index.IndexInfo("c3", index.IndexType.Hnsw, {
                "M": "16", "ef_construction": "20", "metr...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `else`

```
                        print(f"Restore failed: {e}")
                else:
                    print("Snapshot was not created due to interruption")
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `error`

```
            )
            assert res.error_code == infinity.ErrorCode.OK
            
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `error_code`

```
            )
            assert res.error_code == infinity.ErrorCode.OK
            
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `error_snap`

```
            # Create snapshot
            res = db_obj.create_table_snapshot("error_snap", "test_snapshot_error")
            assert res.error_code ==...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `except`

```
                    infinity_runner.uninit(kill=False, timeout=5)
                except Exception:
                    pass
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `existent`

```
            
            # Try to restore non-existent snapshot (should fail)
            try:
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `exists`

```
            
            # Verify restored table still exists with original data
            table_obj = db_obj.get_table("test_snapshot1")
```

[↑ Back to docs](test_snapshot_py_docs.md)


## F

### `False`

```
                try:
                    infinity_runner.uninit(kill=False, timeout=5)
                except Exception:
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `FullText`

```
                "idx1",
                index.IndexInfo("c2", index.IndexType.FullText)
            )
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `fail`

```
            
            # Try to create duplicate snapshot (should fail)
            try:
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `failed`

```
            
            # Check if snapshot was created (should be partial or failed)
            snapshots_res = infinity_obj.list_snapshots()
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `finally`

```
                return f(infinity_obj, *args, **kwargs)
            finally:
                # Don't try to disconnect since the process might be kill...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `finish`

```
            
            # Wait for snapshot thread to finish (it should fail)
            snapshot_thread.join(timeout=5)
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `first`

```
                nonlocal stop_insert
                time.sleep(1)  # Let some inserts happen first
                try:
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `float`

```
                    "c2": {"type": "varchar"},
                    "c3": {"type": "float64"},
                    "c4": {"type": "vector,4,float"}
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `float64`

```
                    "c2": {"type": "varchar"},
                    "c3": {"type": "float64"},
                    "c4": {"type": "vector,4,float"}
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `for`

```
            
            # Wait for operations to complete
            time.sleep(2)
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `found`

```
            except Exception as e:
                print(f"Table not found: {e}")
            
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `from`

```
import infinity
from common import common_values
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
```

[↑ Back to docs](test_snapshot_py_docs.md)


## G

### `get_database`

```
        def part1(infinity_obj):
            db_obj = infinity_obj.get_database("default_db")
            table_obj = db_obj.create_table(
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `get_table`

```
            # Verify restored table has only original data
            restored_table = db_obj.get_table("test_snapshot1")
            data_dict, _, _...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `gets`

```
    def test_snapshot_interrupted_creation(self, infinity_runner: InfinityRunner):
        """Test snapshot creation that gets interrupted by restart"...
```

[↑ Back to docs](test_snapshot_py_docs.md)


## H

### `Hnsw`

```
            table_obj.create_index("idx_fulltext", index.IndexInfo("c2", index.IndexType.FullText))
            table_obj.create_index("idx_hnsw", ind...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `handling`

```

        # Phase 2: Restart and verify error handling
        decorator2 = infinity_runner_decorator_factory(config2, uri, infinity_runner)
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `happen`

```
                nonlocal stop_insert
                time.sleep(1)  # Let some inserts happen first
                try:
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `happened`

```

        # Phase 2: Restart and check what happened
        decorator2 = infinity_runner_decorator_factory(config2, uri, infinity_runner)
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `has`

```
            
            # Verify original table has all data (3 original + 2 new)
            data_dict, _, _ = table_obj.output(["count(*)"]).to_res...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `here`

```
                res = db_obj.create_table_snapshot("error_snap", "test_snapshot_error")
                # Should not reach here
                assert...
```

[↑ Back to docs](test_snapshot_py_docs.md)


## I

### `Ignore`

```
                    try:
                        db_obj.drop_table("test_snapshot_concurrent", ConflictType.Ignore)
                        res = db_o...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `IndexInfo`

```
                "idx1",
                index.IndexInfo("c2", index.IndexType.FullText)
            )
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `IndexType`

```
                "idx1",
                index.IndexInfo("c2", index.IndexType.FullText)
            )
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `Infinity`

```
from common import common_values
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from infinity import index
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `InfinityRunner`

```
from common import common_values
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from infinity import index
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `Insert`

```
            
            # Insert initial data
            table_obj.insert([
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `Inserted`

```
                table_obj.insert(data)
                print(f"Inserted batch {batch + 1}/10")
            
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `idx1`

```
            res = table_obj.create_index(
                "idx1",
                index.IndexInfo("c2", index.IndexType.FullText)
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `idx_bmp`

```
            }))
            table_obj.create_index("idx_bmp", index.IndexInfo("c4", index.IndexType.BMP, {
                "BLOCK_SIZE": "8", "COMPRES...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `idx_fulltext`

```
            # Create various indexes
            table_obj.create_index("idx_fulltext", index.IndexInfo("c2", index.IndexType.FullText))
            t...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `idx_hnsw`

```
            table_obj.create_index("idx_fulltext", index.IndexInfo("c2", index.IndexType.FullText))
            table_obj.create_index("idx_hnsw", ind...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `import`

```
import infinity
from common import common_values
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `index`

```
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from infinity import index
import time
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `index_snap`

```
            # Create snapshot
            res = db_obj.create_table_snapshot("index_snap", "test_snapshot_indexes")
            assert res.error_code ...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `indexes`

```

    def test_snapshot_with_indexes(self, infinity_runner: InfinityRunner):
        """Test snapshot with various index types"""
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `indices`

```
            table_obj.insert([
                {"c1": 1, "c2": "text_1", "c3": [0.1, 0.2, 0.3, 0.4], "c4": SparseVector(indices=[0, 10], values=[1.0, ...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `infinity`

```
import infinity
from common import common_values
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `infinity_obj`

```
            infinity_runner.init(config_path)
            infinity_obj = infinity_runner.connect(uri)
            try:
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `infinity_runner`

```
from common import common_values
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from infinity import index
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `infinity_runner_decorator_factory`

```
from common import common_values
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
from infinity import index
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `infinity_runner_decorator_factory_interrupted`

```

def infinity_runner_decorator_factory_interrupted(
        config_path: str | None,
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `init`

```
import infinity
from common import common_values
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `initial`

```
            
            # Insert initial data
            table_obj.insert([
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `insert`

```
            # Insert initial data
            table_obj.insert([
                {"c1": 1, "c2": "original_1", "c3": 1.1, "c4": [0.1, 0.2, 0.3, 0.4]},
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `insert_func`

```
            
            def insert_func(table_obj):
                nonlocal stop_insert
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `inserts`

```
                nonlocal stop_insert
                time.sleep(1)  # Let some inserts happen first
                try:
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `int`

```

def infinity_runner_decorator_factory_interrupted(
        config_path: str | None,
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `interrupted`

```

def infinity_runner_decorator_factory_interrupted(
        config_path: str | None,
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `interrupted_snap`

```
                try:
                    res = db_obj.create_table_snapshot("interrupted_snap", "test_snapshot_interrupted")
                    snaps...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `interruption`

```
                if "interrupted_snap" in snapshot_names:
                    print("Snapshot was created despite interruption")
                    # ...
```

[↑ Back to docs](test_snapshot_py_docs.md)


## J

### `Just`

```
                # Don't try to disconnect since the process might be killed
                # Just clean up the process
                try:
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `join`

```
            
            t1.join()
            t2.join()
```

[↑ Back to docs](test_snapshot_py_docs.md)


## K

### `Kill`

```
            
            # Kill the Infinity process during snapshot creation
            print("Killing Infinity process during snapshot creation..."...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `Killing`

```
            # Kill the Infinity process during snapshot creation
            print("Killing Infinity process during snapshot creation...")
           ...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `key`

```
                {
                    "c1": {"type": "int", "constraints": ["primary key"]},
                    "c2": {"type": "varchar"},
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `kill`

```
            finally:
                # Don't try to disconnect since the process might be killed
                # Just clean up the process
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `killed`

```
            finally:
                # Don't try to disconnect since the process might be killed
                # Just clean up the process
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `kwargs`

```
    def decorator(f):
        def wrapper(*args, **kwargs):
            infinity_runner.init(config_path)
```

[↑ Back to docs](test_snapshot_py_docs.md)


## L

### `Let`

```
                nonlocal stop_insert
                time.sleep(1)  # Let some inserts happen first
                try:
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `List`

```
            
            # List snapshots to verify snapshot still exists
            snapshots_res = infinity_obj.list_snapshots()
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `large`

```

    def test_snapshot_large_data(self, infinity_runner: InfinityRunner):
        """Test snapshot with large amount of data"""
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `large_data_`

```
                        "c1": row_id,
                        "c2": f"large_data_{row_id}",
                        "c3": vector
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `large_snap`

```
            print("Creating snapshot...")
            res = db_obj.create_table_snapshot("large_snap", "test_snapshot_large")
            assert res.e...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `len`

```
            data_dict, _, _ = restored_table.output(["c1", "c2", "c3"]).to_result()
            assert len(data_dict["c1"]) == 3  # Only original 3 ro...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `list_snapshots`

```
            # List snapshots to verify snapshot still exists
            snapshots_res = infinity_obj.list_snapshots()
            assert snapshots_re...
```

[↑ Back to docs](test_snapshot_py_docs.md)


## M

### `match_dense`

```
            # Test vector search
            data_dict, _, _ = restored_table.output(["c1"]).match_dense("c3", [0.2, 0.3, 0.4, 0.5], "float", "l2", 3)...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `match_sparse`

```
            query_vector = SparseVector(indices=[0, 10], values=[1.0, 2.0])
            data_dict, _, _ = restored_table.output(["c1"]).match_sparse("...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `metric`

```
            table_obj.create_index("idx_hnsw", index.IndexInfo("c3", index.IndexType.Hnsw, {
                "M": "16", "ef_construction": "20", "metr...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `might`

```
            finally:
                # Don't try to disconnect since the process might be killed
                # Just clean up the process
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `more`

```
            
            # Add more data after snapshot
            table_obj.insert([
```

[↑ Back to docs](test_snapshot_py_docs.md)


## N

### `None`

```
def infinity_runner_decorator_factory_interrupted(
        config_path: str | None,
        uri: str,
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `name`

```
            assert snapshots_res.error_code == infinity.ErrorCode.OK
            snapshot_names = [s.name for s in snapshots_res.snapshots]
          ...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `new`

```
            table_obj.insert([
                {"c1": 4, "c2": "new_4", "c3": 4.4, "c4": [0.4, 0.5, 0.6, 0.7]},
                {"c1": 5, "c2": "new_5...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `new_4`

```
            table_obj.insert([
                {"c1": 4, "c2": "new_4", "c3": 4.4, "c4": [0.4, 0.5, 0.6, 0.7]},
                {"c1": 5, "c2": "new_5...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `new_5`

```
                {"c1": 4, "c2": "new_4", "c3": 4.4, "c4": [0.4, 0.5, 0.6, 0.7]},
                {"c1": 5, "c2": "new_5", "c3": 5.5, "c4": [0.5, 0.6, ...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `non`

```
            def insert_func(table_obj):
                nonlocal stop_insert
                i = 3
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `non_existent_snap`

```
            try:
                res = db_obj.restore_table_snapshot("non_existent_snap")
                # Should not reach here
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `nonlocal`

```
            def insert_func(table_obj):
                nonlocal stop_insert
                i = 3
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `not`

```

        # Phase 3: Another restart to verify snapshot persistence
        decorator3 = infinity_runner_decorator_factory(config3, uri, infinity_runne...
```

[↑ Back to docs](test_snapshot_py_docs.md)


## O

### `Only`

```
            data_dict, _, _ = restored_table.output(["c1", "c2", "c3"]).to_result()
            assert len(data_dict["c1"]) == 3  # Only original 3 ro...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `only`

```
            
            # Verify restored table has only original data
            restored_table = db_obj.get_table("test_snapshot1")
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `operation`

```
            
            # Wait for operations to complete
            time.sleep(2)
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `operations`

```
            
            # Wait for operations to complete
            time.sleep(2)
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `original`

```
            table_obj.insert([
                {"c1": 1, "c2": "original_1", "c3": 1.1, "c4": [0.1, 0.2, 0.3, 0.4]},
                {"c1": 2, "c2": "...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `original_1`

```
            table_obj.insert([
                {"c1": 1, "c2": "original_1", "c3": 1.1, "c4": [0.1, 0.2, 0.3, 0.4]},
                {"c1": 2, "c2": "...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `original_2`

```
                {"c1": 1, "c2": "original_1", "c3": 1.1, "c4": [0.1, 0.2, 0.3, 0.4]},
                {"c1": 2, "c2": "original_2", "c3": 2.2, "c4": [...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `original_3`

```
                {"c1": 2, "c2": "original_2", "c3": 2.2, "c4": [0.2, 0.3, 0.4, 0.5]},
                {"c1": 3, "c2": "original_3", "c3": 3.3, "c4": [...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `output`

```
            # Verify original table has all data (3 original + 2 new)
            data_dict, _, _ = table_obj.output(["count(*)"]).to_result()
       ...
```

[↑ Back to docs](test_snapshot_py_docs.md)


## P

### `Phase`

```

        # Phase 2: Restart and verify snapshot persistence
        decorator2 = infinity_runner_decorator_factory(config2, uri, infinity_runner)
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `part1`

```
        @decorator1
        def part1(infinity_obj):
            db_obj = infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `part2`

```
        @decorator2
        def part2(infinity_obj):
            time.sleep(3)
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `part3`

```
        @decorator3
        def part3(infinity_obj):
            time.sleep(3)
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `partial`

```
            
            # Check if snapshot was created (should be partial or failed)
            snapshots_res = infinity_obj.list_snapshots()
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `pass`

```
                except Exception:
                    pass

```

[↑ Back to docs](test_snapshot_py_docs.md)

### `pathlib`

```
import time
import pathlib
from infinity.common import ConflictType, SparseVector
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `persistence`

```

        # Phase 2: Restart and verify snapshot persistence
        decorator2 = infinity_runner_decorator_factory(config2, uri, infinity_runner)
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `primary`

```
                {
                    "c1": {"type": "int", "constraints": ["primary key"]},
                    "c2": {"type": "varchar"},
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `print`

```
                    except Exception as e:
                        print(f"Insert error: {e}")
                        break
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `process`

```
            finally:
                # Don't try to disconnect since the process might be killed
                # Just clean up the process
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `pytest`

```
from infinity.common import ConflictType, SparseVector
import pytest
import threading
```

[↑ Back to docs](test_snapshot_py_docs.md)


## Q

### `query_vector`

```
            # Test sparse vector search
            query_vector = SparseVector(indices=[0, 10], values=[1.0, 2.0])
            data_dict, _, _ = rest...
```

[↑ Back to docs](test_snapshot_py_docs.md)


## R

### `Restart`

```

        # Phase 2: Restart and verify snapshot persistence
        decorator2 = infinity_runner_decorator_factory(config2, uri, infinity_runner)
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `Restore`

```
            
            # Restore from snapshot
            res = db_obj.restore_table_snapshot("snapshot1")
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `Restored`

```
                            data_dict, _, _ = restored_table.output(["count(*)"]).to_result()
                            print(f"Restored table has {...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `Restoring`

```
            # Restore from snapshot
            print("Restoring from snapshot...")
            res = db_obj.restore_table_snapshot("large_snap")
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `RtnThread`

```
import threading
from util import RtnThread

```

[↑ Back to docs](test_snapshot_py_docs.md)

### `range`

```
            batch_size = 1000
            for batch in range(10):  # 10,000 rows total
                data = []
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `reach`

```
                res = db_obj.create_table_snapshot("error_snap", "test_snapshot_error")
                # Should not reach here
                assert...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `res`

```
class TestSnapshot:
    def test_snapshot_basic_restart(self, infinity_runner: InfinityRunner):
        """Test basic snapshot creation and restoratio...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `restart`

```
class TestSnapshot:
    def test_snapshot_basic_restart(self, infinity_runner: InfinityRunner):
        """Test basic snapshot creation and restoratio...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `restart_test`

```
        """Test basic snapshot creation and restoration across restarts"""
        config1 = "test/data/config/restart_test/test_snapshot/1.toml"
    ...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `restarts`

```
    def test_snapshot_basic_restart(self, infinity_runner: InfinityRunner):
        """Test basic snapshot creation and restoration across restarts"""...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `restoration`

```
    def test_snapshot_basic_restart(self, infinity_runner: InfinityRunner):
        """Test basic snapshot creation and restoration across restarts"""...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `restore`

```
            # Restore from snapshot
            res = db_obj.restore_table_snapshot("snapshot1")
            assert res.error_code == infinity.ErrorCo...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `restore_completed`

```
            import threading
            restore_completed = False
            restore_error = None
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `restore_error`

```
            restore_completed = False
            restore_error = None
            
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `restore_interrupted_snap`

```
            # Create snapshot
            res = db_obj.create_table_snapshot("restore_interrupted_snap", "test_snapshot_restore_interrupted")
        ...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `restore_snapshot`

```
            
            def restore_snapshot():
                nonlocal restore_completed, restore_error
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `restore_table_snapshot`

```
            # Restore from snapshot
            res = db_obj.restore_table_snapshot("snapshot1")
            assert res.error_code == infinity.ErrorCo...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `restore_thread`

```
            # Start restore operation
            restore_thread = threading.Thread(target=restore_snapshot)
            restore_thread.start()
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `restored`

```
            
            # Verify restored table has only original data
            restored_table = db_obj.get_table("test_snapshot1")
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `restored_table`

```
            # Verify restored table has only original data
            restored_table = db_obj.get_table("test_snapshot1")
            data_dict, _, _...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `result`

```
            # Verify original table has all data (3 original + 2 new)
            data_dict, _, _ = table_obj.output(["count(*)"]).to_result()
       ...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `return`

```
            try:
                return f(infinity_obj, *args, **kwargs)
            finally:
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `row_id`

```
                for i in range(batch_size):
                    row_id = batch * batch_size + i
                    vector = [float(j) / 100.0 for j i...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `rows`

```
            data_dict, _, _ = restored_table.output(["c1", "c2", "c3"]).to_result()
            assert len(data_dict["c1"]) == 3  # Only original 3 ro...
```

[↑ Back to docs](test_snapshot_py_docs.md)


## S

### `Should`

```
                res = db_obj.create_table_snapshot("error_snap", "test_snapshot_error")
                # Should not reach here
                assert...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `Snapshot`

```

class TestSnapshot:
    def test_snapshot_basic_restart(self, infinity_runner: InfinityRunner):
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `SparseVector`

```
import pathlib
from infinity.common import ConflictType, SparseVector
import pytest
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `Start`

```
            
            # Start concurrent operations
            stop_insert = False
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `search`

```
            
            # Test vector search
            data_dict, _, _ = restored_table.output(["c1"]).match_dense("c3", [0.2, 0.3, 0.4, 0.5], "flo...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `self`

```
class TestSnapshot:
    def test_snapshot_basic_restart(self, infinity_runner: InfinityRunner):
        """Test basic snapshot creation and restoratio...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `separate`

```
            
            # Start snapshot creation in a separate thread
            import threading
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `should`

```
            
            # Try to create duplicate snapshot (should fail)
            try:
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `since`

```
            finally:
                # Don't try to disconnect since the process might be killed
                # Just clean up the process
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `sleep`

```
            # Wait for operations to complete
            time.sleep(2)

```

[↑ Back to docs](test_snapshot_py_docs.md)

### `snapshot`

```
class TestSnapshot:
    def test_snapshot_basic_restart(self, infinity_runner: InfinityRunner):
        """Test basic snapshot creation and restoratio...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `snapshot1`

```
            table_obj = db_obj.create_table(
                "test_snapshot1",
                {
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `snapshot_completed`

```
            import threading
            snapshot_completed = False
            snapshot_error = None
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `snapshot_error`

```

    def test_snapshot_error_recovery(self, infinity_runner: InfinityRunner):
        """Test snapshot operations during error conditions"""
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `snapshot_func`

```
            
            def snapshot_func(db_obj):
                nonlocal stop_insert
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `snapshot_names`

```
            assert snapshots_res.error_code == infinity.ErrorCode.OK
            snapshot_names = [s.name for s in snapshots_res.snapshots]
          ...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `snapshot_thread`

```
            # Start snapshot creation
            snapshot_thread = threading.Thread(target=create_snapshot)
            snapshot_thread.start()
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `snapshots`

```
            
            # List snapshots to verify snapshot still exists
            snapshots_res = infinity_obj.list_snapshots()
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `snapshots_res`

```
            # List snapshots to verify snapshot still exists
            snapshots_res = infinity_obj.list_snapshots()
            assert snapshots_re...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `some`

```
                nonlocal stop_insert
                time.sleep(1)  # Let some inserts happen first
                try:
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `sparse`

```
                    "c3": {"type": "vector,4,float"},
                    "c4": {"type": "sparse,100,float,int"}
                },
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `star`

```
class TestSnapshot:
    def test_snapshot_basic_restart(self, infinity_runner: InfinityRunner):
        """Test basic snapshot creation and restoratio...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `start`

```
class TestSnapshot:
    def test_snapshot_basic_restart(self, infinity_runner: InfinityRunner):
        """Test basic snapshot creation and restoratio...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `still`

```
            
            # Verify restored table still exists with original data
            table_obj = db_obj.get_table("test_snapshot1")
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `stop_insert`

```
            # Start concurrent operations
            stop_insert = False
            
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `str`

```
def infinity_runner_decorator_factory_interrupted(
        config_path: str | None,
        uri: str,
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `successfully`

```
            
            # Check if snapshot was created successfully
            snapshots_res = infinity_obj.list_snapshots()
```

[↑ Back to docs](test_snapshot_py_docs.md)


## T

### `TEST_LOCAL_HOST`

```
        config3 = "test/data/config/restart_test/test_snapshot/3.toml"
        uri = common_values.TEST_LOCAL_HOST
        infinity_runner.clear()
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `Table`

```
                data_dict, _, _ = table_obj.output(["count(*)"]).to_result()
                print(f"Table still exists with {data_dict['count(star)']...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `Test`

```

class TestSnapshot:
    def test_snapshot_basic_restart(self, infinity_runner: InfinityRunner):
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `TestSnapshot`

```

class TestSnapshot:
    def test_snapshot_basic_restart(self, infinity_runner: InfinityRunner):
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `Thread`

```
import threading
from util import RtnThread

```

[↑ Back to docs](test_snapshot_py_docs.md)

### `True`

```
                finally:
                    stop_insert = True
            
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `Try`

```
                if "concurrent_snap" in snapshot_names:
                    # Try to restore from snapshot
                    try:
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `table`

```
            db_obj = infinity_obj.get_database("default_db")
            table_obj = db_obj.create_table(
                "test_snapshot1",
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `table_obj`

```
            db_obj = infinity_obj.get_database("default_db")
            table_obj = db_obj.create_table(
                "test_snapshot1",
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `target`

```
            # Start concurrent threads
            t1 = RtnThread(target=insert_func, args=(table_obj,))
            t2 = RtnThread(target=snapshot_fu...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `test`

```
from infinity.common import ConflictType, SparseVector
import pytest
import threading
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `test_snapshot`

```
class TestSnapshot:
    def test_snapshot_basic_restart(self, infinity_runner: InfinityRunner):
        """Test basic snapshot creation and restoratio...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `test_snapshot1`

```
            table_obj = db_obj.create_table(
                "test_snapshot1",
                {
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `test_snapshot_basic_restart`

```
class TestSnapshot:
    def test_snapshot_basic_restart(self, infinity_runner: InfinityRunner):
        """Test basic snapshot creation and restoratio...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `test_snapshot_concurrent`

```
            table_obj = db_obj.create_table(
                "test_snapshot_concurrent",
                {
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `test_snapshot_during_operations`

```

    def test_snapshot_during_operations(self, infinity_runner: InfinityRunner):
        """Test snapshot creation during concurrent operations"""
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `test_snapshot_error`

```

    def test_snapshot_error_recovery(self, infinity_runner: InfinityRunner):
        """Test snapshot operations during error conditions"""
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `test_snapshot_error_recovery`

```

    def test_snapshot_error_recovery(self, infinity_runner: InfinityRunner):
        """Test snapshot operations during error conditions"""
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `test_snapshot_indexes`

```
            table_obj = db_obj.create_table(
                "test_snapshot_indexes",
                {
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `test_snapshot_interrupted`

```

    def test_snapshot_interrupted_creation(self, infinity_runner: InfinityRunner):
        """Test snapshot creation that gets interrupted by restart...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `test_snapshot_interrupted_creation`

```

    def test_snapshot_interrupted_creation(self, infinity_runner: InfinityRunner):
        """Test snapshot creation that gets interrupted by restart...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `test_snapshot_interrupted_restore`

```

    def test_snapshot_interrupted_restore(self, infinity_runner: InfinityRunner):
        """Test snapshot restore that gets interrupted by restart""...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `test_snapshot_large`

```

    def test_snapshot_large_data(self, infinity_runner: InfinityRunner):
        """Test snapshot with large amount of data"""
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `test_snapshot_large_data`

```

    def test_snapshot_large_data(self, infinity_runner: InfinityRunner):
        """Test snapshot with large amount of data"""
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `test_snapshot_restore_interrupted`

```
            table_obj = db_obj.create_table(
                "test_snapshot_restore_interrupted",
                {
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `test_snapshot_with_indexes`

```

    def test_snapshot_with_indexes(self, infinity_runner: InfinityRunner):
        """Test snapshot with various index types"""
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `text_1`

```
            table_obj.insert([
                {"c1": 1, "c2": "text_1", "c3": [0.1, 0.2, 0.3, 0.4], "c4": SparseVector(indices=[0, 10], values=[1.0, ...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `text_2`

```
                {"c1": 1, "c2": "text_1", "c3": [0.1, 0.2, 0.3, 0.4], "c4": SparseVector(indices=[0, 10], values=[1.0, 2.0])},
                {"c1": ...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `text_3`

```
                {"c1": 2, "c2": "text_2", "c3": [0.2, 0.3, 0.4, 0.5], "c4": SparseVector(indices=[5, 15], values=[3.0, 4.0])},
                {"c1": ...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `that`

```
    def test_snapshot_interrupted_creation(self, infinity_runner: InfinityRunner):
        """Test snapshot creation that gets interrupted by restart"...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `the`

```
            finally:
                # Don't try to disconnect since the process might be killed
                # Just clean up the process
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `then`

```
            
            # Wait a bit for snapshot to start, then kill the process
            time.sleep(0.5)
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `thread`

```
import pytest
import threading
from util import RtnThread
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `threading`

```
import pytest
import threading
from util import RtnThread
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `threads`

```
            
            # Start concurrent threads
            t1 = RtnThread(target=insert_func, args=(table_obj,))
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `time`

```
from infinity import index
import time
import pathlib
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `timeout`

```
                try:
                    infinity_runner.uninit(kill=False, timeout=5)
                except Exception:
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `to_result`

```
            # Verify original table has all data (3 original + 2 new)
            data_dict, _, _ = table_obj.output(["count(*)"]).to_result()
       ...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `toml`

```
        """Test basic snapshot creation and restoration across restarts"""
        config1 = "test/data/config/restart_test/test_snapshot/1.toml"
    ...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `total`

```
            batch_size = 1000
            for batch in range(10):  # 10,000 rows total
                data = []
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `try`

```
            infinity_obj = infinity_runner.connect(uri)
            try:
                return f(infinity_obj, *args, **kwargs)
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `type`

```
                {
                    "c1": {"type": "int", "constraints": ["primary key"]},
                    "c2": {"type": "varchar"},
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `types`

```
    def test_snapshot_with_indexes(self, infinity_runner: InfinityRunner):
        """Test snapshot with various index types"""
        config1 = "tes...
```

[↑ Back to docs](test_snapshot_py_docs.md)


## U

### `uninit`

```
                try:
                    infinity_runner.uninit(kill=False, timeout=5)
                except Exception:
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `uri`

```
        config_path: str | None,
        uri: str,
        infinity_runner: InfinityRunner,
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `util`

```
import threading
from util import RtnThread

```

[↑ Back to docs](test_snapshot_py_docs.md)


## V

### `Verify`

```
            
            # Verify original table has all data (3 original + 2 new)
            data_dict, _, _ = table_obj.output(["count(*)"]).to_res...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `values`

```
import infinity
from common import common_values
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `varchar`

```
                    "c1": {"type": "int", "constraints": ["primary key"]},
                    "c2": {"type": "varchar"},
                    "c3": {"...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `various`

```
    def test_snapshot_with_indexes(self, infinity_runner: InfinityRunner):
        """Test snapshot with various index types"""
        config1 = "tes...
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `vector`

```
                    "c3": {"type": "float64"},
                    "c4": {"type": "vector,4,float"}
                },
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `verify`

```

        # Phase 2: Restart and verify snapshot persistence
        decorator2 = infinity_runner_decorator_factory(config2, uri, infinity_runner)
```

[↑ Back to docs](test_snapshot_py_docs.md)


## W

### `Wait`

```
            
            # Wait for operations to complete
            time.sleep(2)
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `was`

```
            
            # Check if snapshot was created successfully
            snapshots_res = infinity_obj.list_snapshots()
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `what`

```

        # Phase 2: Restart and check what happened
        decorator2 = infinity_runner_decorator_factory(config2, uri, infinity_runner)
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `while`

```
                i = 3
                while not stop_insert:
                    try:
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `with`

```
            
            # Verify restored table still exists with original data
            table_obj = db_obj.get_table("test_snapshot1")
```

[↑ Back to docs](test_snapshot_py_docs.md)

### `wrapper`

```
    def decorator(f):
        def wrapper(*args, **kwargs):
            infinity_runner.init(config_path)
```

[↑ Back to docs](test_snapshot_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
