# Keywords Index: wal_entry_impl.cpp

**Source:** `src/storage/wal/wal_entry_impl.cpp`
**Total Keywords:** 500

---


## A

### `ADD_COLUMNS_V2`

```
        }
        case WalCommandType::ADD_COLUMNS_V2: {
            std::string db_name = ReadBufAdv<std::string>(ptr);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `ALTER_INDEX_V2`

```
        }
        case WalCommandType::ALTER_INDEX_V2: {
            std::string db_name = ReadBufAdv<std::string>(ptr);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `ALTER_INFO_V2`

```
            break;
        case WalCommandType::ALTER_INFO_V2:
            command = "ALTER_INFO_V2";
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `APPEND_V2`

```
        }
        case WalCommandType::APPEND_V2: {
            std::string db_name = ReadBufAdv<std::string>(ptr);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `Add`

```
            std::string table_key = ReadBufAdv<std::string>(ptr);
            cmd = std::make_shared<WalCmdAddColumnsV2>(db_name, db_id, table_name, t...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `Alter`

```
            }
            cmd = std::make_shared<WalCmdAlterIndexV2>(db_name, db_id, table_name, table_id, index_name, index_id, std::move(params));
 ...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `Append`

```
            std::shared_ptr<DataBlock> block = DataBlock::ReadAdv(ptr, ptr_end - ptr);
            cmd = std::make_shared<WalCmdAppendV2>(std::move(db...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `actual_row_count`

```
    // row_count_ = row_count;
    // actual_row_count_ = -1; // TODO
    row_capacity_ = segment_meta.segment_capacity();
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `actual_row_count_`

```
    // row_count_ = row_count;
    // actual_row_count_ = -1; // TODO
    row_capacity_ = segment_meta.segment_capacity();
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `ate`

```
import internal_types;
import create_index_info;
import statement_common;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `auto`

```
    WriteBufAdv(buf, static_cast<i32>(outline_infos_.size()));
    for (const auto &[idx, off] : outline_infos_) {
        WriteBufAdv(buf, idx);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `BlockID`

```
i32 WalBlockInfo::GetSizeInBytes() const {
    i32 size = sizeof(BlockID) + sizeof(row_count_) + sizeof(row_capacity_);
    size += sizeof(i32) + outl...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `BlockMeta`

```

WalBlockInfo::WalBlockInfo(BlockMeta &block_meta) : block_id_(block_meta.block_id()) {
    Status status;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `back`

```
        BlockMeta block_meta(block_id, segment_meta);
        block_infos_.emplace_back(block_meta);
    }
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `bad`

```
    while (!found_checkpoint && it != wal_list_.end()) {
        i64 bad_offset = i64(-1);
        iter_ = WalEntryIterator::Make(*it, false);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `bad_offset`

```
    while (!found_checkpoint && it != wal_list_.end()) {
        i64 bad_offset = i64(-1);
        iter_ = WalEntryIterator::Make(*it, false);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `base_name`

```
    }
    base_name_ = chunk_info_ptr->base_name_;
    base_rowid_ = chunk_info_ptr->base_row_id_;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `base_name_`

```
    }
    base_name_ = chunk_info_ptr->base_name_;
    base_rowid_ = chunk_info_ptr->base_row_id_;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `base_row_id_`

```
    base_name_ = chunk_info_ptr->base_name_;
    base_rowid_ = chunk_info_ptr->base_row_id_;
    row_count_ = chunk_info_ptr->row_cnt_;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `base_rowid`

```
    base_name_ = chunk_info_ptr->base_name_;
    base_rowid_ = chunk_info_ptr->base_row_id_;
    row_count_ = chunk_info_ptr->row_cnt_;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `base_rowid_`

```
    base_name_ = chunk_info_ptr->base_name_;
    base_rowid_ = chunk_info_ptr->base_row_id_;
    row_count_ = chunk_info_ptr->row_cnt_;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `beg`

```

