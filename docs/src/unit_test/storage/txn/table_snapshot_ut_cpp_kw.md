# Keywords Index: table_snapshot_ut.cpp

**Source:** `src/unit_test/storage/txn/table_snapshot_ut.cpp`
**Total Keywords:** 256

---


## A

### `Append`

```
        for (IntegerT i = 0; i < 20; ++i) {
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppen...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `Attempt`

```

    // Attempt to restore table
    status = restore_txn->RestoreTableSnapshot("default_db", table_snapshot);
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `abc`

```
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
            auto input_block = MakeInput...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `abcdefghijklmnopqrstuvwxyz`

```
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
            auto input_block = MakeInput...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `actually`

```

    // Verify that the table was not actually created (rollback worked)
    NewTxn *check_txn = txn_mgr->BeginTxn(std::make_unique<std::string>("chec...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `after`

```
    auto [table_info, check_status] = check_txn->GetTableInfo("default_db", "tb1");
    EXPECT_FALSE(check_status.ok()); // Table should not exist aft...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `again`

```

    // Deserialize the snapshot info again
    std::tie(table_snapshot, status) = TableSnapshotInfo::Deserialize(snapshot_dir, "tb1_snapshot");
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `append`

```
        for (IntegerT i = 0; i < 20; ++i) {
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppen...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `auto`

```
        {
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
            auto st...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)


## B

### `BaseTestParamStr`

```

        BaseTestParamStr::TearDown();
    }
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `BeginTxn`

```
        {
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
            auto st...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :ut.request_test;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `bool`

```
    std::condition_variable cv_{};
    bool ready_{false};

