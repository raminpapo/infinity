# Keywords Index: wal_entry.cppm

**Source:** `src/storage/wal/wal_entry.cppm`
**Total Keywords:** 423

---


## A

### `ADD_COLUMNS_V2`

```
    RENAME_TABLE_V2 = 43,
    ADD_COLUMNS_V2 = 44,
    DROP_COLUMNS_V2 = 45,
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `ALTER_INDEX_V2`

```
    DROP_COLUMNS_V2 = 45,
    ALTER_INDEX_V2 = 46,

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `ALTER_INFO_V2`

```
    DROP_TABLE_V2 = 11,
    ALTER_INFO_V2 = 12,
    CREATE_INDEX_V2 = 13,
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `APPEND_V2`

```
    IMPORT_V2 = 23,
    APPEND_V2 = 24,
    DELETE_V2 = 25,
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `Alter`

```
    // -----------------------------
    // Alter
    // -----------------------------
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `actual_row_count_`

```
    size_t row_count_{0};
    size_t actual_row_count_{0};
    size_t row_capacity_{0};
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `after`

```
export struct WalEntryHeader {
    i32 size_{}; // size of header + payload + 4 bytes pad. There's 4 bytes pad just after the payload storing
    // t...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `allowed`

```
    // Estimated serialized size in bytes, ensured be no less than Write
    // requires, allowed be larger.
    [[nodiscard]] i32 GetSizeInBytes() co...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `assist`

```
    i32 size_{}; // size of header + payload + 4 bytes pad. There's 4 bytes pad just after the payload storing
    // the same value to assist backwar...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `assuming`

```
    std::vector<std::string> files_;
    std::vector<WalSegmentInfoV2> segment_infos_; // eache segment has a vector of block ids(assuming same column...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `auto`

```

    auto GetType() const -> WalCommandType { return type_; }

```

