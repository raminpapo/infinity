# Keywords Index: test_chaos.py

**Source:** `python/parallel_test/test_chaos.py`
**Total Keywords:** 266

---


## A

### `Add`

```
        operation_stats['search_fulltext_count'] += 1
    # Add sleep to allow more snapshot operations
    time.sleep(0.03)
```

[↑ Back to docs](test_chaos_py_docs.md)

### `again`

```
        except Exception as e:
            # If any operation fails, try to get the table object again
            try:
```

[↑ Back to docs](test_chaos_py_docs.md)

### `allow`

```
        operation_stats['search_fulltext_count'] += 1
    # Add sleep to allow more snapshot operations
    time.sleep(0.03)
```

[↑ Back to docs](test_chaos_py_docs.md)

### `and`

```
import infinity.index as index
import pandas
import pytest
```

[↑ Back to docs](test_chaos_py_docs.md)

### `any`

```
        
        # Clean up any snapshots created during the test
        # try:
```

[↑ Back to docs](test_chaos_py_docs.md)

### `append`

```
        for i in range(kNumThread):
            threads.append(Thread(target=random_exec, args=[connection_pool, data, end_time, i]))
        for i in...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `args`

```
        for i in range(kNumThread):
            threads.append(Thread(target=random_exec, args=[connection_pool, data, end_time, i]))
        for i in...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `assert`

```
        res = db_obj.drop_table("chaos_test", ConflictType.Ignore)
        assert res.error_code == ErrorCode.OK
        table_obj = db_obj.create_tab...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `astype`

```
    df = pandas.merge(df_vector, df_fulltext, on='index')
    df["body"] = df["body"].astype(str)
    print(df.dtypes)
```

[↑ Back to docs](test_chaos_py_docs.md)

### `available`

```
#     try:
#         # List available snapshots
#         snapshots_res = db_obj.get_infinity_obj().list_snapshots()
```

[↑ Back to docs](test_chaos_py_docs.md)


## B

### `beginning`

```
    def test_chaos(self, get_infinity_connection_pool):
        # Reset statistics at the beginning of each test
        global snapshot_stats, operat...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `benchmark`

```
class TestIndexParallel:
    # @pytest.mark.skip(reason="To pass benchmark, use wrong row count in knn scan")
    def test_chaos(self, get_infinity_co...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `body`

```
        table_obj = db_obj.create_table("chaos_test", {
            "index": {"type": "int"}, "body": {"type": "varchar"}, "other_vector": {"type": "v...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `body_index`

```
                                        ConflictType.Error)
        res = table_obj.create_index("body_index",
                                     in...
```

[↑ Back to docs](test_chaos_py_docs.md)


## C

### `Calculate`

```
        
        # Calculate success rates
        total_create = snapshot_stats['create_success'] + snapshot_stats['create_failed']
```

[↑ Back to docs](test_chaos_py_docs.md)

### `Chaos`

```
            threads[i].join()
        print(f"Chaos test completed in {time.time() - (end_time - kRunningTime):.1f} seconds")

```

[↑ Back to docs](test_chaos_py_docs.md)

### `Clean`

```
        
        # Clean up any snapshots created during the test
        # try:
```

[↑ Back to docs](test_chaos_py_docs.md)

### `Combined`

```
        print(f"Drop Table - Success: {snapshot_stats['drop_success']}, Failed: {snapshot_stats['drop_failed']}")
        print(f"Combined Create+Drop...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `ConflictType`

```
from threading import Thread
from infinity.common import ConflictType
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_chaos_py_docs.md)

### `ConnectionPool`

```
from infinity.errors import ErrorCode
from infinity.connection_pool import ConnectionPool
from threading import Lock
```

[↑ Back to docs](test_chaos_py_docs.md)

### `Create`

```
        print("="*60)
        print(f"Create Snapshot - Success: {snapshot_stats['create_success']}, Failed: {snapshot_stats['create_failed']}")
     ...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `chaos`

```
    # @pytest.mark.skip(reason="To pass benchmark, use wrong row count in knn scan")
    def test_chaos(self, get_infinity_connection_pool):
        #...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `chaos_snapshot_`

```
        #         for snapshot in snapshots_res.snapshots:
        #             if snapshot.name.startswith("chaos_snapshot_"):
        #            ...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `chaos_test`

```

        res = db_obj.drop_table("chaos_test", ConflictType.Ignore)
        assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_chaos_py_docs.md)

### `chemical`

```
    res, extra_result = table_obj.output(["index", "body", "other_vector", "_row_id", "_score"]).match_text(
        "body^5", "harmful chemical", 3)....
```

[↑ Back to docs](test_chaos_py_docs.md)

### `choice`

```
#             # Pick a random snapshot
#             snapshot = random.choice(snapshots_res.snapshots)
#             snapshot_name = snapshot.name
```

[↑ Back to docs](test_chaos_py_docs.md)

### `class`

```

class TestIndexParallel:
    # @pytest.mark.skip(reason="To pass benchmark, use wrong row count in knn scan")
```

[↑ Back to docs](test_chaos_py_docs.md)

### `column_names`

```
def read_out_data():
    column_names = ["doctitle", "docdate", "body"]
    df_fulltext = pandas.read_csv(fulltext_file_path, delimiter="\t", header=N...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `common`

```
from threading import Thread
from infinity.common import ConflictType
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_chaos_py_docs.md)

### `completed`

```
            threads[i].join()
        print(f"Chaos test completed in {time.time() - (end_time - kRunningTime):.1f} seconds")

```

[↑ Back to docs](test_chaos_py_docs.md)

### `concat`

```
    print(df_vector)
    df_fulltext = pandas.concat([df_fulltext] * int(data_size / 10), ignore_index=True)
    df_vector = pandas.concat([df_vector]...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `connection_pool`

```
from infinity.errors import ErrorCode
from infinity.connection_pool import ConnectionPool
from threading import Lock
```

[↑ Back to docs](test_chaos_py_docs.md)

### `count`

```