```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)


## C

### `Checkpoint`

```

        // Create Checkpoint
        {
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `Cleanup`

```
        // {
        //     auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("cleanup"), TransactionType::kCleanup);
        //     Status ...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `ColumnDef`

```
    std::shared_ptr<std::string> db_name;
    std::shared_ptr<ColumnDef> column_def1;
    std::shared_ptr<ColumnDef> column_def2;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `CommitTxn`

```
            EXPECT_TRUE(status.ok());
            status = txn_mgr->CommitTxn(txn);
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `ConflictType`

```
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
            auto status = txn...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `ConstraintType`

```
        db_name = std::make_shared<std::string>("default_db");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logical...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `Create`

```

        // Create table
        {
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `CreateTable`

```
        {
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
            auto st...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `CreateTableSnapshot`

```
        {
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("create snapshot"), TransactionType::kCreateTableSnapshot);
        ...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `c_str`

```
        // std::string cmd = "rm -rf " + InfinityContext::instance().config()->SnapshotDir();
        // system(cmd.c_str());

```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `check`

```
            auto *wal_manager = InfinityContext::instance().storage()->wal_manager();
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `check_status`

```
    NewTxn *check_txn1 = txn_mgr->BeginTxn(std::make_unique<std::string>("check table"), TransactionType::kRead);
    auto [table_info1, check_status1...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `check_status1`

```
    NewTxn *check_txn1 = txn_mgr->BeginTxn(std::make_unique<std::string>("check table"), TransactionType::kRead);
    auto [table_info1, check_status1...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `check_txn`

```
    // Verify that the table was restored with data
    NewTxn *check_txn1 = txn_mgr->BeginTxn(std::make_unique<std::string>("check table"), Transacti...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `check_txn1`

```
    // Verify that the table was restored with data
    NewTxn *check_txn1 = txn_mgr->BeginTxn(std::make_unique<std::string>("check table"), Transacti...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `checkpoint`

```
            auto *wal_manager = InfinityContext::instance().storage()->wal_manager();
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `class`

```

class TableSnapshotTest : public NewRequestTest {
public:
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `cleanup`

```
        // {
        //     auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("cleanup"), TransactionType::kCleanup);
        //     Status ...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `clear`

```

    row_ids.clear();
    auto *txn1 = txn_mgr->BeginTxn(std::make_unique<std::string>("delete"), TransactionType::kDelete);
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `cmd`

```
    void TearDown() override {
        // std::string cmd = "rm -rf " + InfinityContext::instance().config()->SnapshotDir();
        // system(cmd.c_s...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `col1`

```
        db_name = std::make_shared<std::string>("default_db");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logical...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `col2`

```
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
        c...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `column_def`

```
import data_type;
import column_def;
import extra_ddl_info;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `column_def1`

```
    std::shared_ptr<std::string> db_name;
    std::shared_ptr<ColumnDef> column_def1;
    std::shared_ptr<ColumnDef> column_def2;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `column_def2`

```
    std::shared_ptr<ColumnDef> column_def1;
    std::shared_ptr<ColumnDef> column_def2;
    std::shared_ptr<std::string> table_name;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :table_def;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `condition_variable`

```
    std::mutex mtx_{};
    std::condition_variable cv_{};
    bool ready_{false};
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `config`

```
import :value;
import :config;
import :persistence_manager;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `conflict_snapshot`

```
        {
            std::string create_snapshot_sql = "create snapshot conflict_snapshot on table tb1";
            std::unique_ptr<QueryContext> qu...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `count`

```
    void PrintTableRowCount() {
        std::string select_sql = fmt::format("select count(*) from {}", *table_name);
        std::unique_ptr<QueryCon...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `create`

```
        {
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
            auto st...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `create_index_sql`

```
        {
            std::string create_index_sql = "create index idx1 on tb1(col1)";
            std::unique_ptr<QueryContext> query_context = MakeQ...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `create_snapshot`

```

TEST_P(TableSnapshotTest, test_create_snapshot_same_name_multithreaded) {
    LOG_INFO("--test_create_snapshot_same_name_multithreaded--");
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `create_snapshot_sql`

```
        {
            std::string create_snapshot_sql = "create snapshot conflict_snapshot on table tb1";
            std::unique_ptr<QueryContext> qu...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `create_table_sql`

```
        {
            std::string create_table_sql = "create table tb1(col1 int, col2 varchar)";
            std::unique_ptr<QueryContext> query_conte...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `created`

```

    // Verify that the table was not actually created (rollback worked)
    NewTxn *check_txn = txn_mgr->BeginTxn(std::make_unique<std::string>("chec...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `cv_`

```
    std::mutex mtx_{};
    std::condition_variable cv_{};
    bool ready_{false};
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)


## D

### `DataType`

```
        db_name = std::make_shared<std::string>("default_db");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logical...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `Delete`

```
    row_ids.clear();
    auto *txn1 = txn_mgr->BeginTxn(std::make_unique<std::string>("delete"), TransactionType::kDelete);
    for (size_t row_id = 1...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `Deserialize`

```

    // Deserialize the snapshot info
    std::string snapshot_dir = InfinityContext::instance().config()->SnapshotDir();
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `Drop`

```

        // Drop table
        {
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `DropTable`

```
        {
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::kDropTable);
            auto status...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `data`

```
import :snapshot_info;
import :data_block;
import :column_vector;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `data_block`

```
import :snapshot_info;
import :data_block;
import :column_vector;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `data_type`

```

import data_type;
import column_def;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `db_name`

```

    std::shared_ptr<std::string> db_name;
    std::shared_ptr<ColumnDef> column_def1;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `def`

```
import :column_vector;
import :table_def;
import :value;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `default_db`

```

        db_name = std::make_shared<std::string>("default_db");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logica...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `delete`

```

TEST_P(TableSnapshotTest, test_create_snapshot_delete_data) {
    {
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `drop`

```
        {
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::kDropTable);
            auto status...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `drop_table_txn1`

```

    NewTxn *drop_table_txn1 = txn_mgr->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::kDropTable);
    status = drop_table_tx...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)


## E

### `EXPECT_FALSE`

```
    auto [table_info, check_status] = check_txn->GetTableInfo("default_db", "tb1");
    EXPECT_FALSE(check_status.ok()); // Table should not exist aft...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
            auto status = txn->CreateTable(*db_name, std::move(table_def), ConflictType::kIgnore);
            EXPECT_TRUE(status.ok());
            s...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `else`

```
            LOG_INFO(fmt::format("RowCount: {}", query_result.ToString()));
        } else {
            LOG_INFO("GetTableRowCount failed");
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `exist`

```
    auto [table_info, check_status] = check_txn->GetTableInfo("default_db", "tb1");
    EXPECT_FALSE(check_status.ok()); // Table should not exist aft...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `extra_ddl_info`

```
import column_def;
import extra_ddl_info;
import logical_type;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)


## F

### `Final`

```
        EXPECT_TRUE(ok);
        LOG_INFO("Final snapshots: " + query_result.ToString());
    }
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `failed`

```
        } else {
            LOG_INFO("GetTableRowCount failed");
        }
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `false`

```
    std::condition_variable cv_{};
    bool ready_{false};

```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `fmt`

```
    void PrintTableRowCount() {
        std::string select_sql = fmt::format("select count(*) from {}", *table_name);
        std::unique_ptr<QueryCon...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `for`

```
    void PrintTableRowCount() {
        std::string select_sql = fmt::format("select count(*) from {}", *table_name);
        std::unique_ptr<QueryCon...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `format`

```
    void PrintTableRowCount() {
        std::string select_sql = fmt::format("select count(*) from {}", *table_name);
        std::unique_ptr<QueryCon...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `from`

```
    void PrintTableRowCount() {
        std::string select_sql = fmt::format("select count(*) from {}", *table_name);
        std::unique_ptr<QueryCon...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `fulltext`

```
        {
            std::string create_index_sql = "create index idx2 on tb1(col2) using fulltext";
            std::unique_ptr<QueryContext> query_...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)


## G

### `GetTableInfo`

```
    NewTxn *check_txn1 = txn_mgr->BeginTxn(std::make_unique<std::string>("check table"), TransactionType::kRead);
    auto [table_info1, check_status1...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `GetTableRowCount`

```
        } else {
            LOG_INFO("GetTableRowCount failed");
        }
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `ghi`

```
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
            auto input_block = MakeInput...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)


## H

### `HandleQueryResult`

```
        QueryResult query_result = query_context->Query(select_sql);
        bool ok = HandleQueryResult(query_result);
        if (ok) {
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

// INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams, TableSnapshotTest, ::testing::Values(BaseTestParamStr::NEW_VFS_OFF_BG_OFF_PATH));
INSTANTIATE_TE...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `InfinityContext`

```
    void TearDown() override {
        // std::string cmd = "rm -rf " + InfinityContext::instance().config()->SnapshotDir();
        // system(cmd.c_s...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `IntegerT`

```

        for (IntegerT i = 0; i < 20; ++i) {
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppe...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `idx1`

```
        {
            std::string create_index_sql = "create index idx1 on tb1(col1)";
            std::unique_ptr<QueryContext> query_context = MakeQ...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `idx2`

```
        {
            std::string create_index_sql = "create index idx2 on tb1(col2) using fulltext";
            std::unique_ptr<QueryContext> query_...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :ut.request_test;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `index`

```

        // Create index
        {
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.table_snapshot;

```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `infinity_context`

```
import :ut.request_test;
import :infinity_context;
import :status;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.table_snapshot;

```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `info`

```
import :new_txn;
import :snapshot_info;
import :data_block;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `input_block`

```
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
            auto input_block = MakeInput...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `insert`

```
        {
            std::string insert_sql = "insert into tb1 values(1, 'abc'), (2, 'def'), (3, 'ghi')";
            std::unique_ptr<QueryContext> q...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `insert_sql`

```
        {
            std::string insert_sql = "insert into tb1 values(1, 'abc'), (2, 'def'), (3, 'ghi')";
            std::unique_ptr<QueryContext> q...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `instance`

```
    void TearDown() override {
        // std::string cmd = "rm -rf " + InfinityContext::instance().config()->SnapshotDir();
        // system(cmd.c_s...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `int`

```

    void PrintTableRowCount() {
        std::string select_sql = fmt::format("select count(*) from {}", *table_name);
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `into`

```
        {
            std::string insert_sql = "insert into tb1 values(1, 'abc'), (2, 'def'), (3, 'ghi')";
            std::unique_ptr<QueryContext> q...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)


## J

### `join`

```

    if (worker.joinable()) {
        worker.join();
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `joinable`

```

    if (worker.joinable()) {
        worker.join();
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)


## L

### `LOG_INFO`

```
        if (ok) {
            LOG_INFO(fmt::format("RowCount: {}", query_result.ToString()));
        } else {
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `LastCheckpointTS`

```
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
            auto status = txn...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `Line`

```
    if (!status.ok()) {
        LOG_INFO(fmt::format("Line: {} message: {}", __LINE__, status.message()));
    }
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `LogicalType`

```
        db_name = std::make_shared<std::string>("default_db");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logical...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `list_snapshots_sql`

```
    {
        std::string list_snapshots_sql = "show snapshots";
        std::unique_ptr<QueryContext> query_context = MakeQueryContext();
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `lock`

```
import :snapshot_info;
import :data_block;
import :column_vector;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `lock_guard`

```
        {
            std::lock_guard<std::mutex> lock(mtx_);
            ready_ = true;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `logger`

```
import :persistence_manager;
import :logger;
import :query_result;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `logical_type`

```
import extra_ddl_info;
import logical_type;

```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)


## M

### `Make`

```
        std::string select_sql = fmt::format("select count(*) from {}", *table_name);
        std::unique_ptr<QueryContext> query_context = MakeQueryC...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `MakeInputBlock`

```
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
            auto input_block = MakeInput...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `MakeInt`

```
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
            auto input_block = MakeInput...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `MakeQueryContext`

```
        std::string select_sql = fmt::format("select count(*) from {}", *table_name);
        std::unique_ptr<QueryContext> query_context = MakeQueryC...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `MakeQueryContext2`

```
            std::string create_table_sql = "create table tb1(col1 int, col2 varchar)";
            std::unique_ptr<QueryContext> query_context = MakeQ...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `MakeVarchar`

```
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
            auto input_block = MakeInput...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `make_shared`

```

        db_name = std::make_shared<std::string>("default_db");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logica...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `make_unique`

```
        {
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
            auto st...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `message`

```
    if (!status.ok()) {
        LOG_INFO(fmt::format("Line: {} message: {}", __LINE__, status.message()));
    }
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `module`

```
module;

```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `move`

```
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
            auto status = txn...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `mtx_`

```
public:
    std::mutex mtx_{};
    std::condition_variable cv_{};
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `mutex`

```
public:
    std::mutex mtx_{};
    std::condition_variable cv_{};
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)


## N

### `NEW_CONFIG_PATH`

```
// INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams, TableSnapshotTest, ::testing::Values(BaseTestParamStr::NEW_VFS_OFF_BG_OFF_PATH));
INSTANTIATE_TES...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `NEW_VFS_OFF_BG_OFF_PATH`

```

// INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams, TableSnapshotTest, ::testing::Values(BaseTestParamStr::NEW_VFS_OFF_BG_OFF_PATH));
INSTANTIATE_TE...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `NewRequestTest`

```

class TableSnapshotTest : public NewRequestTest {
public:
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `NewTxn`

```
        using namespace infinity;
        NewTxnManager *txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `NewTxnManager`

```
        using namespace infinity;
        NewTxnManager *txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `Now`

```

    // Now rollback the transaction
    status = restore_txn1->Rollback();
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `new_txn`

```
import :txn_state;
import :new_txn_manager;
import :new_txn;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `new_txn_manager`

```
import :txn_state;
import :new_txn_manager;
import :new_txn;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `not`

```

    // Verify that the table was not actually created (rollback worked)
    NewTxn *check_txn = txn_mgr->BeginTxn(std::make_unique<std::string>("chec...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `notify_one`

```
            ready_ = true;
            cv_.notify_one();
        }
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)


## O

### `override`

```

    void TearDown() override {
        // std::string cmd = "rm -rf " + InfinityContext::instance().config()->SnapshotDir();
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)


## P

### `PrintTableRowCount`

```

    void PrintTableRowCount() {
        std::string select_sql = fmt::format("select count(*) from {}", *table_name);
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `persistence_manager`

```
import :config;
import :persistence_manager;
import :logger;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `public`

```

class TableSnapshotTest : public NewRequestTest {
public:
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `push_back`

```
    for (size_t row_id = 1000; row_id < 3000; ++row_id) {
        row_ids.push_back(RowID(0, row_id));
    }
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)


## Q

### `Query`

```
        std::string select_sql = fmt::format("select count(*) from {}", *table_name);
        std::unique_ptr<QueryContext> query_context = MakeQueryC...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `QueryContext`

```
        std::string select_sql = fmt::format("select count(*) from {}", *table_name);
        std::unique_ptr<QueryContext> query_context = MakeQueryC...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `QueryResult`

```
        std::unique_ptr<QueryContext> query_context = MakeQueryContext();
        QueryResult query_result = query_context->Query(select_sql);
       ...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `query_context`

```
import :query_result;
import :query_context;

```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `query_result`

```
import :logger;
import :query_result;
import :query_context;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)


## R

### `RestoreTableSnapshot`

```
    // Attempt to restore table
    status = restore_txn->RestoreTableSnapshot("default_db", table_snapshot);
    EXPECT_TRUE(status.ok());
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `Rollback`

```

    // Test 2: Rollback restore
    NewTxn *restore_txn1 = txn_mgr->BeginTxn(std::make_unique<std::string>("restore table"), TransactionType::kRestor...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `RowCount`

```

    void PrintTableRowCount() {
        std::string select_sql = fmt::format("select count(*) from {}", *table_name);
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `RowID`

```
    Status status;
    std::vector<RowID> row_ids;

```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `ready_`

```
    std::condition_variable cv_{};
    bool ready_{false};

```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `request_test`

```
import :ut.base_test;
import :ut.request_test;
import :infinity_context;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `restore`

```

TEST_P(TableSnapshotTest, test_restore_table_rollback_basic) {
    using namespace infinity;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `restore_sql`

```
        {
            std::string restore_sql = "restore table snapshot tb1_snapshot";
            std::unique_ptr<QueryContext> query_context = MakeQ...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `restore_txn`

```
    // Test 1: Successful restore
    NewTxn *restore_txn = txn_mgr->BeginTxn(std::make_unique<std::string>("restore table"), TransactionType::kRestor...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `restore_txn1`

```
    // Test 2: Rollback restore
    NewTxn *restore_txn1 = txn_mgr->BeginTxn(std::make_unique<std::string>("restore table"), TransactionType::kRestore...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `restored`

```

    // Verify that the table was restored with data
    NewTxn *check_txn1 = txn_mgr->BeginTxn(std::make_unique<std::string>("check table"), Transact...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `return`

```
            std::unique_lock<std::mutex> lock(mtx_);
            cv_.wait(lock, [this] { return ready_; });
            ready_ = false;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `rollback`

```

TEST_P(TableSnapshotTest, test_restore_table_rollback_basic) {
    using namespace infinity;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `row_id`

```
    Status status;
    std::vector<RowID> row_ids;

```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `row_ids`

```
    Status status;
    std::vector<RowID> row_ids;

```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)


## S

### `SetUp`

```

    void SetUp() override {
        NewRequestTest::SetUp();
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `SetupTestTable`

```
        NewRequestTest::SetUp();
        SetupTestTable();
    }
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `Show`

```
            EXPECT_TRUE(ok);
            LOG_INFO("Show snapshot: " + query_result.ToString());
        }
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `SnapshotDir`

```
    void TearDown() override {
        // std::string cmd = "rm -rf " + InfinityContext::instance().config()->SnapshotDir();
        // system(cmd.c_s...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `Status`

```
        //     auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("cleanup"), TransactionType::kCleanup);
        //     Status status = txn-...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `Successful`

```

    // Test 1: Successful restore
    NewTxn *restore_txn = txn_mgr->BeginTxn(std::make_unique<std::string>("restore table"), TransactionType::kResto...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `select`

```
    void PrintTableRowCount() {
        std::string select_sql = fmt::format("select count(*) from {}", *table_name);
        std::unique_ptr<QueryCon...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `select_sql`

```
    void PrintTableRowCount() {
        std::string select_sql = fmt::format("select count(*) from {}", *table_name);
        std::unique_ptr<QueryCon...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `set`

```
        db_name = std::make_shared<std::string>("default_db");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logical...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<std::string> db_name;
    std::shared_ptr<ColumnDef> column_def1;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `should`

```
    auto [table_info, check_status] = check_txn->GetTableInfo("default_db", "tb1");
    EXPECT_FALSE(check_status.ok()); // Table should not exist aft...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `show`

```
    {
        std::string list_snapshots_sql = "show snapshots";
        std::unique_ptr<QueryContext> query_context = MakeQueryContext();
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `show_snapshot`

```

TEST_P(TableSnapshotTest, test_show_snapshot_multithreaded) {
    LOG_INFO("--test_show_snapshot_multithreaded--");
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `show_snapshot_sql`

```
        {
            std::string show_snapshot_sql = "show snapshots";
            std::unique_ptr<QueryContext> query_context = MakeQueryContext2();
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `size_t`

```
    auto *txn1 = txn_mgr->BeginTxn(std::make_unique<std::string>("delete"), TransactionType::kDelete);
    for (size_t row_id = 1000; row_id < 3000; +...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `snapshot`

```

module infinity_core:ut.table_snapshot;

```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `snapshot_dir`

```
    // Deserialize the snapshot info
    std::string snapshot_dir = InfinityContext::instance().config()->SnapshotDir();
    std::shared_ptr<TableSnap...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `snapshot_info`

```
import :new_txn;
import :snapshot_info;
import :data_block;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `snapshots`

```
    {
        std::string list_snapshots_sql = "show snapshots";
        std::unique_ptr<QueryContext> query_context = MakeQueryContext();
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `sql`

```
    void PrintTableRowCount() {
        std::string select_sql = fmt::format("select count(*) from {}", *table_name);
        std::unique_ptr<QueryCon...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `status`

```
import :infinity_context;
import :status;
import :txn_state;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `std`

```
public:
    std::mutex mtx_{};
    std::condition_variable cv_{};
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `storage`

```
        using namespace infinity;
        NewTxnManager *txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `string`

```

    std::shared_ptr<std::string> db_name;
    std::shared_ptr<ColumnDef> column_def1;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `succeeded`

```
            if (ok) {
                LOG_INFO("std::Thread 1: restore table snapshot tb1_snapshot succeeded");
            } else {
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `system`

```
        // std::string cmd = "rm -rf " + InfinityContext::instance().config()->SnapshotDir();
        // system(cmd.c_str());

```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(TableSnapshotTest, test_restore_table_rollback_basic) {
    using namespace infinity;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `Table`

```

class TableSnapshotTest : public NewRequestTest {
public:
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `TableDef`

```
    std::shared_ptr<std::string> table_name;
    std::shared_ptr<TableDef> table_def;
    std::shared_ptr<std::string> table_snapshot_name;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `TableSnapshotInfo`

```

    std::shared_ptr<TableSnapshotInfo> table_snapshot_;

```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `TableSnapshotTest`

```

class TableSnapshotTest : public NewRequestTest {
public:
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `TearDown`

```

    void TearDown() override {
        // std::string cmd = "rm -rf " + InfinityContext::instance().config()->SnapshotDir();
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `Test`

```

class TableSnapshotTest : public NewRequestTest {
public:
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

// INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams, TableSnapshotTest, ::testing::Values(BaseTestParamStr::NEW_VFS_OFF_BG_OFF_PATH));
INSTANTIATE_TE...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `Thread`

```
            if (ok) {
                LOG_INFO("std::Thread 1: restore table snapshot tb1_snapshot succeeded");
            } else {
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `ToString`

```
        if (ok) {
            LOG_INFO(fmt::format("RowCount: {}", query_result.ToString()));
        } else {
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `TransactionType`

```
        {
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
            auto st...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `table`

```

module infinity_core:ut.table_snapshot;

```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `table_def`

```
import :column_vector;
import :table_def;
import :value;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `table_info`

```
    NewTxn *check_txn1 = txn_mgr->BeginTxn(std::make_unique<std::string>("check table"), TransactionType::kRead);
    auto [table_info1, check_status1...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `table_info1`

```
    NewTxn *check_txn1 = txn_mgr->BeginTxn(std::make_unique<std::string>("check table"), TransactionType::kRead);
    auto [table_info1, check_status1...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `table_name`

```
    std::shared_ptr<ColumnDef> column_def2;
    std::shared_ptr<std::string> table_name;
    std::shared_ptr<TableDef> table_def;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `table_snapshot`

```

module infinity_core:ut.table_snapshot;

```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `table_snapshot_`

```
    std::shared_ptr<TableDef> table_def;
    std::shared_ptr<std::string> table_snapshot_name;

```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `table_snapshot_name`

```
    std::shared_ptr<TableDef> table_def;
    std::shared_ptr<std::string> table_snapshot_name;

```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `tb1`

```
        column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
        t...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `tb1_snapshot`

```
        table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), {column_def1, column_def2});
        table_snapshot_name = st...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `test_create_snapshot_delete_data`

```

TEST_P(TableSnapshotTest, test_create_snapshot_delete_data) {
    {
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `test_create_snapshot_insert_data`

```

TEST_P(TableSnapshotTest, test_create_snapshot_insert_data) {
    using namespace infinity;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `test_create_snapshot_same_name_multithreaded`

```

TEST_P(TableSnapshotTest, test_create_snapshot_same_name_multithreaded) {
    LOG_INFO("--test_create_snapshot_same_name_multithreaded--");
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `test_delete`

```
    auto *txn2 = txn_mgr->BeginTxn(std::make_unique<std::string>("create snapshot"), TransactionType::kCreateTableSnapshot);
    status = txn2->Create...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `test_insert`

```
    auto *txn2 = txn_mgr->BeginTxn(std::make_unique<std::string>("create snapshot"), TransactionType::kCreateTableSnapshot);
    status = txn2->Create...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `test_restore_table_create_table_multithreaded`

```

TEST_P(TableSnapshotTest, test_restore_table_create_table_multithreaded) {
    LOG_INFO("--test_restore_table_create_table_multithreaded--");
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `test_restore_table_rollback_basic`

```

TEST_P(TableSnapshotTest, test_restore_table_rollback_basic) {
    using namespace infinity;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `test_restore_table_same_snapshot_multithreaded`

```

TEST_P(TableSnapshotTest, test_restore_table_same_snapshot_multithreaded) {
    LOG_INFO("--test_restore_table_same_snapshot_multithreaded--");
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `test_show_snapshot_multithreaded`

```

TEST_P(TableSnapshotTest, test_show_snapshot_multithreaded) {
    LOG_INFO("--test_show_snapshot_multithreaded--");
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `testing`

```

// INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams, TableSnapshotTest, ::testing::Values(BaseTestParamStr::NEW_VFS_OFF_BG_OFF_PATH));
INSTANTIATE_TE...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `that`

```

    // Verify that the table was restored with data
    NewTxn *check_txn1 = txn_mgr->BeginTxn(std::make_unique<std::string>("check table"), Transact...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `the`

```

    // Deserialize the snapshot info
    std::string snapshot_dir = InfinityContext::instance().config()->SnapshotDir();
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `this`

```

    auto thread_restore_table = [this]() {
        {
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `thread`

```

TEST_P(TableSnapshotTest, test_restore_table_create_table_multithreaded) {
    LOG_INFO("--test_restore_table_create_table_multithreaded--");
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `thread_create_snapshot1`

```

    auto thread_create_snapshot1 = [this]() {
        {
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `thread_create_snapshot2`

```

    auto thread_create_snapshot2 = [this]() {
        {
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `thread_create_table`

```

    auto thread_create_table = [this]() {
        {
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `thread_restore_snapshot1`

```

    auto thread_restore_snapshot1 = [this]() {
        {
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `thread_restore_snapshot2`

```

    auto thread_restore_snapshot2 = [this]() {
        {
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `thread_restore_table`

```

    auto thread_restore_table = [this]() {
        {
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `thread_show_snapshot`

```

    auto thread_show_snapshot = [this]() {
        {
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `tie`

```
    Status status;
    std::tie(table_snapshot, status) = TableSnapshotInfo::Deserialize(snapshot_dir, "tb1_snapshot");
    EXPECT_TRUE(status.ok());
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `transaction`

```

    // Now rollback the transaction
    status = restore_txn1->Rollback();
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `true`

```
            std::lock_guard<std::mutex> lock(mtx_);
            ready_ = true;
            cv_.notify_one();
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `txn`

```
import :status;
import :txn_state;
import :new_txn_manager;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `txn1`

```
    // Verify that the table was restored with data
    NewTxn *check_txn1 = txn_mgr->BeginTxn(std::make_unique<std::string>("check table"), Transacti...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `txn2`

```

    auto *txn2 = txn_mgr->BeginTxn(std::make_unique<std::string>("create snapshot"), TransactionType::kCreateTableSnapshot);
    status = txn2->Creat...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `txn3`

```

    auto *txn3 = txn_mgr->BeginTxn(std::make_unique<std::string>("delete"), TransactionType::kDelete);

```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `txn_mgr`

```
        using namespace infinity;
        NewTxnManager *txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `txn_state`

```
import :status;
import :txn_state;
import :new_txn_manager;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)


## U

### `unique_lock`

```
        {
            std::unique_lock<std::mutex> lock(mtx_);
            cv_.wait(lock, [this] { return ready_; });
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `unique_ptr`

```
        std::string select_sql = fmt::format("select count(*) from {}", *table_name);
        std::unique_ptr<QueryContext> query_context = MakeQueryC...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)


## V

### `Value`

```
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
            auto input_block = MakeInput...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `Values`

```

// INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams, TableSnapshotTest, ::testing::Values(BaseTestParamStr::NEW_VFS_OFF_BG_OFF_PATH));
INSTANTIATE_TE...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `Verify`

```

    // Verify that the table was restored with data
    NewTxn *check_txn1 = txn_mgr->BeginTxn(std::make_unique<std::string>("check table"), Transact...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `value`

```
import :table_def;
import :value;
import :config;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `values`

```
        {
            std::string insert_sql = "insert into tb1 values(1, 'abc'), (2, 'def'), (3, 'ghi')";
            std::unique_ptr<QueryContext> q...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `varchar`

```
        {
            std::string create_table_sql = "create table tb1(col1 int, col2 varchar)";
            std::unique_ptr<QueryContext> query_conte...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `vector`

```
import :data_block;
import :column_vector;
import :table_def;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `void`

```

    void PrintTableRowCount() {
        std::string select_sql = fmt::format("select count(*) from {}", *table_name);
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)


## W

### `wait`

```
            std::unique_lock<std::mutex> lock(mtx_);
            cv_.wait(lock, [this] { return ready_; });
            ready_ = false;
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `waiter`

```
    std::thread worker(thread_restore_table);
    std::thread waiter(thread_create_table);

```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `wal_manager`

```
        {
            auto *wal_manager = InfinityContext::instance().storage()->wal_manager();
            auto *txn = txn_mgr->BeginTxn(std::make_un...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `was`

```

    // Verify that the table was restored with data
    NewTxn *check_txn1 = txn_mgr->BeginTxn(std::make_unique<std::string>("check table"), Transact...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `with`

```

    // Verify that the table was restored with data
    NewTxn *check_txn1 = txn_mgr->BeginTxn(std::make_unique<std::string>("check table"), Transact...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `worked`

```

    // Verify that the table was not actually created (rollback worked)
    NewTxn *check_txn = txn_mgr->BeginTxn(std::make_unique<std::string>("chec...
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)

### `worker`

```

    std::thread worker(thread_restore_table);
    std::thread waiter(thread_create_table);
```

[↑ Back to docs](table_snapshot_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
