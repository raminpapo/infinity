# Keywords Index: new_txn_index_impl.cpp

**Source:** `src/storage/new_txn/new_txn_index_impl.cpp`
**Total Keywords:** 500

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `Actually`

```

            // 7. Actually dump the memory index to disk
            status = this->DumpSegmentMemIndex(segment_index_meta, chunk_id);
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `AddDocs`

```
            }
            memory_bmp_index->AddDocs(block_offset, col, offset, row_cnt);
            break;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `AddNewChunkIndex1`

```
    {
        status = NewCatalog::AddNewChunkIndex1(segment_index_meta,
                                               this,
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `AddNewSegmentIndex1`

```
        if (!table_index_meta.HasSegmentIndexID(segment_id) && append_range.first.segment_offset_ == 0) {
            Status status = NewCatalog::AddN...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `AddNewTableIndex`

```
    std::shared_ptr<TableIndexMeta> table_index_meta_ptr;
    Status status = new_catalog_->AddNewTableIndex(table_meta, index_id_str, commit_ts, inde...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `AddSemaphore`

```
                std::unique_ptr<std::binary_semaphore> sema = memory_indexer->AsyncInsert(col_ptr, offset, row_cnt);
                this->AddSemaphor...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `Additional`

```

            // 4.5. Additional check for EMVB index - ensure it's built before dumping

```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `Allocate`

```

            // 5. Allocate new chunk ID for this dump
            ChunkID chunk_id = 0;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `AlterIndexByParams`

```

Status NewTxn::AlterIndexByParams(const std::string &db_name,
                                  const std::string &table_name,
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `AlterIndexTxnStore`

```
    if (base_txn_store_ == nullptr) {
        base_txn_store_ = std::make_shared<AlterIndexTxnStore>();
    }
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `AlterSegmentIndexByParams`

```
        SegmentIndexMeta segment_index_meta(segment_id, table_index_meta);
        Status status = AlterSegmentIndexByParams(segment_index_meta, raw_p...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `AppendIndex`

```

Status NewTxn::AppendIndex(TableIndexMeta &table_index_meta, const std::pair<RowID, u64> &append_range) {
    auto [index_base, index_status] = table...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `AppendMemIndex`

```
        {
            Status status = this->AppendMemIndex(*segment_index_meta, block_id, col, cur_offset, cur_row_cnt);
            if (!status.ok())...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `AppendMemIndexTask`

```
                // mem_index->GetFulltextIndex()->Insert(col_ptr, offset, row_cnt, false);
                std::shared_ptr<AppendMemIndexTask> append_...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `AsyncInsert`

```
            if (index_fulltext->IsRealtime()) {
                std::unique_ptr<std::binary_semaphore> sema = memory_indexer->AsyncInsert(col_ptr, off...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `AsyncInsertTop`

```
                std::shared_ptr<AppendMemIndexTask> append_mem_index_task = std::make_shared<AppendMemIndexTask>(mem_index, col_ptr, offset, row_cnt);...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `Attempt`

```

    LOG_TRACE(fmt::format("Attempt to optimize the indexes of table: {}.{}", db_name, table_name));

```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `alignment`

```
        if (chunk_index_meta_info.base_row_id_ != start_row_id) {
            UnrecoverableError(fmt::format("Chunk index row alignment error: Expecte...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `all`

```

    // dump mem index only happens in parallel with read, not write, so no lock is needed.
    switch (index_base->index_type_) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `alter_index_cmd`

```

Status NewTxn::ReplayAlterIndexByParams(WalCmdAlterIndexV2 *alter_index_cmd) {
    return AlterIndexByParams(alter_index_cmd->db_name_,
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `alter_index_txn_store`

```

    AlterIndexTxnStore *alter_index_txn_store = static_cast<AlterIndexTxnStore *>(base_txn_store_.get());
    alter_index_txn_store->db_name_ = db_na...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `analyzer_`

```
                std::string full_path = fmt::format("{}/{}", InfinityContext::instance().config()->DataDir(), *index_dir);
                memory_inde...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `any`

```

            // 6. Get old chunk IDs for cleanup (if any exist)
            std::vector<ChunkID> old_chunk_ids;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `append`

```
import :bg_task;
import :mem_index_appender;
import :txn_context;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `append_in_column`

```

    auto append_in_column = [&]() {
        ColumnVector col;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `append_mem_index_task`

```
                // mem_index->GetFulltextIndex()->Insert(col_ptr, offset, row_cnt, false);
                std::shared_ptr<AppendMemIndexTask> append_...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `append_range`

```

Status NewTxn::AppendIndex(TableIndexMeta &table_index_meta, const std::pair<RowID, u64> &append_range) {
    auto [index_base, index_status] = table...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `append_ranges`

```
                                         SegmentMeta &segment_meta,
                                         std::vector<std::pair<RowID, u64>> &appen...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `auto`

```

    auto [old_chunk_ids_ptr, status] = segment_index_meta.GetChunkIDs1();
    if (!status.ok()) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `avoid`

```
            if (need_to_update_ft_segment_ts) {
                // To avoid deadlock of mem index mutex and table index reader cache mutex, update the...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `BLOCK_OFFSET_MASK`

```
    BlockID block_id = append_range.first.segment_offset_ >> BLOCK_OFFSET_SHIFT;
    cur_offset = append_range.first.segment_offset_ & BLOCK_OFFSET_MA...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `BLOCK_OFFSET_SHIFT`

```
    SegmentID segment_id = append_range.first.segment_id_;
    BlockID block_id = append_range.first.segment_offset_ >> BLOCK_OFFSET_SHIFT;
    cur_of...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `BMPHandlerPtr`

```
                BufferHandle buffer_handle = index_buffer->Load();
                BMPHandlerPtr bmp_handler = *static_cast<BMPHandlerPtr *>(buffer_ha...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `BMPIndexInMem`

```
        case IndexType::kBMP: {
            std::shared_ptr<BMPIndexInMem> memory_bmp_index;
            if (is_null) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `BMPOptimizeOptions`

```
        case IndexType::kBMP: {
            std::optional<BMPOptimizeOptions> ret = BMPUtil::ParseBMPOptimizeOptions(raw_params);
            if (!ret...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `BMPUtil`

```
        case IndexType::kBMP: {
            std::optional<BMPOptimizeOptions> ret = BMPUtil::ParseBMPOptimizeOptions(raw_params);
            if (!ret...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `Begin`

```
    if (mem_index == nullptr || mem_index->IsDumping() || (mem_index->GetBaseMemIndex() == nullptr && mem_index->GetEMVBIndex() == nullptr) ||
       ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `BlockID`

```
        }
        BlockID block_id = block_meta->block_id();
        {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `BlockMeta`

```
    std::optional<SegmentIndexMeta> segment_index_meta;
    std::optional<BlockMeta> block_meta;
    std::optional<ColumnMeta> column_meta;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `BlockOffset`

```
    std::optional<ColumnMeta> column_meta;
    BlockOffset cur_offset = 0;
    BlockOffset cur_row_cnt = 0;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `BufferHandle`

```

            BufferHandle buffer_handle = buffer_obj->Load();
            auto *data_ptr = static_cast<SecondaryIndexData *>(buffer_handle.GetDataMut(...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `BufferObj`

```
    std::optional<ChunkIndexMeta> chunk_index_meta;
    BufferObj *buffer_obj = nullptr;
    {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `BufferType`

```
    if (index_base->index_type_ == IndexType::kHnsw || index_base->index_type_ == IndexType::kBMP) {
        if (buffer_obj->type() != BufferType::kMm...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `BuildEMVBIndex`

```
            auto *data_ptr = static_cast<EMVBIndex *>(buffer_handle.GetDataMut());
            data_ptr->BuildEMVBIndex(base_rowid, row_cnt, segment_m...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `BuildIVFIndex`

```
            auto *data_ptr = static_cast<IVFIndexInChunk *>(buffer_handle.GetDataMut());
            data_ptr->BuildIVFIndex(segment_meta, row_cnt, co...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `back`

```
        std::vector<WalChunkIndexInfo> chunk_infos;
        chunk_infos.emplace_back(chunk_index_meta_info, chunk_id);
        txn_store->chunk_infos_...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `base_name`

```

    std::string base_name;

```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `base_name_`

```
                                                   chunk_index_meta_info.term_cnt_,
                                                   chunk_index_met...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `base_name_out`

```
                               u32 &term_cnt_out,
                               std::string &base_name_out) {
    const auto *index_fulltext = static...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `base_names`

```
    std::string msg = fmt::format("merging {}", *index_fulltext->index_name_);
    std::vector<std::string> base_names;
    std::vector<RowID> base_ro...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `base_row_id`

```
            }
            if (last_rowid != chunk_info_ptr->base_row_id_) {
                UnrecoverableError("OptimizeIndex: base_row_id is not cont...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `base_row_id_`

```
            }
            if (last_rowid != chunk_info_ptr->base_row_id_) {
                UnrecoverableError("OptimizeIndex: base_row_id is not cont...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `base_rowid`

```
    }
    RowID base_rowid;
    u32 row_cnt = 0;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `base_rowid_`

```
        if (!status.ok()) {
            std::pair<RowID, u64> append_range = {chunk_info.base_rowid_, chunk_info.row_count_};
            status = thi...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `base_rowid_out`

```
                               SegmentIndexMeta &segment_index_meta,
                               RowID &base_rowid_out,
                           ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `base_rowids`

```
    std::vector<std::string> base_names;
    std::vector<RowID> base_rowids;
    RowID base_rowid;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `base_txn_store`

```
import :defer_op;
import :base_txn_store;
import :kv_code;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `base_txn_store_`

```
    // Put the data into local txn store
    if (base_txn_store_ != nullptr) {
        return Status::UnexpectedError("txn store is not null");
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `before`

```

    // NOTE: ChunkIndexMetaInfo::term_cnt_ is unstalbe before MemoryIndexer::Dump()!
    ChunkIndexMetaInfo chunk_index_meta_info;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `begin`

```
                            SegmentID segment_id,
                            RowID begin_row_id) {
    Status status;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `begin_row_id`

```
                            SegmentID segment_id,
                            RowID begin_row_id) {
    Status status;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `begin_ts`

```
Status NewTxn::OptimizeAllIndexes() {
    // TxnTimeStamp begin_ts = txn_context_ptr_->begin_ts_;
    CatalogMeta catalog_meta(this);
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `begin_ts_`

```
Status NewTxn::OptimizeAllIndexes() {
    // TxnTimeStamp begin_ts = txn_context_ptr_->begin_ts_;
    CatalogMeta catalog_meta(this);
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `bg_task`

```
import :buffer_handle;
import :bg_task;
import :mem_index_appender;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `binary_semaphore`

```
            if (index_fulltext->IsRealtime()) {
                std::unique_ptr<std::binary_semaphore> sema = memory_indexer->AsyncInsert(col_ptr, off...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `block_capacity`

```
            std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
            size_t block_capacity = DEFAULT_BLOCK_CAPACITY;

```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `block_id`

```
        }
        BlockID block_id = block_meta->block_id();
        {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `block_ids`

```
            ColumnID column_id = column_def->id();
            std::vector<BlockID> *block_ids_ptr = nullptr;
            std::tie(block_ids_ptr, stat...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `block_ids_ptr`

```
            ColumnID column_id = column_def->id();
            std::vector<BlockID> *block_ids_ptr = nullptr;
            std::tie(block_ids_ptr, stat...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;
import :column_meta;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `block_offset`

```
NewTxn::AppendMemIndex(SegmentIndexMeta &segment_index_meta, BlockID block_id, const ColumnVector &col, BlockOffset offset, BlockOffset row_cnt) {
   ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `block_row_cnt`

```
            BlockMeta block_meta(block_id, segment_meta);
            size_t block_row_cnt = 0;
            std::tie(block_row_cnt, status) = block_me...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `block_sample_num`

```
                    // Sampling
                    size_t block_sample_num = memory_hnsw_index->InsertSampleVecs(max_sample_num, block_offset, offset...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `bmp_handler`

```
import :hnsw_handler;
import :bmp_handler;
import :index_hnsw;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `bmp_index`

```
        case IndexType::kBMP: {
            std::shared_ptr<BMPIndexInMem> memory_bmp_index;
            if (is_null) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `bmp_util`

```
import :hnsw_util;
import :bmp_util;
import :defer_op;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `bool`

```

    bool opt = false;
    std::shared_ptr<IndexBase> new_index_base;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `break`

```
            data_ptr->InsertMergeData(old_buffers);
            break;
        }
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `buffer_handle`

```
import :kv_code;
import :buffer_handle;
import :bg_task;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `buffer_manager`

```
import :infinity_context;
import :buffer_manager;
import :infinity_exception;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `buffer_obj`

```
import :infinity_exception;
import :buffer_obj;
import :mem_index;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `build_type_`

```
                new_index_hnsw->encode_type_ = HnswEncodeType::kLVQ;
                if (new_index_hnsw->build_type_ == HnswBuildType::kLSG) {
       ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `built`

```

            // 4.5. Additional check for EMVB index - ensure it's built before dumping

```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `Calculate`

```

            // Calculate next_chunk_id from existing chunk infos
            ChunkID next_chunk_id = 0;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `CatalogMeta`

```
    // TxnTimeStamp begin_ts = txn_context_ptr_->begin_ts_;
    CatalogMeta catalog_meta(this);
    std::vector<std::string> *db_id_strs_ptr = nullptr...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `Chunk`

```

        ChunkIndexMetaInfo chunk_index_meta_info;
        if (mem_index->GetBaseMemIndex() != nullptr) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `ChunkID`

```

        ChunkID chunk_id = 0;
        std::tie(chunk_id, status) = segment_index_meta.GetAndSetNextChunkID();
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `ChunkIndexMeta`

```

        ChunkIndexMetaInfo chunk_index_meta_info;
        if (mem_index->GetBaseMemIndex() != nullptr) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `ChunkIndexMetaInfo`

```

        ChunkIndexMetaInfo chunk_index_meta_info;
        if (mem_index->GetBaseMemIndex() != nullptr) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `ChunkInfoForCreateIndex`

```

        chunk_infos_.push_back(ChunkInfoForCreateIndex{table_index_meta.table_meta().db_id_str(),
                                                   ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `ClearMemIndex`

```
    if (mem_index != nullptr) {
        mem_index->ClearMemIndex();
    }
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `ColumnDef`

```
            SegmentMeta segment_meta(segment_id, table_meta);
            std::shared_ptr<ColumnDef> column_def;
            {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `ColumnID`

```
    std::shared_ptr<ColumnDef> column_def;
    ColumnID column_id = 0;
    {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `ColumnIndexMerger`

```
    std::shared_ptr<std::string> index_dir = segment_index_meta.GetSegmentIndexDir();
    ColumnIndexMerger column_index_merger(*index_dir, index_full...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `ColumnMeta`

```
    std::optional<BlockMeta> block_meta;
    std::optional<ColumnMeta> column_meta;
    BlockOffset cur_offset = 0;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `ColumnVector`

```
    auto append_in_column = [&]() {
        ColumnVector col;
        {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `ColumnVectorMode`

```
            Status status =
                NewCatalog::GetColumnVector(*column_meta, column_meta->get_column_def(), cur_offset + cur_row_cnt, ColumnV...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `Commit`

```
        memory_indexer->Insert(col_ptr, 0, row_cnt, false /*offline*/);
        memory_indexer->Commit(false /*offline*/);
        if (memory_indexer-...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `CompactTxnStore`

```
        case DumpIndexCause::kCompact: {
            CompactTxnStore *compact_txn_store = static_cast<CompactTxnStore *>(base_txn_store_.get());
     ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `CompressToLVQ`

```
                if (params->compress_to_lvq) {
                    hnsw_handler->CompressToLVQ();
                } else if (params->compress_to_rabit...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `CompressToRabitq`

```
                } else if (params->compress_to_rabitq) {
                    hnsw_handler->CompressToRabitq();
                }
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `Compute`

```

            // Compute neighborhood radius by HnswLSGBuilder
            {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `CountMemIndexGapInSegment`

```

Status NewTxn::CountMemIndexGapInSegment(SegmentIndexMeta &segment_index_meta,
                                         SegmentMeta &segment_meta,
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `Created`

```

        LOG_TRACE(fmt::format("Created new fulltext index cache for index: {}", *create_index_cmd->index_base_->index_name_));
    }
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `CurrentObjFinalize`

```
        PersistResultHandler handler(pm);
        PersistWriteResult result = pm->CurrentObjFinalize();
        handler.HandleWriteResult(result);
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `cache`

```
            if (need_to_update_ft_segment_ts) {
                // To avoid deadlock of mem index mutex and table index reader cache mutex, update the...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `cache_status`

```
        std::shared_ptr<TableIndexReaderCache> ft_index_cache;
        Status cache_status = table_meta.GetFtIndexCache(ft_index_cache);
        if (c...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `case`

```
    switch (index_base->index_type_) {
        case IndexType::kSecondary: {
            std::vector<std::pair<u32, BufferObj *>> old_buffers;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `catalog_meta`

```
import :table_index_meta;
import :catalog_meta;
import :db_meta;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `check`

```

            // 4.5. Additional check for EMVB index - ensure it's built before dumping

```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `chunk`

```
import :kv_store;
import :chunk_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `chunk_id`

```

        ChunkID chunk_id = 0;
        std::tie(chunk_id, status) = segment_index_meta.GetAndSetNextChunkID();
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `chunk_id_`

```
            // Dump Mem Index
            status = this->DumpSegmentMemIndex(segment_index_meta, chunk_info.chunk_id_);
            if (!status.ok()) ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `chunk_ids`

```

    auto [old_chunk_ids_ptr, status] = segment_index_meta.GetChunkIDs1();
    if (!status.ok()) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `chunk_ids_ptr`

```

    auto [old_chunk_ids_ptr, status] = segment_index_meta.GetChunkIDs1();
    if (!status.ok()) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `chunk_ids_to_delete`

```

    std::vector<ChunkID> chunk_ids_to_delete;
    std::vector<ChunkID> *chunk_ids_ptr = nullptr;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `chunk_index`

```
import :kv_store;
import :chunk_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `chunk_index_meta`

```
import :kv_store;
import :chunk_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `chunk_index_meta_info`

```

        ChunkIndexMetaInfo chunk_index_meta_info;
        if (mem_index->GetBaseMemIndex() != nullptr) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `chunk_index_meta_info_ptr`

```
        ChunkIndexMeta chunk_index_meta(chunk_id, segment_index_meta);
        ChunkIndexMetaInfo *chunk_index_meta_info_ptr = nullptr;
        status...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `chunk_index_meta_infos`

```
    }
    std::vector<ChunkIndexMetaInfo> chunk_index_meta_infos;
    for (ChunkID chunk_id : *chunk_ids_ptr) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `chunk_info`

```

        std::vector<WalChunkIndexInfo> chunk_infos;
        chunk_infos.emplace_back(chunk_index_meta_info, chunk_id);
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `chunk_info_ptr`

```
        RowID last_rowid = base_rowid;
        ChunkIndexMetaInfo *chunk_info_ptr = nullptr;
        for (ChunkID old_chunk_id : *old_chunk_ids_ptr) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `chunk_infos`

```

        std::vector<WalChunkIndexInfo> chunk_infos;
        chunk_infos.emplace_back(chunk_index_meta_info, chunk_id);
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `chunk_infos_`

```
        chunk_infos.emplace_back(chunk_index_meta_info, chunk_id);
        txn_store->chunk_infos_in_segments_.emplace(segment_id, chunk_infos);

```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `chunk_infos_in_segments_`

```
        chunk_infos.emplace_back(chunk_index_meta_info, chunk_id);
        txn_store->chunk_infos_in_segments_.emplace(segment_id, chunk_infos);

```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `chunk_status`

```
            std::vector<ChunkID> old_chunk_ids;
            auto [existing_chunk_ids_ptr, chunk_status] = segment_index_meta.GetChunkIDs1();
         ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `cleanup`

```

            // 6. Get old chunk IDs for cleanup (if any exist)
            std::vector<ChunkID> old_chunk_ids;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `code`

```
import :base_txn_store;
import :kv_code;
import :buffer_handle;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `code_`

```
                auto *hnsw_index = static_cast<IndexHnsw *>(index_base.get());
                if (hnsw_index->encode_type_ != HnswEncodeType::kPlain)...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `col`

```
import :block_meta;
import :column_meta;
import :logger;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `col_def`

```
            {
                auto [col_def, status] = table_index_meta.GetColumnDef();
                if (!status.ok()) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `col_ptr`

```

            auto col_ptr = std::make_shared<ColumnVector>(std::move(col));
            if (index_fulltext->IsRealtime()) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `column_def`

```
import statement_common;
import column_def;
import internal_types;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `column_def_`

```
    {
        auto [column_def_, status] = table_index_meta.table_meta().GetColumnDefByColumnName(index_base->column_name());
        if (!status.ok()...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `column_id`

```
    }
    size_t column_idx = 0;
    {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `column_idx`

```
    }
    size_t column_idx = 0;
    {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `column_index_merger`

```
import :column_index_reader;
import :column_index_merger;
import :hnsw_handler;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `column_index_reader`

```
import :index_full_text;
import :column_index_reader;
import :column_index_merger;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `column_meta`

```
import :block_meta;
import :column_meta;
import :logger;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `column_name`

```
    {
        auto [column_def, status] = table_index_meta.table_meta().GetColumnDefByColumnName(index_base->column_name(), &column_idx);
        if (...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `commit`

```
Status NewTxn::PrepareCommitCreateIndex(WalCmdCreateIndexV2 *create_index_cmd) {
    const TxnTimeStamp commit_ts = txn_context_ptr_->commit_ts_;
    ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `commit_ts`

```
Status NewTxn::PrepareCommitCreateIndex(WalCmdCreateIndexV2 *create_index_cmd) {
    const TxnTimeStamp commit_ts = txn_context_ptr_->commit_ts_;
    ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `commit_ts_`

```
Status NewTxn::PrepareCommitCreateIndex(WalCmdCreateIndexV2 *create_index_cmd) {
    const TxnTimeStamp commit_ts = txn_context_ptr_->commit_ts_;
    ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `compact`

```
                             WalCmdCreateIndexV2 *create_index_cmd_ptr) {
    // PopulateIndex is used in create index / import and compact
    std::o...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `compact_txn_store`

```
        case DumpIndexCause::kCompact: {
            CompactTxnStore *compact_txn_store = static_cast<CompactTxnStore *>(base_txn_store_.get());
     ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `compress_to_lvq`

```
            opt = true;
            if (params->compress_to_lvq) {
                auto *hnsw_index = static_cast<IndexHnsw *>(index_base.get());
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `compress_to_rabitq`

```
                new_index_base = std::move(new_index_hnsw);
            } else if (params->compress_to_rabitq) {
                auto *hnsw_index = st...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `config`

```
                std::string base_name = fmt::format("ft_{:016x}", base_row_id.ToUint64());
                std::string full_path = fmt::format("{}/{}"...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `const`

```

Status NewTxn::DumpMemIndex(const std::string &db_name, const std::string &table_name, const std::string &index_name) {
    Status status;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `contains`

```
        for (ChunkID chunk_id : *chunk_ids_ptr) {
            if (deprecate_chunk_ids.contains(chunk_id)) {
                chunk_ids_to_delete.push_b...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `continue`

```
        if (mem_index == nullptr || mem_index->IsDumping() || (mem_index->GetBaseMemIndex() == nullptr && mem_index->GetEMVBIndex() == nullptr)) {
   ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `continuous`

```
            if (last_rowid != chunk_info_ptr->base_row_id_) {
                UnrecoverableError("OptimizeIndex: base_row_id is not continuous");
    ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `count`

```
                memory_indexer = mem_index->GetFulltextIndex();
                LOG_TRACE(fmt::format("AppendMemIndex: memory_indexer_ is not null, ba...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `create`

```
import internal_types;
import create_index_info;
import embedding_info;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `create_index_cmd`

```
                             DumpIndexCause dump_index_cause,
                             WalCmdCreateIndexV2 *create_index_cmd_ptr) {
    // Populat...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `create_index_cmd_ptr`

```
                             DumpIndexCause dump_index_cause,
                             WalCmdCreateIndexV2 *create_index_cmd_ptr) {
    // Populat...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `create_index_info`

```
import internal_types;
import create_index_info;
import embedding_info;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `create_timestamp`

```
    std::string table_key;
    TxnTimeStamp create_timestamp;
    Status status = GetTableMeta(db_name, table_name, db_meta, table_meta, create_timest...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `create_ts`

```
    const std::string &index_key = drop_index_cmd->index_key_;
    const TxnTimeStamp create_ts = infinity::GetTimestampFromKey(index_key);

```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `created`

```
            memory_indexer = std::make_shared<MemoryIndexer>(full_path, base_name, base_row_id, index_fulltext->flag_, index_fulltext->analyzer_);
   ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `cur_offset`

```
    std::optional<ColumnMeta> column_meta;
    BlockOffset cur_offset = 0;
    BlockOffset cur_row_cnt = 0;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `cur_row_cnt`

```
    BlockOffset cur_offset = 0;
    BlockOffset cur_row_cnt = 0;

```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `current`

```
        if (memory_indexer->GetRowCount() >= size_t(mem_index_capacity)) {
            LOG_INFO(fmt::format("PopulateFtIndexInner dump memory_indexer,...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)


## D

### `DBMeta`

```

    std::shared_ptr<DBMeta> db_meta;
    std::shared_ptr<TableMeta> table_meta;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `DEFAULT_BLOCK_CAPACITY`

```
NewTxn::AppendMemIndex(SegmentIndexMeta &segment_index_meta, BlockID block_id, const ColumnVector &col, BlockOffset offset, BlockOffset row_cnt) {
   ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `DataDir`

```
                std::string base_name = fmt::format("ft_{:016x}", base_row_id.ToUint64());
                std::string full_path = fmt::format("{}/{}"...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `DropChunkIndexKey`

```
        auto ts_str = std::to_string(commit_ts);
        kv_instance_->Put(KeyEncode::DropChunkIndexKey(db_id_str, table_id_str, index_id_str, segment...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `DropTableIndexKey`

```
    auto ts_str = std::to_string(commit_ts);
    kv_instance_->Put(KeyEncode::DropTableIndexKey(db_id_str, table_id_str, drop_index_cmd->index_name_, ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `Dump`

```

Status NewTxn::DumpMemIndex(const std::string &db_name, const std::string &table_name, const std::string &index_name) {
    Status status;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `DumpDone`

```
        if (memindex_tracer != nullptr) {
            memindex_tracer->DumpDone(mem_index);
        }
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `DumpIndexCause`

```
                             size_t segment_row_cnt,
                             DumpIndexCause dump_index_cause,
                             WalCmd...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `DumpIndexProcessor`

```
                std::make_shared<DumpMemIndexTask>(db_name, table_name, index_name, segment_id, begin_row_id);
            DumpIndexProcessor *dump_in...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `DumpMemIndex`

```

Status NewTxn::DumpMemIndex(const std::string &db_name, const std::string &table_name, const std::string &index_name) {
    Status status;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `DumpMemIndexTask`

```
            RowID begin_row_id = mem_index->GetBeginRowID();
            std::shared_ptr<DumpMemIndexTask> dump_task =
                std::make_share...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `DumpMemIndexTxnStore`

```
    }
    base_txn_store_ = std::make_shared<DumpMemIndexTxnStore>();
    DumpMemIndexTxnStore *txn_store = static_cast<DumpMemIndexTxnStore *>(base_t...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `DumpSegmentMemIndex`

```
        // Dump Mem Index
        status = this->DumpSegmentMemIndex(segment_index_meta, chunk_id);
        if (!status.ok() && status.code() != Error...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `data`

```
import :secondary_index_in_mem;
import :secondary_index_data;
import :default_values;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `data_access_state`

```
import :meta_key;
import :data_access_state;
import :hnsw_util;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `data_ptr`

```
            BufferHandle buffer_handle = buffer_obj->Load();
            auto *data_ptr = static_cast<SecondaryIndexData *>(buffer_handle.GetDataMut()...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `db_id_`

```
    txn_store->db_name_ = db_name;
    txn_store->db_id_str_ = table_index_meta->table_meta().db_id_str();
    txn_store->table_name_ = table_name;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `db_id_str`

```
    txn_store->db_name_ = db_name;
    txn_store->db_id_str_ = table_index_meta->table_meta().db_id_str();
    txn_store->table_name_ = table_name;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `db_id_str_`

```
    txn_store->db_name_ = db_name;
    txn_store->db_id_str_ = table_index_meta->table_meta().db_id_str();
    txn_store->table_name_ = table_name;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `db_id_strs_ptr`

```
    CatalogMeta catalog_meta(this);
    std::vector<std::string> *db_id_strs_ptr = nullptr;
    std::vector<std::string> *db_names_ptr = nullptr;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `db_meta`

```
import :catalog_meta;
import :db_meta;
import :table_meta;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `db_name`

```

Status NewTxn::DumpMemIndex(const std::string &db_name, const std::string &table_name, const std::string &index_name) {
    Status status;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `db_name_`

```
    DumpMemIndexTxnStore *txn_store = static_cast<DumpMemIndexTxnStore *>(base_txn_store_.get());
    txn_store->db_name_ = db_name;
    txn_store->db...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `db_names_`

```
    std::vector<std::string> *db_id_strs_ptr = nullptr;
    std::vector<std::string> *db_names_ptr = nullptr;
    Status status = catalog_meta.GetDBID...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `db_names_ptr`

```
    std::vector<std::string> *db_id_strs_ptr = nullptr;
    std::vector<std::string> *db_names_ptr = nullptr;
    Status status = catalog_meta.GetDBID...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `deadlock`

```
            if (need_to_update_ft_segment_ts) {
                // To avoid deadlock of mem index mutex and table index reader cache mutex, update the...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `default`

```
import :secondary_index_data;
import :default_values;
import :ivf_index_data_in_mem;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `default_values`

```
import :secondary_index_data;
import :default_values;
import :ivf_index_data_in_mem;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `defer_op`

```
import :bmp_util;
import :defer_op;
import :base_txn_store;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `delete`

```
    {
        // To delete deprecated chunk ids
        status = segment_index_meta.RemoveChunkIDs(deprecate_ids);
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `deprecate_chunk_ids`

```
    {
        std::unordered_set<ChunkID> deprecate_chunk_ids(dump_index_cmd->deprecate_ids_.begin(), dump_index_cmd->deprecate_ids_.end());
        s...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `deprecate_id`

```
    }
    std::vector<ChunkID> deprecate_ids = *old_chunk_ids_ptr;
    ChunkID chunk_id = 0;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `deprecate_ids`

```
    }
    std::vector<ChunkID> deprecate_ids = *old_chunk_ids_ptr;
    ChunkID chunk_id = 0;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `deprecate_ids_`

```
            compact_txn_store->chunk_infos_in_segments_.emplace(segment_meta.segment_id(), chunk_infos);
            compact_txn_store->deprecate_ids_...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `deprecate_ids_in_segments_`

```
            compact_txn_store->chunk_infos_in_segments_.emplace(segment_meta.segment_id(), chunk_infos);
            compact_txn_store->deprecate_ids_...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `deprecated`

```
    {
        // To delete deprecated chunk ids
        status = segment_index_meta.RemoveChunkIDs(deprecate_ids);
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `disk`

```
    if (pm != nullptr) {
        // When all data and index is write to disk, try to finalize the
        PersistResultHandler handler(pm);
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `doc_count`

```
                memory_indexer = mem_index->GetFulltextIndex();
                LOG_TRACE(fmt::format("AppendMemIndex: memory_indexer_ is not null, ba...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `doesn`

```
        (begin_row_id != RowID() && mem_index->GetBaseMemIndex() != nullptr && begin_row_id != mem_index->GetBaseMemIndex()->GetBeginRowID())) {
     ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `done`

```

    LOG_INFO(fmt::format("done merging {} {}", *index_fulltext->index_name_, dst_base_name));

```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `drop`

```

Status NewTxn::PrepareCommitDropIndex(const WalCmdDropIndexV2 *drop_index_cmd) {
    const std::string &db_id_str = drop_index_cmd->db_id_;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `drop_index_cmd`

```

Status NewTxn::PrepareCommitDropIndex(const WalCmdDropIndexV2 *drop_index_cmd) {
    const std::string &db_id_str = drop_index_cmd->db_id_;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `dropping`

```
    if (index_base->index_type_ == IndexType::kFullText) {
        // Invalidate fulltext index cache when dropping fulltext index
        std::shared...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `dst_base_name`

```

    std::string dst_base_name = fmt::format("ft_{:016x}_{:x}", base_rowid.ToUint64(), total_row_count);
    msg += " -> " + dst_base_name;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `due`

```
    if (chunk_ids.size() <= 1) {
        msg += fmt::format(" skip merge due to only {} chunk", chunk_ids.size());
        LOG_INFO(msg);
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `dump`

```
import :kv_utility;
import :dump_index_process;
import :persistence_manager;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `dump_cause_`

```
        WalCmdDumpIndexV2 dump_index_cmd(db_name, db_id_str, table_name, table_id_str, index_name, index_id_str, 0, table_key);
        dump_index_cmd...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `dump_index_cause`

```
                             size_t segment_row_cnt,
                             DumpIndexCause dump_index_cause,
                             WalCmd...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `dump_index_cmd`

```

Status NewTxn::ReplayDumpIndex(WalCmdDumpIndexV2 *dump_index_cmd) {
    Status status;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `dump_index_process`

```
import :kv_utility;
import :dump_index_process;
import :persistence_manager;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `dump_index_processor`

```
                std::make_shared<DumpMemIndexTask>(db_name, table_name, index_name, segment_id, begin_row_id);
            DumpIndexProcessor *dump_in...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `dump_task`

```
            RowID begin_row_id = mem_index->GetBeginRowID();
            std::shared_ptr<DumpMemIndexTask> dump_task =
                std::make_share...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `dumped`

```
        (begin_row_id != RowID() && mem_index->GetBaseMemIndex() != nullptr && begin_row_id != mem_index->GetBaseMemIndex()->GetBeginRowID())) {
     ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `dumping`

```
        (begin_row_id != RowID() && mem_index->GetBaseMemIndex() != nullptr && begin_row_id != mem_index->GetBaseMemIndex()->GetBeginRowID())) {
     ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `during`

```
            ft_index_cache->Invalidate();
            LOG_TRACE(fmt::format("Invalidated fulltext index cache of table {} during drop index commit", d...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)


## E

### `EMVB`

```
        std::shared_ptr<MemIndex> mem_index = segment_index_meta.GetMemIndex();
        if (mem_index == nullptr || mem_index->IsDumping() || (mem_ind...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `EMVBIndex`

```
        std::shared_ptr<MemIndex> mem_index = segment_index_meta.GetMemIndex();
        if (mem_index == nullptr || mem_index->IsDumping() || (mem_ind...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `EMVBIndexInMem`

```
        case IndexType::kEMVB: {
            std::shared_ptr<EMVBIndexInMem> memory_emvb_index;
            TableMeta &table_meta = segment_index_meta...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `EmptyMemIndex`

```
        status = this->DumpSegmentMemIndex(segment_index_meta, chunk_id);
        if (!status.ok() && status.code() != ErrorCode::kEmptyMemIndex) {
  ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `ErrorCode`

```
        status = this->DumpSegmentMemIndex(segment_index_meta, chunk_id);
        if (!status.ok() && status.code() != ErrorCode::kEmptyMemIndex) {
  ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `Expected`

```
        if (chunk_index_meta_info.base_row_id_ != start_row_id) {
            UnrecoverableError(fmt::format("Chunk index row alignment error: Expecte...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `each`

```

        // 3. Loop through all segments and dump each one
        for (SegmentID segment_id : *segment_ids_ptr) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `else`

```
            chunk_index_meta_info = mem_index->GetBaseMemIndex()->GetChunkIndexMetaInfo();
        } else if (mem_index->GetEMVBIndex() != nullptr) {
...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `embedding_info`

```
import create_index_info;
import embedding_info;

```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `emplace`

```
        std::vector<WalChunkIndexInfo> chunk_infos;
        chunk_infos.emplace_back(chunk_index_meta_info, chunk_id);
        txn_store->chunk_infos_...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `emplace_back`

```
        std::vector<WalChunkIndexInfo> chunk_infos;
        chunk_infos.emplace_back(chunk_index_meta_info, chunk_id);
        txn_store->chunk_infos_...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `empty`

```

    if (txn_store->chunk_infos_in_segments_.empty()) {
        base_txn_store_ = nullptr; // No mem index to dump.
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `emvb_index`

```
import :index_bmp;
import :emvb_index_in_mem;
import :emvb_index;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `emvb_index_in_mem`

```
import :index_bmp;
import :emvb_index_in_mem;
import :emvb_index;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `encode_type_`

```
                auto *hnsw_index = static_cast<IndexHnsw *>(index_base.get());
                if (hnsw_index->encode_type_ != HnswEncodeType::kPlain)...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `end`

```
import :bg_task;
import :mem_index_appender;
import :txn_context;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `ensure`

```

            // 4.5. Additional check for EMVB index - ensure it's built before dumping

```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `entries_`

```

    optimize_index_txn_store->entries_.emplace_back(db_name,
                                                    table_meta.db_id_str(),
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `erase`

```
                               chunk_info_ptr->base_row_id_.ToUint64());
            chunk_ids.erase(iter, chunk_ids.end());
            break;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `error`

```
        if (chunk_index_meta_info.base_row_id_ != start_row_id) {
            UnrecoverableError(fmt::format("Chunk index row alignment error: Expecte...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `error_msg`

```
        if (!index_segment_ids_set.contains(segment_id)) {
            //            std::shared_ptr<std::string> error_msg = std::make_shared<std::st...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `exceeds`

```
            DumpIndexProcessor *dump_index_processor = InfinityContext::instance().storage()->dump_index_processor();
            LOG_INFO(fmt::format...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `exist`

```
        (begin_row_id != RowID() && mem_index->GetBaseMemIndex() != nullptr && begin_row_id != mem_index->GetBaseMemIndex()->GetBeginRowID())) {
     ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `existing`

```
    if (create_index_cmd->index_base_->index_type_ == IndexType::kFullText) {
        // Invalidate existing fulltext index cache
        status = tab...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `existing_chunk_ids_ptr`

```
            std::vector<ChunkID> old_chunk_ids;
            auto [existing_chunk_ids_ptr, chunk_status] = segment_index_meta.GetChunkIDs1();
         ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `exp_begin_row_id`

```
                                      memory_indexer->GetDocCount()));
                RowID exp_begin_row_id = memory_indexer->GetBeginRowID() + memo...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `expect`

```
    if (base_txn_store_ != nullptr) {
        return Status::UnexpectedError("txn store is not null");
    }
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `expect_base_row_id`

```
        }
        if (const RowID expect_base_row_id = base_rowid + total_row_count; chunk_info_ptr->base_row_id_ > expect_base_row_id) {
            ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)


## F

### `false`

```

    bool opt = false;
    std::shared_ptr<IndexBase> new_index_base;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `finalize`

```
    if (pm != nullptr) {
        // When all data and index is write to disk, try to finalize the
        PersistResultHandler handler(pm);
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `find`

```
    OptimizeIndexTxnStore *optimize_index_txn_store = static_cast<OptimizeIndexTxnStore *>(base_txn_store_.get());
    if (std::find(optimize_index_tx...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `finished`

```
        case IndexType::kFullText: {
            // Skip here. merge finished in `OptimizeFtIndex`
            break;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `first`

```

    SegmentID segment_id = append_range.first.segment_id_;
    BlockID block_id = append_range.first.segment_offset_ >> BLOCK_OFFSET_SHIFT;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `flag_`

```
                std::string full_path = fmt::format("{}/{}", InfinityContext::instance().config()->DataDir(), *index_dir);
                memory_inde...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `float`

```
            {
                float sample_radio = index_hnsw->lsg_config_->sample_ratio_;
                size_t max_sample_num = segment_row_cnt * s...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `fmt`

```
        (begin_row_id != RowID() && mem_index->GetBaseMemIndex() != nullptr && begin_row_id != mem_index->GetBaseMemIndex()->GetBeginRowID())) {
     ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `format`

```
        (begin_row_id != RowID() && mem_index->GetBaseMemIndex() != nullptr && begin_row_id != mem_index->GetBaseMemIndex()->GetBeginRowID())) {
     ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `found`

```
        } else if (chunk_info_ptr->base_row_id_ < expect_base_row_id) {
            msg += fmt::format(" found overlap to chunk {}, expect_base_row_id...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `from`

```

            // Calculate next_chunk_id from existing chunk infos
            ChunkID next_chunk_id = 0;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `ft_`

```
            std::shared_ptr<MemoryIndexer> memory_indexer;
            bool need_to_update_ft_segment_ts = false;
            if (is_null) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `ft_index_cache`

```
    }
    std::shared_ptr<TableIndexReaderCache> ft_index_cache;
    status = table_meta->GetFtIndexCache(ft_index_cache);
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `full_path`

```
                std::string base_name = fmt::format("ft_{:016x}", base_row_id.ToUint64());
                std::string full_path = fmt::format("{}/{}"...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `fulltext`

```
        case IndexType::kFullText: {
            const auto *index_fulltext = static_cast<const IndexFullText *>(index_base.get());
            std::s...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)


## G

### `Get`

```
    std::string index_key;
    status = GetTableIndexMeta(db_name, table_name, index_name, db_meta, table_meta, table_index_meta, &table_key, &index_k...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `GetAndSetNextChunkID`

```
        ChunkID chunk_id = 0;
        std::tie(chunk_id, status) = segment_index_meta.GetAndSetNextChunkID();
        if (!status.ok()) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `GetBMPIndex`

```
            } else {
                memory_bmp_index = mem_index->GetBMPIndex();
            }
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `GetBaseMemIndex`

```
        std::shared_ptr<MemIndex> mem_index = segment_index_meta.GetMemIndex();
        if (mem_index == nullptr || mem_index->IsDumping() || (mem_ind...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `GetBaseName`

```
            LOG_INFO(fmt::format("PopulateFtIndexInner dump memory_indexer, base_name: {}, current row count: {}",
                                 me...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `GetBeginRowID`

```
    if (mem_index == nullptr || mem_index->IsDumping() || (mem_index->GetBaseMemIndex() == nullptr && mem_index->GetEMVBIndex() == nullptr) ||
       ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `GetBlockIDs1`

```
            std::vector<BlockID> *block_ids_ptr = nullptr;
            std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
            size...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `GetChunkIDs1`

```

    auto [old_chunk_ids_ptr, status] = segment_index_meta.GetChunkIDs1();
    if (!status.ok()) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `GetChunkIndex`

```
        if (mem_index->GetBaseMemIndex() != nullptr) {
            chunk_index_meta_info = mem_index->GetBaseMemIndex()->GetChunkIndexMetaInfo();
    ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `GetChunkIndexMetaInfo`

```
        if (mem_index->GetBaseMemIndex() != nullptr) {
            chunk_index_meta_info = mem_index->GetBaseMemIndex()->GetChunkIndexMetaInfo();
    ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `GetChunkInfo`

```
            {
                status = old_chunk_meta.GetChunkInfo(chunk_info_ptr);
                if (!status.ok()) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `GetColumnDef`

```
            {
                auto [col_def, status] = table_index_meta.GetColumnDef();
                if (!status.ok()) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `GetColumnDefByColumnName`

```
    {
        auto [column_def, status] = table_index_meta.table_meta().GetColumnDefByColumnName(index_base->column_name(), &column_idx);
        if (...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `GetColumnVector`

```
            Status status =
                NewCatalog::GetColumnVector(*column_meta, column_meta->get_column_def(), cur_offset + cur_row_cnt, ColumnV...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `GetDBIDs`

```
    std::vector<std::string> *db_names_ptr = nullptr;
    Status status = catalog_meta.GetDBIDs(db_id_strs_ptr, &db_names_ptr);
    if (!status.ok()) ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `GetDBTableName`

```
            TableMeta &table_meta = segment_index_meta.table_index_meta().table_meta();
            auto [db_name, table_name] = table_meta.GetDBTable...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `GetDataMut`

```
            BufferHandle buffer_handle = buffer_obj->Load();
            auto *data_ptr = static_cast<SecondaryIndexData *>(buffer_handle.GetDataMut()...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `GetDocCount`

```
                                      base_row_id.ToUint64(),
                                      memory_indexer->GetDocCount()));
                R...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `GetEMVBIndex`

```
        std::shared_ptr<MemIndex> mem_index = segment_index_meta.GetMemIndex();
        if (mem_index == nullptr || mem_index->IsDumping() || (mem_ind...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `GetFtIndexCache`

```
    std::shared_ptr<TableIndexReaderCache> ft_index_cache;
    status = table_meta->GetFtIndexCache(ft_index_cache);
    if (!status.ok()) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `GetFullTextIndexReader`

```

Status NewTxn::GetFullTextIndexReader(const std::string &db_name, const std::string &table_name, std::shared_ptr<IndexReader> &index_reader) {
    st...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `GetFulltextIndex`

```
            } else {
                memory_indexer = mem_index->GetFulltextIndex();
                LOG_TRACE(fmt::format("AppendMemIndex: memory_ind...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `GetHnswIndex`

```
            } else {
                memory_hnsw_index = mem_index->GetHnswIndex();
            }
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `GetIVFIndex`

```
            } else {
                memory_ivf_index = mem_index->GetIVFIndex();
            }
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `GetIndexBase`

```

    auto [index_base, index_status] = table_index_meta.GetIndexBase();
    if (!index_status.ok()) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `GetIndexBuffer`

```
        }
        status = chunk_index_meta->GetIndexBuffer(buffer_obj);
        if (!status.ok()) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `GetIndexIDs`

```
    std::vector<std::string> *index_names_ptr = nullptr;
    status = table_meta->GetIndexIDs(index_id_strs_ptr, &index_names_ptr);
    if (!status.ok...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `GetIndexReader`

```
    }
    index_reader = ft_index_cache->GetIndexReader(this);
    return Status::OK();
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `GetMemIndex`

```

        std::shared_ptr<MemIndex> mem_index = segment_index_meta.GetMemIndex();
        if (mem_index == nullptr || mem_index->IsDumping() || (mem_in...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `GetNextChunkID`

```
    ChunkID max_chunk_id = 0;
    status = segment_index_meta.GetNextChunkID(next_chunk_id);
    if (!status.ok() && status.code_ != ErrorCode::kNotFo...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `GetRowCnt1`

```
            size_t segment_row_cnt = 0;
            std::tie(segment_row_cnt, status) = segment_meta.GetRowCnt1();
            if (!status.ok()) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `GetRowCount`

```
    if (!this->IsReplay()) {
        size_t row_count = mem_index->GetRowCount();
        size_t row_quota = InfinityContext::instance().config()->Mem...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `GetSecondaryIndex`

```
            } else {
                memory_secondary_index = mem_index->GetSecondaryIndex();
            }
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `GetSegmentIDs1`

```
    std::vector<SegmentID> *segment_ids_ptr = nullptr;
    std::tie(segment_ids_ptr, status) = table_meta.GetSegmentIDs1();
    if (!status.ok()) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `GetSegmentIndexDir`

```

                std::shared_ptr<std::string> index_dir = segment_index_meta.GetSegmentIndexDir();
                std::string base_name = fmt::format...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `GetSegmentIndexIDs1`

```
    std::vector<SegmentID> *segment_ids_ptr = nullptr;
    std::tie(segment_ids_ptr, status) = table_index_meta->GetSegmentIndexIDs1();
    if (!statu...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `GetTableIDs`

```
        std::vector<std::string> *table_names_ptr = nullptr;
        status = db_meta.GetTableIDs(table_id_strs_ptr, &table_names_ptr);
        if (!s...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `GetTableIndexMeta`

```
    std::string index_key;
    status = GetTableIndexMeta(db_name, table_name, index_name, db_meta, table_meta, table_index_meta, &table_key, &index_k...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `GetTableMeta`

```
    TxnTimeStamp create_timestamp;
    Status status = GetTableMeta(db_name, table_name, db_meta, table_meta, create_timestamp, &table_key);
    if (!...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `GetTimestampFromKey`

```
    const std::string &index_key = drop_index_cmd->index_key_;
    const TxnTimeStamp create_ts = infinity::GetTimestampFromKey(index_key);

```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `gap`

```
                if (base_row_id > exp_begin_row_id) {
                    LOG_WARN(fmt::format("Begin row id: {}, expect begin row id: {}, insert gap:...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `get`

```
    base_txn_store_ = std::make_shared<DumpMemIndexTxnStore>();
    DumpMemIndexTxnStore *txn_store = static_cast<DumpMemIndexTxnStore *>(base_txn_sto...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `get_column_def`

```
            Status status =
                NewCatalog::GetColumnVector(*column_meta, column_meta->get_column_def(), cur_offset + cur_row_cnt, ColumnV...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `got`

```
        if (chunk_index_meta_info.base_row_id_ != start_row_id) {
            UnrecoverableError(fmt::format("Chunk index row alignment error: Expecte...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)


## H

### `HandleWriteResult`

```
        PersistWriteResult result = pm->CurrentObjFinalize();
        handler.HandleWriteResult(result);
    }
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `HasSegmentIndexID`

```
        segment_meta.emplace(segment_id, table_index_meta.table_meta());
        if (!table_index_meta.HasSegmentIndexID(segment_id) && append_range.f...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `HnswBuildType`

```
                new_index_hnsw->encode_type_ = HnswEncodeType::kLVQ;
                if (new_index_hnsw->build_type_ == HnswBuildType::kLSG) {
       ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `HnswEncodeType`

```
                auto *hnsw_index = static_cast<IndexHnsw *>(index_base.get());
                if (hnsw_index->encode_type_ != HnswEncodeType::kPlain)...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `HnswHandlerPtr`

```
                BufferHandle buffer_handle = index_buffer->Load();
                HnswHandlerPtr hnsw_handler = *static_cast<HnswHandlerPtr *>(buffer...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `HnswIndexInMem`

```
        case IndexType::kHnsw: {
            std::shared_ptr<HnswIndexInMem> memory_hnsw_index;
            if (is_null) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `HnswLSGBuilder`

```

            // Compute neighborhood radius by HnswLSGBuilder
            {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `HnswUtil`

```
        case IndexType::kHnsw: {
            auto params = HnswUtil::ParseOptimizeOptions(raw_params);
            if (!params) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `handler`

```
import :column_index_merger;
import :hnsw_handler;
import :bmp_handler;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `happens`

```

    // dump mem index only happens in parallel with read, not write, so no lock is needed.
    switch (index_base->index_type_) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `here`

```

    // Return when there is no mem index to dump.
    if (mem_index == nullptr || mem_index->IsDumping() || (mem_index->GetBaseMemIndex() == nullptr ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `hnsw_handler`

```
import :column_index_merger;
import :hnsw_handler;
import :bmp_handler;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `hnsw_index`

```
            if (params->compress_to_lvq) {
                auto *hnsw_index = static_cast<IndexHnsw *>(index_base.get());
                if (hnsw_ind...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `hnsw_util`

```
import :data_access_state;
import :hnsw_util;
import :bmp_util;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)


## I

### `IDs`

```
    std::vector<SegmentID> *segment_ids_ptr = nullptr;
    std::tie(segment_ids_ptr, status) = table_index_meta->GetSegmentIndexIDs1();
    if (!statu...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `IVFIndexInChunk`

```
            BufferHandle buffer_handle = buffer_obj->Load();
            auto *data_ptr = static_cast<IVFIndexInChunk *>(buffer_handle.GetDataMut());
...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `IVFIndexInMem`

```
        case IndexType::kIVF: {
            std::shared_ptr<IVFIndexInMem> memory_ivf_index;
            if (is_null) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `ImportTxnStore`

```
        case DumpIndexCause::kImport: {
            ImportTxnStore *import_txn_store = static_cast<ImportTxnStore *>(base_txn_store_.get());
         ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `Index`

```

Status NewTxn::DumpMemIndex(const std::string &db_name, const std::string &table_name, const std::string &index_name) {
    Status status;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `IndexBase`

```

    auto [index_base, index_status] = table_index_meta.GetIndexBase();
    if (!index_status.ok()) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `IndexFullText`

```
        case IndexType::kFullText: {
            const auto *index_fulltext = static_cast<const IndexFullText *>(index_base.get());
            std::s...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `IndexHnsw`

```
            if (params->compress_to_lvq) {
                auto *hnsw_index = static_cast<IndexHnsw *>(index_base.get());
                if (hnsw_ind...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `IndexReader`

```

Status NewTxn::GetFullTextIndexReader(const std::string &db_name, const std::string &table_name, std::shared_ptr<IndexReader> &index_reader) {
    st...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `IndexType`

```
    }
    if (index_base->index_type_ == IndexType::kFullText) {
        status = this->OptimizeFtIndex(index_base, segment_index_meta, base_rowid, ro...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `InfinityContext`

```
                std::string base_name = fmt::format("ft_{:016x}", base_row_id.ToUint64());
                std::string full_path = fmt::format("{}/{}"...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `InitParameter`

```
                                  const std::string &index_name,
                                  std::vector<std::unique_ptr<InitParameter>> raw_par...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `InitSegmentIndex`

```

Status NewTxn::InitSegmentIndex(SegmentIndexMeta &segment_index_meta, SegmentMeta &segment_meta) {
    Status status;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `Initialize`

```
        }
        // Initialize base_rowid for the first chunk
        if (iter == chunk_ids.begin()) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `Insert`

```
            auto *data_ptr = static_cast<SecondaryIndexData *>(buffer_handle.GetDataMut());
            data_ptr->InsertMergeData(old_buffers);
      ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `InsertBlockData`

```
            }
            memory_secondary_index->InsertBlockData(block_offset, col, offset, row_cnt);
            break;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `InsertGap`

```
                                         base_row_id - exp_begin_row_id));
                    memory_indexer->InsertGap(base_row_id - exp_begin_row_i...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `InsertLSAvg`

```
                    // Sampling
                    memory_hnsw_index->InsertLSAvg(block_offset, offset, col, row_cnt);
                }
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `InsertMergeData`

```
            auto *data_ptr = static_cast<SecondaryIndexData *>(buffer_handle.GetDataMut());
            data_ptr->InsertMergeData(old_buffers);
      ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `InsertSampleVecs`

```
                    // Sampling
                    size_t block_sample_num = memory_hnsw_index->InsertSampleVecs(max_sample_num, block_offset, offset...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `InsertVecs`

```
            }
            memory_hnsw_index->InsertVecs(block_offset, col, offset, row_cnt);
            break;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `Invalid`

```
        } else {
            return Status::UnexpectedError("Invalid mem index.");
        }
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `Invalidate`

```
                // append will lock mem index mutex first, then table index reader cache mutex.
                segment_index_meta.table_index_meta()....
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `InvalidateFtIndexCache`

```
                // append will lock mem index mutex first, then table index reader cache mutex.
                segment_index_meta.table_index_meta()....
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `Invalidated`

```
            ft_index_cache->Invalidate();
            LOG_TRACE(fmt::format("Invalidated fulltext index cache of table {} during drop index commit", d...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `IsDumping`

```
        std::shared_ptr<MemIndex> mem_index = segment_index_meta.GetMemIndex();
        if (mem_index == nullptr || mem_index->IsDumping() || (mem_ind...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `IsNull`

```
    std::shared_ptr<MemIndex> mem_index = segment_index_meta.GetMemIndex(true);
    bool is_null = mem_index->IsNull();
    LOG_TRACE(fmt::format("New...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `IsRealtime`

```
            auto col_ptr = std::make_shared<ColumnVector>(std::move(col));
            if (index_fulltext->IsRealtime()) {
                std::unique...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `IsReplay`

```
    // Trigger dump if necessary
    if (!this->IsReplay()) {
        size_t row_count = mem_index->GetRowCount();
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `i64`

```
    size_t block_capacity = DEFAULT_BLOCK_CAPACITY;
    i64 mem_index_capacity = InfinityContext::instance().storage()->config()->MemIndexCapacity();
...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `ids`

```
    }
    std::vector<SegmentID> *segment_ids_ptr = nullptr;
    std::tie(segment_ids_ptr, status) = table_index_meta->GetSegmentIndexIDs1();
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `idx`

```
        }
        for (size_t idx = 0; idx < table_id_strs_ptr->size(); ++idx) {
            // const std::string &table_id_str = (*table_id_strs_ptr)...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `implemented`

```
        default: {
            UnrecoverableError("Not implemented yet");
        }
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `import`

```

import :new_txn;
import :new_txn_manager;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `import_txn_store`

```
        case DumpIndexCause::kImport: {
            ImportTxnStore *import_txn_store = static_cast<ImportTxnStore *>(base_txn_store_.get());
         ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `KVInstance`

```

Status NewTxn::PrepareCommitDumpIndex(const WalCmdDumpIndexV2 *dump_index_cmd, KVInstance *kv_instance) {
    const TxnTimeStamp commit_ts = txn_cont...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `KeyEncode`

```
    auto ts_str = std::to_string(commit_ts);
    kv_instance_->Put(KeyEncode::DropTableIndexKey(db_id_str, table_id_str, drop_index_cmd->index_name_, ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `LOG_INFO`

```
            DumpIndexProcessor *dump_index_processor = InfinityContext::instance().storage()->dump_index_processor();
            LOG_INFO(fmt::format...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `LOG_TRACE`

```

    LOG_TRACE(fmt::format("Attempt to optimize the indexes of table: {}.{}", db_name, table_name));

```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `LOG_WARN`

```
        (begin_row_id != RowID() && mem_index->GetBaseMemIndex() != nullptr && begin_row_id != mem_index->GetBaseMemIndex()->GetBeginRowID())) {
     ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `ListIndex`

```

Status NewTxn::ListIndex(const std::string &db_name, const std::string &table_name, std::vector<std::string> &index_names) {
    std::shared_ptr<DBMe...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `Load`

```

            BufferHandle buffer_handle = buffer_obj->Load();
            auto *data_ptr = static_cast<SecondaryIndexData *>(buffer_handle.GetDataMut(...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `LoadFlushedChunkIndex1`

```
    for (const WalChunkIndexInfo &chunk_info : dump_index_cmd->chunk_infos_) {
        status = NewCatalog::LoadFlushedChunkIndex1(segment_index_meta,...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `Loop`

```

        // 3. Loop through all segments and dump each one
        for (SegmentID segment_id : *segment_ids_ptr) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)


## M

### `Make`

```
                }
                memory_hnsw_index = HnswIndexInMem::Make(base_row_id, index_base.get(), column_def);
                mem_index->SetH...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `ManualDumpIndex`

```

Status NewTxn::ManualDumpIndex(const std::string &db_name, const std::string &table_name) {

```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `Mem`

```

Status NewTxn::DumpMemIndex(const std::string &db_name, const std::string &table_name, const std::string &index_name) {
    Status status;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `MemIndex`

```

Status NewTxn::DumpMemIndex(const std::string &db_name, const std::string &table_name, const std::string &index_name) {
    Status status;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `MemIndexCapacity`

```
        size_t row_count = mem_index->GetRowCount();
        size_t row_quota = InfinityContext::instance().config()->MemIndexCapacity();
        if (...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `MemoryIndexer`

```
            const auto *index_fulltext = static_cast<const IndexFullText *>(index_base.get());
            std::shared_ptr<MemoryIndexer> memory_index...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `Merge`

```
            auto *data_ptr = static_cast<SecondaryIndexData *>(buffer_handle.GetDataMut());
            data_ptr->InsertMergeData(old_buffers);
      ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `MetaCache`

```
            }
            MetaCache *meta_cache = table_meta.meta_cache();
            memory_emvb_index->Insert(col, offset, row_cnt, segment_index_m...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)


## N

### `NOTE`

```

    // NOTE: ChunkIndexMetaInfo::term_cnt_ is unstalbe before MemoryIndexer::Dump()!
    ChunkIndexMetaInfo chunk_index_meta_info;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `NewCatalog`

```
    {
        status = NewCatalog::AddNewChunkIndex1(segment_index_meta,
                                               this,
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `NewEMVBIndexInMem`

```
                }
                memory_emvb_index = EMVBIndexInMem::NewEMVBIndexInMem(index_base, column_def, base_row_id);
                memory_e...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `NewIVFIndexInMem`

```
                }
                memory_ivf_index = IVFIndexInMem::NewIVFIndexInMem(column_def.get(), index_base.get(), base_row_id);
               ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `NewSecondaryIndexInMem`

```
                }
                memory_secondary_index = SecondaryIndexInMem::NewSecondaryIndexInMem(column_def, base_row_id);

```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `NewTxn`

```

Status NewTxn::DumpMemIndex(const std::string &db_name, const std::string &table_name, const std::string &index_name) {
    Status status;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `NewTxnManager`

```
Status NewTxn::RestoreTableIndexesFromSnapshot(TableMeta &table_meta, const std::vector<WalCmdCreateIndexV2> &index_cmds, bool is_link_files) {
    //...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `Not`

```
        default: {
            UnrecoverableError("Not implemented yet");
        }
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)


## O

### `Optimize`

```

Status NewTxn::OptimizeAllIndexes() {
    // TxnTimeStamp begin_ts = txn_context_ptr_->begin_ts_;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `OptimizeAllIndexes`

```

Status NewTxn::OptimizeAllIndexes() {
    // TxnTimeStamp begin_ts = txn_context_ptr_->begin_ts_;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `OptimizeFtIndex`

```
    if (index_base->index_type_ == IndexType::kFullText) {
        status = this->OptimizeFtIndex(index_base, segment_index_meta, base_rowid, row_cnt,...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `OptimizeIndex`

```
            SegmentIndexMeta segment_index_meta(segment_id, table_index_meta);
            status = this->OptimizeIndexInner(segment_index_meta, index...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `OptimizeIndexInner`

```
            SegmentIndexMeta segment_index_meta(segment_id, table_index_meta);
            status = this->OptimizeIndexInner(segment_index_meta, index...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `OptimizeIndexTxnStore`

```
    if (base_txn_store_ == nullptr) {
        base_txn_store_ = std::make_shared<OptimizeIndexTxnStore>();
    }
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `OptimizeTableIndexes`

```

            status = this->OptimizeTableIndexes(db_name, table_name);
            if (!status.ok()) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `OptimizeVecIndex`

```
            }
            status = OptimizeVecIndex(index_base, column_def, segment_meta, base_rowid, row_cnt, buffer_obj);
            if (!status.ok...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)


## P

### `ParseBMPOptimizeOptions`

```
        case IndexType::kBMP: {
            std::optional<BMPOptimizeOptions> ret = BMPUtil::ParseBMPOptimizeOptions(raw_params);
            if (!ret...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `ParseOptimizeOptions`

```
        case IndexType::kHnsw: {
            auto params = HnswUtil::ParseOptimizeOptions(raw_params);
            if (!params) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `PersistResultHandler`

```
        // When all data and index is write to disk, try to finalize the
        PersistResultHandler handler(pm);
        PersistWriteResult result =...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `PersistWriteResult`

```
        PersistResultHandler handler(pm);
        PersistWriteResult result = pm->CurrentObjFinalize();
        handler.HandleWriteResult(result);
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `PersistenceManager`

```

    PersistenceManager *pm = InfinityContext::instance().persistence_manager();
    if (pm != nullptr) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `PopMemIndex`

```

    std::shared_ptr<MemIndex> mem_index = segment_index_meta.PopMemIndex();
    if (mem_index != nullptr) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `PopulateEmvbIndexInner`

```
    } else if (index_base->index_type_ == IndexType::kEMVB) {
        Status status = this->PopulateEmvbIndexInner(index_base, *segment_index_meta, se...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `PopulateFtIndexInner`

```
            case IndexType::kFullText: {
                Status status = this->PopulateFtIndexInner(index_base, *segment_index_meta, segment_meta, col...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `PopulateIndex`

```

Status NewTxn::PopulateIndex(const std::string &db_name,
                             const std::string &table_name,
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `PopulateIndexToMem`

```
            case IndexType::kBMP: {
                Status status = this->PopulateIndexToMem(*segment_index_meta, segment_meta, column_id, segment_row...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `PopulateIvfIndexInner`

```
    if (index_base->index_type_ == IndexType::kIVF) {
        Status status = this->PopulateIvfIndexInner(index_base, *segment_index_meta, segment_met...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `PrepareCommitCreateIndex`

```

Status NewTxn::PrepareCommitCreateIndex(WalCmdCreateIndexV2 *create_index_cmd) {
    const TxnTimeStamp commit_ts = txn_context_ptr_->commit_ts_;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `PrepareCommitDropIndex`

```

Status NewTxn::PrepareCommitDropIndex(const WalCmdDropIndexV2 *drop_index_cmd) {
    const std::string &db_id_str = drop_index_cmd->db_id_;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `PrepareCommitDumpIndex`

```

Status NewTxn::PrepareCommitDumpIndex(const WalCmdDumpIndexV2 *dump_index_cmd, KVInstance *kv_instance) {
    const TxnTimeStamp commit_ts = txn_cont...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `PrintAllKeyValue`

```
    // NewTxnManager *new_txn_manager = InfinityContext::instance().storage()->new_txn_manager();
    // new_txn_manager->PrintAllKeyValue();
    u64 ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `Put`

```

    // Put the data into local txn store
    if (base_txn_store_ != nullptr) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)


## R

### `RecoverMemIndex`

```

Status NewTxn::RecoverMemIndex(TableIndexMeta &table_index_meta) {
    Status status;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `Remove`

```
        // To delete deprecated chunk ids
        status = segment_index_meta.RemoveChunkIDs(deprecate_ids);
        if (!status.ok()) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `RemoveChunkIDs`

```
        // To delete deprecated chunk ids
        status = segment_index_meta.RemoveChunkIDs(deprecate_ids);
        if (!status.ok()) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `ReplayAlterIndexByParams`

```

Status NewTxn::ReplayAlterIndexByParams(WalCmdAlterIndexV2 *alter_index_cmd) {
    return AlterIndexByParams(alter_index_cmd->db_name_,
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `ReplayDumpIndex`

```

Status NewTxn::ReplayDumpIndex(WalCmdDumpIndexV2 *dump_index_cmd) {
    Status status;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `RestoreNewChunkIndex1`

```
                std::optional<ChunkIndexMeta> chunk_index_meta;
                status = new_catalog_->RestoreNewChunkIndex1(*segment_index_meta,
    ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `RestoreNewSegmentIndex1`

```
            if (!is_link_files) {
                status = new_catalog_->RestoreNewSegmentIndex1(*table_index_meta, this, segment_index.segment_id_, s...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `RestoreTableIndexesFromSnapshot`

```

Status NewTxn::RestoreTableIndexesFromSnapshot(TableMeta &table_meta, const std::vector<WalCmdCreateIndexV2> &index_cmds, bool is_link_files) {
    /...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `Return`

```

    // Return when there is no mem index to dump.
    if (mem_index == nullptr || mem_index->IsDumping() || (mem_index->GetBaseMemIndex() == nullptr ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `RowID`

```
                            SegmentID segment_id,
                            RowID begin_row_id) {
    Status status;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)


## S

### `Sampling`

```

                    // Sampling
                    size_t block_sample_num = memory_hnsw_index->InsertSampleVecs(max_sample_num, block_offset, offse...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `Save`

```

    buffer_obj->Save();
    if (index_base->index_type_ == IndexType::kHnsw || index_base->index_type_ == IndexType::kBMP) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `SecondaryIndexData`

```
            BufferHandle buffer_handle = buffer_obj->Load();
            auto *data_ptr = static_cast<SecondaryIndexData *>(buffer_handle.GetDataMut()...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `SecondaryIndexInMem`

```
        case IndexType::kSecondary: {
            std::shared_ptr<SecondaryIndexInMem> memory_secondary_index;
            if (is_null) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `Segment`

```
    }
    std::vector<SegmentID> *segment_ids_ptr = nullptr;
    std::tie(segment_ids_ptr, status) = table_index_meta->GetSegmentIndexIDs1();
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `SegmentID`

```
    }
    std::vector<SegmentID> *segment_ids_ptr = nullptr;
    std::tie(segment_ids_ptr, status) = table_index_meta->GetSegmentIndexIDs1();
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `SegmentIndexMeta`

```
    for (SegmentID segment_id : *segment_ids_ptr) {
        SegmentIndexMeta segment_index_meta(segment_id, *table_index_meta);

```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `SegmentMeta`

```
        case IndexType::kIVF: {
            SegmentMeta segment_meta(segment_id, table_meta);
            std::shared_ptr<ColumnDef> column_def;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `SegmentOffset`

```
NewTxn::AppendMemIndex(SegmentIndexMeta &segment_index_meta, BlockID block_id, const ColumnVector &col, BlockOffset offset, BlockOffset row_cnt) {
   ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `SetBMPIndex`

```
                memory_bmp_index = std::make_shared<BMPIndexInMem>(base_row_id, index_base.get(), column_def.get());
                mem_index->SetBMP...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `SetEMVBIndex`

```
                memory_emvb_index->SetSegmentID(table_meta.db_id_str(), table_meta.table_id_str(), segment_index_meta.segment_id());
                m...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `SetFulltextIndex`

```
                need_to_update_ft_segment_ts = true;
                mem_index->SetFulltextIndex(memory_indexer);
            } else {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `SetHnswIndex`

```
                memory_hnsw_index = HnswIndexInMem::Make(base_row_id, index_base.get(), column_def);
                mem_index->SetHnswIndex(memory_hn...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `SetIVFIndex`

```
                memory_ivf_index = IVFIndexInMem::NewIVFIndexInMem(column_def.get(), index_base.get(), base_row_id);
                mem_index->SetIVF...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `SetIndexBase`

```
    if (new_index_base) {
        Status status = table_index_meta.SetIndexBase(new_index_base);
        if (!status.ok()) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `SetIsDumping`

```
        }
        mem_index->SetIsDumping(true);

```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `SetLSGParam`

```

            memory_hnsw_index->SetLSGParam();
        }
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `SetNextChunkID`

```
        ChunkID chunk_id = 0;
        std::tie(chunk_id, status) = segment_index_meta.GetAndSetNextChunkID();
        if (!status.ok()) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `SetNextIndexID`

```
    if (!is_link_files) {
        status = table_meta.SetNextIndexID(std::to_string(max_index_id + 1));
        if (!status.ok()) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `SetSecondaryIndex`

```

                mem_index->SetSecondaryIndex(memory_secondary_index);
            } else {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `SetSegmentID`

```
                memory_emvb_index = EMVBIndexInMem::NewEMVBIndexInMem(index_base, column_def, base_row_id);
                memory_emvb_index->SetSegm...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `Skip`

```
        case IndexType::kFullText: {
            // Skip here. merge finished in `OptimizeFtIndex`
            break;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `Skipping`

```
            if (mem_index == nullptr || mem_index->IsDumping() || (mem_index->GetBaseMemIndex() == nullptr && mem_index->GetEMVBIndex() == nullptr)) {...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `Status`

```

Status NewTxn::DumpMemIndex(const std::string &db_name, const std::string &table_name, const std::string &index_name) {
    Status status;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `Submit`

```
                auto *mem_index_appender = InfinityContext::instance().storage()->mem_index_appender();
                mem_index_appender->Submit(app...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `Successfully`

```

            LOG_INFO(fmt::format("Successfully dumped segment {} to chunk {}", segment_id, chunk_id));
        }
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)


## T

### `TODO`

```
            }
            case IndexType::kDiskAnn: { // TODO
                LOG_WARN("Not implemented yet");
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `TableIndexMeta`

```
    std::shared_ptr<TableMeta> table_meta;
    std::shared_ptr<TableIndexMeta> table_index_meta;
    std::string table_key;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `TableIndexReaderCache`

```
    }
    std::shared_ptr<TableIndexReaderCache> ft_index_cache;
    status = table_meta->GetFtIndexCache(ft_index_cache);
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `TableMeta`

```
    std::shared_ptr<DBMeta> db_meta;
    std::shared_ptr<TableMeta> table_meta;
    std::shared_ptr<TableIndexMeta> table_index_meta;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `ToMmap`

```
        if (buffer_obj->type() != BufferType::kMmap) {
            buffer_obj->ToMmap();
        }
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `ToString`

```
            DumpIndexProcessor *dump_index_processor = InfinityContext::instance().storage()->dump_index_processor();
            LOG_INFO(fmt::format...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `ToUint64`

```
                             segment_id,
                             begin_row_id.ToUint64(),
                             mem_index->IsDumping()));
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `Trigger`

```

    // Trigger dump if necessary
    if (!this->IsReplay()) {
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `TxnTimeStamp`

```
Status NewTxn::OptimizeAllIndexes() {
    // TxnTimeStamp begin_ts = txn_context_ptr_->begin_ts_;
    CatalogMeta catalog_meta(this);
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)


## U

### `UnexpectedError`

```
    if (base_txn_store_ != nullptr) {
        return Status::UnexpectedError("txn store is not null");
    }
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `UnrecoverableError`

```
            if (last_rowid != chunk_info_ptr->base_row_id_) {
                UnrecoverableError("OptimizeIndex: base_row_id is not continuous");
    ...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `Update`

```
    bool is_null = mem_index->IsNull();
    LOG_TRACE(fmt::format("NewTxn::AppendMemIndex UpdateBegin mem_index {:p}, is_null {}", (void *)mem_index.g...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `UpdateBegin`

```
    bool is_null = mem_index->IsNull();
    LOG_TRACE(fmt::format("NewTxn::AppendMemIndex UpdateBegin mem_index {:p}, is_null {}", (void *)mem_index.g...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `UpdateEnd`

```
    }
    mem_index->UpdateEnd();
    LOG_TRACE(fmt::format("NewTxn::AppendMemIndex UpdateEnd mem_index {:p}", (void *)mem_index.get()));
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `UpdateFulltextSegmentTS`

```
        //     TxnTimeStamp commit_ts = this->txn_context_ptr_->commit_ts_;
        //     status = table_index_meta.UpdateFulltextSegmentTS(commit_ts...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `WaitUpdate`

```
    }
    mem_index->WaitUpdate();
    LOG_TRACE(fmt::format("NewTxn::DumpSegmentMemIndex WaitUpdate mem_index {:p}", (void *)mem_index.get()));
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `WalChunkIndexInfo`

```

        std::vector<WalChunkIndexInfo> chunk_infos;
        chunk_infos.emplace_back(chunk_index_meta_info, chunk_id);
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `WalCmdAlterIndexV2`

```

Status NewTxn::ReplayAlterIndexByParams(WalCmdAlterIndexV2 *alter_index_cmd) {
    return AlterIndexByParams(alter_index_cmd->db_name_,
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `WalCmdCreateIndexV2`

```
                             DumpIndexCause dump_index_cause,
                             WalCmdCreateIndexV2 *create_index_cmd_ptr) {
    // Populat...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `WalCmdDropIndexV2`

```

Status NewTxn::PrepareCommitDropIndex(const WalCmdDropIndexV2 *drop_index_cmd) {
    const std::string &db_id_str = drop_index_cmd->db_id_;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `WalCmdDumpIndexV2`

```

Status NewTxn::ReplayDumpIndex(WalCmdDumpIndexV2 *dump_index_cmd) {
    Status status;
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `WalSegmentIndexInfo`

```
        dump_index_cmd.dump_cause_ = DumpIndexCause::kReplayCreateIndex;
        for (const WalSegmentIndexInfo &segment_index_info : create_index_cmd...
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)

### `When`

```
    if (pm != nullptr) {
        // When all data and index is write to disk, try to finalize the
        PersistResultHandler handler(pm);
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_txn_index_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