WalSegmentInfo::WalSegmentInfo(SegmentMeta &segment_meta, TxnTimeStamp begin_ts) : segment_id_(segment_meta.segment_id()) {
    Status status;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `begin`

```

WalSegmentInfo::WalSegmentInfo(SegmentMeta &segment_meta, TxnTimeStamp begin_ts) : segment_id_(segment_meta.segment_id()) {
    Status status;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `begin_ts`

```

WalSegmentInfo::WalSegmentInfo(SegmentMeta &segment_meta, TxnTimeStamp begin_ts) : segment_id_(segment_meta.segment_id()) {
    Status status;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `binary`

```
std::unique_ptr<WalEntryIterator> WalEntryIterator::Make(const std::string &wal_path, bool is_backward) {
    std::ifstream ifs(wal_path.c_str(), std:...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `block`

```
import :crc;
import :data_block;
import :table_def;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `block_`

```
import :logger;
import :block_version;
import :index_defines;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `block_capacity`

```
    Status status;
    row_capacity_ = block_meta.block_capacity();

```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `block_id`

```

WalBlockInfo::WalBlockInfo(BlockMeta &block_meta) : block_id_(block_meta.block_id()) {
    Status status;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `block_id_`

```

WalBlockInfo::WalBlockInfo(BlockMeta &block_meta) : block_id_(block_meta.block_id()) {
    Status status;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `block_ids`

```

WalSegmentInfoV2::WalSegmentInfoV2(SegmentID segment_id, const std::vector<BlockID> &block_ids) : segment_id_(segment_id) { block_ids_ = block_ids; }...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `block_ids_`

```

WalSegmentInfoV2::WalSegmentInfoV2(SegmentID segment_id, const std::vector<BlockID> &block_ids) : segment_id_(segment_id) { block_ids_ = block_ids; }...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `block_ids_ptr`

```

    std::vector<BlockID> *block_ids_ptr = nullptr;
    std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `block_info`

```
WalBlockInfo WalBlockInfo::ReadBufferAdv(const char *&ptr) {
    WalBlockInfo block_info;
    block_info.block_id_ = ReadBufAdv<BlockID>(ptr);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `block_infos_`

```
        BlockMeta block_meta(block_id, segment_meta);
        block_infos_.emplace_back(block_meta);
    }
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;
import :column_meta;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `block_version`

```
import :logger;
import :block_version;
import :index_defines;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `bool`

```

bool WalBlockInfo::operator==(const WalBlockInfo &other) const {
    return block_id_ == other.block_id_ && row_count_ == other.row_count_ && row_cap...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `boost`

```
    header->checksum_ = 0;
    // CRC32IEEE is equivalent to boost::crc_32_type on
    // little-endian machine.
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `break`

```
            cmd = std::make_shared<WalCmdCreateDatabaseV2>(db_name, db_id, db_comment);
            break;
        }
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `buf`

```

void WalBlockInfo::WriteBufferAdv(char *&buf) const {
    WriteBufAdv(buf, block_id_);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `buf_`

```
        assert(off_ > 0);
        const i32 entry_size = ReadBuf<i32>(buf_.data() + off_ - sizeof(i32));
        if ((size_t)entry_size > off_) {
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `buffer_cnt`

```
        auto &outline_info = block_info.outline_infos_[i];
        const auto buffer_cnt = ReadBufAdv<u32>(ptr);
        const auto last_chunk_offset ...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `bytes`

```

WalRestoreIndexV2 WalRestoreIndexV2::ReadBufferAdv(const char *&ptr, i32 max_bytes) {
    const char *const ptr_end = ptr + max_bytes;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)


## C

### `CHECKPOINT`

```
        }
        case WalCommandType::CHECKPOINT: {
            i64 max_commit_ts = ReadBufAdv<i64>(ptr);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `CHECKPOINT_V2`

```
        }
        case WalCommandType::CHECKPOINT_V2: {
            i64 max_commit_ts = ReadBufAdv<i64>(ptr);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `CLEANUP`

```
        }
        case WalCommandType::CLEANUP: {
            i64 timestamp = ReadBufAdv<i64>(ptr);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `CLEAN_UP`

```
        case WalCommandType::CLEANUP:
            command = "CLEAN_UP";
            break;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `COMPACT_V2`

```
        }
        case WalCommandType::COMPACT_V2: {
            std::string db_name = ReadBufAdv<std::string>(ptr);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `CRC32IEEE`

```
    header->checksum_ = 0;
    // CRC32IEEE is equivalent to boost::crc_32_type on
    // little-endian machine.
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `CREATE_DATABASE_V2`

```
    switch (cmd_type) {
        case WalCommandType::CREATE_DATABASE_V2: {
            std::string db_name = ReadBufAdv<std::string>(ptr);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `CREATE_INDEX_V2`

```
        }
        case WalCommandType::CREATE_INDEX_V2: {
            std::string db_name = ReadBufAdv<std::string>(ptr);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `CREATE_TABLE_SNAPSHOT`

```
        }
        case WalCommandType::CREATE_TABLE_SNAPSHOT: {
            std::string db_name = ReadBufAdv<std::string>(ptr);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `CREATE_TABLE_V2`

```
        }
        case WalCommandType::CREATE_TABLE_V2: {
            std::string db_name = ReadBufAdv<std::string>(ptr);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `Calculate`

```

    // Calculate size for segment_infos_
    for (const auto &segment_info : segment_infos_) {
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `Checkpoint`

```
            std::string catalog_name = ReadBufAdv<std::string>(ptr);
            cmd = std::make_shared<WalCmdCheckpoint>(max_commit_ts, catalog_path,...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `ChunkID`

```

WalChunkIndexInfo::WalChunkIndexInfo(const ChunkIndexMetaInfo &chunk_index_meta_info, const ChunkID &chunk_id) : chunk_id_(chunk_id) {
    base_name_...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `ChunkIndexMeta`

```

WalChunkIndexInfo::WalChunkIndexInfo(ChunkIndexMeta &chunk_index_meta) : chunk_id_(chunk_index_meta.chunk_id()) {
    ChunkIndexMetaInfo *chunk_info_...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `ChunkIndexMetaInfo`

```
WalChunkIndexInfo::WalChunkIndexInfo(ChunkIndexMeta &chunk_index_meta) : chunk_id_(chunk_index_meta.chunk_id()) {
    ChunkIndexMetaInfo *chunk_info_p...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `ColumnDef`

```

    std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> column_defs_ptr;
    std::tie(column_defs_ptr, status) = block_meta.segment_meta().table...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `ColumnID`

```
            column_n = ReadBufAdv<i32>(ptr);
            std::vector<ColumnID> column_ids;
            for (i32 i = 0; i < column_n; i++) {
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `ColumnMeta`

```
    for (size_t column_idx = 0; column_idx < column_defs_ptr->size(); ++column_idx) {
        ColumnMeta column_meta(column_idx, block_meta);
        ...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `Columns`

```
            std::string table_key = ReadBufAdv<std::string>(ptr);
            cmd = std::make_shared<WalCmdAddColumnsV2>(db_name, db_id, table_name, t...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `Compact`

```

            cmd = std::make_shared<WalCmdCompactV2>(db_name,
                                                    db_id,
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `CompactInfo`

```

std::string WalCmdCreateDatabaseV2::CompactInfo() const {
    return fmt::format("{}: database: {}, db_id:{}, comment: {}", WalCmd::WalCommandTypeToS...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `Create`

```
            std::string db_comment = ReadBufAdv<std::string>(ptr);
            cmd = std::make_shared<WalCmdCreateDatabaseV2>(db_name, db_id, db_comme...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `c_str`

```
std::unique_ptr<WalEntryIterator> WalEntryIterator::Make(const std::string &wal_path, bool is_backward) {
    std::ifstream ifs(wal_path.c_str(), std:...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `cache_items`

```
std::vector<std::shared_ptr<EraseBaseCache>> WalCmdCreateDatabaseV2::ToCachedMeta(TxnTimeStamp commit_ts) const {
    std::vector<std::shared_ptr<Eras...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `case`

```
    switch (cmd_type) {
        case WalCommandType::CREATE_DATABASE_V2: {
            std::string db_name = ReadBufAdv<std::string>(ptr);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `catalog`

```
            i64 max_commit_ts = ReadBufAdv<i64>(ptr);
            std::string catalog_path = ReadBufAdv<std::string>(ptr);
            std::string cat...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `catalog_name`

```
            std::string catalog_path = ReadBufAdv<std::string>(ptr);
            std::string catalog_name = ReadBufAdv<std::string>(ptr);
            ...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `catalog_name_`

```
i32 WalCmdCheckpoint::GetSizeInBytes() const {
    return sizeof(WalCommandType) + sizeof(max_commit_ts_) + sizeof(i32) + catalog_path_.size() + sizeo...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `catalog_path`

```
            i64 max_commit_ts = ReadBufAdv<i64>(ptr);
            std::string catalog_path = ReadBufAdv<std::string>(ptr);
            std::string cat...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `catalog_path_`

```
i32 WalCmdCheckpoint::GetSizeInBytes() const {
    return sizeof(WalCommandType) + sizeof(max_commit_ts_) + sizeof(i32) + catalog_path_.size() + sizeo...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `char`

```

void WalBlockInfo::WriteBufferAdv(char *&buf) const {
    WriteBufAdv(buf, block_id_);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `check`

```
 *   - size
 *   - checksum
 *   - txn_id
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `checkpoint`

```

bool WalEntry::IsCheckPoint(WalCmdCheckpoint *&last_checkpoint_cmd) const {
    TxnTimeStamp max_commit_ts = 0;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `checkpoint_cmd`

```

bool WalEntry::IsCheckPoint(WalCmdCheckpoint *&last_checkpoint_cmd) const {
    TxnTimeStamp max_commit_ts = 0;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `checksum`

```
 *   - size
 *   - checksum
 *   - txn_id
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `checksum2`

```
        DeferFn defer([&] { header->checksum_ = entry->checksum_; });
        if (const u32 checksum2 = CRC32IEEE::makeCRC(reinterpret_cast<const unsi...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `checksum_`

```
    header->size_ = size;
    header->checksum_ = 0;
    // CRC32IEEE is equivalent to boost::crc_32_type on
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `chunk`

```
import :virtual_store;
import :chunk_index_meta;
import :table_meta;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `chunk_id`

```

WalChunkIndexInfo::WalChunkIndexInfo(ChunkIndexMeta &chunk_index_meta) : chunk_id_(chunk_index_meta.chunk_id()) {
    ChunkIndexMetaInfo *chunk_info_...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `chunk_id_`

```

WalChunkIndexInfo::WalChunkIndexInfo(ChunkIndexMeta &chunk_index_meta) : chunk_id_(chunk_index_meta.chunk_id()) {
    ChunkIndexMetaInfo *chunk_info_...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `chunk_index_info`

```
WalChunkIndexInfo WalChunkIndexInfo::ReadBufferAdv(const char *&ptr) {
    WalChunkIndexInfo chunk_index_info;
    chunk_index_info.chunk_id_ = ReadBu...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `chunk_index_meta`

```
import :virtual_store;
import :chunk_index_meta;
import :table_meta;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `chunk_index_meta_info`

```

WalChunkIndexInfo::WalChunkIndexInfo(const ChunkIndexMetaInfo &chunk_index_meta_info, const ChunkID &chunk_id) : chunk_id_(chunk_id) {
    base_name_...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `chunk_info`

```
WalChunkIndexInfo::WalChunkIndexInfo(ChunkIndexMeta &chunk_index_meta) : chunk_id_(chunk_index_meta.chunk_id()) {
    ChunkIndexMetaInfo *chunk_info_p...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `chunk_info_ptr`

```
WalChunkIndexInfo::WalChunkIndexInfo(ChunkIndexMeta &chunk_index_meta) : chunk_id_(chunk_index_meta.chunk_id()) {
    ChunkIndexMetaInfo *chunk_info_p...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `chunk_infos`

```
    i32 size = sizeof(SegmentID) + sizeof(i32);
    for (const auto &chunk_info : chunk_infos_) {
        size += chunk_info.GetSizeInBytes();
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `chunk_infos_`

```
    i32 size = sizeof(SegmentID) + sizeof(i32);
    for (const auto &chunk_info : chunk_infos_) {
        size += chunk_info.GetSizeInBytes();
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `chunk_n`

```
            SegmentID segment_id = ReadBufAdv<SegmentID>(ptr);
            i32 chunk_n = ReadBufAdv<i32>(ptr);
            std::vector<WalChunkIndexIn...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `chunk_offset`

```
        ColumnMeta column_meta(column_idx, block_meta);
        size_t chunk_offset = 0;
        outline_infos_[column_idx] = {1, chunk_offset};
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `close`

```
    ifs.read(buf.data(), wal_size);
    ifs.close();

```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `cmd`

```
    const char *const ptr_end = ptr + max_bytes;
    std::shared_ptr<WalCmd> cmd = nullptr;
    auto cmd_type = ReadBufAdv<WalCommandType>(ptr);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `cmd1`

```
    for (u32 i = 0; i < this->cmds_.size(); i++) {
        const std::shared_ptr<WalCmd> &cmd1 = this->cmds_[i];
        const std::shared_ptr<WalCmd>...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `cmd2`

```
        const std::shared_ptr<WalCmd> &cmd1 = this->cmds_[i];
        const std::shared_ptr<WalCmd> &cmd2 = other.cmds_[i];
        if (cmd1.get() == ...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `cmd_count`

```
    i32 size = sizeof(WalEntryHeader) + sizeof(i32);
    size_t cmd_count = cmds_.size();
    for (size_t idx = 0; idx < cmd_count; ++idx) {
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `cmd_size`

```
    std::stringstream ss;
    size_t cmd_size = cmds_.size();
    for (size_t idx = 0; idx < cmd_size - 1; ++idx) {
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `cmd_type`

```
    std::shared_ptr<WalCmd> cmd = nullptr;
    auto cmd_type = ReadBufAdv<WalCommandType>(ptr);
    switch (cmd_type) {
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `cmds_`

```
    }
    for (size_t i = 0; i < index_cmds_.size(); i++) {
        if (index_cmds_[i] != other_cmd->index_cmds_[i]) {
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `cnt`

```
        auto &outline_info = block_info.outline_infos_[i];
        const auto buffer_cnt = ReadBufAdv<u32>(ptr);
        const auto last_chunk_offset ...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `column`

```
import :block_meta;
import :column_meta;
import :default_values;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `column_count`

```
    }
    column_count_ = column_defs_ptr->size();

```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `column_count_`

```
    }
    column_count_ = column_defs_ptr->size();

```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `column_def`

```
import data_type;
import column_def;
import serialize;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `column_defs`

```

    std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> column_defs_ptr;
    std::tie(column_defs_ptr, status) = block_meta.segment_meta().table...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `column_defs_`

```

    std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> column_defs_ptr;
    std::tie(column_defs_ptr, status) = block_meta.segment_meta().table...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `column_defs_ptr`

```

    std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> column_defs_ptr;
    std::tie(column_defs_ptr, status) = block_meta.segment_meta().table...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `column_id`

```
    outline_infos_.resize(column_defs_ptr->size());
    for (size_t column_idx = 0; column_idx < column_defs_ptr->size(); ++column_idx) {
        Colu...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `column_ids`

```
            column_n = ReadBufAdv<i32>(ptr);
            std::vector<ColumnID> column_ids;
            for (i32 i = 0; i < column_n; i++) {
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `column_ids_`

```
    return other_cmd != nullptr && db_name_ == other_cmd->db_name_ && db_id_ == other_cmd->db_id_ && table_name_ == other_cmd->table_name_ &&
        ...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `column_idx`

```
    outline_infos_.resize(column_defs_ptr->size());
    for (size_t column_idx = 0; column_idx < column_defs_ptr->size(); ++column_idx) {
        Colu...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `column_idx_list`

```
            i32 column_idx_n = ReadBufAdv<i32>(ptr);
            std::vector<u32> column_idx_list;
            for (i32 i = 0; i < column_idx_n; ++i) ...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `column_idx_list_`

```
    bool res = other_cmd != nullptr && db_name_ == other_cmd->db_name_ && db_id_ == other_cmd->db_id_ && table_name_ == other_cmd->table_name_ &&
    ...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `column_idx_n`

```
            std::string table_id = ReadBufAdv<std::string>(ptr);
            i32 column_idx_n = ReadBufAdv<i32>(ptr);
            std::vector<u32> col...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `column_key`

```
            column_n = ReadBufAdv<i32>(ptr);
            std::vector<std::string> column_keys;
            for (i32 i = 0; i < column_n; i++) {
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `column_keys`

```
            column_n = ReadBufAdv<i32>(ptr);
            std::vector<std::string> column_keys;
            for (i32 i = 0; i < column_n; i++) {
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `column_keys_`

```
           table_id_ == other_cmd->table_id_ && column_names_ == other_cmd->column_names_ && column_ids_ == other_cmd->column_ids_ &&
           table...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `column_meta`

```
import :block_meta;
import :column_meta;
import :default_values;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `column_n`

```
            }
            i32 column_n = ReadBufAdv<i32>(ptr);
            std::vector<std::shared_ptr<ColumnDef>> column_defs;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `column_name`

```
            i32 column_n = ReadBufAdv<i32>(ptr);
            std::vector<std::string> column_names;
            for (i32 i = 0; i < column_n; i++) {
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `column_names`

```
            i32 column_n = ReadBufAdv<i32>(ptr);
            std::vector<std::string> column_names;
            for (i32 i = 0; i < column_n; i++) {
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `column_names_`

```
    return other_cmd != nullptr && db_name_ == other_cmd->db_name_ && db_id_ == other_cmd->db_id_ && table_name_ == other_cmd->table_name_ &&
        ...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `columns`

```
    ss << std::endl;
    ss << "columns: ";
    for (auto &column_def : column_defs_) {
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `command`

```
            for (i32 i = 0; i < index_info_n; ++i) {
                // read in the command type
                ReadBufAdv<WalCommandType>(ptr);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `comment`

```
            std::string db_id = ReadBufAdv<std::string>(ptr);
            std::string db_comment = ReadBufAdv<std::string>(ptr);
            cmd = std...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `commit`

```
        case WalCommandType::CHECKPOINT: {
            i64 max_commit_ts = ReadBufAdv<i64>(ptr);
            std::string catalog_path = ReadBufAdv<std...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `commit_ts`

```
        case WalCommandType::CHECKPOINT: {
            i64 max_commit_ts = ReadBufAdv<i64>(ptr);
            std::string catalog_path = ReadBufAdv<std...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `commit_ts_`

```
    auto other_cmd = dynamic_cast<const WalCmdCheckpoint *>(&other);
    return other_cmd != nullptr && max_commit_ts_ == other_cmd->max_commit_ts_;
}
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `const`

```

bool WalBlockInfo::operator==(const WalBlockInfo &other) const {
    return block_id_ == other.block_id_ && row_count_ == other.row_count_ && row_cap...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `const_cast`

```
    std::shared_ptr<WalEntry> entry = std::make_shared<WalEntry>();
    auto *header = reinterpret_cast<WalEntryHeader *>(const_cast<char *>(ptr));
  ...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `count`

```
bool WalBlockInfo::operator==(const WalBlockInfo &other) const {
    return block_id_ == other.block_id_ && row_count_ == other.row_count_ && row_capa...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `crc`

```
import :wal_entry;
import :crc;
import :data_block;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `crc_32_type`

```
    header->checksum_ = 0;
    // CRC32IEEE is equivalent to boost::crc_32_type on
    // little-endian machine.
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `create`

```
import internal_types;
import create_index_info;
import statement_common;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `create_index_cmd`

```
            std::string table_key = ReadBufAdv<std::string>(ptr);
            auto create_index_cmd = std::make_shared<WalCmdCreateIndexV2>(db_name, d...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `create_index_info`

```
import internal_types;
import create_index_info;
import statement_common;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `create_ts`

```
            std::string db_id = ReadBufAdv<std::string>(ptr);
            TxnTimeStamp create_ts = ReadBufAdv<TxnTimeStamp>(ptr);
            cmd = st...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `create_ts_`

```
    auto other_cmd = dynamic_cast<const WalCmdDropDatabaseV2 *>(&other);
    return other_cmd != nullptr && db_name_ == other_cmd->db_name_ && db_id_ ...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)


## D

### `DELETE_V2`

```
        }
        case WalCommandType::DELETE_V2: {
            std::string db_name = ReadBufAdv<std::string>(ptr);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `DROP_COLUMNS_V2`

```
        }
        case WalCommandType::DROP_COLUMNS_V2: {
            std::string db_name = ReadBufAdv<std::string>(ptr);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `DROP_DATABASE_V2`

```
        }
        case WalCommandType::DROP_DATABASE_V2: {
            std::string db_name = ReadBufAdv<std::string>(ptr);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `DROP_INDEX_V2`

```
        }
        case WalCommandType::DROP_INDEX_V2: {
            std::string db_name = ReadBufAdv<std::string>(ptr);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `DROP_TABLE_V2`

```
        }
        case WalCommandType::DROP_TABLE_V2: {
            std::string db_name = ReadBufAdv<std::string>(ptr);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `DUMP_INDEX_V2`

```
        }
        case WalCommandType::DUMP_INDEX_V2: {
            std::string db_name = ReadBufAdv<std::string>(ptr);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `DataBlock`

```
            }
            std::shared_ptr<DataBlock> block = DataBlock::ReadAdv(ptr, ptr_end - ptr);
            cmd = std::make_shared<WalCmdAppendV2...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `Database`

```
            std::string db_comment = ReadBufAdv<std::string>(ptr);
            cmd = std::make_shared<WalCmdCreateDatabaseV2>(db_name, db_id, db_comme...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `DeferFn`

```
        header->checksum_ = 0;
        DeferFn defer([&] { header->checksum_ = entry->checksum_; });
        if (const u32 checksum2 = CRC32IEEE::make...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `Delete`

```
            }
            cmd = std::make_shared<WalCmdDeleteV2>(db_name, db_id, table_name, table_id, row_ids);
            break;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `DeleteFile`

```
                LOG_WARN(error_msg);
                VirtualStore::DeleteFile(*it);
                ++it;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `Drop`

```
            TxnTimeStamp create_ts = ReadBufAdv<TxnTimeStamp>(ptr);
            cmd = std::make_shared<WalCmdDropDatabaseV2>(db_name, db_id, create_ts...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `Dump`

```
            cmd = std::make_shared<
                WalCmdDumpIndexV2>(db_name, db_id, table_name, table_id, index_name, index_id, segment_id, chunk_i...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `data`

```
import :crc;
import :data_block;
import :table_def;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `data_block`

```
import :crc;
import :data_block;
import :table_def;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `data_type`

```
import statement_common;
import data_type;
import column_def;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `database`

```
std::string WalCmdCreateDatabaseV2::CompactInfo() const {
    return fmt::format("{}: database: {}, db_id:{}, comment: {}", WalCmd::WalCommandTypeToSt...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `db_comment`

```
            std::string db_id = ReadBufAdv<std::string>(ptr);
            std::string db_comment = ReadBufAdv<std::string>(ptr);
            cmd = std...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `db_comment_`

```
    auto other_cmd = dynamic_cast<const WalCmdRestoreDatabaseSnapshot *>(&other);
    if (other_cmd == nullptr || db_name_ != other_cmd->db_name_ || d...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `db_id`

```
            std::string db_name = ReadBufAdv<std::string>(ptr);
            std::string db_id = ReadBufAdv<std::string>(ptr);
            std::string ...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `db_id_`

```
    const auto *other_cmd = dynamic_cast<const WalCmdCreateDatabaseV2 *>(&other);
    return other_cmd != nullptr && db_name_ == other_cmd->db_name_ &...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `db_id_str`

```
    auto other_cmd = dynamic_cast<const WalCmdRestoreDatabaseSnapshot *>(&other);
    if (other_cmd == nullptr || db_name_ != other_cmd->db_name_ || d...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `db_id_str_`

```
    auto other_cmd = dynamic_cast<const WalCmdRestoreDatabaseSnapshot *>(&other);
    if (other_cmd == nullptr || db_name_ != other_cmd->db_name_ || d...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `db_name`

```
        case WalCommandType::CREATE_DATABASE_V2: {
            std::string db_name = ReadBufAdv<std::string>(ptr);
            std::string db_id = Rea...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `db_name_`

```
    const auto *other_cmd = dynamic_cast<const WalCmdCreateDatabaseV2 *>(&other);
    return other_cmd != nullptr && db_name_ == other_cmd->db_name_ &...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `def`

```
import :data_block;
import :table_def;
import :index_base;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `default`

```
import :column_meta;
import :default_values;
import :status;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `default_values`

```
import :column_meta;
import :default_values;
import :status;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `defer`

```
import :infinity_exception;
import :defer_op;
import :logger;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `defer_op`

```
import :infinity_exception;
import :defer_op;
import :logger;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `delete`

```
std::string WalCmdDeleteV2::ToString() const {
    return fmt::format("Delete: db name: {}, db id: {}, table name: {}, table id: {}, delete row count:...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `deleted`

```
std::string WalCmdDeleteV2::CompactInfo() const {
    return fmt::format("{}: database: {}, db_id: {}, table: {}, table_id: {}, deleted: {}",
        ...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `deprecate_ids_`

```
           index_name_ == other_cmd->index_name_ && segment_id_ == other_cmd->segment_id_ && chunk_infos_ == other_cmd->chunk_infos_ &&
           dep...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `deprecate_ts`

```
    index_size_ = chunk_info_ptr->index_size_;
    deprecate_ts_ = UNCOMMIT_TS;
}
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `deprecate_ts_`

```
    index_size_ = chunk_info_ptr->index_size_;
    deprecate_ts_ = UNCOMMIT_TS;
}
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `deprecated`

```
            }
            i32 deprecated_n = ReadBufAdv<i32>(ptr);
            std::vector<SegmentID> deprecated_segment_ids;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `deprecated_n`

```
            }
            i32 deprecated_n = ReadBufAdv<i32>(ptr);
            std::vector<SegmentID> deprecated_segment_ids;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `deprecated_segment_id`

```
            i32 deprecated_n = ReadBufAdv<i32>(ptr);
            std::vector<SegmentID> deprecated_segment_ids;
            for (i32 i = 0; i < deprec...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `deprecated_segment_ids`

```
            i32 deprecated_n = ReadBufAdv<i32>(ptr);
            std::vector<SegmentID> deprecated_segment_ids;
            for (i32 i = 0; i < deprec...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `deprecated_segment_ids_`

```
    if (other_cmd == nullptr || db_name_ != other_cmd->db_name_ || db_id_ != other_cmd->db_id_ || table_name_ != other_cmd->table_name_ ||
        tab...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `dynamic_cast`

```
bool WalCmdCreateDatabaseV2::operator==(const WalCmd &other) const {
    const auto *other_cmd = dynamic_cast<const WalCmdCreateDatabaseV2 *>(&other);...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)


## E

### `ENTRY`

```
    std::stringstream ss;
    ss << "\n======= WAL ENTRY =======" << std::endl;
    ss << "[HEADER]" << std::endl;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `EraseBaseCache`

```

std::vector<std::shared_ptr<EraseBaseCache>> WalCmdDummy::ToCachedMeta(TxnTimeStamp commit_ts) const { return {}; }

```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `else`

```
            // For snapshot, check max_commit_ts
            else if (command->GetType() == WalCommandType::CREATE_TABLE_SNAPSHOT) {
                a...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `emplace_back`

```
        BlockMeta block_meta(block_id, segment_meta);
        block_infos_.emplace_back(block_meta);
    }
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `empty`

```
WalListIterator::WalListIterator(const std::vector<std::string> &wal_list) {
    assert(!wal_list.empty());
    for (size_t i = 0; i < wal_list.size()...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `end`

```
    std::stringstream ss;
    ss << "segment_id: " << segment_id_ << ", block_id count: " << block_ids_.size() << std::endl;
    return std::move(ss)....
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `endian`

```
    // CRC32IEEE is equivalent to boost::crc_32_type on
    // little-endian machine.
    header->checksum_ = CRC32IEEE::makeCRC(reinterpret_cast<cons...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `endl`

```
    std::stringstream ss;
    ss << "segment_id: " << segment_id_ << ", block_id count: " << block_ids_.size() << std::endl;
    return std::move(ss)....
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `entries`

```
std::vector<std::shared_ptr<WalEntry>> WalEntryIterator::GetAllEntries() {
    std::vector<std::shared_ptr<WalEntry>> entries;
    while (HasNext()) {
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `entry`

```

module infinity_core:wal_entry.impl;

```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `entry_size`

```
        assert(off_ > 0);
        const i32 entry_size = ReadBuf<i32>(buf_.data() + off_ - sizeof(i32));
        if ((size_t)entry_size > off_) {
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `equivalent`

```
    header->checksum_ = 0;
    // CRC32IEEE is equivalent to boost::crc_32_type on
    // little-endian machine.
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `error_msg`

```
    if (max_bytes <= 0) {
        std::string error_msg = "ptr goes out of range when reading WalEntry";
        LOG_WARN(error_msg);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)


## F

### `Failed`

```
    if (!status.ok()) {
        UnrecoverableError("Failed to get chunk info from chunk index meta.");
    }
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `For`

```
        if (command->GetType() == WalCommandType::CHECKPOINT_V2 || command->GetType() == WalCommandType::CREATE_TABLE_SNAPSHOT) {
            // For c...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `Found`

```
        if (bad_offset != i64(-1)) {
            std::string error_msg = fmt::format("Found bad wal entry {}@{}", *it, bad_offset);
            LOG_WA...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `failed`

```
    if (!ifs.is_open()) {
        UnrecoverableError("WAL open failed");
    }
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `false`

```
        table_id_ != other_cmd->table_id_ || segment_info_ != other_cmd->segment_info_) {
        return false;
    }
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `file_n`

```
            }
            i32 file_n = ReadBufAdv<i32>(ptr);
            std::vector<std::string> files;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `file_num`

```
    bool found_checkpoint = false;
    size_t file_num = 0;
    auto it = wal_list_.begin();
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `files`

```
            i32 file_n = ReadBufAdv<i32>(ptr);
            std::vector<std::string> files;
            for (i32 i = 0; i < file_n; ++i) {
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `files_`

```
    }
    i32 files_n = ReadBufAdv<i32>(ptr);
    std::vector<std::string> files;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `files_count`

```
std::string WalCmdRestoreTableSnapshot::CompactInfo() const {
    return fmt::format("{}: database: {}, db_id: {}, table: {}, table_id: {}, table_def:...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `files_n`

```
    }
    i32 files_n = ReadBufAdv<i32>(ptr);
    std::vector<std::string> files;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `filesystem`

```
void WalCmdCheckpoint::WriteAdv(char *&buf) const {
    assert(!std::filesystem::path(catalog_path_).is_absolute());
    WriteBufAdv(buf, WalCommandTy...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `first`

```
            for (auto &row_range : row_ranges) {
                row_range.first = ReadBufAdv<RowID>(ptr);
                row_range.second = ReadBufA...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `fmt`

```
        default: {
            UnrecoverableError(fmt::format("UNIMPLEMENTED ReadAdv for WAL command {}", int(cmd_type)));
        }
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `follows`

```
/**
 * An entry is serialized as follows:
 * - WalEntryHeader
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `format`

```
        default: {
            UnrecoverableError(fmt::format("UNIMPLEMENTED ReadAdv for WAL command {}", int(cmd_type)));
        }
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `found`

```
    TxnTimeStamp max_commit_ts = 0;
    bool found = false;
    for (auto &cmd : cmds_) {
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `found_checkpoint`

```
void WalListIterator::PurgeBadEntriesAfterLatestCheckpoint() {
    bool found_checkpoint = false;
    size_t file_num = 0;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `from`

```
    if (!status.ok()) {
        UnrecoverableError("Failed to get chunk info from chunk index meta.");
    }
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `front`

```
    if (!wal_list_.empty())
        iter_ = WalEntryIterator::Make(wal_list_.front(), true);
}
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)


## G

### `GetAllEntries`

```

std::vector<std::shared_ptr<WalEntry>> WalEntryIterator::GetAllEntries() {
    std::vector<std::shared_ptr<WalEntry>> entries;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `GetBlockIDs1`

```
    std::vector<BlockID> *block_ids_ptr = nullptr;
    std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
    if (!status.ok()) {
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `GetChunkInfo`

```
    ChunkIndexMetaInfo *chunk_info_ptr = nullptr;
    Status status = chunk_index_meta.GetChunkInfo(chunk_info_ptr);
    if (!status.ok()) {
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `GetColumnDefs`

```
    std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> column_defs_ptr;
    std::tie(column_defs_ptr, status) = block_meta.segment_meta().table_...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `GetEntryByIndex`

```

std::shared_ptr<WalEntry> WalEntryIterator::GetEntryByIndex(i64 index) {
    i64 count = 0;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `GetOffset`

```
            } else {
                bad_offset = iter_->GetOffset();
                break;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `GetSizeInBytes`

```

i32 WalBlockInfo::GetSizeInBytes() const {
    i32 size = sizeof(BlockID) + sizeof(row_count_) + sizeof(row_capacity_);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `GetType`

```

std::string WalCmdCleanup::ToString() const { return fmt::format("{}: timestamp: {}", WalCmd::WalCommandTypeToString(GetType()), timestamp_); }

```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `get`

```
    if (!status.ok()) {
        UnrecoverableError("Failed to get chunk info from chunk index meta.");
    }
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `goes`

```
    if (max_bytes < 0) {
        UnrecoverableError(fmt::format("ptr goes out of range when reading WalCmd: {}", WalCmd::WalCommandTypeToString(cmd_ty...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)


## H

### `HEADER`

```
    ss << "\n======= WAL ENTRY =======" << std::endl;
    ss << "[HEADER]" << std::endl;
    ss << "txn id: " << txn_id_ << std::endl;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `HasNext`

```
    i64 count = 0;
    while (HasNext()) {
        if (count == index) {
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `header`

```
    WriteBufAdv(ptr, size);
    auto *header = (WalEntryHeader *)saved_ptr;
    header->size_ = size;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)


## I

### `IMPORT_V2`

```
        }
        case WalCommandType::IMPORT_V2: {
            std::string db_name = ReadBufAdv<std::string>(ptr);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `INVALID`

```
    switch (type) {
        case WalCommandType::INVALID:
            command = "INVALID";
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `Import`

```
            WalSegmentInfo segment_info = WalSegmentInfo::ReadBufferAdv(ptr);
            cmd = std::make_shared<WalCmdImportV2>(db_name, db_id, table...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `Index`

```

WalChunkIndexInfo::WalChunkIndexInfo(ChunkIndexMeta &chunk_index_meta) : chunk_id_(chunk_index_meta.chunk_id()) {
    ChunkIndexMetaInfo *chunk_info_...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `IndexBase`

```
    std::string index_id = ReadBufAdv<std::string>(ptr);
    std::shared_ptr<IndexBase> index_base = IndexBase::ReadAdv(ptr, ptr_end - ptr);
    std::...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `InitParameter`

```
            auto param_n = ReadBufAdv<i32>(ptr);
            std::vector<std::unique_ptr<InitParameter>> params;
            for (i32 i = 0; i < param...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `IsCheckPoint`

```

bool WalEntry::IsCheckPoint(WalCmdCheckpoint *&last_checkpoint_cmd) const {
    TxnTimeStamp max_commit_ts = 0;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `IsCheckPointOrSnapshot`

```

bool WalEntry::IsCheckPointOrSnapshot(WalCmd *&cmd) const {
    TxnTimeStamp max_commit_ts = 0;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `IsGood`

```

bool WalEntryIterator::IsGood() const { return (is_backward_ && off_ == 0) || (!is_backward_ && off_ == buf_.size()); }

```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `i32`

```

i32 WalBlockInfo::GetSizeInBytes() const {
    i32 size = sizeof(BlockID) + sizeof(row_count_) + sizeof(row_capacity_);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `i64`

```
        case WalCommandType::CHECKPOINT: {
            i64 max_commit_ts = ReadBufAdv<i64>(ptr);
            std::string catalog_path = ReadBufAdv<std...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `ids`

```

WalSegmentInfoV2::WalSegmentInfoV2(SegmentID segment_id, const std::vector<BlockID> &block_ids) : segment_id_(segment_id) { block_ids_ = block_ids; }...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `idx`

```
    outline_infos_.resize(column_defs_ptr->size());
    for (size_t column_idx = 0; column_idx < column_defs_ptr->size(); ++column_idx) {
        Colu...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `ifs`

```
std::unique_ptr<WalEntryIterator> WalEntryIterator::Make(const std::string &wal_path, bool is_backward) {
    std::ifstream ifs(wal_path.c_str(), std:...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `ifstream`

```
std::unique_ptr<WalEntryIterator> WalEntryIterator::Make(const std::string &wal_path, bool is_backward) {
    std::ifstream ifs(wal_path.c_str(), std:...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `import`

```

import :wal_entry;
import :crc;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `index`

```
import :table_def;
import :index_base;
import :infinity_exception;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `index_base`

```
import :table_def;
import :index_base;
import :infinity_exception;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `index_base_`

```
bool WalRestoreIndexV2::operator==(const WalRestoreIndexV2 &other) const {
    return index_id_ == other.index_id_ && index_base_ == other.index_base_...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `index_cmd`

```
            std::string table_key = ReadBufAdv<std::string>(ptr);
            auto create_index_cmd = std::make_shared<WalCmdCreateIndexV2>(db_name, d...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `index_cmds`

```
            i32 index_info_n = ReadBufAdv<i32>(ptr);
            std::vector<WalCmdCreateIndexV2> index_cmds;
            for (i32 i = 0; i < index_in...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `index_cmds_`

```
    }
    for (size_t i = 0; i < index_cmds_.size(); i++) {
        if (index_cmds_[i] != other_cmd->index_cmds_[i]) {
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `index_count`

```

            i32 index_count = ReadBufAdv<i32>(ptr);
            std::vector<std::string> index_names;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `index_defines`

```
import :block_version;
import :index_defines;
import :infinity_context;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `index_id`

```
bool WalRestoreIndexV2::operator==(const WalRestoreIndexV2 &other) const {
    return index_id_ == other.index_id_ && index_base_ == other.index_base_...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `index_id_`

```
bool WalRestoreIndexV2::operator==(const WalRestoreIndexV2 &other) const {
    return index_id_ == other.index_id_ && index_base_ == other.index_base_...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `index_ids`

```
            index_count = ReadBufAdv<i32>(ptr);
            std::vector<std::string> index_ids;
            for (i32 i = 0; i < index_count; ++i) {
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `index_ids_`

```

    if (other_cmd->index_names_ != index_names_ || other_cmd->index_ids_ != index_ids_) {
        return false;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `index_info_n`

```
            }
            i32 index_info_n = ReadBufAdv<i32>(ptr);
            std::vector<WalCmdCreateIndexV2> index_cmds;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `index_key`

```
            TxnTimeStamp create_ts = ReadBufAdv<TxnTimeStamp>(ptr);
            std::string index_key = ReadBufAdv<std::string>(ptr);
            cmd ...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `index_key_`

```
           table_id_ == other_cmd->table_id_ && index_name_ == other_cmd->index_name_ && create_ts_ == other_cmd->create_ts_ &&
           index_key_ ...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `index_name`

```
            std::string table_id = ReadBufAdv<std::string>(ptr);
            std::string index_name = ReadBufAdv<std::string>(ptr);
            std::s...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `index_name_`

```
    return other_cmd != nullptr && db_name_ == other_cmd->db_name_ && db_id_ == other_cmd->db_id_ && table_name_ == other_cmd->table_name_ &&
        ...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `index_names`

```
            i32 index_count = ReadBufAdv<i32>(ptr);
            std::vector<std::string> index_names;
            for (i32 i = 0; i < index_count; ++i...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `index_names_`

```

    if (other_cmd->index_names_ != index_names_ || other_cmd->index_ids_ != index_ids_) {
        return false;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `index_size`

```
    term_count_ = chunk_info_ptr->term_cnt_;
    index_size_ = chunk_info_ptr->index_size_;
    deprecate_ts_ = UNCOMMIT_TS;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `index_size_`

```
    term_count_ = chunk_info_ptr->term_cnt_;
    index_size_ = chunk_info_ptr->index_size_;
    deprecate_ts_ = UNCOMMIT_TS;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `indexes`

```
    ss << "table id: " << table_id_ << std::endl;
    ss << "indexes: ";
    for (const std::string &index_name : index_names_) {
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:wal_entry.impl;

```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `infinity_context`

```
import :index_defines;
import :infinity_context;
import :virtual_store;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:wal_entry.impl;

```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `infinity_exception`

```
import :index_base;
import :infinity_exception;
import :defer_op;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `info`

```
import internal_types;
import create_index_info;
import statement_common;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `infos`

```
    }
    outline_infos_.resize(column_defs_ptr->size());
    for (size_t column_idx = 0; column_idx < column_defs_ptr->size(); ++column_idx) {
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `int`

```

import internal_types;
import create_index_info;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import create_index_info;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `ios`

```
std::unique_ptr<WalEntryIterator> WalEntryIterator::Make(const std::string &wal_path, bool is_backward) {
    std::ifstream ifs(wal_path.c_str(), std:...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `is_absolute`

```
void WalCmdCheckpoint::WriteAdv(char *&buf) const {
    assert(!std::filesystem::path(catalog_path_).is_absolute());
    WriteBufAdv(buf, WalCommandTy...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `is_backward`

```

std::unique_ptr<WalEntryIterator> WalEntryIterator::Make(const std::string &wal_path, bool is_backward) {
    std::ifstream ifs(wal_path.c_str(), std...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `is_backward_`

```
std::shared_ptr<WalEntry> WalEntryIterator::Next() {
    if (is_backward_) {
        assert(off_ > 0);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `is_open`

```
    std::ifstream ifs(wal_path.c_str(), std::ios::binary | std::ios::ate);
    if (!ifs.is_open()) {
        UnrecoverableError("WAL open failed");
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `iter_`

```
    if (!wal_list_.empty())
        iter_ = WalEntryIterator::Make(wal_list_.front(), true);
}
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `key`

```
            TxnTimeStamp create_ts = ReadBufAdv<TxnTimeStamp>(ptr);
            std::string table_key = ReadBufAdv<std::string>(ptr);
            cmd ...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `keys`

```
            column_n = ReadBufAdv<i32>(ptr);
            std::vector<std::string> column_keys;
            for (i32 i = 0; i < column_n; i++) {
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `LOG_INFO`

```
        if (command->GetType() == WalCommandType::CLEANUP) {
            LOG_INFO("CLEANUP command found");
        }
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `LOG_WARN`

```
        std::string error_msg = "ptr goes out of range when reading WalEntry";
        LOG_WARN(error_msg);
        return nullptr;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `last_checkpoint_cmd`

```

bool WalEntry::IsCheckPoint(WalCmdCheckpoint *&last_checkpoint_cmd) const {
    TxnTimeStamp max_commit_ts = 0;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `last_chunk_offset`

```
        const auto buffer_cnt = ReadBufAdv<u32>(ptr);
        const auto last_chunk_offset = ReadBufAdv<u64>(ptr);
        outline_info = {buffer_cnt,...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `little`

```
    // CRC32IEEE is equivalent to boost::crc_32_type on
    // little-endian machine.
    header->checksum_ = CRC32IEEE::makeCRC(reinterpret_cast<cons...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `log`

```
import :defer_op;
import :logger;
import :block_version;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `logger`

```
import :defer_op;
import :logger;
import :block_version;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)


## M

### `Make`

```

std::unique_ptr<WalEntryIterator> WalEntryIterator::Make(const std::string &wal_path, bool is_backward) {
    std::ifstream ifs(wal_path.c_str(), std...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `MetaEraseDbCache`

```
    std::vector<std::shared_ptr<EraseBaseCache>> cache_items;
    cache_items.push_back(std::make_shared<MetaEraseDbCache>(db_name_));
    return cach...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `MetaEraseIndexCache`

```
    cache_items.push_back(std::make_shared<MetaEraseTableCache>(std::stoull(db_id_), table_name_));
    cache_items.push_back(std::make_shared<MetaEra...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `MetaEraseTableCache`

```
    cache_items.push_back(std::make_shared<MetaEraseDbCache>(db_name_));
    cache_items.push_back(std::make_shared<MetaEraseTableCache>(std::stoull(d...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `machine`

```
    // CRC32IEEE is equivalent to boost::crc_32_type on
    // little-endian machine.
    header->checksum_ = CRC32IEEE::makeCRC(reinterpret_cast<cons...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `make_shared`

```
            std::string db_comment = ReadBufAdv<std::string>(ptr);
            cmd = std::make_shared<WalCmdCreateDatabaseV2>(db_name, db_id, db_comme...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `make_unique`

```

    return std::make_unique<WalEntryIterator>(std::move(buf), wal_size, is_backward);
}
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `max`

```

WalRestoreIndexV2 WalRestoreIndexV2::ReadBufferAdv(const char *&ptr, i32 max_bytes) {
    const char *const ptr_end = ptr + max_bytes;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `max_bytes`

```

WalRestoreIndexV2 WalRestoreIndexV2::ReadBufferAdv(const char *&ptr, i32 max_bytes) {
    const char *const ptr_end = ptr + max_bytes;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `max_commit_ts`

```
        case WalCommandType::CHECKPOINT: {
            i64 max_commit_ts = ReadBufAdv<i64>(ptr);
            std::string catalog_path = ReadBufAdv<std...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `max_commit_ts_`

```
    auto other_cmd = dynamic_cast<const WalCmdCheckpoint *>(&other);
    return other_cmd != nullptr && max_commit_ts_ == other_cmd->max_commit_ts_;
}
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `memcpy`

```
    char *const saved_ptr = ptr;
    std::memcpy(ptr, this, sizeof(WalEntryHeader));
    ptr += sizeof(WalEntryHeader);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `message`

```
    if (!status.ok()) {
        UnrecoverableError(status.message());
    }
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `meta`

```
import :virtual_store;
import :chunk_index_meta;
import :table_meta;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `meta_cache`

```
import :status;
import :meta_cache;

```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `move`

```
    ss << "]";
    return std::move(ss).str();
}
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)


## N

### `Next`

```

std::shared_ptr<WalEntry> WalEntryIterator::Next() {
    if (is_backward_) {
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `new`

```

            i32 new_segment_n = ReadBufAdv<i32>(ptr);
            std::vector<WalSegmentInfo> new_segment_infos;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `new_seg_info`

```
    ss << "new segment: ";
    for (auto &new_seg_info : new_segment_infos_) {
        ss << new_seg_info.ToString() << " | ";
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `new_segment_infos`

```
            i32 new_segment_n = ReadBufAdv<i32>(ptr);
            std::vector<WalSegmentInfo> new_segment_infos;
            for (i32 i = 0; i < new_s...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `new_segment_infos_`

```
    size += sizeof(i32);
    for (const auto &segment_info : this->new_segment_infos_) {
        size += segment_info.GetSizeInBytes();
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `new_segment_n`

```

            i32 new_segment_n = ReadBufAdv<i32>(ptr);
            std::vector<WalSegmentInfo> new_segment_infos;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `new_table_name`

```
            std::string table_id = ReadBufAdv<std::string>(ptr);
            std::string new_table_name = ReadBufAdv<std::string>(ptr);
            st...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `new_table_name_`

```
    return other_cmd != nullptr && db_name_ == other_cmd->db_name_ && db_id_ == other_cmd->db_id_ && table_name_ == other_cmd->table_name_ &&
        ...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `next_outline_idxes`

```
    ss << "block_id: " << block_id_ << ", row_count: " << row_count_ << ", row_capacity: " << row_capacity_;
    ss << ", next_outline_idxes: [";
    ...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `nullptr`

```

    std::vector<BlockID> *block_ids_ptr = nullptr;
    std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `number`

```
 *   - commit_ts
 * - number of WalCmd
 *   - (repeated) WalCmd
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `off`

```
        ColumnMeta column_meta(column_idx, block_meta);
        size_t chunk_offset = 0;
        outline_infos_[column_idx] = {1, chunk_offset};
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `off_`

```
    if (is_backward_) {
        assert(off_ > 0);
        const i32 entry_size = ReadBuf<i32>(buf_.data() + off_ - sizeof(i32));
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `old`

```
            }
            i32 old_chunk_n = ReadBufAdv<i32>(ptr);
            std::vector<ChunkID> old_chunk_ids;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `old_chunk_ids`

```
            i32 old_chunk_n = ReadBufAdv<i32>(ptr);
            std::vector<ChunkID> old_chunk_ids;
            for (i32 i = 0; i < old_chunk_n; ++i) ...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `old_chunk_n`

```
            }
            i32 old_chunk_n = ReadBufAdv<i32>(ptr);
            std::vector<ChunkID> old_chunk_ids;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `old_table_key`

```
            std::string new_table_name = ReadBufAdv<std::string>(ptr);
            std::string old_table_key = ReadBufAdv<std::string>(ptr);
         ...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `old_table_key_`

```
    return other_cmd != nullptr && db_name_ == other_cmd->db_name_ && db_id_ == other_cmd->db_id_ && table_name_ == other_cmd->table_name_ &&
        ...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `old_talbe_key`

```
std::string WalCmdRenameTableV2::CompactInfo() const {
    return fmt::format("{}: database: {}, db_id: {}, table: {}, table_id: {}, old_talbe_key: {}...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `open`

```
    std::ifstream ifs(wal_path.c_str(), std::ios::binary | std::ios::ate);
    if (!ifs.is_open()) {
        UnrecoverableError("WAL open failed");
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `operator`

```

bool WalBlockInfo::operator==(const WalBlockInfo &other) const {
    return block_id_ == other.block_id_ && row_count_ == other.row_count_ && row_cap...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `other`

```

bool WalBlockInfo::operator==(const WalBlockInfo &other) const {
    return block_id_ == other.block_id_ && row_count_ == other.row_count_ && row_cap...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `other_cmd`

```
bool WalCmdCreateDatabaseV2::operator==(const WalCmd &other) const {
    const auto *other_cmd = dynamic_cast<const WalCmdCreateDatabaseV2 *>(&other);...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `out`

```
    }
    outline_infos_.resize(column_defs_ptr->size());
    for (size_t column_idx = 0; column_idx < column_defs_ptr->size(); ++column_idx) {
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `outline_buffer_group_`

```
    for (size_t i = 0; i < outline_infos_.size(); i++) {
        ss << "outline_buffer_group_" << i << ": (";
        const auto &[idx, off] = outline...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `outline_info`

```
    }
    outline_infos_.resize(column_defs_ptr->size());
    for (size_t column_idx = 0; column_idx < column_defs_ptr->size(); ++column_idx) {
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `outline_infos_`

```
    }
    outline_infos_.resize(column_defs_ptr->size());
    for (size_t column_idx = 0; column_idx < column_defs_ptr->size(); ++column_idx) {
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)


## P

### `PurgeBadEntriesAfterLatestCheckpoint`

```
    }
    PurgeBadEntriesAfterLatestCheckpoint();
    if (!wal_list_.empty())
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `pad`

```
    }
    size += sizeof(i32); // pad
    return size;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `pair`

```
            i32 count = ReadBufAdv<i32>(ptr);
            std::vector<std::pair<RowID, u64>> row_ranges(count);
            for (auto &row_range : row...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `param`

```
            std::string index_id = ReadBufAdv<std::string>(ptr);
            auto param_n = ReadBufAdv<i32>(ptr);
            std::vector<std::unique_...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `param_n`

```
            std::string index_id = ReadBufAdv<std::string>(ptr);
            auto param_n = ReadBufAdv<i32>(ptr);
            std::vector<std::unique_...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `param_ptr`

```
    ss << "index parameter: ";
    for (auto &param_ptr : params_) {
        ss << param_ptr->ToString() << " | ";
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `parameter`

```
    ss << "index id: " << index_id_ << std::endl;
    ss << "index parameter: ";
    for (auto &param_ptr : params_) {
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `params`

```
            auto param_n = ReadBufAdv<i32>(ptr);
            std::vector<std::unique_ptr<InitParameter>> params;
            for (i32 i = 0; i < param...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `params_`

```
           table_id_ == other_cmd->table_id_ && index_name_ == other_cmd->index_name_ && index_id_ == other_cmd->index_id_ &&
           params_ == ot...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `path`

```
            i64 max_commit_ts = ReadBufAdv<i64>(ptr);
            std::string catalog_path = ReadBufAdv<std::string>(ptr);
            std::string cat...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `pop_front`

```
                for (size_t i = 0; i <= file_num; ++i) {
                    wal_list_.pop_front();
                }
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `ptr`

```

    std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> column_defs_ptr;
    std::tie(column_defs_ptr, status) = block_meta.segment_meta().table...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `ptr_end`

```
WalRestoreIndexV2 WalRestoreIndexV2::ReadBufferAdv(const char *&ptr, i32 max_bytes) {
    const char *const ptr_end = ptr + max_bytes;
    std::string...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `push_back`

```
    for (i32 i = 0; i < count; i++) {
        segment_info.block_infos_.push_back(WalBlockInfo::ReadBufferAdv(ptr));
    }
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)


## R

### `RENAME_TABLE_V2`

```
        }
        case WalCommandType::RENAME_TABLE_V2: {
            std::string db_name = ReadBufAdv<std::string>(ptr);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `RESTORE_DATABASE_SNAPSHOT`

```
        }
        case WalCommandType::RESTORE_DATABASE_SNAPSHOT: {
            std::string db_name = ReadBufAdv<std::string>(ptr);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `RESTORE_TABLE_SNAPSHOT`

```
        }
        case WalCommandType::RESTORE_TABLE_SNAPSHOT: {
            std::string db_name = ReadBufAdv<std::string>(ptr);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `ReadAdv`

```
    std::string index_id = ReadBufAdv<std::string>(ptr);
    std::shared_ptr<IndexBase> index_base = IndexBase::ReadAdv(ptr, ptr_end - ptr);
    std::...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `ReadBuf`

```

WalBlockInfo WalBlockInfo::ReadBufferAdv(const char *&ptr) {
    WalBlockInfo block_info;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `ReadBufAdv`

```
    WalBlockInfo block_info;
    block_info.block_id_ = ReadBufAdv<BlockID>(ptr);
    block_info.row_count_ = ReadBufAdv<u16>(ptr);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `ReadBufferAdv`

```

WalBlockInfo WalBlockInfo::ReadBufferAdv(const char *&ptr) {
    WalBlockInfo block_info;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `Remove`

```
            if (bad_offset == 0) {
                error_msg = fmt::format("Remove wal log {}", *it);
                LOG_WARN(error_msg);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `Rename`

```
            std::string old_table_key = ReadBufAdv<std::string>(ptr);
            cmd = std::make_shared<WalCmdRenameTableV2>(db_name, db_id, table_na...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `RowID`

```
    chunk_index_info.base_name_ = ReadBufAdv<std::string>(ptr);
    chunk_index_info.base_rowid_ = ReadBufAdv<RowID>(ptr);
    chunk_index_info.row_co...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `range`

```
            i32 count = ReadBufAdv<i32>(ptr);
            std::vector<std::pair<RowID, u64>> row_ranges(count);
            for (auto &row_range : row...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `read`

```
            for (i32 i = 0; i < index_info_n; ++i) {
                // read in the command type
                ReadBufAdv<WalCommandType>(ptr);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `reading`

```
    if (max_bytes < 0) {
        UnrecoverableError(fmt::format("ptr goes out of range when reading WalCmd: {}", WalCmd::WalCommandTypeToString(cmd_ty...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `reinterpret_cast`

```
    // little-endian machine.
    header->checksum_ = CRC32IEEE::makeCRC(reinterpret_cast<const unsigned char *>(saved_ptr), size);
}
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `repeated`

```
 * - number of WalCmd
 *   - (repeated) WalCmd
 * - 4 bytes pad
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `reset`

```
    }
    iter_.reset();
}
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `resize`

```
    }
    outline_infos_.resize(column_defs_ptr->size());
    for (size_t column_idx = 0; column_idx < column_defs_ptr->size(); ++column_idx) {
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `restore_table_n`

```
            std::string db_comment = ReadBufAdv<std::string>(ptr);
            i32 restore_table_n = ReadBufAdv<i32>(ptr);
            std::vector<Wal...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `restore_table_wal_cmd`

```
            i32 restore_table_n = ReadBufAdv<i32>(ptr);
            std::vector<WalCmdRestoreTableSnapshot> restore_table_wal_cmds;
            for (i...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `restore_table_wal_cmds`

```
            i32 restore_table_n = ReadBufAdv<i32>(ptr);
            std::vector<WalCmdRestoreTableSnapshot> restore_table_wal_cmds;
            for (i...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `restore_table_wal_cmds_`

```
    if (other_cmd == nullptr || db_name_ != other_cmd->db_name_ || db_id_str_ != other_cmd->db_id_str_ || db_comment_ != other_cmd->db_comment_ ||
   ...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `return`

```
bool WalBlockInfo::operator==(const WalBlockInfo &other) const {
    return block_id_ == other.block_id_ && row_count_ == other.row_count_ && row_capa...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `reverse`

```
    if (is_backward_) {
        std::reverse(entries.begin(), entries.end());
    }
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `row`

```
    Status status;
    row_capacity_ = block_meta.block_capacity();

```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `row_capacity`

```
    Status status;
    row_capacity_ = block_meta.block_capacity();

```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `row_capacity_`

```
    Status status;
    row_capacity_ = block_meta.block_capacity();

```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `row_cnt_`

```
    base_rowid_ = chunk_info_ptr->base_row_id_;
    row_count_ = chunk_info_ptr->row_cnt_;
    term_count_ = chunk_info_ptr->term_cnt_;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `row_count`

```
bool WalBlockInfo::operator==(const WalBlockInfo &other) const {
    return block_id_ == other.block_id_ && row_count_ == other.row_count_ && row_capa...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `row_count_`

```
bool WalBlockInfo::operator==(const WalBlockInfo &other) const {
    return block_id_ == other.block_id_ && row_count_ == other.row_count_ && row_capa...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `row_id`

```
    base_name_ = chunk_info_ptr->base_name_;
    base_rowid_ = chunk_info_ptr->base_row_id_;
    row_count_ = chunk_info_ptr->row_cnt_;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `row_ids`

```
            i32 cnt = ReadBufAdv<i32>(ptr);
            std::vector<RowID> row_ids;
            for (i32 i = 0; i < cnt; ++i) {
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `row_ids_`

```
    if (other_cmd == nullptr || db_name_ != other_cmd->db_name_ || db_id_ != other_cmd->db_id_ || table_name_ != other_cmd->table_name_ ||
        tab...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `row_range`

```
            i32 count = ReadBufAdv<i32>(ptr);
            std::vector<std::pair<RowID, u64>> row_ranges(count);
            for (auto &row_range : row...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `row_ranges`

```
            i32 count = ReadBufAdv<i32>(ptr);
            std::vector<std::pair<RowID, u64>> row_ranges(count);
            for (auto &row_range : row...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `row_ranges_`

```
    if (other_cmd == nullptr || db_name_ != other_cmd->db_name_ || db_id_ != other_cmd->db_id_ || table_name_ != other_cmd->table_name_ ||
        tab...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `SegmentID`

```

WalSegmentInfoV2::WalSegmentInfoV2(SegmentID segment_id, const std::vector<BlockID> &block_ids) : segment_id_(segment_id) { block_ids_ = block_ids; }...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `SegmentMeta`

```

WalSegmentInfo::WalSegmentInfo(SegmentMeta &segment_meta, TxnTimeStamp begin_ts) : segment_id_(segment_meta.segment_id()) {
    Status status;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `Serialize`

```
    WriteBufAdv(buf, index_id_);
    WriteBufAdv(buf, index_base_->Serialize());
    WriteBufAdv(buf, static_cast<i32>(segment_index_infos_.size()));
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `Status`

```
WalBlockInfo::WalBlockInfo(BlockMeta &block_meta) : block_id_(block_meta.block_id()) {
    Status status;
    row_capacity_ = block_meta.block_capacit...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `saved_ptr`

```
void WalEntry::WriteAdv(char *&ptr) const {
    char *const saved_ptr = ptr;
    std::memcpy(ptr, this, sizeof(WalEntryHeader));
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `second`

```
                row_range.first = ReadBufAdv<RowID>(ptr);
                row_range.second = ReadBufAdv<u64>(ptr);
            }
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `seekg`

```
    std::vector<char> buf(wal_size);
    ifs.seekg(0, std::ios::beg);
    ifs.read(buf.data(), wal_size);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `segment`

```
import :table_meta;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `segment_capacity`

```
    // actual_row_count_ = -1; // TODO
    row_capacity_ = segment_meta.segment_capacity();
}
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `segment_count`

```
std::string WalCmdRestoreTableSnapshot::CompactInfo() const {
    return fmt::format("{}: database: {}, db_id: {}, table: {}, table_id: {}, table_def:...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `segment_id`

```

WalSegmentInfoV2::WalSegmentInfoV2(SegmentID segment_id, const std::vector<BlockID> &block_ids) : segment_id_(segment_id) { block_ids_ = block_ids; }...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `segment_id_`

```

WalSegmentInfoV2::WalSegmentInfoV2(SegmentID segment_id, const std::vector<BlockID> &block_ids) : segment_id_(segment_id) { block_ids_ = block_ids; }...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `segment_index_info`

```
    i32 count = ReadBufAdv<i32>(ptr);
    WalSegmentIndexInfo segment_index_info;
    segment_index_info.segment_id_ = segment_id;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `segment_index_infos`

```
bool WalRestoreIndexV2::operator==(const WalRestoreIndexV2 &other) const {
    return index_id_ == other.index_id_ && index_base_ == other.index_base_...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)


## T

### `TODO`

```
    // row_count_ = row_count;
    // actual_row_count_ = -1; // TODO
    row_capacity_ = segment_meta.segment_capacity();
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `Table`

```
            std::string table_id = ReadBufAdv<std::string>(ptr);
            std::shared_ptr<TableDef> table_def = TableDef::ReadAdv(ptr, ptr_end - pt...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `TableDef`

```
            std::string table_id = ReadBufAdv<std::string>(ptr);
            std::shared_ptr<TableDef> table_def = TableDef::ReadAdv(ptr, ptr_end - pt...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `ToBriefString`

```
    }
    ss << block_->ToBriefString();
    return std::move(ss).str();
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `ToCachedMeta`

```

std::vector<std::shared_ptr<EraseBaseCache>> WalCmdDummy::ToCachedMeta(TxnTimeStamp commit_ts) const { return {}; }

```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `ToString`

```

std::string WalBlockInfo::ToString() const {
    std::stringstream ss;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `Truncate`

```
            } else {
                VirtualStore::Truncate(*it, bad_offset);
                error_msg = fmt::format("Truncated {}@{}", *it, bad_offs...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `Truncated`

```
                VirtualStore::Truncate(*it, bad_offset);
                error_msg = fmt::format("Truncated {}@{}", *it, bad_offset);
                ...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `TxnTimeStamp`

```

WalSegmentInfo::WalSegmentInfo(SegmentMeta &segment_meta, TxnTimeStamp begin_ts) : segment_id_(segment_meta.segment_id()) {
    Status status;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)


## U

### `UNCOMMIT_TS`

```
    index_size_ = chunk_info_ptr->index_size_;
    deprecate_ts_ = UNCOMMIT_TS;
}
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `UNIMPLEMENTED`

```
        default: {
            UnrecoverableError(fmt::format("UNIMPLEMENTED ReadAdv for WAL command {}", int(cmd_type)));
        }
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `Unknown`

```
        default: {
            UnrecoverableError("Unknown command type");
        }
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (!status.ok()) {
        UnrecoverableError(status.message());
    }
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `VirtualStore`

```
                LOG_WARN(error_msg);
                VirtualStore::DeleteFile(*it);
                ++it;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)


## W

### `WAL`

```
        default: {
            UnrecoverableError(fmt::format("UNIMPLEMENTED ReadAdv for WAL command {}", int(cmd_type)));
        }
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `WalBlockInfo`

```

WalBlockInfo::WalBlockInfo(BlockMeta &block_meta) : block_id_(block_meta.block_id()) {
    Status status;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `WalChunkIndexInfo`

```

WalChunkIndexInfo::WalChunkIndexInfo(ChunkIndexMeta &chunk_index_meta) : chunk_id_(chunk_index_meta.chunk_id()) {
    ChunkIndexMetaInfo *chunk_info_...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `WalCmd`

```

std::shared_ptr<WalCmd> WalCmd::ReadAdv(const char *&ptr, i32 max_bytes) {
    const char *const ptr_end = ptr + max_bytes;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `WalCmdAddColumnsV2`

```
            std::string table_key = ReadBufAdv<std::string>(ptr);
            cmd = std::make_shared<WalCmdAddColumnsV2>(db_name, db_id, table_name, t...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `WalCmdAlterIndexV2`

```
            }
            cmd = std::make_shared<WalCmdAlterIndexV2>(db_name, db_id, table_name, table_id, index_name, index_id, std::move(params));
 ...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `WalCmdAppendV2`

```
            std::shared_ptr<DataBlock> block = DataBlock::ReadAdv(ptr, ptr_end - ptr);
            cmd = std::make_shared<WalCmdAppendV2>(std::move(db...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `WalCmdCheckpoint`

```
            std::string catalog_name = ReadBufAdv<std::string>(ptr);
            cmd = std::make_shared<WalCmdCheckpoint>(max_commit_ts, catalog_path,...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `WalCmdCheckpointV2`

```
            i64 max_commit_ts = ReadBufAdv<i64>(ptr);
            cmd = std::make_shared<WalCmdCheckpointV2>(max_commit_ts);
            break;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `WalCmdCleanup`

```
            i64 timestamp = ReadBufAdv<i64>(ptr);
            cmd = std::make_shared<WalCmdCleanup>(timestamp);
            break;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `WalCmdCompactV2`

```

            cmd = std::make_shared<WalCmdCompactV2>(db_name,
                                                    db_id,
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `WalCmdCreateDatabaseV2`

```
            std::string db_comment = ReadBufAdv<std::string>(ptr);
            cmd = std::make_shared<WalCmdCreateDatabaseV2>(db_name, db_id, db_comme...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `WalCmdCreateIndexV2`

```
            std::string table_key = ReadBufAdv<std::string>(ptr);
            auto create_index_cmd = std::make_shared<WalCmdCreateIndexV2>(db_name, d...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `WalCmdCreateTableSnapshot`

```
            TxnTimeStamp max_commit_ts = ReadBufAdv<TxnTimeStamp>(ptr);
            cmd = std::make_shared<WalCmdCreateTableSnapshot>(db_name, table_n...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `WalCmdCreateTableV2`

```
            std::shared_ptr<TableDef> table_def = TableDef::ReadAdv(ptr, ptr_end - ptr);
            cmd = std::make_shared<WalCmdCreateTableV2>(db_na...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `WalCmdDeleteV2`

```
            }
            cmd = std::make_shared<WalCmdDeleteV2>(db_name, db_id, table_name, table_id, row_ids);
            break;
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `WalCmdDropColumnsV2`

```
            }
            cmd = std::make_shared<WalCmdDropColumnsV2>(db_name, db_id, table_name, table_id, column_names, column_ids, table_key, colum...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `WalCmdDropDatabaseV2`

```
            TxnTimeStamp create_ts = ReadBufAdv<TxnTimeStamp>(ptr);
            cmd = std::make_shared<WalCmdDropDatabaseV2>(db_name, db_id, create_ts...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `WalCmdDropIndexV2`

```
            std::string index_key = ReadBufAdv<std::string>(ptr);
            cmd = std::make_shared<WalCmdDropIndexV2>(db_name, db_id, table_name, ta...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `WalCmdDropTableV2`

```
            std::string table_key = ReadBufAdv<std::string>(ptr);
            cmd = std::make_shared<WalCmdDropTableV2>(db_name, db_id, table_name, ta...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `WalCmdDummy`

```

std::vector<std::shared_ptr<EraseBaseCache>> WalCmdDummy::ToCachedMeta(TxnTimeStamp commit_ts) const { return {}; }

```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `WalCmdDumpIndexV2`

```
            cmd = std::make_shared<
                WalCmdDumpIndexV2>(db_name, db_id, table_name, table_id, index_name, index_id, segment_id, chunk_i...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `WalCmdImportV2`

```
            WalSegmentInfo segment_info = WalSegmentInfo::ReadBufferAdv(ptr);
            cmd = std::make_shared<WalCmdImportV2>(db_name, db_id, table...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `WalCmdRenameTableV2`

```
            std::string old_table_key = ReadBufAdv<std::string>(ptr);
            cmd = std::make_shared<WalCmdRenameTableV2>(db_name, db_id, table_na...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `WalCmdRestoreDatabaseSnapshot`

```
            }
            cmd = std::make_shared<WalCmdRestoreDatabaseSnapshot>(db_name, db_id, db_comment, restore_table_wal_cmds);
            break...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `WalCmdRestoreTableSnapshot`

```

            cmd = std::make_shared<WalCmdRestoreTableSnapshot>(db_name,
                                                               db_id,
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `WalCommandType`

```
    std::shared_ptr<WalCmd> cmd = nullptr;
    auto cmd_type = ReadBufAdv<WalCommandType>(ptr);
    switch (cmd_type) {
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `WalCommandTypeToString`

```
    if (max_bytes < 0) {
        UnrecoverableError(fmt::format("ptr goes out of range when reading WalCmd: {}", WalCmd::WalCommandTypeToString(cmd_ty...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `WalEntry`

```

bool WalEntry::operator==(const WalEntry &other) const {
    if (this->txn_id_ != other.txn_id_ || this->commit_ts_ != other.commit_ts_ || this->cmds...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `WalEntryHeader`

```
i32 WalEntry::GetSizeInBytes() const {
    i32 size = sizeof(WalEntryHeader) + sizeof(i32);
    size_t cmd_count = cmds_.size();
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `WalEntryIterator`

```

std::unique_ptr<WalEntryIterator> WalEntryIterator::Make(const std::string &wal_path, bool is_backward) {
    std::ifstream ifs(wal_path.c_str(), std...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `WalListIterator`

```

WalListIterator::WalListIterator(const std::vector<std::string> &wal_list) {
    assert(!wal_list.empty());
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `WalRestoreIndexV2`

```

bool WalRestoreIndexV2::operator==(const WalRestoreIndexV2 &other) const {
    return index_id_ == other.index_id_ && index_base_ == other.index_base...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `WalSegmentIndexInfo`

```

bool WalSegmentIndexInfo::operator==(const WalSegmentIndexInfo &other) const = default;

```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `WalSegmentInfo`

```

WalSegmentInfoV2::WalSegmentInfoV2(SegmentID segment_id, const std::vector<BlockID> &block_ids) : segment_id_(segment_id) { block_ids_ = block_ids; }...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `WalSegmentInfoV2`

```

WalSegmentInfoV2::WalSegmentInfoV2(SegmentID segment_id, const std::vector<BlockID> &block_ids) : segment_id_(segment_id) { block_ids_ = block_ids; }...
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `WriteAdv`

```

void WalCmdCreateDatabaseV2::WriteAdv(char *&buf) const {
    WriteBufAdv(buf, WalCommandType::CREATE_DATABASE_V2);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `WriteBufAdv`

```
void WalBlockInfo::WriteBufferAdv(char *&buf) const {
    WriteBufAdv(buf, block_id_);
    WriteBufAdv(buf, row_count_);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)

### `WriteBufferAdv`

```

void WalBlockInfo::WriteBufferAdv(char *&buf) const {
    WriteBufAdv(buf, block_id_);
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](wal_entry_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
