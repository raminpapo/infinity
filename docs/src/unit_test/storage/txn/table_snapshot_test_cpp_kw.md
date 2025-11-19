# Keywords Index: table_snapshot_test.cpp

**Source:** `src/unit_test/storage/txn/table_snapshot_test.cpp`
**Total Keywords:** 234

---


## A

### `Append`

```
        // Insert data into the table
        NewTxn *insert_txn = txn_mgr->BeginTxn(std::make_unique<String>("insert data"), TransactionType::kAppend...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `AppendValue`

```
            for (size_t i = 1; i <= 3; i++) {
                column_vector->AppendValue(Value::MakeInt(i));
            }
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `Attempt`

```

    // Attempt to restore table
    status = restore_txn->RestoreTableSnapshot("default_db", table_snapshot);
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `abc`

```
        {
            String insert_sql = "insert into t1 values(1, 'abc'), (2, 'def'), (3, 'ghi')";
            std::unique_ptr<QueryContext> query_c...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `actually`

```

    // Verify that the table was not actually created (rollback worked)
    NewTxn *check_txn = txn_mgr->BeginTxn(std::make_unique<String>("check tab...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `after`

```
    auto [table_info1, check_status1] = check_txn1->GetTableInfo("default_db", "test_table");
    EXPECT_TRUE(check_status1.ok()); // Table should exi...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `again`

```

    // Deserialize the snapshot info again
    std::tie(table_snapshot, status) = TableSnapshotInfo::Deserialize(snapshot_dir, "test_snapshot");
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `already`

```
    EXPECT_TRUE(status.ok());
    // DO NOT call CommitTxn here - the transaction is already rolled back

```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `auto`

```
        {
            auto column_vector = std::make_shared<ColumnVector>(table_def->columns()[0]->type());
            column_vector->Initialize();
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)


## B

### `BaseTestParamStr`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams, TableSnapshotTest, ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH));

```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `BeginTxn`

```
        // Create a table to snapshot
        NewTxn *create_table_txn = txn_mgr->BeginTxn(std::make_unique<String>("create table"), TransactionType::...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `back`

```
            std::shared_ptr<ColumnDef> col_def = std::make_shared<ColumnDef>(0, col_type, "col1", std::set<ConstraintType>());
            columns.emp...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `base_test`

```
#include "unit_test/gtest_expand.h"
import base_test;

```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `bool`

```
    std::condition_variable cv_{};
    bool ready_{false};

```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)


## C

### `ColumnDef`

```

        Vector<std::shared_ptr<ColumnDef>> columns;
        {
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `ColumnVector`

```

        Vector<std::shared_ptr<ColumnVector>> column_vectors;
        {
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `CommitTxn`

```
        EXPECT_TRUE(status.ok());
        txn_mgr->CommitTxn(create_table_txn);

```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `ConflictType`

```

        Status status = create_table_txn->CreateTable("default_db", table_def, ConflictType::kError);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `ConstraintType`

```
            std::shared_ptr<DataType> col_type = std::make_shared<DataType>(LogicalType::kInteger);
            std::shared_ptr<ColumnDef> col_def = s...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `Create`

```

        // Create a table to snapshot
        NewTxn *create_table_txn = txn_mgr->BeginTxn(std::make_unique<String>("create table"), TransactionType:...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `CreateTable`

```
        // Create a table to snapshot
        NewTxn *create_table_txn = txn_mgr->BeginTxn(std::make_unique<String>("create table"), TransactionType::...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `CreateTableSnapshot`

```
        // Create snapshot using the correct method
        NewTxn *snapshot_txn = txn_mgr->BeginTxn(std::make_unique<String>("create snapshot"), Tran...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `call`

```
    EXPECT_TRUE(status.ok());
    // DO NOT call CommitTxn here - the transaction is already rolled back

```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `check`

```
    // Verify that the table was restored with data
    NewTxn *check_txn1 = txn_mgr->BeginTxn(std::make_unique<String>("check table"), TransactionTyp...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `check_status`

```
    NewTxn *check_txn1 = txn_mgr->BeginTxn(std::make_unique<String>("check table"), TransactionType::kRead);
    auto [table_info1, check_status1] = c...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `check_status1`

```
    NewTxn *check_txn1 = txn_mgr->BeginTxn(std::make_unique<String>("check table"), TransactionType::kRead);
    auto [table_info1, check_status1] = c...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `check_txn`

```
    // Verify that the table was restored with data
    NewTxn *check_txn1 = txn_mgr->BeginTxn(std::make_unique<String>("check table"), TransactionTyp...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `check_txn1`

```
    // Verify that the table was restored with data
    NewTxn *check_txn1 = txn_mgr->BeginTxn(std::make_unique<String>("check table"), TransactionTyp...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `chrono`

```

#include <chrono>
#include <condition_variable>
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `class`

```

class TableSnapshotTest : public NewRequestTest {
public:
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `col1`

```
            std::shared_ptr<DataType> col_type = std::make_shared<DataType>(LogicalType::kInteger);
            std::shared_ptr<ColumnDef> col_def = s...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `col_def`

```
            std::shared_ptr<DataType> col_type = std::make_shared<DataType>(LogicalType::kInteger);
            std::shared_ptr<ColumnDef> col_def = s...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `col_type`

```
        {
            std::shared_ptr<DataType> col_type = std::make_shared<DataType>(LogicalType::kInteger);
            std::shared_ptr<ColumnDef> c...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `column_def`

```
import logical_type;
import column_def;
import table_def;
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `column_vector`

```
import data_block;
import column_vector;
import value;
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `column_vectors`

```

        Vector<std::shared_ptr<ColumnVector>> column_vectors;
        {
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `columns`

```

        Vector<std::shared_ptr<ColumnDef>> columns;
        {
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `condition_variable`

```
#include <chrono>
#include <condition_variable>
#include <mutex>
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `config`

```
import value;
import config;
import persistence_manager;
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `conflict_snapshot`

```
        {
            String create_snapshot_sql = "create snapshot conflict_snapshot on table t1";
            std::unique_ptr<QueryContext> query_co...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `correct`

```

        // Create snapshot using the correct method
        NewTxn *snapshot_txn = txn_mgr->BeginTxn(std::make_unique<String>("create snapshot"), Tra...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `create`

```
        // Create a table to snapshot
        NewTxn *create_table_txn = txn_mgr->BeginTxn(std::make_unique<String>("create table"), TransactionType::...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `create_snapshot`

```

TEST_P(TableSnapshotTest, test_create_snapshot_same_name_multithreaded) {
    LOG_INFO("--test_create_snapshot_same_name_multithreaded--");
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `create_snapshot_sql`

```
        {
            String create_snapshot_sql = "create snapshot conflict_snapshot on table t1";
            std::unique_ptr<QueryContext> query_co...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `create_table_sql`

```
        {
            String create_table_sql = "create table test_table(c1 int, c2 varchar)";
            std::unique_ptr<QueryContext> query_context...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `create_table_txn`

```
        // Create a table to snapshot
        NewTxn *create_table_txn = txn_mgr->BeginTxn(std::make_unique<String>("create table"), TransactionType::...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `created`

```

    // Verify that the table was not actually created (rollback worked)
    NewTxn *check_txn = txn_mgr->BeginTxn(std::make_unique<String>("check tab...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `creation`

```
            if (ok) {
                LOG_INFO("Snapshot 1 creation succeeded");
            } else {
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `cv_`

```
    std::mutex mtx_{};
    std::condition_variable cv_{};
    bool ready_{false};
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)


## D

### `DataBlock`

```

        auto data_block = DataBlock::Make();
        data_block->Init(column_vectors);
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `DataType`

```
        {
            std::shared_ptr<DataType> col_type = std::make_shared<DataType>(LogicalType::kInteger);
            std::shared_ptr<ColumnDef> c...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `Deserialize`

```

    // Deserialize the snapshot info
    String snapshot_dir = InfinityContext::instance().config()->SnapshotDir();
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `Drop`

```

        // Drop the original table
        NewTxn *drop_table_txn = txn_mgr->BeginTxn(std::make_unique<String>("drop table"), TransactionType::kDropT...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `DropTable`

```
        // Drop the original table
        NewTxn *drop_table_txn = txn_mgr->BeginTxn(std::make_unique<String>("drop table"), TransactionType::kDropTa...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `data`

```
import snapshot_info;
import data_type;
import logical_type;
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `data_block`

```
import extra_ddl_info;
import data_block;
import column_vector;
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `data_type`

```
import snapshot_info;
import data_type;
import logical_type;
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `def`

```
import logical_type;
import column_def;
import table_def;
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `default_db`

```

        std::shared_ptr<TableDef> table_def = std::make_shared<TableDef>(std::make_shared<String>("default_db"),
                                    ...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `does`

```
        } else {
            LOG_INFO("Table does not exist after operations");
        }
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `drop`

```
        // Drop the original table
        NewTxn *drop_table_txn = txn_mgr->BeginTxn(std::make_unique<String>("drop table"), TransactionType::kDropTa...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `drop_table_txn`

```
        // Drop the original table
        NewTxn *drop_table_txn = txn_mgr->BeginTxn(std::make_unique<String>("drop table"), TransactionType::kDropTa...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `drop_table_txn1`

```

    NewTxn *drop_table_txn1 = txn_mgr->BeginTxn(std::make_unique<String>("drop table"), TransactionType::kDropTable);
    status = drop_table_txn1->D...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)


## E

### `EXPECT_FALSE`

```
    auto [table_info, check_status] = check_txn->GetTableInfo("default_db", "test_table");
    EXPECT_FALSE(check_status.ok()); // Table should not ex...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `EXPECT_TRUE`

```
        Status status = create_table_txn->CreateTable("default_db", table_def, ConflictType::kError);
        EXPECT_TRUE(status.ok());
        txn_mg...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `else`

```
                LOG_INFO("Restore table succeeded");
            } else {
                LOG_INFO("Restore table failed");
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `emplace_back`

```
            std::shared_ptr<ColumnDef> col_def = std::make_shared<ColumnDef>(0, col_type, "col1", std::set<ConstraintType>());
            columns.emp...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `exist`

```
    auto [table_info1, check_status1] = check_txn1->GetTableInfo("default_db", "test_table");
    EXPECT_TRUE(check_status1.ok()); // Table should exi...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `extra_ddl_info`

```
import table_def;
import extra_ddl_info;
import data_block;
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)


## F

### `Final`

```
        if (ok) {
            LOG_INFO("Final table state: " + query_result.ToString());
        } else {
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `failed`

```
            } else {
                LOG_INFO("Restore table failed");
            }
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `false`

```
    std::condition_variable cv_{};
    bool ready_{false};

```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `for`

```

            for (size_t i = 1; i <= 3; i++) {
                column_vector->AppendValue(Value::MakeInt(i));
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `from`

```
        {
            String restore_sql = "restore table test_table from snapshot test_snapshot";
            std::unique_ptr<QueryContext> query_con...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)


## G

### `GetTableInfo`

```
    NewTxn *check_txn1 = txn_mgr->BeginTxn(std::make_unique<String>("check table"), TransactionType::kRead);
    auto [table_info1, check_status1] = c...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `ghi`

```
        {
            String insert_sql = "insert into t1 values(1, 'abc'), (2, 'def'), (3, 'ghi')";
            std::unique_ptr<QueryContext> query_c...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"
import base_test;
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)


## H

### `HandleQueryResult`

```
            QueryResult query_result = query_context->Query(restore_sql);
            bool ok = HandleQueryResult(query_result);
            if (ok) {
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `here`

```
    EXPECT_TRUE(status.ok());
    // DO NOT call CommitTxn here - the transaction is already rolled back

```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams, TableSnapshotTest, ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH));

```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `InfinityContext`

```
        using namespace infinity;
        NewTxnManager *txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `Init`

```
            auto column_vector = std::make_shared<ColumnVector>(table_def->columns()[0]->type());
            column_vector->Initialize();

```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `Initialize`

```
            auto column_vector = std::make_shared<ColumnVector>(table_def->columns()[0]->type());
            column_vector->Initialize();

```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `Insert`

```

        // Insert data into the table
        NewTxn *insert_txn = txn_mgr->BeginTxn(std::make_unique<String>("insert data"), TransactionType::kAppen...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `import`

```
#include "unit_test/gtest_expand.h"
import base_test;

```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"
import base_test;
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `infinity`

```

import infinity_context;
import stl;
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `infinity_context`

```

import infinity_context;
import stl;
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `info`

```
import new_txn;
import snapshot_info;
import data_type;
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `insert`

```
        // Insert data into the table
        NewTxn *insert_txn = txn_mgr->BeginTxn(std::make_unique<String>("insert data"), TransactionType::kAppend...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `insert_sql`

```
        {
            String insert_sql = "insert into t1 values(1, 'abc'), (2, 'def'), (3, 'ghi')";
            std::unique_ptr<QueryContext> query_c...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `insert_txn`

```
        // Insert data into the table
        NewTxn *insert_txn = txn_mgr->BeginTxn(std::make_unique<String>("insert data"), TransactionType::kAppend...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `instance`

```
        using namespace infinity;
        NewTxnManager *txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `int`

```
            std::shared_ptr<DataType> col_type = std::make_shared<DataType>(LogicalType::kInteger);
            std::shared_ptr<ColumnDef> col_def = s...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `into`

```

        // Insert data into the table
        NewTxn *insert_txn = txn_mgr->BeginTxn(std::make_unique<String>("insert data"), TransactionType::kAppen...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)


## J

### `join`

```

    if (worker.joinable()) {
        worker.join();
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `joinable`

```

    if (worker.joinable()) {
        worker.join();
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)


## L

### `LOG_INFO`

```
TEST_P(TableSnapshotTest, test_restore_table_create_table_multithreaded) {
    LOG_INFO("--test_restore_table_create_table_multithreaded--");

```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `LogicalType`

```
        {
            std::shared_ptr<DataType> col_type = std::make_shared<DataType>(LogicalType::kInteger);
            std::shared_ptr<ColumnDef> c...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `list_snapshots_sql`

```
    {
        String list_snapshots_sql = "show snapshots";
        std::unique_ptr<QueryContext> query_context = MakeQueryContext();
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `lock`

```
import extra_ddl_info;
import data_block;
import column_vector;
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `lock_guard`

```
        {
            std::lock_guard<std::mutex> lock(mtx_);
            ready_ = true;
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `logger`

```
import persistence_manager;
import logger;
import query_result;
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import column_def;
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)


## M

### `Make`

```
            for (size_t i = 1; i <= 3; i++) {
                column_vector->AppendValue(Value::MakeInt(i));
            }
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `MakeInt`

```
            for (size_t i = 1; i <= 3; i++) {
                column_vector->AppendValue(Value::MakeInt(i));
            }
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `MakeQueryContext`

```
            String restore_sql = "restore table test_table from snapshot test_snapshot";
            std::unique_ptr<QueryContext> query_context = Mak...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `MakeQueryContext2`

```
            String create_table_sql = "create table test_table(c1 int, c2 varchar)";
            std::unique_ptr<QueryContext> query_context = MakeQue...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `make_shared`

```
        {
            std::shared_ptr<DataType> col_type = std::make_shared<DataType>(LogicalType::kInteger);
            std::shared_ptr<ColumnDef> c...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `make_unique`

```
        // Create a table to snapshot
        NewTxn *create_table_txn = txn_mgr->BeginTxn(std::make_unique<String>("create table"), TransactionType::...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `method`

```

        // Create snapshot using the correct method
        NewTxn *snapshot_txn = txn_mgr->BeginTxn(std::make_unique<String>("create snapshot"), Tra...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `mtx_`

```
public:
    std::mutex mtx_{};
    std::condition_variable cv_{};
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `mutex`

```
#include <condition_variable>
#include <mutex>
#include <thread>
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)


## N

### `NEW_CONFIG_PATH`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams, TableSnapshotTest, ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH));

```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `NOT`

```
    EXPECT_TRUE(status.ok());
    // DO NOT call CommitTxn here - the transaction is already rolled back

```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `NewRequestTest`

```

class TableSnapshotTest : public NewRequestTest {
public:
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `NewTxn`

```
        using namespace infinity;
        NewTxnManager *txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `NewTxnManager`

```
        using namespace infinity;
        NewTxnManager *txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `Now`

```

    // Now rollback the transaction
    status = restore_txn1->Rollback();
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `new_txn`

```
import txn_state;
import new_txn_manager;
import new_txn;
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `new_txn_manager`

```
import txn_state;
import new_txn_manager;
import new_txn;
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `not`

```

    // Verify that the table was not actually created (rollback worked)
    NewTxn *check_txn = txn_mgr->BeginTxn(std::make_unique<String>("check tab...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `notify_one`

```
            ready_ = true;
            cv_.notify_one();
        }
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)


## O

### `operations`

```
        } else {
            LOG_INFO("Table does not exist after operations");
        }
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `original`

```

        // Drop the original table
        NewTxn *drop_table_txn = txn_mgr->BeginTxn(std::make_unique<String>("drop table"), TransactionType::kDropT...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `override`

```

    void SetUp() override {
        NewRequestTest::SetUp();
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)


## P

### `persistence_manager`

```
import config;
import persistence_manager;
import logger;
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `public`

```

class TableSnapshotTest : public NewRequestTest {
public:
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `push_back`

```
            }
            column_vectors.push_back(column_vector);
        }
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)


## Q

### `Query`

```
            String restore_sql = "restore table test_table from snapshot test_snapshot";
            std::unique_ptr<QueryContext> query_context = Mak...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `QueryContext`

```
            String restore_sql = "restore table test_table from snapshot test_snapshot";
            std::unique_ptr<QueryContext> query_context = Mak...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `QueryResult`

```
            std::unique_ptr<QueryContext> query_context = MakeQueryContext();
            QueryResult query_result = query_context->Query(restore_sql)...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `query_context`

```
import query_result;
import query_context;
import request_test;
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `query_result`

```
import logger;
import query_result;
import query_context;
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)


## R

### `Restore`

```
    // Test 1: Successful restore
    NewTxn *restore_txn = txn_mgr->BeginTxn(std::make_unique<String>("restore table"), TransactionType::kRestoreTabl...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `RestoreTableSnapshot`

```
    // Attempt to restore table
    status = restore_txn->RestoreTableSnapshot("default_db", table_snapshot);
    EXPECT_TRUE(status.ok());
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `Rollback`

```

    // Test 2: Rollback restore
    NewTxn *restore_txn1 = txn_mgr->BeginTxn(std::make_unique<String>("restore table"), TransactionType::kRestoreTabl...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `ready_`

```
    std::condition_variable cv_{};
    bool ready_{false};

```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `request_test`

```
import query_context;
import request_test;

```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `restore`

```

TEST_P(TableSnapshotTest, test_restore_table_rollback_basic) {
    using namespace infinity;
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `restore_sql`

```
        {
            String restore_sql = "restore table test_table from snapshot test_snapshot";
            std::unique_ptr<QueryContext> query_con...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `restore_txn`

```
    // Test 1: Successful restore
    NewTxn *restore_txn = txn_mgr->BeginTxn(std::make_unique<String>("restore table"), TransactionType::kRestoreTabl...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `restore_txn1`

```
    // Test 2: Rollback restore
    NewTxn *restore_txn1 = txn_mgr->BeginTxn(std::make_unique<String>("restore table"), TransactionType::kRestoreTable...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `restored`

```

    // Verify that the table was restored with data
    NewTxn *check_txn1 = txn_mgr->BeginTxn(std::make_unique<String>("check table"), TransactionTy...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `return`

```
            std::unique_lock<std::mutex> lock(mtx_);
            cv_.wait(lock, [this] { return ready_; });
            ready_ = false;
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `rollback`

```

TEST_P(TableSnapshotTest, test_restore_table_rollback_basic) {
    using namespace infinity;
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `rolled`

```
    EXPECT_TRUE(status.ok());
    // DO NOT call CommitTxn here - the transaction is already rolled back

```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)


## S

### `SetUp`

```

    void SetUp() override {
        NewRequestTest::SetUp();
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `SetupTestTable`

```
        NewRequestTest::SetUp();
        SetupTestTable();
    }
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `Show`

```
            EXPECT_TRUE(ok);
            LOG_INFO("Show snapshot: " + query_result.ToString());
        }
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `Snapshot`

```

class TableSnapshotTest : public NewRequestTest {
public:
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `SnapshotDir`

```
    // Deserialize the snapshot info
    String snapshot_dir = InfinityContext::instance().config()->SnapshotDir();
    std::shared_ptr<TableSnapshotI...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `Status`

```

        Status status = create_table_txn->CreateTable("default_db", table_def, ConflictType::kError);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `String`

```
        // Create a table to snapshot
        NewTxn *create_table_txn = txn_mgr->BeginTxn(std::make_unique<String>("create table"), TransactionType::...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `Successful`

```

    // Test 1: Successful restore
    NewTxn *restore_txn = txn_mgr->BeginTxn(std::make_unique<String>("restore table"), TransactionType::kRestoreTab...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `select`

```
    {
        String select_sql = "select * from test_table";
        std::unique_ptr<QueryContext> query_context = MakeQueryContext();
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `select_sql`

```
    {
        String select_sql = "select * from test_table";
        std::unique_ptr<QueryContext> query_context = MakeQueryContext();
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `set`

```
            std::shared_ptr<DataType> col_type = std::make_shared<DataType>(LogicalType::kInteger);
            std::shared_ptr<ColumnDef> col_def = s...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<TableSnapshotInfo> table_snapshot_;

```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `should`

```
    auto [table_info1, check_status1] = check_txn1->GetTableInfo("default_db", "test_table");
    EXPECT_TRUE(check_status1.ok()); // Table should exi...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `show`

```
    {
        String list_snapshots_sql = "show snapshots";
        std::unique_ptr<QueryContext> query_context = MakeQueryContext();
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `show_snapshot`

```

TEST_P(TableSnapshotTest, test_show_snapshot_multithreaded) {
    LOG_INFO("--test_show_snapshot_multithreaded--");
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `show_snapshot_sql`

```
        {
            String show_snapshot_sql = "show snapshots";
            std::unique_ptr<QueryContext> query_context = MakeQueryContext2();
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `size_t`

```

            for (size_t i = 1; i <= 3; i++) {
                column_vector->AppendValue(Value::MakeInt(i));
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `snapshot`

```
import new_txn;
import snapshot_info;
import data_type;
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `snapshot_dir`

```
    // Deserialize the snapshot info
    String snapshot_dir = InfinityContext::instance().config()->SnapshotDir();
    std::shared_ptr<TableSnapshotI...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `snapshot_info`

```
import new_txn;
import snapshot_info;
import data_type;
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `snapshot_txn`

```
        // Create snapshot using the correct method
        NewTxn *snapshot_txn = txn_mgr->BeginTxn(std::make_unique<String>("create snapshot"), Tran...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `snapshots`

```
    {
        String list_snapshots_sql = "show snapshots";
        std::unique_ptr<QueryContext> query_context = MakeQueryContext();
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `state`

```
import status;
import txn_state;
import new_txn_manager;
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `status`

```
import stl;
import status;
import txn_state;
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `std`

```
public:
    std::mutex mtx_{};
    std::condition_variable cv_{};
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `stl`

```
import infinity_context;
import stl;
import status;
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `storage`

```
        using namespace infinity;
        NewTxnManager *txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `succeeded`

```
            if (ok) {
                LOG_INFO("Restore table succeeded");
            } else {
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(TableSnapshotTest, test_restore_table_rollback_basic) {
    using namespace infinity;
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `Table`

```

class TableSnapshotTest : public NewRequestTest {
public:
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `TableDef`

```

        std::shared_ptr<TableDef> table_def = std::make_shared<TableDef>(std::make_shared<String>("default_db"),
                                    ...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `TableSnapshotInfo`

```

    std::shared_ptr<TableSnapshotInfo> table_snapshot_;

```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `TableSnapshotTest`

```

class TableSnapshotTest : public NewRequestTest {
public:
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `Test`

```

class TableSnapshotTest : public NewRequestTest {
public:
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams, TableSnapshotTest, ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH));

```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `ToString`

```
        if (ok) {
            LOG_INFO("Final table state: " + query_result.ToString());
        } else {
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `TransactionType`

```
        // Create a table to snapshot
        NewTxn *create_table_txn = txn_mgr->BeginTxn(std::make_unique<String>("create table"), TransactionType::...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `table`

```
import column_def;
import table_def;
import extra_ddl_info;
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `table_def`

```
import column_def;
import table_def;
import extra_ddl_info;
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `table_info`

```
    NewTxn *check_txn1 = txn_mgr->BeginTxn(std::make_unique<String>("check table"), TransactionType::kRead);
    auto [table_info1, check_status1] = c...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `table_info1`

```
    NewTxn *check_txn1 = txn_mgr->BeginTxn(std::make_unique<String>("check table"), TransactionType::kRead);
    auto [table_info1, check_status1] = c...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `table_snapshot`

```

    std::shared_ptr<TableSnapshotInfo> table_snapshot_;

```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `table_snapshot_`

```

    std::shared_ptr<TableSnapshotInfo> table_snapshot_;

```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `test_create_snapshot_same_name_multithreaded`

```

TEST_P(TableSnapshotTest, test_create_snapshot_same_name_multithreaded) {
    LOG_INFO("--test_create_snapshot_same_name_multithreaded--");
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `test_restore_table_create_table_multithreaded`

```

TEST_P(TableSnapshotTest, test_restore_table_create_table_multithreaded) {
    LOG_INFO("--test_restore_table_create_table_multithreaded--");
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `test_restore_table_rollback_basic`

```

TEST_P(TableSnapshotTest, test_restore_table_rollback_basic) {
    using namespace infinity;
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `test_restore_table_same_snapshot_multithreaded`

```

TEST_P(TableSnapshotTest, test_restore_table_same_snapshot_multithreaded) {
    LOG_INFO("--test_restore_table_same_snapshot_multithreaded--");
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `test_show_snapshot_multithreaded`

```

TEST_P(TableSnapshotTest, test_show_snapshot_multithreaded) {
    LOG_INFO("--test_show_snapshot_multithreaded--");
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `test_snapshot`

```
        NewTxn *snapshot_txn = txn_mgr->BeginTxn(std::make_unique<String>("create snapshot"), TransactionType::kCreateTableSnapshot);
        status =...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `test_table`

```
        std::shared_ptr<TableDef> table_def = std::make_shared<TableDef>(std::make_shared<String>("default_db"),
                                     ...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `testing`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams, TableSnapshotTest, ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH));

```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `that`

```

    // Verify that the table was restored with data
    NewTxn *check_txn1 = txn_mgr->BeginTxn(std::make_unique<String>("check table"), TransactionTy...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `the`

```

        // Insert data into the table
        NewTxn *insert_txn = txn_mgr->BeginTxn(std::make_unique<String>("insert data"), TransactionType::kAppen...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `this`

```

    auto thread_restore_table = [this]() {
        {
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `thread`

```
#include <mutex>
#include <thread>

```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `thread_create_snapshot1`

```

    auto thread_create_snapshot1 = [this]() {
        {
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `thread_create_snapshot2`

```

    auto thread_create_snapshot2 = [this]() {
        {
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `thread_create_table`

```

    auto thread_create_table = [this]() {
        {
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `thread_restore_snapshot1`

```

    auto thread_restore_snapshot1 = [this]() {
        {
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `thread_restore_snapshot2`

```

    auto thread_restore_snapshot2 = [this]() {
        {
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `thread_restore_table`

```

    auto thread_restore_table = [this]() {
        {
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `thread_show_snapshot`

```

    auto thread_show_snapshot = [this]() {
        {
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `tie`

```
    Status status;
    std::tie(table_snapshot, status) = TableSnapshotInfo::Deserialize(snapshot_dir, "test_snapshot");
    EXPECT_TRUE(status.ok());
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `transaction`

```

    // Now rollback the transaction
    status = restore_txn1->Rollback();
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `true`

```
            std::lock_guard<std::mutex> lock(mtx_);
            ready_ = true;
            cv_.notify_one();
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `txn_mgr`

```
        using namespace infinity;
        NewTxnManager *txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `txn_state`

```
import status;
import txn_state;
import new_txn_manager;
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `type`

```
import snapshot_info;
import data_type;
import logical_type;
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)


## U

### `unique_lock`

```
        {
            std::unique_lock<std::mutex> lock(mtx_);
            cv_.wait(lock, [this] { return ready_; });
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `unique_ptr`

```
            String restore_sql = "restore table test_table from snapshot test_snapshot";
            std::unique_ptr<QueryContext> query_context = Mak...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"
import base_test;
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)


## V

### `Value`

```
            for (size_t i = 1; i <= 3; i++) {
                column_vector->AppendValue(Value::MakeInt(i));
            }
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `Values`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams, TableSnapshotTest, ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH));

```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `Vector`

```

        Vector<std::shared_ptr<ColumnDef>> columns;
        {
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `Verify`

```

    // Verify that the table was restored with data
    NewTxn *check_txn1 = txn_mgr->BeginTxn(std::make_unique<String>("check table"), TransactionTy...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `value`

```
import column_vector;
import value;
import config;
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `values`

```
        {
            String insert_sql = "insert into t1 values(1, 'abc'), (2, 'def'), (3, 'ghi')";
            std::unique_ptr<QueryContext> query_c...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `varchar`

```
        {
            String create_table_sql = "create table test_table(c1 int, c2 varchar)";
            std::unique_ptr<QueryContext> query_context...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `void`

```

    void SetUp() override {
        NewRequestTest::SetUp();
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)


## W

### `wait`

```
            std::unique_lock<std::mutex> lock(mtx_);
            cv_.wait(lock, [this] { return ready_; });
            ready_ = false;
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `waiter`

```
    std::thread worker(thread_restore_table);
    std::thread waiter(thread_create_table);

```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `was`

```

    // Verify that the table was restored with data
    NewTxn *check_txn1 = txn_mgr->BeginTxn(std::make_unique<String>("check table"), TransactionTy...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `with`

```

    // Verify that the table was restored with data
    NewTxn *check_txn1 = txn_mgr->BeginTxn(std::make_unique<String>("check table"), TransactionTy...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `worked`

```

    // Verify that the table was not actually created (rollback worked)
    NewTxn *check_txn = txn_mgr->BeginTxn(std::make_unique<String>("check tab...
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)

### `worker`

```

    std::thread worker(thread_restore_table);
    std::thread waiter(thread_create_table);
```

[↑ Back to docs](table_snapshot_test_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
