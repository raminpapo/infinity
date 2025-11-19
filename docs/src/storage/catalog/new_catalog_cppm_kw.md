# Keywords Index: new_catalog.cppm

**Source:** `src/storage/catalog/new_catalog.cppm`
**Total Keywords:** 399

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `AddBlockLock`

```
public:
    Status AddBlockLock(std::string block_key);
    Status AddBlockLock(std::string block_key, TxnTimeStamp checkpoint_ts);
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `AddFtIndexCache`

```
public:
    Status AddFtIndexCache(std::string ft_index_cache_key, std::shared_ptr<TableIndexReaderCache> ft_index_cache);
    Status GetFtIndexCache(...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `AddFunctionSet`

```

    static void AddFunctionSet(NewCatalog *catalog, const std::shared_ptr<FunctionSet> &function_set);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `AddNewBlock`

```

    // static Status AddNewBlock(SegmentMeta &segment_meta, BlockID block_id, std::optional<BlockMeta> &block_meta);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `AddNewBlock1`

```

    static Status AddNewBlock1(SegmentMeta &segment_meta, TxnTimeStamp commit_ts, std::optional<BlockMeta> &block_meta);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `AddNewBlockColumn`

```
    static Status
    AddNewBlockColumn(BlockMeta &block_meta, size_t column_idx, const std::shared_ptr<ColumnDef> &column_def, std::optional<ColumnMe...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `AddNewBlockWithID`

```

    static Status AddNewBlockWithID(SegmentMeta &segment_meta, TxnTimeStamp commit_ts, std::optional<BlockMeta> &block_meta, BlockID block_id);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `AddNewChunkIndex1`

```

    static Status AddNewChunkIndex1(SegmentIndexMeta &segment_index_meta,
                                    NewTxn *new_txn,
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `AddNewDB`

```

    static Status AddNewDB(NewTxn *txn,
                           const std::string &db_id_str,
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `AddNewSegmentIndex1`

```
    static Status
    AddNewSegmentIndex1(TableIndexMeta &table_index_meta, NewTxn *new_txn, SegmentID segment_id, std::optional<SegmentIndexMeta> &se...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `AddNewSegmentWithID`

```

    static Status AddNewSegmentWithID(TableMeta &table_meta, TxnTimeStamp commit_ts, std::optional<SegmentMeta> &segment_meta, SegmentID segment_id);...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `AddNewTable`

```

    static Status AddNewTable(DBMeta &db_meta,
                              const std::string &table_id_str,
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `AddNewTableIndex`

```

    Status AddNewTableIndex(TableMeta &table_meta,
                            const std::string &index_id_str,
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `AddSegmentUpdateTS`

```
public:
    Status AddSegmentUpdateTS(std::string segment_update_ts_key, std::shared_ptr<SegmentUpdateTS> segment_update_ts);
    Status GetSegmentUpd...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `AddSpecialFunction`

```

    static void AddSpecialFunction(NewCatalog *catalog, const std::shared_ptr<SpecialFunction> &special_function);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `AppendProfileRecord`

```

    void AppendProfileRecord(std::shared_ptr<QueryProfiler> profiler) { history_.Enqueue(std::move(profiler)); }

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `AppendToScalarFunctionSet`

```

    static void AppendToScalarFunctionSet(NewCatalog *catalog, const std::shared_ptr<FunctionSet> &function_set);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `also`

```
public:
    // Currently, these function or function set can't be changed and also will not be persistent.
    std::unordered_map<std::string, std::sh...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `append_count_`

```
    bool dumping_mem_index_ = false;
    size_t append_count_{0};
};
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `atomic`

```
    ProfileHistory history_{DEFAULT_PROFILER_HISTORY_SIZE};
    std::atomic_bool enable_profile_{false};
    // bool is_vfs_{false};
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `atomic_bool`

```
    ProfileHistory history_{DEFAULT_PROFILER_HISTORY_SIZE};
    std::atomic_bool enable_profile_{false};
    // bool is_vfs_{false};
```

[↑ Back to docs](new_catalog_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `Bitmask`

```
struct RoaringBitmap;
using Bitmask = RoaringBitmap<true>;

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `BlockID`

```

    // static Status AddNewBlock(SegmentMeta &segment_meta, BlockID block_id, std::optional<BlockMeta> &block_meta);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `BlockLock`

```

export struct BlockLock {
    BlockLock() = default;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `BlockMeta`

```
export class SegmentMeta;
export class BlockMeta;
export class ColumnMeta;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `BlockOffset`

```

    bool Next(BlockOffset block_offset_begin, std::pair<BlockOffset, BlockOffset> &visible_range);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `BufferHandle`

```

    void Init(std::shared_ptr<BlockLock> block_lock, BufferHandle version_buffer_handle, TxnTimeStamp begin_ts, TxnTimeStamp commit_ts_);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `BufferObj`

```
export class ChunkIndexMeta;
class BufferObj;
export struct ColumnVector;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `base_name`

```
                                    size_t term_count,
                                    const std::string &base_name,
                             ...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `base_row_id`

```
                                    ChunkID chunk_id,
                                    RowID base_row_id,
                                    size_...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `begin_ts`

```

    void Init(std::shared_ptr<BlockLock> block_lock, BufferHandle version_buffer_handle, TxnTimeStamp begin_ts, TxnTimeStamp commit_ts_);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `begin_ts_`

```
    BufferHandle version_buffer_handle_;
    TxnTimeStamp begin_ts_ = 0;
    TxnTimeStamp commit_ts_ = 0;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `bitmask`

```

    static Status SetBlockDeleteBitmask(BlockMeta &block_meta, TxnTimeStamp begin_ts, TxnTimeStamp commit_ts, Bitmask &bitmask);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `block_id`

```

    // static Status AddNewBlock(SegmentMeta &segment_meta, BlockID block_id, std::optional<BlockMeta> &block_meta);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `block_info`

```

    static Status LoadFlushedBlock1(SegmentMeta &segment_meta, const WalBlockInfo &block_info, TxnTimeStamp checkpoint_ts);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `block_key`

```
public:
    Status AddBlockLock(std::string block_key);
    Status AddBlockLock(std::string block_key, TxnTimeStamp checkpoint_ts);
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `block_lock`

```

    void Init(std::shared_ptr<BlockLock> block_lock, BufferHandle version_buffer_handle, TxnTimeStamp begin_ts, TxnTimeStamp commit_ts_);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `block_lock_`

```
private:
    std::shared_ptr<BlockLock> block_lock_;
    BufferHandle version_buffer_handle_;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `block_lock_map_`

```
    std::shared_mutex block_lock_mtx_{};
    std::unordered_map<std::string, std::shared_ptr<BlockLock>> block_lock_map_{};

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `block_lock_mtx_`

```
private:
    std::shared_mutex block_lock_mtx_{};
    std::unordered_map<std::string, std::shared_ptr<BlockLock>> block_lock_map_{};
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `block_meta`

```

    // static Status AddNewBlock(SegmentMeta &segment_meta, BlockID block_id, std::optional<BlockMeta> &block_meta);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `block_offset_begin`

```

    bool Next(BlockOffset block_offset_begin, std::pair<BlockOffset, BlockOffset> &visible_range);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `block_offset_begin_`

```

    bool Next(std::pair<BlockOffset, BlockOffset> &visible_range) { return Next(block_offset_begin_, visible_range); }

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `block_offset_end`

```

    BlockOffset block_offset_end() const { return block_offset_end_; }

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `block_offset_end_`

```

    BlockOffset block_offset_end() const { return block_offset_end_; }

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `bool`

```

template <bool init_all_true>
struct RoaringBitmap;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `buffer_handle`

```
import :default_values;
import :buffer_handle;
import :profiler;
```

[↑ Back to docs](new_catalog_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `CheckColumnIfIndexed`

```

    static Status CheckColumnIfIndexed(TableMeta &table_meta, ColumnID column_id, bool &has_index);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `CheckSegmentRowsVisible`

```

    static Status CheckSegmentRowsVisible(SegmentMeta &segment_meta, TxnTimeStamp begin_ts, TxnTimeStamp commit_ts, Bitmask &bitmask);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `CheckTableIfDelete`

```

    static Status CheckTableIfDelete(TableMeta &table_meta, TxnTimeStamp begin_ts, bool &has_delete);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `ChunkID`

```
                                          std::optional<SegmentIndexMeta> &segment_index_meta,
                                          ChunkID next_...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `ChunkIndexMeta`

```
export class SegmentIndexMeta;
export class ChunkIndexMeta;
class BufferObj;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `ChunkInfoForCreateIndex`

```

struct ChunkInfoForCreateIndex;

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `CleanBlock`

```

    static Status CleanBlock(BlockMeta &block_meta, UsageFlag usage_flag);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `CleanBlockColumn`

```

    static Status CleanBlockColumn(ColumnMeta &column_meta, const ColumnDef *column_def, UsageFlag usage_flag);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `CleanChunkIndex`

```

    static Status CleanChunkIndex(ChunkIndexMeta &chunk_index_meta, UsageFlag usage_flag);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `CleanDB`

```

    static Status CleanDB(DBMeta &db_meta, TxnTimeStamp begin_ts, UsageFlag usage_flag);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `CleanSegment`

```

    static Status CleanSegment(SegmentMeta &segment_meta, TxnTimeStamp begin_ts, UsageFlag usage_flag);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `CleanSegmentIndex`

```

    static Status CleanSegmentIndex(SegmentIndexMeta &segment_index_meta, UsageFlag usage_flag);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `CleanTable`

```

    static Status CleanTable(TableMeta &table_meta, TxnTimeStamp begin_ts, UsageFlag usage_flag);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `CleanTableIndex`

```

    static Status CleanTableIndex(TableIndexMeta &table_index_meta, UsageFlag usage_flag);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `ColumnDef`

```
    std::unordered_map<std::string, std::shared_ptr<SpecialFunction>> special_functions_{};
    std::unordered_map<std::string, std::unique_ptr<Column...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `ColumnID`

```

    static Status CheckColumnIfIndexed(TableMeta &table_meta, ColumnID column_id, bool &has_index);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `ColumnMeta`

```
export class BlockMeta;
export class ColumnMeta;
export class TableIndexMeta;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `ColumnVector`

```
class BufferObj;
export struct ColumnVector;
struct MetaKey;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `ColumnVectorMode`

```

enum class ColumnVectorMode;

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `Config`

```
struct WalChunkIndexInfo;
struct Config;
struct MemIndexID;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `Currently`

```
public:
    // Currently, these function or function set can't be changed and also will not be persistent.
    std::unordered_map<std::string, std::sh...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `can`

```
public:
    // Currently, these function or function set can't be changed and also will not be persistent.
    std::unordered_map<std::string, std::sh...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `case`

```

// This enumerates type is to indicate which case the meta objects are used to.
export enum class UsageFlag {
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `cases`

```
    kTransform, // Used by catalog transformation from old json style to rocksdb.
    kOther,     // Other cases
};
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `catalog`

```

export module infinity_core:new_catalog;

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `catalog_cache_mtx_`

```

    mutable std::mutex catalog_cache_mtx_{};

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `changed`

```
public:
    // Currently, these function or function set can't be changed and also will not be persistent.
    std::unordered_map<std::string, std::sh...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `checkpoint_ts`

```
    BlockLock() = default;
    BlockLock(TxnTimeStamp checkpoint_ts) : checkpoint_ts_(checkpoint_ts) {}

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `checkpoint_ts_`

```
    BlockLock() = default;
    BlockLock(TxnTimeStamp checkpoint_ts) : checkpoint_ts_(checkpoint_ts) {}

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `chunk_id`

```
                                          std::optional<SegmentIndexMeta> &segment_index_meta,
                                          ChunkID next_...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `chunk_index_meta`

```
                                    size_t index_size,
                                    std::optional<ChunkIndexMeta> &chunk_index_meta);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `chunk_info`

```

    static Status LoadFlushedChunkIndex1(SegmentIndexMeta &segment_index_meta, const WalChunkIndexInfo &chunk_info, NewTxn *new_txn);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `class`

```

class NewTxn;
struct MemIndex;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `cleanup_ts`

```

    void SetLastCleanupTS(TxnTimeStamp cleanup_ts);
    TxnTimeStamp GetLastCleanupTS() const;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `col_def`

```
    static Status GetColumnVector(ColumnMeta &column_meta,
                                  const std::shared_ptr<ColumnDef> &col_def,
              ...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `column_def`

```

import column_def;
import extra_ddl_info;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `column_id`

```
    static Status
    AddNewBlockColumn(BlockMeta &block_meta, size_t column_idx, const std::shared_ptr<ColumnDef> &column_def, std::optional<ColumnMe...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `column_idx`

```
    static Status
    AddNewBlockColumn(BlockMeta &block_meta, size_t column_idx, const std::shared_ptr<ColumnDef> &column_def, std::optional<ColumnMe...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `column_meta`

```
    static Status
    AddNewBlockColumn(BlockMeta &block_meta, size_t column_idx, const std::shared_ptr<ColumnDef> &column_def, std::optional<ColumnMe...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `column_vector`

```
                                  const ColumnVectorMode &tipe,
                                  ColumnVector &column_vector);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `commit_ts`

```

    void Init(std::shared_ptr<BlockLock> block_lock, BufferHandle version_buffer_handle, TxnTimeStamp begin_ts, TxnTimeStamp commit_ts_);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `commit_ts_`

```

    void Init(std::shared_ptr<BlockLock> block_lock, BufferHandle version_buffer_handle, TxnTimeStamp begin_ts, TxnTimeStamp commit_ts_);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `const`

```

    BlockOffset block_offset_end() const { return block_offset_end_; }

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `cur`

```

    BlockOffset cur() const { return cur_; }

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `cur_`

```

    BlockOffset cur() const { return cur_; }

```

[↑ Back to docs](new_catalog_cppm_docs.md)


## D

### `DBMeta`

```
class TableIndexReaderCache;
export class DBMeta;
export class TableMeta;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `DEFAULT_PROFILER_HISTORY_SIZE`

```
private:
    ProfileHistory history_{DEFAULT_PROFILER_HISTORY_SIZE};
    std::atomic_bool enable_profile_{false};
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `DbCache`

```
class TableCache;
class DbCache;
class SystemCache;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `DropBlockLockByBlockKey`

```
    Status GetBlockLock(const std::string &block_key, std::shared_ptr<BlockLock> &block_lock);
    Status DropBlockLockByBlockKey(const std::string &b...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `DropFtIndexCacheByFtIndexCacheKey`

```
    Status GetFtIndexCache(const std::string &ft_index_cache_key, std::shared_ptr<TableIndexReaderCache> &ft_index_cache);
    Status DropFtIndexCache...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `DropMemIndexByMemIndexKey`

```
    std::shared_ptr<MemIndex> PopMemIndex(const std::string &mem_index_key);
    Status DropMemIndexByMemIndexKey(const std::string &mem_index_key);
 ...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `DropSegmentUpdateTSByKey`

```
    Status GetSegmentUpdateTS(const std::string &segment_update_ts_key, std::shared_ptr<SegmentUpdateTS> &segment_update_ts);
    void DropSegmentUpda...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `db_comment`

```
                           const std::string &db_name,
                           const std::string *db_comment,
                           std::share...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `db_id_str`

```
    static Status AddNewDB(NewTxn *txn,
                           const std::string &db_id_str,
                           TxnTimeStamp commit_ts,
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `db_meta`

```
                           const std::string *db_comment,
                           std::shared_ptr<DBMeta> &db_meta);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `db_name`

```
                           TxnTimeStamp commit_ts,
                           const std::string &db_name,
                           const std::string...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `default`

```
import :meta_info;
import :default_values;
import :buffer_handle;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `default_values`

```
import :meta_info;
import :default_values;
import :buffer_handle;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `drop_keys`

```
    static Status
    GetCleanedMeta(TxnTimeStamp ts, KVInstance *kv_instance, std::vector<std::shared_ptr<MetaKey>> &metas, std::vector<std::string> ...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `dumping_mem_index_`

```
    std::mutex mtx_;
    bool dumping_mem_index_ = false;
    size_t append_count_{0};
```

[↑ Back to docs](new_catalog_cppm_docs.md)


## E

### `Enqueue`

```

    void AppendProfileRecord(std::shared_ptr<QueryProfiler> profiler) { history_.Enqueue(std::move(profiler)); }

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `enable_profile_`

```
    // Profile related methods
    void SetProfile(bool flag) { enable_profile_ = flag; }

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `end`

```
    bool dumping_mem_index_ = false;
    size_t append_count_{0};
};
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `end_`

```
    bool dumping_mem_index_ = false;
    size_t append_count_{0};
};
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `enum`

```

enum class ColumnVectorMode;

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `enumerates`

```

// This enumerates type is to indicate which case the meta objects are used to.
export enum class UsageFlag {
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `explicit`

```
public:
    explicit NewCatalog(KVStore *kv_store);
    virtual ~NewCatalog();
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `export`

```

export module infinity_core:new_catalog;

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `extra_ddl_info`

```
import column_def;
import extra_ddl_info;
import internal_types;
```

[↑ Back to docs](new_catalog_cppm_docs.md)


## F

### `Function`

```
class SystemCache;
class FunctionSet;
class SpecialFunction;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `FunctionSet`

```
class SystemCache;
class FunctionSet;
class SpecialFunction;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `false`

```
    std::mutex mtx_;
    bool dumping_mem_index_ = false;
    size_t append_count_{0};
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `file_paths`

```

    static Status GetDBFilePaths(TxnTimeStamp begin_ts, TxnTimeStamp commit_ts, DBMeta &db_meta, std::vector<std::string> &file_paths);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `flag`

```
    // Profile related methods
    void SetProfile(bool flag) { enable_profile_ = flag; }

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `for_update`

```
public:
    std::shared_ptr<MemIndex> GetMemIndex(const std::string &mem_index_key, bool for_update);
    std::shared_ptr<MemIndex> PopMemIndex(const ...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `from`

```
export enum class UsageFlag {
    kTransform, // Used by catalog transformation from old json style to rocksdb.
    kOther,     // Other cases
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `ft_column_len_cnt_`

```
    u64 ft_column_len_sum_{}; // increase only
    u32 ft_column_len_cnt_{}; // increase only
};
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `ft_column_len_sum_`

```
export struct SegmentIndexFtInfo {
    u64 ft_column_len_sum_{}; // increase only
    u32 ft_column_len_cnt_{}; // increase only
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `ft_index_cache`

```
public:
    Status AddFtIndexCache(std::string ft_index_cache_key, std::shared_ptr<TableIndexReaderCache> ft_index_cache);
    Status GetFtIndexCache(...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `ft_index_cache_key`

```
public:
    Status AddFtIndexCache(std::string ft_index_cache_key, std::shared_ptr<TableIndexReaderCache> ft_index_cache);
    Status GetFtIndexCache(...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `ft_index_cache_map_`

```
    std::shared_mutex ft_index_cache_mtx_{};
    std::unordered_map<std::string, std::shared_ptr<TableIndexReaderCache>> ft_index_cache_map_{};

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `ft_index_cache_mtx_`

```
private:
    std::shared_mutex ft_index_cache_mtx_{};
    std::unordered_map<std::string, std::shared_ptr<TableIndexReaderCache>> ft_index_cache_map_{...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `function`

```
public:
    // Currently, these function or function set can't be changed and also will not be persistent.
    std::unordered_map<std::string, std::sh...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `function_name`

```
    // Function related methods
    static std::shared_ptr<FunctionSet> GetFunctionSetByName(NewCatalog *catalog, std::string function_name);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `function_set`

```
    // Currently, these function or function set can't be changed and also will not be persistent.
    std::unordered_map<std::string, std::shared_ptr...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `function_sets_`

```
    // Currently, these function or function set can't be changed and also will not be persistent.
    std::unordered_map<std::string, std::shared_ptr...
```

[↑ Back to docs](new_catalog_cppm_docs.md)


## G

### `GetAllMemIndexInfo`

```
    Status DropMemIndexByMemIndexKey(const std::string &mem_index_key);
    std::vector<std::pair<std::string, std::string>> GetAllMemIndexInfo();

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `GetAllMemIndexes`

```

    static Status GetAllMemIndexes(NewTxn *txn, std::vector<std::shared_ptr<MemIndex>> &mem_indexes, std::vector<MemIndexID> &mem_index_ids);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `GetBlockColumnFilePaths`

```

    static Status GetBlockColumnFilePaths(ColumnMeta &column_meta, std::vector<std::string> &file_paths);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `GetBlockFilePaths`

```

    static Status GetBlockFilePaths(BlockMeta &block_meta, std::vector<std::string> &file_paths, std::shared_ptr<ColumnDef> column_def = nullptr);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `GetBlockLock`

```
    Status AddBlockLock(std::string block_key, TxnTimeStamp checkpoint_ts);
    Status GetBlockLock(const std::string &block_key, std::shared_ptr<Bloc...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `GetBlockVisibleRange`

```

    static Status GetBlockVisibleRange(BlockMeta &block_meta, TxnTimeStamp begin_ts, TxnTimeStamp commit_ts, NewTxnGetVisibleRangeState &state);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `GetChunkIndexFilePaths`

```

    static Status GetChunkIndexFilePaths(ChunkIndexMeta &chunk_index_meta, std::vector<std::string> &file_paths);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `GetCleanedMeta`

```
    static Status
    GetCleanedMeta(TxnTimeStamp ts, KVInstance *kv_instance, std::vector<std::shared_ptr<MetaKey>> &metas, std::vector<std::string> ...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `GetColumnFilePaths`

```
    static Status
    GetColumnFilePaths(TxnTimeStamp begin_ts, TableMeta &table_meta, std::shared_ptr<ColumnDef> column_def, std::vector<std::string>...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `GetColumnVector`

```

    static Status GetColumnVector(ColumnMeta &column_meta,
                                  const std::shared_ptr<ColumnDef> &col_def,
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `GetCreateTSVector`

```

    static Status GetCreateTSVector(BlockMeta &block_meta, size_t offset, size_t row_count, ColumnVector &column_vector);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `GetDBFilePaths`

```

    static Status GetDBFilePaths(TxnTimeStamp begin_ts, TxnTimeStamp commit_ts, DBMeta &db_meta, std::vector<std::string> &file_paths);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `GetDeleteTSVector`

```

    static Status GetDeleteTSVector(BlockMeta &block_meta, size_t offset, size_t row_count, ColumnVector &column_vector);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `GetElement`

```

    const QueryProfiler *GetProfileRecord(size_t index) { return history_.GetElement(index); }

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `GetElements`

```

    std::vector<std::shared_ptr<QueryProfiler>> GetProfileRecords() { return history_.GetElements(); }

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `GetEncodeKeys`

```
    GetCleanedMeta(TxnTimeStamp ts, KVInstance *kv_instance, std::vector<std::shared_ptr<MetaKey>> &metas, std::vector<std::string> &drop_keys);
    s...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `GetFtIndexCache`

```
    Status AddFtIndexCache(std::string ft_index_cache_key, std::shared_ptr<TableIndexReaderCache> ft_index_cache);
    Status GetFtIndexCache(const st...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `GetFunctionSetByName`

```
    // Function related methods
    static std::shared_ptr<FunctionSet> GetFunctionSetByName(NewCatalog *catalog, std::string function_name);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `GetLastCleanupTS`

```
    void SetLastCleanupTS(TxnTimeStamp cleanup_ts);
    TxnTimeStamp GetLastCleanupTS() const;

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `GetMemIndex`

```
public:
    std::shared_ptr<MemIndex> GetMemIndex(const std::string &mem_index_key, bool for_update);
    std::shared_ptr<MemIndex> PopMemIndex(const ...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `GetProfile`

```

    [[nodiscard]] bool GetProfile() const { return enable_profile_; }

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `GetProfileRecord`

```

    const QueryProfiler *GetProfileRecord(size_t index) { return history_.GetElement(index); }

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `GetProfileRecords`

```

    std::vector<std::shared_ptr<QueryProfiler>> GetProfileRecords() { return history_.GetElements(); }

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `GetSegmentFilePaths`

```

    static Status GetSegmentFilePaths(TxnTimeStamp begin_ts,
                                      SegmentMeta &segment_meta,
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `GetSegmentIndexFilepaths`

```

    static Status GetSegmentIndexFilepaths(SegmentIndexMeta &segment_index_meta, std::vector<std::string> &file_paths);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `GetSegmentUpdateTS`

```
    Status AddSegmentUpdateTS(std::string segment_update_ts_key, std::shared_ptr<SegmentUpdateTS> segment_update_ts);
    Status GetSegmentUpdateTS(co...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `GetSpecialFunctionByNameNoExcept`

```

    static std::tuple<SpecialFunction *, Status> GetSpecialFunctionByNameNoExcept(NewCatalog *catalog, std::string function_name);
};
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `GetTableFilePaths`

```

    static Status GetTableFilePaths(TxnTimeStamp begin_ts,
                                    TableMeta &table_meta,
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `GetTableIndexFilePaths`

```

    static Status GetTableIndexFilePaths(TableIndexMeta &table_index_meta, std::vector<std::string> &file_paths);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_catalog_cppm_docs.md)


## H

### `HistoryCapacity`

```

    size_t ProfileHistorySize() const { return history_.HistoryCapacity(); }

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `has_delete`

```

    static Status CheckTableIfDelete(TableMeta &table_meta, TxnTimeStamp begin_ts, bool &has_delete);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `has_index`

```

    static Status CheckColumnIfIndexed(TableMeta &table_meta, ColumnID column_id, bool &has_index);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `history_`

```

    void AppendProfileRecord(std::shared_ptr<QueryProfiler> profiler) { history_.Enqueue(std::move(profiler)); }

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_catalog_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `IndexBase`

```
class TableDef;
class IndexBase;

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `Init`

```

    void Init(std::shared_ptr<BlockLock> block_lock, BufferHandle version_buffer_handle, TxnTimeStamp begin_ts, TxnTimeStamp commit_ts_);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `InitCatalog`

```
public:
    static Status InitCatalog(MetaCache *meta_cache, KVInstance *kv_instance, TxnTimeStamp checkpoint_ts);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `import`

```

import :status;
import :meta_info;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `increase`

```
export struct SegmentIndexFtInfo {
    u64 ft_column_len_sum_{}; // increase only
    u32 ft_column_len_cnt_{}; // increase only
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `index`

```
    std::mutex mtx_;
    bool dumping_mem_index_ = false;
    size_t append_count_{0};
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `index_base`

```
                            TxnTimeStamp commit_ts,
                            const std::shared_ptr<IndexBase> &index_base,
                        ...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `index_id_str`

```
    Status AddNewTableIndex(TableMeta &table_meta,
                            const std::string &index_id_str,
                            TxnTimeSta...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `index_size`

```
                                    const std::string &base_name,
                                    size_t index_size,
                             ...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `indicate`

```

// This enumerates type is to indicate which case the meta objects are used to.
export enum class UsageFlag {
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `infinity`

```

export module infinity_core:new_catalog;

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:new_catalog;

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `init_all_true`

```

template <bool init_all_true>
struct RoaringBitmap;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `internal_types`

```
import extra_ddl_info;
import internal_types;

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `is_link_files`

```
                                        std::optional<ChunkIndexMeta> &chunk_index_meta,
                                        bool is_link_files = ...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `is_vfs_`

```
    std::atomic_bool enable_profile_{false};
    // bool is_vfs_{false};
    std::atomic<TxnTimeStamp> last_cleanup_ts_{0};
```

[↑ Back to docs](new_catalog_cppm_docs.md)


## J

### `json`

```
export enum class UsageFlag {
    kTransform, // Used by catalog transformation from old json style to rocksdb.
    kOther,     // Other cases
```

[↑ Back to docs](new_catalog_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `KVInstance`

```
class KVStore;
class KVInstance;
class TableDef;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `KVStore`

```
struct MetaKey;
class KVStore;
class KVInstance;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `kv_instance`

```
    static Status
    GetCleanedMeta(TxnTimeStamp ts, KVInstance *kv_instance, std::vector<std::shared_ptr<MetaKey>> &metas, std::vector<std::string> ...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `kv_store`

```
public:
    explicit NewCatalog(KVStore *kv_store);
    virtual ~NewCatalog();
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `kv_store_`

```
private:
    KVStore *kv_store_{};

```

[↑ Back to docs](new_catalog_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `LoadFlushedBlock1`

```

    static Status LoadFlushedBlock1(SegmentMeta &segment_meta, const WalBlockInfo &block_info, TxnTimeStamp checkpoint_ts);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `LoadFlushedChunkIndex1`

```

    static Status LoadFlushedChunkIndex1(SegmentIndexMeta &segment_index_meta, const WalChunkIndexInfo &chunk_info, NewTxn *new_txn);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `LoadFlushedSegment2`

```

    static Status LoadFlushedSegment2(TableMeta &table_meta, const WalSegmentInfo &segment_info, TxnTimeStamp checkpoint_ts);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `LoadImportedOrCompactedSegment`

```

    static Status LoadImportedOrCompactedSegment(TableMeta &table_meta, const WalSegmentInfo &segment_info, TxnTimeStamp commit_ts);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `last_cleanup_ts_`

```
    // bool is_vfs_{false};
    std::atomic<TxnTimeStamp> last_cleanup_ts_{0};

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](new_catalog_cppm_docs.md)


## M

### `MakeMetaKeys`

```
    std::shared_ptr<MetaTree> MakeMetaTree() const;
    std::vector<std::shared_ptr<MetaKey>> MakeMetaKeys() const;
    std::unique_ptr<SystemCache> R...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `MakeMetaTree`

```
public:
    std::shared_ptr<MetaTree> MakeMetaTree() const;
    std::vector<std::shared_ptr<MetaKey>> MakeMetaKeys() const;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `MemIndex`

```
class NewTxn;
struct MemIndex;
class TableIndexReaderCache;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `MemIndexID`

```
struct Config;
struct MemIndexID;
class TableCache;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `MemIndexRecover`

```

    static Status MemIndexRecover(NewTxn *txn);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `MetaCache`

```
class SpecialFunction;
class MetaCache;

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `MetaKey`

```
export struct ColumnVector;
struct MetaKey;
class KVStore;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `MetaTree`

```
public:
    std::shared_ptr<MetaTree> MakeMetaTree() const;
    std::vector<std::shared_ptr<MetaKey>> MakeMetaKeys() const;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `max_ts_`

```
    TxnTimeStamp min_ts_{};
    TxnTimeStamp max_ts_{};
    TxnTimeStamp checkpoint_ts_{};
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `mem_index_ids`

```

    static Status GetAllMemIndexes(NewTxn *txn, std::vector<std::shared_ptr<MemIndex>> &mem_indexes, std::vector<MemIndexID> &mem_index_ids);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `mem_index_key`

```
public:
    std::shared_ptr<MemIndex> GetMemIndex(const std::string &mem_index_key, bool for_update);
    std::shared_ptr<MemIndex> PopMemIndex(const ...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `mem_index_map_`

```
    mutable std::shared_mutex mem_index_mtx_{};
    std::unordered_map<std::string, std::shared_ptr<MemIndex>> mem_index_map_{};

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `mem_index_mtx_`

```
private:
    mutable std::shared_mutex mem_index_mtx_{};
    std::unordered_map<std::string, std::shared_ptr<MemIndex>> mem_index_map_{};
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `mem_indexes`

```

    static Status GetAllMemIndexes(NewTxn *txn, std::vector<std::shared_ptr<MemIndex>> &mem_indexes, std::vector<MemIndexID> &mem_index_ids);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `meta`

```
import :status;
import :meta_info;
import :default_values;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `meta_cache`

```
public:
    static Status InitCatalog(MetaCache *meta_cache, KVInstance *kv_instance, TxnTimeStamp checkpoint_ts);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `meta_info`

```
import :status;
import :meta_info;
import :default_values;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `meta_tree`

```
import :storage;
import :meta_tree;

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `metas`

```
    static Status
    GetCleanedMeta(TxnTimeStamp ts, KVInstance *kv_instance, std::vector<std::shared_ptr<MetaKey>> &metas, std::vector<std::string> ...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `methods`

```

    // Profile related methods
    void SetProfile(bool flag) { enable_profile_ = flag; }
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `min_ts_`

```
    std::shared_mutex mtx_;
    TxnTimeStamp min_ts_{};
    TxnTimeStamp max_ts_{};
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `module`

```

export module infinity_core:new_catalog;

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `move`

```

    void AppendProfileRecord(std::shared_ptr<QueryProfiler> profiler) { history_.Enqueue(std::move(profiler)); }

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `mtx_`

```
export struct TableLockForMemIndex {
    std::mutex mtx_;
    bool dumping_mem_index_ = false;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `mutable`

```

    mutable std::mutex catalog_cache_mtx_{};

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `mutex`

```
export struct TableLockForMemIndex {
    std::mutex mtx_;
    bool dumping_mem_index_ = false;
```

[↑ Back to docs](new_catalog_cppm_docs.md)


## N

### `NewCatalog`

```

export struct NewCatalog {
public:
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `NewTxn`

```

class NewTxn;
struct MemIndex;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `NewTxnBlockVisitor`

```

export class NewTxnBlockVisitor {
public:
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `NewTxnGetVisibleRangeState`

```

export class NewTxnGetVisibleRangeState {
public:
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `Next`

```

    bool Next(BlockOffset block_offset_begin, std::pair<BlockOffset, BlockOffset> &visible_range);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `new_catalog`

```

export module infinity_core:new_catalog;

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `new_size`

```

    void ResizeProfileHistory(size_t new_size) { history_.Resize(new_size); }

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `new_txn`

```
    static Status RestoreNewSegmentIndex1(TableIndexMeta &table_index_meta,
                                          NewTxn *new_txn,
               ...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `next_chunk_id`

```
                                          std::optional<SegmentIndexMeta> &segment_index_meta,
                                          ChunkID next_...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] bool GetProfile() const { return enable_profile_; }

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `nullptr`

```
private:
    NewTxnGetVisibleRangeState *visit_state_ = nullptr;
    std::pair<BlockOffset, BlockOffset> visible_range_ = {0, 0};
```

[↑ Back to docs](new_catalog_cppm_docs.md)


## O

### `Other`

```
    kTransform, // Used by catalog transformation from old json style to rocksdb.
    kOther,     // Other cases
};
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `objects`

```

// This enumerates type is to indicate which case the meta objects are used to.
export enum class UsageFlag {
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `offset`

```

    bool Next(BlockOffset block_offset_begin, std::pair<BlockOffset, BlockOffset> &visible_range);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `old`

```
export enum class UsageFlag {
    kTransform, // Used by catalog transformation from old json style to rocksdb.
    kOther,     // Other cases
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `only`

```
export struct SegmentIndexFtInfo {
    u64 ft_column_len_sum_{}; // increase only
    u32 ft_column_len_cnt_{}; // increase only
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `optional`

```

    std::optional<BlockOffset> Next();

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `or`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_catalog_cppm_docs.md)


## P

### `PopMemIndex`

```
    std::shared_ptr<MemIndex> GetMemIndex(const std::string &mem_index_key, bool for_update);
    std::shared_ptr<MemIndex> PopMemIndex(const std::str...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `Profile`

```

    // Profile related methods
    void SetProfile(bool flag) { enable_profile_ = flag; }
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `ProfileHistory`

```

    void ResizeProfileHistory(size_t new_size) { history_.Resize(new_size); }

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `ProfileHistorySize`

```

    size_t ProfileHistorySize() const { return history_.HistoryCapacity(); }

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `pair`

```

    bool Next(BlockOffset block_offset_begin, std::pair<BlockOffset, BlockOffset> &visible_range);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `persistent`

```
public:
    // Currently, these function or function set can't be changed and also will not be persistent.
    std::unordered_map<std::string, std::sh...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `private`

```

private:
    std::shared_ptr<BlockLock> block_lock_;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `profiler`

```
import :buffer_handle;
import :profiler;
import :storage;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `public`

```
export class NewTxnGetVisibleRangeState {
public:
    NewTxnGetVisibleRangeState() = default;
```

[↑ Back to docs](new_catalog_cppm_docs.md)


## Q

### `QueryProfiler`

```

    void AppendProfileRecord(std::shared_ptr<QueryProfiler> profiler) { history_.Enqueue(std::move(profiler)); }

```

[↑ Back to docs](new_catalog_cppm_docs.md)


## R

### `Resize`

```

    void ResizeProfileHistory(size_t new_size) { history_.Resize(new_size); }

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `ResizeProfileHistory`

```

    void ResizeProfileHistory(size_t new_size) { history_.Resize(new_size); }

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `RestoreCatalogCache`

```
    std::vector<std::shared_ptr<MetaKey>> MakeMetaKeys() const;
    std::unique_ptr<SystemCache> RestoreCatalogCache(Storage *storage_ptr);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `RestoreNewChunkIndex1`

```

    static Status RestoreNewChunkIndex1(SegmentIndexMeta &segment_index_meta,
                                        NewTxn *new_txn,
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `RestoreNewSegmentIndex1`

```

    static Status RestoreNewSegmentIndex1(TableIndexMeta &table_index_meta,
                                          NewTxn *new_txn,
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `RoaringBitmap`

```
template <bool init_all_true>
struct RoaringBitmap;
using Bitmask = RoaringBitmap<true>;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `RowID`

```
                                    ChunkID chunk_id,
                                    RowID base_row_id,
                                    size_...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `related`

```

    // Profile related methods
    void SetProfile(bool flag) { enable_profile_ = flag; }
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `return`

```

    bool Next(std::pair<BlockOffset, BlockOffset> &visible_range) { return Next(block_offset_begin_, visible_range); }

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `rocksdb`

```
export enum class UsageFlag {
    kTransform, // Used by catalog transformation from old json style to rocksdb.
    kOther,     // Other cases
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `row_count`

```
                                    RowID base_row_id,
                                    size_t row_count,
                                    size_...
```

[↑ Back to docs](new_catalog_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `SegmentID`

```

    static Status AddNewSegmentWithID(TableMeta &table_meta, TxnTimeStamp commit_ts, std::optional<SegmentMeta> &segment_meta, SegmentID segment_id);...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `SegmentIndexFtInfo`

```

export struct SegmentIndexFtInfo {
    u64 ft_column_len_sum_{}; // increase only
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `SegmentIndexMeta`

```
export class TableIndexMeta;
export class SegmentIndexMeta;
export class ChunkIndexMeta;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `SegmentMeta`

```
export class TableMeta;
export class SegmentMeta;
export class BlockMeta;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `SegmentUpdateTS`

```

export struct SegmentUpdateTS {
    std::shared_mutex mtx_;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `SetBlockDeleteBitmask`

```

    static Status SetBlockDeleteBitmask(BlockMeta &block_meta, TxnTimeStamp begin_ts, TxnTimeStamp commit_ts, Bitmask &bitmask);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `SetBlockOffsetBegin`

```

    void SetBlockOffsetBegin(BlockOffset block_offset_begin) { block_offset_begin_ = block_offset_begin; }

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `SetLastCleanupTS`

```

    void SetLastCleanupTS(TxnTimeStamp cleanup_ts);
    TxnTimeStamp GetLastCleanupTS() const;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `SetProfile`

```
    // Profile related methods
    void SetProfile(bool flag) { enable_profile_ = flag; }

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `SpecialFunction`

```
class FunctionSet;
class SpecialFunction;
class MetaCache;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `Status`

```
    virtual ~NewCatalog();
    static Status Init(KVStore *kv_store);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `Storage`

```
    std::vector<std::shared_ptr<MetaKey>> MakeMetaKeys() const;
    std::unique_ptr<SystemCache> RestoreCatalogCache(Storage *storage_ptr);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `SystemCache`

```
class DbCache;
class SystemCache;
class FunctionSet;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `segment_id`

```

    static Status AddNewSegmentWithID(TableMeta &table_meta, TxnTimeStamp commit_ts, std::optional<SegmentMeta> &segment_meta, SegmentID segment_id);...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `segment_index_meta`

```
                                          SegmentID segment_id,
                                          std::optional<SegmentIndexMeta> &segment_ind...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `segment_info`

```

    static Status LoadFlushedSegment2(TableMeta &table_meta, const WalSegmentInfo &segment_info, TxnTimeStamp checkpoint_ts);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `segment_meta`

```

    static Status AddNewSegmentWithID(TableMeta &table_meta, TxnTimeStamp commit_ts, std::optional<SegmentMeta> &segment_meta, SegmentID segment_id);...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `segment_update_ts`

```
public:
    Status AddSegmentUpdateTS(std::string segment_update_ts_key, std::shared_ptr<SegmentUpdateTS> segment_update_ts);
    Status GetSegmentUpd...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `segment_update_ts_key`

```
public:
    Status AddSegmentUpdateTS(std::string segment_update_ts_key, std::shared_ptr<SegmentUpdateTS> segment_update_ts);
    Status GetSegmentUpd...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `segment_update_ts_map_`

```
    std::shared_mutex segment_update_ts_mtx_{};
    std::unordered_map<std::string, std::shared_ptr<SegmentUpdateTS>> segment_update_ts_map_{};

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `segment_update_ts_mtx_`

```
private:
    std::shared_mutex segment_update_ts_mtx_{};
    std::unordered_map<std::string, std::shared_ptr<SegmentUpdateTS>> segment_update_ts_map_{...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `set`

```

    bool Next(BlockOffset block_offset_begin, std::pair<BlockOffset, BlockOffset> &visible_range);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `shared_mutex`

```

    std::shared_mutex mtx_;
    TxnTimeStamp min_ts_{};
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `shared_ptr`

```

    void Init(std::shared_ptr<BlockLock> block_lock, BufferHandle version_buffer_handle, TxnTimeStamp begin_ts, TxnTimeStamp commit_ts_);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `size_t`

```
    bool dumping_mem_index_ = false;
    size_t append_count_{0};
};
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `special_columns_`

```
    std::unordered_map<std::string, std::shared_ptr<SpecialFunction>> special_functions_{};
    std::unordered_map<std::string, std::unique_ptr<Column...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `special_function`

```
    std::unordered_map<std::string, std::shared_ptr<FunctionSet>> function_sets_{};
    std::unordered_map<std::string, std::shared_ptr<SpecialFunctio...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `special_functions_`

```
    std::unordered_map<std::string, std::shared_ptr<FunctionSet>> function_sets_{};
    std::unordered_map<std::string, std::shared_ptr<SpecialFunctio...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `state`

```
public:
    NewTxnBlockVisitor(NewTxnGetVisibleRangeState *visit_state) : visit_state_(visit_state) {}

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `static`

```
    virtual ~NewCatalog();
    static Status Init(KVStore *kv_store);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `status`

```

import :status;
import :meta_info;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `std`

```
export struct TableLockForMemIndex {
    std::mutex mtx_;
    bool dumping_mem_index_ = false;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `storage`

```
import :profiler;
import :storage;
import :meta_tree;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `storage_ptr`

```
    std::vector<std::shared_ptr<MetaKey>> MakeMetaKeys() const;
    std::unique_ptr<SystemCache> RestoreCatalogCache(Storage *storage_ptr);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `string`

```
public:
    Status AddBlockLock(std::string block_key);
    Status AddBlockLock(std::string block_key, TxnTimeStamp checkpoint_ts);
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `struct`

```
class NewTxn;
struct MemIndex;
class TableIndexReaderCache;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `style`

```
export enum class UsageFlag {
    kTransform, // Used by catalog transformation from old json style to rocksdb.
    kOther,     // Other cases
```

[↑ Back to docs](new_catalog_cppm_docs.md)


## T

### `TableCache`

```
struct MemIndexID;
class TableCache;
class DbCache;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `TableDef`

```
class KVInstance;
class TableDef;
class IndexBase;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `TableIndexMeta`

```
export class ColumnMeta;
export class TableIndexMeta;
export class SegmentIndexMeta;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `TableIndexReaderCache`

```
struct MemIndex;
class TableIndexReaderCache;
export class DBMeta;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `TableLockForMemIndex`

```

export struct TableLockForMemIndex {
    std::mutex mtx_;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `TableMeta`

```
export class DBMeta;
export class TableMeta;
export class SegmentMeta;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `This`

```

// This enumerates type is to indicate which case the meta objects are used to.
export enum class UsageFlag {
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `TxnTimeStamp`

```
    BlockLock() = default;
    BlockLock(TxnTimeStamp checkpoint_ts) : checkpoint_ts_(checkpoint_ts) {}

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `table_cache_map_`

```

    std::unordered_map<u64, std::shared_ptr<std::unordered_map<u64, std::shared_ptr<TableCache>>>> table_cache_map_{};

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `table_def`

```
                              TxnTimeStamp commit_ts,
                              const std::shared_ptr<TableDef> &table_def,
                      ...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `table_id_str`

```
    static Status AddNewTable(DBMeta &db_meta,
                              const std::string &table_id_str,
                              TxnTimeSta...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `table_index_meta`

```
                            const std::shared_ptr<IndexBase> &index_base,
                            std::shared_ptr<TableIndexMeta> &table_index_met...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `table_meta`

```
                              const std::shared_ptr<TableDef> &table_def,
                              std::shared_ptr<TableMeta> &table_meta);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `template`

```

template <bool init_all_true>
struct RoaringBitmap;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `term_count`

```
                                    size_t row_count,
                                    size_t term_count,
                                    const...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `these`

```
public:
    // Currently, these function or function set can't be changed and also will not be persistent.
    std::unordered_map<std::string, std::sh...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `tipe`

```
                                  size_t row_count,
                                  const ColumnVectorMode &tipe,
                                  ...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `transformation`

```
export enum class UsageFlag {
    kTransform, // Used by catalog transformation from old json style to rocksdb.
    kOther,     // Other cases
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `true`

```

template <bool init_all_true>
struct RoaringBitmap;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `ts_`

```
    BlockLock() = default;
    BlockLock(TxnTimeStamp checkpoint_ts) : checkpoint_ts_(checkpoint_ts) {}

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `tuple`

```

    static std::tuple<SpecialFunction *, Status> GetSpecialFunctionByNameNoExcept(NewCatalog *catalog, std::string function_name);
};
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `txn`

```

    static Status MemIndexRecover(NewTxn *txn);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `type`

```
import extra_ddl_info;
import internal_types;

```

[↑ Back to docs](new_catalog_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `UsageFlag`

```
// This enumerates type is to indicate which case the meta objects are used to.
export enum class UsageFlag {
    kTransform, // Used by catalog trans...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `Used`

```
export enum class UsageFlag {
    kTransform, // Used by catalog transformation from old json style to rocksdb.
    kOther,     // Other cases
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `u32`

```
    u64 ft_column_len_sum_{}; // increase only
    u32 ft_column_len_cnt_{}; // increase only
};
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `u64`

```
export struct SegmentIndexFtInfo {
    u64 ft_column_len_sum_{}; // increase only
    u32 ft_column_len_cnt_{}; // increase only
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `unique_ptr`

```
    std::vector<std::shared_ptr<MetaKey>> MakeMetaKeys() const;
    std::unique_ptr<SystemCache> RestoreCatalogCache(Storage *storage_ptr);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `unordered_map`

```

    std::unordered_map<u64, std::shared_ptr<std::unordered_map<u64, std::shared_ptr<TableCache>>>> table_cache_map_{};

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `usage_flag`

```

    static Status CleanDB(DBMeta &db_meta, TxnTimeStamp begin_ts, UsageFlag usage_flag);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `used`

```

// This enumerates type is to indicate which case the meta objects are used to.
export enum class UsageFlag {
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `using`

```
struct RoaringBitmap;
using Bitmask = RoaringBitmap<true>;

```

[↑ Back to docs](new_catalog_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `vector`

```
    std::shared_ptr<MetaTree> MakeMetaTree() const;
    std::vector<std::shared_ptr<MetaKey>> MakeMetaKeys() const;
    std::unique_ptr<SystemCache> R...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `version_buffer_handle`

```

    void Init(std::shared_ptr<BlockLock> block_lock, BufferHandle version_buffer_handle, TxnTimeStamp begin_ts, TxnTimeStamp commit_ts_);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `version_buffer_handle_`

```
    std::shared_ptr<BlockLock> block_lock_;
    BufferHandle version_buffer_handle_;
    TxnTimeStamp begin_ts_ = 0;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `virtual`

```
    explicit NewCatalog(KVStore *kv_store);
    virtual ~NewCatalog();
    static Status Init(KVStore *kv_store);
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `visible_range`

```

    bool Next(BlockOffset block_offset_begin, std::pair<BlockOffset, BlockOffset> &visible_range);

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `visible_range_`

```
    NewTxnGetVisibleRangeState *visit_state_ = nullptr;
    std::pair<BlockOffset, BlockOffset> visible_range_ = {0, 0};
    BlockOffset cur_ = 0;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `visit_state`

```
public:
    NewTxnBlockVisitor(NewTxnGetVisibleRangeState *visit_state) : visit_state_(visit_state) {}

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `visit_state_`

```
public:
    NewTxnBlockVisitor(NewTxnGetVisibleRangeState *visit_state) : visit_state_(visit_state) {}

```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `void`

```

    void Init(std::shared_ptr<BlockLock> block_lock, BufferHandle version_buffer_handle, TxnTimeStamp begin_ts, TxnTimeStamp commit_ts_);

```

[↑ Back to docs](new_catalog_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `WalBlockInfo`

```
struct WalSegmentInfo;
struct WalBlockInfo;
struct WalChunkIndexInfo;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `WalChunkIndexInfo`

```
struct WalBlockInfo;
struct WalChunkIndexInfo;
struct Config;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `WalSegmentInfo`

```

struct WalSegmentInfo;
struct WalBlockInfo;
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `which`

```

// This enumerates type is to indicate which case the meta objects are used to.
export enum class UsageFlag {
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `will`

```
public:
    // Currently, these function or function set can't be changed and also will not be persistent.
    std::unordered_map<std::string, std::sh...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_catalog_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_catalog_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_catalog_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
