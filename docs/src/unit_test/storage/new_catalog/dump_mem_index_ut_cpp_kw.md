# Keywords Index: dump_mem_index_ut.cpp

**Source:** `src/unit_test/storage/new_catalog/dump_mem_index_ut.cpp`
**Total Keywords:** 378

---


## A

### `ASSERT_NE`

```
        std::shared_ptr<MemIndex> mem_index = segment_index_meta.GetMemIndex();
        ASSERT_NE(mem_index, nullptr);
        {
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `AddColumns`

```
        columns4.emplace_back(column_def4);
        status = txn4->AddColumns(*db_name, *table_name, columns4);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `Append`

```
            for (u32 i = 0; i < block_row_cnt; i += 2) {
                col.AppendValue(v1);
                col.AppendValue(v2);
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `AppendValue`

```
            for (u32 i = 0; i < block_row_cnt; i += 2) {
                col.AppendValue(v1);
                col.AppendValue(v2);
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `abcdefghijklmnopqrstuvwxyz`

```
            col5->Initialize();
            append_to_col(*col5, Value::Value::MakeVarchar("abcdefghijklmnopqrstuvwxyz"), Value::MakeVarchar("abcdefgh...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `add`

```

TEST_P(TestTxnDumpMemIndex, dump_and_add_column) {
    using namespace infinity;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `and`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `append`

```
    {
        auto append_to_col = [&](ColumnVector &col, Value v1, Value v2) {
            for (u32 i = 0; i < block_row_cnt; i += 2) {
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `append_a_block`

```
    }
    auto append_a_block = [&] {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `append_a_block_after_add_column`

```
    }
    auto append_a_block_after_add_column = [&] {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionT...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `append_a_block_after_drop_column`

```
    }
    auto append_a_block_after_drop_column = [&] {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), Transaction...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `append_to_col`

```
    {
        auto append_to_col = [&](ColumnVector &col, Value v1, Value v2) {
            for (u32 i = 0; i < block_row_cnt; i += 2) {
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `appended`

```

        // Dump index only dumps rows before append, the rows appended by append still exist in mem index.
        check_index1(*index_name1, [&](con...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `auto`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)


## B

### `BaseTestParamStr`

```

class TestTxnDumpMemIndex : public BaseTestParamStr {};

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `BeginTS`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
        TxnTimeStamp begin_ts = txn->BeginTS...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `BeginTxn`

```
    auto create_db = [&](const std::string &db_name) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), Transacti...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `BlockID`

```

        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `BlockMeta`

```
        for (const auto block_id : *block_ids_ptr) {
            BlockMeta block_meta(block_id, segment_meta);

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `BlockOffset`

```
            EXPECT_TRUE(status.ok());
            std::pair<BlockOffset, BlockOffset> range;
            BlockOffset offset = 0;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `BufferObj`

```

        BufferObj *buffer_obj = nullptr;
        status = chunk_index_meta.GetIndexBuffer(buffer_obj);
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `base_row_id_`

```
            EXPECT_EQ(chunk_info->row_cnt_, block_row_cnt);
            EXPECT_EQ(chunk_info->base_row_id_, RowID(0, 0));
        }
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `before`

```

        // Dump index only dumps rows before append, the rows appended by append still exist in mem index.
        check_index1(*index_name1, [&](con...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `begin_id`

```
            auto secondary_index = mem_index->GetSecondaryIndex();
            RowID begin_id = secondary_index->GetBeginRowID();
            u32 row_...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `begin_ts`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
        TxnTimeStamp begin_ts = txn->BeginTS...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `block`

```
import :meta_info;
import :data_block;
import :column_vector;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `block_id`

```

        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `block_ids_ptr`

```

        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;
import :column_meta;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `block_row_cnt`

```

    u32 block_row_cnt = 8192;
    auto input_block = std::make_shared<DataBlock>();
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `block_size`

```
    std::vector<InitParameter *> index5_parameters;
    index5_parameters.emplace_back(new InitParameter("block_size", "16"));
    index5_parameters.e...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `bool`

```
            while (true) {
                bool has_next = state.Next(offset, range);
                if (!has_next) {
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `break`

```
                if (!has_next) {
                    break;
                }
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `buffer_handle`

```
import :buffer_obj;
import :buffer_handle;
import :secondary_index_in_mem;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `buffer_obj`

```
import :new_txn;
import :buffer_obj;
import :buffer_handle;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)


## C

### `Check`

```

        CheckFilePaths(delete_file_paths, exist_file_paths);

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `CheckFilePaths`

```

        CheckFilePaths(delete_file_paths, exist_file_paths);

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `CheckTable`

```

    auto CheckTable = [&](const std::vector<SegmentID> &segment_ids, const std::vector<ChunkID> &chunk_ids) { //
        auto *txn = new_txn_mgr->Beg...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `ChunkID`

```
        {
            auto [chunk_ids, status] = segment_index_meta.GetChunkIDs1();
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `ChunkIndexMeta`

```
        ChunkID chunk_id = 0;
        ChunkIndexMeta chunk_index_meta(chunk_id, segment_index_meta);
        {
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `ChunkIndexMetaInfo`

```
        {
            ChunkIndexMetaInfo *chunk_info = nullptr;
            Status status = chunk_index_meta.GetChunkInfo(chunk_info);
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `ColumnDef`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `ColumnVector`

```
    {
        auto append_to_col = [&](ColumnVector &col, Value v1, Value v2) {
            for (u32 i = 0; i < block_row_cnt; i += 2) {
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `CommitTS`

```
        TxnTimeStamp begin_ts = txn->BeginTS();
        TxnTimeStamp commit_ts = txn->CommitTS();

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `CommitTxn`

```
        EXPECT_TRUE(status.ok());
        status = new_txn_mgr->CommitTxn(txn);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `Compact`

```

    auto PrepareForCompactAndOptimize = [&] {
        {
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `ConflictType`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->Create...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `ConstantExpr`

```

    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup(""...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `ConstraintType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `CreateDatabase`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->Create...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `CreateIndex`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fmt::format("create index {}", *index_base->index_name_)),
                   ...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `CreateTable`

```
    auto create_table = [&](const std::string &db_name, const std::shared_ptr<TableDef> &table_def) {
        auto *txn = new_txn_mgr->BeginTxn(std::m...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `catalog_meta`

```
import :db_meta;
import :catalog_meta;
import :mem_index;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `char`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    //  ...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `check`

```

    auto check_index0 = [&](const std::string &index_name, std::function<void(const std::shared_ptr<MemIndex> &)> check_mem_index) {
        auto *tx...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `check_data`

```

    auto check_data = [&]() {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `check_index`

```

    auto check_index0 = [&](const std::string &index_name, std::function<void(const std::shared_ptr<MemIndex> &)> check_mem_index) {
        auto *tx...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `check_index0`

```

    auto check_index0 = [&](const std::string &index_name, std::function<void(const std::shared_ptr<MemIndex> &)> check_mem_index) {
        auto *tx...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `check_index1`

```

    auto check_index1 = [&](const std::string &index_name, std::function<std::pair<RowID, u32>(const std::shared_ptr<MemIndex> &)> check_mem_index) {...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `check_index2`

```

    auto check_index2 = [&](const std::string &index_name, std::function<void(const std::shared_ptr<MemIndex> &)> check_mem_index) {
        auto *tx...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `check_index3`

```

    auto check_index3 = [&](const std::string &index_name, std::function<std::pair<RowID, u32>(const std::shared_ptr<MemIndex> &)> check_mem_index) {...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `check_mem_index`

```

    auto check_index0 = [&](const std::string &index_name, std::function<void(const std::shared_ptr<MemIndex> &)> check_mem_index) {
        auto *tx...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `chunk_id`

```
        {
            auto [chunk_ids, status] = segment_index_meta.GetChunkIDs1();
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `chunk_ids`

```
        {
            auto [chunk_ids, status] = segment_index_meta.GetChunkIDs1();
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `chunk_ids_ptr`

```
        SegmentIndexMeta segment_index_meta((*index_segment_ids_ptr)[0], *table_index_meta);
        std::vector<ChunkID> *chunk_ids_ptr = nullptr;
  ...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `chunk_index_meta`

```
import :segment_index_meta;
import :chunk_index_meta;
import :db_meta;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `chunk_info`

```
        {
            ChunkIndexMetaInfo *chunk_info = nullptr;
            Status status = chunk_index_meta.GetChunkInfo(chunk_info);
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `class`

```

class TestTxnDumpMemIndex : public BaseTestParamStr {};

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `col`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `col1`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `col2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    //  ...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `col3`

```
    auto column_def3 =
        std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kEmbedding, column3_type_info), "col3", std::set...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `col4`

```
    auto column_def4 =
        std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kSparse, column4_typeinfo), "col4", std::set<Con...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `col5`

```
        std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kSparse, column4_typeinfo), "col4", std::set<ConstraintType>());
    au...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `column`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `column3_type_info`

```
    //    auto column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
  ...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `column4_typeinfo`

```
        std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kEmbedding, column3_type_info), "col3", std::set<ConstraintType>());
  ...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `column_def`

```
import extra_ddl_info;
import column_def;
import data_type;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `column_def1`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `column_def2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    //  ...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `column_def3`

```
    auto column3_type_info = std::make_shared<EmbeddingInfo>(EmbeddingDataType::kElemFloat, 4);
    auto column_def3 =
        std::make_shared<Column...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `column_def4`

```
    auto column4_typeinfo = std::make_shared<SparseInfo>(EmbeddingDataType::kElemFloat, EmbeddingDataType::kElemInt32, 30000, SparseStoreType::kSort);...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `column_def5`

```
        std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kSparse, column4_typeinfo), "col4", std::set<ConstraintType>());
    au...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `column_meta`

```
import :block_meta;
import :column_meta;
import :table_meta;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `column_names`

```
        auto *txn4 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop column"), TransactionType::kDropColumn);
        std::vector<std::strin...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `columns4`

```
            std::make_shared<ColumnDef>(3, std::make_shared<DataType>(LogicalType::kVarchar), "col5", std::set<ConstraintType>(), default_varchar);
  ...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `commit`

```
    // dump index and drop db
    //  t1            dump index   commit (success)
    //  |--------------|---------------|
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `commit_ts`

```
        TxnTimeStamp begin_ts = txn->BeginTS();
        TxnTimeStamp commit_ts = txn->CommitTS();

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `compact`

```

TEST_P(TestTxnDumpMemIndex, test_dump_index_and_compact) {

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `compress`

```
    index5_parameters.emplace_back(new InitParameter("block_size", "16"));
    index5_parameters.emplace_back(new InitParameter("compress_type", "comp...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `compress_type`

```
    index5_parameters.emplace_back(new InitParameter("block_size", "16"));
    index5_parameters.emplace_back(new InitParameter("compress_type", "comp...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `const`

```
import statement_common;
import constant_expr;

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `constant_expr`

```
import statement_common;
import constant_expr;

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `create`

```

    auto create_db = [&](const std::string &db_name) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), Transact...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `create_db`

```

    auto create_db = [&](const std::string &db_name) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), Transact...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `create_index`

```

    auto create_index = [&](const std::shared_ptr<IndexBase> &index_base) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(f...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `create_table`

```

    auto create_table = [&](const std::string &db_name, const std::shared_ptr<TableDef> &table_def) {
        auto *txn = new_txn_mgr->BeginTxn(std::...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `create_timestamp`

```
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta(*db_name, *table_name,...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)


## D

### `DBMeta`

```

        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `DISABLED_SLOW_dump_and_dump`

```

TEST_P(TestTxnDumpMemIndex, DISABLED_SLOW_dump_and_dump) {
    using namespace infinity;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `DISABLED_SLOW_test_dump_index_and_optimize_index`

```

TEST_P(TestTxnDumpMemIndex, DISABLED_SLOW_test_dump_index_and_optimize_index) {

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `DataBlock`

```
    u32 block_row_cnt = 8192;
    auto input_block = std::make_shared<DataBlock>();
    {
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `DataType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `DeferFn`

```

    DeferFn defer_fn([&] {
        for (auto *parameter : index4_parameters) {
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `Delete`

```

        // Delete data
        auto *txn4 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("delete"), TransactionType::kDelete);
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `DropColumns`

```
        column_names.push_back("col3");
        status = txn4->DropColumns(*db_name, *table_name, column_names);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `DropDB`

```
        // drop database
        auto *txn6 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
        statu...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `DropDatabase`

```
        auto *txn6 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
        status = txn6->DropDatabase(*d...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `DropIndexByName`

```
        auto *txn5 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop index"), TransactionType::kDropIndex);
        status = txn5->DropIndex...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `DropTable`

```
        // drop table
        auto *txn5 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::kDropTable);
        st...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `Dump`

```

class TestTxnDumpMemIndex : public BaseTestParamStr {};

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `DumpMemIndex`

```

class TestTxnDumpMemIndex : public BaseTestParamStr {};

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `data`

```
import :meta_info;
import :data_block;
import :column_vector;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `data_block`

```
import :meta_info;
import :data_block;
import :column_vector;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `database`

```

        // drop database
        auto *txn6 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `db1`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `db_info`

```
        auto *txn7 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("get db"), TransactionType::kRead);
        auto [db_info, db_status] = txn7-...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `db_meta`

```
import :chunk_index_meta;
import :db_meta;
import :catalog_meta;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `db_name`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `db_status`

```
        auto *txn7 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("get db"), TransactionType::kRead);
        auto [db_info, db_status] = txn7-...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `default_varchar`

```

    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup(""...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `defer_fn`

```

    DeferFn defer_fn([&] {
        for (auto *parameter : index4_parameters) {
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `defer_op`

```
import :index_bmp;
import :defer_op;
import :meta_info;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `delete`

```
        for (auto *parameter : index4_parameters) {
            delete parameter;
        }
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `delete_file_paths`

```
        ChunkID chunk_id = 0;
        std::vector<std::string> delete_file_paths;
        std::vector<std::string> exist_file_paths;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `drop`

```

TEST_P(TestTxnDumpMemIndex, dump_and_drop_db) {
    using namespace infinity;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `drop_db`

```

TEST_P(TestTxnDumpMemIndex, dump_and_drop_db) {
    using namespace infinity;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `dump`

```

module infinity_core:ut.dump_mem_index;

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `dump_and_add_column`

```

TEST_P(TestTxnDumpMemIndex, dump_and_add_column) {
    using namespace infinity;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `dump_and_append`

```

TEST_P(TestTxnDumpMemIndex, dump_and_append) {
    using namespace infinity;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `dump_and_create_index`

```

TEST_P(TestTxnDumpMemIndex, dump_and_create_index) {
    using namespace infinity;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `dump_and_delete`

```

TEST_P(TestTxnDumpMemIndex, dump_and_delete) {
    using namespace infinity;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `dump_and_drop_column`

```

TEST_P(TestTxnDumpMemIndex, dump_and_drop_column) {
    using namespace infinity;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `dump_and_drop_db`

```

TEST_P(TestTxnDumpMemIndex, dump_and_drop_db) {
    using namespace infinity;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `dump_and_drop_index`

```

TEST_P(TestTxnDumpMemIndex, dump_and_drop_index) {
    using namespace infinity;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `dump_and_drop_table`

```

TEST_P(TestTxnDumpMemIndex, dump_and_drop_table) {
    using namespace infinity;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `dump_and_import`

```

TEST_P(TestTxnDumpMemIndex, dump_and_import) {
    using namespace infinity;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `dump_and_rename_table`

```

TEST_P(TestTxnDumpMemIndex, dump_and_rename_table) {
    using namespace infinity;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `dump_index`

```

    //    auto dump_index = [&](const String &index_name) {
    //        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<String>(fmt::format("dum...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `dump_mem_index`

```

module infinity_core:ut.dump_mem_index;

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `dump_segment_id`

```

    auto CheckTable = [&](const std::vector<SegmentID> &segment_ids, SegmentID dump_segment_id, const std::vector<ChunkID> &chunk_ids) {
        auto...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `dumps`

```

        // Dump index only dumps rows before append, the rows appended by append still exist in mem index.
        check_index1(*index_name1, [&](con...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
            EXPECT_TRUE(status.ok());
            EXPECT_EQ(*segment_ids, std::vector<SegmentID>({0}));
        }
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `EXPECT_FALSE`

```
        status = new_txn_mgr->CommitTxn(txn);
        EXPECT_FALSE(status.ok());

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
        Status status = txn->CreateDatabase(db_name, ConflictType::kError, std::make_shared<std::string>());
        EXPECT_TRUE(status.ok());
       ...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `EmbeddingDataType`

```
    //    auto column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
  ...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `EmbeddingInfo`

```
    //    auto column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
  ...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `embedding_info`

```
import logical_type;
import embedding_info;
import sparse_info;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `emplace_back`

```
    std::vector<InitParameter *> index4_parameters;
    index4_parameters.emplace_back(new InitParameter("metric", "l2"));
    auto index_def4 =
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `exist`

```
        std::vector<std::string> delete_file_paths;
        std::vector<std::string> exist_file_paths;
        status = txn->GetChunkIndexFilePaths(*d...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `exist_file_paths`

```
        std::vector<std::string> delete_file_paths;
        std::vector<std::string> exist_file_paths;
        status = txn->GetChunkIndexFilePaths(*d...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `extra_ddl_info`

```

import extra_ddl_info;
import column_def;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)


## F

### `Finalize`

```
        }
        input_block->Finalize();
    }
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `For`

```

    auto PrepareForDumpAndOptimize = [&] {
        {
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `fail`

```
    // dump index and drop db
    //  t1            dump index                             commit (fail)
    //  |--------------|---------------------...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `file_name`

```
    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `first`

```
                                                                     std::vector<int32_t>{100, 2000, 10000, 20000}};
            auto v1 = Value::Make...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `float`

```
            append_to_col(*col3,
                          Value::MakeEmbedding(std::vector<float>{1.0, 2.0, 3.0, 4.0}),
                          Val...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `fmt`

```
    auto create_index = [&](const std::shared_ptr<IndexBase> &index_base) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fm...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `for`

```
    DeferFn defer_fn([&] {
        for (auto *parameter : index4_parameters) {
            delete parameter;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `format`

```
    auto create_index = [&](const std::shared_ptr<IndexBase> &index_base) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fm...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `function`

```

    auto check_index0 = [&](const std::string &index_name, std::function<void(const std::shared_ptr<MemIndex> &)> check_mem_index) {
        auto *tx...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)


## G

### `GetBeginRowID`

```
            auto secondary_index = mem_index->GetSecondaryIndex();
            RowID begin_id = secondary_index->GetBeginRowID();
            u32 row_...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `GetBlockIDs1`

```
        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
        EXPECT_TRUE(stat...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `GetBlockVisibleRange`

```

            status = NewCatalog::GetBlockVisibleRange(block_meta, begin_ts, commit_ts, state);
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `GetChunkIDs1`

```
        {
            auto [chunk_ids, status] = segment_index_meta.GetChunkIDs1();
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `GetChunkIndexFilePaths`

```
        std::vector<std::string> exist_file_paths;
        status = txn->GetChunkIndexFilePaths(*db_name, *table_name, *index_name1, segment_id, chunk...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `GetChunkInfo`

```
            ChunkIndexMetaInfo *chunk_info = nullptr;
            Status status = chunk_index_meta.GetChunkInfo(chunk_info);
            EXPECT_TRUE(s...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `GetDatabaseInfo`

```
        auto *txn7 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("get db"), TransactionType::kRead);
        auto [db_info, db_status] = txn7-...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `GetIndexBase`

```
        std::shared_ptr<IndexBase> index_base;
        std::tie(index_base, status) = table_index_meta->GetIndexBase();
        EXPECT_TRUE(status.ok(...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `GetIndexBuffer`

```
        BufferObj *buffer_obj = nullptr;
        status = chunk_index_meta.GetIndexBuffer(buffer_obj);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `GetMemIndex`

```

        std::shared_ptr<MemIndex> mem_index = segment_index_meta.GetMemIndex();
        check_mem_index(mem_index);
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `GetRowCount`

```
            RowID begin_id = secondary_index->GetBeginRowID();
            u32 row_cnt = secondary_index->GetRowCount();
            return std::make_...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `GetSecondaryIndex`

```

        check_index0(*index_name1, [&](const std::shared_ptr<MemIndex> &mem_index) { EXPECT_TRUE(mem_index->GetSecondaryIndex() == nullptr); });

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `GetSegmentIDs1`

```
        {
            auto [segment_ids, status] = table_meta->GetSegmentIDs1();
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `GetSegmentIndexIDs1`

```
        std::vector<SegmentID> *index_segment_ids_ptr = nullptr;
        std::tie(index_segment_ids_ptr, status) = table_index_meta->GetSegmentIndexID...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `GetTableIndexMeta`

```
        std::string index_key;
        Status status = txn->GetTableIndexMeta(*db_name, *table_name, index_name, db_meta, table_meta, table_index_meta...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `GetTableInfo`

```
        auto *txn7 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("get table"), TransactionType::kRead);
        auto [table_info, table_status...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `GetTableMeta`

```
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta(*db_name, *table_name, db_meta, table_meta, create_timestamp);
      ...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `get`

```

        auto *txn7 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("get db"), TransactionType::kRead);
        auto [db_info, db_status] = txn7...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)


## H

### `has_next`

```
            while (true) {
                bool has_next = state.Next(offset, range);
                if (!has_next) {
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnDumpMemIndex,
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `Import`

```

        auto *txn3 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("import"), TransactionType::kImport);
        std::vector<std::shared_ptr<Da...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `IndexBMP`

```
    auto index_def5 =
        IndexBMP::Make(index_name5, std::make_shared<std::string>(), "file_name", std::vector<std::string>{column_def4->name()},...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `IndexBase`

```

    auto create_index = [&](const std::shared_ptr<IndexBase> &index_base) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(f...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `IndexFullText`

```
    //    auto index_name2 = std::make_shared<String>("index2");
    //    auto index_def2 = IndexFullText::Make(index_name2, std::make_shared<String>...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `IndexHnsw`

```
    auto index_def4 =
        IndexHnsw::Make(index_name4, std::make_shared<std::string>(), "file_name", std::vector<std::string>{column_def3->name()}...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `IndexSecondary`

```
    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `InfinityContext`

```

    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `InitParameter`

```
    auto index_name4 = std::make_shared<std::string>("index4");
    std::vector<InitParameter *> index4_parameters;
    index4_parameters.emplace_back...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `Initialize`

```
        };
        // Initialize input block
        {
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `InsertVector`

```
            append_to_col(*col1, Value::MakeInt(1), Value::MakeInt(2));
            input_block->InsertVector(col1, 0);
        }
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `index`

```

module infinity_core:ut.dump_mem_index;

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `index1`

```

    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `index2`

```
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(), "file_name", {column_def1->name()});
    //    auto index_nam...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `index4`

```

    auto index_name4 = std::make_shared<std::string>("index4");
    std::vector<InitParameter *> index4_parameters;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `index4_parameters`

```
    auto index_name4 = std::make_shared<std::string>("index4");
    std::vector<InitParameter *> index4_parameters;
    index4_parameters.emplace_back...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `index5`

```
        IndexHnsw::Make(index_name4, std::make_shared<std::string>(), "file_name", std::vector<std::string>{column_def3->name()}, index4_parameters);
...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `index5_parameters`

```
    auto index_name5 = std::make_shared<std::string>("index5");
    std::vector<InitParameter *> index5_parameters;
    index5_parameters.emplace_back...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `index_base`

```
import :table_def;
import :index_base;
import :index_secondary;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `index_bmp`

```
import :index_hnsw;
import :index_bmp;
import :defer_op;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `index_def1`

```
    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `index_def2`

```
    //    auto index_name2 = std::make_shared<String>("index2");
    //    auto index_def2 = IndexFullText::Make(index_name2, std::make_shared<String>...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `index_def4`

```
    index4_parameters.emplace_back(new InitParameter("metric", "l2"));
    auto index_def4 =
        IndexHnsw::Make(index_name4, std::make_shared<std...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `index_def5`

```
    index5_parameters.emplace_back(new InitParameter("compress_type", "compress"));
    auto index_def5 =
        IndexBMP::Make(index_name5, std::mak...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `index_emvb`

```
import :index_filter_evaluators;
import :index_emvb;

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `index_filter_evaluators`

```
import :roaring_bitmap;
import :index_filter_evaluators;
import :index_emvb;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `index_full_text`

```
import :index_ivf;
import :index_full_text;
import :index_hnsw;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `index_hnsw`

```
import :index_full_text;
import :index_hnsw;
import :index_bmp;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `index_ivf`

```
import :index_secondary;
import :index_ivf;
import :index_full_text;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `index_key`

```
        std::string table_key;
        std::string index_key;
        Status status = txn->GetTableIndexMeta(*db_name, *table_name, index_name, db_met...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `index_name`

```

    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `index_name1`

```

    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `index_name2`

```
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(), "file_name", {column_def1->name()});
    //    auto index_nam...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `index_name4`

```

    auto index_name4 = std::make_shared<std::string>("index4");
    std::vector<InitParameter *> index4_parameters;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `index_name5`

```
        IndexHnsw::Make(index_name4, std::make_shared<std::string>(), "file_name", std::vector<std::string>{column_def3->name()}, index4_parameters);
...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `index_name_`

```
    auto create_index = [&](const std::shared_ptr<IndexBase> &index_base) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fm...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `index_secondary`

```
import :index_base;
import :index_secondary;
import :index_ivf;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `index_segment_ids_ptr`

```

        std::vector<SegmentID> *index_segment_ids_ptr = nullptr;
        std::tie(index_segment_ids_ptr, status) = table_index_meta->GetSegmentIndexI...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.dump_mem_index;

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `infinity_context`

```
import :new_txn_manager;
import :infinity_context;
import :txn_state;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.dump_mem_index;

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `infinity_exception`

```
import :txn_state;
import :infinity_exception;
import :table_def;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `input`

```
    u32 block_row_cnt = 8192;
    auto input_block = std::make_shared<DataBlock>();
    {
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `input_block`

```
    u32 block_row_cnt = 8192;
    auto input_block = std::make_shared<DataBlock>();
    {
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `input_block1`

```

        std::shared_ptr<DataBlock> input_block1 = make_input_block(Value::MakeInt(1), Value::MakeVarchar("abcdefghijklmnopqrstuvwxyz"));

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `input_block_2_columns`

```

    auto input_block_2_columns = std::make_shared<DataBlock>();
    {
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `input_block_4_columns`

```

    auto input_block_4_columns = std::make_shared<DataBlock>();
    {
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `input_blocks`

```
        auto *txn3 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("import"), TransactionType::kImport);
        std::vector<std::shared_ptr<Dat...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `input_blocks1`

```
        auto *txn3 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("import"), TransactionType::kImport);
        std::vector<std::shared_ptr<Dat...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `instance`

```

    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `int`

```
import sparse_info;
import internal_types;
import statement_common;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `int32_t`

```
            col4->Initialize();
            std::pair<std::vector<float>, std::vector<int32_t>> vec{std::vector<float>{1.0, 2.0, 3.0, 4.0},
          ...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `internal_types`

```
import sparse_info;
import internal_types;
import statement_common;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)


## K

### `kv_code`

```
import :value;
import :kv_code;
import :kv_store;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `kv_store`

```
import :kv_code;
import :kv_store;
import :new_txn;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)


## L

### `LiteralType`

```

    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup(""...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `LogicalType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import embedding_info;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)


## M

### `Make`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), ...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `MakeEmbedding`

```
            append_to_col(*col3,
                          Value::MakeEmbedding(std::vector<float>{1.0, 2.0, 3.0, 4.0}),
                          Val...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `MakeInt`

```
            col1->Initialize();
            append_to_col(*col1, Value::MakeInt(1), Value::MakeInt(2));
            input_block->InsertVector(col1, 0)...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `MakeSparse`

```
                                                                     std::vector<int32_t>{100, 2000, 10000, 20000}};
            auto v1 = Value::Make...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `MakeVarchar`

```
            col5->Initialize();
            append_to_col(*col5, Value::Value::MakeVarchar("abcdefghijklmnopqrstuvwxyz"), Value::MakeVarchar("abcdefgh...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `MemIndex`

```

class TestTxnDumpMemIndex : public BaseTestParamStr {};

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `make_block`

```

    auto make_block = [&]() -> std::shared_ptr<DataBlock> {
        auto input_block = std::make_shared<DataBlock>();
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `make_input_block`

```
    u32 block_row_cnt = 8192;
    auto make_input_block = [&](const Value &v1, const Value &v2) {
        auto input_block = std::make_shared<DataBloc...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `make_pair`

```
            u32 row_cnt = secondary_index->GetRowCount();
            return std::make_pair(begin_id, row_cnt);
        });
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `make_shared`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `make_unique`

```
    auto create_db = [&](const std::string &db_name) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), Transacti...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `mem`

```

module infinity_core:ut.dump_mem_index;

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `mem_index`

```

module infinity_core:ut.dump_mem_index;

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `meta_info`

```
import :defer_op;
import :meta_info;
import :data_block;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `metric`

```
    std::vector<InitParameter *> index4_parameters;
    index4_parameters.emplace_back(new InitParameter("metric", "l2"));
    auto index_def4 =
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `module`

```
module;

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `move`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status = txn->...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)


## N

### `NEW_CONFIG_PATH`

```
                         TestTxnDumpMemIndex,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `NEW_VFS_OFF_CONFIG_PATH`

```
                         TestTxnDumpMemIndex,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `NewCatalog`

```

            status = NewCatalog::GetBlockVisibleRange(block_meta, begin_ts, commit_ts, state);
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `NewTxnGetVisibleRangeState`

```
        SegmentID segment_id = 0;
        NewTxnGetVisibleRangeState state;

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `NewTxnManager`

```

    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `Next`

```
            while (true) {
                bool has_next = state.Next(offset, range);
                if (!has_next) {
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `name`

```

using namespace infinity;

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `new`

```
import :status;
import :new_catalog;
import :new_txn_manager;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `new_catalog`

```
import :status;
import :new_catalog;
import :new_txn_manager;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `new_txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `new_txn_manager`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `new_txn_mgr`

```

    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `nullptr`

```
        {
            ChunkIndexMetaInfo *chunk_info = nullptr;
            Status status = chunk_index_meta.GetChunkInfo(chunk_info);
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)


## O

### `OptimizeIndex`

```
        // optimize index
        auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("optimize index"), TransactionType::kOptimizeIndex)...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `offset`

```
            std::pair<BlockOffset, BlockOffset> range;
            BlockOffset offset = 0;
            size_t row_id = 0;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `only`

```

        // Dump index only dumps rows before append, the rows appended by append still exist in mem index.
        check_index1(*index_name1, [&](con...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `optimize`

```

TEST_P(TestTxnDumpMemIndex, DISABLED_SLOW_test_dump_index_and_optimize_index) {

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)


## P

### `PrepareForCompactAndOptimize`

```

    auto PrepareForCompactAndOptimize = [&] {
        {
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `PrepareForDumpAndOptimize`

```

    auto PrepareForDumpAndOptimize = [&] {
        {
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `PrintAllKeyValue`

```

            //            new_txn_mgr->PrintAllKeyValue();
            {
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `pair`

```
            col4->Initialize();
            std::pair<std::vector<float>, std::vector<int32_t>> vec{std::vector<float>{1.0, 2.0, 3.0, 4.0},
          ...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `parameter`

```
    auto index_name4 = std::make_shared<std::string>("index4");
    std::vector<InitParameter *> index4_parameters;
    index4_parameters.emplace_back...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `public`

```

class TestTxnDumpMemIndex : public BaseTestParamStr {};

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `push_back`

```
        std::vector<std::string> column_names;
        column_names.push_back("col3");
        status = txn4->DropColumns(*db_name, *table_name, colum...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)


## R

### `RenameTable`

```
        // rename
        auto *txn5 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("rename table"), TransactionType::kRenameTable);
        st...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `RollBackTxn`

```
        EXPECT_FALSE(db_status.ok());
        status = new_txn_mgr->RollBackTxn(txn7);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `Rollback`

```

    //    t1                                                       dump index (fail)                       Rollback (success)
    //    |------------...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `RowID`

```
        //            auto [row_id, row_cnt] = check_mem_index(mem_index);
        //            EXPECT_EQ(row_id, RowID(0, block_row_cnt));
        /...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `range`

```
            EXPECT_TRUE(status.ok());
            std::pair<BlockOffset, BlockOffset> range;
            BlockOffset offset = 0;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `reinterpret_cast`

```
                                                                     std::vector<int32_t>{100, 2000, 10000, 20000}};
            auto v1 = Value::Make...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `rename`

```

TEST_P(TestTxnDumpMemIndex, dump_and_rename_table) {
    using namespace infinity;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `return`

```
            u32 row_cnt = secondary_index->GetRowCount();
            return std::make_pair(begin_id, row_cnt);
        });
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `roaring_bitmap`

```
import :mem_index;
import :roaring_bitmap;
import :index_filter_evaluators;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `rollback`

```

    //  t1                                  dump index (fail)                           rollback (success)
    //  |---------------------------------...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `row_cnt`

```

    u32 block_row_cnt = 8192;
    auto input_block = std::make_shared<DataBlock>();
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `row_cnt_`

```
            EXPECT_TRUE(status.ok());
            EXPECT_EQ(chunk_info->row_cnt_, block_row_cnt);
            EXPECT_EQ(chunk_info->base_row_id_, RowI...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `row_id`

```
        //        {
        //            auto [row_id, row_cnt] = check_mem_index(mem_index);
        //            EXPECT_EQ(row_id, RowID(0, block_...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `row_ids`

```
        auto *txn4 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("delete"), TransactionType::kDelete);
        std::vector<RowID> row_ids;
   ...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `rows`

```

        // Dump index only dumps rows before append, the rows appended by append still exist in mem index.
        check_index1(*index_name1, [&](con...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)


## S

### `SegmentID`

```
    //        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<String>(fmt::format("dump mem index {}", index_name)),
    //        TransactionType:...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `SegmentIndexMeta`

```
        SegmentID segment_id = 0;
        SegmentIndexMeta segment_index_meta(segment_id, *table_index_meta);

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `SegmentMeta`

```

        SegmentMeta segment_meta(segment_id, *table_meta);

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `SparseInfo`

```
        std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kEmbedding, column3_type_info), "col3", std::set<ConstraintType>());
  ...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `SparseStoreType`

```
        std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kEmbedding, column3_type_info), "col3", std::set<ConstraintType>());
  ...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `Status`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->Create...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `String`

```
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(), "file_name", {column_def1->name()});
    //    auto index_nam...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `scan`

```
    auto check_data = [&]() {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
        TxnTim...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `second`

```
import :index_base;
import :index_secondary;
import :index_ivf;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `secondary_index`

```
import :buffer_handle;
import :secondary_index_in_mem;
import :secondary_index_data;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `secondary_index_data`

```
import :secondary_index_in_mem;
import :secondary_index_data;
import :segment_meta;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `secondary_index_in_mem`

```
import :buffer_handle;
import :secondary_index_in_mem;
import :secondary_index_data;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `segment_id`

```
    //        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<String>(fmt::format("dump mem index {}", index_name)),
    //        TransactionType:...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `segment_ids`

```
        {
            auto [segment_ids, status] = table_meta->GetSegmentIDs1();
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `segment_index_meta`

```
import :table_index_meta;
import :segment_index_meta;
import :chunk_index_meta;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `segment_meta`

```
import :secondary_index_data;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `set`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `size`

```
    std::vector<InitParameter *> index5_parameters;
    index5_parameters.emplace_back(new InitParameter("block_size", "16"));
    index5_parameters.e...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `size_t`

```
            BlockOffset offset = 0;
            size_t row_id = 0;
            while (true) {
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `sparse_info`

```
import embedding_info;
import sparse_info;
import internal_types;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `state`

```
import :infinity_context;
import :txn_state;
import :infinity_exception;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `statement_common`

```
import internal_types;
import statement_common;
import constant_expr;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `status`

```
import third_party;
import :status;
import :new_catalog;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `std`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `still`

```

        // Dump index only dumps rows before append, the rows appended by append still exist in mem index.
        check_index1(*index_name1, [&](con...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `storage`

```

    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `str_value_`

```
    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup("")...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `strdup`

```
    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup("")...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `string`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `success`

```
    // dump index and drop db
    //  t1            dump index   commit (success)
    //  |--------------|---------------|
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(TestTxnDumpMemIndex, dump_and_drop_db) {
    using namespace infinity;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `TableDef`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), ...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `TableIndexMeta`

```
        std::shared_ptr<TableMeta> table_meta;
        std::shared_ptr<TableIndexMeta> table_index_meta;
        std::string table_key;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `TableMeta`

```
        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
        std::shared_ptr<TableIndexMeta> table_index_meta;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `TestTxnDumpMemIndex`

```

class TestTxnDumpMemIndex : public BaseTestParamStr {};

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnDumpMemIndex,
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `TransactionType`

```
    auto create_db = [&](const std::string &db_name) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), Transacti...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `TxnTimeStamp`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
        TxnTimeStamp begin_ts = txn->BeginTS...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `table`

```
import :infinity_exception;
import :table_def;
import :index_base;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `table2`

```
        auto *txn5 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("rename table"), TransactionType::kRenameTable);
        status = txn5->Renam...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `table_def`

```
import :infinity_exception;
import :table_def;
import :index_base;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `table_index_meta`

```
import :table_meta;
import :table_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `table_info`

```
        auto *txn7 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("get table"), TransactionType::kRead);
        auto [table_info, table_status...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `table_key`

```
        std::shared_ptr<TableIndexMeta> table_index_meta;
        std::string table_key;
        std::string index_key;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `table_meta`

```
import :column_meta;
import :table_meta;
import :table_index_meta;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `table_name`

```

    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(),...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `table_status`

```
        auto *txn7 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("get table"), TransactionType::kRead);
        auto [table_info, table_status...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `tb1`

```

    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(),...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `test_dump_index_and_compact`

```

TEST_P(TestTxnDumpMemIndex, test_dump_index_and_compact) {

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `testing`

```
                         TestTxnDumpMemIndex,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `the`

```

        // Dump index only dumps rows before append, the rows appended by append still exist in mem index.
        check_index1(*index_name1, [&](con...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `third_party`

```

import third_party;
import :status;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `tie`

```
        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
        EXPECT_TRUE(stat...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `true`

```
            size_t row_id = 0;
            while (true) {
                bool has_next = state.Next(offset, range);
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `txn1`

```

        auto *txn1 =
            new_txn_mgr->BeginTxn(std::make_unique<std::string>(fmt::format("dump mem index {}", *index_name1)), TransactionType...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `txn2`

```
        // optimize index
        auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("optimize index"), TransactionType::kOptimizeIndex)...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `txn3`

```

        auto *txn3 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("import"), TransactionType::kImport);
        std::vector<std::shared_ptr<Da...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `txn4`

```
        // add column
        auto *txn4 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("add column"), TransactionType::kAddColumn);
        au...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `txn5`

```
        // drop table
        auto *txn5 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::kDropTable);
        st...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `txn6`

```
        // drop database
        auto *txn6 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
        statu...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `txn7`

```

        auto *txn7 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("get db"), TransactionType::kRead);
        auto [db_info, db_status] = txn7...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `txn_state`

```
import :infinity_context;
import :txn_state;
import :infinity_exception;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)


## U

### `u32`

```

    u32 block_row_cnt = 8192;
    auto input_block = std::make_shared<DataBlock>();
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)


## V

### `Value`

```
                         TestTxnDumpMemIndex,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `Values`

```
                         TestTxnDumpMemIndex,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `value`

```
import :column_vector;
import :value;
import :kv_code;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `vec`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `vec2`

```
                                                                    std::vector<int32_t>{100, 1000, 10000, 20000}};
            std::pair<std::vector<...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)

### `void`

```

    auto check_index0 = [&](const std::string &index_name, std::function<void(const std::shared_ptr<MemIndex> &)> check_mem_index) {
        auto *tx...
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)


## W

### `while`

```
            size_t row_id = 0;
            while (true) {
                bool has_next = state.Next(offset, range);
```

[↑ Back to docs](dump_mem_index_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
