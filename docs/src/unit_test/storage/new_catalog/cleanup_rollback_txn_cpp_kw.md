# Keywords Index: cleanup_rollback_txn.cpp

**Source:** `src/unit_test/storage/new_catalog/cleanup_rollback_txn.cpp`
**Total Keywords:** 195

---


## A

### `AppendValue`

```
            for (u32 i = 0; i < block_row_cnt; i += 2) {
                col.AppendValue(v1);
                col.AppendValue(v2);
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `abc`

```
            col2->Initialize();
            append_to_col(*col2, Value::MakeVarchar("abc"), Value::MakeVarchar("abcdefghijklmnopqrstuvwxyz"));
       ...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `abcdefghijklmnopqrstuvwxyz`

```
            col2->Initialize();
            append_to_col(*col2, Value::MakeVarchar("abc"), Value::MakeVarchar("abcdefghijklmnopqrstuvwxyz"));
       ...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `absolute`

```
    void Init() {
        auto config_path = std::make_shared<std::string>(std::filesystem::absolute(GetParam()));
        infinity::InfinityContext::...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `add`

```
TEST_P(TestTxnCleanupRollbackTxn, test_import_with_index_rollback_cleanup) {
    // there may be many rollback, add rollback test case
    using names...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `append_to_col`

```
        auto input_block = std::make_shared<DataBlock>();
        auto append_to_col = [&](ColumnVector &col, const Value &v1, const Value &v2) {
    ...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `auto`

```
    void Init() {
        auto config_path = std::make_shared<std::string>(std::filesystem::absolute(GetParam()));
        infinity::InfinityContext::...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)


## B

### `BaseTestParamStr`

```

class TestTxnCleanupRollbackTxn : public BaseTestParamStr {
public:
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `BeginTxn`

```
    void Cleanup() {
        auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<String>("cleanup"), TransactionType::kCleanup);
        Status status...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `block`

```
import :meta_info;
import :data_block;
import :column_vector;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;
import :column_meta;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `block_row_cnt`

```

    u32 block_row_cnt = 8192;
    auto make_input_block = [&] {
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `buffer_handle`

```
import :buffer_obj;
import :buffer_handle;
import :secondary_index_in_mem;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `buffer_obj`

```
import :new_txn_store;
import :buffer_obj;
import :buffer_handle;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)


## C

### `CheckFilePaths`

```

    CheckFilePaths(delete_file_paths_, exist_file_paths_);
}
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `Checkpoint`

```

    void Checkpoint() {
        auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<String>("checkpoint"), TransactionType::kNewCheckpoint);
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `Cleanup`

```

class TestTxnCleanupRollbackTxn : public BaseTestParamStr {
public:
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `ColumnDef`

```
    std::shared_ptr<String> db_name = std::make_shared<String>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `ColumnVector`

```
        auto input_block = std::make_shared<DataBlock>();
        auto append_to_col = [&](ColumnVector &col, const Value &v1, const Value &v2) {
    ...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `CommitTxn`

```
        EXPECT_TRUE(status.ok());
        status = new_txn_mgr_->CommitTxn(txn);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `ConflictType`

```
        auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<String>("create db"), TransactionType::kCreateTable);
        Status status = txn->CreateT...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `ConstraintType`

```
    std::shared_ptr<String> db_name = std::make_shared<String>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `CreateIndex`

```
        auto *txn =
            new_txn_mgr_->BeginTxn(std::make_unique<String>(fmt::format("create index {}", *index_base->index_name_)), Transaction...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `CreateTable`

```
    {
        auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<String>("create db"), TransactionType::kCreateTable);
        Status status = txn->C...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `case`

```
TEST_P(TestTxnCleanupRollbackTxn, test_import_with_index_rollback_cleanup) {
    // there may be many rollback, add rollback test case
    using names...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `catalog_meta`

```
import :db_meta;
import :catalog_meta;
import :mem_index;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `checkpoint`

```
    void Checkpoint() {
        auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<String>("checkpoint"), TransactionType::kNewCheckpoint);
        S...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `chunk_index_meta`

```
import :segment_index_meta;
import :chunk_index_meta;
import :db_meta;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `class`

```

class TestTxnCleanupRollbackTxn : public BaseTestParamStr {
public:
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `cleanup`

```

module infinity_core:ut.cleanup_rollback_txn;

```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `cleanup_rollback_txn`

```

module infinity_core:ut.cleanup_rollback_txn;

```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `col`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `col1`

```
    std::shared_ptr<String> db_name = std::make_shared<String>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `col2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `column_def`

```
import extra_ddl_info;
import column_def;
import data_type;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `column_def1`

```
    std::shared_ptr<String> db_name = std::make_shared<String>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `column_def2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `column_meta`

```
import :block_meta;
import :column_meta;
import :table_meta;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `config_path`

```
    void Init() {
        auto config_path = std::make_shared<std::string>(std::filesystem::absolute(GetParam()));
        infinity::InfinityContext::...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `const`

```
import statement_common;
import constant_expr;

```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `constant_expr`

```
import statement_common;
import constant_expr;

```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `create`

```
    {
        auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<String>("create db"), TransactionType::kCreateTable);
        Status status = txn->C...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `create_index`

```
    }
    auto create_index = [&](const std::shared_ptr<IndexBase> &index_base) {
        auto *txn =
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)


## D

### `DataBlock`

```
    auto make_input_block = [&] {
        auto input_block = std::make_shared<DataBlock>();
        auto append_to_col = [&](ColumnVector &col, const ...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `DataType`

```
    std::shared_ptr<String> db_name = std::make_shared<String>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `DropDatabase`

```
        auto *txn_drop_db = new_txn_mgr_->BeginTxn(std::make_unique<String>("drop db"), TransactionType::kDropDB);
        status = txn_drop_db->DropD...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `data_block`

```
import :meta_info;
import :data_block;
import :column_vector;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `db1`

```

    std::shared_ptr<String> db_name = std::make_shared<String>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataTyp...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `db_meta`

```
import :chunk_index_meta;
import :db_meta;
import :catalog_meta;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `db_name`

```

    std::shared_ptr<String> db_name = std::make_shared<String>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataTyp...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `defer_op`

```
import :index_bmp;
import :defer_op;
import :meta_info;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `delete_file_paths_`

```
    WalManager *wal_manager_;
    Vector<String> delete_file_paths_;
    Vector<String> exist_file_paths_;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `drop`

```

        auto *txn_drop_db = new_txn_mgr_->BeginTxn(std::make_unique<String>("drop db"), TransactionType::kDropDB);
        status = txn_drop_db->Drop...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)


## E

### `EXPECT_EQ`

```
        size_t kv_num = new_txn_mgr_->KeyValueNum();
        EXPECT_EQ(kv_num, 3);

```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `EXPECT_FALSE`

```
        status = new_txn_mgr_->CommitTxn(txn_import);
        EXPECT_FALSE(status.ok());
    }
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `EXPECT_TRUE`

```
        Status status = txn->Cleanup();
        EXPECT_TRUE(status.ok());
        status = new_txn_mgr_->CommitTxn(txn);
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `embedding_info`

```
import logical_type;
import embedding_info;
import sparse_info;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `exist_file_paths_`

```
    Vector<String> delete_file_paths_;
    Vector<String> exist_file_paths_;
};
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `extra_ddl_info`

```

import extra_ddl_info;
import column_def;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)


## F

### `Finalize`

```
        }
        input_block->Finalize();
        return input_block;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `false`

```
        auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<String>("checkpoint"), TransactionType::kNewCheckpoint);
        Status status = txn->Chec...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `file_name`

```
    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<String>(), "f...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `filesystem`

```
    void Init() {
        auto config_path = std::make_shared<std::string>(std::filesystem::absolute(GetParam()));
        infinity::InfinityContext::...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `fmt`

```
        auto *txn =
            new_txn_mgr_->BeginTxn(std::make_unique<String>(fmt::format("create index {}", *index_base->index_name_)), Transaction...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `for`

```
        auto *txn =
            new_txn_mgr_->BeginTxn(std::make_unique<String>(fmt::format("create index {}", *index_base->index_name_)), Transaction...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `format`

```
        auto *txn =
            new_txn_mgr_->BeginTxn(std::make_unique<String>(fmt::format("create index {}", *index_base->index_name_)), Transaction...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)


## G

### `GetParam`

```
    void Init() {
        auto config_path = std::make_shared<std::string>(std::filesystem::absolute(GetParam()));
        infinity::InfinityContext::...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnCleanupRollbackTxn,
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `Import`

```
    {
        auto *txn_import = new_txn_mgr_->BeginTxn(std::make_unique<String>("import"), TransactionType::kImport);
        Vector<std::shared_ptr<...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `IndexBase`

```
    }
    auto create_index = [&](const std::shared_ptr<IndexBase> &index_base) {
        auto *txn =
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `IndexFullText`

```
    auto index_name2 = std::make_shared<String>("index2");
    auto index_def2 = IndexFullText::Make(index_name2, std::make_shared<String>(), "file_na...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `IndexSecondary`

```
    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<String>(), "f...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `InfinityContext`

```

        new_txn_mgr_ = infinity::InfinityContext::instance().storage()->new_txn_manager();
        wal_manager_ = infinity::InfinityContext::instance...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `Init`

```

    void Init() {
        auto config_path = std::make_shared<std::string>(std::filesystem::absolute(GetParam()));
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `InitPhase1`

```
        auto config_path = std::make_shared<std::string>(std::filesystem::absolute(GetParam()));
        infinity::InfinityContext::instance().InitPha...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `InitPhase2`

```
        infinity::InfinityContext::instance().InitPhase1(config_path);
        infinity::InfinityContext::instance().InitPhase2();

```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `Initialize`

```
        };
        // Initialize input block
        {
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `InsertVector`

```
            append_to_col(*col1, Value::MakeInt(1), Value::MakeInt(2));
            input_block->InsertVector(col1, 0);
        }
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `index`

```
import :table_def;
import :index_base;
import :index_secondary;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `index1`

```
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<String>(), {column_def1, column_def2});
    auto index_name1 = std::make_sha...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `index2`

```
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<String>(), "file_name", {column_def1->name()});
    auto index_name2 = std::m...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `index_base`

```
import :table_def;
import :index_base;
import :index_secondary;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `index_bmp`

```
import :index_hnsw;
import :index_bmp;
import :defer_op;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `index_def1`

```
    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<String>(), "f...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `index_def2`

```
    auto index_name2 = std::make_shared<String>("index2");
    auto index_def2 = IndexFullText::Make(index_name2, std::make_shared<String>(), "file_na...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `index_emvb`

```
import :index_filter_evaluators;
import :index_emvb;
import :wal_manager;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `index_filter_evaluators`

```
import :roaring_bitmap;
import :index_filter_evaluators;
import :index_emvb;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `index_full_text`

```
import :index_ivf;
import :index_full_text;
import :index_hnsw;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `index_hnsw`

```
import :index_full_text;
import :index_hnsw;
import :index_bmp;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `index_ivf`

```
import :index_secondary;
import :index_ivf;
import :index_full_text;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `index_name1`

```
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<String>(), {column_def1, column_def2});
    auto index_name1 = std::make_sha...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `index_name2`

```
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<String>(), "file_name", {column_def1->name()});
    auto index_name2 = std::m...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `index_name_`

```
        auto *txn =
            new_txn_mgr_->BeginTxn(std::make_unique<String>(fmt::format("create index {}", *index_base->index_name_)), Transaction...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `index_secondary`

```
import :index_base;
import :index_secondary;
import :index_ivf;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.cleanup_rollback_txn;

```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `infinity_context`

```
import :new_txn_manager;
import :infinity_context;
import :txn_state;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.cleanup_rollback_txn;

```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `infinity_exception`

```
import :txn_state;
import :infinity_exception;
import :table_def;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `input`

```
    u32 block_row_cnt = 8192;
    auto make_input_block = [&] {
        auto input_block = std::make_shared<DataBlock>();
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `input_block`

```
    u32 block_row_cnt = 8192;
    auto make_input_block = [&] {
        auto input_block = std::make_shared<DataBlock>();
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `input_blocks`

```
        auto *txn_import = new_txn_mgr_->BeginTxn(std::make_unique<String>("import"), TransactionType::kImport);
        Vector<std::shared_ptr<DataBl...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `instance`

```

        new_txn_mgr_ = infinity::InfinityContext::instance().storage()->new_txn_manager();
        wal_manager_ = infinity::InfinityContext::instance...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `internal_types`

```
import sparse_info;
import internal_types;
import statement_common;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)


## K

### `KeyValueNum`

```

        size_t kv_num = new_txn_mgr_->KeyValueNum();
        EXPECT_EQ(kv_num, 3);
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `kv_code`

```
import :value;
import :kv_code;
import :kv_store;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `kv_num`

```

        size_t kv_num = new_txn_mgr_->KeyValueNum();
        EXPECT_EQ(kv_num, 3);
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `kv_store`

```
import :kv_code;
import :kv_store;
import :new_txn;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)


## L

### `LastCheckpointTS`

```
        auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<String>("checkpoint"), TransactionType::kNewCheckpoint);
        Status status = txn->Chec...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `LogicalType`

```
    std::shared_ptr<String> db_name = std::make_shared<String>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import embedding_info;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)


## M

### `Make`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<String>(), {colu...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `MakeInt`

```
            col1->Initialize();
            append_to_col(*col1, Value::MakeInt(1), Value::MakeInt(2));
            input_block->InsertVector(col1, 0)...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `MakeVarchar`

```
            col2->Initialize();
            append_to_col(*col2, Value::MakeVarchar("abc"), Value::MakeVarchar("abcdefghijklmnopqrstuvwxyz"));
       ...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `make_input_block`

```
    u32 block_row_cnt = 8192;
    auto make_input_block = [&] {
        auto input_block = std::make_shared<DataBlock>();
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `make_shared`

```
    void Init() {
        auto config_path = std::make_shared<std::string>(std::filesystem::absolute(GetParam()));
        infinity::InfinityContext::...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `make_unique`

```
    void Cleanup() {
        auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<String>("cleanup"), TransactionType::kCleanup);
        Status status...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `many`

```
TEST_P(TestTxnCleanupRollbackTxn, test_import_with_index_rollback_cleanup) {
    // there may be many rollback, add rollback test case
    using names...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `may`

```
TEST_P(TestTxnCleanupRollbackTxn, test_import_with_index_rollback_cleanup) {
    // there may be many rollback, add rollback test case
    using names...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `mem_index`

```
import :catalog_meta;
import :mem_index;
import :roaring_bitmap;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `meta_info`

```
import :defer_op;
import :meta_info;
import :data_block;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `module`

```
module;

```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `move`

```
        auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<String>("create db"), TransactionType::kCreateTable);
        Status status = txn->CreateT...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)


## N

### `NEW_CONFIG_PATH`

```
                         TestTxnCleanupRollbackTxn,
                         ::testing::Values(BaseTestParamStr::NEW_VFS_OFF_CONFIG_PATH, BaseTestPara...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `NEW_VFS_OFF_CONFIG_PATH`

```
                         TestTxnCleanupRollbackTxn,
                         ::testing::Values(BaseTestParamStr::NEW_VFS_OFF_CONFIG_PATH, BaseTestPara...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `NewTxnManager`

```
protected:
    NewTxnManager *new_txn_mgr_;
    WalManager *wal_manager_;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `name`

```

using namespace infinity;

```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `new_catalog`

```
import :status;
import :new_catalog;
import :new_txn_manager;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `new_txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `new_txn_manager`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `new_txn_mgr_`

```

        new_txn_mgr_ = infinity::InfinityContext::instance().storage()->new_txn_manager();
        wal_manager_ = infinity::InfinityContext::instance...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `new_txn_store`

```
import :new_txn;
import :new_txn_store;
import :buffer_obj;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `nullptr`

```

        new_txn_mgr_ = nullptr;
        BaseTestParamStr::TearDown();
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)


## O

### `override`

```
public:
    void SetUp() override {
        BaseTestParamStr::SetUp();
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)


## P

### `PrintAllKeyValue`

```
    void TearDown() override {
        new_txn_mgr_->PrintAllKeyValue();

```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `protected`

```

protected:
    NewTxnManager *new_txn_mgr_;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `public`

```

class TestTxnCleanupRollbackTxn : public BaseTestParamStr {
public:
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)


## R

### `return`

```
        input_block->Finalize();
        return input_block;
    };
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `roaring_bitmap`

```
import :mem_index;
import :roaring_bitmap;
import :index_filter_evaluators;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `rollback`

```

module infinity_core:ut.cleanup_rollback_txn;

```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)


## S

### `SetUp`

```
public:
    void SetUp() override {
        BaseTestParamStr::SetUp();
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `Status`

```
        auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<String>("cleanup"), TransactionType::kCleanup);
        Status status = txn->Cleanup();
  ...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `String`

```
    void Cleanup() {
        auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<String>("cleanup"), TransactionType::kCleanup);
        Status status...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `secondary_index_data`

```
import :secondary_index_in_mem;
import :secondary_index_data;
import :segment_meta;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `secondary_index_in_mem`

```
import :buffer_handle;
import :secondary_index_in_mem;
import :secondary_index_data;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `segment_index_meta`

```
import :table_index_meta;
import :segment_index_meta;
import :chunk_index_meta;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `segment_meta`

```
import :secondary_index_data;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `set`

```
    std::shared_ptr<String> db_name = std::make_shared<String>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<String> db_name = std::make_shared<String>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataTyp...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `size_t`

```

        size_t kv_num = new_txn_mgr_->KeyValueNum();
        EXPECT_EQ(kv_num, 3);
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `sparse_info`

```
import embedding_info;
import sparse_info;
import internal_types;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `statement_common`

```
import internal_types;
import statement_common;
import constant_expr;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `status`

```
import third_party;
import :status;
import :new_catalog;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `std`

```
    void Init() {
        auto config_path = std::make_shared<std::string>(std::filesystem::absolute(GetParam()));
        infinity::InfinityContext::...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `storage`

```

        new_txn_mgr_ = infinity::InfinityContext::instance().storage()->new_txn_manager();
        wal_manager_ = infinity::InfinityContext::instance...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `string`

```
    void Init() {
        auto config_path = std::make_shared<std::string>(std::filesystem::absolute(GetParam()));
        infinity::InfinityContext::...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(TestTxnCleanupRollbackTxn, test_import_with_index_rollback_cleanup) {
    // there may be many rollback, add rollback test case
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `TableDef`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<String>(), {colu...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `TearDown`

```

    void TearDown() override {
        new_txn_mgr_->PrintAllKeyValue();
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `TestTxnCleanupRollbackTxn`

```

class TestTxnCleanupRollbackTxn : public BaseTestParamStr {
public:
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnCleanupRollbackTxn,
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `TransactionType`

```
    void Cleanup() {
        auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<String>("cleanup"), TransactionType::kCleanup);
        Status status...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `table_def`

```
import :infinity_exception;
import :table_def;
import :index_base;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `table_index_meta`

```
import :table_meta;
import :table_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `table_meta`

```
import :column_meta;
import :table_meta;
import :table_index_meta;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `table_name`

```
    auto column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `tb1`

```
    auto column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `test_import_with_index_rollback_cleanup`

```

TEST_P(TestTxnCleanupRollbackTxn, test_import_with_index_rollback_cleanup) {
    // there may be many rollback, add rollback test case
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `testing`

```
                         TestTxnCleanupRollbackTxn,
                         ::testing::Values(BaseTestParamStr::NEW_VFS_OFF_CONFIG_PATH, BaseTestPara...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `there`

```
TEST_P(TestTxnCleanupRollbackTxn, test_import_with_index_rollback_cleanup) {
    // there may be many rollback, add rollback test case
    using names...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `third_party`

```

import third_party;
import :status;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `txn`

```

module infinity_core:ut.cleanup_rollback_txn;

```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `txn_drop_db`

```

        auto *txn_drop_db = new_txn_mgr_->BeginTxn(std::make_unique<String>("drop db"), TransactionType::kDropDB);
        status = txn_drop_db->Drop...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `txn_import`

```
    {
        auto *txn_import = new_txn_mgr_->BeginTxn(std::make_unique<String>("import"), TransactionType::kImport);
        Vector<std::shared_ptr<...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `txn_state`

```
import :infinity_context;
import :txn_state;
import :infinity_exception;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)


## U

### `UnInit`

```

    void UnInit() {
        new_txn_mgr_->PrintAllKeyValue();
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `u32`

```

    u32 block_row_cnt = 8192;
    auto make_input_block = [&] {
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)


## V

### `Value`

```
    void TearDown() override {
        new_txn_mgr_->PrintAllKeyValue();

```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `Values`

```
                         TestTxnCleanupRollbackTxn,
                         ::testing::Values(BaseTestParamStr::NEW_VFS_OFF_CONFIG_PATH, BaseTestPara...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `Vector`

```
    WalManager *wal_manager_;
    Vector<String> delete_file_paths_;
    Vector<String> exist_file_paths_;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `value`

```
import :column_vector;
import :value;
import :kv_code;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `void`

```
public:
    void SetUp() override {
        BaseTestParamStr::SetUp();
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)


## W

### `WalManager`

```
    NewTxnManager *new_txn_mgr_;
    WalManager *wal_manager_;
    Vector<String> delete_file_paths_;
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `wal_manager`

```
import :index_emvb;
import :wal_manager;

```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)

### `wal_manager_`

```
        new_txn_mgr_ = infinity::InfinityContext::instance().storage()->new_txn_manager();
        wal_manager_ = infinity::InfinityContext::instance(...
```

[↑ Back to docs](cleanup_rollback_txn_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
