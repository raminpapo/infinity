# Keywords Index: block_meta_impl.cpp

**Source:** `src/storage/catalog/meta/block_meta_impl.cpp`
**Total Keywords:** 280

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `AddBlockLock`

```
        std::string block_lock_key = GetBlockTag("lock");
        Status status = new_catalog->AddBlockLock(std::move(block_lock_key));
        if (!s...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `AddObjRc`

```
        }
        version_buffer_->AddObjRc();
    }
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `All`

```
// Copyri1ht(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `AllocateBufferObject`

```
                                                                       buffer_mgr->persistence_manager());
        version_buffer_ = buffer_mgr->Alloc...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `acquiring`

```

        // Get block directory without acquiring lock again (avoid recursive lock)
        if (block_dir_ == nullptr) {
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `again`

```

        // Get block directory without acquiring lock again (avoid recursive lock)
        if (block_dir_ == nullptr) {
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `auto`

```
    {
        auto version_file_worker = std::make_unique<VersionFileWorker>(std::make_shared<std::string>(InfinityContext::instance().config()->DataD...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `avoid`

```

        // Get block directory without acquiring lock again (avoid recursive lock)
        if (block_dir_ == nullptr) {
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `BlockColumnInfo`

```

std::tuple<std::shared_ptr<BlockColumnInfo>, Status> BlockMeta::GetBlockColumnInfo(ColumnID column_id) {
    std::shared_ptr<BlockColumnInfo> block_c...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `BlockDir`

```
    }
    std::shared_ptr<std::string> block_dir_ptr = this->GetBlockDir();
    BufferManager *buffer_mgr = InfinityContext::instance().storage()->buf...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `BlockID`

```

BlockMeta::BlockMeta(BlockID block_id, SegmentMeta &segment_meta)
    : begin_ts_(segment_meta.begin_ts()), commit_ts_(segment_meta.commit_ts()), kv_...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `BlockInfo`

```

std::tuple<std::shared_ptr<BlockInfo>, Status> BlockMeta::GetBlockInfo() {
    std::shared_ptr<BlockInfo> block_info = std::make_shared<BlockInfo>();
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `BlockLock`

```

Status BlockMeta::GetBlockLock(std::shared_ptr<BlockLock> &block_lock) {
    NewCatalog *new_catalog = InfinityContext::instance().storage()->new_cat...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `BlockMeta`

```

BlockMeta::BlockMeta(BlockID block_id, SegmentMeta &segment_meta)
    : begin_ts_(segment_meta.begin_ts()), commit_ts_(segment_meta.commit_ts()), kv_...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `BlockSnapshotInfo`

```

std::tuple<std::shared_ptr<BlockSnapshotInfo>, Status> BlockMeta::MapMetaToSnapShotInfo() {
    std::shared_ptr<BlockSnapshotInfo> block_snapshot_inf...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `BlockVersion`

```
                                                                       block_dir_ptr,
                                                                ...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `BufferHandle`

```

    BufferHandle buffer_handle = version_buffer_->Load();
    auto *block_version = reinterpret_cast<BlockVersion *>(buffer_handle.GetDataMut());
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `BufferManager`

```
    std::shared_ptr<std::string> block_dir_ptr = this->GetBlockDir();
    BufferManager *buffer_mgr = InfinityContext::instance().storage()->buffer_ma...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `BufferManagerError`

```
        if (!version_buffer_) {
            return Status::BufferManagerError(fmt::format("Get version buffer failed: {}", version_file_worker->GetFil...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `BufferObj`

```
                                                                       buffer_mgr->persistence_manager());
        version_buffer_ = buffer_mgr->Alloc...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `begin_ts`

```
BlockMeta::BlockMeta(BlockID block_id, SegmentMeta &segment_meta)
    : begin_ts_(segment_meta.begin_ts()), commit_ts_(segment_meta.commit_ts()), kv_i...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `begin_ts_`

```
BlockMeta::BlockMeta(BlockID block_id, SegmentMeta &segment_meta)
    : begin_ts_(segment_meta.begin_ts()), commit_ts_(segment_meta.commit_ts()), kv_i...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `blk_`

```
            block_dir_ = std::make_shared<std::string>(
                fmt::format("db_{}/tbl_{}/seg_{}/blk_{}", table_meta.db_id_str(), table_meta.t...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `block`

```

module infinity_core:block_meta.impl;

```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `block_capacity`

```
                                                                       BlockVersion::FileName(),
                                                     ...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `block_column_info`

```
std::tuple<std::shared_ptr<BlockColumnInfo>, Status> BlockMeta::GetBlockColumnInfo(ColumnID column_id) {
    std::shared_ptr<BlockColumnInfo> block_co...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `block_dir_`

```
    }
    std::shared_ptr<std::string> block_dir_ptr = this->GetBlockDir();
    BufferManager *buffer_mgr = InfinityContext::instance().storage()->buf...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `block_dir_ptr`

