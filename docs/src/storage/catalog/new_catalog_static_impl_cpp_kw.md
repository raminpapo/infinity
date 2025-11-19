# Keywords Index: new_catalog_static_impl.cpp

**Source:** `src/storage/catalog/new_catalog_static_impl.cpp`
**Total Keywords:** 475

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `AddBlockID`

```
//     {
//         Status status = segment_meta.AddBlockID(block_id);
//         if (!status.ok()) {
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `AddBlockID1`

```
    BlockID block_id;
    std::tie(block_id, status) = segment_meta.AddBlockID1(commit_ts);
    if (!status.ok()) {
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `AddBlockWithID`

```
Status NewCatalog::AddNewBlockWithID(SegmentMeta &segment_meta, TxnTimeStamp commit_ts, std::optional<BlockMeta> &block_meta, BlockID block_id) {
    ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `AddChunkIndexID1`

```
    {
        auto status = segment_index_meta.AddChunkIndexID1(chunk_id, new_txn);
        if (!status.ok()) {
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `AddFunction`

```

void NewCatalog::AddFunctionSet(NewCatalog *catalog, const std::shared_ptr<FunctionSet> &function_set) {
    std::string name = function_set->name();
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `AddFunctionSet`

```

void NewCatalog::AddFunctionSet(NewCatalog *catalog, const std::shared_ptr<FunctionSet> &function_set) {
    std::string name = function_set->name();
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `AddNewBlock`

```

// Status NewCatalog::AddNewBlock(SegmentMeta &segment_meta, BlockID block_id, std::optional<BlockMeta> &block_meta) {
//     {
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `AddNewBlock1`

```

Status NewCatalog::AddNewBlock1(SegmentMeta &segment_meta, TxnTimeStamp commit_ts, std::optional<BlockMeta> &block_meta) {
    Status status;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `AddNewBlockColumn`

```
//         [[maybe_unused]] std::optional<ColumnMeta> column_meta;
//         Status status = NewCatalog::AddNewBlockColumn(*block_meta, column_idx, c...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `AddNewBlockWithID`

```

Status NewCatalog::AddNewBlockWithID(SegmentMeta &segment_meta, TxnTimeStamp commit_ts, std::optional<BlockMeta> &block_meta, BlockID block_id) {
   ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `AddNewChunkIndex1`

```

Status NewCatalog::AddNewChunkIndex1(SegmentIndexMeta &segment_index_meta,
                                     NewTxn *new_txn,
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `AddNewDB`

```

Status NewCatalog::AddNewDB(NewTxn *txn,
                            const std::string &db_id_str,
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `AddNewSegmentIndex1`

```

Status NewCatalog::AddNewSegmentIndex1(TableIndexMeta &table_index_meta,
                                       NewTxn *new_txn,
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `AddNewSegmentWithID`

```
Status
NewCatalog::AddNewSegmentWithID(TableMeta &table_meta, TxnTimeStamp commit_ts, std::optional<SegmentMeta> &segment_meta, SegmentID segment_id) ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `AddNewTable`

```

Status NewCatalog::AddNewTable(DBMeta &db_meta,
                               const std::string &table_id_str,
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `AddNewTableIndex`

```

Status NewCatalog::AddNewTableIndex(TableMeta &table_meta,
                                    const std::string &index_id_str,
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `AddSegmentIndexID1`

```
                                       std::optional<SegmentIndexMeta> &segment_index_meta) {
    Status status = table_index_meta.AddSegmentIndexID1(...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `AddSegmentWithID`

```
NewCatalog::AddNewSegmentWithID(TableMeta &table_meta, TxnTimeStamp commit_ts, std::optional<SegmentMeta> &segment_meta, SegmentID segment_id) {
    S...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `AddSpecialFunction`

```

void NewCatalog::AddSpecialFunction(NewCatalog *catalog, const std::shared_ptr<SpecialFunction> &special_function) {
    std::string name = special_f...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `AppendToScalarFunctionSet`

```

void NewCatalog::AppendToScalarFunctionSet(NewCatalog *catalog, const std::shared_ptr<FunctionSet> &function_set) {
    std::string name = function_s...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `actual`

```
    if (block_id != block_info.block_id_) {
        UnrecoverableError(fmt::format("Block id mismatch, expect: {}, actual: {}", block_info.block_id_, ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `add`

```

// TODO: add next_chunk_id to this logic
Status NewCatalog::RestoreNewSegmentIndex1(TableIndexMeta &table_index_meta,
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `append`

```
    if (!catalog->function_sets_.contains(name)) {
        UnrecoverableError(fmt::format("Trying to append to non-existent function {} in catalog", n...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `auto`

```
        std::shared_lock<std::shared_mutex> lock(block_lock_->mtx_);
        const auto *block_version = reinterpret_cast<const BlockVersion *>(versio...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `Bitmask`

```

Status NewCatalog::SetBlockDeleteBitmask(BlockMeta &block_meta, TxnTimeStamp begin_ts, TxnTimeStamp commit_ts, Bitmask &bitmask) {
    NewTxnGetVisib...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `Block`

```

void NewTxnGetVisibleRangeState::Init(std::shared_ptr<BlockLock> block_lock,
                                      BufferHandle version_buffer_handle...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `BlockID`

```
    auto InitSegment = [&](SegmentMeta &segment_meta) {
        auto [block_ids, blocks_status] = segment_meta.GetBlockIDs1();
        if (!blocks_sta...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `BlockLock`

```

void NewTxnGetVisibleRangeState::Init(std::shared_ptr<BlockLock> block_lock,
                                      BufferHandle version_buffer_handle...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `BlockMeta`

```
    auto InitBlockColumn = [&](ColumnMeta &column_meta) { return column_meta.LoadSet(); };
    auto InitBlock = [&](BlockMeta &block_meta) {
        s...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `BlockOffset`

```

bool NewTxnGetVisibleRangeState::Next(BlockOffset block_offset_begin, std::pair<BlockOffset, BlockOffset> &visible_range) {
    if (end_) {
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `BlockVersion`

```
        std::shared_lock<std::shared_mutex> lock(block_lock_->mtx_);
        const auto *block_version = reinterpret_cast<const BlockVersion *>(versio...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `BufferHandle`

```
void NewTxnGetVisibleRangeState::Init(std::shared_ptr<BlockLock> block_lock,
                                      BufferHandle version_buffer_handle,...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `BufferObj`

```

    BufferObj *buffer_obj = nullptr;
    BufferObj *outline_buffer_obj = nullptr;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `base_name`

```
                                     size_t term_count,
                                     const std::string &base_name,
                           ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `base_name_`

```
    ChunkIndexMetaInfo chunk_info;
    chunk_info.base_name_ = base_name;
    chunk_info.base_row_id_ = base_row_id;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `base_row_id`

```
                                     ChunkID chunk_id,
                                     RowID base_row_id,
                                     si...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `base_row_id_`

```
    chunk_info.base_name_ = base_name;
    chunk_info.base_row_id_ = base_row_id;
    chunk_info.row_cnt_ = row_count;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `base_rowid_`

```
        chunk_meta_info.base_name_ = chunk_info.base_name_;
        chunk_meta_info.base_row_id_ = chunk_info.base_rowid_;
        chunk_meta_info.row...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `begin`

```
                                      BufferHandle version_buffer_handle,
                                      TxnTimeStamp begin_ts,
               ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `begin_ts`

```
                                      BufferHandle version_buffer_handle,
                                      TxnTimeStamp begin_ts,
               ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `begin_ts_`

```
    version_buffer_handle_ = std::move(version_buffer_handle);
    begin_ts_ = begin_ts;
    commit_ts_ = commit_ts;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `bitmask`

```

Status NewCatalog::SetBlockDeleteBitmask(BlockMeta &block_meta, TxnTimeStamp begin_ts, TxnTimeStamp commit_ts, Bitmask &bitmask) {
    NewTxnGetVisib...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `block`

```
import :new_catalog;
import :block_version;
import :infinity_exception;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `block_capacity`

```
        for (BlockOffset i = offset; i < range.first; ++i) {
            SegmentOffset off = block_meta.block_capacity() * block_meta.block_id() + i;
...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `block_id`

```
    auto InitSegment = [&](SegmentMeta &segment_meta) {
        auto [block_ids, blocks_status] = segment_meta.GetBlockIDs1();
        if (!blocks_sta...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `block_id_`

```
    for (const WalBlockInfo &block_info : segment_info.block_infos_) {
        BlockID block_id = block_info.block_id_;
        SegmentMeta segment_me...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `block_ids`

```
    auto InitSegment = [&](SegmentMeta &segment_meta) {
        auto [block_ids, blocks_status] = segment_meta.GetBlockIDs1();
        if (!blocks_sta...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `block_ids_ptr`

```
                                       std::shared_ptr<ColumnDef> column_def) {
    std::vector<BlockID> *block_ids_ptr = nullptr;
    Status status;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `block_info`

```
    }
    for (const WalBlockInfo &block_info : segment_info.block_infos_) {
        status = NewCatalog::LoadFlushedBlock1(segment_meta, block_info, ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `block_infos_`

```
    }
    for (const WalBlockInfo &block_info : segment_info.block_infos_) {
        status = NewCatalog::LoadFlushedBlock1(segment_meta, block_info, ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `block_lock`

```

void NewTxnGetVisibleRangeState::Init(std::shared_ptr<BlockLock> block_lock,
                                      BufferHandle version_buffer_handle...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `block_lock_`

```
                                      TxnTimeStamp commit_ts) {
    block_lock_ = std::move(block_lock);
    version_buffer_handle_ = std::move(versio...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;
import :column_meta;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `block_offset_begin`

```

bool NewTxnGetVisibleRangeState::Next(BlockOffset block_offset_begin, std::pair<BlockOffset, BlockOffset> &visible_range) {
    if (end_) {
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `block_offset_end`

```
        const auto *block_version = reinterpret_cast<const BlockVersion *>(version_buffer_handle_.GetData());
        block_offset_end_ = block_versio...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `block_offset_end_`

```
        const auto *block_version = reinterpret_cast<const BlockVersion *>(version_buffer_handle_.GetData());
        block_offset_end_ = block_versio...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `block_version`

```
import :new_catalog;
import :block_version;
import :infinity_exception;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `blocks_status`

```
    auto InitSegment = [&](SegmentMeta &segment_meta) {
        auto [block_ids, blocks_status] = segment_meta.GetBlockIDs1();
        if (!blocks_sta...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `bool`

```

bool NewTxnGetVisibleRangeState::Next(BlockOffset block_offset_begin, std::pair<BlockOffset, BlockOffset> &visible_range) {
    if (end_) {
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `break`

```
        if (block_version->CheckDelete(row_idx, begin_ts_)) {
            break;
        }
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `buffer_handle`

```
void NewTxnGetVisibleRangeState::Init(std::shared_ptr<BlockLock> block_lock,
                                      BufferHandle version_buffer_handle,...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `buffer_obj`

```

    BufferObj *buffer_obj = nullptr;
    BufferObj *outline_buffer_obj = nullptr;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `CatalogDbKey`

```

    std::string db_key = KeyEncode::CatalogDbKey(db_name, commit_ts);
    Status status = kv_instance->Put(db_key, db_id_str);
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `CatalogIndexKey`

```
    const std::string &index_name = *index_base->index_name_;
    std::string index_key = KeyEncode::CatalogIndexKey(table_meta.db_id_str(), table_met...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `CatalogMeta`

```
    std::vector<std::string> *db_names_ptr = nullptr;
    CatalogMeta catalog_meta(kv_instance, meta_cache);
    status = catalog_meta.GetDBIDs(db_id_...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `CatalogTableKey`

```
    const std::string &table_name = *table_def->table_name();
    std::string table_key = KeyEncode::CatalogTableKey(db_meta.db_id_str(), table_name, ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `CheckColumnIfIndexed`

```

Status NewCatalog::CheckColumnIfIndexed(TableMeta &table_meta, ColumnID column_id, bool &has_index) {
    std::vector<std::string> *index_id_strs_ptr...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `CheckDelete`

```
    std::shared_lock<std::shared_mutex> lock(block_lock_->mtx_);
    while (block_offset_begin < block_offset_end_ && block_version->CheckDelete(block...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `CheckSegmentRowsVisible`

```

Status NewCatalog::CheckSegmentRowsVisible(SegmentMeta &segment_meta, TxnTimeStamp begin_ts, TxnTimeStamp commit_ts, Bitmask &bitmask) {
    TxnTimeS...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `CheckTableIfDelete`

```

Status NewCatalog::CheckTableIfDelete(TableMeta &table_meta, TxnTimeStamp begin_ts, bool &has_delete) {
    Status status;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `ChunkID`

```

// std::string IndexFileName(ChunkID chunk_id) { return fmt::format("chunk_{}.idx", chunk_id); }

```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `ChunkIndexMeta`

```
    auto InitChunkIndex = [&](ChunkID chunk_id, SegmentIndexMeta &segment_index_meta) {
        ChunkIndexMeta chunk_index_meta(chunk_id, segment_inde...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `ChunkIndexMetaInfo`

```
                                     std::optional<ChunkIndexMeta> &chunk_index_meta) {
    ChunkIndexMetaInfo chunk_info;
    chunk_info.base_name_ =...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `CleanBlock`

```
        BlockMeta block_meta(block_id, segment_meta);
        status = NewCatalog::CleanBlock(block_meta, usage_flag);
        if (!status.ok()) {
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `CleanBlockColumn`

```
        ColumnMeta column_meta(column_def->id(), block_meta);
        status = NewCatalog::CleanBlockColumn(column_meta, column_def.get(), usage_flag)...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `CleanChunkIndex`

```
        ChunkIndexMeta chunk_index_meta(chunk_id, segment_index_meta);
        status = NewCatalog::CleanChunkIndex(chunk_index_meta, usage_flag);
   ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `CleanDB`

```

Status NewCatalog::CleanDB(DBMeta &db_meta, TxnTimeStamp begin_ts, UsageFlag usage_flag) {
    LOG_TRACE(fmt::format("CleanDB: cleaning db_id: {}", d...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `CleanSegment`

```
        SegmentMeta segment_meta(segment_id, table_meta);
        status = NewCatalog::CleanSegment(segment_meta, begin_ts, usage_flag);
        if (!...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `CleanSegmentIndex`

```
        SegmentIndexMeta segment_index_meta(segment_id, table_index_meta);
        status = NewCatalog::CleanSegmentIndex(segment_index_meta, usage_fl...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `CleanTable`

```
        TableMeta table_meta(db_meta.db_id_str(), table_id_str, table_name, db_meta.kv_instance(), begin_ts, MAX_TIMESTAMP, db_meta.meta_cache());
   ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `CleanTableIndex`

```
        TableIndexMeta table_index_meta(index_id_str, index_name_str, table_meta);
        status = NewCatalog::CleanTableIndex(table_index_meta, usag...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `ColumnDef`

```
    auto InitBlock = [&](BlockMeta &block_meta) {
        std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> column_defs_ptr;
        std::tie(c...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `ColumnID`

```

Status NewCatalog::CheckColumnIfIndexed(TableMeta &table_meta, ColumnID column_id, bool &has_index) {
    std::vector<std::string> *index_id_strs_ptr...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `ColumnMeta`

```

    auto InitBlockColumn = [&](ColumnMeta &column_meta) { return column_meta.LoadSet(); };
    auto InitBlock = [&](BlockMeta &block_meta) {
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `ColumnVector`

```

Status NewCatalog::GetColumnVector(ColumnMeta &column_meta,
                                   const std::shared_ptr<ColumnDef> &col_def,
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `ColumnVectorMode`

```
                                   size_t row_count,
                                   const ColumnVectorMode &tipe,
                                ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `ColumnVectorType`

```
    column_vector = ColumnVector(std::make_shared<DataType>(LogicalType::kBigInt));
    column_vector.Initialize(ColumnVectorType::kFlat, size);

```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `ConstraintType`

```
                                                          special_function->name(),
                                                          std::set...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `Create`

```
                               std::shared_ptr<TableMeta> &table_meta) {
    // Create table a key value pair
    KVInstance *kv_instance = db_meta.kv...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `cache`

```
import :special_function;
import :meta_cache;
import :utility;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `case`

```
std::shared_ptr<FunctionSet> NewCatalog::GetFunctionSetByName(NewCatalog *catalog, std::string function_name) {
    // Transfer the function to upper ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `catalog`

```

module infinity_core:new_catalog_static.impl;

```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `catalog_meta`

```
import :roaring_bitmap;
import :catalog_meta;
import :db_meta;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `checkpoint_ts`

```

Status NewCatalog::InitCatalog(MetaCache *meta_cache, KVInstance *kv_instance, TxnTimeStamp checkpoint_ts) {
    Status status;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `chunk_`

```
import :segment_index_meta;
import :chunk_index_meta;
import :mem_index;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `chunk_id`

```

// std::string IndexFileName(ChunkID chunk_id) { return fmt::format("chunk_{}.idx", chunk_id); }

```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `chunk_id_`

```

    if (std::find(chunk_ids_ptr->begin(), chunk_ids_ptr->end(), chunk_info.chunk_id_) == chunk_ids_ptr->end()) {
        status = segment_index_meta....
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `chunk_ids_ptr`

```

        auto [chunk_ids_ptr, chunk_status] = segment_index_meta.GetChunkIDs1();
        if (!chunk_status.ok()) {
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `chunk_index_meta`

```
import :segment_index_meta;
import :chunk_index_meta;
import :mem_index;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `chunk_info`

```
                                     std::optional<ChunkIndexMeta> &chunk_index_meta) {
    ChunkIndexMetaInfo chunk_info;
    chunk_info.base_name_ =...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `chunk_meta_info`

```
    ChunkIndexMeta chunk_index_meta(chunk_info.chunk_id_, segment_index_meta);
    ChunkIndexMetaInfo chunk_meta_info;
    {
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `chunk_status`

```

        auto [chunk_ids_ptr, chunk_status] = segment_index_meta.GetChunkIDs1();
        if (!chunk_status.ok()) {
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `cleaning`

```
Status NewCatalog::CleanDB(DBMeta &db_meta, TxnTimeStamp begin_ts, UsageFlag usage_flag) {
    LOG_TRACE(fmt::format("CleanDB: cleaning db_id: {}", db...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `col_def`

```
    for (size_t column_idx = 0; column_idx < column_defs_ptr->size(); ++column_idx) {
        std::shared_ptr<ColumnDef> &col_def = column_defs_ptr->a...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `column_def`

```
import data_type;
import column_def;
import row_id;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `column_def_ptr`

```
    if (column_def == nullptr) {
        for (const auto &column_def_ptr : *column_defs_ptr) {
            ColumnMeta column_meta(column_def_ptr->id()...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `column_defs_ptr`

```
    auto InitBlock = [&](BlockMeta &block_meta) {
        std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> column_defs_ptr;
        std::tie(c...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `column_id`

```
        }
        for (size_t column_idx = 0; column_idx < column_defs_ptr->size(); ++column_idx) {
            ColumnMeta column_meta(column_idx, blo...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `column_id1`

```
        }
        ColumnID column_id1 = 0;
        std::tie(column_id1, status) = table_meta.GetColumnIDByColumnName(index_base->column_name());
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `column_idx`

```
        }
        for (size_t column_idx = 0; column_idx < column_defs_ptr->size(); ++column_idx) {
            ColumnMeta column_meta(column_idx, blo...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `column_meta`

```
import :block_meta;
import :column_meta;
import :table_index_meta;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `column_name`

```
        ColumnID column_id1 = 0;
        std::tie(column_id1, status) = table_meta.GetColumnIDByColumnName(index_base->column_name());
        if (!st...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `column_num`

```
//     }
//     size_t column_num = 0;
//     {
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `column_type`

```
                                   ColumnVector &column_vector) {
    std::shared_ptr<DataType> column_type = col_def->type();

```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `column_vector`

```
import :kv_store;
import :column_vector;
import :wal_entry;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `commit_cnt`

```
    if (block_offset_begin == block_offset_end_) {
        auto [offset, commit_cnt] = block_version->GetCommitRowCount(commit_ts_);
        visible_r...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `commit_ts`

```
                                      TxnTimeStamp begin_ts,
                                      TxnTimeStamp commit_ts) {
    block_lock_ = std::mo...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `commit_ts_`

```
    begin_ts_ = begin_ts;
    commit_ts_ = commit_ts;
    {
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `const`

```
        std::shared_lock<std::shared_mutex> lock(block_lock_->mtx_);
        const auto *block_version = reinterpret_cast<const BlockVersion *>(versio...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `contains`

```

    if (!catalog->function_sets_.contains(function_name)) {
        Status status = Status::FunctionNotFound(function_name);
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `continue`

```
                    (mem_index->GetBaseMemIndex() == nullptr && mem_index->GetEMVBIndex() == nullptr)) {
                    continue;
               ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `cur_`

```
    }
    while (cur_ >= visible_range_.second) {
        // get next range (without delete) in [0, block_offset_end_) & commit_ts block
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)


## D

### `DBMeta`

```
    };
    auto InitTable = [&](const std::string &table_id_str, const std::string &table_name, DBMeta &db_meta) {
        TableMeta table_meta(db_met...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `DataType`

```
                                   ColumnVector &column_vector) {
    std::shared_ptr<DataType> column_type = col_def->type();

```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `data_access_state`

```
import :new_txn;
import :data_access_state;
import :roaring_bitmap;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `data_type`

```
import logical_type;
import data_type;
import column_def;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `db_comment`

```
                            const std::string &db_name,
                            const std::string *db_comment,
                            std::sh...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `db_count`

```

    size_t db_count = db_id_strs_ptr->size();
    for (size_t idx = 0; idx < db_count; ++idx) {
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `db_id`

```

    std::vector<std::string> *db_id_strs_ptr;
    std::vector<std::string> *db_names_ptr = nullptr;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `db_id_str`

```

    std::vector<std::string> *db_id_strs_ptr;
    std::vector<std::string> *db_names_ptr = nullptr;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `db_id_strs_ptr`

```

    std::vector<std::string> *db_id_strs_ptr;
    std::vector<std::string> *db_names_ptr = nullptr;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `db_key`

```

    std::string db_key = KeyEncode::CatalogDbKey(db_name, commit_ts);
    Status status = kv_instance->Put(db_key, db_id_str);
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `db_meta`

```
import :catalog_meta;
import :db_meta;
import :table_meta;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `db_name`

```
    std::vector<std::string> *db_id_strs_ptr;
    std::vector<std::string> *db_names_ptr = nullptr;
    CatalogMeta catalog_meta(kv_instance, meta_cac...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `db_names_ptr`

```
    std::vector<std::string> *db_id_strs_ptr;
    std::vector<std::string> *db_names_ptr = nullptr;
    CatalogMeta catalog_meta(kv_instance, meta_cac...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `default_values`

```
import :logger;
import :default_values;
import :new_txn;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `delete`

```
    while (cur_ >= visible_range_.second) {
        // get next range (without delete) in [0, block_offset_end_) & commit_ts block
        bool has_ne...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `duplicated`

```
    if (catalog->function_sets_.contains(name)) {
        UnrecoverableError(fmt::format("Trying to add duplicated function {} into catalog", name));
...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `dynamic_pointer_cast`

```
    }
    auto target_scalar_function_set = std::dynamic_pointer_cast<ScalarFunctionSet>(catalog->function_sets_[name]);
    if (!target_scalar_functi...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `else`

```
        file_paths.insert(file_paths.end(), std::make_move_iterator(paths.begin()), std::make_move_iterator(paths.end()));
    } else {
        Column...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `emplace`

```
    }
    segment_meta.emplace(segment_id, table_meta);
    return segment_meta->InitSet();
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `end`

```
        const auto *block_version = reinterpret_cast<const BlockVersion *>(version_buffer_handle_.GetData());
        block_offset_end_ = block_versio...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `end_`

```
        const auto *block_version = reinterpret_cast<const BlockVersion *>(version_buffer_handle_.GetData());
        block_offset_end_ = block_versio...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `existent`

```
    if (!catalog->function_sets_.contains(name)) {
        UnrecoverableError(fmt::format("Trying to append to non-existent function {} in catalog", n...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `expect`

```
    if (block_id != block_info.block_id_) {
        UnrecoverableError(fmt::format("Block id mismatch, expect: {}, actual: {}", block_info.block_id_, ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `extra_idx`

```
    }
    auto special_column_def = std::make_unique<ColumnDef>(special_function->extra_idx(),
                                                       ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)


## F

### `FilePaths`

```

Status NewCatalog::GetDBFilePaths(TxnTimeStamp begin_ts, TxnTimeStamp commit_ts, DBMeta &db_meta, std::vector<std::string> &file_paths) {
    std::ve...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `FunctionNotFound`

```
    if (!catalog->function_sets_.contains(function_name)) {
        Status status = Status::FunctionNotFound(function_name);
        RecoverableError(...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `FunctionSet`

```

std::shared_ptr<FunctionSet> NewCatalog::GetFunctionSetByName(NewCatalog *catalog, std::string function_name) {
    // Transfer the function to upper...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `false`

```
    if (end_) {
        return false;
    }
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `file_paths`

```

Status NewCatalog::GetDBFilePaths(TxnTimeStamp begin_ts, TxnTimeStamp commit_ts, DBMeta &db_meta, std::vector<std::string> &file_paths) {
    std::ve...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `find`

```

    if (std::find(chunk_ids_ptr->begin(), chunk_ids_ptr->end(), chunk_info.chunk_id_) == chunk_ids_ptr->end()) {
        status = segment_index_meta....
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `first`

```
        }
        cur_ = visible_range_.first;
    }
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `first_delete_ts`

```
        SegmentMeta segment_meta(segment_id, table_meta);
        TxnTimeStamp first_delete_ts = 0;
        status = segment_meta.GetFirstDeleteTS(fir...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `fmt`

```

// std::string IndexFileName(ChunkID chunk_id) { return fmt::format("chunk_{}.idx", chunk_id); }

```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `format`

```

// std::string IndexFileName(ChunkID chunk_id) { return fmt::format("chunk_{}.idx", chunk_id); }

```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `fulltext`

```
    if (usage_flag != UsageFlag::kTransform) {
        // Invalidate the fulltext index cache for this segment
        TableMeta &table_meta = segment...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `function`

```
import :mem_index;
import :scalar_function_set;
import :special_function;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `function_name`

```

std::shared_ptr<FunctionSet> NewCatalog::GetFunctionSetByName(NewCatalog *catalog, std::string function_name) {
    // Transfer the function to upper...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `function_set`

```
import :mem_index;
import :scalar_function_set;
import :special_function;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `function_sets_`

```

    if (!catalog->function_sets_.contains(function_name)) {
        Status status = Status::FunctionNotFound(function_name);
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)


## G

### `GetAllMemIndexes`

```

Status NewCatalog::GetAllMemIndexes(NewTxn *txn, std::vector<std::shared_ptr<MemIndex>> &mem_indexes, std::vector<MemIndexID> &mem_index_ids) {
    a...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `GetAllScalarFunctions`

```
    }
    for (const auto &function : source_function_set->GetAllScalarFunctions()) {
        target_scalar_function_set->AddFunction(function);
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `GetBaseMemIndex`

```
                if (mem_index == nullptr || mem_index->IsDumping() ||
                    (mem_index->GetBaseMemIndex() == nullptr && mem_index->GetEM...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `GetBlockColumnFilePaths`

```
            ColumnMeta column_meta(column_def_ptr->id(), block_meta);
            status = GetBlockColumnFilePaths(column_meta, file_paths);
         ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `GetBlockFilePaths`

```
        BlockMeta block_meta(block_id, segment_meta);
        status = GetBlockFilePaths(block_meta, file_paths, column_def);
        if (!status.ok()...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `GetBlockIDs1`

```
    auto InitSegment = [&](SegmentMeta &segment_meta) {
        auto [block_ids, blocks_status] = segment_meta.GetBlockIDs1();
        if (!blocks_sta...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `GetBlockLock`

```
    {
        status = block_meta.GetBlockLock(block_lock);
        if (!status.ok()) {
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `GetBlockVisibleRange`

```

Status NewCatalog::GetBlockVisibleRange(BlockMeta &block_meta, TxnTimeStamp begin_ts, TxnTimeStamp commit_ts, NewTxnGetVisibleRangeState &state) {
  ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `GetChunkIDs1`

```

        auto [chunk_ids_ptr, chunk_status] = segment_index_meta.GetChunkIDs1();
        if (!chunk_status.ok()) {
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `GetChunkIndexFilePaths`

```
        ChunkIndexMeta chunk_index_meta(chunk_id, segment_index_meta);
        status = GetChunkIndexFilePaths(chunk_index_meta, file_paths);
        ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `GetColumnBuffer`

```
    BufferObj *outline_buffer_obj = nullptr;
    Status status = column_meta.GetColumnBuffer(buffer_obj, outline_buffer_obj);
    if (!status.ok()) {
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `GetColumnDefs`

```
        std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> column_defs_ptr;
        std::tie(column_defs_ptr, status) = block_meta.segment_meta(...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `GetColumnFilePaths`

```

Status NewCatalog::GetColumnFilePaths(TxnTimeStamp begin_ts,
                                      TableMeta &table_meta,
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `GetColumnIDByColumnName`

```
        ColumnID column_id1 = 0;
        std::tie(column_id1, status) = table_meta.GetColumnIDByColumnName(index_base->column_name());
        if (!st...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `GetColumnVector`

```

Status NewCatalog::GetColumnVector(ColumnMeta &column_meta,
                                   const std::shared_ptr<ColumnDef> &col_def,
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `GetCommitRowCount`

```
    if (block_offset_begin == block_offset_end_) {
        auto [offset, commit_cnt] = block_version->GetCommitRowCount(commit_ts_);
        visible_r...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `GetCreateTS`

```

Status NewCatalog::GetCreateTSVector(BlockMeta &block_meta, size_t offset, size_t size, ColumnVector &column_vector) {
    column_vector = ColumnVect...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `GetCreateTSVector`

```

Status NewCatalog::GetCreateTSVector(BlockMeta &block_meta, size_t offset, size_t size, ColumnVector &column_vector) {
    column_vector = ColumnVect...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `GetDBFilePaths`

```

Status NewCatalog::GetDBFilePaths(TxnTimeStamp begin_ts, TxnTimeStamp commit_ts, DBMeta &db_meta, std::vector<std::string> &file_paths) {
    std::ve...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `GetDBIDs`

```
    CatalogMeta catalog_meta(kv_instance, meta_cache);
    status = catalog_meta.GetDBIDs(db_id_strs_ptr, &db_names_ptr);
    if (!status.ok()) {
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `GetData`

```
        std::shared_lock<std::shared_mutex> lock(block_lock_->mtx_);
        const auto *block_version = reinterpret_cast<const BlockVersion *>(versio...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `GetDeleteTS`

```

Status NewCatalog::GetDeleteTSVector(BlockMeta &block_meta, size_t offset, size_t size, ColumnVector &column_vector) {
    column_vector = ColumnVect...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `GetDeleteTSVector`

```

Status NewCatalog::GetDeleteTSVector(BlockMeta &block_meta, size_t offset, size_t size, ColumnVector &column_vector) {
    column_vector = ColumnVect...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `GetEMVBIndex`

```
                if (mem_index == nullptr || mem_index->IsDumping() ||
                    (mem_index->GetBaseMemIndex() == nullptr && mem_index->GetEM...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `GetFirstDeleteTS`

```
        TxnTimeStamp first_delete_ts = 0;
        status = segment_meta.GetFirstDeleteTS(first_delete_ts);
        if (!status.ok()) {
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `GetFunctionSetByName`

```

std::shared_ptr<FunctionSet> NewCatalog::GetFunctionSetByName(NewCatalog *catalog, std::string function_name) {
    // Transfer the function to upper...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `GetIndexBase`

```
        std::shared_ptr<IndexBase> index_base;
        std::tie(index_base, status) = table_index_meta.GetIndexBase();
        if (!status.ok()) {
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `GetIndexIDs`

```
        std::vector<std::string> *index_name_strs_ptr = nullptr;
        status = table_meta.GetIndexIDs(index_id_strs_ptr, &index_name_strs_ptr);
   ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `GetMemIndex`

```
                SegmentIndexMeta segment_index_meta(segment_id, table_index_meta);
                std::shared_ptr<MemIndex> mem_index = segment_index...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `GetRowCount`

```
        const auto *block_version = reinterpret_cast<const BlockVersion *>(version_buffer_handle_.GetData());
        block_offset_end_ = block_versio...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `GetSegmentFilePaths`

```
        SegmentMeta segment_meta(segment_id, table_meta);
        status = GetSegmentFilePaths(begin_ts, segment_meta, file_paths, column_def);
      ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `GetSegmentIDs1`

```
        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta.GetSegmentIDs1();
        if (!statu...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `GetSegmentIndexFilepaths`

```
        SegmentIndexMeta segment_index_meta(segment_id, table_index_meta);
        status = GetSegmentIndexFilepaths(segment_index_meta, file_paths);
...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `GetSegmentIndexIDs1`

```
        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_index_meta.GetSegmentIndexIDs1();
       ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `GetSpecialFunctionByNameNoExcept`

```

std::tuple<SpecialFunction *, Status> NewCatalog::GetSpecialFunctionByNameNoExcept(NewCatalog *catalog, std::string function_name) {
    ToLower(func...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `GetTableFilePaths`

```
        TableMeta table_meta(db_meta.db_id_str(), table_id_str, table_name, db_meta.kv_instance(), begin_ts, commit_ts, db_meta.meta_cache());
       ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `GetTableIDs`

```
        std::vector<std::string> *table_names_ptr = nullptr;
        status = db_meta.GetTableIDs(table_id_strs_ptr, &table_names_ptr);
        if (!s...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `GetTableIndexFilePaths`

```
        TableIndexMeta table_index_meta(index_id_str, index_name_str, table_meta);
        status = GetTableIndexFilePaths(table_index_meta, file_path...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `GetVersionBuffer`

```
Status NewCatalog::GetBlockVisibleRange(BlockMeta &block_meta, TxnTimeStamp begin_ts, TxnTimeStamp commit_ts, NewTxnGetVisibleRangeState &state) {
   ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `get`

```
    while (cur_ >= visible_range_.second) {
        // get next range (without delete) in [0, block_offset_end_) & commit_ts block
        bool has_ne...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)


## H

### `has_delete`

```

Status NewCatalog::CheckTableIfDelete(TableMeta &table_meta, TxnTimeStamp begin_ts, bool &has_delete) {
    Status status;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `has_index`

```

Status NewCatalog::CheckColumnIfIndexed(TableMeta &table_meta, ColumnID column_id, bool &has_index) {
    std::vector<std::string> *index_id_strs_ptr...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `has_next`

```
        // get next range (without delete) in [0, block_offset_end_) & commit_ts block
        bool has_next = visit_state_->Next(visible_range_.secon...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `IndexBase`

```
                                    TxnTimeStamp commit_ts,
                                    const std::shared_ptr<IndexBase> &index_base,
        ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `IndexFileName`

```

// std::string IndexFileName(ChunkID chunk_id) { return fmt::format("chunk_{}.idx", chunk_id); }

```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `IndexRecoverDB`

```
    };
    auto IndexRecoverDB = [&](DBMeta &db_meta) {
        std::vector<std::string> *table_id_strs_ptr = nullptr;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `IndexRecoverTable`

```
    }
    auto IndexRecoverTable = [&](TableMeta &table_meta) {
        std::vector<std::string> *index_id_strs_ptr = nullptr;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `Init`

```

void NewTxnGetVisibleRangeState::Init(std::shared_ptr<BlockLock> block_lock,
                                      BufferHandle version_buffer_handle...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `InitBlock`

```

    auto InitBlockColumn = [&](ColumnMeta &column_meta) { return column_meta.LoadSet(); };
    auto InitBlock = [&](BlockMeta &block_meta) {
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `InitBlockColumn`

```

    auto InitBlockColumn = [&](ColumnMeta &column_meta) { return column_meta.LoadSet(); };
    auto InitBlock = [&](BlockMeta &block_meta) {
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `InitCatalog`

```

Status NewCatalog::InitCatalog(MetaCache *meta_cache, KVInstance *kv_instance, TxnTimeStamp checkpoint_ts) {
    Status status;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `InitChunkIndex`

```
    };
    auto InitChunkIndex = [&](ChunkID chunk_id, SegmentIndexMeta &segment_index_meta) {
        ChunkIndexMeta chunk_index_meta(chunk_id, segme...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `InitDB`

```

    auto InitDB = [&](const std::string &db_id_str, const std::string &db_name) {
        DBMeta db_meta(db_id_str, db_name, kv_instance, meta_cache)...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `InitSegment`

```
    };
    auto InitSegment = [&](SegmentMeta &segment_meta) {
        auto [block_ids, blocks_status] = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `InitSegmentIndex`

```
    };
    auto InitSegmentIndex = [&](SegmentID segment_id, TableIndexMeta &table_index_meta) {
        SegmentIndexMeta segment_index_meta(segment_i...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `InitSet`

```
    db_meta = std::make_shared<DBMeta>(db_id_str, db_name, txn);
    status = db_meta->InitSet(db_comment);
    if (!status.ok()) {
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `InitSet1`

```
    table_index_meta_ptr = std::make_shared<TableIndexMeta>(index_id_str, index_name, table_meta);
    status = table_index_meta_ptr->InitSet1(index_b...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `InitTable`

```
    };
    auto InitTableIndex = [&](const std::string &index_id_str, const std::string &index_name_str, TableMeta &table_meta) {
        TableIndexMe...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `InitTableIndex`

```
    };
    auto InitTableIndex = [&](const std::string &index_id_str, const std::string &index_name_str, TableMeta &table_meta) {
        TableIndexMe...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `Initialize`

```
    column_vector = ColumnVector(column_type);
    column_vector.Initialize(buffer_obj, outline_buffer_obj, row_count, tipe);
    return Status::OK();
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `Invalidate`

```
    if (usage_flag != UsageFlag::kTransform) {
        // Invalidate the fulltext index cache for this segment
        TableMeta &table_meta = segment...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `InvalidateFtIndexCache`

```
        TableMeta &table_meta = segment_index_meta.table_index_meta().table_meta();
        Status status = table_meta.InvalidateFtIndexCache();
     ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `IsDumping`

```
                std::shared_ptr<MemIndex> mem_index = segment_index_meta.GetMemIndex();
                if (mem_index == nullptr || mem_index->IsDumpi...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `idx`

```

// std::string IndexFileName(ChunkID chunk_id) { return fmt::format("chunk_{}.idx", chunk_id); }

```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `import`

```

import :new_catalog;
import :block_version;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `index`

```
import :column_meta;
import :table_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `index_base`

```
                                    TxnTimeStamp commit_ts,
                                    const std::shared_ptr<IndexBase> &index_base,
        ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `index_count`

```
        }
        size_t index_count = index_id_strs_ptr->size();
        for (size_t idx = 0; idx < index_count; ++idx) {
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `index_id`

```
    };
    auto InitTableIndex = [&](const std::string &index_id_str, const std::string &index_name_str, TableMeta &table_meta) {
        TableIndexMe...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `index_id_str`

```
    };
    auto InitTableIndex = [&](const std::string &index_id_str, const std::string &index_name_str, TableMeta &table_meta) {
        TableIndexMe...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `index_id_strs_ptr`

```

        std::vector<std::string> *index_id_strs_ptr = nullptr;
        std::vector<std::string> *index_name_strs_ptr = nullptr;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `index_key`

```
    const std::string &index_name = *index_base->index_name_;
    std::string index_key = KeyEncode::CatalogIndexKey(table_meta.db_id_str(), table_met...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `index_name`

```
    };
    auto InitTableIndex = [&](const std::string &index_id_str, const std::string &index_name_str, TableMeta &table_meta) {
        TableIndexMe...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `index_name_`

```
    };
    auto InitTableIndex = [&](const std::string &index_id_str, const std::string &index_name_str, TableMeta &table_meta) {
        TableIndexMe...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `index_name_str`

```
    };
    auto InitTableIndex = [&](const std::string &index_id_str, const std::string &index_name_str, TableMeta &table_meta) {
        TableIndexMe...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `index_name_strs_ptr`

```
        std::vector<std::string> *index_id_strs_ptr = nullptr;
        std::vector<std::string> *index_name_strs_ptr = nullptr;
        status = table...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `index_names_ptr`

```
        std::vector<std::string> *index_id_strs_ptr = nullptr;
        std::vector<std::string> *index_names_ptr = nullptr;
        Status status = ta...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `index_segment_ids_ptr`

```
        [&](TableIndexMeta &table_index_meta, const std::string &db_name, const std::string &table_name, const std::string &index_name) {
            ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `index_size`

```
                                     const std::string &base_name,
                                     size_t index_size,
                           ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `index_size_`

```
    chunk_info.term_cnt_ = term_count;
    chunk_info.index_size_ = index_size;
    {
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:new_catalog_static.impl;

```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `infinity_context`

```
import :wal_entry;
import :infinity_context;
import :logger;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:new_catalog_static.impl;

```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `infinity_exception`

```
import :block_version;
import :infinity_exception;
import :table_def;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `insert`

```
        std::vector<std::string> paths = block_meta.FilePaths();
        file_paths.insert(file_paths.end(), std::make_move_iterator(paths.begin()), s...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `into`

```
    if (catalog->function_sets_.contains(name)) {
        UnrecoverableError(fmt::format("Trying to add duplicated function {} into catalog", name));
...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `is_link_files`

```
                                         std::optional<ChunkIndexMeta> &chunk_index_meta,
                                         bool is_link_files)...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `KVInstance`

```

Status NewCatalog::InitCatalog(MetaCache *meta_cache, KVInstance *kv_instance, TxnTimeStamp checkpoint_ts) {
    Status status;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `KeyEncode`

```

    std::string db_key = KeyEncode::CatalogDbKey(db_name, commit_ts);
    Status status = kv_instance->Put(db_key, db_id_str);
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `key`

```

    std::string db_key = KeyEncode::CatalogDbKey(db_name, commit_ts);
    Status status = kv_instance->Put(db_key, db_id_str);
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `kv_code`

```
import :table_def;
import :kv_code;
import :kv_store;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `kv_instance`

```

Status NewCatalog::InitCatalog(MetaCache *meta_cache, KVInstance *kv_instance, TxnTimeStamp checkpoint_ts) {
    Status status;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `kv_store`

```
import :kv_code;
import :kv_store;
import :column_vector;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `LOG_TRACE`

```
Status NewCatalog::CleanDB(DBMeta &db_meta, TxnTimeStamp begin_ts, UsageFlag usage_flag) {
    LOG_TRACE(fmt::format("CleanDB: cleaning db_id: {}", db...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `Load`

```

    auto InitBlockColumn = [&](ColumnMeta &column_meta) { return column_meta.LoadSet(); };
    auto InitBlock = [&](BlockMeta &block_meta) {
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `LoadFlushedBlock1`

```
    for (const WalBlockInfo &block_info : segment_info.block_infos_) {
        status = NewCatalog::LoadFlushedBlock1(segment_meta, block_info, checkp...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `LoadFlushedChunkIndex1`

```

Status NewCatalog::LoadFlushedChunkIndex1(SegmentIndexMeta &segment_index_meta, const WalChunkIndexInfo &chunk_info, NewTxn *new_txn) {
    Status st...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `LoadFlushedSegment2`

```

Status NewCatalog::LoadFlushedSegment2(TableMeta &table_meta, const WalSegmentInfo &segment_info, TxnTimeStamp checkpoint_ts) {
    Status status = t...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `LoadImportedOrCompactedSegment`

```

Status NewCatalog::LoadImportedOrCompactedSegment(TableMeta &table_meta, const WalSegmentInfo &segment_info, TxnTimeStamp commit_ts) {
    for (const...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `LoadSet`

```

    auto InitBlockColumn = [&](ColumnMeta &column_meta) { return column_meta.LoadSet(); };
    auto InitBlock = [&](BlockMeta &block_meta) {
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `LogicalType`

```
Status NewCatalog::GetCreateTSVector(BlockMeta &block_meta, size_t offset, size_t size, ColumnVector &column_vector) {
    column_vector = ColumnVecto...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `lock`

```
import :new_catalog;
import :block_version;
import :infinity_exception;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `logger`

```
import :infinity_context;
import :logger;
import :default_values;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `logic`

```

import logical_type;
import data_type;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import data_type;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)


## M

### `MAX_TIMESTAMP`

```
    auto InitTable = [&](const std::string &table_id_str, const std::string &table_name, DBMeta &db_meta) {
        TableMeta table_meta(db_meta.db_id...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `MemIndex`

```

Status NewCatalog::MemIndexRecover(NewTxn *txn) {
    Status status;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `MemIndexID`

```

Status NewCatalog::GetAllMemIndexes(NewTxn *txn, std::vector<std::shared_ptr<MemIndex>> &mem_indexes, std::vector<MemIndexID> &mem_index_ids) {
    a...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `MemIndexRecover`

```

Status NewCatalog::MemIndexRecover(NewTxn *txn) {
    Status status;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `MetaCache`

```

Status NewCatalog::InitCatalog(MetaCache *meta_cache, KVInstance *kv_instance, TxnTimeStamp checkpoint_ts) {
    Status status;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `make_move_iterator`

```
        std::vector<std::string> paths = block_meta.FilePaths();
        file_paths.insert(file_paths.end(), std::make_move_iterator(paths.begin()), s...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `make_shared`

```

    db_meta = std::make_shared<DBMeta>(db_id_str, db_name, txn);
    status = db_meta->InitSet(db_comment);
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `make_unique`

```
    }
    auto special_column_def = std::make_unique<ColumnDef>(special_function->extra_idx(),
                                                       ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `maybe_unused`

```
//     for (size_t column_idx = 0; column_idx < column_num; ++column_idx) {
//         [[maybe_unused]] std::optional<ColumnMeta> column_meta;
//     ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `mem_index`

```
import :chunk_index_meta;
import :mem_index;
import :scalar_function_set;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `mem_index_ids`

```

Status NewCatalog::GetAllMemIndexes(NewTxn *txn, std::vector<std::shared_ptr<MemIndex>> &mem_indexes, std::vector<MemIndexID> &mem_index_ids) {
    a...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `mem_indexes`

```

Status NewCatalog::GetAllMemIndexes(NewTxn *txn, std::vector<std::shared_ptr<MemIndex>> &mem_indexes, std::vector<MemIndexID> &mem_index_ids) {
    a...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `meta_cache`

```
import :special_function;
import :meta_cache;
import :utility;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `mismatch`

```
    if (block_id != block_info.block_id_) {
        UnrecoverableError(fmt::format("Block id mismatch, expect: {}, actual: {}", block_info.block_id_, ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `module`

```

module infinity_core:new_catalog_static.impl;

```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `move`

```
                                      TxnTimeStamp commit_ts) {
    block_lock_ = std::move(block_lock);
    version_buffer_handle_ = std::move(versio...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `mtx_`

```
    {
        std::shared_lock<std::shared_mutex> lock(block_lock_->mtx_);
        const auto *block_version = reinterpret_cast<const BlockVersion *>(...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)


## N

### `NewCatalog`

```

Status NewCatalog::InitCatalog(MetaCache *meta_cache, KVInstance *kv_instance, TxnTimeStamp checkpoint_ts) {
    Status status;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `NewTxn`

```

void NewTxnGetVisibleRangeState::Init(std::shared_ptr<BlockLock> block_lock,
                                      BufferHandle version_buffer_handle...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `NewTxnBlockVisitor`

```

std::optional<BlockOffset> NewTxnBlockVisitor::Next() {
    if (end_) {
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `NewTxnGetVisibleRangeState`

```

void NewTxnGetVisibleRangeState::Init(std::shared_ptr<BlockLock> block_lock,
                                      BufferHandle version_buffer_handle...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `Next`

```

bool NewTxnGetVisibleRangeState::Next(BlockOffset block_offset_begin, std::pair<BlockOffset, BlockOffset> &visible_range) {
    if (end_) {
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `new_catalog`

```

module infinity_core:new_catalog_static.impl;

```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `new_catalog_static`

```

module infinity_core:new_catalog_static.impl;

```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `new_txn`

```
import :default_values;
import :new_txn;
import :data_access_state;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `next`

```
    while (cur_ >= visible_range_.second) {
        // get next range (without delete) in [0, block_offset_end_) & commit_ts block
        bool has_ne...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `next_chunk_id`

```

// TODO: add next_chunk_id to this logic
Status NewCatalog::RestoreNewSegmentIndex1(TableIndexMeta &table_index_meta,
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `non`

```
    if (!catalog->function_sets_.contains(name)) {
        UnrecoverableError(fmt::format("Trying to append to non-existent function {} in catalog", n...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `nullopt`

```
    if (end_) {
        return std::nullopt;
    }
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `nullptr`

```
    std::vector<std::string> *db_id_strs_ptr;
    std::vector<std::string> *db_names_ptr = nullptr;
    CatalogMeta catalog_meta(kv_instance, meta_cac...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `off`

```
        const auto *block_version = reinterpret_cast<const BlockVersion *>(version_buffer_handle_.GetData());
        block_offset_end_ = block_versio...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `offset`

```
        const auto *block_version = reinterpret_cast<const BlockVersion *>(version_buffer_handle_.GetData());
        block_offset_end_ = block_versio...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `optional`

```

std::optional<BlockOffset> NewTxnBlockVisitor::Next() {
    if (end_) {
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `outline_buffer_obj`

```
    BufferObj *buffer_obj = nullptr;
    BufferObj *outline_buffer_obj = nullptr;
    Status status = column_meta.GetColumnBuffer(buffer_obj, outline_...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)


## P

### `Put`

```
    std::string db_key = KeyEncode::CatalogDbKey(db_name, commit_ts);
    Status status = kv_instance->Put(db_key, db_id_str);
    if (!status.ok()) {
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `pair`

```

bool NewTxnGetVisibleRangeState::Next(BlockOffset block_offset_begin, std::pair<BlockOffset, BlockOffset> &visible_range) {
    if (end_) {
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `paths`

```

Status NewCatalog::GetDBFilePaths(TxnTimeStamp begin_ts, TxnTimeStamp commit_ts, DBMeta &db_meta, std::vector<std::string> &file_paths) {
    std::ve...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `push_back`

```
                }
                mem_indexes.push_back(mem_index);
                mem_index_ids.push_back(MemIndexID{db_name, table_name, index_name...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)


## R

### `RecoverMemIndex`

```
            TableIndexMeta table_index_meta(index_id_str, index_name_str, table_meta);
            status = txn->RecoverMemIndex(table_index_meta);
  ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `RecoverableError`

```
        Status status = Status::FunctionNotFound(function_name);
        RecoverableError(status);
    }
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `RestoreNewChunkIndex1`

```

Status NewCatalog::RestoreNewChunkIndex1(SegmentIndexMeta &segment_index_meta,
                                         NewTxn *new_txn,
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `RestoreNewSegmentIndex1`

```
// TODO: add next_chunk_id to this logic
Status NewCatalog::RestoreNewSegmentIndex1(TableIndexMeta &table_index_meta,
                                ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `RestoreSet`

```
                          block_meta.block_id()));
    block_meta.RestoreSet();
    Status status;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `RestoreSetFromSnapshot`

```
        chunk_index_meta.emplace(chunk_id, segment_index_meta);
        Status status = chunk_index_meta->RestoreSetFromSnapshot(chunk_info);
        ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `RowID`

```
                                     ChunkID chunk_id,
                                     RowID base_row_id,
                                     si...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `range`

```

bool NewTxnGetVisibleRangeState::Next(BlockOffset block_offset_begin, std::pair<BlockOffset, BlockOffset> &visible_range) {
    if (end_) {
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `reinterpret_cast`

```
        std::shared_lock<std::shared_mutex> lock(block_lock_->mtx_);
        const auto *block_version = reinterpret_cast<const BlockVersion *>(versio...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `return`

```

// std::string IndexFileName(ChunkID chunk_id) { return fmt::format("chunk_{}.idx", chunk_id); }

```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `roaring_bitmap`

```
import :data_access_state;
import :roaring_bitmap;
import :catalog_meta;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `row_cnt_`

```
    chunk_info.base_row_id_ = base_row_id;
    chunk_info.row_cnt_ = row_count;
    chunk_info.term_cnt_ = term_count;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `row_count`

```
                                     RowID base_row_id,
                                     size_t row_count,
                                     si...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `row_count_`

```
        chunk_meta_info.base_row_id_ = chunk_info.base_rowid_;
        chunk_meta_info.row_cnt_ = chunk_info.row_count_;
        chunk_meta_info.term_...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `row_id`

```
import column_def;
import row_id;

```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `row_idx`

```
    }
    BlockOffset row_idx;
    for (row_idx = block_offset_begin; row_idx < block_offset_end_; ++row_idx) {
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)


## S

### `ScalarFunctionSet`

```

void NewCatalog::AppendToScalarFunctionSet(NewCatalog *catalog, const std::shared_ptr<FunctionSet> &function_set) {
    std::string name = function_s...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `SegmentID`

```
    };
    auto InitSegmentIndex = [&](SegmentID segment_id, TableIndexMeta &table_index_meta) {
        SegmentIndexMeta segment_index_meta(segment_i...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `SegmentIndexMeta`

```
    };
    auto InitChunkIndex = [&](ChunkID chunk_id, SegmentIndexMeta &segment_index_meta) {
        ChunkIndexMeta chunk_index_meta(chunk_id, segme...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `SegmentMeta`

```
    };
    auto InitSegment = [&](SegmentMeta &segment_meta) {
        auto [block_ids, blocks_status] = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `SegmentOffset`

```
        for (BlockOffset i = offset; i < range.first; ++i) {
            SegmentOffset off = block_meta.block_capacity() * block_meta.block_id() + i;
...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `SetBlockDeleteBitmask`

```

Status NewCatalog::SetBlockDeleteBitmask(BlockMeta &block_meta, TxnTimeStamp begin_ts, TxnTimeStamp commit_ts, Bitmask &bitmask) {
    NewTxnGetVisib...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `SetChunkInfo`

```
    }
    status = chunk_index_meta.SetChunkInfo(chunk_meta_info);
    if (!status.ok()) {
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `SetFalse`

```
            SegmentOffset off = block_meta.block_capacity() * block_meta.block_id() + i;
            bitmask.SetFalse(off);
        }
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `SpecialFunction`

```

void NewCatalog::AddSpecialFunction(NewCatalog *catalog, const std::shared_ptr<SpecialFunction> &special_function) {
    std::string name = special_f...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `SpecialFunctionNotFound`

```
    if (!catalog->special_functions_.contains(function_name)) {
        return {nullptr, Status::SpecialFunctionNotFound()};
    }
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `SpecialType`

```
    switch (special_function->special_type()) {
        case SpecialType::kRowID:
        case SpecialType::kDistance:
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `Status`

```

Status NewCatalog::InitCatalog(MetaCache *meta_cache, KVInstance *kv_instance, TxnTimeStamp checkpoint_ts) {
    Status status;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `scalar`

```
import :mem_index;
import :scalar_function_set;
import :special_function;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `scalar_function_set`

```
import :mem_index;
import :scalar_function_set;
import :special_function;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `second`

```
    }
    while (cur_ >= visible_range_.second) {
        // get next range (without delete) in [0, block_offset_end_) & commit_ts block
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `segment`

```
import :table_meta;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `segment_id`

```
    };
    auto InitSegmentIndex = [&](SegmentID segment_id, TableIndexMeta &table_index_meta) {
        SegmentIndexMeta segment_index_meta(segment_i...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `segment_id_`

```
Status NewCatalog::LoadFlushedSegment2(TableMeta &table_meta, const WalSegmentInfo &segment_info, TxnTimeStamp checkpoint_ts) {
    Status status = ta...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `segment_ids_ptr`

```

        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_index_meta.GetSegmentIndexIDs1();
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `segment_index_meta`

```
import :table_index_meta;
import :segment_index_meta;
import :chunk_index_meta;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `segment_info`

```

Status NewCatalog::LoadFlushedSegment2(TableMeta &table_meta, const WalSegmentInfo &segment_info, TxnTimeStamp checkpoint_ts) {
    Status status = t...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `segment_meta`

```
import :table_meta;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `set`

```
import :mem_index;
import :scalar_function_set;
import :special_function;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `shared_lock`

```
    {
        std::shared_lock<std::shared_mutex> lock(block_lock_->mtx_);
        const auto *block_version = reinterpret_cast<const BlockVersion *>(...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `shared_mutex`

```
    {
        std::shared_lock<std::shared_mutex> lock(block_lock_->mtx_);
        const auto *block_version = reinterpret_cast<const BlockVersion *>(...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `shared_ptr`

```

void NewTxnGetVisibleRangeState::Init(std::shared_ptr<BlockLock> block_lock,
                                      BufferHandle version_buffer_handle...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `size`

```
        }
        for (size_t column_idx = 0; column_idx < column_defs_ptr->size(); ++column_idx) {
            ColumnMeta column_meta(column_idx, blo...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `size_t`

```
        }
        for (size_t column_idx = 0; column_idx < column_defs_ptr->size(); ++column_idx) {
            ColumnMeta column_meta(column_idx, blo...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `source_function_set`

```
    }
    auto source_function_set = std::dynamic_pointer_cast<ScalarFunctionSet>(function_set);
    if (!source_function_set) {
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `special`

```
import :scalar_function_set;
import :special_function;
import :meta_cache;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `special_column_def`

```
    }
    auto special_column_def = std::make_unique<ColumnDef>(special_function->extra_idx(),
                                                       ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `special_columns_`

```
                                                          std::set<ConstraintType>());
    catalog->special_columns_.emplace(name, std::move(special_c...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `special_function`

```
import :scalar_function_set;
import :special_function;
import :meta_cache;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `special_functions_`

```
    ToLower(name);
    if (catalog->special_functions_.contains(name)) {
        UnrecoverableError(fmt::format("Trying to add duplicated special func...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `special_type`

```
    catalog->special_functions_.emplace(name, special_function);
    switch (special_function->special_type()) {
        case SpecialType::kRowID:
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `state`

```
import :new_txn;
import :data_access_state;
import :roaring_bitmap;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `status`

```
Status NewCatalog::InitCatalog(MetaCache *meta_cache, KVInstance *kv_instance, TxnTimeStamp checkpoint_ts) {
    Status status;

```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `string`

```

// std::string IndexFileName(ChunkID chunk_id) { return fmt::format("chunk_{}.idx", chunk_id); }

```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `switch`

```
    catalog->special_functions_.emplace(name, special_function);
    switch (special_function->special_type()) {
        case SpecialType::kRowID:
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)


## T

### `TODO`

```

// TODO: add next_chunk_id to this logic
Status NewCatalog::RestoreNewSegmentIndex1(TableIndexMeta &table_index_meta,
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `TableDef`

```
                               TxnTimeStamp commit_ts,
                               const std::shared_ptr<TableDef> &table_def,
                    ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `TableIndexMeta`

```
    };
    auto InitSegmentIndex = [&](SegmentID segment_id, TableIndexMeta &table_index_meta) {
        SegmentIndexMeta segment_index_meta(segment_i...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `TableMeta`

```
    };
    auto InitTableIndex = [&](const std::string &index_id_str, const std::string &index_name_str, TableMeta &table_meta) {
        TableIndexMe...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `ToLower`

```
    // Transfer the function to upper case.
    ToLower(function_name);

```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `Transfer`

```
std::shared_ptr<FunctionSet> NewCatalog::GetFunctionSetByName(NewCatalog *catalog, std::string function_name) {
    // Transfer the function to upper ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `TraverseDB`

```
    };
    auto TraverseDB = [&](DBMeta &db_meta, const std::string &db_name) {
        std::vector<std::string> *table_id_strs_ptr = nullptr;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `TraverseTable`

```
Status NewCatalog::GetAllMemIndexes(NewTxn *txn, std::vector<std::shared_ptr<MemIndex>> &mem_indexes, std::vector<MemIndexID> &mem_index_ids) {
    au...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `TraverseTableIndex`

```
Status NewCatalog::GetAllMemIndexes(NewTxn *txn, std::vector<std::shared_ptr<MemIndex>> &mem_indexes, std::vector<MemIndexID> &mem_index_ids) {
    au...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `Trying`

```
    if (catalog->function_sets_.contains(name)) {
        UnrecoverableError(fmt::format("Trying to add duplicated function {} into catalog", name));
...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `TxnTimeStamp`

```
                                      BufferHandle version_buffer_handle,
                                      TxnTimeStamp begin_ts,
               ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `table`

```
import :infinity_exception;
import :table_def;
import :kv_code;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `table_count`

```
        }
        size_t table_count = table_id_strs_ptr->size();
        for (size_t idx = 0; idx < table_count; ++idx) {
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `table_def`

```
import :infinity_exception;
import :table_def;
import :kv_code;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `table_id`

```
    };
    auto InitTable = [&](const std::string &table_id_str, const std::string &table_name, DBMeta &db_meta) {
        TableMeta table_meta(db_met...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `table_id_str`

```
    };
    auto InitTable = [&](const std::string &table_id_str, const std::string &table_name, DBMeta &db_meta) {
        TableMeta table_meta(db_met...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `table_id_strs_ptr`

```

        std::vector<std::string> *table_id_strs_ptr = nullptr;
        std::vector<std::string> *table_names_ptr = nullptr;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `table_index_meta`

```
import :column_meta;
import :table_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `table_index_meta_ptr`

```
                                    const std::shared_ptr<IndexBase> &index_base,
                                    std::shared_ptr<TableIndexMeta> ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `table_key`

```
    const std::string &table_name = *table_def->table_name();
    std::string table_key = KeyEncode::CatalogTableKey(db_meta.db_id_str(), table_name, ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `table_meta`

```
import :db_meta;
import :table_meta;
import :segment_meta;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `table_name`

```
    };
    auto InitTable = [&](const std::string &table_id_str, const std::string &table_name, DBMeta &db_meta) {
        TableMeta table_meta(db_met...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `table_names_ptr`

```
        std::vector<std::string> *table_id_strs_ptr = nullptr;
        std::vector<std::string> *table_names_ptr = nullptr;
        status = db_meta.G...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `target_scalar_function_set`

```
    }
    auto target_scalar_function_set = std::dynamic_pointer_cast<ScalarFunctionSet>(catalog->function_sets_[name]);
    if (!target_scalar_functi...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `term_cnt_`

```
    chunk_info.row_cnt_ = row_count;
    chunk_info.term_cnt_ = term_count;
    chunk_info.index_size_ = index_size;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `term_count`

```
                                     size_t row_count,
                                     size_t term_count,
                                     co...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `term_count_`

```
        chunk_meta_info.row_cnt_ = chunk_info.row_count_;
        chunk_meta_info.term_cnt_ = chunk_info.term_count_;
        chunk_meta_info.index_si...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `tie`

```
        std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> column_defs_ptr;
        std::tie(column_defs_ptr, status) = block_meta.segment_meta(...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `tipe`

```
                                   size_t row_count,
                                   const ColumnVectorMode &tipe,
                                ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `to`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `true`

```
        visible_range = {offset, offset + commit_cnt};
        end_ = true;
        return commit_cnt;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `tuple`

```

std::tuple<SpecialFunction *, Status> NewCatalog::GetSpecialFunctionByNameNoExcept(NewCatalog *catalog, std::string function_name) {
    ToLower(func...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `txn`

```
import :default_values;
import :new_txn;
import :data_access_state;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `type`

```

import logical_type;
import data_type;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)


## U

### `UninitSet`

```

    status = db_meta.UninitSet(usage_flag);
    if (!status.ok()) {
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `UninitSet1`

```

    status = table_index_meta.UninitSet1(usage_flag);
    if (!status.ok()) {
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (block_id != block_info.block_id_) {
        UnrecoverableError(fmt::format("Block id mismatch, expect: {}, actual: {}", block_info.block_id_, ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `UsageFlag`

```

Status NewCatalog::CleanDB(DBMeta &db_meta, TxnTimeStamp begin_ts, UsageFlag usage_flag) {
    LOG_TRACE(fmt::format("CleanDB: cleaning db_id: {}", d...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `upper`

```
std::shared_ptr<FunctionSet> NewCatalog::GetFunctionSetByName(NewCatalog *catalog, std::string function_name) {
    // Transfer the function to upper ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `usage_flag`

```

Status NewCatalog::CleanDB(DBMeta &db_meta, TxnTimeStamp begin_ts, UsageFlag usage_flag) {
    LOG_TRACE(fmt::format("CleanDB: cleaning db_id: {}", d...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `utility`

```
import :meta_cache;
import :utility;

```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `value`

```
import :logger;
import :default_values;
import :new_txn;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `vector`

```
import :kv_store;
import :column_vector;
import :wal_entry;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `version_buffer`

```
void NewTxnGetVisibleRangeState::Init(std::shared_ptr<BlockLock> block_lock,
                                      BufferHandle version_buffer_handle,...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `version_buffer_handle`

```
void NewTxnGetVisibleRangeState::Init(std::shared_ptr<BlockLock> block_lock,
                                      BufferHandle version_buffer_handle,...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `version_buffer_handle_`

```
    block_lock_ = std::move(block_lock);
    version_buffer_handle_ = std::move(version_buffer_handle);
    begin_ts_ = begin_ts;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `visible_range`

```

bool NewTxnGetVisibleRangeState::Next(BlockOffset block_offset_begin, std::pair<BlockOffset, BlockOffset> &visible_range) {
    if (end_) {
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `visible_range_`

```
    }
    while (cur_ >= visible_range_.second) {
        // get next range (without delete) in [0, block_offset_end_) & commit_ts block
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `visit_state_`

```
        // get next range (without delete) in [0, block_offset_end_) & commit_ts block
        bool has_next = visit_state_->Next(visible_range_.secon...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `void`

```

void NewTxnGetVisibleRangeState::Init(std::shared_ptr<BlockLock> block_lock,
                                      BufferHandle version_buffer_handle...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `WalBlockInfo`

```
    }
    for (const WalBlockInfo &block_info : segment_info.block_infos_) {
        status = NewCatalog::LoadFlushedBlock1(segment_meta, block_info, ...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `WalChunkIndexInfo`

```

Status NewCatalog::LoadFlushedChunkIndex1(SegmentIndexMeta &segment_index_meta, const WalChunkIndexInfo &chunk_info, NewTxn *new_txn) {
    Status st...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `WalSegmentInfo`

```

Status NewCatalog::LoadFlushedSegment2(TableMeta &table_meta, const WalSegmentInfo &segment_info, TxnTimeStamp checkpoint_ts) {
    Status status = t...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `wal_entry`

```
import :column_vector;
import :wal_entry;
import :infinity_context;
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `while`

```
    std::shared_lock<std::shared_mutex> lock(block_lock_->mtx_);
    while (block_offset_begin < block_offset_end_ && block_version->CheckDelete(block...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `without`

```
    while (cur_ >= visible_range_.second) {
        // get next range (without delete) in [0, block_offset_end_) & commit_ts block
        bool has_ne...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_catalog_static_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