# Global counters for snapshot operations
snapshot_stats = {
```

[↑ Back to docs](test_chaos_py_docs.md)

### `counters`

```

# Global counters for snapshot operations
snapshot_stats = {
```

[↑ Back to docs](test_chaos_py_docs.md)

### `create`

```
snapshot_stats = {
    'create_success': 0,
    'create_failed': 0,
```

[↑ Back to docs](test_chaos_py_docs.md)

### `create_failed`

```
    'create_success': 0,
    'create_failed': 0,
    'restore_success': 0,
```

[↑ Back to docs](test_chaos_py_docs.md)

### `create_index`

```
                                        ConflictType.Error)
        res = table_obj.create_index("body_index",
                                     in...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `create_rate`

```
        if total_create > 0:
            create_rate = (snapshot_stats['create_success'] / total_create) * 100
            print(f"Create Snapshot Suc...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `create_snapshot`

```

# def create_snapshot(db_obj, thread_id):
#     """Create a snapshot of the chaos_test table"""
```

[↑ Back to docs](test_chaos_py_docs.md)

### `create_success`

```
snapshot_stats = {
    'create_success': 0,
    'create_failed': 0,
```

[↑ Back to docs](test_chaos_py_docs.md)

### `create_table`

```
        assert res.error_code == ErrorCode.OK
        table_obj = db_obj.create_table("chaos_test", {
            "index": {"type": "int"}, "body": {"...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `create_table_snapshot`

```
#         snapshot_name = f"chaos_snapshot_{thread_id}_{random.randint(1, 1000)}"
#         res = db_obj.create_table_snapshot(snapshot_name, "chaos_t...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `created`

```
        
        # Clean up any snapshots created during the test
        # try:
```

[↑ Back to docs](test_chaos_py_docs.md)

### `creation`

```
            #                 snapshot_stats['create_success'] += 1
            #             # Only drop table if snapshot creation succeeded
       ...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `csv`

```
TEST_DATA_DIR = "/test/data/"
fulltext_file_path = os.getcwd() + TEST_DATA_DIR + "csv/enwiki_99.csv"
vector_file_path = os.getcwd() + TEST_DATA_DIR + ...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `current`

```
#
#             # Drop the current table if it exists
#             try:
```

[↑ Back to docs](test_chaos_py_docs.md)


## D

### `DATA`

```

TEST_DATA_DIR = "/test/data/"
fulltext_file_path = os.getcwd() + TEST_DATA_DIR + "csv/enwiki_99.csv"
```

[↑ Back to docs](test_chaos_py_docs.md)

### `Data`

```
                          operation_stats['search_vector_count'])
        print(f"Total Data Operations: {total_operations}")
        
```

[↑ Back to docs](test_chaos_py_docs.md)

### `DataFrame`

```
    df_fulltext = pandas.read_csv(fulltext_file_path, delimiter="\t", header=None, names=column_names)["body"]
    df_vector = pandas.DataFrame({"othe...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `Delete`

```
        print(f"Insert Operations: {operation_stats['insert_count']}")
        print(f"Delete Operations: {operation_stats['delete_count']}")
        ...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `Drop`

```
        print(f"Restore Snapshot - Success: {snapshot_stats['restore_success']}, Failed: {snapshot_stats['restore_failed']}")
        print(f"Drop Tab...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `data`

```

TEST_DATA_DIR = "/test/data/"
fulltext_file_path = os.getcwd() + TEST_DATA_DIR + "csv/enwiki_99.csv"
```

[↑ Back to docs](test_chaos_py_docs.md)

### `data_size`

```
kNumThread = 4
data_size = 100000
insert_delete_size = 100
```

[↑ Back to docs](test_chaos_py_docs.md)

### `db_obj`

```
        infinity_obj = connection_pool.get_conn()
        db_obj = infinity_obj.get_database("default_db")

```

[↑ Back to docs](test_chaos_py_docs.md)

### `def`

```
    # @pytest.mark.skip(reason="To pass benchmark, use wrong row count in knn scan")
    def test_chaos(self, get_infinity_connection_pool):
        #...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `default_db`

```
        infinity_obj = connection_pool.get_conn()
        db_obj = infinity_obj.get_database("default_db")

```

[↑ Back to docs](test_chaos_py_docs.md)

### `delay`

```
        
        # Small delay to prevent overwhelming the system
        time.sleep(0.005)
```

[↑ Back to docs](test_chaos_py_docs.md)

### `delete`

```
data_size = 100000
insert_delete_size = 100

```

[↑ Back to docs](test_chaos_py_docs.md)

### `delete_count`

```
    'insert_count': 0,
    'delete_count': 0,
    'update_count': 0,
```

[↑ Back to docs](test_chaos_py_docs.md)

### `delimiter`

```
    column_names = ["doctitle", "docdate", "body"]
    df_fulltext = pandas.read_csv(fulltext_file_path, delimiter="\t", header=None, names=column_nam...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `df_fulltext`

```
    column_names = ["doctitle", "docdate", "body"]
    df_fulltext = pandas.read_csv(fulltext_file_path, delimiter="\t", header=None, names=column_nam...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `df_vector`

```
    df_fulltext = pandas.read_csv(fulltext_file_path, delimiter="\t", header=None, names=column_names)["body"]
    df_vector = pandas.DataFrame({"othe...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `docdate`

```
def read_out_data():
    column_names = ["doctitle", "docdate", "body"]
    df_fulltext = pandas.read_csv(fulltext_file_path, delimiter="\t", header=N...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `doctitle`

```
def read_out_data():
    column_names = ["doctitle", "docdate", "body"]
    df_fulltext = pandas.read_csv(fulltext_file_path, delimiter="\t", header=N...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `doesn`

```
    
    # Try to get the table, restore from snapshot if it doesn't exist
    
```

[↑ Back to docs](test_chaos_py_docs.md)

### `drop`

```
    'restore_failed': 0,
    'drop_success': 0,
    'drop_failed': 0
```

[↑ Back to docs](test_chaos_py_docs.md)

### `drop_failed`

```
    'drop_success': 0,
    'drop_failed': 0
}
```

[↑ Back to docs](test_chaos_py_docs.md)

### `drop_rate`

```
        if total_drop > 0:
            drop_rate = (snapshot_stats['drop_success'] / total_drop) * 100
            print(f"Drop Table Success Rate: {d...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `drop_snapshot`

```
        #             if snapshot.name.startswith("chaos_snapshot_"):
        #                 infinity_obj.drop_snapshot(snapshot.name)
        # ex...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `drop_success`

```
    'restore_failed': 0,
    'drop_success': 0,
    'drop_failed': 0
```

[↑ Back to docs](test_chaos_py_docs.md)

### `drop_table`

```

        res = db_obj.drop_table("chaos_test", ConflictType.Ignore)
        assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_chaos_py_docs.md)

### `dtypes`

```
    df["body"] = df["body"].astype(str)
    print(df.dtypes)
    data = {key: list(value.values())
```

[↑ Back to docs](test_chaos_py_docs.md)

### `during`

```
        
        # Clean up any snapshots created during the test
        # try:
```

[↑ Back to docs](test_chaos_py_docs.md)


## E

### `Error`

```
from infinity.common import ConflictType
from infinity.errors import ErrorCode
from infinity.connection_pool import ConnectionPool
```

[↑ Back to docs](test_chaos_py_docs.md)

### `ErrorCode`

```
from infinity.common import ConflictType
from infinity.errors import ErrorCode
from infinity.connection_pool import ConnectionPool
```

[↑ Back to docs](test_chaos_py_docs.md)

### `Exception`

```
        #                 infinity_obj.drop_snapshot(snapshot.name)
        # except Exception as e:
        #     pass
```

[↑ Back to docs](test_chaos_py_docs.md)

### `each`

```
    def test_chaos(self, get_infinity_connection_pool):
        # Reset statistics at the beginning of each test
        global snapshot_stats, operat...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `ef_construction`

```
                                         "M": "16",
                                         "ef_construction": "50",
                                ...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `elapsed`

```
    while time.time() < end_time:
        # Calculate elapsed time
        elapsed_time = time.time() - start_time
```

[↑ Back to docs](test_chaos_py_docs.md)

### `elapsed_time`

```
        # Calculate elapsed time
        elapsed_time = time.time() - start_time
        # rand_v = random.randint(0, 5)
```

[↑ Back to docs](test_chaos_py_docs.md)

### `elif`

```
                time.sleep(1)
            elif rand_v == 1:
                delete(table_obj)
```

[↑ Back to docs](test_chaos_py_docs.md)

### `else`

```
#                 snapshot_stats['create_success'] += 1
#         else:
#             with snapshot_stats_lock:
```

[↑ Back to docs](test_chaos_py_docs.md)

### `end_time`

```
        threads = []
        end_time = time.time() + kRunningTime
        print(f"Starting chaos test for {kRunningTime} seconds with {kNumThread} th...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `enwiki_99`

```
TEST_DATA_DIR = "/test/data/"
fulltext_file_path = os.getcwd() + TEST_DATA_DIR + "csv/enwiki_99.csv"
vector_file_path = os.getcwd() + TEST_DATA_DIR + ...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `error_code`

```
        res = db_obj.drop_table("chaos_test", ConflictType.Ignore)
        assert res.error_code == ErrorCode.OK
        table_obj = db_obj.create_tab...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `errors`

```
from infinity.common import ConflictType
from infinity.errors import ErrorCode
from infinity.connection_pool import ConnectionPool
```

[↑ Back to docs](test_chaos_py_docs.md)

### `except`

```
        #                 infinity_obj.drop_snapshot(snapshot.name)
        # except Exception as e:
        #     pass
```

[↑ Back to docs](test_chaos_py_docs.md)

### `exist`

```
#
#             # Drop the current table if it exists
#             try:
```

[↑ Back to docs](test_chaos_py_docs.md)

### `exists`

```
#
#             # Drop the current table if it exists
#             try:
```

[↑ Back to docs](test_chaos_py_docs.md)

### `extra_result`

```
    global operation_stats
    res, extra_result = table_obj.output(["index", "body", "other_vector", "_row_id", "_score"]).match_text(
        "body^...
```

[↑ Back to docs](test_chaos_py_docs.md)


## F

### `Failed`

```
        print("="*60)
        print(f"Create Snapshot - Success: {snapshot_stats['create_success']}, Failed: {snapshot_stats['create_failed']}")
     ...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `First`

```
            #     if(elapsed_time <= 20):
            #         # First create snapshot
            #         snapshot_name = f"chaos_snapshot_{thread...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `FullText`

```
                                     index.IndexInfo("body",
                                                     index.IndexType.FullText))
        a...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `Fulltext`

```
        print(f"Update Operations: {operation_stats['update_count']}")
        print(f"Fulltext Search Operations: {operation_stats['search_fulltext_c...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `fails`

```
        except Exception as e:
            # If any operation fails, try to get the table object again
            try:
```

[↑ Back to docs](test_chaos_py_docs.md)

### `final`

```
        
        # Print final statistics
        print("\n" + "="*60)
```

[↑ Back to docs](test_chaos_py_docs.md)

### `first`

```
                time.sleep(0.01)
            # elif rand_v == 5:  # Only in first 10 seconds
            #     # Combined operation: create snapshot t...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `float`

```
        table_obj = db_obj.create_table("chaos_test", {
            "index": {"type": "int"}, "body": {"type": "varchar"}, "other_vector": {"type": "v...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `for`

```

# Global counters for snapshot operations
snapshot_stats = {
```

[↑ Back to docs](test_chaos_py_docs.md)

### `from`

```
import random
from threading import Thread
from infinity.common import ConflictType
```

[↑ Back to docs](test_chaos_py_docs.md)

### `fulltext_file_path`

```
TEST_DATA_DIR = "/test/data/"
fulltext_file_path = os.getcwd() + TEST_DATA_DIR + "csv/enwiki_99.csv"
vector_file_path = os.getcwd() + TEST_DATA_DIR + ...
```

[↑ Back to docs](test_chaos_py_docs.md)


## G

### `Global`

```

# Global counters for snapshot operations
snapshot_stats = {
```

[↑ Back to docs](test_chaos_py_docs.md)

### `get`

```
TEST_DATA_DIR = "/test/data/"
fulltext_file_path = os.getcwd() + TEST_DATA_DIR + "csv/enwiki_99.csv"
vector_file_path = os.getcwd() + TEST_DATA_DIR + ...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `get_conn`

```
        connection_pool = get_infinity_connection_pool
        infinity_obj = connection_pool.get_conn()
        db_obj = infinity_obj.get_database("d...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `get_database`

```
        infinity_obj = connection_pool.get_conn()
        db_obj = infinity_obj.get_database("default_db")

```

[↑ Back to docs](test_chaos_py_docs.md)

### `get_infinity_connection_pool`

```
    # @pytest.mark.skip(reason="To pass benchmark, use wrong row count in knn scan")
    def test_chaos(self, get_infinity_connection_pool):
        #...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `get_infinity_obj`

```
#         # List available snapshots
#         snapshots_res = db_obj.get_infinity_obj().list_snapshots()
#         if snapshots_res.error_code == Err...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `get_table`

```
            # try:
            table_obj = db_obj.get_table("chaos_test")
            # except:
```

[↑ Back to docs](test_chaos_py_docs.md)

### `getcwd`

```
TEST_DATA_DIR = "/test/data/"
fulltext_file_path = os.getcwd() + TEST_DATA_DIR + "csv/enwiki_99.csv"
vector_file_path = os.getcwd() + TEST_DATA_DIR + ...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `global`

```
        # Reset statistics at the beginning of each test
        global snapshot_stats, operation_stats
        with snapshot_stats_lock:
```

[↑ Back to docs](test_chaos_py_docs.md)


## H

### `Hnsw`

```
        res = table_obj.create_index("other_index",
                                     index.IndexInfo("other_vector", index.IndexType.Hnsw,{
      ...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `harmful`

```
    res, extra_result = table_obj.output(["index", "body", "other_vector", "_row_id", "_score"]).match_text(
        "body^5", "harmful chemical", 3)....
```

[↑ Back to docs](test_chaos_py_docs.md)

### `header`

```
    column_names = ["doctitle", "docdate", "body"]
    df_fulltext = pandas.read_csv(fulltext_file_path, delimiter="\t", header=None, names=column_nam...
```

[↑ Back to docs](test_chaos_py_docs.md)


## I

### `Ignore`

```

        res = db_obj.drop_table("chaos_test", ConflictType.Ignore)
        assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_chaos_py_docs.md)

### `IndexInfo`

```
        res = table_obj.create_index("body_index",
                                     index.IndexInfo("body",
                                      ...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `IndexType`

```
                                     index.IndexInfo("body",
                                                     index.IndexType.FullText))
        a...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `Insert`

```
        print("="*60)
        print(f"Insert Operations: {operation_stats['insert_count']}")
        print(f"Delete Operations: {operation_stats['dele...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `ignore_index`

```
    print(df_vector)
    df_fulltext = pandas.concat([df_fulltext] * int(data_size / 10), ignore_index=True)
    df_vector = pandas.concat([df_vector]...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `import`

```
import os
import time
```

[↑ Back to docs](test_chaos_py_docs.md)

### `index`

```

import infinity.index as index
import pandas
```

[↑ Back to docs](test_chaos_py_docs.md)

### `infinity`

```

import infinity.index as index
import pandas
```

[↑ Back to docs](test_chaos_py_docs.md)

### `infinity_obj`

```
        connection_pool = get_infinity_connection_pool
        infinity_obj = connection_pool.get_conn()
        db_obj = infinity_obj.get_database("d...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `insert`

```
data_size = 100000
insert_delete_size = 100

```

[↑ Back to docs](test_chaos_py_docs.md)

### `insert_count`

```
operation_stats = {
    'insert_count': 0,
    'delete_count': 0,
```

[↑ Back to docs](test_chaos_py_docs.md)

### `insert_delete_size`

```
data_size = 100000
insert_delete_size = 100

```

[↑ Back to docs](test_chaos_py_docs.md)

### `int`

```
        table_obj = db_obj.create_table("chaos_test", {
            "index": {"type": "int"}, "body": {"type": "varchar"}, "other_vector": {"type": "v...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `items`

```
    data = {key: list(value.values())
            for key, value in df.to_dict().items()}
    return data
```

[↑ Back to docs](test_chaos_py_docs.md)


## J

### `join`

```
        for i in range(len(threads)):
            threads[i].join()
        print(f"Chaos test completed in {time.time() - (end_time - kRunningTime):....
```

[↑ Back to docs](test_chaos_py_docs.md)


## K

### `key`

```
    print(df.dtypes)
    data = {key: list(value.values())
            for key, value in df.to_dict().items()}
```

[↑ Back to docs](test_chaos_py_docs.md)

### `knn`

```
fulltext_file_path = os.getcwd() + TEST_DATA_DIR + "csv/enwiki_99.csv"
vector_file_path = os.getcwd() + TEST_DATA_DIR + "csv/pysdk_test_knn.csv"
kRunn...
```

[↑ Back to docs](test_chaos_py_docs.md)


## L

### `List`

```
#     try:
#         # List available snapshots
#         snapshots_res = db_obj.get_infinity_obj().list_snapshots()
```

[↑ Back to docs](test_chaos_py_docs.md)

### `Lock`

```
from infinity.connection_pool import ConnectionPool
from threading import Lock

```

[↑ Back to docs](test_chaos_py_docs.md)

### `len`

```
            threads.append(Thread(target=random_exec, args=[connection_pool, data, end_time, i]))
        for i in range(len(threads)):
            th...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `list`

```
        # try:
        #     snapshots_res = infinity_obj.list_snapshots()
        #     if snapshots_res.error_code == ErrorCode.OK:
```

[↑ Back to docs](test_chaos_py_docs.md)

### `list_snapshots`

```
        # try:
        #     snapshots_res = infinity_obj.list_snapshots()
        #     if snapshots_res.error_code == ErrorCode.OK:
```

[↑ Back to docs](test_chaos_py_docs.md)

### `logic`

```
    
    # Track start time for timing logic
    start_time = time.time()
```

[↑ Back to docs](test_chaos_py_docs.md)


## M

### `mark`

```
class TestIndexParallel:
    # @pytest.mark.skip(reason="To pass benchmark, use wrong row count in knn scan")
    def test_chaos(self, get_infinity_co...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `match_dense`

```
    global operation_stats
    res, extra_result = table_obj.output(["*"]).match_dense("other_vector", [2] * 4, "float", "l2", 3).to_pl()
    with ope...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `match_text`

```
    global operation_stats
    res, extra_result = table_obj.output(["index", "body", "other_vector", "_row_id", "_score"]).match_text(
        "body^...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `merge`

```
    df_vector = df_vector.reset_index()
    df = pandas.merge(df_vector, df_fulltext, on='index')
    df["body"] = df["body"].astype(str)
```

[↑ Back to docs](test_chaos_py_docs.md)

### `metric`

```
                                         "ef_construction": "50",
                                         "metric": "l2"
                            ...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `min`

```
        print(f"Drop Table - Success: {snapshot_stats['drop_success']}, Failed: {snapshot_stats['drop_failed']}")
        print(f"Combined Create+Drop...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `more`

```
        operation_stats['search_fulltext_count'] += 1
    # Add sleep to allow more snapshot operations
    time.sleep(0.03)
```

[↑ Back to docs](test_chaos_py_docs.md)


## N

### `None`

```
    column_names = ["doctitle", "docdate", "body"]
    df_fulltext = pandas.read_csv(fulltext_file_path, delimiter="\t", header=None, names=column_nam...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `name`

```
        #         for snapshot in snapshots_res.snapshots:
        #             if snapshot.name.startswith("chaos_snapshot_"):
        #            ...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `names`

```
def read_out_data():
    column_names = ["doctitle", "docdate", "body"]
    df_fulltext = pandas.read_csv(fulltext_file_path, delimiter="\t", header=N...
```

[↑ Back to docs](test_chaos_py_docs.md)


## O

### `OPERATION`

```
        print("\n" + "="*60)
        print("📊 SNAPSHOT OPERATION STATISTICS")
        print("="*60)
```

[↑ Back to docs](test_chaos_py_docs.md)

### `Only`

```
                time.sleep(0.01)
            # elif rand_v == 5:  # Only in first 10 seconds
            #     # Combined operation: create snapshot t...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `Operations`

```
        print(f"Drop Table - Success: {snapshot_stats['drop_success']}, Failed: {snapshot_stats['drop_failed']}")
        print(f"Combined Create+Drop...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `object`

```
        except Exception as e:
            # If any operation fails, try to get the table object again
            try:
```

[↑ Back to docs](test_chaos_py_docs.md)

### `operation`

```

# Global counters for snapshot operations
snapshot_stats = {
```

[↑ Back to docs](test_chaos_py_docs.md)

### `operation_stats`

```
# Global counters for data operations
operation_stats = {
    'insert_count': 0,
```

[↑ Back to docs](test_chaos_py_docs.md)

### `operation_stats_lock`

```
}
operation_stats_lock = Lock()

```

[↑ Back to docs](test_chaos_py_docs.md)

### `operations`

```

# Global counters for snapshot operations
snapshot_stats = {
```

[↑ Back to docs](test_chaos_py_docs.md)

### `other_index`

```
        assert res.error_code == ErrorCode.OK
        res = table_obj.create_index("other_index",
                                     index.IndexInfo...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `other_vector`

```
        table_obj = db_obj.create_table("chaos_test", {
            "index": {"type": "int"}, "body": {"type": "varchar"}, "other_vector": {"type": "v...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `output`

```
    global operation_stats
    res, extra_result = table_obj.output(["index", "body", "other_vector", "_row_id", "_score"]).match_text(
        "body^...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `overwhelming`

```
        
        # Small delay to prevent overwhelming the system
        time.sleep(0.005)
```

[↑ Back to docs](test_chaos_py_docs.md)


## P

### `Pick`

```
#         if snapshots_res.error_code == ErrorCode.OK and snapshots_res.snapshots:
#             # Pick a random snapshot
#             snapshot = ran...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `Print`

```
        
        # Print final statistics
        print("\n" + "="*60)
```

[↑ Back to docs](test_chaos_py_docs.md)

### `pandas`

```
import infinity.index as index
import pandas
import pytest
```

[↑ Back to docs](test_chaos_py_docs.md)

### `pass`

```
class TestIndexParallel:
    # @pytest.mark.skip(reason="To pass benchmark, use wrong row count in knn scan")
    def test_chaos(self, get_infinity_co...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `pos`

```
    try:
        pos = random.randint(0, int(data_size / insert_delete_size) - 1)
        value = []
```

[↑ Back to docs](test_chaos_py_docs.md)

### `prevent`

```
        
        # Small delay to prevent overwhelming the system
        time.sleep(0.005)
```

[↑ Back to docs](test_chaos_py_docs.md)

### `print`

```
        end_time = time.time() + kRunningTime
        print(f"Starting chaos test for {kRunningTime} seconds with {kNumThread} threads")
        for i...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `pysdk_test_knn`

```
fulltext_file_path = os.getcwd() + TEST_DATA_DIR + "csv/enwiki_99.csv"
vector_file_path = os.getcwd() + TEST_DATA_DIR + "csv/pysdk_test_knn.csv"
kRunn...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `pytest`

```
import pandas
import pytest
import random
```

[↑ Back to docs](test_chaos_py_docs.md)


## R

### `Rate`

```
            create_rate = (snapshot_stats['create_success'] / total_create) * 100
            print(f"Create Snapshot Success Rate: {create_rate:.1f}%...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `Reset`

```
    def test_chaos(self, get_infinity_connection_pool):
        # Reset statistics at the beginning of each test
        global snapshot_stats, operat...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `Restore`

```
        print(f"Create Snapshot - Success: {snapshot_stats['create_success']}, Failed: {snapshot_stats['create_failed']}")
        print(f"Restore Sna...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `rand_v`

```
        elapsed_time = time.time() - start_time
        # rand_v = random.randint(0, 5)
        rand_v = random.randint(0, 4)
```

[↑ Back to docs](test_chaos_py_docs.md)

### `randint`

```
    try:
        pos = random.randint(0, int(data_size / insert_delete_size) - 1)
        value = []
```

[↑ Back to docs](test_chaos_py_docs.md)

### `random`

```
import pytest
import random
from threading import Thread
```

[↑ Back to docs](test_chaos_py_docs.md)

### `random_exec`

```
        for i in range(kNumThread):
            threads.append(Thread(target=random_exec, args=[connection_pool, data, end_time, i]))
        for i in...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `range`

```
        print(f"Starting chaos test for {kRunningTime} seconds with {kNumThread} threads")
        for i in range(kNumThread):
            threads.app...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `rates`

```
        
        # Calculate success rates
        total_create = snapshot_stats['create_success'] + snapshot_stats['create_failed']
```

[↑ Back to docs](test_chaos_py_docs.md)

### `read_csv`

```
    column_names = ["doctitle", "docdate", "body"]
    df_fulltext = pandas.read_csv(fulltext_file_path, delimiter="\t", header=None, names=column_nam...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `read_out_data`

```
        
        data = read_out_data()
        connection_pool = get_infinity_connection_pool
```

[↑ Back to docs](test_chaos_py_docs.md)

### `reason`

```
class TestIndexParallel:
    # @pytest.mark.skip(reason="To pass benchmark, use wrong row count in knn scan")
    def test_chaos(self, get_infinity_co...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `release_conn`

```
        assert res.error_code == ErrorCode.OK
        connection_pool.release_conn(infinity_obj)

```

[↑ Back to docs](test_chaos_py_docs.md)

### `res`

```
    'create_failed': 0,
    'restore_success': 0,
    'restore_failed': 0,
```

[↑ Back to docs](test_chaos_py_docs.md)

### `reset_index`

```
    df_vector = pandas.concat([df_vector] * int(data_size / 10), ignore_index=True)
    df_fulltext = df_fulltext.reset_index()
    df_vector = df_vec...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `restore`

```
    'create_failed': 0,
    'restore_success': 0,
    'restore_failed': 0,
```

[↑ Back to docs](test_chaos_py_docs.md)

### `restore_failed`

```
    'restore_success': 0,
    'restore_failed': 0,
    'drop_success': 0,
```

[↑ Back to docs](test_chaos_py_docs.md)

### `restore_rate`

```
        if total_restore > 0:
            restore_rate = (snapshot_stats['restore_success'] / total_restore) * 100
            print(f"Restore Snapsho...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `restore_snapshot`

```
#
# def restore_snapshot(db_obj, thread_id):
#     """Restore a table from snapshot"""
```

[↑ Back to docs](test_chaos_py_docs.md)

### `restore_success`

```
    'create_failed': 0,
    'restore_success': 0,
    'restore_failed': 0,
```

[↑ Back to docs](test_chaos_py_docs.md)

### `restore_table_snapshot`

```
#             # Restore from snapshot
#             res = db_obj.restore_table_snapshot(snapshot_name)
#             if res.error_code == ErrorCode.OK...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `return`

```
            for key, value in df.to_dict().items()}
    return data

```

[↑ Back to docs](test_chaos_py_docs.md)

### `row`

```
class TestIndexParallel:
    # @pytest.mark.skip(reason="To pass benchmark, use wrong row count in knn scan")
    def test_chaos(self, get_infinity_co...
```

[↑ Back to docs](test_chaos_py_docs.md)


## S

### `SNAPSHOT`

```
        print("\n" + "="*60)
        print("📊 SNAPSHOT OPERATION STATISTICS")
        print("="*60)
```

[↑ Back to docs](test_chaos_py_docs.md)

### `STATISTICS`

```
        print("\n" + "="*60)
        print("📊 SNAPSHOT OPERATION STATISTICS")
        print("="*60)
```

[↑ Back to docs](test_chaos_py_docs.md)

### `Search`

```
        print(f"Update Operations: {operation_stats['update_count']}")
        print(f"Fulltext Search Operations: {operation_stats['search_fulltext_c...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `Small`

```
        
        # Small delay to prevent overwhelming the system
        time.sleep(0.005)
```

[↑ Back to docs](test_chaos_py_docs.md)

### `Snapshot`

```
        print("="*60)
        print(f"Create Snapshot - Success: {snapshot_stats['create_success']}, Failed: {snapshot_stats['create_failed']}")
     ...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `Starting`

```
        end_time = time.time() + kRunningTime
        print(f"Starting chaos test for {kRunningTime} seconds with {kNumThread} threads")
        for i...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `Success`

```
        print("="*60)
        print(f"Create Snapshot - Success: {snapshot_stats['create_success']}, Failed: {snapshot_stats['create_failed']}")
     ...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `scan`

```
class TestIndexParallel:
    # @pytest.mark.skip(reason="To pass benchmark, use wrong row count in knn scan")
    def test_chaos(self, get_infinity_co...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `search_fulltext`

```
    'update_count': 0,
    'search_fulltext_count': 0,
    'search_vector_count': 0
```

[↑ Back to docs](test_chaos_py_docs.md)

### `search_fulltext_count`

```
    'update_count': 0,
    'search_fulltext_count': 0,
    'search_vector_count': 0
```

[↑ Back to docs](test_chaos_py_docs.md)

### `search_vector`

```
    'search_fulltext_count': 0,
    'search_vector_count': 0
}
```

[↑ Back to docs](test_chaos_py_docs.md)

### `search_vector_count`

```
    'search_fulltext_count': 0,
    'search_vector_count': 0
}
```

[↑ Back to docs](test_chaos_py_docs.md)

### `seconds`

```
        end_time = time.time() + kRunningTime
        print(f"Starting chaos test for {kRunningTime} seconds with {kNumThread} threads")
        for i...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `self`

```
    # @pytest.mark.skip(reason="To pass benchmark, use wrong row count in knn scan")
    def test_chaos(self, get_infinity_connection_pool):
        #...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `skip`

```
class TestIndexParallel:
    # @pytest.mark.skip(reason="To pass benchmark, use wrong row count in knn scan")
    def test_chaos(self, get_infinity_co...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `sleep`

```
        operation_stats['search_fulltext_count'] += 1
    # Add sleep to allow more snapshot operations
    time.sleep(0.03)
```

[↑ Back to docs](test_chaos_py_docs.md)

### `snapshot`

```

# Global counters for snapshot operations
snapshot_stats = {
```

[↑ Back to docs](test_chaos_py_docs.md)

### `snapshot_name`

```
#     try:
#         snapshot_name = f"chaos_snapshot_{thread_id}_{random.randint(1, 1000)}"
#         res = db_obj.create_table_snapshot(snapshot_nam...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `snapshot_stats`

```
# Global counters for snapshot operations
snapshot_stats = {
    'create_success': 0,
```

[↑ Back to docs](test_chaos_py_docs.md)

### `snapshot_stats_lock`

```
}
snapshot_stats_lock = Lock()

```

[↑ Back to docs](test_chaos_py_docs.md)

### `snapshots`

```
        
        # Clean up any snapshots created during the test
        # try:
```

[↑ Back to docs](test_chaos_py_docs.md)

### `snapshots_res`

```
        # try:
        #     snapshots_res = infinity_obj.list_snapshots()
        #     if snapshots_res.error_code == ErrorCode.OK:
```

[↑ Back to docs](test_chaos_py_docs.md)

### `start`

```
        for i in range(len(threads)):
            threads[i].start()
        for i in range(len(threads)):
```

[↑ Back to docs](test_chaos_py_docs.md)

### `start_time`

```
    # Track start time for timing logic
    start_time = time.time()
    test_duration = kRunningTime
```

[↑ Back to docs](test_chaos_py_docs.md)

### `startswith`

```
        #         for snapshot in snapshots_res.snapshots:
        #             if snapshot.name.startswith("chaos_snapshot_"):
        #            ...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `statistics`

```
    def test_chaos(self, get_infinity_connection_pool):
        # Reset statistics at the beginning of each test
        global snapshot_stats, operat...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `str`

```
                                         "M": "16",
                                         "ef_construction": "50",
                                ...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `succeeded`

```
            #                 snapshot_stats['create_success'] += 1
            #             # Only drop table if snapshot creation succeeded
       ...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `success`

```
snapshot_stats = {
    'create_success': 0,
    'create_failed': 0,
```

[↑ Back to docs](test_chaos_py_docs.md)

### `successful`

```
        print(f"Drop Table - Success: {snapshot_stats['drop_success']}, Failed: {snapshot_stats['drop_failed']}")
        print(f"Combined Create+Drop...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `system`

```
        
        # Small delay to prevent overwhelming the system
        time.sleep(0.005)
```

[↑ Back to docs](test_chaos_py_docs.md)


## T

### `TEST_DATA_DIR`

```

TEST_DATA_DIR = "/test/data/"
fulltext_file_path = os.getcwd() + TEST_DATA_DIR + "csv/enwiki_99.csv"
```

[↑ Back to docs](test_chaos_py_docs.md)

### `Table`

```
        print(f"Restore Snapshot - Success: {snapshot_stats['restore_success']}, Failed: {snapshot_stats['restore_failed']}")
        print(f"Drop Tab...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `TestIndexParallel`

```

class TestIndexParallel:
    # @pytest.mark.skip(reason="To pass benchmark, use wrong row count in knn scan")
```

[↑ Back to docs](test_chaos_py_docs.md)

### `Thread`

```
import random
from threading import Thread
from infinity.common import ConflictType
```

[↑ Back to docs](test_chaos_py_docs.md)

### `Total`

```
                          operation_stats['search_vector_count'])
        print(f"Total Data Operations: {total_operations}")
        
```

[↑ Back to docs](test_chaos_py_docs.md)

### `Track`

```
    
    # Track start time for timing logic
    start_time = time.time()
```

[↑ Back to docs](test_chaos_py_docs.md)

### `True`

```
    print(df_vector)
    df_fulltext = pandas.concat([df_fulltext] * int(data_size / 10), ignore_index=True)
    df_vector = pandas.concat([df_vector]...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `Try`

```
    
    # Try to get the table, restore from snapshot if it doesn't exist
    
```

[↑ Back to docs](test_chaos_py_docs.md)

### `table`

```

        res = db_obj.drop_table("chaos_test", ConflictType.Ignore)
        assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_chaos_py_docs.md)

### `table_obj`

```
        assert res.error_code == ErrorCode.OK
        table_obj = db_obj.create_table("chaos_test", {
            "index": {"type": "int"}, "body": {"...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `target`

```
        for i in range(kNumThread):
            threads.append(Thread(target=random_exec, args=[connection_pool, data, end_time, i]))
        for i in...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `test`

```
import pandas
import pytest
import random
```

[↑ Back to docs](test_chaos_py_docs.md)

### `test_chaos`

```
    # @pytest.mark.skip(reason="To pass benchmark, use wrong row count in knn scan")
    def test_chaos(self, get_infinity_connection_pool):
        #...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `test_duration`

```
    start_time = time.time()
    test_duration = kRunningTime
    
```

[↑ Back to docs](test_chaos_py_docs.md)

### `the`

```
    def test_chaos(self, get_infinity_connection_pool):
        # Reset statistics at the beginning of each test
        global snapshot_stats, operat...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `then`

```
            # elif rand_v == 5:  # Only in first 10 seconds
            #     # Combined operation: create snapshot then drop table
            #     ...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `thread_id`

```

# def create_snapshot(db_obj, thread_id):
#     """Create a snapshot of the chaos_test table"""
```

[↑ Back to docs](test_chaos_py_docs.md)

### `threading`

```
import random
from threading import Thread
from infinity.common import ConflictType
```

[↑ Back to docs](test_chaos_py_docs.md)

### `threads`

```

        threads = []
        end_time = time.time() + kRunningTime
```

[↑ Back to docs](test_chaos_py_docs.md)

### `time`

```
import os
import time

```

[↑ Back to docs](test_chaos_py_docs.md)

### `timing`

```
    
    # Track start time for timing logic
    start_time = time.time()
```

[↑ Back to docs](test_chaos_py_docs.md)

### `to_dict`

```
    data = {key: list(value.values())
            for key, value in df.to_dict().items()}
    return data
```

[↑ Back to docs](test_chaos_py_docs.md)

### `to_pl`

```
    res, extra_result = table_obj.output(["index", "body", "other_vector", "_row_id", "_score"]).match_text(
        "body^5", "harmful chemical", 3)....
```

[↑ Back to docs](test_chaos_py_docs.md)

### `total_create`

```
        # Calculate success rates
        total_create = snapshot_stats['create_success'] + snapshot_stats['create_failed']
        total_restore = sn...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `total_drop`

```
        total_restore = snapshot_stats['restore_success'] + snapshot_stats['restore_failed']
        total_drop = snapshot_stats['drop_success'] + sna...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `total_operations`

```
        
        total_operations = (operation_stats['insert_count'] + operation_stats['delete_count'] + 
                          operation_stats['u...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `total_restore`

```
        total_create = snapshot_stats['create_success'] + snapshot_stats['create_failed']
        total_restore = snapshot_stats['restore_success'] + ...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `try`

```
        # Clean up any snapshots created during the test
        # try:
        #     snapshots_res = infinity_obj.list_snapshots()
```

[↑ Back to docs](test_chaos_py_docs.md)

### `type`

```
        table_obj = db_obj.create_table("chaos_test", {
            "index": {"type": "int"}, "body": {"type": "varchar"}, "other_vector": {"type": "v...
```

[↑ Back to docs](test_chaos_py_docs.md)


## U

### `Update`

```
        print(f"Delete Operations: {operation_stats['delete_count']}")
        print(f"Update Operations: {operation_stats['update_count']}")
        ...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `updata`

```

def updata(table_obj):
    global operation_stats
```

[↑ Back to docs](test_chaos_py_docs.md)

### `update`

```
    'delete_count': 0,
    'update_count': 0,
    'search_fulltext_count': 0,
```

[↑ Back to docs](test_chaos_py_docs.md)

### `update_count`

```
    'delete_count': 0,
    'update_count': 0,
    'search_fulltext_count': 0,
```

[↑ Back to docs](test_chaos_py_docs.md)

### `use`

```
class TestIndexParallel:
    # @pytest.mark.skip(reason="To pass benchmark, use wrong row count in knn scan")
    def test_chaos(self, get_infinity_co...
```

[↑ Back to docs](test_chaos_py_docs.md)


## V

### `Vector`

```
        print(f"Fulltext Search Operations: {operation_stats['search_fulltext_count']}")
        print(f"Vector Search Operations: {operation_stats['s...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `value`

```
    print(df.dtypes)
    data = {key: list(value.values())
            for key, value in df.to_dict().items()}
```

[↑ Back to docs](test_chaos_py_docs.md)

### `values`

```
    print(df.dtypes)
    data = {key: list(value.values())
            for key, value in df.to_dict().items()}
```

[↑ Back to docs](test_chaos_py_docs.md)

### `varchar`

```
        table_obj = db_obj.create_table("chaos_test", {
            "index": {"type": "int"}, "body": {"type": "varchar"}, "other_vector": {"type": "v...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `vector`

```
fulltext_file_path = os.getcwd() + TEST_DATA_DIR + "csv/enwiki_99.csv"
vector_file_path = os.getcwd() + TEST_DATA_DIR + "csv/pysdk_test_knn.csv"
kRunn...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `vector_file_path`

```
fulltext_file_path = os.getcwd() + TEST_DATA_DIR + "csv/enwiki_99.csv"
vector_file_path = os.getcwd() + TEST_DATA_DIR + "csv/pysdk_test_knn.csv"
kRunn...
```

[↑ Back to docs](test_chaos_py_docs.md)


## W

### `while`

```
    
    while time.time() < end_time:
        # Calculate elapsed time
```

[↑ Back to docs](test_chaos_py_docs.md)

### `with`

```
        global snapshot_stats, operation_stats
        with snapshot_stats_lock:
            snapshot_stats = {
```

[↑ Back to docs](test_chaos_py_docs.md)

### `wrong`

```
class TestIndexParallel:
    # @pytest.mark.skip(reason="To pass benchmark, use wrong row count in knn scan")
    def test_chaos(self, get_infinity_co...
```

[↑ Back to docs](test_chaos_py_docs.md)


## _

### `_row_id`

```
    global operation_stats
    res, extra_result = table_obj.output(["index", "body", "other_vector", "_row_id", "_score"]).match_text(
        "body^...
```

[↑ Back to docs](test_chaos_py_docs.md)

### `_score`

```
    global operation_stats
    res, extra_result = table_obj.output(["index", "body", "other_vector", "_row_id", "_score"]).match_text(
        "body^...
```

[↑ Back to docs](test_chaos_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