```
    }
    std::shared_ptr<std::string> block_dir_ptr = this->GetBlockDir();
    BufferManager *buffer_mgr = InfinityContext::instance().storage()->buf...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `block_id`

```

BlockMeta::BlockMeta(BlockID block_id, SegmentMeta &segment_meta)
    : begin_ts_(segment_meta.begin_ts()), commit_ts_(segment_meta.commit_ts()), kv_...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `block_id_`

```
    : begin_ts_(segment_meta.begin_ts()), commit_ts_(segment_meta.commit_ts()), kv_instance_(segment_meta.kv_instance()), segment_meta_(segment_meta),...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `block_info`

```
std::tuple<std::shared_ptr<BlockInfo>, Status> BlockMeta::GetBlockInfo() {
    std::shared_ptr<BlockInfo> block_info = std::make_shared<BlockInfo>();
...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `block_key`

```
TxnTimeStamp BlockMeta::GetCreateTimestampFromKV() const {
    std::string block_key = KeyEncode::CatalogTableSegmentBlockKey(segment_meta_.table_meta...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `block_lock`

```

Status BlockMeta::GetBlockLock(std::shared_ptr<BlockLock> &block_lock) {
    NewCatalog *new_catalog = InfinityContext::instance().storage()->new_cat...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `block_lock_key`

```
    NewCatalog *new_catalog = InfinityContext::instance().storage()->new_catalog();
    std::string block_lock_key = GetBlockTag("lock");
    Status s...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `block_meta`

```

module infinity_core:block_meta.impl;

```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `block_snapshot_info`

```
std::tuple<std::shared_ptr<BlockSnapshotInfo>, Status> BlockMeta::MapMetaToSnapShotInfo() {
    std::shared_ptr<BlockSnapshotInfo> block_snapshot_info...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `block_version`

```
import :buffer_manager;
import :block_version;
import :version_file_worker;
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `break`

```
            column_def = column_def_ptr;
            break;
        }
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `buffer`

```
import :infinity_context;
import :buffer_manager;
import :block_version;
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `buffer_handle`

```
import :version_file_worker;
import :buffer_handle;
import :meta_info;
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `buffer_manager`

```
import :infinity_context;
import :buffer_manager;
import :block_version;
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `buffer_mgr`

```
    std::shared_ptr<std::string> block_dir_ptr = this->GetBlockDir();
    BufferManager *buffer_mgr = InfinityContext::instance().storage()->buffer_ma...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `buffer_obj`

```
                                                                   buffer_mgr->persistence_manager());
    auto *buffer_obj = buffer_mgr->GetBufferObj...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `CatalogError`

```
    if (column_def == nullptr) {
        return {nullptr, Status::CatalogError("Column not found")};
    }
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `CatalogTableSegmentBlockKey`

```
TxnTimeStamp BlockMeta::GetCreateTimestampFromKV() const {
    std::string block_key = KeyEncode::CatalogTableSegmentBlockKey(segment_meta_.table_meta...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `CatalogTableSegmentBlockTagKey`

```
    TableMeta &table_meta = segment_meta_.table_meta();
    return KeyEncode::CatalogTableSegmentBlockTagKey(table_meta.db_id_str(), table_meta.table_...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `Column`

```

std::tuple<std::shared_ptr<BlockColumnInfo>, Status> BlockMeta::GetBlockColumnInfo(ColumnID column_id) {
    std::shared_ptr<BlockColumnInfo> block_c...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `ColumnDef`

```
    std::shared_ptr<BlockColumnInfo> block_column_info = std::make_shared<BlockColumnInfo>();
    std::shared_ptr<std::vector<std::shared_ptr<ColumnDe...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `ColumnID`

```

std::tuple<std::shared_ptr<BlockColumnInfo>, Status> BlockMeta::GetBlockColumnInfo(ColumnID column_id) {
    std::shared_ptr<BlockColumnInfo> block_c...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `ColumnMeta`

```
    }
    ColumnMeta column_meta(select_column_idx, *this);
    std::vector<std::string> file_paths;
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `Copyri1ht`

```
// Copyri1ht(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `checkpoint_row_count_`

```
    block_info->row_capacity_ = this->block_capacity();
    block_info->checkpoint_row_count_ = 0; // TODO
    block_info->column_count_ = 0;         ...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `checkpoint_ts`

```

Status BlockMeta::LoadSet(TxnTimeStamp checkpoint_ts) {
    NewCatalog *new_catalog = InfinityContext::instance().storage()->new_catalog();
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `checkpoint_ts_`

```
    block_info->column_count_ = 0;         // TODO
    block_info->checkpoint_ts_ = 0;        // TODO
    block_info->storage_size_ = 0;         // TO...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `code`

```
import :block_meta;
import :kv_code;
import :kv_store;
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `column`

```
import :meta_info;
import :column_meta;
import :fast_rough_filter;
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `column_block_snapshots_`

```
        }
        block_snapshot_info->column_block_snapshots_.push_back(column_snapshot_info);
    }
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `column_count_`

```
    block_info->checkpoint_row_count_ = 0; // TODO
    block_info->column_count_ = 0;         // TODO
    block_info->checkpoint_ts_ = 0;        // TO...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `column_def`

```

import column_def;

```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `column_def_ptr`

```
    }
    for (auto &column_def_ptr : *column_defs) {
        if (ColumnID(column_def_ptr->id()) == column_id) {
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `column_defs`

```
    std::shared_ptr<BlockColumnInfo> block_column_info = std::make_shared<BlockColumnInfo>();
    std::shared_ptr<std::vector<std::shared_ptr<ColumnDe...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `column_id`

```

std::tuple<std::shared_ptr<BlockColumnInfo>, Status> BlockMeta::GetBlockColumnInfo(ColumnID column_id) {
    std::shared_ptr<BlockColumnInfo> block_c...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `column_id_`

```

    block_column_info->column_id_ = column_id;
    block_column_info->data_type_ = column_def->type();
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `column_meta`

```
import :meta_info;
import :column_meta;
import :fast_rough_filter;
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `column_snapshot_info`

```
        ColumnMeta column_meta(column_def->id(), *this);
        auto [column_snapshot_info, status] = column_meta.MapMetaToSnapShotInfo();
        if...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `commit_ts`

```
BlockMeta::BlockMeta(BlockID block_id, SegmentMeta &segment_meta)
    : begin_ts_(segment_meta.begin_ts()), commit_ts_(segment_meta.commit_ts()), kv_i...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `commit_ts_`

```
BlockMeta::BlockMeta(BlockID block_id, SegmentMeta &segment_meta)
    : begin_ts_(segment_meta.begin_ts()), commit_ts_(segment_meta.commit_ts()), kv_i...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `config`

```
    {
        auto version_file_worker = std::make_unique<VersionFileWorker>(std::make_shared<std::string>(InfinityContext::instance().config()->DataD...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `const`

```

TxnTimeStamp BlockMeta::GetCreateTimestampFromKV() const {
    std::string block_key = KeyEncode::CatalogTableSegmentBlockKey(segment_meta_.table_met...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `count`

```
    std::shared_ptr<BlockInfo> block_info = std::make_shared<BlockInfo>();
    auto [row_count, status] = this->GetRowCnt1();
    if (!status.ok()) {
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `create_ts_`

```
                                                                   block_id_);
    std::string create_ts_str;
    Status status = kv_instance_.Get(blo...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `create_ts_str`

```
                                                                   block_id_);
    std::string create_ts_str;
    Status status = kv_instance_.Get(blo...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)


## D

### `DataDir`

```
    {
        auto version_file_worker = std::make_unique<VersionFileWorker>(std::make_shared<std::string>(InfinityContext::instance().config()->DataD...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `Delete`

```
        LOG_TRACE(fmt::format("UninitSet: fast rough filter key: {}", filter_key));
        if (auto status = kv_instance_.Delete(filter_key); !status...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `DeserializeFromString`

```
    fast_rough_filter_ = std::make_shared<FastRoughFilter>();
    fast_rough_filter_->DeserializeFromString(filter_str);
    fast_rough_filter = fast_...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `DropBlockLockByBlockKey`

```
            LOG_TRACE(fmt::format("UninitSet: dropping block lock for block key: {}", block_lock_key));
            if (auto status = new_catalog->Dro...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `data_type_`

```
    block_column_info->column_id_ = column_id;
    block_column_info->data_type_ = column_def->type();
    block_column_info->filename_ = nullptr; // ...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `db_`

```
TxnTimeStamp BlockMeta::GetCreateTimestampFromKV() const {
    std::string block_key = KeyEncode::CatalogTableSegmentBlockKey(segment_meta_.table_meta...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `db_id_str`

```
TxnTimeStamp BlockMeta::GetCreateTimestampFromKV() const {
    std::string block_key = KeyEncode::CatalogTableSegmentBlockKey(segment_meta_.table_meta...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `dir`

```
    }
    std::shared_ptr<std::string> block_dir_ptr = this->GetBlockDir();
    BufferManager *buffer_mgr = InfinityContext::instance().storage()->buf...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `directory`

```

        // Get block directory without acquiring lock again (avoid recursive lock)
        if (block_dir_ == nullptr) {
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `dropping`

```
            std::string block_lock_key = GetBlockTag("lock");
            LOG_TRACE(fmt::format("UninitSet: dropping block lock for block key: {}", bl...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)


## E

### `ErrorCode`

```
        if (auto status = kv_instance_.Delete(filter_key); !status.ok()) {
            if (status.code() != ErrorCode::kNotFound) {
                re...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `else`

```
    return {*row_cnt_, Status::OK()};
#else
    Status status;
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `endif`

```
    return {row_cnt, Status::OK()};
#endif
}
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `exists`

```

    // Get fast rough filter if exists
    std::shared_ptr<FastRoughFilter> fast_rough_filter;
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `extra_file_count_`

```
    block_column_info->storage_size_ = 0;   // TODO
    block_column_info->extra_file_count_ = file_paths.size();
    for (auto &file_path : file_path...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `extra_file_names_`

```
    for (auto &file_path : file_paths) {
        block_column_info->extra_file_names_.push_back(std::make_shared<std::string>(file_path));
    }
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)


## F

### `FIGURE`

```
    // Get block dir
    // TODO: FIGURE OUT WHAT BlockDir do
    std::shared_ptr<std::string> block_dir_ptr;
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `FastRoughFilter`

```

Status BlockMeta::GetFastRoughFilter(std::shared_ptr<FastRoughFilter> &fast_rough_filter) {
    std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `FileName`

```
                                                                       block_dir_ptr,
                                                                ...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `FilePaths`

```

std::vector<std::string> BlockMeta::FilePaths() {
    std::vector<std::string> res;
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `failed`

```
        if (!version_buffer_) {
            return Status::BufferManagerError(fmt::format("Get version buffer failed: {}", version_file_worker->GetFil...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `fast`

```
import :column_meta;
import :fast_rough_filter;
import :kv_utility;
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `fast_rough_filter`

```
import :column_meta;
import :fast_rough_filter;
import :kv_utility;
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `fast_rough_filter_`

```
    fast_rough_filter.reset();
    if (fast_rough_filter_) {
        fast_rough_filter = fast_rough_filter_;
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `file_path`

```

    std::vector<std::string> file_paths;
    status = NewCatalog::GetBlockFilePaths(*this, file_paths, nullptr);
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `file_paths`

```

    std::vector<std::string> file_paths;
    status = NewCatalog::GetBlockFilePaths(*this, file_paths, nullptr);
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `filename_`

```
    block_column_info->data_type_ = column_def->type();
    block_column_info->filename_ = nullptr; // TODO
    block_column_info->storage_size_ = 0; ...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `files_`

```
    status = NewCatalog::GetBlockFilePaths(*this, file_paths, nullptr);
    block_info->files_ = file_paths;

```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `filter`

```
import :column_meta;
import :fast_rough_filter;
import :kv_utility;
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `filter_key`

```
    {
        std::string filter_key = GetBlockTag("fast_rough_filter");
        LOG_TRACE(fmt::format("UninitSet: fast rough filter key: {}", filter_...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `filter_str`

```
    std::string filter_key = GetBlockTag("fast_rough_filter");
    std::string filter_str;
    Status status = kv_instance_.Get(filter_key, filter_str...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `fix`

```
Status BlockMeta::RestoreSetFromSnapshot() {
    // TODO: need to fix this
    NewCatalog *new_catalog = InfinityContext::instance().storage()->new_ca...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `fmt`

```
        if (!version_buffer_) {
            return Status::BufferManagerError(fmt::format("Get version buffer failed: {}", version_file_worker->GetFil...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `format`

```
        if (!version_buffer_) {
            return Status::BufferManagerError(fmt::format("Get version buffer failed: {}", version_file_worker->GetFil...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `found`

```
    if (column_def == nullptr) {
        return {nullptr, Status::CatalogError("Column not found")};
    }
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)


## G

### `Get`

```

Status BlockMeta::GetBlockLock(std::shared_ptr<BlockLock> &block_lock) {
    NewCatalog *new_catalog = InfinityContext::instance().storage()->new_cat...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `GetBlockColumnInfo`

```

std::tuple<std::shared_ptr<BlockColumnInfo>, Status> BlockMeta::GetBlockColumnInfo(ColumnID column_id) {
    std::shared_ptr<BlockColumnInfo> block_c...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `GetBlockDir`

```
    }
    std::shared_ptr<std::string> block_dir_ptr = this->GetBlockDir();
    BufferManager *buffer_mgr = InfinityContext::instance().storage()->buf...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `GetBlockFilePaths`

```
    std::vector<std::string> file_paths;
    status = NewCatalog::GetBlockFilePaths(*this, file_paths, nullptr);
    block_info->files_ = file_paths;
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `GetBlockInfo`

```

std::tuple<std::shared_ptr<BlockInfo>, Status> BlockMeta::GetBlockInfo() {
    std::shared_ptr<BlockInfo> block_info = std::make_shared<BlockInfo>();
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `GetBlockLock`

```

Status BlockMeta::GetBlockLock(std::shared_ptr<BlockLock> &block_lock) {
    NewCatalog *new_catalog = InfinityContext::instance().storage()->new_cat...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `GetBlockRowCount`

```
    TableMeta &table_meta = segment_meta_.table_meta();
    auto row_cnt = infinity::GetBlockRowCount(&kv_instance_,
                                 ...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `GetBlockTag`

```
    NewCatalog *new_catalog = InfinityContext::instance().storage()->new_catalog();
    std::string block_lock_key = GetBlockTag("lock");
    Status s...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `GetBufferObject`

```
                                                                   buffer_mgr->persistence_manager());
    version_buffer_ = buffer_mgr->GetBufferObje...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `GetColumnDefs`

```
    size_t select_column_idx = 0;
    std::tie(column_defs, status) = segment_meta_.table_meta().GetColumnDefs();
    if (!status.ok()) {
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `GetCreateTimestampFromKV`

```

TxnTimeStamp BlockMeta::GetCreateTimestampFromKV() const {
    std::string block_key = KeyEncode::CatalogTableSegmentBlockKey(segment_meta_.table_met...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `GetData`

```
    BufferHandle buffer_handle = version_buffer_->Load();
    auto *block_version = reinterpret_cast<BlockVersion *>(buffer_handle.GetDataMut());
    ...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `GetDataMut`

```
    BufferHandle buffer_handle = version_buffer_->Load();
    auto *block_version = reinterpret_cast<BlockVersion *>(buffer_handle.GetDataMut());
    ...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `GetFastRoughFilter`

```

Status BlockMeta::GetFastRoughFilter(std::shared_ptr<FastRoughFilter> &fast_rough_filter) {
    std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `GetFilePath`

```
        if (!version_buffer_) {
            return Status::BufferManagerError(fmt::format("Get version buffer failed: {}", version_file_worker->GetFil...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `GetRowCnt1`

```

std::tuple<size_t, Status> BlockMeta::GetRowCnt1() {
    {
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `GetRowCount`

```
        std::shared_lock lock(block_lock->mtx_);
        row_cnt = block_version->GetRowCount(begin_ts_);
    }
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `GetVersionBuffer`

```
    if (usage_flag == UsageFlag::kOther) {
        auto [version_buffer, status] = this->GetVersionBuffer();
        if (!status.ok()) {
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyri1ht(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyri1ht(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `InfinityContext`

```
Status BlockMeta::GetBlockLock(std::shared_ptr<BlockLock> &block_lock) {
    NewCatalog *new_catalog = InfinityContext::instance().storage()->new_cata...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `InitSet`

```

Status BlockMeta::InitSet() {
    NewCatalog *new_catalog = InfinityContext::instance().storage()->new_catalog();
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `ids`

```

    // Get column ids
    std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> column_defs;
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `import`

```

import :block_meta;
import :kv_code;
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:block_meta.impl;

```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `infinity_context`

```
import :new_catalog;
import :infinity_context;
import :buffer_manager;
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:block_meta.impl;

```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `instance`

```
BlockMeta::BlockMeta(BlockID block_id, SegmentMeta &segment_meta)
    : begin_ts_(segment_meta.begin_ts()), commit_ts_(segment_meta.commit_ts()), kv_i...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `KeyEncode`

```
TxnTimeStamp BlockMeta::GetCreateTimestampFromKV() const {
    std::string block_key = KeyEncode::CatalogTableSegmentBlockKey(segment_meta_.table_meta...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `key`

```
    NewCatalog *new_catalog = InfinityContext::instance().storage()->new_catalog();
    std::string block_lock_key = GetBlockTag("lock");
    Status s...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `kv_code`

```
import :block_meta;
import :kv_code;
import :kv_store;
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `kv_instance`

```
BlockMeta::BlockMeta(BlockID block_id, SegmentMeta &segment_meta)
    : begin_ts_(segment_meta.begin_ts()), commit_ts_(segment_meta.commit_ts()), kv_i...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `kv_instance_`

```
BlockMeta::BlockMeta(BlockID block_id, SegmentMeta &segment_meta)
    : begin_ts_(segment_meta.begin_ts()), commit_ts_(segment_meta.commit_ts()), kv_i...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `kv_store`

```
import :kv_code;
import :kv_store;
import :segment_meta;
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `kv_utility`

```
import :fast_rough_filter;
import :kv_utility;
import :logger;
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `LOG_TRACE`

```
            std::string block_lock_key = GetBlockTag("lock");
            LOG_TRACE(fmt::format("UninitSet: dropping block lock for block key: {}", bl...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `Load`

```

Status BlockMeta::LoadSet(TxnTimeStamp checkpoint_ts) {
    NewCatalog *new_catalog = InfinityContext::instance().storage()->new_catalog();
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `LoadSet`

```

Status BlockMeta::LoadSet(TxnTimeStamp checkpoint_ts) {
    NewCatalog *new_catalog = InfinityContext::instance().storage()->new_catalog();
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `lock`

```

module infinity_core:block_meta.impl;

```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `lock_guard`

```
std::tuple<BufferObj *, Status> BlockMeta::GetVersionBuffer() {
    std::lock_guard<std::mutex> lock(mtx_);
    if (!version_buffer_) {
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `logger`

```
import :kv_utility;
import :logger;
import :snapshot_info;
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)


## M

### `MapMetaToSnapShotInfo`

```

std::tuple<std::shared_ptr<BlockSnapshotInfo>, Status> BlockMeta::MapMetaToSnapShotInfo() {
    std::shared_ptr<BlockSnapshotInfo> block_snapshot_inf...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `make_shared`

```
    {
        auto version_file_worker = std::make_unique<VersionFileWorker>(std::make_shared<std::string>(InfinityContext::instance().config()->DataD...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `make_unique`

```
    {
        auto version_file_worker = std::make_unique<VersionFileWorker>(std::make_shared<std::string>(InfinityContext::instance().config()->DataD...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `meta_info`

```
import :buffer_handle;
import :meta_info;
import :column_meta;
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `move`

```
        std::string block_lock_key = GetBlockTag("lock");
        Status status = new_catalog->AddBlockLock(std::move(block_lock_key));
        if (!s...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `mtx_`

```
std::tuple<BufferObj *, Status> BlockMeta::GetVersionBuffer() {
    std::lock_guard<std::mutex> lock(mtx_);
    if (!version_buffer_) {
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `mutex`

```
std::tuple<BufferObj *, Status> BlockMeta::GetVersionBuffer() {
    std::lock_guard<std::mutex> lock(mtx_);
    if (!version_buffer_) {
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)


## N

### `NewCatalog`

```
Status BlockMeta::GetBlockLock(std::shared_ptr<BlockLock> &block_lock) {
    NewCatalog *new_catalog = InfinityContext::instance().storage()->new_cata...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `need`

```
Status BlockMeta::RestoreSetFromSnapshot() {
    // TODO: need to fix this
    NewCatalog *new_catalog = InfinityContext::instance().storage()->new_ca...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `new_catalog`

```
import :table_meta;
import :new_catalog;
import :infinity_context;
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `new_txn_manager`

```
import :snapshot_info;
import :new_txn_manager;

```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `nullptr`

```
    auto *buffer_obj = buffer_mgr->GetBufferObject(version_file_worker->GetFilePath());
    if (buffer_obj == nullptr) {
        version_buffer_ = buf...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)


## O

### `OUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)


## P

### `PATH`

```
        }
        std::string version_filepath = InfinityContext::instance().config()->DataDir() + "/" + *block_dir_ + "/" + std::string(BlockVersion:...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `PickForCleanup`

```
        }
        version_buffer->PickForCleanup();
    }
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `Put`

```
    std::string filter_str = fast_rough_filter->SerializeToString();
    Status status = kv_instance_.Put(filter_key, filter_str);
    if (!status.ok(...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `persistence_manager`

```
                                                                       this->block_capacity(),
                                                       ...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `push_back`

```
    std::string version_filepath = *block_dir_ptr + "/" + std::string(BlockVersion::PATH);
    res.push_back(version_filepath);
    return res;
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)


## R

### `RestoreFromSnapshot`

```
    auto *block_version = reinterpret_cast<BlockVersion *>(buffer_handle.GetDataMut());
    block_version->RestoreFromSnapshot(commit_ts_);

```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `RestoreSet`

```

Status BlockMeta::RestoreSet() {
    auto *buffer_mgr = InfinityContext::instance().storage()->buffer_manager();
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `RestoreSetFromSnapshot`

```

Status BlockMeta::RestoreSetFromSnapshot() {
    // TODO: need to fix this
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `recursive`

```

        // Get block directory without acquiring lock again (avoid recursive lock)
        if (block_dir_ == nullptr) {
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `reinterpret_cast`

```
    BufferHandle buffer_handle = version_buffer_->Load();
    auto *block_version = reinterpret_cast<BlockVersion *>(buffer_handle.GetDataMut());
    ...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `res`

```
// Copyri1ht(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `reserved`

```
// Copyri1ht(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `reset`

```
    std::lock_guard<std::mutex> lock(mtx_);
    fast_rough_filter.reset();
    if (fast_rough_filter_) {
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `return`

```
    if (!status.ok()) {
        return status;
    }
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `rights`

```
// Copyri1ht(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `rough`

```
import :column_meta;
import :fast_rough_filter;
import :kv_utility;
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `row`

```
        std::lock_guard<std::mutex> lock(mtx_);
        if (row_cnt_) {
            return {*row_cnt_, Status::OK()};
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `row_capacity_`

```
    block_info->row_count_ = row_count;
    block_info->row_capacity_ = this->block_capacity();
    block_info->checkpoint_row_count_ = 0; // TODO
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `row_cnt`

```
        std::lock_guard<std::mutex> lock(mtx_);
        if (row_cnt_) {
            return {*row_cnt_, Status::OK()};
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `row_cnt_`

```
        std::lock_guard<std::mutex> lock(mtx_);
        if (row_cnt_) {
            return {*row_cnt_, Status::OK()};
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `row_count`

```
    std::shared_ptr<BlockInfo> block_info = std::make_shared<BlockInfo>();
    auto [row_count, status] = this->GetRowCnt1();
    if (!status.ok()) {
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `row_count_`

```
    block_info->block_dir_ = this->GetBlockDir();
    block_info->row_count_ = row_count;
    block_info->row_capacity_ = this->block_capacity();
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `SegmentMeta`

```

BlockMeta::BlockMeta(BlockID block_id, SegmentMeta &segment_meta)
    : begin_ts_(segment_meta.begin_ts()), commit_ts_(segment_meta.commit_ts()), kv_...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `SerializeToString`

```
    std::string filter_key = GetBlockTag("fast_rough_filter");
    std::string filter_str = fast_rough_filter->SerializeToString();
    Status status ...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `SetFastRoughFilter`

```

Status BlockMeta::SetFastRoughFilter(std::shared_ptr<FastRoughFilter> fast_rough_filter) {
    std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `Status`

```

Status BlockMeta::GetBlockLock(std::shared_ptr<BlockLock> &block_lock) {
    NewCatalog *new_catalog = InfinityContext::instance().storage()->new_cat...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `seg_`

```
            block_dir_ = std::make_shared<std::string>(
                fmt::format("db_{}/tbl_{}/seg_{}/blk_{}", table_meta.db_id_str(), table_meta.t...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `segment_id`

```
                                                                   segment_meta_.table_meta().table_id_str(),
                                        ...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `segment_meta`

```
import :kv_store;
import :segment_meta;
import :table_meta;
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `segment_meta_`

```
BlockMeta::BlockMeta(BlockID block_id, SegmentMeta &segment_meta)
    : begin_ts_(segment_meta.begin_ts()), commit_ts_(segment_meta.commit_ts()), kv_i...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `select_column_idx`

```
    Status status;
    size_t select_column_idx = 0;
    std::tie(column_defs, status) = segment_meta_.table_meta().GetColumnDefs();
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `serialize`

```
    fast_rough_filter_ = std::make_shared<FastRoughFilter>();
    fast_rough_filter_->DeserializeFromString(filter_str);
    fast_rough_filter = fast_...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `shared_lock`

```
    {
        std::shared_lock lock(block_lock->mtx_);
        row_cnt = block_version->GetRowCount(begin_ts_);
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `shared_ptr`

```

Status BlockMeta::GetBlockLock(std::shared_ptr<BlockLock> &block_lock) {
    NewCatalog *new_catalog = InfinityContext::instance().storage()->new_cat...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `size`

```

std::tuple<size_t, Status> BlockMeta::GetRowCnt1() {
    {
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `size_t`

```

std::tuple<size_t, Status> BlockMeta::GetRowCnt1() {
    {
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `snapshot_info`

```
import :logger;
import :snapshot_info;
import :new_txn_manager;
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `status`

```
    std::string block_lock_key = GetBlockTag("lock");
    Status status = new_catalog->GetBlockLock(block_lock_key, block_lock);
    if (!status.ok())...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `storage`

```
Status BlockMeta::GetBlockLock(std::shared_ptr<BlockLock> &block_lock) {
    NewCatalog *new_catalog = InfinityContext::instance().storage()->new_cata...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `storage_size_`

```
    block_info->checkpoint_ts_ = 0;        // TODO
    block_info->storage_size_ = 0;         // TODO

```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `stoull`

```
    }
    return std::stoull(create_ts_str);
}
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `string`

```
    NewCatalog *new_catalog = InfinityContext::instance().storage()->new_catalog();
    std::string block_lock_key = GetBlockTag("lock");
    Status s...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)


## T

### `TODO`

```
Status BlockMeta::RestoreSetFromSnapshot() {
    // TODO: need to fix this
    NewCatalog *new_catalog = InfinityContext::instance().storage()->new_ca...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `TableMeta`

```
        if (block_dir_ == nullptr) {
            TableMeta &table_meta = segment_meta_.table_meta();
            block_dir_ = std::make_shared<std::st...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `TempDir`

```
        auto version_file_worker = std::make_unique<VersionFileWorker>(std::make_shared<std::string>(InfinityContext::instance().config()->DataDir()),...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `TxnTimeStamp`

```

TxnTimeStamp BlockMeta::GetCreateTimestampFromKV() const {
    std::string block_key = KeyEncode::CatalogTableSegmentBlockKey(segment_meta_.table_met...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `table_id_str`

```
    std::string block_key = KeyEncode::CatalogTableSegmentBlockKey(segment_meta_.table_meta().db_id_str(),
                                           ...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `table_meta`

```
import :segment_meta;
import :table_meta;
import :new_catalog;
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `tag`

```

std::string BlockMeta::GetBlockTag(const std::string &tag) const {
    TableMeta &table_meta = segment_meta_.table_meta();
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `tbl_`

```
            block_dir_ = std::make_shared<std::string>(
                fmt::format("db_{}/tbl_{}/seg_{}/blk_{}", table_meta.db_id_str(), table_meta.t...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `tie`

```
    BufferObj *version_buffer;
    std::tie(version_buffer, status) = this->GetVersionBuffer();
    if (!status.ok()) {
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `tuple`

```

std::tuple<BufferObj *, Status> BlockMeta::GetVersionBuffer() {
    std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `type`

```
    block_column_info->column_id_ = column_id;
    block_column_info->data_type_ = column_def->type();
    block_column_info->filename_ = nullptr; // ...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)


## U

### `UninitSet`

```

Status BlockMeta::UninitSet(UsageFlag usage_flag) {
    if (usage_flag == UsageFlag::kOther) {
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `UsageFlag`

```

Status BlockMeta::UninitSet(UsageFlag usage_flag) {
    if (usage_flag == UsageFlag::kOther) {
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `usage_flag`

```

Status BlockMeta::UninitSet(UsageFlag usage_flag) {
    if (usage_flag == UsageFlag::kOther) {
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `VersionFileWorker`

```
    {
        auto version_file_worker = std::make_unique<VersionFileWorker>(std::make_shared<std::string>(InfinityContext::instance().config()->DataD...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `vector`

```

std::vector<std::string> BlockMeta::FilePaths() {
    std::vector<std::string> res;
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `version`

```
import :buffer_manager;
import :block_version;
import :version_file_worker;
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `version_buffer`

```
                                                                       buffer_mgr->persistence_manager());
        version_buffer_ = buffer_mgr->Alloc...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `version_buffer_`

```
                                                                       buffer_mgr->persistence_manager());
        version_buffer_ = buffer_mgr->Alloc...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `version_file_worker`

```
import :block_version;
import :version_file_worker;
import :buffer_handle;
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `version_filepath`

```
        }
        std::string version_filepath = InfinityContext::instance().config()->DataDir() + "/" + *block_dir_ + "/" + std::string(BlockVersion:...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `WHAT`

```
    // Get block dir
    // TODO: FIGURE OUT WHAT BlockDir do
    std::shared_ptr<std::string> block_dir_ptr;
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `without`

```

        // Get block directory without acquiring lock again (avoid recursive lock)
        if (block_dir_ == nullptr) {
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_meta_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
