# Keywords Index: test_table_snapshot.py

**Source:** `python/test_pysdk/test_table_snapshot.py`
**Total Keywords:** 500

---


## A

### `AND`

```
        #     # Complex filter query
        #     complex_result, extra_result = restored_table.output(["count(*)"]).filter("age > 30 AND salary > 50...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Add`

```

            # Add a new index
            new_index_result = restored_table.create_index("idx_test_new",
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `All`

```

        print(f"=== All functionality tests passed for {table_name} ===\n")
        return True
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Args`

```
        
        Args:
            table_name: Name of the restored table to test
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Attempt`

```
                    return snapshot_result
                print(f"Attempt {attempt + 1}: Checkpoint exception, retrying in {retry_delay}s...")
      ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Available`

```
        print(f"Looking for snapshot: {snapshot_name}")
        print(f"Available snapshots: {[s.name for s in snapshots]}")
        print(f"Error cod...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `abspath`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `actual_count`

```
            count_result, _ = table_obj.output(["count(*)"]).to_df()
            actual_count = count_result.iloc[0, 0]
            print(f"Expected t...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `actual_inserted`

```
        self._create_indexes(table_obj)
        actual_inserted = self.insert_comprehensive_data(table_obj, 100)
        print(f"Successfully inserted...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `actually`

```
            actual_count = count_result.iloc[0, 0]
            print(f"Expected to insert {num_rows} rows, actually inserted {actual_count} rows")
   ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `add`

```
        Comprehensive test to verify that a restored table functions normally.
        Tests all major operations: search, insert, drop indexes, add i...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `add_columns`

```
            # Add a test column first
            add_columns_result = restored_table.add_columns({"test_col": {"type": "int", "default": 0}})
       ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `add_columns_result`

```
            # Add a test column first
            add_columns_result = restored_table.add_columns({"test_col": {"type": "int", "default": 0}})
       ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `added`

```

            # Verify column was added by checking the full table structure
            try:
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `after`

```
    # Disable automatic checkpoint for the test as snapshot is conflicted with checkpoint.
    # Restore checkpoint_interval config after the test.
  ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `age`

```
                "name": "test_insert_user",
                "age": 25,
                "salary": 75000.0,
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `all`

```
        """
        Comprehensive test to verify that a restored table functions normally.
        Tests all major operations: search, insert, drop in...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `already`

```
        """Create various types of indexes"""
        # Primary key is already created
        # Secondary indexes
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `amount`

```

        # Create table and insert large amount of data
        table_obj = self.create_comprehensive_table(table_name)
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `and`

```
from infinity.errors import ErrorCode
import random
import time
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `append`

```
            }
            data.append(row)

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `are`

```
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `assert`

```
    res = request.cls.infinity_obj.show_config("checkpoint_interval")
    assert res.error_code == ErrorCode.OK
    old_checkpoint_interval = res.conf...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `attempt`

```
        snapshot_result = InfinityException(ErrorCode.OK, "")
        for attempt in range(max_retries):
            try:
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `automatic`

```

    # Disable automatic checkpoint for the test as snapshot is conflicted with checkpoint.
    # Restore checkpoint_interval config after the test.
```

[↑ Back to docs](test_table_snapshot_py_docs.md)


## B

### `BMP`

```

        # BMP index
        table_obj.create_index("idx_vector_bmp", index.IndexInfo("sparse_col", index.IndexType.BMP,
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Basic`

```
        snapshot_result = self.create_snapshot_with_retry(db_obj, snapshot_name, table_name)
        self.handle_snapshot_result(snapshot_result, "Bas...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Batch`

```
                else:
                    print(f"Warning: Batch insertion failed with error: {result.error_msg}")
            except Exception as e:
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `basic`

```

        # 1. Verify basic table structure and data
        print("1. Verifying table structure and data...")
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `basic_snapshot`

```
    #     """Test basic snapshot create, list, drop operations"""
    #     table_name = f"test_basic_snapshot{suffix}"
    #     snapshot_name = f"ba...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `batch`

```

        # Insert in batches with verification
        batch_size = 100
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `batch_size`

```
        # Insert in batches with verification
        batch_size = 100
        successful_insertions = 0
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `batches`

```

        # Insert in batches with verification
        batch_size = 100
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `before`

```

    #     # Drop original tables before restore to ensure clean restoration
    #     print(f"Dropping {num_tables} original tables...")
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `being`

```
    # def test_multithread_snapshot_with_modifications(self, suffix):
    #     """Test snapshot creation and restore while table is being modified by...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `block_size`

```
        table_obj.create_index("idx_vector_bmp", index.IndexInfo("sparse_col", index.IndexType.BMP,
                                                  ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `bool`

```
            "salary": {"type": "float64"},
            "is_active": {"type": "bool"},
            "vector_col": {"type": "vector,1,float"},
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `break`

```
    #                     print(f"Insert thread error: {e}")
    #                     break

```

[↑ Back to docs](test_table_snapshot_py_docs.md)


## C

### `CHECKPOINTING`

```
            return True
        elif snapshot_result.error_code == ErrorCode.CHECKPOINTING:
            if skip_on_checkpoint:
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Check`

```
                    return snapshot_result
                print(f"Attempt {attempt + 1}: Checkpoint exception, retrying in {retry_delay}s...")
      ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Checkpoint`

```
                    return snapshot_result
                print(f"Attempt {attempt + 1}: Checkpoint exception, retrying in {retry_delay}s...")
      ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Class`

```

    # Class-level retry configuration
    DEFAULT_MAX_RETRIES = 3
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Clean`

```

            # Clean up
            self.infinity_obj.drop_snapshot(snapshot_name)
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Cleanup`

```

        # Cleanup
        try:
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Column`

```
                column_names = columns_result["name"].to_list()
                print(f"   Column add verification: OK - table has {len(column_names)}...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Complex`

```
        # try:
        #     # Complex filter query
        #     complex_result, extra_result = restored_table.output(["count(*)"]).filter("age > 30 ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Comprehensive`

```
class TestSnapshot:
    """Comprehensive snapshot testing for Infinity database with retry logic for snapshot creation (checkpoint handling)"""

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `ConflictType`

```
from common import common_values
from infinity.common import ConflictType, InfinityException, SparseVector
import infinity
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Continuous`

```

    #         # Thread 1: Continuous data insertion with unique IDs
    #         def insert_thread():
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Could`

```
        except Exception as e:
            print(f"Warning: Could not verify row count: {e}")

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Count`

```
        try:
            # Count rows using fast count query instead of fetching all data
            count_result, extra_result = restored_table.outp...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Create`

```
    def create_comprehensive_table(self, table_name: str):
        """Create a table with all data types and indexes"""
        table_schema = {
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Creating`

```
    #     # Create snapshots for all tables concurrently
    #     print(f"Creating {num_tables} snapshots concurrently...")
    #     with concurrent...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `characters`

```

        # Test with special characters in snapshot name
        special_names = [
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `checking`

```

            # Verify column was added by checking the full table structure
            try:
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `checkpoint`

```

    # Disable automatic checkpoint for the test as snapshot is conflicted with checkpoint.
    # Restore checkpoint_interval config after the test.
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `checkpoint_interval`

```
    # Disable automatic checkpoint for the test as snapshot is conflicted with checkpoint.
    # Restore checkpoint_interval config after the test.
  ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `checkpointing`

```
            if skip_on_checkpoint:
                pytest.skip(f"{operation_name} failed due to checkpointing: {snapshot_result.error_msg}")
         ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `choice`

```
                "salary": random.uniform(30000, 150000),
                "is_active": random.choice([True, False]),
                "vector_col": [ran...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `class`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `clean`

```

    #     # Drop original tables before restore to ensure clean restoration
    #     print(f"Dropping {num_tables} original tables...")
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `cls`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
    else:
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `code`

```
    res = request.cls.infinity_obj.show_config("checkpoint_interval")
    assert res.error_code == ErrorCode.OK
    old_checkpoint_interval = res.conf...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `column`

```
        Comprehensive test to verify that a restored table functions normally.
        Tests all major operations: search, insert, drop indexes, add i...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `column_names`

```
            columns_result = restored_table.show_columns()
            column_names = columns_result["name"].to_list()  # Get column names from polars...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `columns`

```
        Comprehensive test to verify that a restored table functions normally.
        Tests all major operations: search, insert, drop indexes, add i...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `columns_result`

```
            # Get column names from table metadata instead of fetching data
            columns_result = restored_table.show_columns()
            col...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `common`

```
import pytest
from common import common_values
from infinity.common import ConflictType, InfinityException, SparseVector
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `common_values`

```
import pytest
from common import common_values
from infinity.common import ConflictType, InfinityException, SparseVector
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `complete`

```
        if snapshot_result.error_code == ErrorCode.OK:
            print(f"{operation_name} completed successfully")
            return True
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `completed`

```
        if snapshot_result.error_code == ErrorCode.OK:
            print(f"{operation_name} completed successfully")
            return True
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `complex`

```

        # 7. Test complex queries
        # TODO: test after fix
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `complex_result`

```
        #     # Complex filter query
        #     complex_result, extra_result = restored_table.output(["count(*)"]).filter("age > 30 AND salary > 50...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `comprehensive`

```

    def create_comprehensive_table(self, table_name: str):
        """Create a table with all data types and indexes"""
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `compress`

```
        table_obj.create_index("idx_vector_bmp", index.IndexInfo("sparse_col", index.IndexType.BMP,
                                                  ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `compress_type`

```
        table_obj.create_index("idx_vector_bmp", index.IndexInfo("sparse_col", index.IndexType.BMP,
                                                  ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `concurrency_snapshot`

```
    #     table_name = f"test_concurrency{self.suffix}"
    #     snapshot_name = f"concurrency_snapshot{self.suffix}"

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `concurrent`

```
    # def test_snapshot_concurrency(self):
    #     """Test concurrent snapshot operations"""
    #     table_name = f"test_concurrency{self.suffix}"
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `concurrently`

```

    #     # Create snapshots for all tables concurrently
    #     print(f"Creating {num_tables} snapshots concurrently...")
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `conditions`

```

    def test_snapshot_error_conditions(self):
        """Test error conditions for snapshot operations"""
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `config`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `config_value`

```
    assert res.error_code == ErrorCode.OK
    old_checkpoint_interval = res.config_value

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `configuration`

```

    # Class-level retry configuration
    DEFAULT_MAX_RETRIES = 3
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `conflict`

```

    # Disable automatic checkpoint for the test as snapshot is conflicted with checkpoint.
    # Restore checkpoint_interval config after the test.
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `conflicted`

```

    # Disable automatic checkpoint for the test as snapshot is conflicted with checkpoint.
    # Restore checkpoint_interval config after the test.
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `connect`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity.connect(uri)
    request.cls.uri = uri
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `consistent`

```
    def handle_snapshot_result(self, snapshot_result, operation_name="Snapshot operation", skip_on_checkpoint=True):
        """Handle snapshot operat...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `constraints`

```
        table_schema = {
            "id": {"type": "int", "constraints": ["primary key"]},
            "name": {"type": "varchar"},
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `conventions`

```

    def test_snapshot_naming_conventions(self, suffix):
        """Test snapshot with various naming conventions"""
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `coordination`

```

    #         # Shared state for coordination
    #         class TestState:
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `correctly`

```

    #     # Verify all restored tables work correctly
    #     print("Verifying restored tables...")
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `cosine`

```
        # Vector indexes
        # table_obj.create_index("idx_vector_hnsw", index.IndexInfo("vector_col", index.IndexType.Hnsw, {"metric": "cosine", ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `count`

```

    def verify_restored_table_functionality(self, table_name: str, db_obj, expected_row_count: int = None):
        """
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `count_result`

```
            # Count rows using fast count query instead of fetching all data
            count_result, extra_result = restored_table.output(["count(*)...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `create`

```
            # Add a new index
            new_index_result = restored_table.create_index("idx_test_new",
                                             ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `create_comprehensive_table`

```

    def create_comprehensive_table(self, table_name: str):
        """Create a table with all data types and indexes"""
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `create_database`

```
        # use new db
        # self.infinity_obj.create_database("test_large_dataset_db", ConflictType.Ignore)
        # db_obj = self.infinity_obj.ge...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `create_index`

```
            # Add a new index
            new_index_result = restored_table.create_index("idx_test_new",
                                             ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `create_results`

```
    #                   for table_name, _ in tables]
    #         create_results = [future.result() for future in futures]

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `create_snapshot`

```

    def create_snapshot_with_retry(self, db_obj, snapshot_name, table_name, max_retries=3, retry_delay=2) -> InfinityException:
        """Create sna...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `create_snapshot_for_table`

```
    #     # Define snapshot operations
    #     def create_snapshot_for_table(table_name):
    #         snapshot_name = f"stress_snapshot_{table_nam...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `create_snapshot_with_retry`

```

    def create_snapshot_with_retry(self, db_obj, snapshot_name, table_name, max_retries=3, retry_delay=2) -> InfinityException:
        """Create sna...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `create_table`

```
        db_obj.drop_table(table_name, ConflictType.Ignore)
        table_obj = db_obj.create_table(table_name, table_schema, ConflictType.Ignore)

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `create_table_snapshot`

```
    #     self.infinity_obj.flush_data()
    #     # snapshot_result = db_obj.create_table_snapshot(snapshot_name, table_name)

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `created`

```
            # print(f"   Final indexes: {final_response}")
            # assert 'idx_test_new' in final_response, "New index not created"
            ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `creating`

```
        """Test error conditions for snapshot operations"""
        # Test creating snapshot of non-existent table
        db_obj = self.infinity_obj....
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `creation`

```
class TestSnapshot:
    """Comprehensive snapshot testing for Infinity database with retry logic for snapshot creation (checkpoint handling)"""

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `current_dir`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `current_id`

```
    #                     with state.lock:
    #                         current_id = state.next_id
    #                         state.next_id += 1
```

[↑ Back to docs](test_table_snapshot_py_docs.md)


## D

### `DEFAULT_MAX_RETRIES`

```
    # Class-level retry configuration
    DEFAULT_MAX_RETRIES = 3
    DEFAULT_RETRY_DELAY = 2
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `DEFAULT_RETRY_DELAY`

```
    DEFAULT_MAX_RETRIES = 3
    DEFAULT_RETRY_DELAY = 2
    LARGE_TABLE_MAX_RETRIES = 5
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `DataFrame`

```
            columns_result = restored_table.show_columns()
            column_names = columns_result["name"].to_list()  # Get column names from polars...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Database`

```
            table_name: Name of the restored table to test
            db_obj: Database object
            expected_row_count: Expected number of rows...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Define`

```

    #     # Define snapshot operations
    #     def create_snapshot_for_table(table_name):
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Delete`

```
        try:
            # Delete the test row we inserted
            delete_result = restored_table.delete("id = 999999")
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Disable`

```

    # Disable automatic checkpoint for the test as snapshot is conflicted with checkpoint.
    # Restore checkpoint_interval config after the test.
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Don`

```
            print(f"   ERROR in column operations: {e}")
            # Don't raise here as column operations might not be supported

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Drop`

```

            # Drop an index if it exists
            if 'idx_name_fts' in existing_indexes:
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Dropped`

```
    #             db_obj.drop_table(table_name, ConflictType.Ignore)
    #             print(f"   Dropped table: {table_name}")
    #         except E...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Dropping`

```
    #     # Drop original tables before restore to ensure clean restoration
    #     print(f"Dropping {num_tables} original tables...")
    #     for...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `During`

```
    #                     print(f"Snapshot created successfully in {snapshot_time:.2f} seconds")
    #                     print(f"During snapshot cre...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `daemon`

```
    #             thread = threading.Thread(target=func)
    #             thread.daemon = True
    #             thread.start()
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `dashes`

```
            "snapshot_with_underscores",
            "snapshot-with-dashes",
            "snapshot123",
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `data`

```
class TestSnapshot:
    """Comprehensive snapshot testing for Infinity database with retry logic for snapshot creation (checkpoint handling)"""

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `database`

```
class TestSnapshot:
    """Comprehensive snapshot testing for Infinity database with retry logic for snapshot creation (checkpoint handling)"""

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `db_obj`

```

    def verify_restored_table_functionality(self, table_name: str, db_obj, expected_row_count: int = None):
        """
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `def`

```
@pytest.fixture(scope="class")
def http(request):
    return request.config.getoption("--http")
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `default`

```
            # Add a test column first
            add_columns_result = restored_table.add_columns({"test_col": {"type": "int", "default": 0}})
       ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `default_db`

```
        # Create table
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table(table_name, ConflictType.Ignore)
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `delay`

```

    def create_snapshot_with_retry(self, db_obj, snapshot_name, table_name, max_retries=3, retry_delay=2) -> InfinityException:
        """Create sna...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `delete`

```
        Comprehensive test to verify that a restored table functions normally.
        Tests all major operations: search, insert, drop indexes, add i...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `delete_count`

```
    #                 self.update_count = 0
    #                 self.delete_count = 0
    #                 self.index_count = 0
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `delete_id`

```
    #             #         # Delete random rows
    #             #         delete_id = random.randint(1, 1000)
    #             #         table_obj...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `delete_result`

```
            # Delete the test row we inserted
            delete_result = restored_table.delete("id = 999999")
            print(f"   Delete result: {...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `delete_thread`

```
    #         # Thread 3: Continuous data deletion
    #         def delete_thread():
    #             print("Delete thread started")
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `deleted`

```
            verify_delete, extra_result = restored_table.output(["id"]).filter("id = 999999").to_df()
            assert len(verify_delete) == 0, "Row...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `deletes`

```
    #             #             state.delete_count += 1
    #             #         time.sleep(0.03)  # Longer delay for deletes
    #             #  ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `deletion`

```

            # Verify deletion
            verify_delete, extra_result = restored_table.output(["id"]).filter("id = 999999").to_df()
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `did`

```
    #             if thread.is_alive():
    #                 print(f"Thread {i} did not stop gracefully")

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `dimensions`

```
        actual_inserted = self.insert_comprehensive_data(table_obj,
                                                         100000)  # 100k rows - sh...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `dirname`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `disconnect`

```

    request.cls.infinity_obj.disconnect()

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `drop`

```
        Comprehensive test to verify that a restored table functions normally.
        Tests all major operations: search, insert, drop indexes, add i...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `drop_columns`

```
            # Drop the test column
            drop_columns_result = restored_table.drop_columns(["test_col"])
            print(f"   Drop column resu...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `drop_columns_result`

```
            # Drop the test column
            drop_columns_result = restored_table.drop_columns(["test_col"])
            print(f"   Drop column resu...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `drop_index`

```
            if 'idx_name_fts' in existing_indexes:
                drop_result = restored_table.drop_index("idx_name_fts")
                print(f"   ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `drop_result`

```
            if 'idx_name_fts' in existing_indexes:
                drop_result = restored_table.drop_index("idx_name_fts")
                print(f"   ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `drop_snapshot`

```
        # Drop snapshot
        drop_result = self.infinity_obj.drop_snapshot(snapshot_name)
        assert drop_result.error_code == ErrorCode.OK
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `drop_table`

```
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table(table_name, ConflictType.Ignore)
        table_obj = db_obj.cr...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `dropped`

```
                print(f"   Drop index result: {drop_result.error_code}")
                # Verify index is dropped
                remaining_response ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `dropping`

```

        # Test dropping non-existent snapshot
        with pytest.raises(InfinityException) as e:
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `due`

```
            if skip_on_checkpoint:
                pytest.skip(f"{operation_name} failed due to checkpointing: {snapshot_result.error_msg}")
         ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `during`

```
            except Exception as e:
                print(f"Warning: Exception during batch insertion: {e}")

```

[↑ Back to docs](test_table_snapshot_py_docs.md)


## E

### `EMVB`

```

        # # EMVB index (for tensors)
        # table_obj.create_index("idx_tensor_emvb", index.IndexInfo("tensor_col", index.IndexType.EMVB, {"pq_sub...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `ERROR`

```
        except Exception as e:
            print(f"   ERROR in basic verification: {e}")
            raise
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Error`

```
import infinity
from infinity.errors import ErrorCode
import random
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `ErrorCode`

```
import infinity
from infinity.errors import ErrorCode
import random
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Exception`

```
from common import common_values
from infinity.common import ConflictType, InfinityException, SparseVector
import infinity
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Existing`

```
            existing_indexes = index_response.index_names if hasattr(index_response, 'index_names') else []
            print(f"   Existing indexes: {...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Expected`

```
            db_obj: Database object
            expected_row_count: Expected number of rows in the table (optional)
        """
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `ef_construction`

```
        # Vector indexes
        # table_obj.create_index("idx_vector_hnsw", index.IndexInfo("vector_col", index.IndexType.Hnsw, {"metric": "cosine", ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `elements`

```
        for i in range(num_rows):
            # Create sparse vector data (only 5-10 non-zero elements out of 30000)
            sparse_data = SparseV...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `elif`

```
            return True
        elif snapshot_result.error_code == ErrorCode.CHECKPOINTING:
            if skip_on_checkpoint:
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `else`

```
        request.cls.infinity_obj = infinity_http()
    else:
        uri = common_values.TEST_LOCAL_HOST
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `end_time`

```

    #                 end_time = time.time()
    #                 snapshot_time = end_time - start_time
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `ensure`

```

    #     # Drop original tables before restore to ensure clean restoration
    #     print(f"Dropping {num_tables} original tables...")
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `entire`

```

    #     # Run the entire test 20 times
    #     for test_run in range(2):
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `enumerate`

```
    #         # All should succeed
    #         for i, result in enumerate(create_results):
    #             assert result.error_code == ErrorCode.O...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `error`

```
import infinity
from infinity.errors import ErrorCode
import random
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `error_code`

```
    res = request.cls.infinity_obj.show_config("checkpoint_interval")
    assert res.error_code == ErrorCode.OK
    old_checkpoint_interval = res.conf...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `error_msg`

```
            if skip_on_checkpoint:
                pytest.skip(f"{operation_name} failed due to checkpointing: {snapshot_result.error_msg}")
         ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `errors`

```
import infinity
from infinity.errors import ErrorCode
import random
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `etc`

```
        try:
            # Count rows using fast count query instead of fetching all data
            count_result, extra_result = restored_table.outp...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `except`

```

        except Exception as e:
            print(f"   ERROR in basic verification: {e}")
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `exception`

```
                    return snapshot_result
                print(f"Attempt {attempt + 1}: Checkpoint exception, retrying in {retry_delay}s...")
      ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `executor`

```
    #     # Test concurrent snapshot creation
    #     with concurrent.futures.ThreadPoolExecutor(max_workers=4) as executor:
    #         futures =...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `existent`

```
        """Test error conditions for snapshot operations"""
        # Test creating snapshot of non-existent table
        db_obj = self.infinity_obj....
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `existing`

```
        try:
            # List existing indexes
            index_response = restored_table.list_indexes()
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `existing_indexes`

```
            index_response = restored_table.list_indexes()
            existing_indexes = index_response.index_names if hasattr(index_response, 'index...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `exists`

```

            # Drop an index if it exists
            if 'idx_name_fts' in existing_indexes:
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `expected_row_count`

```

    def verify_restored_table_functionality(self, table_name: str, db_obj, expected_row_count: int = None):
        """
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `extra_result`

```
            # Count rows using fast count query instead of fetching all data
            count_result, extra_result = restored_table.output(["count(*)...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)


## F

### `Failed`

```
    #         except Exception as e:
    #             print(f"   Warning: Failed to drop table {table_name}: {e}")

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `False`

```
                print(f"Warning: {operation_name} failed due to checkpointing: {snapshot_result.error_msg}")
                return False
        else...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Final`

```
            # # final_indexes = [index["index_name"] for index in final_response.index_list]
            # print(f"   Final indexes: {final_response}"...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Full`

```
                                                                                        None).to_df()
            print(f"   Full-text search results:...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `FullText`

```
        # Full-text search index
        table_obj.create_index("idx_name_fts", index.IndexInfo("name", index.IndexType.FullText), ConflictType.Ignore...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `fail`

```
            if skip_on_checkpoint:
                pytest.skip(f"{operation_name} failed due to checkpointing: {snapshot_result.error_msg}")
         ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `failed`

```
            if skip_on_checkpoint:
                pytest.skip(f"{operation_name} failed due to checkpointing: {snapshot_result.error_msg}")
         ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `failures`

```
    def create_snapshot_with_retry(self, db_obj, snapshot_name, table_name, max_retries=3, retry_delay=2) -> InfinityException:
        """Create snap...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `fast`

```
        try:
            # Count rows using fast count query instead of fetching all data
            count_result, extra_result = restored_table.outp...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `fetching`

```
        try:
            # Count rows using fast count query instead of fetching all data
            count_result, extra_result = restored_table.outp...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `filter`

```
            # Verify insert
            verify_result, extra_result = restored_table.output(["id", "name"]).filter("id = 999999").to_df()
            ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `final_indexes`

```
            # final_response = restored_table.list_indexes().index_names
            # # final_indexes = [index["index_name"] for index in final_respo...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `final_response`

```
            # # Verify new index
            # final_response = restored_table.list_indexes().index_names
            # # final_indexes = [index["inde...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `fine`

```
        actual_inserted = self.insert_comprehensive_data(table_obj,
                                                         100000)  # 100k rows - sh...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `finish`

```

    #         # Wait for other threads to finish
    #         for i, thread in enumerate(threads[:4]):
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `first`

```

            # Add a test column first
            add_columns_result = restored_table.add_columns({"test_col": {"type": "int", "default": 0}})
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `fix`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `fixture`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `float`

```
            vector_result, extra_result = restored_table.output(["id", "vector_col"]).match_dense("vector_col",
                                      ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `float64`

```
            "age": {"type": "int8"},
            "salary": {"type": "float64"},
            "is_active": {"type": "bool"},
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `flush_data`

```
    #     self.insert_comprehensive_data(table_obj, 100)
    #     self.infinity_obj.flush_data()
    #     # snapshot_result = db_obj.create_table_sn...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `for`

```

    # Disable automatic checkpoint for the test as snapshot is conflicted with checkpoint.
    # Restore checkpoint_interval config after the test.
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `found`

```
            verify_result, extra_result = restored_table.output(["id", "name"]).filter("id = 999999").to_df()
            assert len(verify_result) > ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `from`

```
import pytest
from common import common_values
from infinity.common import ConflictType, InfinityException, SparseVector
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `fts_result`

```
            # Test full-text search using match_text
            fts_result, extra_result = restored_table.output(["id", "name"]).match_text("name", "...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `full`

```
        if snapshot_result.error_code == ErrorCode.OK:
            print(f"{operation_name} completed successfully")
            return True
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `func`

```

    def verify_restored_table_functionality(self, table_name: str, db_obj, expected_row_count: int = None):
        """
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `function`

```

    def verify_restored_table_functionality(self, table_name: str, db_obj, expected_row_count: int = None):
        """
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `functionality`

```

    def verify_restored_table_functionality(self, table_name: str, db_obj, expected_row_count: int = None):
        """
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `functions`

```
        """
        Comprehensive test to verify that a restored table functions normally.
        Tests all major operations: search, insert, drop in...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `future`

```
    #     # Test concurrent snapshot creation
    #     with concurrent.futures.ThreadPoolExecutor(max_workers=4) as executor:
    #         futures =...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `futures`

```
    #     # Test concurrent snapshot creation
    #     with concurrent.futures.ThreadPoolExecutor(max_workers=4) as executor:
    #         futures =...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)


## G

### `Get`

```

        # Get the restored table
        restored_table = db_obj.get_table(table_name)
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Group`

```

        # #     # Group by query (if supported)
        # #     try:
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `get_database`

```
        # Create table
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table(table_name, ConflictType.Ignore)
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `get_table`

```
        # Get the restored table
        restored_table = db_obj.get_table(table_name)

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `getoption`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `got`

```
            if expected_row_count:
                assert row_count == expected_row_count, f"Expected {expected_row_count} rows, got {row_count}"

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `gracefully`

```
    #             if thread.is_alive():
    #                 print(f"Thread {i} did not stop gracefully")

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `greater`

```
        """Create snapshot with retry logic for checkpoint failures"""
        assert max_retries > 0, "max_retries must be greater than 0"
        sn...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `group_by`

```
        # #     try:
        # #         group_result = restored_table.query_builder.output(["age", "salary"]).group_by(["age"]).to_result()
        #...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `group_result`

```
        # #     try:
        # #         group_result = restored_table.query_builder.output(["age", "salary"]).group_by(["age"]).to_result()
        #...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)


## H

### `Handle`

```
    def handle_snapshot_result(self, snapshot_result, operation_name="Snapshot operation", skip_on_checkpoint=True):
        """Handle snapshot operat...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Hnsw`

```
        # Vector indexes
        # table_obj.create_index("idx_vector_hnsw", index.IndexInfo("vector_col", index.IndexType.Hnsw, {"metric": "cosine", ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `handle_snapshot_result`

```

    def handle_snapshot_result(self, snapshot_result, operation_name="Snapshot operation", skip_on_checkpoint=True):
        """Handle snapshot opera...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `handling`

```
class TestSnapshot:
    """Comprehensive snapshot testing for Infinity database with retry logic for snapshot creation (checkpoint handling)"""

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `has`

```
            index_response = restored_table.list_indexes()
            existing_indexes = index_response.index_names if hasattr(index_response, 'index...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `hasattr`

```
            index_response = restored_table.list_indexes()
            existing_indexes = index_response.index_names if hasattr(index_response, 'index...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `here`

```
            print(f"   ERROR in column operations: {e}")
            # Don't raise here as column operations might not be supported

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http

```

[↑ Back to docs](test_table_snapshot_py_docs.md)


## I

### `IDs`

```

    #         # Thread 1: Continuous data insertion with unique IDs
    #         def insert_thread():
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `IVF`

```

        # IVF index
        table_obj.create_index("idx_vector_ivf", index.IndexInfo("vector_col", index.IndexType.IVF, {"metric": "l2"}),
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Ignore`

```
                                                           index.IndexInfo("age", index.IndexType.Secondary),
                                        ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Index`

```
                # remaining_indexes = [index["index_name"] for index in remaining_response]
                assert 'idx_name_fts' not in remaining_res...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `IndexInfo`

```
            new_index_result = restored_table.create_index("idx_test_new",
                                                           index.IndexInfo(...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `IndexType`

```
            new_index_result = restored_table.create_index("idx_test_new",
                                                           index.IndexInfo(...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Infinity`

```
from common import common_values
from infinity.common import ConflictType, InfinityException, SparseVector
import infinity
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `InfinityException`

```
from common import common_values
from infinity.common import ConflictType, InfinityException, SparseVector
import infinity
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Insert`

```
        try:
            # Insert new data
            new_sparse_data = SparseVector([1, 2], [0.1, 0.2])
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Inserted`

```
            verify_result, extra_result = restored_table.output(["id", "name"]).filter("id = 999999").to_df()
            assert len(verify_result) > ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Inserting`

```
    #         # Insert initial data
    #         print(f"Inserting initial data for run {test_run + 1}...")
    #         self.insert_comprehensive_d...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `idx_age_salary`

```
        # table_obj.create_index("idx_name", index.IndexInfo("name", index.IndexType.Secondary), ConflictType.Ignore)
        # table_obj.create_index...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `idx_name`

```
            # Drop an index if it exists
            if 'idx_name_fts' in existing_indexes:
                drop_result = restored_table.drop_index("i...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `idx_name_fts`

```
            # Drop an index if it exists
            if 'idx_name_fts' in existing_indexes:
                drop_result = restored_table.drop_index("i...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `idx_tensor_emvb`

```
        # # EMVB index (for tensors)
        # table_obj.create_index("idx_tensor_emvb", index.IndexInfo("tensor_col", index.IndexType.EMVB, {"pq_subs...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `idx_test_new`

```
            # Add a new index
            new_index_result = restored_table.create_index("idx_test_new",
                                             ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `idx_vector_bmp`

```
        # BMP index
        table_obj.create_index("idx_vector_bmp", index.IndexInfo("sparse_col", index.IndexType.BMP,
                              ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `idx_vector_hnsw`

```
        # Vector indexes
        # table_obj.create_index("idx_vector_hnsw", index.IndexInfo("vector_col", index.IndexType.Hnsw, {"metric": "cosine", ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `idx_vector_ivf`

```
        # IVF index
        table_obj.create_index("idx_vector_ivf", index.IndexInfo("vector_col", index.IndexType.IVF, {"metric": "l2"}),
           ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `iloc`

```
            count_result, extra_result = restored_table.output(["count(*)"]).to_df()
            row_count = count_result.iloc[0, 0]  # Get the count ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `import`

```
import sys
import os
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `index`

```
import time
import infinity.index as index

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `index_count`

```
    #                 self.delete_count = 0
    #                 self.index_count = 0
    #                 self.snapshot_taken = False
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `index_list`

```
            # final_response = restored_table.list_indexes().index_names
            # # final_indexes = [index["index_name"] for index in final_respo...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `index_name`

```
            index_response = restored_table.list_indexes()
            existing_indexes = index_response.index_names if hasattr(index_response, 'index...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `index_names`

```
            index_response = restored_table.list_indexes()
            existing_indexes = index_response.index_names if hasattr(index_response, 'index...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `index_response`

```
            # List existing indexes
            index_response = restored_table.list_indexes()
            existing_indexes = index_response.index_nam...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `index_thread`

```
    #         # Thread 4: Index operations
    #         def index_thread():
    #             print("Index thread started")
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `indexes`

```
        Comprehensive test to verify that a restored table functions normally.
        Tests all major operations: search, insert, drop indexes, add i...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `infinity`

```
from common import common_values
from infinity.common import ConflictType, InfinityException, SparseVector
import infinity
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `infinity_http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `infinity_obj`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
    else:
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `initial`

```

    #         # Insert initial data
    #         print(f"Inserting initial data for run {test_run + 1}...")
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `inner_e`

```
    #                         time.sleep(0.1)
    #                     except Exception as inner_e:
    #                         # Index operations ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `insert`

```
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `insert_comprehensive_data`

```

    def insert_comprehensive_data(self, table_obj, num_rows: int = 1000):
        """Insert comprehensive test data"""
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `insert_count`

```
    #                 self.running = True
    #                 self.insert_count = 0
    #                 self.update_count = 0
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `insert_result`

```
            }
            insert_result = restored_table.insert(new_row)
            print(f"   Insert result: {insert_result.error_code}")
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `insert_thread`

```
    #         # Thread 1: Continuous data insertion with unique IDs
    #         def insert_thread():
    #             print("Insert thread started"...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `inserted`

```
        try:
            # Delete the test row we inserted
            delete_result = restored_table.delete("id = 999999")
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `insertion`

```
        batch_size = 100
        successful_insertions = 0
        for i in range(0, len(data), batch_size):
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `inserts`

```
    #                     print(f"During snapshot creation:")
    #                     print(f"  - {state.insert_count} inserts performed")
    #    ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `instead`

```
        try:
            # Count rows using fast count query instead of fetching all data
            count_result, extra_result = restored_table.outp...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `int`

```

    # Disable automatic checkpoint for the test as snapshot is conflicted with checkpoint.
    # Restore checkpoint_interval config after the test.
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `int16`

```
            "tensor_col": {"type": "tensor,2,float"},
            "sparse_col": {"type": "sparse,3,float,int16"}
        }
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `int8`

```
            "name": {"type": "varchar"},
            "age": {"type": "int8"},
            "salary": {"type": "float64"},
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `integrity`

```

    #     # Verify data integrity and functionality
    #     self.verify_restored_table_functionality(table_name, db_obj, expected_row_count=100)
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `is_active`

```
                "salary": 75000.0,
                "is_active": True,
                "vector_col": [0.1] * 1,
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `is_alive`

```
    #             thread.join(timeout=1000)
    #             if thread.is_alive():
    #                 print(f"Thread {i} did not stop gracefully")
```

[↑ Back to docs](test_table_snapshot_py_docs.md)


## J

### `join`

```
    #         # Wait for snapshot thread to complete
    #         threads[4].join(timeout=1000)  # Wait up to 30 seconds

```

[↑ Back to docs](test_table_snapshot_py_docs.md)


## K

### `key`

```
        table_schema = {
            "id": {"type": "int", "constraints": ["primary key"]},
            "name": {"type": "varchar"},
```

[↑ Back to docs](test_table_snapshot_py_docs.md)


## L

### `LARGE_TABLE_MAX_RETRIES`

```
    DEFAULT_RETRY_DELAY = 2
    LARGE_TABLE_MAX_RETRIES = 5
    LARGE_TABLE_RETRY_DELAY = 3
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `LARGE_TABLE_RETRY_DELAY`

```
    LARGE_TABLE_MAX_RETRIES = 5
    LARGE_TABLE_RETRY_DELAY = 3

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Large`

```

        if self.handle_snapshot_result(snapshot_result, "Large table snapshot creation", skip_on_checkpoint=False):
            print(f"Snapshot crea...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Let`

```
    #             print("Snapshot thread started")
    #             time.sleep(0.5)  # Let other threads start first

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `List`

```
        try:
            # List existing indexes
            index_response = restored_table.list_indexes()
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Lock`

```
    #                 self.next_id = 1001  # Start after initial 1000 rows
    #                 self.lock = threading.Lock()

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Longer`

```
    #             #             state.delete_count += 1
    #             #         time.sleep(0.03)  # Longer delay for deletes
    #             #  ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Looking`

```
        snapshots = snapshots_response.snapshots
        print(f"Looking for snapshot: {snapshot_name}")
        print(f"Available snapshots: {[s.name...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `large`

```

    def test_snapshot_large_table(self, suffix):
        """Test snapshot with large table and retry logic"""
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `large_snapshot`

```
        table_name = f"test_large_dataset{suffix}"
        snapshot_name = f"large_snapshot{suffix}"
        db_obj = self.infinity_obj.get_database("...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `len`

```
                                                                                        None).to_df()
            print(f"   Full-text search results:...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `level`

```

    # Class-level retry configuration
    DEFAULT_MAX_RETRIES = 3
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `list`

```
            columns_result = restored_table.show_columns()
            column_names = columns_result["name"].to_list()  # Get column names from polars...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `list_indexes`

```
            # List existing indexes
            index_response = restored_table.list_indexes()
            existing_indexes = index_response.index_nam...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `list_snapshots`

```
        # List snapshots
        snapshots_response = self.infinity_obj.list_snapshots()
        snapshots = snapshots_response.snapshots
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `locals`

```

        return actual_count if 'actual_count' in locals() else successful_insertions

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `lock`

```
        table_obj.create_index("idx_vector_bmp", index.IndexInfo("sparse_col", index.IndexType.BMP,
                                                  ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `logic`

```
class TestSnapshot:
    """Comprehensive snapshot testing for Infinity database with retry logic for snapshot creation (checkpoint handling)"""

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `longer`

```
    #             #             state.update_count += 1
    #             #         time.sleep(0.02)  # Slightly longer delay
    #             #     ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)


## M

### `Measure`

```

        # Measure snapshot creation time with retry logic
        start_time = time.time()
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Multithreaded`

```

    #         print("Multithreaded snapshot test completed")

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `major`

```
        Comprehensive test to verify that a restored table functions normally.
        Tests all major operations: search, insert, drop indexes, add i...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `mark`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `match_dense`

```

            # Test vector similarity search using match_dense
            query_vector = [random.uniform(-1, 1) for _ in range(1)]
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `match_sparse`

```

            # Test sparse vector search using match_sparse
            sparse_query = SparseVector([1, 2], [0.1, 0.2])
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `match_text`

```
        try:
            # Test full-text search using match_text
            fts_result, extra_result = restored_table.output(["id", "name"]).match_t...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `max_retries`

```

    def create_snapshot_with_retry(self, db_obj, snapshot_name, table_name, max_retries=3, retry_delay=2) -> InfinityException:
        """Create sna...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `max_workers`

```
    #     # Test concurrent snapshot creation
    #     with concurrent.futures.ThreadPoolExecutor(max_workers=4) as executor:
    #         futures =...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `message`

```
        print(f"Error code: {snapshots_response.error_code}")
        print(f"Error message: {snapshots_response.error_msg}")
        assert snapshot_...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `metadata`

```

            # Get column names from table metadata instead of fetching data
            columns_result = restored_table.show_columns()
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `metric`

```
        # Vector indexes
        # table_obj.create_index("idx_vector_hnsw", index.IndexInfo("vector_col", index.IndexType.Hnsw, {"metric": "cosine", ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `might`

```
            print(f"   ERROR in column operations: {e}")
            # Don't raise here as column operations might not be supported

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `mismatch`

```
            if actual_count != num_rows:
                print(f"Warning: Row count mismatch. Expected {num_rows}, got {actual_count}")
        except...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `modification`

```

    # def test_multithread_snapshot_with_modifications(self, suffix):
    #     """Test snapshot creation and restore while table is being modified b...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `modifications`

```

    # def test_multithread_snapshot_with_modifications(self, suffix):
    #     """Test snapshot creation and restore while table is being modified b...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `modified`

```
    # def test_multithread_snapshot_with_modifications(self, suffix):
    #     """Test snapshot creation and restore while table is being modified by...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `modifying`

```

    #                 # Create snapshot while other threads are modifying the table
    #                 result = db_obj.create_table_snapshot(snaps...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `multiple`

```

    #     # Create multiple tables
    #     for i in range(num_tables):
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `multithread_snap`

```

    # def test_multithread_snapshot_with_modifications(self, suffix):
    #     """Test snapshot creation and restore while table is being modified b...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `multithread_test`

```

    #         table_name = f"multithread_test{suffix}_{test_run}"
    #         snapshot_name = f"multithread_snap{suffix}_{test_run}"
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `must`

```
        """Create snapshot with retry logic for checkpoint failures"""
        assert max_retries > 0, "max_retries must be greater than 0"
        sn...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)


## N

### `Name`

```
        Args:
            table_name: Name of the restored table to test
            db_obj: Database object
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `New`

```
            # print(f"   Final indexes: {final_response}")
            # assert 'idx_test_new' in final_response, "New index not created"
            ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `None`

```

    def verify_restored_table_functionality(self, table_name: str, db_obj, expected_row_count: int = None):
        """
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `name`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `names`

```

            # Get column names from table metadata instead of fetching data
            columns_result = restored_table.show_columns()
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `naming`

```

    def test_snapshot_naming_conventions(self, suffix):
        """Test snapshot with various naming conventions"""
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `new`

```
        try:
            # Insert new data
            new_sparse_data = SparseVector([1, 2], [0.1, 0.2])
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `new_index_result`

```
            # Add a new index
            new_index_result = restored_table.create_index("idx_test_new",
                                             ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `new_row`

```
            new_sparse_data = SparseVector([1, 2], [0.1, 0.2])
            new_row = {
                "id": 999999,
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `new_sparse_data`

```
            # Insert new data
            new_sparse_data = SparseVector([1, 2], [0.1, 0.2])
            new_row = {
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `next_id`

```
    #                 self.snapshot_taken = False
    #                 self.next_id = 1001  # Start after initial 1000 rows
    #                 sel...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `non`

```
        for i in range(num_rows):
            # Create sparse vector data (only 5-10 non-zero elements out of 30000)
            sparse_data = SparseV...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `non_existent`

```
        with pytest.raises(InfinityException) as e:
            db_obj.create_table_snapshot("non_existent", "non_existent_table")

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `non_existent_snapshot`

```
        with pytest.raises(InfinityException) as e:
            db_obj.restore_table_snapshot("non_existent_snapshot")

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `non_existent_table`

```
        with pytest.raises(InfinityException) as e:
            db_obj.create_table_snapshot("non_existent", "non_existent_table")

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `normally`

```
        """
        Comprehensive test to verify that a restored table functions normally.
        Tests all major operations: search, insert, drop in...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `not`

```
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `num_rows`

```

    def insert_comprehensive_data(self, table_obj, num_rows: int = 1000):
        """Insert comprehensive test data"""
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `num_tables`

```
    #     """Stress test for snapshot operations with concurrent create and restore"""
    #     num_tables = 10
    #     tables = []
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `number`

```
            db_obj: Database object
            expected_row_count: Expected number of rows in the table (optional)
        """
```

[↑ Back to docs](test_table_snapshot_py_docs.md)


## O

### `Only`

```

    #         # Only one should succeed, others should fail with conflict
    #         success_count = sum(1 for r in results if r is not None)
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `object`

```
            table_name: Name of the restored table to test
            db_obj: Database object
            expected_row_count: Expected number of rows...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `old_checkpoint_interval`

```
    assert res.error_code == ErrorCode.OK
    old_checkpoint_interval = res.config_value

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `one`

```

    def verify_restored_table_functionality(self, table_name: str, db_obj, expected_row_count: int = None):
        """
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `only`

```
        for i in range(num_rows):
            # Create sparse vector data (only 5-10 non-zero elements out of 30000)
            sparse_data = SparseV...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `operation`

```

    def handle_snapshot_result(self, snapshot_result, operation_name="Snapshot operation", skip_on_checkpoint=True):
        """Handle snapshot opera...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `operation_name`

```

    def handle_snapshot_result(self, snapshot_result, operation_name="Snapshot operation", skip_on_checkpoint=True):
        """Handle snapshot opera...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `operations`

```
        Comprehensive test to verify that a restored table functions normally.
        Tests all major operations: search, insert, drop indexes, add i...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `optional`

```
            db_obj: Database object
            expected_row_count: Expected number of rows in the table (optional)
        """
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `original`

```
    #     db_obj = self.infinity_obj.get_database("default_db")
    #     # Drop original table
    #     db_obj.drop_table(table_name, ConflictType.I...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `other`

```

    #         # Only one should succeed, others should fail with conflict
    #         success_count = sum(1 for r in results if r is not None)
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `others`

```

    #         # Only one should succeed, others should fail with conflict
    #         success_count = sum(1 for r in results if r is not None)
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `out`

```
            # Count rows using fast count query instead of fetching all data
            count_result, extra_result = restored_table.output(["count(*)...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `output`

```
            # Count rows using fast count query instead of fetching all data
            count_result, extra_result = restored_table.output(["count(*)...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)


## P

### `Primary`

```
        """Create various types of indexes"""
        # Primary key is already created
        # Secondary indexes
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `parent_dir`

```
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `pass`

```

        print(f"=== All functionality tests passed for {table_name} ===\n")
        return True
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `passed`

```

        print(f"=== All functionality tests passed for {table_name} ===\n")
        return True
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `path`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `performance`

```

        # Test restore performance
        start_time = time.time()
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `performed`

```
    #                     print(f"During snapshot creation:")
    #                     print(f"  - {state.insert_count} inserts performed")
    #    ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `polars`

```
            columns_result = restored_table.show_columns()
            column_names = columns_result["name"].to_list()  # Get column names from polars...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `pq_subspace_bits`

```
        # # EMVB index (for tensors)
        # table_obj.create_index("idx_tensor_emvb", index.IndexInfo("tensor_col", index.IndexType.EMVB, {"pq_subs...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `pq_subspace_num`

```
        # # EMVB index (for tensors)
        # table_obj.create_index("idx_tensor_emvb", index.IndexInfo("tensor_col", index.IndexType.EMVB, {"pq_subs...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `primary`

```
        table_schema = {
            "id": {"type": "int", "constraints": ["primary key"]},
            "name": {"type": "varchar"},
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `print`

```
        if snapshot_result.error_code == ErrorCode.OK:
            print(f"{operation_name} completed successfully")
            return True
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `print_exc`

```
    #                     print(f"Full traceback:")
    #                     traceback.print_exc()
    #                     break
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `proper`

```
    #             #         }
    #             #         # Use proper update syntax
    #             #         table_obj.update(update_data, f"id = ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `pytest`

```
import os
import pytest
from common import common_values
```

[↑ Back to docs](test_table_snapshot_py_docs.md)


## Q

### `queries`

```

        # 7. Test complex queries
        # TODO: test after fix
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `query`

```
        try:
            # Count rows using fast count query instead of fetching all data
            count_result, extra_result = restored_table.outp...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `query_builder`

```
        # #     try:
        # #         group_result = restored_table.query_builder.output(["age", "salary"]).group_by(["age"]).to_result()
        #...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `query_vector`

```
            # Test vector similarity search using match_dense
            query_vector = [random.uniform(-1, 1) for _ in range(1)]
            vector_...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)


## R

### `Restore`

```
    # Disable automatic checkpoint for the test as snapshot is conflicted with checkpoint.
    # Restore checkpoint_interval config after the test.
  ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Restoring`

```
    #     # Restore all snapshots concurrently
    #     print(f"Restoring {num_tables} snapshots concurrently...")
    #     with concurrent.futures....
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Row`

```
            row_count = count_result.iloc[0, 0]  # Get the count value
            print(f"   Row count: {row_count}")

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Run`

```

    #     # Run the entire test 20 times
    #     for test_run in range(2):
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `raise`

```
            print(f"   ERROR in basic verification: {e}")
            raise

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `raises`

```
        db_obj = self.infinity_obj.get_database("default_db")
        with pytest.raises(InfinityException) as e:
            db_obj.create_table_snap...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `randint`

```
                "name": f"user_{i}",
                "age": random.randint(18, 80),
                "salary": random.uniform(30000, 150000),
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `random`

```
from infinity.errors import ErrorCode
import random
import time
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `range`

```
            # Test vector similarity search using match_dense
            query_vector = [random.uniform(-1, 1) for _ in range(1)]
            vector_...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `remaining_indexes`

```
                remaining_response = restored_table.list_indexes().index_names
                # remaining_indexes = [index["index_name"] for index in...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `remaining_response`

```
                # Verify index is dropped
                remaining_response = restored_table.list_indexes().index_names
                # remaining_i...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `rename`

```
        Comprehensive test to verify that a restored table functions normally.
        Tests all major operations: search, insert, drop indexes, add i...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `request`

```
@pytest.fixture(scope="class")
def http(request):
    return request.config.getoption("--http")
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `res`

```
    # Restore checkpoint_interval config after the test.
    res = request.cls.infinity_obj.show_config("checkpoint_interval")
    assert res.error_co...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `restoration`

```

    #     # Drop original tables before restore to ensure clean restoration
    #     print(f"Dropping {num_tables} original tables...")
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `restore`

```

    def verify_restored_table_functionality(self, table_name: str, db_obj, expected_row_count: int = None):
        """
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `restore_result`

```
        # Restore from snapshot
        restore_result = db_obj.restore_table_snapshot(snapshot_name)
        assert restore_result.error_code == Erro...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `restore_results`

```
    #                   for table_name, _ in tables]
    #         restore_results = [future.result() for future in futures]

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `restore_snap_`

```
        try:
            self.infinity_obj.drop_snapshot(f"restore_snap_{suffix}")
        except:
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `restore_snapshot`

```

    #     def restore_snapshot():
    #         return self.db_obj.restore_snapshot(snapshot_name, f"restored_{table_name}")
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `restore_snapshot_for_table`

```

    #     def restore_snapshot_for_table(table_name):
    #         snapshot_name = f"stress_snapshot_{table_name}"
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `restore_table_snapshot`

```
        # Restore from snapshot
        restore_result = db_obj.restore_table_snapshot(snapshot_name)
        assert restore_result.error_code == Erro...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `restore_time`

```
        restore_result = db_obj.restore_table_snapshot(snapshot_name)
        restore_time = time.time() - start_time

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `restored`

```

    def verify_restored_table_functionality(self, table_name: str, db_obj, expected_row_count: int = None):
        """
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `restored_`

```

    def verify_restored_table_functionality(self, table_name: str, db_obj, expected_row_count: int = None):
        """
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `restored_table`

```

    def verify_restored_table_functionality(self, table_name: str, db_obj, expected_row_count: int = None):
        """
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `restored_table_name`

```
    #     for i in range(num_tables):
    #         restored_table_name = f"stress_test_table_{i}{suffix}"

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `restoring`

```

        # Test restoring non-existent snapshot
        with pytest.raises(InfinityException) as e:
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `result`

```

    def handle_snapshot_result(self, snapshot_result, operation_name="Snapshot operation", skip_on_checkpoint=True):
        """Handle snapshot opera...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `results`

```
    def handle_snapshot_result(self, snapshot_result, operation_name="Snapshot operation", skip_on_checkpoint=True):
        """Handle snapshot operat...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `retries`

```

    def create_snapshot_with_retry(self, db_obj, snapshot_name, table_name, max_retries=3, retry_delay=2) -> InfinityException:
        """Create sna...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `retry`

```
class TestSnapshot:
    """Comprehensive snapshot testing for Infinity database with retry logic for snapshot creation (checkpoint handling)"""

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `retry_delay`

```

    def create_snapshot_with_retry(self, db_obj, snapshot_name, table_name, max_retries=3, retry_delay=2) -> InfinityException:
        """Create sna...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `retrying`

```
                    return snapshot_result
                print(f"Attempt {attempt + 1}: Checkpoint exception, retrying in {retry_delay}s...")
      ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `return`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `row`

```

    def verify_restored_table_functionality(self, table_name: str, db_obj, expected_row_count: int = None):
        """
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `row_count`

```

    def verify_restored_table_functionality(self, table_name: str, db_obj, expected_row_count: int = None):
        """
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `rows`

```
            db_obj: Database object
            expected_row_count: Expected number of rows in the table (optional)
        """
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `run`

```
    # def test_multithread_snapshot_with_modifications(self, suffix):
    #     """Test snapshot creation and restore while table is being modified by...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `running`

```
    #             def __init__(self):
    #                 self.running = True
    #                 self.insert_count = 0
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `runs`

```
    # def test_multithread_snapshot_with_modifications(self, suffix):
    #     """Test snapshot creation and restore while table is being modified by...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)


## S

### `SNAPSHOT_UPPER`

```
            "snapshot123",
            "SNAPSHOT_UPPER",
        ]
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Secondary`

```
            new_index_result = restored_table.create_index("idx_test_new",
                                                           index.IndexInfo(...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Shared`

```

    #         # Shared state for coordination
    #         class TestState:
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Slightly`

```
    #             #             state.update_count += 1
    #             #         time.sleep(0.02)  # Slightly longer delay
    #             #     ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Small`

```
    #                         state.insert_count += 1
    #                     time.sleep(0.01)  # Small delay
    #                 except Exception...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Snapshot`

```
@pytest.mark.usefixtures("suffix")
class TestSnapshot:
    """Comprehensive snapshot testing for Infinity database with retry logic for snapshot creat...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Sparse`

```
from common import common_values
from infinity.common import ConflictType, InfinityException, SparseVector
import infinity
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `SparseVector`

```
from common import common_values
from infinity.common import ConflictType, InfinityException, SparseVector
import infinity
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Start`

```
    #                 self.snapshot_taken = False
    #                 self.next_id = 1001  # Start after initial 1000 rows
    #                 sel...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Starting`

```

    #         print("Starting modification threads...")
    #         for func in thread_functions:
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Stop`

```

    #         # Stop all threads
    #         print("Stopping modification threads...")
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Stopping`

```
    #         # Stop all threads
    #         print("Stopping modification threads...")
    #         state.running = False
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Stress`

```
    # def test_snapshot_stress_test(self, suffix):
    #     """Stress test for snapshot operations with concurrent create and restore"""
    #     nu...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Successfully`

```
        actual_inserted = self.insert_comprehensive_data(table_obj, 100)
        print(f"Successfully inserted {actual_inserted} out of 100 rows")

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `salary`

```
                "age": 25,
                "salary": 75000.0,
                "is_active": True,
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `schema`

```
        """Create a table with all data types and indexes"""
        table_schema = {
            "id": {"type": "int", "constraints": ["primary key"]...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `scope`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `search`

```
        Comprehensive test to verify that a restored table functions normally.
        Tests all major operations: search, insert, drop indexes, add i...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `seconds`

```
        if self.handle_snapshot_result(snapshot_result, "Large table snapshot creation", skip_on_checkpoint=False):
            print(f"Snapshot creat...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `self`

```

    def handle_snapshot_result(self, snapshot_result, operation_name="Snapshot operation", skip_on_checkpoint=True):
        """Handle snapshot opera...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `set_config`

```

    res = request.cls.infinity_obj.set_config("checkpoint_interval", 0)
    assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `setup_class`

```
@pytest.fixture(scope="class")
def setup_class(request, http):
    if http:
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `should`

```

    #         # Only one should succeed, others should fail with conflict
    #         success_count = sum(1 for r in results if r is not None)
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `show_columns`

```
            # Get column names from table metadata instead of fetching data
            columns_result = restored_table.show_columns()
            col...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `show_config`

```
    # Restore checkpoint_interval config after the test.
    res = request.cls.infinity_obj.show_config("checkpoint_interval")
    assert res.error_co...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `similarity`

```

            # Test vector similarity search using match_dense
            query_vector = [random.uniform(-1, 1) for _ in range(1)]
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `skip`

```

    def handle_snapshot_result(self, snapshot_result, operation_name="Snapshot operation", skip_on_checkpoint=True):
        """Handle snapshot opera...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `skip_on_checkpoint`

```

    def handle_snapshot_result(self, snapshot_result, operation_name="Snapshot operation", skip_on_checkpoint=True):
        """Handle snapshot opera...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `skipping`

```
            else:
                print("   Index 'idx_name_fts' not found, skipping drop test")

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `sleep`

```
                print(f"Attempt {attempt + 1}: Checkpoint exception, retrying in {retry_delay}s...")
                time.sleep(retry_delay)
        r...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `small`

```
        actual_inserted = self.insert_comprehensive_data(table_obj,
                                                         100000)  # 100k rows - sh...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `snaphots`

```
    #             raise
    #     # drop all snaphots
    #     snapshots = self.infinity_obj.list_snapshots().snapshots
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `snapshot`

```

    # Disable automatic checkpoint for the test as snapshot is conflicted with checkpoint.
    # Restore checkpoint_interval config after the test.
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `snapshot123`

```
            "snapshot-with-dashes",
            "snapshot123",
            "SNAPSHOT_UPPER",
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `snapshot_name`

```
    #     table_name = f"test_basic_snapshot{suffix}"
    #     snapshot_name = f"basic_snapshot{suffix}"
    #     db_obj = self.infinity_obj.get_dat...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `snapshot_result`

```

    def handle_snapshot_result(self, snapshot_result, operation_name="Snapshot operation", skip_on_checkpoint=True):
        """Handle snapshot opera...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `snapshot_taken`

```
    #                 self.index_count = 0
    #                 self.snapshot_taken = False
    #                 self.next_id = 1001  # Start after ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `snapshot_thread`

```
    #         # Thread 5: Snapshot creation
    #         def snapshot_thread():
    #             print("Snapshot thread started")
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `snapshot_time`

```
        )
        snapshot_time = time.time() - start_time

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `snapshot_with_underscores`

```
        special_names = [
            "snapshot_with_underscores",
            "snapshot-with-dashes",
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `snapshots`

```

        # List snapshots
        snapshots_response = self.infinity_obj.list_snapshots()
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `snapshots_response`

```
        # List snapshots
        snapshots_response = self.infinity_obj.list_snapshots()
        snapshots = snapshots_response.snapshots
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `sparse`

```

            # Test sparse vector search using match_sparse
            sparse_query = SparseVector([1, 2], [0.1, 0.2])
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `sparse_col`

```
            sparse_query = SparseVector([1, 2], [0.1, 0.2])
            sparse_result, extra_result = restored_table.output(["id", "sparse_col"]).matc...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `sparse_data`

```
            # Insert new data
            new_sparse_data = SparseVector([1, 2], [0.1, 0.2])
            new_row = {
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `sparse_query`

```
            # Test sparse vector search using match_sparse
            sparse_query = SparseVector([1, 2], [0.1, 0.2])
            sparse_result, extr...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `sparse_result`

```
            sparse_query = SparseVector([1, 2], [0.1, 0.2])
            sparse_result, extra_result = restored_table.output(["id", "sparse_col"]).matc...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `special`

```

        # Test with special characters in snapshot name
        special_names = [
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `special_names`

```
        # Test with special characters in snapshot name
        special_names = [
            "snapshot_with_underscores",
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `start`

```
        # Measure snapshot creation time with retry logic
        start_time = time.time()
        snapshot_result = self.create_snapshot_with_retry(
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `start_time`

```
        # Measure snapshot creation time with retry logic
        start_time = time.time()
        snapshot_result = self.create_snapshot_with_retry(
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `started`

```
    #         def insert_thread():
    #             print("Insert thread started")
    #             while state.running:
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `state`

```

    #         # Shared state for coordination
    #         class TestState:
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `stop`

```
    #             if thread.is_alive():
    #                 print(f"Thread {i} did not stop gracefully")

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `str`

```

    def verify_restored_table_functionality(self, table_name: str, db_obj, expected_row_count: int = None):
        """
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `stress_snapshot_`

```
    #     def create_snapshot_for_table(table_name):
    #         snapshot_name = f"stress_snapshot_{table_name}"
    #         db_obj = self.infinit...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `stress_test_table_`

```
    #     for i in range(num_tables):
    #         table_name = f"stress_test_table_{i}{suffix}"
    #         db_obj = self.infinity_obj.get_databas...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `structure`

```

        # 1. Verify basic table structure and data
        print("1. Verifying table structure and data...")
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `submit`

```
    #     with concurrent.futures.ThreadPoolExecutor(max_workers=4) as executor:
    #         futures = [executor.submit(create_snapshot) for _ in ra...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `succeed`

```

    #         # Only one should succeed, others should fail with conflict
    #         success_count = sum(1 for r in results if r is not None)
```

[↑ Back to docs](test_table_snapshot_py_docs.md)


## T

### `TEST_LOCAL_HOST`

```
    if http:
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `TODO`

```
        # 7. Test complex queries
        # TODO: test after fix
        # print("7. Testing complex queries...")
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Table`

```
            column_names = columns_result["name"].to_list()  # Get column names from polars DataFrame
            print(f"   Table columns: {column_na...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Test`

```
@pytest.mark.usefixtures("suffix")
class TestSnapshot:
    """Comprehensive snapshot testing for Infinity database with retry logic for snapshot creat...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `TestSnapshot`

```
@pytest.mark.usefixtures("suffix")
class TestSnapshot:
    """Comprehensive snapshot testing for Infinity database with retry logic for snapshot creat...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `TestState`

```
    #         # Shared state for coordination
    #         class TestState:
    #             def __init__(self):
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Testing`

```
        """
        print(f"\n=== Testing restored table functionality: {table_name} ===")

```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Tests`

```
        Comprehensive test to verify that a restored table functions normally.
        Tests all major operations: search, insert, drop indexes, add i...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Thread`

```
    #     # Test concurrent snapshot creation
    #     with concurrent.futures.ThreadPoolExecutor(max_workers=4) as executor:
    #         futures =...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `ThreadPoolExecutor`

```
    #     # Test concurrent snapshot creation
    #     with concurrent.futures.ThreadPoolExecutor(max_workers=4) as executor:
    #         futures =...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `True`

```

    def handle_snapshot_result(self, snapshot_result, operation_name="Snapshot operation", skip_on_checkpoint=True):
        """Handle snapshot opera...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Try`

```

        # Try to restore without dropping original table
        with pytest.raises(InfinityException):
```

[↑ Back to docs](test_table_snapshot_py_docs.md)


## U

### `Update`

```
    #         def update_thread():
    #             print("Update thread started")
    #             # while state.running:
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Use`

```

    #         # Use comprehensive verification function
    #         try:
```

[↑ Back to docs](test_table_snapshot_py_docs.md)


## V

### `Vector`

```
from common import common_values
from infinity.common import ConflictType, InfinityException, SparseVector
import infinity
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Verification`

```
    #         except Exception as e:
    #             print(f"   Table {i}: Verification failed - {e}")
    #             raise
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Verify`

```

        # 1. Verify basic table structure and data
        print("1. Verifying table structure and data...")
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Verifying`

```
        # 1. Verify basic table structure and data
        print("1. Verifying table structure and data...")
        try:
```

[↑ Back to docs](test_table_snapshot_py_docs.md)


## W

### `Wait`

```

    #         # Wait for snapshot thread to complete
    #         threads[4].join(timeout=1000)  # Wait up to 30 seconds
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `Warning`

```
            else:
                print(f"Warning: {operation_name} failed due to checkpointing: {snapshot_result.error_msg}")
                return ...
```

[↑ Back to docs](test_table_snapshot_py_docs.md)


## _

### `__init__`

```
    #         class TestState:
    #             def __init__(self):
    #                 self.running = True
```

[↑ Back to docs](test_table_snapshot_py_docs.md)

### `_create_indexes`

```

    def _create_indexes(self, table_obj):
        """Create various types of indexes"""
```

[↑ Back to docs](test_table_snapshot_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
