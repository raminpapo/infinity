# Keywords Index: upload_meta_to_s3_ut.cpp

**Source:** `src/unit_test/infinity_cloud/upload_meta_to_s3_ut.cpp`
**Total Keywords:** 153

---


## A

### `AppendValue`

```
            for (size_t i = 0; i < row_cnt; ++i) {
                col->AppendValue(v);
            }
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `abcdefghijklmnopqrstuvwxyz`

```
        auto *txn = txn_mgr_->BeginTxn(std::make_unique<std::string>("import"), TransactionType::kImport);
        auto input_block_ptr = MakeInputBlo...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `async`

```

    std::this_thread::sleep_for(1s); // fake async, may cause some fuck issue

```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `auto`

```
TEST_P(UploadMetaToS3, DISABLED_MINIO_test1) {
    auto *txn_mgr_ = infinity::InfinityContext::instance().storage()->new_txn_manager();
    auto db_na...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)


## B

### `BaseTestParamStr`

```

class UploadMetaToS3 : public BaseTestParamStr {};

```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `BeginTxn`

```
    {
        auto *txn = txn_mgr_->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        auto status = txn->Creat...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `BlockID`

```
        {
            std::vector<BlockID> *block_ids_ptr = nullptr;
            std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `BlockMeta`

```
            BlockID block_id = block_ids_ptr->back();
            BlockMeta block_meta(block_id, segment_meta);
            size_t block_row_cnt = 0;
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `back`

```

        std::string file_name = v.back();
        if (file.find(S3_META_SST_PREFIX) != std::string::npos) {
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :new_txn_manager;
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `block_id`

```
        {
            std::vector<BlockID> *block_ids_ptr = nullptr;
            std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `block_ids_ptr`

```
        {
            std::vector<BlockID> *block_ids_ptr = nullptr;
            std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;
import :default_values;
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `block_row_cnt`

```
            BlockMeta block_meta(block_id, segment_meta);
            size_t block_row_cnt = 0;
            std::tie(block_row_cnt, status) = block_me...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)


## C

### `Checkpoint`

```
        auto *wal_manager = InfinityContext::instance().storage()->wal_manager();
        auto *txn = txn_mgr_->BeginTxn(std::make_unique<std::string>...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `ColumnDef`

```
    auto db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType:...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `ColumnVector`

```
        auto make_column = [&](std::shared_ptr<ColumnDef> &column_def, const Value &v) {
            auto col = ColumnVector::Make(column_def->type())...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `CommitTxn`

```
        EXPECT_TRUE(status.ok());
        status = txn_mgr_->CommitTxn(txn);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `ConflictType`

```
        auto *txn = txn_mgr_->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        auto status = txn->CreateDatab...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `ConstraintType`

```
    auto db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType:...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `CreateDatabase`

```
        auto *txn = txn_mgr_->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        auto status = txn->CreateDatab...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `CreateTable`

```
    {
        auto *txn = txn_mgr_->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        auto status = txn-...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `catalog_dir`

```

    auto catalog_dir = GetCatalogDir();

```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `cause`

```

    std::this_thread::sleep_for(1s); // fake async, may cause some fuck issue

```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `check`

```
        auto *wal_manager = InfinityContext::instance().storage()->wal_manager();
        auto *txn = txn_mgr_->BeginTxn(std::make_unique<std::string>...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `checkpoint`

```
        auto *wal_manager = InfinityContext::instance().storage()->wal_manager();
        auto *txn = txn_mgr_->BeginTxn(std::make_unique<std::string>...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `chrono_literals`

```
using namespace infinity;
using namespace std::chrono_literals;

```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `class`

```

class UploadMetaToS3 : public BaseTestParamStr {};

```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `col`

```

import column_def;

```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `col1`

```
    auto db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType:...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `col2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `column_def`

```

import column_def;

```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `column_def1`

```
    auto db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType:...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `column_def2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `const`

```

    auto MakeInputBlock = [&](const Value &v1, const Value &v2, size_t row_cnt) {
        auto make_column = [&](std::shared_ptr<ColumnDef> &column_d...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `continue`

```
        } else {
            continue;
        }
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `create`

```
    {
        auto *txn = txn_mgr_->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        auto status = txn->Creat...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `create_timestamp`

```
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
        auto status = txn->GetTableMeta(*db_name, *table_name, d...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)


## D

### `DBMeta`

```

        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `DISABLED_MINIO_test1`

```

TEST_P(UploadMetaToS3, DISABLED_MINIO_test1) {
    auto *txn_mgr_ = infinity::InfinityContext::instance().storage()->new_txn_manager();
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `DataBlock`

```
        };
        auto input_block = std::make_shared<DataBlock>();
        {
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `DataType`

```
    auto db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType:...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `DownloadObject`

```
        }
        VirtualStore::DownloadObject(local_file_path, file);
    }
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `db1`

```
    auto *txn_mgr_ = infinity::InfinityContext::instance().storage()->new_txn_manager();
    auto db_name = std::make_shared<std::string>("db1");
    ...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `db_meta`

```

        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `db_name`

```
    auto *txn_mgr_ = infinity::InfinityContext::instance().storage()->new_txn_manager();
    auto db_name = std::make_shared<std::string>("db1");
    ...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `default_values`

```
import :block_meta;
import :default_values;

```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
        EXPECT_TRUE(status.ok());
        EXPECT_EQ(*segment_ids_ptr, std::vector<SegmentID>({0}));

```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
        auto status = txn->CreateDatabase(*db_name, ConflictType::kError, std::make_shared<std::string>());
        EXPECT_TRUE(status.ok());
        ...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `else`

```
            local_file_path = fmt::format("{}/{}", catalog_dir, file_name);
        } else if (file.find(S3_META_PREFIX) != std::string::npos) {
     ...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)


## F

### `Finalize`

```
        }
        input_block->Finalize();
        return input_block;
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `fake`

```

    std::this_thread::sleep_for(1s); // fake async, may cause some fuck issue

```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `false`

```
        auto *txn = txn_mgr_->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
        auto status = txn->Check...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `file`

```

    std::vector<std::string> remote_files;
    VirtualStore::ListObjects(S3_DEFAULT_BUCKET, "", remote_files);
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `file_name`

```

        std::string file_name = v.back();
        if (file.find(S3_META_SST_PREFIX) != std::string::npos) {
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `find`

```
        std::string file_name = v.back();
        if (file.find(S3_META_SST_PREFIX) != std::string::npos) {
            local_file_path = fmt::format(...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `fmt`

```
        if (file.find(S3_META_SST_PREFIX) != std::string::npos) {
            local_file_path = fmt::format("{}/{}", catalog_dir, file_name);
        ...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `for`

```
            col->Initialize();
            for (size_t i = 0; i < row_cnt; ++i) {
                col->AppendValue(v);
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `format`

```
        if (file.find(S3_META_SST_PREFIX) != std::string::npos) {
            local_file_path = fmt::format("{}/{}", catalog_dir, file_name);
        ...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `fuck`

```

    std::this_thread::sleep_for(1s); // fake async, may cause some fuck issue

```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)


## G

### `GetBlockIDs1`

```
            std::vector<BlockID> *block_ids_ptr = nullptr;
            std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
            EXPE...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `GetCatalogDir`

```

    auto catalog_dir = GetCatalogDir();

```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `GetRowCnt1`

```
            size_t segment_row_cnt = 0;
            std::tie(segment_row_cnt, status) = segment_meta.GetRowCnt1();
            EXPECT_EQ(segment_row_c...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `GetSegmentIDs1`

```
        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
        EXPECT_TR...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `GetTableMeta`

```
        TxnTimeStamp create_timestamp;
        auto status = txn->GetTableMeta(*db_name, *table_name, db_meta, table_meta, create_timestamp);
        ...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams, UploadMetaToS3, ::testing::Values(BaseTestParamStr::S3_STORAGE));

```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `Import`

```
    {
        auto *txn = txn_mgr_->BeginTxn(std::make_unique<std::string>("import"), TransactionType::kImport);
        auto input_block_ptr = MakeIn...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `InfinityContext`

```
TEST_P(UploadMetaToS3, DISABLED_MINIO_test1) {
    auto *txn_mgr_ = infinity::InfinityContext::instance().storage()->new_txn_manager();
    auto db_na...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `Init`

```
            auto col = ColumnVector::Make(column_def->type());
            col->Initialize();
            for (size_t i = 0; i < row_cnt; ++i) {
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `Initialize`

```
            auto col = ColumnVector::Make(column_def->type());
            col->Initialize();
            for (size_t i = 0; i < row_cnt; ++i) {
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `InsertVector`

```
            auto col1 = make_column(column_def1, v1);
            input_block->InsertVector(col1, 0);
        }
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :new_txn_manager;
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.upload_meta_to_s3;

```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.upload_meta_to_s3;

```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `input_block`

```
        };
        auto input_block = std::make_shared<DataBlock>();
        {
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `input_block_ptr`

```
        auto *txn = txn_mgr_->BeginTxn(std::make_unique<std::string>("import"), TransactionType::kImport);
        auto input_block_ptr = MakeInputBlo...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `input_blocks`

```
        auto input_block_ptr = MakeInputBlock(Value::MakeInt(1), Value::MakeVarchar("abcdefghijklmnopqrstuvwxyz"), 1);
        std::vector<std::shared...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `instance`

```
TEST_P(UploadMetaToS3, DISABLED_MINIO_test1) {
    auto *txn_mgr_ = infinity::InfinityContext::instance().storage()->new_txn_manager();
    auto db_na...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `issue`

```

    std::this_thread::sleep_for(1s); // fake async, may cause some fuck issue

```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)


## K

### `kv_store`

```
import :new_txn;
import :kv_store;
import :utility;
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)


## L

### `LastCheckpointTS`

```
        auto *txn = txn_mgr_->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
        auto status = txn->Check...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `ListObjects`

```
    std::vector<std::string> remote_files;
    VirtualStore::ListObjects(S3_DEFAULT_BUCKET, "", remote_files);

```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `LogicalType`

```
    auto db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType:...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `local_file_path`

```
    for (auto &file : remote_files) {
        std::string local_file_path;
        auto v = infinity::Partition(file, '/');
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)


## M

### `Make`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), ...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `MakeInputBlock`

```

    auto MakeInputBlock = [&](const Value &v1, const Value &v2, size_t row_cnt) {
        auto make_column = [&](std::shared_ptr<ColumnDef> &column_d...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `MakeInt`

```
        auto *txn = txn_mgr_->BeginTxn(std::make_unique<std::string>("import"), TransactionType::kImport);
        auto input_block_ptr = MakeInputBlo...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `MakeVarchar`

```
        auto *txn = txn_mgr_->BeginTxn(std::make_unique<std::string>("import"), TransactionType::kImport);
        auto input_block_ptr = MakeInputBlo...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `make_column`

```
    auto MakeInputBlock = [&](const Value &v1, const Value &v2, size_t row_cnt) {
        auto make_column = [&](std::shared_ptr<ColumnDef> &column_de...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `make_shared`

```
    auto *txn_mgr_ = infinity::InfinityContext::instance().storage()->new_txn_manager();
    auto db_name = std::make_shared<std::string>("db1");
    ...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `make_unique`

```
    {
        auto *txn = txn_mgr_->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        auto status = txn->Creat...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `may`

```

    std::this_thread::sleep_for(1s); // fake async, may cause some fuck issue

```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `module`

```
module;

```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `move`

```
        auto *txn = txn_mgr_->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        auto status = txn->Creat...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;
using namespace std::chrono_literals;
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `new_txn`

```
import :ut.base_test;
import :new_txn_manager;
import :new_txn;
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `new_txn_manager`

```
import :ut.base_test;
import :new_txn_manager;
import :new_txn;
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `npos`

```
        std::string file_name = v.back();
        if (file.find(S3_META_SST_PREFIX) != std::string::npos) {
            local_file_path = fmt::format(...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `nullptr`

```

        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)


## P

### `Partition`

```
        std::string local_file_path;
        auto v = infinity::Partition(file, '/');

```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `public`

```

class UploadMetaToS3 : public BaseTestParamStr {};

```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)


## R

### `remote_files`

```

    std::vector<std::string> remote_files;
    VirtualStore::ListObjects(S3_DEFAULT_BUCKET, "", remote_files);
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `return`

```
            }
            return col;
        };
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `row_cnt`

```

    auto MakeInputBlock = [&](const Value &v1, const Value &v2, size_t row_cnt) {
        auto make_column = [&](std::shared_ptr<ColumnDef> &column_d...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)


## S

### `S3_DEFAULT_BUCKET`

```
    std::vector<std::string> remote_files;
    VirtualStore::ListObjects(S3_DEFAULT_BUCKET, "", remote_files);

```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `S3_META_PREFIX`

```
            local_file_path = fmt::format("{}/{}", catalog_dir, file_name);
        } else if (file.find(S3_META_PREFIX) != std::string::npos) {
     ...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `S3_META_SST_PREFIX`

```
        std::string file_name = v.back();
        if (file.find(S3_META_SST_PREFIX) != std::string::npos) {
            local_file_path = fmt::format(...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `S3_STORAGE`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams, UploadMetaToS3, ::testing::Values(BaseTestParamStr::S3_STORAGE));

```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `SegmentID`

```

        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `SegmentMeta`

```

        SegmentMeta segment_meta(segment_id, *table_meta);

```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `segment_id`

```

        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `segment_ids_ptr`

```

        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `segment_meta`

```
import :table_meta;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `segment_row_cnt`

```
        {
            size_t segment_row_cnt = 0;
            std::tie(segment_row_cnt, status) = segment_meta.GetRowCnt1();
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `set`

```
    auto db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType:...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `shared_ptr`

```
    auto MakeInputBlock = [&](const Value &v1, const Value &v2, size_t row_cnt) {
        auto make_column = [&](std::shared_ptr<ColumnDef> &column_de...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `size_t`

```

    auto MakeInputBlock = [&](const Value &v1, const Value &v2, size_t row_cnt) {
        auto make_column = [&](std::shared_ptr<ColumnDef> &column_d...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `sleep_for`

```

    std::this_thread::sleep_for(1s); // fake async, may cause some fuck issue

```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `some`

```

    std::this_thread::sleep_for(1s); // fake async, may cause some fuck issue

```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `status`

```
        auto *txn = txn_mgr_->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        auto status = txn->CreateDatab...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `std`

```
using namespace infinity;
using namespace std::chrono_literals;

```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `storage`

```
TEST_P(UploadMetaToS3, DISABLED_MINIO_test1) {
    auto *txn_mgr_ = infinity::InfinityContext::instance().storage()->new_txn_manager();
    auto db_na...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `string`

```
    auto *txn_mgr_ = infinity::InfinityContext::instance().storage()->new_txn_manager();
    auto db_name = std::make_shared<std::string>("db1");
    ...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(UploadMetaToS3, DISABLED_MINIO_test1) {
    auto *txn_mgr_ = infinity::InfinityContext::instance().storage()->new_txn_manager();
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `TableDef`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), ...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `TableMeta`

```
        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams, UploadMetaToS3, ::testing::Values(BaseTestParamStr::S3_STORAGE));

```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `TransactionType`

```
    {
        auto *txn = txn_mgr_->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        auto status = txn->Creat...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `TxnTimeStamp`

```
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
        auto status = txn->GetTableMeta(*db_name, *table_name, d...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `table`

```
import :utility;
import :table_meta;
import :segment_meta;
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `table_def`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), ...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `table_meta`

```
import :utility;
import :table_meta;
import :segment_meta;
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `table_name`

```
    auto column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `tb1`

```
    auto column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `testing`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams, UploadMetaToS3, ::testing::Values(BaseTestParamStr::S3_STORAGE));

```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `this_thread`

```

    std::this_thread::sleep_for(1s); // fake async, may cause some fuck issue

```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `tie`

```
        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
        EXPECT_TR...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `txn`

```
import :ut.base_test;
import :new_txn_manager;
import :new_txn;
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `txn_mgr_`

```
TEST_P(UploadMetaToS3, DISABLED_MINIO_test1) {
    auto *txn_mgr_ = infinity::InfinityContext::instance().storage()->new_txn_manager();
    auto db_na...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `type`

```
        auto make_column = [&](std::shared_ptr<ColumnDef> &column_def, const Value &v) {
            auto col = ColumnVector::Make(column_def->type())...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)


## U

### `UploadMetaToS3`

```

class UploadMetaToS3 : public BaseTestParamStr {};

```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `upload_meta_to_s3`

```

module infinity_core:ut.upload_meta_to_s3;

```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `using`

```

using namespace infinity;
using namespace std::chrono_literals;
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `utility`

```
import :kv_store;
import :utility;
import :table_meta;
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)


## V

### `Value`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams, UploadMetaToS3, ::testing::Values(BaseTestParamStr::S3_STORAGE));

```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `Values`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams, UploadMetaToS3, ::testing::Values(BaseTestParamStr::S3_STORAGE));

```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `VirtualStore`

```
    std::vector<std::string> remote_files;
    VirtualStore::ListObjects(S3_DEFAULT_BUCKET, "", remote_files);

```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)

### `vector`

```
        auto input_block_ptr = MakeInputBlock(Value::MakeInt(1), Value::MakeVarchar("abcdefghijklmnopqrstuvwxyz"), 1);
        std::vector<std::shared...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)


## W

### `wal_manager`

```
    {
        auto *wal_manager = InfinityContext::instance().storage()->wal_manager();
        auto *txn = txn_mgr_->BeginTxn(std::make_unique<std::s...
```

[↑ Back to docs](upload_meta_to_s3_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