[↑ Back to docs](wal_entry_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `Backward`

```

// Backward iterator of WAL entries in given WAL files
export class WalListIterator {
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `BlockID`

```
export struct WalBlockInfo {
    BlockID block_id_{};
    u16 row_count_{};
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `BlockMeta`

```
class ChunkIndexMetaInfo;
class BlockMeta;
class SegmentMeta;
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `backward`

```
    i32 size_{}; // size of header + payload + 4 bytes pad. There's 4 bytes pad just after the payload storing
    // the same value to assist backwar...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `bad`

```
private:
    // Locate the latest checkpoint entry, and purge bad entries after it.
    void PurgeBadEntriesAfterLatestCheckpoint();
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `base`

```
import :table_def;
import :index_base;
import :data_block;
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `base_name_`

```
    ChunkID chunk_id_{};
    std::string base_name_{};
    RowID base_rowid_{};
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `base_rowid_`

```
    std::string base_name_{};
    RowID base_rowid_{};
    u32 row_count_{};
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `before`

```
    u32 checksum_{}; // crc32 of the entry, including the header and the
    // payload. User shall populate it before writing to wal.
    i64 txn_id_...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `begin_ts`

```

    explicit WalSegmentInfo(SegmentMeta &segment_meta, TxnTimeStamp begin_ts);

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `block`

```
import :index_base;
import :data_block;
import :infinity_exception;
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `block_`

```
export struct WalBlockInfo {
    BlockID block_id_{};
    u16 row_count_{};
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `block_id_`

```
export struct WalBlockInfo {
    BlockID block_id_{};
    u16 row_count_{};
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `block_ids`

```
    SegmentID segment_id_{};
    std::vector<BlockID> block_ids_;

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `block_ids_`

```
    SegmentID segment_id_{};
    std::vector<BlockID> block_ids_;

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `block_infos_`

```
    size_t row_capacity_{0};
    std::vector<WalBlockInfo> block_infos_;

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `block_meta`

```

    explicit WalBlockInfo(BlockMeta &block_meta);

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `bool`

```

    bool operator==(const WalBlockInfo &other) const;

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `buf`

```

    void WriteBufferAdv(char *&buf) const;

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `buf_`

```
    WalEntryIterator(std::vector<char> &&buf, size_t wal_size, bool is_backward)
        : is_backward_(is_backward), off_(0), buf_(std::move(buf)), w...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `buffer`

```
    [[nodiscard]] virtual i32 GetSizeInBytes() const = 0;
    // Write to a char buffer
    virtual void WriteAdv(char *&ptr) const = 0;
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `bytes`

```
    auto operator!=(const WalCmd &other) const -> bool { return !(*this == other); }
    // Estimated serialized size in bytes
    [[nodiscard]] virtu...
```

[↑ Back to docs](wal_entry_cppm_docs.md)


## C

### `CHECKPOINT`

```
    // -----------------------------
    CHECKPOINT = 99,
    CHECKPOINT_V2 = 104,
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `CHECKPOINT_V2`

```
    CHECKPOINT = 99,
    CHECKPOINT_V2 = 104,
    COMPACT_V2 = 105,
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `CLEANUP`

```
    DUMP_INDEX_V2 = 107,
    CLEANUP = 108
};
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `COMPACT_V2`

```
    CHECKPOINT_V2 = 104,
    COMPACT_V2 = 105,

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `CREATE_DATABASE_V2`

```
    // -----------------------------,
    CREATE_DATABASE_V2 = 8,
    DROP_DATABASE_V2 = 9,
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `CREATE_INDEX_V2`

```
    ALTER_INFO_V2 = 12,
    CREATE_INDEX_V2 = 13,
    DROP_INDEX_V2 = 14,
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `CREATE_TABLE_SNAPSHOT`

```
    // -----------------------------
    CREATE_TABLE_SNAPSHOT = 110,
    RESTORE_TABLE_SNAPSHOT = 111,
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `CREATE_TABLE_V2`

```
    DROP_DATABASE_V2 = 9,
    CREATE_TABLE_V2 = 10,
    DROP_TABLE_V2 = 11,
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `Catalog`

```
    // -----------------------------
    // Catalog
    // -----------------------------,
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `ChunkID`

```
export struct WalChunkIndexInfo {
    ChunkID chunk_id_{};
    std::string base_name_{};
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `ChunkIndexMeta`

```
enum class SegmentStatus : u8;
class ChunkIndexMeta;
class ChunkIndexMetaInfo;
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `ChunkIndexMetaInfo`

```
class ChunkIndexMeta;
class ChunkIndexMetaInfo;
class BlockMeta;
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `ColumnDef`

```
                       const std::vector<u32> &column_idx_list,
                       const std::vector<std::shared_ptr<ColumnDef>> &column_defs,
   ...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `ColumnID`

```
                        const std::vector<std::string> &column_names,
                        const std::vector<ColumnID> &column_ids,
               ...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `CompactInfo`

```
    virtual std::string ToString() const = 0;
    virtual std::string CompactInfo() const = 0;
    virtual std::vector<std::shared_ptr<EraseBaseCache>...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `catalog_name`

```
export struct WalCmdCheckpoint final : public WalCmd {
    WalCmdCheckpoint(i64 max_commit_ts, const std::string &catalog_path, const std::string &cat...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `catalog_name_`

```
    WalCmdCheckpoint(i64 max_commit_ts, const std::string &catalog_path, const std::string &catalog_name)
        : WalCmd(WalCommandType::CHECKPOINT)...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `catalog_path`

```
export struct WalCmdCheckpoint final : public WalCmd {
    WalCmdCheckpoint(i64 max_commit_ts, const std::string &catalog_path, const std::string &cat...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `catalog_path_`

```
    WalCmdCheckpoint(i64 max_commit_ts, const std::string &catalog_path, const std::string &catalog_name)
        : WalCmd(WalCommandType::CHECKPOINT)...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `char`

```

    void WriteBufferAdv(char *&buf) const;

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `checkpoint`

```

    // Return if the entry is a checkpoint.
    [[nodiscard]] bool IsCheckPoint(WalCmdCheckpoint *&checkpoint_cmd) const;
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `checkpoint_cmd`

```
    // Return if the entry is a checkpoint.
    [[nodiscard]] bool IsCheckPoint(WalCmdCheckpoint *&checkpoint_cmd) const;
    [[nodiscard]] bool IsChe...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `checksum_`

```
    // the same value to assist backward iterating.
    u32 checksum_{}; // crc32 of the entry, including the header and the
    // payload. User shal...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `chunk_id`

```
export struct WalChunkIndexInfo {
    ChunkID chunk_id_{};
    std::string base_name_{};
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `chunk_id_`

```
export struct WalChunkIndexInfo {
    ChunkID chunk_id_{};
    std::string base_name_{};
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `chunk_index_meta`

```

    explicit WalChunkIndexInfo(ChunkIndexMeta &chunk_index_meta);
    explicit WalChunkIndexInfo(const ChunkIndexMetaInfo &chunk_index_meta_info, con...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `chunk_index_meta_info`

```
    explicit WalChunkIndexInfo(ChunkIndexMeta &chunk_index_meta);
    explicit WalChunkIndexInfo(const ChunkIndexMetaInfo &chunk_index_meta_info, cons...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `chunk_infos`

```
    SegmentID segment_id_ = -1;
    std::vector<WalChunkIndexInfo> chunk_infos_;

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `chunk_infos_`

```
    SegmentID segment_id_ = -1;
    std::vector<WalChunkIndexInfo> chunk_infos_;

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `class`

```

enum class SegmentStatus : u8;
class ChunkIndexMeta;
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `cmd`

```
                               const std::vector<WalSegmentInfoV2> &segment_infos,
                               const std::vector<WalCmdCreateIndexV...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `cmds_`

```
        : WalCmd(WalCommandType::RESTORE_TABLE_SNAPSHOT), db_name_(db_name), db_id_(db_id), table_name_(table_name), table_id_(table_id),
          sn...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `column`

```

import column_def;
import global_resource_usage;
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `column_count_`

```
    SegmentID segment_id_{};
    u64 column_count_{0};
    size_t row_count_{0};
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `column_def`

```

import column_def;
import global_resource_usage;
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `column_defs`

```
                       const std::vector<u32> &column_idx_list,
                       const std::vector<std::shared_ptr<ColumnDef>> &column_defs,
   ...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `column_defs_`

```
        : WalCmd(WalCommandType::ADD_COLUMNS_V2), db_name_(db_name), db_id_(db_id), table_name_(table_name), table_id_(table_id),
          column_idx...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `column_ids`

```
                        const std::vector<std::string> &column_names,
                        const std::vector<ColumnID> &column_ids,
               ...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `column_ids_`

```
        : WalCmd(WalCommandType::DROP_COLUMNS_V2), db_name_(db_name), db_id_(db_id), table_name_(table_name), table_id_(table_id),
          column_na...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `column_idx_list`

```
                       const std::string &table_id,
                       const std::vector<u32> &column_idx_list,
                       const std::...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `column_idx_list_`

```
        : WalCmd(WalCommandType::ADD_COLUMNS_V2), db_name_(db_name), db_id_(db_id), table_name_(table_name), table_id_(table_id),
          column_idx...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `column_keys`

```
                        const std::string &table_key,
                        const std::vector<std::string> &column_keys)
        : WalCmd(WalCommand...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `column_keys_`

```
        : WalCmd(WalCommandType::DROP_COLUMNS_V2), db_name_(db_name), db_id_(db_id), table_name_(table_name), table_id_(table_id),
          column_na...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `column_names`

```
                        const std::string &table_id,
                        const std::vector<std::string> &column_names,
                        con...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `column_names_`

```
        : WalCmd(WalCommandType::DROP_COLUMNS_V2), db_name_(db_name), db_id_(db_id), table_name_(table_name), table_id_(table_id),
          column_na...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `commands`

```
    std::vector<WalSegmentInfoV2> segment_infos_; // eache segment has a vector of block ids(assuming same column count)
    std::vector<WalCmdCreateI...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `commit`

```
    virtual std::string CompactInfo() const = 0;
    virtual std::vector<std::shared_ptr<EraseBaseCache>> ToCachedMeta(TxnTimeStamp commit_ts) const =...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `commit_ts`

```
    virtual std::string CompactInfo() const = 0;
    virtual std::vector<std::shared_ptr<EraseBaseCache>> ToCachedMeta(TxnTimeStamp commit_ts) const =...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `commit_ts_`

```
    WalCmdCheckpoint(i64 max_commit_ts, const std::string &catalog_path, const std::string &catalog_name)
        : WalCmd(WalCommandType::CHECKPOINT)...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `const`

```

    bool operator==(const WalBlockInfo &other) const;

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `count`

```
    BlockID block_id_{};
    u16 row_count_{};
    u16 row_capacity_{};
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `crc32`

```
    // the same value to assist backward iterating.
    u32 checksum_{}; // crc32 of the entry, including the header and the
    // payload. User shal...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `create`

```
export struct WalCmdDropDatabaseV2 final : public WalCmd {
    explicit WalCmdDropDatabaseV2(const std::string &db_name, const std::string &db_id, Txn...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `create_ts`

```
export struct WalCmdDropDatabaseV2 final : public WalCmd {
    explicit WalCmdDropDatabaseV2(const std::string &db_name, const std::string &db_id, Txn...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `create_ts_`

```
    explicit WalCmdDropDatabaseV2(const std::string &db_name, const std::string &db_id, TxnTimeStamp create_ts)
        : WalCmd(WalCommandType::DROP_...
```

[↑ Back to docs](wal_entry_cppm_docs.md)


## D

### `DELETE_V2`

```
    APPEND_V2 = 24,
    DELETE_V2 = 25,

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `DROP_COLUMNS_V2`

```
    ADD_COLUMNS_V2 = 44,
    DROP_COLUMNS_V2 = 45,
    ALTER_INDEX_V2 = 46,
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `DROP_DATABASE_V2`

```
    CREATE_DATABASE_V2 = 8,
    DROP_DATABASE_V2 = 9,
    CREATE_TABLE_V2 = 10,
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `DROP_INDEX_V2`

```
    CREATE_INDEX_V2 = 13,
    DROP_INDEX_V2 = 14,

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `DROP_TABLE_V2`

```
    CREATE_TABLE_V2 = 10,
    DROP_TABLE_V2 = 11,
    ALTER_INFO_V2 = 12,
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `DUMMY`

```
    // -----------------------------
    DUMMY = 103,
    DUMP_INDEX_V2 = 107,
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `DUMP_INDEX_V2`

```
    DUMMY = 103,
    DUMP_INDEX_V2 = 107,
    CLEANUP = 108
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `Data`

```
    // -----------------------------
    // Data
    // -----------------------------
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `DataBlock`

```
                   const std::vector<std::pair<RowID, u64>> &row_ranges,
                   const std::shared_ptr<DataBlock> &block)
        : WalCmd(...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::DecrObjectCount("WalCmd");
#endif
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `Dummy`

```

export struct WalCmdDummy final : public WalCmd {
    WalCmdDummy() : WalCmd(WalCommandType::DUMMY) {}
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `DumpIndexCause`

```

export enum class DumpIndexCause { kImport, kCompact, kCreateIndex, kOptimizeIndex, kReplayCreateIndex, kDumpMemIndex, kInvalid };

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `data_block`

```
import :index_base;
import :data_block;
import :infinity_exception;
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `db_comment`

```
export struct WalCmdCreateDatabaseV2 final : public WalCmd {
    explicit WalCmdCreateDatabaseV2(const std::string &db_name, const std::string &db_id,...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `db_comment_`

```
    explicit WalCmdCreateDatabaseV2(const std::string &db_name, const std::string &db_id, const std::string &db_comment)
        : WalCmd(WalCommandTy...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `db_id`

```
export struct WalCmdCreateDatabaseV2 final : public WalCmd {
    explicit WalCmdCreateDatabaseV2(const std::string &db_name, const std::string &db_id,...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `db_id_`

```
    explicit WalCmdCreateDatabaseV2(const std::string &db_name, const std::string &db_id, const std::string &db_comment)
        : WalCmd(WalCommandTy...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `db_id_str`

```
    WalCmdRestoreDatabaseSnapshot(const std::string &db_name,
                                  const std::string &db_id_str,
                        ...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `db_id_str_`

```
                                  const std::vector<WalCmdRestoreTableSnapshot> &restore_table_wal_cmds)
        : WalCmd(WalCommandType::RESTORE_DATA...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `db_name`

```
export struct WalCmdCreateDatabaseV2 final : public WalCmd {
    explicit WalCmdCreateDatabaseV2(const std::string &db_name, const std::string &db_id,...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `db_name_`

```
    explicit WalCmdCreateDatabaseV2(const std::string &db_name, const std::string &db_id, const std::string &db_comment)
        : WalCmd(WalCommandTy...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `default`

```

    WalBlockInfo() = default;

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `deprecate_ids`

```
                      const std::vector<WalChunkIndexInfo> &chunk_infos,
                      const std::vector<ChunkID> &deprecate_ids,
            ...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `deprecate_ids_`

```
        : WalCmd(WalCommandType::DUMP_INDEX_V2), db_name_(db_name), db_id_(db_id), table_name_(table_name), table_id_(table_id),
          index_name_...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `deprecate_ts_`

```
    u32 index_size_{};
    TxnTimeStamp deprecate_ts_{};

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `deprecated_segment_ids`

```
                    const std::vector<WalSegmentInfo> &new_segment_infos,
                    const std::vector<SegmentID> &deprecated_segment_ids)

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `deprecated_segment_ids_`

```
        : WalCmd(WalCommandType::COMPACT_V2), db_name_(db_name), db_id_(db_id), table_name_(table_name), table_id_(table_id),
          index_names_(i...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `dump_cause_`

```
    std::string table_key_{};
    DumpIndexCause dump_cause_{DumpIndexCause::kInvalid};
};
```

[↑ Back to docs](wal_entry_cppm_docs.md)


## E

### `EraseBaseCache`

```
class SegmentMeta;
struct EraseBaseCache;

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `Estimated`

```
    auto operator!=(const WalCmd &other) const -> bool { return !(*this == other); }
    // Estimated serialized size in bytes
    [[nodiscard]] virtu...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `eache`

```
    std::vector<std::string> files_;
    std::vector<WalSegmentInfoV2> segment_infos_; // eache segment has a vector of block ids(assuming same column...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `endif`

```
        GlobalResourceUsage::IncrObjectCount("WalCmd");
#endif
    }
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `ensured`

```

    // Estimated serialized size in bytes, ensured be no less than Write
    // requires, allowed be larger.
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `entries`

```

// Forward and backward iterator of WAL entries in a given WAL file
export class WalEntryIterator {
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `entry`

```

export module infinity_core:wal_entry;

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `enum`

```

enum class SegmentStatus : u8;
class ChunkIndexMeta;
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `explicit`

```

    explicit WalBlockInfo(BlockMeta &block_meta);

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `export`

```

export module infinity_core:wal_entry;

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_entry_cppm_docs.md)


## F

### `Flush`

```
    // -----------------------------
    // Flush
    // -----------------------------
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `Forward`

```

// Forward and backward iterator of WAL entries in a given WAL file
export class WalEntryIterator {
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `files`

```
        : WalCmd(WalCommandType::CHECKPOINT), max_commit_ts_(max_commit_ts), catalog_path_(catalog_path), catalog_name_(catalog_name) {
        assert...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `files_`

```
        : WalCmd(WalCommandType::RESTORE_TABLE_SNAPSHOT), db_name_(db_name), db_id_(db_id), table_name_(table_name), table_id_(table_id),
          sn...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `filesystem`

```
        : WalCmd(WalCommandType::CHECKPOINT), max_commit_ts_(max_commit_ts), catalog_path_(catalog_path), catalog_name_(catalog_name) {
        assert...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `final`

```

export struct WalCmdDummy final : public WalCmd {
    WalCmdDummy() : WalCmd(WalCommandType::DUMMY) {}
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `from`

```

    // Read from a serialized version
    static std::shared_ptr<WalCmd> ReadAdv(const char *&ptr, i32 max_bytes);
```

[↑ Back to docs](wal_entry_cppm_docs.md)


## G

### `GetAllEntries`

```
    std::shared_ptr<WalEntry> GetEntryByIndex(i64 index);
    std::vector<std::shared_ptr<WalEntry>> GetAllEntries();
    bool IsGood() const;
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `GetEntryByIndex`

```

    std::shared_ptr<WalEntry> GetEntryByIndex(i64 index);
    std::vector<std::shared_ptr<WalEntry>> GetAllEntries();
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `GetOffset`

```

    [[nodiscard]] i64 GetOffset() { return off_; };

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `GetSizeInBytes`

```

    [[nodiscard]] i32 GetSizeInBytes() const;

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `GetType`

```

    auto GetType() const -> WalCommandType { return type_; }

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("WalCmd");
#endif
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `given`

```

// Forward and backward iterator of WAL entries in a given WAL file
export class WalEntryIterator {
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `global_resource_usage`

```
import column_def;
import global_resource_usage;
import statement_common;
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_entry_cppm_docs.md)


## H

### `HasNext`

```

    [[nodiscard]] bool HasNext() { return (is_backward_ && off_ > 0) || (!is_backward_ && off_ < buf_.size()); }

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `has`

```

    // Redundant but useful in commit phase.
    std::string table_key_{};
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `header`

```
export struct WalEntryHeader {
    i32 size_{}; // size of header + payload + 4 bytes pad. There's 4 bytes pad just after the payload storing
    // t...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](wal_entry_cppm_docs.md)


## I

### `IMPORT_V2`

```
    // -----------------------------
    IMPORT_V2 = 23,
    APPEND_V2 = 24,
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `INFINITY_DEBUG`

```
    WalCmd(WalCommandType type) : type_(type) {
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("WalCmd");
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `INVALID`

```
export enum class WalCommandType : i8 {
    INVALID = 0,
    // -----------------------------
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("WalCmd");
#endif
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `IndexBase`

```
                        const std::string &index_id,
                        const std::shared_ptr<IndexBase> &index_base,
                        con...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `InitParameter`

```
                       const std::string &index_id,
                       std::vector<std::unique_ptr<InitParameter>> &&params)
        : WalCmd(WalC...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `IsCheckPoint`

```
    // Return if the entry is a checkpoint.
    [[nodiscard]] bool IsCheckPoint(WalCmdCheckpoint *&checkpoint_cmd) const;
    [[nodiscard]] bool IsChe...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `IsCheckPointOrSnapshot`

```
    // Return if the entry is either a checkpoint or create snapshot (returns base WalCmd pointer)
    [[nodiscard]] bool IsCheckPointOrSnapshot(WalCm...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `IsGood`

```
    std::vector<std::shared_ptr<WalEntry>> GetAllEntries();
    bool IsGood() const;

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `i32`

```

    [[nodiscard]] i32 GetSizeInBytes() const;

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `i64`

```
export struct WalCmdCheckpoint final : public WalCmd {
    WalCmdCheckpoint(i64 max_commit_ts, const std::string &catalog_path, const std::string &cat...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `ids`

```
    SegmentID segment_id_{};
    std::vector<BlockID> block_ids_;

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `ifdef`

```
    WalCmd(WalCommandType type) : type_(type) {
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("WalCmd");
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `import`

```

import :table_def;
import :index_base;
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `including`

```
    // the same value to assist backward iterating.
    u32 checksum_{}; // crc32 of the entry, including the header and the
    // payload. User shal...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `index`

```
import :table_def;
import :index_base;
import :data_block;
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `index_base`

```
import :table_def;
import :index_base;
import :data_block;
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `index_base_`

```
        : WalCmd(WalCommandType::CREATE_INDEX_V2), db_name_(db_name), db_id_(db_id), table_name_(table_name), table_id_(table_id),
          index_id_...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `index_cmds`

```
                               const std::vector<WalSegmentInfoV2> &segment_infos,
                               const std::vector<WalCmdCreateIndexV...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `index_cmds_`

```
        : WalCmd(WalCommandType::RESTORE_TABLE_SNAPSHOT), db_name_(db_name), db_id_(db_id), table_name_(table_name), table_id_(table_id),
          sn...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `index_id`

```
                        const std::string &table_id,
                        const std::string &index_id,
                        const std::shared_pt...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `index_id_`

```
        : WalCmd(WalCommandType::CREATE_INDEX_V2), db_name_(db_name), db_id_(db_id), table_name_(table_name), table_id_(table_id),
          index_id_...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `index_ids`

```
                    const std::vector<std::string> &index_names,
                    const std::vector<std::string> &index_ids,
                    co...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `index_ids_`

```
        : WalCmd(WalCommandType::COMPACT_V2), db_name_(db_name), db_id_(db_id), table_name_(table_name), table_id_(table_id),
          index_names_(i...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `index_key`

```
                      TxnTimeStamp create_ts,
                      const std::string &index_key)
        : WalCmd(WalCommandType::DROP_INDEX_V2), db_...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `index_key_`

```
        : WalCmd(WalCommandType::DROP_INDEX_V2), db_name_(db_name), db_id_(db_id), table_name_(table_name), table_id_(table_id),
          index_name_...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `index_name`

```
                      const std::string &table_id,
                      const std::string &index_name,
                      const std::string &index...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `index_name_`

```
        : WalCmd(WalCommandType::DROP_INDEX_V2), db_name_(db_name), db_id_(db_id), table_name_(table_name), table_id_(table_id),
          index_name_...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `index_names`

```
                    const std::string &table_id,
                    const std::vector<std::string> &index_names,
                    const std::vecto...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `index_names_`

```
        : WalCmd(WalCommandType::COMPACT_V2), db_name_(db_name), db_id_(db_id), table_name_(table_name), table_id_(table_id),
          index_names_(i...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `index_size_`

```
    u32 term_count_{};
    u32 index_size_{};
    TxnTimeStamp deprecate_ts_{};
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `indexes`

```
    std::vector<WalSegmentInfoV2> segment_infos_; // eache segment has a vector of block ids(assuming same column count)
    std::vector<WalCmdCreateI...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `infinity`

```

export module infinity_core:wal_entry;

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:wal_entry;

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `infinity_exception`

```
import :data_block;
import :infinity_exception;

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `internal_types`

```
import statement_common;
import internal_types;

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `is_absolute`

```
        : WalCmd(WalCommandType::CHECKPOINT), max_commit_ts_(max_commit_ts), catalog_path_(catalog_path), catalog_name_(catalog_name) {
        assert...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `is_backward`

```
public:
    static std::unique_ptr<WalEntryIterator> Make(const std::string &wal_path, bool is_backward);

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `is_backward_`

```
    WalEntryIterator(std::vector<char> &&buf, size_t wal_size, bool is_backward)
        : is_backward_(is_backward), off_(0), buf_(std::move(buf)), w...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `iter_`

```
    std::list<std::string> wal_list_{};
    std::unique_ptr<WalEntryIterator> iter_{};
};
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `iterating`

```
    i32 size_{}; // size of header + payload + 4 bytes pad. There's 4 bytes pad just after the payload storing
    // the same value to assist backwar...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `iterator`

```

// Forward and backward iterator of WAL entries in a given WAL file
export class WalEntryIterator {
```

[↑ Back to docs](wal_entry_cppm_docs.md)


## J

### `just`

```
export struct WalEntryHeader {
    i32 size_{}; // size of header + payload + 4 bytes pad. There's 4 bytes pad just after the payload storing
    // t...
```

[↑ Back to docs](wal_entry_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_entry_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `Locate`

```
private:
    // Locate the latest checkpoint entry, and purge bad entries after it.
    void PurgeBadEntriesAfterLatestCheckpoint();
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `larger`

```
    // Estimated serialized size in bytes, ensured be no less than Write
    // requires, allowed be larger.
    [[nodiscard]] i32 GetSizeInBytes() co...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `last`

```
    bool is_backward_{};
    size_t off_{}; // offset of last returned entry if is_backward, otherwise offset of the entry needs to be returned
    st...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `latest`

```
private:
    // Locate the latest checkpoint entry, and purge bad entries after it.
    void PurgeBadEntriesAfterLatestCheckpoint();
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `less`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `list`

```
                       const std::string &table_id,
                       const std::vector<u32> &column_idx_list,
                       const std::...
```

[↑ Back to docs](wal_entry_cppm_docs.md)


## M

### `Make`

```
public:
    static std::unique_ptr<WalEntryIterator> Make(const std::string &wal_path, bool is_backward);

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `max_bytes`

```
    // Read from a serialized version
    static std::shared_ptr<WalCmd> ReadAdv(const char *&ptr, i32 max_bytes);

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `max_commit_ts`

```
export struct WalCmdCheckpoint final : public WalCmd {
    WalCmdCheckpoint(i64 max_commit_ts, const std::string &catalog_path, const std::string &cat...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `max_commit_ts_`

```
    WalCmdCheckpoint(i64 max_commit_ts, const std::string &catalog_path, const std::string &catalog_name)
        : WalCmd(WalCommandType::CHECKPOINT)...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `move`

```
        : WalCmd(WalCommandType::ALTER_INDEX_V2), db_name_(db_name), db_id_(db_id), table_name_(table_name), table_id_(table_id),
          index_name...
```

[↑ Back to docs](wal_entry_cppm_docs.md)


## N

### `Next`

```

    [[nodiscard]] bool HasNext() { return (is_backward_ && off_ > 0) || (!is_backward_ && off_ < buf_.size()); }

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `needs`

```
    bool is_backward_{};
    size_t off_{}; // offset of last returned entry if is_backward, otherwise offset of the entry needs to be returned
    st...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `new_segment_infos`

```
                    const std::vector<std::string> &index_ids,
                    const std::vector<WalSegmentInfo> &new_segment_infos,
             ...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `new_segment_infos_`

```
        : WalCmd(WalCommandType::COMPACT_V2), db_name_(db_name), db_id_(db_id), table_name_(table_name), table_id_(table_id),
          index_names_(i...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `new_table_name`

```
                        const std::string &table_id,
                        const std::string &new_table_name,
                        const std::str...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `new_table_name_`

```
        : WalCmd(WalCommandType::RENAME_TABLE_V2), db_name_(db_name), db_id_(db_id), table_name_(table_name), table_id_(table_id),
          new_table...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] i32 GetSizeInBytes() const;

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_entry_cppm_docs.md)


## O

### `Other`

```
    // -----------------------------
    // Other
    // -----------------------------
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `off_`

```
    WalEntryIterator(std::vector<char> &&buf, size_t wal_size, bool is_backward)
        : is_backward_(is_backward), off_(0), buf_(std::move(buf)), w...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `offset`

```
    bool is_backward_{};
    size_t off_{}; // offset of last returned entry if is_backward, otherwise offset of the entry needs to be returned
    st...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `old_table_key`

```
                        const std::string &new_table_name,
                        const std::string &old_table_key)
        : WalCmd(WalCommandType::...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `old_table_key_`

```
        : WalCmd(WalCommandType::RENAME_TABLE_V2), db_name_(db_name), db_id_(db_id), table_name_(table_name), table_id_(table_id),
          new_table...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `operator`

```

    bool operator==(const WalBlockInfo &other) const;

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `other`

```

    bool operator==(const WalBlockInfo &other) const;

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `otherwise`

```
    bool is_backward_{};
    size_t off_{}; // offset of last returned entry if is_backward, otherwise offset of the entry needs to be returned
    st...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `outline_infos_`

```
    u16 row_capacity_{};
    std::vector<std::pair<u32, u64>> outline_infos_;

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `override`

```
    WalCmdDummy() : WalCmd(WalCommandType::DUMMY) {}
    ~WalCmdDummy() override = default;

```

[↑ Back to docs](wal_entry_cppm_docs.md)


## P

### `PurgeBadEntriesAfterLatestCheckpoint`

```
    // Locate the latest checkpoint entry, and purge bad entries after it.
    void PurgeBadEntriesAfterLatestCheckpoint();
    std::list<std::string>...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `pad`

```
export struct WalEntryHeader {
    i32 size_{}; // size of header + payload + 4 bytes pad. There's 4 bytes pad just after the payload storing
    // t...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `pair`

```
    u16 row_capacity_{};
    std::vector<std::pair<u32, u64>> outline_infos_;

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `params`

```
                       const std::string &index_id,
                       std::vector<std::unique_ptr<InitParameter>> &&params)
        : WalCmd(WalC...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `params_`

```
        : WalCmd(WalCommandType::ALTER_INDEX_V2), db_name_(db_name), db_id_(db_id), table_name_(table_name), table_id_(table_id),
          index_name...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `path`

```
export struct WalCmdCheckpoint final : public WalCmd {
    WalCmdCheckpoint(i64 max_commit_ts, const std::string &catalog_path, const std::string &cat...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `payload`

```
export struct WalEntryHeader {
    i32 size_{}; // size of header + payload + 4 bytes pad. There's 4 bytes pad just after the payload storing
    // t...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `phase`

```

    // Redundant but useful in commit phase.
    std::string table_key_{};
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `pointer`

```

    // Return if the entry is either a checkpoint or create snapshot (returns base WalCmd pointer)
    [[nodiscard]] bool IsCheckPointOrSnapshot(WalC...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `populate`

```
    u32 checksum_{}; // crc32 of the entry, including the header and the
    // payload. User shall populate it before writing to wal.
    i64 txn_id_...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `private`

```

private:
    bool is_backward_{};
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `ptr`

```

    static WalBlockInfo ReadBufferAdv(const char *&ptr);

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `public`

```

export struct WalCmdDummy final : public WalCmd {
    WalCmdDummy() : WalCmd(WalCommandType::DUMMY) {}
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `purge`

```
private:
    // Locate the latest checkpoint entry, and purge bad entries after it.
    void PurgeBadEntriesAfterLatestCheckpoint();
```

[↑ Back to docs](wal_entry_cppm_docs.md)


## R

### `RENAME_TABLE_V2`

```
    // -----------------------------
    RENAME_TABLE_V2 = 43,
    ADD_COLUMNS_V2 = 44,
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `RESTORE_DATABASE_SNAPSHOT`

```
    RESTORE_TABLE_SNAPSHOT = 111,
    RESTORE_DATABASE_SNAPSHOT = 112,
    // -----------------------------
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `RESTORE_TABLE_SNAPSHOT`

```
    CREATE_TABLE_SNAPSHOT = 110,
    RESTORE_TABLE_SNAPSHOT = 111,
    RESTORE_DATABASE_SNAPSHOT = 112,
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `Read`

```

    static WalBlockInfo ReadBufferAdv(const char *&ptr);

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `ReadAdv`

```
    // Read from a serialized version
    static std::shared_ptr<WalCmd> ReadAdv(const char *&ptr, i32 max_bytes);

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `ReadBufferAdv`

```

    static WalBlockInfo ReadBufferAdv(const char *&ptr);

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `Redudant`

```

    // Redudant but useful in commit phase.
    std::string table_key_{};
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `Redundant`

```

    // Redundant but useful in commit phase.
    std::string table_key_{};
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `Return`

```

    // Return if the entry is a checkpoint.
    [[nodiscard]] bool IsCheckPoint(WalCmdCheckpoint *&checkpoint_cmd) const;
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `RowID`

```
    std::string base_name_{};
    RowID base_rowid_{};
    u32 row_count_{};
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `requires`

```
    // Estimated serialized size in bytes, ensured be no less than Write
    // requires, allowed be larger.
    [[nodiscard]] i32 GetSizeInBytes() co...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `restore`

```
    std::vector<WalSegmentInfoV2> segment_infos_; // eache segment has a vector of block ids(assuming same column count)
    std::vector<WalCmdCreateI...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `restore_table_wal_cmds`

```
                                  const std::string &db_comment,
                                  const std::vector<WalCmdRestoreTableSnapshot> &rest...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `restore_table_wal_cmds_`

```
        : WalCmd(WalCommandType::RESTORE_DATABASE_SNAPSHOT), db_name_(db_name), db_id_str_(db_id_str), db_comment_(db_comment),
          restore_tabl...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `return`

```

    auto GetType() const -> WalCommandType { return type_; }

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `returned`

```
    bool is_backward_{};
    size_t off_{}; // offset of last returned entry if is_backward, otherwise offset of the entry needs to be returned
    st...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `returns`

```

    // Return if the entry is either a checkpoint or create snapshot (returns base WalCmd pointer)
    [[nodiscard]] bool IsCheckPointOrSnapshot(WalC...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `row_capacity_`

```
    u16 row_count_{};
    u16 row_capacity_{};
    std::vector<std::pair<u32, u64>> outline_infos_;
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `row_count_`

```
    BlockID block_id_{};
    u16 row_count_{};
    u16 row_capacity_{};
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `row_ids`

```
                   const std::string &table_id,
                   const std::vector<RowID> &row_ids)
        : WalCmd(WalCommandType::DELETE_V2), db_...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `row_ids_`

```
                   const std::vector<RowID> &row_ids)
        : WalCmd(WalCommandType::DELETE_V2), db_name_(db_name), db_id_(db_id), table_name_(table...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `row_ranges`

```
                   const std::string &table_id,
                   const std::vector<std::pair<RowID, u64>> &row_ranges,
                   const std:...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `row_ranges_`

```
                   const std::shared_ptr<DataBlock> &block)
        : WalCmd(WalCommandType::APPEND_V2), db_name_(db_name), db_id_(db_id), table_name_...
```

[↑ Back to docs](wal_entry_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `SegmentID`

```
export struct WalSegmentInfo {
    SegmentID segment_id_{};
    u64 column_count_{0};
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `SegmentMeta`

```
class BlockMeta;
class SegmentMeta;
struct EraseBaseCache;
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `SegmentStatus`

```

enum class SegmentStatus : u8;
class ChunkIndexMeta;
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `Snapshot`

```
    // -----------------------------
    // Snapshot
    // -----------------------------
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `same`

```
    std::vector<std::string> files_;
    std::vector<WalSegmentInfoV2> segment_infos_; // eache segment has a vector of block ids(assuming same column...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `segment`

```
export struct WalSegmentInfo {
    SegmentID segment_id_{};
    u64 column_count_{0};
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `segment_id`

```
export struct WalSegmentInfo {
    SegmentID segment_id_{};
    u64 column_count_{0};
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `segment_id_`

```
export struct WalSegmentInfo {
    SegmentID segment_id_{};
    u64 column_count_{0};
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `segment_index_infos`

```
    std::shared_ptr<IndexBase> index_base_{};
    std::vector<WalSegmentIndexInfo> segment_index_infos_;

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `segment_index_infos_`

```
    std::shared_ptr<IndexBase> index_base_{};
    std::vector<WalSegmentIndexInfo> segment_index_infos_;

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `segment_info`

```
                   const std::string &table_id,
                   const WalSegmentInfo &segment_info)
        : WalCmd(WalCommandType::IMPORT_V2), db...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `segment_info_`

```
        : WalCmd(WalCommandType::IMPORT_V2), db_name_(db_name), db_id_(db_id), table_name_(table_name), table_id_(table_id),
          segment_info_(s...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `segment_infos`

```
                    const std::vector<std::string> &index_ids,
                    const std::vector<WalSegmentInfo> &new_segment_infos,
             ...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `segment_infos_`

```
        : WalCmd(WalCommandType::COMPACT_V2), db_name_(db_name), db_id_(db_id), table_name_(table_name), table_id_(table_id),
          index_names_(i...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `segment_meta`

```

    explicit WalSegmentInfo(SegmentMeta &segment_meta, TxnTimeStamp begin_ts);

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `serialized`

```
    auto operator!=(const WalCmd &other) const -> bool { return !(*this == other); }
    // Estimated serialized size in bytes
    [[nodiscard]] virtu...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `shall`

```
    u32 checksum_{}; // crc32 of the entry, including the header and the
    // payload. User shall populate it before writing to wal.
    i64 txn_id_...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `shared_ptr`

```
    virtual std::string CompactInfo() const = 0;
    virtual std::vector<std::shared_ptr<EraseBaseCache>> ToCachedMeta(TxnTimeStamp commit_ts) const =...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `size`

```
    u64 column_count_{0};
    size_t row_count_{0};
    size_t actual_row_count_{0};
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `size_`

```
    u64 column_count_{0};
    size_t row_count_{0};
    size_t actual_row_count_{0};
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `size_t`

```
    u64 column_count_{0};
    size_t row_count_{0};
    size_t actual_row_count_{0};
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `snapshot`

```
export struct WalCmdCreateTableSnapshot : public WalCmd {
    WalCmdCreateTableSnapshot(const std::string &db_name, const std::string &table_name, con...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `snapshot_name`

```
export struct WalCmdCreateTableSnapshot : public WalCmd {
    WalCmdCreateTableSnapshot(const std::string &db_name, const std::string &table_name, con...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `snapshot_name_`

```
    WalCmdCreateTableSnapshot(const std::string &db_name, const std::string &table_name, const std::string &snapshot_name, TxnTimeStamp max_commit_ts)...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `statement_common`

```
import global_resource_usage;
import statement_common;
import internal_types;
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `static`

```

    static WalBlockInfo ReadBufferAdv(const char *&ptr);

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `storing`

```
export struct WalEntryHeader {
    i32 size_{}; // size of header + payload + 4 bytes pad. There's 4 bytes pad just after the payload storing
    // t...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `string`

```

    std::string ToString() const;
};
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `struct`

```
class SegmentMeta;
struct EraseBaseCache;

```

[↑ Back to docs](wal_entry_cppm_docs.md)


## T

### `TableDef`

```
export struct WalCmdCreateTableV2 final : public WalCmd {
    WalCmdCreateTableV2(const std::string &db_name, const std::string &db_id, const std::str...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `There`

```
export struct WalEntryHeader {
    i32 size_{}; // size of header + payload + 4 bytes pad. There's 4 bytes pad just after the payload storing
    // t...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `ToCachedMeta`

```
    virtual std::string CompactInfo() const = 0;
    virtual std::vector<std::shared_ptr<EraseBaseCache>> ToCachedMeta(TxnTimeStamp commit_ts) const =...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `ToString`

```

    std::string ToString() const;
};
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `TxnTimeStamp`

```

    explicit WalSegmentInfo(SegmentMeta &segment_meta, TxnTimeStamp begin_ts);

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `table_def`

```

import :table_def;
import :index_base;
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `table_def_`

```
    WalCmdCreateTableV2(const std::string &db_name, const std::string &db_id, const std::string &table_id, const std::shared_ptr<TableDef> &table_def)...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `table_id`

```
export struct WalCmdCreateTableV2 final : public WalCmd {
    WalCmdCreateTableV2(const std::string &db_name, const std::string &db_id, const std::str...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `table_id_`

```
    WalCmdCreateTableV2(const std::string &db_name, const std::string &db_id, const std::string &table_id, const std::shared_ptr<TableDef> &table_def)...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `table_key`

```
                      TxnTimeStamp create_ts,
                      const std::string &table_key)
        : WalCmd(WalCommandType::DROP_TABLE_V2), db_...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `table_key_`

```
        : WalCmd(WalCommandType::DROP_TABLE_V2), db_name_(db_name), db_id_(db_id), table_name_(table_name), table_id_(table_id),
          create_ts_(...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `table_name`

```
                      const std::string &db_id,
                      const std::string &table_name,
                      const std::string &table_id...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `table_name_`

```
                      const std::string &table_key)
        : WalCmd(WalCommandType::DROP_TABLE_V2), db_name_(db_name), db_id_(db_id), table_name_(tab...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `term_count_`

```
    u32 row_count_{};
    u32 term_count_{};
    u32 index_size_{};
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `than`

```

    // Estimated serialized size in bytes, ensured be no less than Write
    // requires, allowed be larger.
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `timestamp`

```
export struct WalCmdCleanup : public WalCmd {
    WalCmdCleanup(i64 timestamp) : WalCmd(WalCommandType::CLEANUP), timestamp_(timestamp) {};
    ~WalCm...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `timestamp_`

```
export struct WalCmdCleanup : public WalCmd {
    WalCmdCleanup(i64 timestamp) : WalCmd(WalCommandType::CLEANUP), timestamp_(timestamp) {};
    ~WalCm...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `txn`

```
    // payload. User shall populate it before writing to wal.
    i64 txn_id_{};             // txn id of the entry
    TxnTimeStamp commit_ts_{}; // ...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `txn_id_`

```
    // payload. User shall populate it before writing to wal.
    i64 txn_id_{};             // txn id of the entry
    TxnTimeStamp commit_ts_{}; // ...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `type`

```
import statement_common;
import internal_types;

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `type_`

```
export struct WalCmd {
    WalCmd(WalCommandType type) : type_(type) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `typeid`

```

    virtual auto operator==(const WalCmd &other) const -> bool { return typeid(*this) == typeid(other); }
    auto operator!=(const WalCmd &other) co...
```

[↑ Back to docs](wal_entry_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `User`

```
    u32 checksum_{}; // crc32 of the entry, including the header and the
    // payload. User shall populate it before writing to wal.
    i64 txn_id_...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `u16`

```
    BlockID block_id_{};
    u16 row_count_{};
    u16 row_capacity_{};
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `u32`

```
    u16 row_capacity_{};
    std::vector<std::pair<u32, u64>> outline_infos_;

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `u64`

```
    u16 row_capacity_{};
    std::vector<std::pair<u32, u64>> outline_infos_;

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `unique_ptr`

```
                       const std::string &index_id,
                       std::vector<std::unique_ptr<InitParameter>> &&params)
        : WalCmd(WalC...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `useful`

```

    // Redundant but useful in commit phase.
    std::string table_key_{};
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `usefule`

```

    // Redundant but usefule commit phase.
    std::string table_key_{};
```

[↑ Back to docs](wal_entry_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `value`

```
    i32 size_{}; // size of header + payload + 4 bytes pad. There's 4 bytes pad just after the payload storing
    // the same value to assist backwar...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `vector`

```
    u16 row_capacity_{};
    std::vector<std::pair<u32, u64>> outline_infos_;

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `version`

```

    // Read from a serialized version
    static std::shared_ptr<WalCmd> ReadAdv(const char *&ptr, i32 max_bytes);
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `virtual`

```

    virtual ~WalCmd() {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `void`

```

    void WriteBufferAdv(char *&buf) const;

```

[↑ Back to docs](wal_entry_cppm_docs.md)


## W

### `WAL`

```

// Forward and backward iterator of WAL entries in a given WAL file
export class WalEntryIterator {
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `WalBlockInfo`

```

export struct WalBlockInfo {
    BlockID block_id_{};
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `WalChunkIndexInfo`

```

export struct WalChunkIndexInfo {
    ChunkID chunk_id_{};
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `WalCmd`

```
// WalCommandType -> std::string
export struct WalCmd {
    WalCmd(WalCommandType type) : type_(type) {
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `WalCmdAddColumnsV2`

```

export struct WalCmdAddColumnsV2 : public WalCmd {

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `WalCmdAlterIndexV2`

```

export struct WalCmdAlterIndexV2 final : public WalCmd {
    WalCmdAlterIndexV2(const std::string &db_name,
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `WalCmdAppendV2`

```

export struct WalCmdAppendV2 final : public WalCmd {
    WalCmdAppendV2(const std::string &db_name,
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `WalCmdCheckpoint`

```

export struct WalCmdCheckpoint final : public WalCmd {
    WalCmdCheckpoint(i64 max_commit_ts, const std::string &catalog_path, const std::string &ca...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `WalCmdCheckpointV2`

```

export struct WalCmdCheckpointV2 final : public WalCmd {
    WalCmdCheckpointV2(i64 max_commit_ts) : WalCmd(WalCommandType::CHECKPOINT_V2), max_commi...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `WalCmdCleanup`

```

export struct WalCmdCleanup : public WalCmd {
    WalCmdCleanup(i64 timestamp) : WalCmd(WalCommandType::CLEANUP), timestamp_(timestamp) {};
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `WalCmdCompactV2`

```

export struct WalCmdCompactV2 final : public WalCmd {

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `WalCmdCreateDatabaseV2`

```

export struct WalCmdCreateDatabaseV2 final : public WalCmd {
    explicit WalCmdCreateDatabaseV2(const std::string &db_name, const std::string &db_id...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `WalCmdCreateIndexV2`

```

export struct WalCmdCreateIndexV2 final : public WalCmd {
    WalCmdCreateIndexV2(const std::string &db_name,
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `WalCmdCreateTableSnapshot`

```

export struct WalCmdCreateTableSnapshot : public WalCmd {
    WalCmdCreateTableSnapshot(const std::string &db_name, const std::string &table_name, co...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `WalCmdCreateTableV2`

```

export struct WalCmdCreateTableV2 final : public WalCmd {
    WalCmdCreateTableV2(const std::string &db_name, const std::string &db_id, const std::st...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `WalCmdDeleteV2`

```

export struct WalCmdDeleteV2 final : public WalCmd {
    WalCmdDeleteV2(const std::string &db_name,
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `WalCmdDropColumnsV2`

```

export struct WalCmdDropColumnsV2 : public WalCmd {
    WalCmdDropColumnsV2(const std::string &db_name,
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `WalCmdDropDatabaseV2`

```

export struct WalCmdDropDatabaseV2 final : public WalCmd {
    explicit WalCmdDropDatabaseV2(const std::string &db_name, const std::string &db_id, Tx...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `WalCmdDropIndexV2`

```

export struct WalCmdDropIndexV2 final : public WalCmd {
    WalCmdDropIndexV2(const std::string &db_name,
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `WalCmdDropTableV2`

```

export struct WalCmdDropTableV2 final : public WalCmd {
    WalCmdDropTableV2(const std::string &db_name,
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `WalCmdDummy`

```

export struct WalCmdDummy final : public WalCmd {
    WalCmdDummy() : WalCmd(WalCommandType::DUMMY) {}
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `WalCmdDumpIndexV2`

```

export struct WalCmdDumpIndexV2 final : public WalCmd {
    WalCmdDumpIndexV2(const std::string &db_name,
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `WalCmdImportV2`

```

export struct WalCmdImportV2 final : public WalCmd {
    WalCmdImportV2(const std::string &db_name,
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `WalCmdRenameTableV2`

```

export struct WalCmdRenameTableV2 : public WalCmd {
    WalCmdRenameTableV2(const std::string &db_name,
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `WalCmdRestoreDatabaseSnapshot`

```

export struct WalCmdRestoreDatabaseSnapshot : public WalCmd {
    WalCmdRestoreDatabaseSnapshot(const std::string &db_name,
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `WalCmdRestoreTableSnapshot`

```

export struct WalCmdRestoreTableSnapshot : public WalCmd {
    WalCmdRestoreTableSnapshot(const std::string &db_name,
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `WalCommandType`

```

export enum class WalCommandType : i8 {
    INVALID = 0,
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `WalCommandTypeToString`

```

    static std::string WalCommandTypeToString(WalCommandType type);

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `WalEntry`

```

export struct WalEntryHeader {
    i32 size_{}; // size of header + payload + 4 bytes pad. There's 4 bytes pad just after the payload storing
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `WalEntryHeader`

```

export struct WalEntryHeader {
    i32 size_{}; // size of header + payload + 4 bytes pad. There's 4 bytes pad just after the payload storing
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `WalEntryIterator`

```
// Forward and backward iterator of WAL entries in a given WAL file
export class WalEntryIterator {
public:
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `WalListIterator`

```
// Backward iterator of WAL entries in given WAL files
export class WalListIterator {
public:
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `WalRestoreIndexV2`

```

export struct WalRestoreIndexV2 final {
    WalRestoreIndexV2(const std::string &index_id,
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `WalSegmentIndexInfo`

```

export struct WalSegmentIndexInfo {
    SegmentID segment_id_ = -1;
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `WalSegmentInfo`

```

export struct WalSegmentInfo {
    SegmentID segment_id_{};
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `WalSegmentInfoV2`

```

export struct WalSegmentInfoV2 {
    SegmentID segment_id_{};
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `Write`

```

    void WriteBufferAdv(char *&buf) const;

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `WriteAdv`

```
    // Write to a char buffer
    virtual void WriteAdv(char *&ptr) const = 0;

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `WriteBufferAdv`

```

    void WriteBufferAdv(char *&buf) const;

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `wal`

```

export module infinity_core:wal_entry;

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `wal_entry`

```

export module infinity_core:wal_entry;

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `wal_list`

```
public:
    explicit WalListIterator(const std::vector<std::string> &wal_list);

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `wal_list_`

```
    void PurgeBadEntriesAfterLatestCheckpoint();
    std::list<std::string> wal_list_{};
    std::unique_ptr<WalEntryIterator> iter_{};
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `wal_path`

```
public:
    static std::unique_ptr<WalEntryIterator> Make(const std::string &wal_path, bool is_backward);

```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `wal_size`

```

    WalEntryIterator(std::vector<char> &&buf, size_t wal_size, bool is_backward)
        : is_backward_(is_backward), off_(0), buf_(std::move(buf)), ...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `wal_size_`

```
    WalEntryIterator(std::vector<char> &&buf, size_t wal_size, bool is_backward)
        : is_backward_(is_backward), off_(0), buf_(std::move(buf)), w...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](wal_entry_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](wal_entry_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_entry_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
