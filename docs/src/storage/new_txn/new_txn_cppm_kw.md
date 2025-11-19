# Keywords Index: new_txn.cppm

**Source:** `src/storage/new_txn/new_txn.cppm`
**Total Keywords:** 500

---


## A

### `ADMIN`

```

    // ADMIN command which allowed in follower and learner
    bool allowed_in_reader_{false};
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `AddCacheInfo`

```
    void AddMetaCache(const std::shared_ptr<MetaBaseCache> &meta_base_cache);
    void AddCacheInfo(const std::shared_ptr<CacheInfo> &cache_info);
   ...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `AddColumns`

```
struct WalCmdRenameTableV2;
struct WalCmdAddColumnsV2;
struct WalCmdDropColumnsV2;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `AddColumnsData`

```

    Status AddColumnsData(TableMeta &table_meta, const std::vector<std::shared_ptr<ColumnDef>> &column_defs, const std::vector<u32> &column_idx_list)...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `AddColumnsDataInBlock`

```

    Status AddColumnsDataInBlock(BlockMeta &block_meta,
                                 const std::vector<std::shared_ptr<ColumnDef>> &column_defs,
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `AddColumnsDataInSegment`

```

    Status AddColumnsDataInSegment(SegmentMeta &segment_meta,
                                   const std::vector<std::shared_ptr<ColumnDef>> &colum...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `AddColumnsTxnStore`

```
struct ImportTxnStore;
struct AddColumnsTxnStore;
struct DropColumnsTxnStore;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `AddMetaCache`

```

    void AddMetaCache(const std::shared_ptr<MetaBaseCache> &meta_base_cache);
    void AddCacheInfo(const std::shared_ptr<CacheInfo> &cache_info);
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `AddMetaKeyForCommit`

```

    void AddMetaKeyForCommit(const std::string &key);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `AddSegmentVersion`

```

    Status AddSegmentVersion(WalSegmentInfo &segment_info, SegmentMeta &segment_meta);
    Status CommitSegmentVersion(WalSegmentInfo &segment_info, ...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `AddSemaphore`

```

    void AddSemaphore(std::unique_ptr<std::binary_semaphore> sema);
    const std::vector<std::unique_ptr<std::binary_semaphore>> &semas() const;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `AlterIndexByParams`

```
public:
    Status AlterIndexByParams(const std::string &db_name,
                              const std::string &table_name,
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `AlterSegmentIndexByParams`

```

    Status AlterSegmentIndexByParams(SegmentIndexMeta &segment_index_meta, const std::vector<std::unique_ptr<InitParameter>> &params);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `Append`

```
struct WalCmdImportV2;
struct WalCmdAppendV2;
struct WalCmdDeleteV2;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `AppendInBlock`

```
    // DML
    Status AppendInBlock(BlockMeta &block_meta, size_t block_offset, size_t append_rows, const DataBlock *input_block, size_t input_offset)...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `AppendInColumn`

```

    Status AppendInColumn(ColumnMeta &column_meta, size_t dest_offset, size_t append_rows, const ColumnVector &column_vector, size_t source_offset);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `AppendIndex`

```

    Status AppendIndex(TableIndexMeta &table_index_meta, const std::pair<RowID, u64> &append_range);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `AppendInner`

```
private:
    Status AppendInner(const std::string &db_name,
                       const std::string &table_name,
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `AppendMemIndex`

```

    Status AppendMemIndex(SegmentIndexMeta &segment_index_meta, BlockID block_id, const ColumnVector &col, BlockOffset offset, BlockOffset row_cnt);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `AppendState`

```

struct AppendState;
enum class DumpIndexCause;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `AppendTxnStore`

```
struct CreateTableTxnStore;
struct AppendTxnStore;
struct ImportTxnStore;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `ApplyTableSnapshot`

```

    // Status ApplyTableSnapshot(const std::shared_ptr<TableSnapshotInfo> &table_snapshot_info);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `abort_ts`

```

    Status PostRollback(TxnTimeStamp abort_ts);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `access`

```

    // Some transaction need to pass the txn access right check in txn commit phase;
    void SetReaderAllowed(bool allowed) { allowed_in_reader_ = a...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `add_columns_cmd`

```
    Status PrepareCommitRenameTable(const WalCmdRenameTableV2 *create_table_cmd);
    Status PrepareCommitAddColumns(const WalCmdAddColumnsV2 *add_col...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `allowed`

```
    // Some transaction need to pass the txn access right check in txn commit phase;
    void SetReaderAllowed(bool allowed) { allowed_in_reader_ = al...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `allowed_in_reader_`

```
    // Some transaction need to pass the txn access right check in txn commit phase;
    void SetReaderAllowed(bool allowed) { allowed_in_reader_ = al...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `alter_index_cmd`

```

    Status ReplayAlterIndexByParams(WalCmdAlterIndexV2 *alter_index_cmd);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `append_cmd`

```
    Status PrepareCommitReplayImport(WalCmdImportV2 *import_cmd);
    Status CommitBottomAppend(WalCmdAppendV2 *append_cmd);
    Status PrepareCommitD...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `append_range`

```

    Status AppendIndex(TableIndexMeta &table_index_meta, const std::pair<RowID, u64> &append_range);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `append_ranges`

```
    Status
    CountMemIndexGapInSegment(SegmentIndexMeta &segment_index_meta, SegmentMeta &segment_meta, std::vector<std::pair<RowID, u64>> &append_r...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `append_rows`

```
    // DML
    Status AppendInBlock(BlockMeta &block_meta, size_t block_offset, size_t append_rows, const DataBlock *input_block, size_t input_offset)...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `auto_checkpoint`

```
public:
    Status Checkpoint(TxnTimeStamp last_ckp_ts, bool auto_checkpoint);

```

[↑ Back to docs](new_txn_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `BaseTxnStore`

```

struct BaseTxnStore;
struct CreateDBTxnStore;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `Begin`

```
    // 1. CreateTxn
    // 2. Begin
    // 3. Commit() / Rollback
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `BeginTS`

```

    void SetBeginTS(TxnTimeStamp begin_ts);
    void UpdateKVInstance(std::unique_ptr<KVInstance> kv_instance);
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `BlockColumnInfo`

```
struct BlockInfo;
struct BlockColumnInfo;
struct TableDetail;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `BlockID`

```
    std::tuple<std::shared_ptr<BlockInfo>, Status>
    GetBlockInfo(const std::string &db_name, const std::string &table_name, SegmentID segment_id, B...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `BlockInfo`

```
struct SegmentInfo;
struct BlockInfo;
struct BlockColumnInfo;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `BlockMeta`

```
class ColumnMeta;
class BlockMeta;
class SegmentMeta;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `BlockOffset`

```

    Status DeleteInBlock(BlockMeta &block_meta, const std::vector<BlockOffset> &block_offsets, std::vector<BlockOffset> &undo_block_offsets);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `BufferManager`

```
struct CleanupTxnStore;
class BufferManager;
class IndexBase;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `BufferObj`

```

class BufferObj;

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `base_name`

```
                           u32 &term_cnt,
                           std::string &base_name);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `base_rowid`

```
                           SegmentIndexMeta &segment_index_meta,
                           RowID &base_rowid,
                           u32 &row_cnt...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `base_txn_store_`

```

    BaseTxnStore *GetTxnStore() const { return base_txn_store_.get(); }

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `begin_row_id`

```
                        SegmentID segment_id,
                        RowID begin_row_id = RowID());

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `begin_ts`

```
                    TransactionID txn_id,
                    TxnTimeStamp begin_ts,
                    TxnTimeStamp last_kv_commit_ts,
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `binary_semaphore`

```

    void AddSemaphore(std::unique_ptr<std::binary_semaphore> sema);
    const std::vector<std::unique_ptr<std::binary_semaphore>> &semas() const;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `block_id`

```
    std::tuple<std::shared_ptr<BlockInfo>, Status>
    GetBlockInfo(const std::string &db_name, const std::string &table_name, SegmentID segment_id, B...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `block_meta`

```
    // DML
    Status AppendInBlock(BlockMeta &block_meta, size_t block_offset, size_t append_rows, const DataBlock *input_block, size_t input_offset)...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `block_offset`

```
    // DML
    Status AppendInBlock(BlockMeta &block_meta, size_t block_offset, size_t append_rows, const DataBlock *input_block, size_t input_offset)...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `block_offsets`

```

    Status DeleteInBlock(BlockMeta &block_meta, const std::vector<BlockOffset> &block_offsets, std::vector<BlockOffset> &undo_block_offsets);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `block_row_cnts`

```

    Status Import(const std::string &db_name, const std::string &table_name, const std::vector<size_t> &block_row_cnts);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `bool`

```

    bool CheckConflictTxnStores(std::shared_ptr<NewTxn> check_txn, std::string &conflict_reason, bool &retry_query);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `bottom`

```

    // WalManager notify the commit bottom half is done
    std::mutex commit_lock_{};
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `bottom_done_`

```
    std::condition_variable commit_cv_{};
    bool commit_bottom_done_{false};

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `buffer_mgr`

```
    // Getter
    [[nodiscard]] BufferManager *buffer_mgr() const { return buffer_mgr_; }

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `buffer_mgr_`

```
    // Getter
    [[nodiscard]] BufferManager *buffer_mgr() const { return buffer_mgr_; }

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `buffer_obj`

```
                            u32 row_cnt,
                            BufferObj *buffer_obj);

```

[↑ Back to docs](new_txn_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `CacheInfo`

```
struct MetaBaseCache;
struct CacheInfo;
class NewCatalog;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `CancelCommitBottom`

```

    void CancelCommitBottom();

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `Check`

```
struct WalSegmentInfo;
struct WalCmdCheckpointV2;
struct WalCmdAlterIndexV2;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `CheckConflictTxnStore`

```

    bool CheckConflictTxnStores(std::shared_ptr<NewTxn> check_txn, std::string &conflict_reason, bool &retry_query);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `CheckConflictTxnStores`

```

    bool CheckConflictTxnStores(std::shared_ptr<NewTxn> check_txn, std::string &conflict_reason, bool &retry_query);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `CheckDatabaseExists`

```

    // bool CheckDatabaseExists(const std::string &db_name);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `CheckTableIfDelete`

```

    Status CheckTableIfDelete(TableMeta &table_meta, bool &has_delete);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `CheckTxn`

```
private:
    void CheckTxnStatus();

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `CheckTxnStatus`

```
private:
    void CheckTxnStatus();

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `Checkpoint`

```
struct WalSegmentInfo;
struct WalCmdCheckpointV2;
struct WalCmdAlterIndexV2;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `CheckpointDB`

```

    Status CheckpointDB(DBMeta &db_meta, const CheckpointOption &option, CheckpointTxnStore *ckp_txn_store);
    Status CheckpointTable(TableMeta &ta...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `CheckpointOption`

```

export struct CheckpointOption {
    TxnTimeStamp checkpoint_ts_ = 0;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `CheckpointTable`

```
    Status CheckpointDB(DBMeta &db_meta, const CheckpointOption &option, CheckpointTxnStore *ckp_txn_store);
    Status CheckpointTable(TableMeta &tab...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `CheckpointTxnStore`

```
struct TableDetail;
struct CheckpointTxnStore;
struct MetaKey;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `CheckpointforSnapshot`

```
    Status CommitBottomCreateTableSnapshot(WalCmdCreateTableSnapshot *create_table_snapshot_cmd);
    Status CheckpointforSnapshot(TxnTimeStamp last_c...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `ChunkID`

```
    SegmentID segment_id_{};
    ChunkID chunk_id_{};
};
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `ChunkIndexMeta`

```
class TableMeta;
class ChunkIndexMeta;
class ChunkIndexMetaInfo;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `ChunkIndexMetaInfo`

```
class ChunkIndexMeta;
class ChunkIndexMetaInfo;
class SegmentIndexMeta;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `ChunkInfoForCreateIndex`

```

export struct ChunkInfoForCreateIndex {
    std::string db_id_{};
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `Cleanup`

```
struct WalCmdAlterIndexV2;
struct WalCmdCleanup;
struct WalCmdCreateTableSnapshot;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `CleanupInner`

```
private:
    Status CleanupInner(const std::vector<std::shared_ptr<MetaKey>> &metas);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `CleanupTxnStore`

```
struct CreateTableSnapshotTxnStore;
struct CleanupTxnStore;
class BufferManager;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `Collection`

```

    // Table and Collection OPs
    Status GetTables(const std::string &db_name, std::vector<std::shared_ptr<TableDetail>> &output_table_array);
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `ColumnDef`

```

    Status AddColumns(const std::string &db_name, const std::string &table_name, const std::vector<std::shared_ptr<ColumnDef>> &column_defs);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `ColumnID`

```
    std::tuple<std::shared_ptr<BlockColumnInfo>, Status>
    GetBlockColumnInfo(const std::string &db_name, const std::string &table_name, SegmentID s...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `ColumnMeta`

```

class ColumnMeta;
class BlockMeta;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `ColumnVector`

```

    Status AppendInColumn(ColumnMeta &column_meta, size_t dest_offset, size_t append_rows, const ColumnVector &column_vector, size_t source_offset);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `Commit`

```
    // 2. Begin
    // 3. Commit() / Rollback
    // 3.1 PrepareCommit - multiple thread
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `CommitBottom`

```

    void CommitBottom();

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `CommitBottomAppend`

```
    Status PrepareCommitReplayImport(WalCmdImportV2 *import_cmd);
    Status CommitBottomAppend(WalCmdAppendV2 *append_cmd);
    Status PrepareCommitD...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `CommitBottomCreateTableSnapshot`

```
    Status PrepareCommitRestoreDatabaseSnapshot(const WalCmdRestoreDatabaseSnapshot *restore_database_snapshot_cmd);
    Status CommitBottomCreateTabl...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `CommitCheckpointDB`

```
    Status PrepareCommitCheckpoint(const WalCmdCheckpointV2 *checkpoint_cmd);
    Status CommitCheckpointDB(DBMeta &db_meta, const WalCmdCheckpointV2 ...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `CommitCheckpointTable`

```
    Status CommitCheckpointDB(DBMeta &db_meta, const WalCmdCheckpointV2 *checkpoint_cmd);
    Status CommitCheckpointTable(TableMeta &table_meta, cons...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `CommitCheckpointTableData`

```
    Status CommitCheckpointTable(TableMeta &table_meta, const WalCmdCheckpointV2 *checkpoint_cmd);
    Status CommitCheckpointTableData(TableMeta &tab...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `CommitRecovery`

```

    Status CommitRecovery();

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `CommitReplay`

```

    Status CommitReplay();

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `CommitSegmentVersion`

```
    Status AddSegmentVersion(WalSegmentInfo &segment_info, SegmentMeta &segment_meta);
    Status CommitSegmentVersion(WalSegmentInfo &segment_info, S...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `CommitTS`

```

    [[nodiscard]] TxnTimeStamp CommitTS() const;

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `Compact`

```
struct WalCmdDeleteV2;
struct WalCmdCompactV2;
struct WalCmdDumpIndexV2;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `CompactBlock`

```

    Status CompactBlock(BlockMeta &block_meta, NewTxnCompactState &compact_state);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `CompactTxnStore`

```
struct DropColumnsTxnStore;
struct CompactTxnStore;
struct CreateIndexTxnStore;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `ConflictType`

```
    // Database OPs
    Status CreateDatabase(const std::string &db_name, ConflictType conflict_type, const std::shared_ptr<std::string> &comment);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `CountMemIndexGapInSegment`

```
    Status
    CountMemIndexGapInSegment(SegmentIndexMeta &segment_index_meta, SegmentMeta &segment_meta, std::vector<std::pair<RowID, u64>> &append_r...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `CreateDBSnapshotFile`

```

    Status CreateDBSnapshotFile(DBMeta &db_meta, const SnapshotOption &option, CheckpointTxnStore *ckp_txn_store);
    Status CreateTableSnapshotFile...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `CreateDBTxnStore`

```
struct BaseTxnStore;
struct CreateDBTxnStore;
struct DropDBTxnStore;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `CreateDatabase`

```
struct WalCmd;
struct WalCmdCreateDatabaseV2;
struct WalCmdDropDatabaseV2;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `CreateIndex`

```
struct WalCmdDropColumnsV2;
struct WalCmdCreateIndexV2;
struct WalCmdDropIndexV2;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `CreateIndexTxnStore`

```
struct CompactTxnStore;
struct CreateIndexTxnStore;
struct DropIndexTxnStore;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `CreateTable`

```
struct WalCmdDropDatabaseV2;
struct WalCmdCreateTableV2;
struct WalCmdDropTableV2;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `CreateTableSnapshot`

```
struct WalCmdCleanup;
struct WalCmdCreateTableSnapshot;
struct WalCmdRestoreTableSnapshot;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `CreateTableSnapshotFile`

```
    Status CreateDBSnapshotFile(DBMeta &db_meta, const SnapshotOption &option, CheckpointTxnStore *ckp_txn_store);
    Status CreateTableSnapshotFile(...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `CreateTableSnapshotTxnStore`

```
struct UpdateTxnStore;
struct CreateTableSnapshotTxnStore;
struct CleanupTxnStore;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `CreateTableTxnStore`

```
struct DropDBTxnStore;
struct CreateTableTxnStore;
struct AppendTxnStore;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `CreateTxn`

```
    // NewTxn steps:
    // 1. CreateTxn
    // 2. Begin
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `cache`

```

    void AddMetaCache(const std::shared_ptr<MetaBaseCache> &meta_base_cache);
    void AddCacheInfo(const std::shared_ptr<CacheInfo> &cache_info);
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `cache_info`

```
    void AddMetaCache(const std::shared_ptr<MetaBaseCache> &meta_base_cache);
    void AddCacheInfo(const std::shared_ptr<CacheInfo> &cache_info);
   ...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `cache_infos_`

```
    std::vector<std::shared_ptr<MetaBaseCache>> meta_cache_items_{}; // cache item to store
    std::vector<std::shared_ptr<CacheInfo>> cache_infos_{}...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `cache_mtx_`

```

    std::mutex cache_mtx_{};
    std::vector<std::shared_ptr<MetaBaseCache>> meta_cache_items_{}; // cache item to store
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `cannot`

```

    NewTxnStore txn_store_; // this has this ptr, so txn cannot be moved.

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `cause`

```
                         size_t segment_row_cnt,
                         DumpIndexCause dump_index_cause,
                         WalCmdCreateIndexV...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `check`

```
export struct CheckpointOption {
    TxnTimeStamp checkpoint_ts_ = 0;
};
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `check_txn`

```

    bool CheckConflictTxnStores(std::shared_ptr<NewTxn> check_txn, std::string &conflict_reason, bool &retry_query);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `checkpoint`

```
export struct CheckpointOption {
    TxnTimeStamp checkpoint_ts_ = 0;
};
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `checkpoint_cmd`

```
    Status PrepareCommitDumpIndex(const WalCmdDumpIndexV2 *dump_index_cmd, KVInstance *kv_instance);
    Status PrepareCommitCheckpoint(const WalCmdCh...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `checkpoint_ts`

```
export struct CheckpointOption {
    TxnTimeStamp checkpoint_ts_ = 0;
};
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `checkpoint_ts_`

```
export struct CheckpointOption {
    TxnTimeStamp checkpoint_ts_ = 0;
};
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `chunk_id`

```
    SegmentID segment_id_{};
    ChunkID chunk_id_{};
};
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `chunk_id_`

```
    SegmentID segment_id_{};
    ChunkID chunk_id_{};
};
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `chunk_infos_`

```
private:
    std::vector<ChunkInfoForCreateIndex> chunk_infos_; // For cleanup when create index is rollbacked

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `ckp_txn_store`

```

    Status CheckpointDB(DBMeta &db_meta, const CheckpointOption &option, CheckpointTxnStore *ckp_txn_store);
    Status CheckpointTable(TableMeta &ta...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `class`

```

class KVInstance;

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `cleanup`

```
    Status ReplayCompact(WalCmdCompactV2 *compact_cmd, TxnTimeStamp commit_ts, i64 txn_id);
    Status ReplayCleanup(WalCmdCleanup *cleanup_cmd, TxnTi...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `cleanup_cmd`

```
    Status ReplayCompact(WalCmdCompactV2 *compact_cmd, TxnTimeStamp commit_ts, i64 txn_id);
    Status ReplayCleanup(WalCmdCleanup *cleanup_cmd, TxnTi...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `col`

```
import :snapshot_info;
import :column_vector;
import :fast_rough_filter;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `column_def`

```

import column_def;
import extra_ddl_info;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `column_defs`

```

    Status AddColumns(const std::string &db_name, const std::string &table_name, const std::vector<std::shared_ptr<ColumnDef>> &column_defs);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `column_id`

```
    std::tuple<std::shared_ptr<BlockColumnInfo>, Status>
    GetBlockColumnInfo(const std::string &db_name, const std::string &table_name, SegmentID s...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `column_ids`

```

    Status DropColumnsData(TableMeta &table_meta, const std::vector<ColumnID> &column_ids);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `column_idx_list`

```

    Status AddColumnsData(TableMeta &table_meta, const std::vector<std::shared_ptr<ColumnDef>> &column_defs, const std::vector<u32> &column_idx_list)...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `column_meta`

```

    Status AppendInColumn(ColumnMeta &column_meta, size_t dest_offset, size_t append_rows, const ColumnVector &column_vector, size_t source_offset);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `column_name`

```

    Status DropColumns(const std::string &db_name, const std::string &table_name, const std::vector<std::string> &column_names);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `column_names`

```

    Status DropColumns(const std::string &db_name, const std::string &table_name, const std::vector<std::string> &column_names);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `column_vector`

```
import :snapshot_info;
import :column_vector;
import :fast_rough_filter;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `command`

```

    // ADMIN command which allowed in follower and learner
    bool allowed_in_reader_{false};
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `comment`

```
    // Database OPs
    Status CreateDatabase(const std::string &db_name, ConflictType conflict_type, const std::shared_ptr<std::string> &comment);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `commit`

```
                    TxnTimeStamp begin_ts,
                    TxnTimeStamp last_kv_commit_ts,
                    TxnTimeStamp last_commit_ts,
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `commit_bottom_done_`

```
    std::condition_variable commit_cv_{};
    bool commit_bottom_done_{false};

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `commit_cv_`

```
    std::mutex commit_lock_{};
    std::condition_variable commit_cv_{};
    bool commit_bottom_done_{false};
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `commit_lock_`

```
    // WalManager notify the commit bottom half is done
    std::mutex commit_lock_{};
    std::condition_variable commit_cv_{};
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `commit_ts`

```
                    TxnTimeStamp begin_ts,
                    TxnTimeStamp last_kv_commit_ts,
                    TxnTimeStamp last_commit_ts,
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `compact_cmd`

```
    Status ReplayImport(WalCmdImportV2 *import_cmd, TxnTimeStamp commit_ts, i64 txn_id);
    Status ReplayCompact(WalCmdCompactV2 *compact_cmd, TxnTim...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `compact_state`

```

    Status CompactBlock(BlockMeta &block_meta, NewTxnCompactState &compact_state);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `condition_variable`

```
    std::mutex commit_lock_{};
    std::condition_variable commit_cv_{};
    bool commit_bottom_done_{false};
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `conflict_reason`

```

    bool CheckConflictTxnStores(std::shared_ptr<NewTxn> check_txn, std::string &conflict_reason, bool &retry_query);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `conflict_type`

```
    // Database OPs
    Status CreateDatabase(const std::string &db_name, ConflictType conflict_type, const std::shared_ptr<std::string> &comment);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `conflicted_txn_`

```
public:
    std::shared_ptr<NewTxn> conflicted_txn_{};
    std::mutex finished_mutex_{};
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `conflicts`

```

    // Check transaction conflicts
    bool CheckConflictTxnStore(NewTxn *previous_txn, std::string &cause, bool &retry_query);
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `const`

```
    // Database OPs
    Status CreateDatabase(const std::string &db_name, ConflictType conflict_type, const std::shared_ptr<std::string> &comment);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `context`

```
import :fast_rough_filter;
import :txn_context;

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `create`

```
private:
    Status ReplayCreateDb(WalCmdCreateDatabaseV2 *create_db_cmd, TxnTimeStamp commit_ts, i64 txn_id);
    Status ReplayDropDb(WalCmdDropDatab...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `create_db_cmd`

```
private:
    Status ReplayCreateDb(WalCmdCreateDatabaseV2 *create_db_cmd, TxnTimeStamp commit_ts, i64 txn_id);
    Status ReplayDropDb(WalCmdDropDatab...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `create_index_cmd`

```
    Status ReplayRenameTable(WalCmdRenameTableV2 *rename_table_cmd, TxnTimeStamp commit_ts, i64 txn_id);
    Status ReplayCreateIndex(WalCmdCreateInde...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `create_index_cmd_ptr`

```
                         DumpIndexCause dump_index_cause,
                         WalCmdCreateIndexV2 *create_index_cmd_ptr = nullptr);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `create_table_cmd`

```
    Status ReplayDropDb(WalCmdDropDatabaseV2 *drop_db_cmd, TxnTimeStamp commit_ts, i64 txn_id);
    Status ReplayCreateTable(WalCmdCreateTableV2 *crea...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `create_table_snapshot_cmd`

```
    Status CommitCheckpointTableData(TableMeta &table_meta, TxnTimeStamp checkpoint_ts);
    Status PrepareCommitCreateTableSnapshot(const WalCmdCreat...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `create_timestamp`

```
                        std::shared_ptr<TableMeta> &table_meta,
                        TxnTimeStamp &create_timestamp,
                        std::s...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `current_ckp_ts_`

```
    // Used for new checkpoint
    TxnTimeStamp current_ckp_ts_{};
    size_t wal_size_{};
```

[↑ Back to docs](new_txn_cppm_docs.md)


## D

### `DBMeta`

```
class TableIndexMeta;
class DBMeta;
struct MemIndex;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `DML`

```

    // DML
    Status AppendInBlock(BlockMeta &block_meta, size_t block_offset, size_t append_rows, const DataBlock *input_block, size_t input_offset...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `DataBlock`

```
class IndexBase;
struct DataBlock;
class TableDef;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `Database`

```
struct WalCmd;
struct WalCmdCreateDatabaseV2;
struct WalCmdDropDatabaseV2;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `DatabaseInfo`

```
struct TableInfo;
struct DatabaseInfo;
struct TableIndexInfo;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `DatabaseSnapshotInfo`

```

    std::tuple<std::shared_ptr<DatabaseSnapshotInfo>, Status> GetDatabaseSnapshotInfo(const std::string &db_name);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `Delete`

```
struct WalCmdAppendV2;
struct WalCmdDeleteV2;
struct WalCmdCompactV2;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `DeleteInBlock`

```

    Status DeleteInBlock(BlockMeta &block_meta, const std::vector<BlockOffset> &block_offsets, std::vector<BlockOffset> &undo_block_offsets);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `DeleteInner`

```

    Status DeleteInner(const std::string &db_name, const std::string &table_name, TableMeta &table_meta, const std::vector<RowID> &row_ids);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `DeleteTxnStore`

```
struct DumpMemIndexTxnStore;
struct DeleteTxnStore;
struct DropTableTxnStore;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `DropColumns`

```
struct WalCmdAddColumnsV2;
struct WalCmdDropColumnsV2;
struct WalCmdCreateIndexV2;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `DropColumnsData`

```

    Status DropColumnsData(TableMeta &table_meta, const std::vector<ColumnID> &column_ids);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `DropColumnsTxnStore`

```
struct AddColumnsTxnStore;
struct DropColumnsTxnStore;
struct CompactTxnStore;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `DropDBTxnStore`

```
struct CreateDBTxnStore;
struct DropDBTxnStore;
struct CreateTableTxnStore;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `DropDatabase`

```
struct WalCmdCreateDatabaseV2;
struct WalCmdDropDatabaseV2;
struct WalCmdCreateTableV2;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `DropIndexByName`

```

    Status DropIndexByName(const std::string &db_name, const std::string &table_name, const std::string &index_name, ConflictType conflict_type);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `DropIndexTxnStore`

```
struct CreateIndexTxnStore;
struct DropIndexTxnStore;
struct OptimizeIndexTxnStore;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `DropTable`

```
struct WalCmdCreateTableV2;
struct WalCmdDropTableV2;
struct WalCmdRenameTableV2;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `DropTableTxnStore`

```
struct DeleteTxnStore;
struct DropTableTxnStore;
struct RenameTableTxnStore;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `Dummy`

```

    Status Dummy();
    void SetWalSize(i64 wal_size);
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `DumpIndexCause`

```
struct AppendState;
enum class DumpIndexCause;
struct IndexReader;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `DumpMemIndex`

```
struct OptimizeIndexTxnStore;
struct DumpMemIndexTxnStore;
struct DeleteTxnStore;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `DumpMemIndexTxnStore`

```
struct OptimizeIndexTxnStore;
struct DumpMemIndexTxnStore;
struct DeleteTxnStore;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `DumpSegmentMemIndex`

```

    Status DumpSegmentMemIndex(SegmentIndexMeta &segment_index_meta, const ChunkID &new_chunk_id);
    // Status DumpSegmentMemIndex(SegmentIndexMeta...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `data`

```
import :new_txn_store;
import :database_detail;
import :status;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `database`

```
import :new_txn_store;
import :database_detail;
import :status;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `database_detail`

```
import :new_txn_store;
import :database_detail;
import :status;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `database_snapshot_info`

```

    Status RestoreDatabaseSnapshot(const std::shared_ptr<DatabaseSnapshotInfo> &database_snapshot_info);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `db_create_ts`

```
public:
    Status GetDBMeta(const std::string &db_name, std::shared_ptr<DBMeta> &db_meta, TxnTimeStamp &db_create_ts, std::string *db_key = nullptr);...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `db_id_`

```
export struct ChunkInfoForCreateIndex {
    std::string db_id_{};
    std::string table_id_{};
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `db_id_str`

```
    Status ProcessSnapshotRestorationData(const std::string &db_name,
                                          const std::string &db_id_str,
        ...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `db_key`

```
public:
    Status GetDBMeta(const std::string &db_name, std::shared_ptr<DBMeta> &db_meta, TxnTimeStamp &db_create_ts, std::string *db_key = nullptr);...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `db_meta`

```
public:
    Status GetDBMeta(const std::string &db_name, std::shared_ptr<DBMeta> &db_meta, TxnTimeStamp &db_create_ts, std::string *db_key = nullptr);...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `db_name`

```
    // Database OPs
    Status CreateDatabase(const std::string &db_name, ConflictType conflict_type, const std::shared_ptr<std::string> &comment);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `db_name_`

```

    [[nodiscard]] const std::string &db_name() const { return db_name_; }

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `db_names`

```

    Status ListDatabase(std::vector<std::string> &db_names);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `default_values`

```
                                   const std::vector<u32> &column_idx_list,
                                   const std::vector<Value> &default_value...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `delete_cmd`

```
    Status ReplayDropIndex(WalCmdDropIndexV2 *drop_index_cmd, TxnTimeStamp commit_ts, i64 txn_id);
    Status ReplayDelete(WalCmdDeleteV2 *delete_cmd,...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `delete_txn_store`

```
    Status PrepareCommitDelete(const WalCmdDeleteV2 *delete_cmd);
    Status RollbackDelete(const DeleteTxnStore *delete_txn_store);
    Status Prepar...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `dest_offset`

```

    Status AppendInColumn(ColumnMeta &column_meta, size_t dest_offset, size_t append_rows, const ColumnVector &column_vector, size_t source_offset);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `done`

```

    // WalManager notify the commit bottom half is done
    std::mutex commit_lock_{};
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `drop_columns_cmd`

```
    Status PrepareCommitAddColumns(const WalCmdAddColumnsV2 *add_columns_cmd);
    Status PrepareCommitDropColumns(const WalCmdDropColumnsV2 *drop_col...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `drop_db_cmd`

```
    Status ReplayCreateDb(WalCmdCreateDatabaseV2 *create_db_cmd, TxnTimeStamp commit_ts, i64 txn_id);
    Status ReplayDropDb(WalCmdDropDatabaseV2 *dr...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `drop_index_cmd`

```
    Status ReplayDumpIndex(WalCmdDumpIndexV2 *dump_cmd, TxnTimeStamp commit_ts, i64 txn_id);
    Status ReplayDropIndex(WalCmdDropIndexV2 *drop_index_...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `drop_table_cmd`

```
    Status ReplayCreateTable(WalCmdCreateTableV2 *create_table_cmd, TxnTimeStamp commit_ts, i64 txn_id);
    Status ReplayDropTable(WalCmdDropTableV2 ...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `dump_cmd`

```
    Status ReplayCreateIndex(WalCmdCreateIndexV2 *create_index_cmd, TxnTimeStamp commit_ts, i64 txn_id);
    Status ReplayDumpIndex(WalCmdDumpIndexV2 ...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `dump_index_cause`

```
                         size_t segment_row_cnt,
                         DumpIndexCause dump_index_cause,
                         WalCmdCreateIndexV...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `dump_index_cmd`

```

    Status ReplayDumpIndex(WalCmdDumpIndexV2 *dump_index_cmd);

```

[↑ Back to docs](new_txn_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `empty`

```

    // Get the table id which is used in the txn. Return empty string if no table is used.
    std::string GetTableIdStr();
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `enable_shared_from_this`

```

export class NewTxn : public std::enable_shared_from_this<NewTxn> {
public:
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `enum`

```
struct AppendState;
enum class DumpIndexCause;
struct IndexReader;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `explicit`

```
    // For new txn
    explicit NewTxn(NewTxnManager *txn_manager,
                    TransactionID txn_id,
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `export`

```

export module infinity_core:new_txn;

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `external`

```
private:
    // Reference to external class
    NewTxnManager *txn_mgr_{};
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `extra_ddl_info`

```
import column_def;
import extra_ddl_info;
import internal_types;
```

[↑ Back to docs](new_txn_cppm_docs.md)


## F

### `FlushColumnFiles`

```
    Status FlushVersionFile(BlockMeta &block_meta, TxnTimeStamp save_ts);
    Status FlushColumnFiles(BlockMeta &block_meta, TxnTimeStamp save_ts);
  ...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `FlushVersionFile`

```
    Status CommitSegmentVersion(WalSegmentInfo &segment_info, SegmentMeta &segment_meta);
    Status FlushVersionFile(BlockMeta &block_meta, TxnTimeSt...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `For`

```

export struct ChunkInfoForCreateIndex {
    std::string db_id_{};
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `false`

```

    Status RestoreTableIndexesFromSnapshot(TableMeta &table_meta, const std::vector<WalCmdCreateIndexV2> &index_cmds, bool is_link_files = false);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `fast_rough_filter`

```
import :column_vector;
import :fast_rough_filter;
import :txn_context;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `file_paths`

```

    Status GetDBFilePaths(const std::string &db_name, std::vector<std::string> &file_paths);
    Status GetTableFilePaths(const std::string &db_name,...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `finished_`

```
    std::shared_ptr<NewTxn> conflicted_txn_{};
    std::mutex finished_mutex_{};
    std::condition_variable finished_cv_{};
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `finished_cv_`

```
    std::mutex finished_mutex_{};
    std::condition_variable finished_cv_{};
    bool finished_{false};
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `finished_mutex_`

```
    std::shared_ptr<NewTxn> conflicted_txn_{};
    std::mutex finished_mutex_{};
    std::condition_variable finished_cv_{};
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `flag`

```

    bool bottom_done_{false}; // TODO: Use a transaction state instead of a bool flag
};
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `follower`

```

    // ADMIN command which allowed in follower and learner
    bool allowed_in_reader_{false};
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `friend`

```

    friend class NewTxnManager;

```

[↑ Back to docs](new_txn_cppm_docs.md)


## G

### `Get`

```

    std::tuple<std::shared_ptr<DatabaseInfo>, Status> GetDatabaseInfo(const std::string &db_name);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `GetBlockColumnFilePaths`

```
                             std::vector<std::string> &file_paths);
    Status GetBlockColumnFilePaths(const std::string &db_name,
                   ...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `GetBlockColumnInfo`

```
    std::tuple<std::shared_ptr<BlockColumnInfo>, Status>
    GetBlockColumnInfo(const std::string &db_name, const std::string &table_name, SegmentID s...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `GetBlockFilePaths`

```
    Status GetSegmentFilePaths(const std::string &db_name, const std::string &table_name, SegmentID segment_id, std::vector<std::string> &file_paths);...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `GetBlockInfo`

```
    std::tuple<std::shared_ptr<BlockInfo>, Status>
    GetBlockInfo(const std::string &db_name, const std::string &table_name, SegmentID segment_id, B...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `GetBlocksInfo`

```
    std::tuple<std::vector<std::shared_ptr<BlockInfo>>, Status>
    GetBlocksInfo(const std::string &db_name, const std::string &table_name, SegmentID...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `GetChunkIndexFilePaths`

```
                                    std::vector<std::string> &file_paths);
    Status GetChunkIndexFilePaths(const std::string &db_name,
             ...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `GetChunkIndexInfo`

```

    std::tuple<std::shared_ptr<ChunkIndexMetaInfo>, Status> GetChunkIndexInfo(const std::string &db_name,
                                           ...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `GetChunkIndexesInfo`

```
    std::tuple<std::vector<std::pair<ChunkID, std::shared_ptr<ChunkIndexMetaInfo>>>, Status>
    GetChunkIndexesInfo(const std::string &db_name, const...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `GetColumnFilePaths`

```
                                   std::vector<std::string> &file_paths);
    Status GetColumnFilePaths(const std::string &db_name,
                  ...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `GetCurrentCkpTS`

```

    TxnTimeStamp GetCurrentCkpTS() const;

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `GetDBFilePaths`

```

    Status GetDBFilePaths(const std::string &db_name, std::vector<std::string> &file_paths);
    Status GetTableFilePaths(const std::string &db_name,...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `GetDBMeta`

```
public:
    Status GetDBMeta(const std::string &db_name, std::shared_ptr<DBMeta> &db_meta, TxnTimeStamp &db_create_ts, std::string *db_key = nullptr);...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `GetDatabaseInfo`

```

    std::tuple<std::shared_ptr<DatabaseInfo>, Status> GetDatabaseInfo(const std::string &db_name);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `GetDatabaseSnapshotInfo`

```

    std::tuple<std::shared_ptr<DatabaseSnapshotInfo>, Status> GetDatabaseSnapshotInfo(const std::string &db_name);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `GetFullTextIndexReader`

```

    Status GetFullTextIndexReader(const std::string &db_name, const std::string &table_name, std::shared_ptr<IndexReader> &index_reader);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `GetSegmentFilePaths`

```
    Status GetTableFilePaths(const std::string &db_name, const std::string &table_name, std::vector<std::string> &file_paths);
    Status GetSegmentFi...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `GetSegmentIndexFilepaths`

```
                                  std::vector<std::string> &file_paths);
    Status GetSegmentIndexFilepaths(const std::string &db_name,
             ...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `GetSegmentIndexInfo`

```
    std::tuple<std::shared_ptr<SegmentIndexInfo>, Status>
    GetSegmentIndexInfo(const std::string &db_name, const std::string &table_name, const std...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `GetSegmentInfo`

```

    std::tuple<std::shared_ptr<SegmentInfo>, Status> GetSegmentInfo(const std::string &db_name, const std::string &table_name, SegmentID segment_id);...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `GetSegmentsInfo`

```

    std::tuple<std::vector<std::shared_ptr<SegmentInfo>>, Status> GetSegmentsInfo(const std::string &db_name, const std::string &table_name);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `GetTableFilePaths`

```
    Status GetDBFilePaths(const std::string &db_name, std::vector<std::string> &file_paths);
    Status GetTableFilePaths(const std::string &db_name, ...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `GetTableIdStr`

```
    // Get the table id which is used in the txn. Return empty string if no table is used.
    std::string GetTableIdStr();

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `GetTableIndexFilePaths`

```
                              std::vector<std::string> &file_paths);
    Status GetTableIndexFilePaths(const std::string &db_name,
                   ...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `GetTableIndexInfo`

```
    std::tuple<std::shared_ptr<TableIndexInfo>, Status>
    GetTableIndexInfo(const std::string &db_name, const std::string &table_name, const std::st...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `GetTableIndexMeta`

```

    Status GetTableIndexMeta(const std::string &db_name,
                             const std::string &table_name,
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `GetTableInfo`

```

    std::tuple<std::shared_ptr<TableInfo>, Status> GetTableInfo(const std::string &db_name, const std::string &table_name);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `GetTableMeta`

```

    Status GetTableMeta(const std::string &db_name,
                        const std::string &table_name,
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `GetTableSnapshot`

```

    // std::tuple<std::shared_ptr<TableSnapshotInfo>, Status> GetTableSnapshot(const std::string &db_name, const std::string &table_name);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `GetTableSnapshotInfo`

```

    // std::tuple<std::shared_ptr<TableSnapshotInfo>, Status> GetTableSnapshotInfo(const std::string &db_name, const std::string &table_name);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `GetTables`

```
    // Table and Collection OPs
    Status GetTables(const std::string &db_name, std::vector<std::shared_ptr<TableDetail>> &output_table_array);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `GetTxnBottomDone`

```
    void SetTxnBottomDone();
    bool GetTxnBottomDone();

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `GetTxnState`

```

    [[nodiscard]] TxnState GetTxnState() const;

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `GetTxnStore`

```

    BaseTxnStore *GetTxnStore() const { return base_txn_store_.get(); }

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `GetTxnText`

```

    [[nodiscard]] std::shared_ptr<std::string> GetTxnText() const { return txn_text_; }

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `GetTxnType`

```

    [[nodiscard]] TransactionType GetTxnType() const;

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `GetWALEntry`

```

    WalEntry *GetWALEntry() const;

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `Getter`

```

    // Getter
    [[nodiscard]] BufferManager *buffer_mgr() const { return buffer_mgr_; }
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `get`

```

    BaseTxnStore *GetTxnStore() const { return base_txn_store_.get(); }

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_cppm_docs.md)


## H

### `Handled`

```

    // Handled database
    std::string db_name_{};
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `half`

```

    // WalManager notify the commit bottom half is done
    std::mutex commit_lock_{};
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `has`

```

    Status CheckTableIfDelete(TableMeta &table_meta, bool &has_delete);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `has_delete`

```

    Status CheckTableIfDelete(TableMeta &table_meta, bool &has_delete);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_cppm_docs.md)


## I

### `Import`

```
struct WalCmdDropIndexV2;
struct WalCmdImportV2;
struct WalCmdAppendV2;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `ImportTxnStore`

```
struct AppendTxnStore;
struct ImportTxnStore;
struct AddColumnsTxnStore;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `IncrLatestID`

```

    Status IncrLatestID(std::string &id_str, std::string_view id_name) const;

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `Index`

```
struct WalCmdDropColumnsV2;
struct WalCmdCreateIndexV2;
struct WalCmdDropIndexV2;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `IndexBase`

```
class BufferManager;
class IndexBase;
struct DataBlock;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `IndexReader`

```
enum class DumpIndexCause;
struct IndexReader;

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `InitParameter`

```
                              const std::string &index_name,
                              std::vector<std::unique_ptr<InitParameter>> params);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `InitSegmentIndex`

```

    Status InitSegmentIndex(SegmentIndexMeta &segment_index_meta, SegmentMeta &segment_meta);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `IsReaderAllowed`

```

    bool IsReaderAllowed() const { return allowed_in_reader_; }

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `IsReplay`

```
public:
    bool IsReplay() const;

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `IsWriteTransaction`

```

    bool IsWriteTransaction() const;

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `i64`

```
private:
    Status ReplayCreateDb(WalCmdCreateDatabaseV2 *create_db_cmd, TxnTimeStamp commit_ts, i64 txn_id);
    Status ReplayDropDb(WalCmdDropDatab...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `id_name`

```

    Status IncrLatestID(std::string &id_str, std::string_view id_name) const;

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `id_str`

```

    Status IncrLatestID(std::string &id_str, std::string_view id_name) const;

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `ignore_invisible`

```

    Status PrintVersionInBlock(BlockMeta &block_meta, const std::vector<BlockOffset> &block_offsets, bool ignore_invisible);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `import`

```

import :txn_state;
import :new_txn_store;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `import_cmd`

```
    Status ReplayDelete(WalCmdDeleteV2 *delete_cmd, TxnTimeStamp commit_ts, i64 txn_id);
    Status ReplayImport(WalCmdImportV2 *import_cmd, TxnTimeSt...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `index`

```
    std::tuple<std::shared_ptr<TableIndexInfo>, Status>
    GetTableIndexInfo(const std::string &db_name, const std::string &table_name, const std::st...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `index_base`

```
    Status
    CreateIndex(const std::string &db_name, const std::string &table_name, const std::shared_ptr<IndexBase> &index_base, ConflictType confl...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `index_cmds`

```

    Status RestoreTableIndexesFromSnapshot(TableMeta &table_meta, const std::vector<WalCmdCreateIndexV2> &index_cmds, bool is_link_files = false);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `index_key`

```
                             std::string *table_key,
                             std::string *index_key);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `index_name`

```
    std::tuple<std::shared_ptr<TableIndexInfo>, Status>
    GetTableIndexInfo(const std::string &db_name, const std::string &table_name, const std::st...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `index_names`

```

    Status ListIndex(const std::string &db_name, const std::string &table_name, std::vector<std::string> &index_names);

```

[↑ Back to docs](new_txn_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `KVCommitTS`

```

    [[nodiscard]] TxnTimeStamp KVCommitTS() const;

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `KVInstance`

```

class KVInstance;

```

[↑ Back to docs](new_txn_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `LOG`

```

    /// LOG
    // WalEntry
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `LastSystemCommitTS`

```

    [[nodiscard]] TxnTimeStamp LastSystemCommitTS() const;

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `LastSystemKVCommitTS`

```

    [[nodiscard]] TxnTimeStamp LastSystemKVCommitTS() const;

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `ListDatabase`

```

    Status ListDatabase(std::vector<std::string> &db_names);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `ListIndex`

```

    Status ListIndex(const std::string &db_name, const std::string &table_name, std::vector<std::string> &index_names);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `ListTable`

```

    Status ListTable(const std::string &db_name, std::vector<std::string> &table_names);

```

[↑ Back to docs](new_txn_cppm_docs.md)


## M

### `ManualDumpIndex`

```
    Status RestoreTableFromSnapshot(const WalCmdRestoreTableSnapshot *restore_table_snapshot_cmd, DBMeta &db_meta, bool is_link_files = false);
    St...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `MemIndex`

```
class DBMeta;
struct MemIndex;

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `MetaBaseCache`

```
struct MetaKey;
struct MetaBaseCache;
struct CacheInfo;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `MetaCacheAndCacheInfoEmpty`

```
    void AddCacheInfo(const std::shared_ptr<CacheInfo> &cache_info);
    bool MetaCacheAndCacheInfoEmpty();
    void ResetMetaCacheAndCacheInfo();
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `MetaKey`

```
struct CheckpointTxnStore;
struct MetaKey;
struct MetaBaseCache;
```

[↑ Back to docs](new_txn_cppm_docs.md)


## N

### `NeedToAllocate`

```

    bool NeedToAllocate() const;

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `NewCatalog`

```
struct CacheInfo;
class NewCatalog;
class NewTxnManager;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `NewRecoveryTxn`

```

    static std::unique_ptr<NewTxn> NewRecoveryTxn(NewTxnManager *txn_mgr, TxnTimeStamp begin_ts, TxnTimeStamp commit_ts);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `NewReplayTxn`

```

    static std::unique_ptr<NewTxn> NewReplayTxn(NewTxnManager *txn_mgr,
                                                TransactionID txn_id,
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `NewTxn`

```

struct NewTxnCompactState;

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `NewTxnCompactState`

```

struct NewTxnCompactState;

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `NewTxnManager`

```
class NewCatalog;
class NewTxnManager;

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `NewTxnStore`

```

    NewTxnStore txn_store_; // this has this ptr, so txn cannot be moved.

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `NewTxnTableStore`

```

    friend class NewTxnTableStore;

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `NotifyTopHalf`

```

    void NotifyTopHalf();

```

[↑ Back to docs](new_txn_cppm_docs.md)


## O

### `OPs`

```

    // Database OPs
    Status CreateDatabase(const std::string &db_name, ConflictType conflict_type, const std::shared_ptr<std::string> &comment);
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `Only`

```
    NewTxnManager *txn_mgr_{};
    BufferManager *buffer_mgr_{}; // This BufferManager ptr Only for replaying wal
    NewCatalog *new_catalog_{};
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `OptimizeAllIndexes`

```

    Status OptimizeAllIndexes();

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `OptimizeFtIndex`

```

    Status OptimizeFtIndex(std::shared_ptr<IndexBase> index_base,
                           SegmentIndexMeta &segment_index_meta,
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `OptimizeIndex`

```
struct DropIndexTxnStore;
struct OptimizeIndexTxnStore;
struct DumpMemIndexTxnStore;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `OptimizeIndexInner`

```
private:
    Status OptimizeIndexInner(SegmentIndexMeta &segment_index_meta,
                              const std::string &index_name,
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `OptimizeIndexTxnStore`

```
struct DropIndexTxnStore;
struct OptimizeIndexTxnStore;
struct DumpMemIndexTxnStore;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `OptimizeTableIndexes`

```

    Status OptimizeTableIndexes(const std::string &db_name, const std::string &table_name);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `OptimizeVecIndex`

```

    Status OptimizeVecIndex(std::shared_ptr<IndexBase> index_base,
                            std::shared_ptr<ColumnDef> column_def,
```

[↑ Back to docs](new_txn_cppm_docs.md)


## P

### `PopulateEmvbIndexInner`

```

    Status PopulateEmvbIndexInner(std::shared_ptr<IndexBase> index_base,
                                  SegmentIndexMeta &segment_index_meta,
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `PopulateFtIndexInner`

```

    Status PopulateFtIndexInner(std::shared_ptr<IndexBase> index_base,
                                SegmentIndexMeta &segment_index_meta,
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `PopulateIndex`

```

    Status PopulateIndex(const std::string &db_name,
                         const std::string &table_name,
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `PopulateIndexToMem`

```

    Status PopulateIndexToMem(SegmentIndexMeta &segment_index_meta, SegmentMeta &segment_meta, ColumnID column_id, size_t segment_row_cnt);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `PopulateIvfIndexInner`

```

    Status PopulateIvfIndexInner(std::shared_ptr<IndexBase> index_base,
                                 SegmentIndexMeta &segment_index_meta,
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `PostCommit`

```

    void PostCommit();

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `PostRollback`

```

    Status PostRollback(TxnTimeStamp abort_ts);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `PrepareCommit`

```
    // 3. Commit() / Rollback
    // 3.1 PrepareCommit - multiple thread
    // 3.2 WriteWAL - single threads
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `PrepareCommitAddColumns`

```
    Status PrepareCommitRenameTable(const WalCmdRenameTableV2 *create_table_cmd);
    Status PrepareCommitAddColumns(const WalCmdAddColumnsV2 *add_col...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `PrepareCommitCheckpoint`

```
    Status PrepareCommitDumpIndex(const WalCmdDumpIndexV2 *dump_index_cmd, KVInstance *kv_instance);
    Status PrepareCommitCheckpoint(const WalCmdCh...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `PrepareCommitCompact`

```
    Status RollbackDelete(const DeleteTxnStore *delete_txn_store);
    Status PrepareCommitCompact(WalCmdCompactV2 *compact_cmd);
    Status PrepareCo...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `PrepareCommitCreateDB`

```
private:
    Status PrepareCommitCreateDB(const WalCmdCreateDatabaseV2 *create_db_cmd);
    Status PrepareCommitDropDB(const WalCmdDropDatabaseV2 *dro...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `PrepareCommitCreateIndex`

```
    Status PrepareCommitDropColumns(const WalCmdDropColumnsV2 *drop_columns_cmd);
    Status PrepareCommitCreateIndex(WalCmdCreateIndexV2 *create_inde...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `PrepareCommitCreateTable`

```
    Status PrepareCommitDropDB(const WalCmdDropDatabaseV2 *drop_db_cmd);
    Status PrepareCommitCreateTable(const WalCmdCreateTableV2 *create_table_c...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `PrepareCommitCreateTableSnapshot`

```
    Status CommitCheckpointTableData(TableMeta &table_meta, TxnTimeStamp checkpoint_ts);
    Status PrepareCommitCreateTableSnapshot(const WalCmdCreat...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `PrepareCommitDelete`

```
    Status CommitBottomAppend(WalCmdAppendV2 *append_cmd);
    Status PrepareCommitDelete(const WalCmdDeleteV2 *delete_cmd);
    Status RollbackDelete...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `PrepareCommitDropColumns`

```
    Status PrepareCommitAddColumns(const WalCmdAddColumnsV2 *add_columns_cmd);
    Status PrepareCommitDropColumns(const WalCmdDropColumnsV2 *drop_col...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `PrepareCommitDropDB`

```
    Status PrepareCommitCreateDB(const WalCmdCreateDatabaseV2 *create_db_cmd);
    Status PrepareCommitDropDB(const WalCmdDropDatabaseV2 *drop_db_cmd)...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `PrepareCommitDropIndex`

```
    Status PrepareCommitCreateIndex(WalCmdCreateIndexV2 *create_index_cmd);
    Status PrepareCommitDropIndex(const WalCmdDropIndexV2 *drop_index_cmd)...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `PrepareCommitDropTable`

```
    Status PrepareCommitCreateTable(const WalCmdCreateTableV2 *create_table_cmd);
    Status PrepareCommitDropTable(const WalCmdDropTableV2 *drop_tabl...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `PrepareCommitDumpIndex`

```
    Status PrepareCommitCompact(WalCmdCompactV2 *compact_cmd);
    Status PrepareCommitDumpIndex(const WalCmdDumpIndexV2 *dump_index_cmd, KVInstance *...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `PrepareCommitImport`

```
    Status PrepareCommitDropIndex(const WalCmdDropIndexV2 *drop_index_cmd);
    Status PrepareCommitImport(WalCmdImportV2 *import_cmd);
    Status Pre...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `PrepareCommitRenameTable`

```
    Status PrepareCommitDropTable(const WalCmdDropTableV2 *drop_table_cmd);
    Status PrepareCommitRenameTable(const WalCmdRenameTableV2 *create_tabl...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `PrepareCommitReplayImport`

```
    Status PrepareCommitImport(WalCmdImportV2 *import_cmd);
    Status PrepareCommitReplayImport(WalCmdImportV2 *import_cmd);
    Status CommitBottomA...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `PrepareCommitRestoreDatabaseSnapshot`

```
    Status PrepareCommitRestoreTableSnapshot(const WalCmdRestoreTableSnapshot *restore_table_snapshot_cmd, bool is_link_files = false);
    Status Pre...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `PrepareCommitRestoreTableSnapshot`

```
    Status PrepareCommitCreateTableSnapshot(const WalCmdCreateTableSnapshot *create_table_snapshot_cmd);
    Status PrepareCommitRestoreTableSnapshot(...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `PrepareWriteData`

```
    // 3.2 WriteWAL - single threads
    // 3.3 PrepareWriteData - single thread
    // 3.4 Commit - multiple threads
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `PrintVersionInBlock`

```

    Status PrintVersionInBlock(BlockMeta &block_meta, const std::vector<BlockOffset> &block_offsets, bool ignore_invisible);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `ProcessSnapshotRestorationData`

```
                                  std::vector<std::string> &file_paths);
    Status ProcessSnapshotRestorationData(const std::string &db_name,
       ...
```

[↑ Back to docs](new_txn_cppm_docs.md)


## R

### `RecoverMemIndex`

```
public:
    Status RecoverMemIndex(TableIndexMeta &table_index_meta);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `Reference`

```
private:
    // Reference to external class
    NewTxnManager *txn_mgr_{};
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `RenameTable`

```
struct WalCmdDropTableV2;
struct WalCmdRenameTableV2;
struct WalCmdAddColumnsV2;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `RenameTableTxnStore`

```
struct DropTableTxnStore;
struct RenameTableTxnStore;
struct RestoreTableTxnStore;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `ReplayAlterIndexByParams`

```

    Status ReplayAlterIndexByParams(WalCmdAlterIndexV2 *alter_index_cmd);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `ReplayCleanup`

```
    Status ReplayCompact(WalCmdCompactV2 *compact_cmd, TxnTimeStamp commit_ts, i64 txn_id);
    Status ReplayCleanup(WalCmdCleanup *cleanup_cmd, TxnTi...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `ReplayCompact`

```
    Status ReplayImport(WalCmdImportV2 *import_cmd, TxnTimeStamp commit_ts, i64 txn_id);
    Status ReplayCompact(WalCmdCompactV2 *compact_cmd, TxnTim...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `ReplayCreateDb`

```
private:
    Status ReplayCreateDb(WalCmdCreateDatabaseV2 *create_db_cmd, TxnTimeStamp commit_ts, i64 txn_id);
    Status ReplayDropDb(WalCmdDropDatab...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `ReplayCreateIndex`

```
    Status ReplayRenameTable(WalCmdRenameTableV2 *rename_table_cmd, TxnTimeStamp commit_ts, i64 txn_id);
    Status ReplayCreateIndex(WalCmdCreateInde...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `ReplayCreateTable`

```
    Status ReplayDropDb(WalCmdDropDatabaseV2 *drop_db_cmd, TxnTimeStamp commit_ts, i64 txn_id);
    Status ReplayCreateTable(WalCmdCreateTableV2 *crea...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `ReplayDelete`

```
    Status ReplayDropIndex(WalCmdDropIndexV2 *drop_index_cmd, TxnTimeStamp commit_ts, i64 txn_id);
    Status ReplayDelete(WalCmdDeleteV2 *delete_cmd,...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `ReplayDropDb`

```
    Status ReplayCreateDb(WalCmdCreateDatabaseV2 *create_db_cmd, TxnTimeStamp commit_ts, i64 txn_id);
    Status ReplayDropDb(WalCmdDropDatabaseV2 *dr...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `ReplayDropIndex`

```
    Status ReplayDumpIndex(WalCmdDumpIndexV2 *dump_cmd, TxnTimeStamp commit_ts, i64 txn_id);
    Status ReplayDropIndex(WalCmdDropIndexV2 *drop_index_...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `ReplayDropTable`

```
    Status ReplayCreateTable(WalCmdCreateTableV2 *create_table_cmd, TxnTimeStamp commit_ts, i64 txn_id);
    Status ReplayDropTable(WalCmdDropTableV2 ...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `ReplayDumpIndex`

```
    Status ReplayCreateIndex(WalCmdCreateIndexV2 *create_index_cmd, TxnTimeStamp commit_ts, i64 txn_id);
    Status ReplayDumpIndex(WalCmdDumpIndexV2 ...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `ReplayImport`

```
    Status ReplayDelete(WalCmdDeleteV2 *delete_cmd, TxnTimeStamp commit_ts, i64 txn_id);
    Status ReplayImport(WalCmdImportV2 *import_cmd, TxnTimeSt...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `ReplayRenameTable`

```
    Status ReplayDropTable(WalCmdDropTableV2 *drop_table_cmd, TxnTimeStamp commit_ts, i64 txn_id);
    Status ReplayRenameTable(WalCmdRenameTableV2 *r...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `ReplayRestoreTableSnapshot`

```
    Status ReplayCleanup(WalCmdCleanup *cleanup_cmd, TxnTimeStamp commit_ts, i64 txn_id);
    Status ReplayRestoreTableSnapshot(WalCmdRestoreTableSnap...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `ReplayWalCmd`

```

    Status ReplayWalCmd(const std::shared_ptr<WalCmd> &wal_cmd, TxnTimeStamp commit_ts, i64 txn_id);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `ResetMetaCacheAndCacheInfo`

```
    bool MetaCacheAndCacheInfoEmpty();
    void ResetMetaCacheAndCacheInfo();
    void SaveMetaCacheAndCacheInfo();
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `RestoreDatabaseSnapshot`

```
struct WalCmdRestoreTableSnapshot;
struct WalCmdRestoreDatabaseSnapshot;

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `RestoreDatabaseTxnStore`

```
struct RestoreTableTxnStore;
struct RestoreDatabaseTxnStore;
struct UpdateTxnStore;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `RestoreTableFromSnapshot`

```
                                          RestoreTableTxnStore *txn_store);
    Status RestoreTableFromSnapshot(const WalCmdRestoreTableSnapshot *rest...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `RestoreTableIndexesFromSnapshot`

```

    Status RestoreTableIndexesFromSnapshot(TableMeta &table_meta, const std::vector<WalCmdCreateIndexV2> &index_cmds, bool is_link_files = false);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `RestoreTableSnapshot`

```
struct WalCmdCreateTableSnapshot;
struct WalCmdRestoreTableSnapshot;
struct WalCmdRestoreDatabaseSnapshot;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `RestoreTableTxnStore`

```
struct RenameTableTxnStore;
struct RestoreTableTxnStore;
struct RestoreDatabaseTxnStore;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `Return`

```

    // Get the table id which is used in the txn. Return empty string if no table is used.
    std::string GetTableIdStr();
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `Rollback`

```
    // 2. Begin
    // 3. Commit() / Rollback
    // 3.1 PrepareCommit - multiple thread
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `RollbackDelete`

```

    Status RollbackDeleteInBlock(BlockMeta &block_meta, const std::vector<BlockOffset> &block_offsets);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `RollbackDeleteInBlock`

```

    Status RollbackDeleteInBlock(BlockMeta &block_meta, const std::vector<BlockOffset> &block_offsets);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `RowID`

```
                        SegmentID segment_id,
                        RowID begin_row_id = RowID());

```

[↑ Back to docs](new_txn_cppm_docs.md)


## S

### `SaveMetaCacheAndCacheInfo`

```
    void ResetMetaCacheAndCacheInfo();
    void SaveMetaCacheAndCacheInfo();

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `SegmentID`

```
    std::string table_id_{};
    SegmentID segment_id_{};
    ChunkID chunk_id_{};
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `SegmentIndexInfo`

```
struct TableIndexInfo;
struct SegmentIndexInfo;
struct SegmentInfo;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `SegmentIndexMeta`

```
class ChunkIndexMetaInfo;
class SegmentIndexMeta;
class TableIndexMeta;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `SegmentInfo`

```
struct WalChunkIndexInfo;
struct WalSegmentInfo;
struct WalCmdCheckpointV2;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `SegmentMeta`

```
class BlockMeta;
class SegmentMeta;
class TableMeta;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `SetBeginTS`

```

    void SetBeginTS(TxnTimeStamp begin_ts);
    void UpdateKVInstance(std::unique_ptr<KVInstance> kv_instance);
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `SetCompletion`

```
    void WaitForCompletion();
    void SetCompletion();

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `SetDBName`

```

    void SetDBName(const std::string &db_name) { db_name_ = db_name; }

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `SetReaderAllowed`

```
    // Some transaction need to pass the txn access right check in txn commit phase;
    void SetReaderAllowed(bool allowed) { allowed_in_reader_ = al...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `SetTxnBottomDone`

```

    void SetTxnBottomDone();
    bool GetTxnBottomDone();
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `SetTxnCommitted`

```

    void SetTxnCommitted();

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `SetTxnCommitting`

```

    void SetTxnCommitting(TxnTimeStamp commit_ts);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `SetTxnKVCommitTS`

```

    void SetTxnKVCommitTS(TxnTimeStamp kv_commit_ts);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `SetTxnRead`

```

    void SetTxnRead();

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `SetTxnRollbacked`

```

    void SetTxnRollbacked();

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `SetTxnRollbacking`

```

    void SetTxnRollbacking(TxnTimeStamp rollback_ts);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `SetTxnWrite`

```

    void SetTxnWrite();

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `SetWalSize`

```
    Status Dummy();
    void SetWalSize(i64 wal_size);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `Snapshot`

```
struct WalCmdCleanup;
struct WalCmdCreateTableSnapshot;
struct WalCmdRestoreTableSnapshot;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `SnapshotOption`

```

export struct SnapshotOption {
    TxnTimeStamp checkpoint_ts_ = 0;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `SnapshotType`

```
    Status CommitBottomCreateTableSnapshot(WalCmdCreateTableSnapshot *create_table_snapshot_cmd);
    Status CheckpointforSnapshot(TxnTimeStamp last_c...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `Some`

```

    // Some transaction need to pass the txn access right check in txn commit phase;
    void SetReaderAllowed(bool allowed) { allowed_in_reader_ = a...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `Status`

```

    Status Commit();

```

[↑ Back to docs](new_txn_cppm_docs.md)


## T

### `TODO`

```

    bool bottom_done_{false}; // TODO: Use a transaction state instead of a bool flag
};
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `Table`

```
struct WalCmdDropDatabaseV2;
struct WalCmdCreateTableV2;
struct WalCmdDropTableV2;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `TableDef`

```
struct DataBlock;
class TableDef;
struct TableInfo;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `TableDetail`

```
struct BlockColumnInfo;
struct TableDetail;
struct CheckpointTxnStore;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `TableIndexInfo`

```
struct DatabaseInfo;
struct TableIndexInfo;
struct SegmentIndexInfo;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `TableIndexMeta`

```
class SegmentIndexMeta;
class TableIndexMeta;
class DBMeta;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `TableInfo`

```
class TableDef;
struct TableInfo;
struct DatabaseInfo;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `TableMeta`

```
class SegmentMeta;
class TableMeta;
class ChunkIndexMeta;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `TableSnapshotInfo`

```

    // std::tuple<std::shared_ptr<TableSnapshotInfo>, Status> GetTableSnapshot(const std::string &db_name, const std::string &table_name);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `This`

```
    NewTxnManager *txn_mgr_{};
    BufferManager *buffer_mgr_{}; // This BufferManager ptr Only for replaying wal
    NewCatalog *new_catalog_{};
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `TransactionID`

```
    explicit NewTxn(NewTxnManager *txn_manager,
                    TransactionID txn_id,
                    TxnTimeStamp begin_ts,
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `TransactionType`

```
                    std::shared_ptr<std::string> txn_text,
                    TransactionType txn_type);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `TryToMmap`

```
    Status FlushColumnFiles(BlockMeta &block_meta, TxnTimeStamp save_ts);
    Status TryToMmap(BlockMeta &block_meta, TxnTimeStamp save_ts, bool *to_m...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `TxnContext`

```

    std::shared_ptr<TxnContext> txn_context() const { return txn_context_ptr_; }

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `TxnID`

```

    [[nodiscard]] TransactionID TxnID() const;

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `TxnState`

```

    [[nodiscard]] TxnState GetTxnState() const;

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `TxnTimeStamp`

```
export struct CheckpointOption {
    TxnTimeStamp checkpoint_ts_ = 0;
};
```

[↑ Back to docs](new_txn_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `Update`

```
struct RestoreDatabaseTxnStore;
struct UpdateTxnStore;
struct CreateTableSnapshotTxnStore;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `UpdateKVInstance`

```
    void SetBeginTS(TxnTimeStamp begin_ts);
    void UpdateKVInstance(std::unique_ptr<KVInstance> kv_instance);

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `UpdateTxnStore`

```
struct RestoreDatabaseTxnStore;
struct UpdateTxnStore;
struct CreateTableSnapshotTxnStore;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `Use`

```

    // Used to store the local data in this transaction
    std::shared_ptr<BaseTxnStore> base_txn_store_{};
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `Used`

```

    // Used to store the local data in this transaction
    std::shared_ptr<BaseTxnStore> base_txn_store_{};
```

[↑ Back to docs](new_txn_cppm_docs.md)


## V

### `Value`

```
                                   const std::vector<u32> &column_idx_list,
                                   const std::vector<Value> &default_value...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `WaitForCompletion`

```
private:
    void WaitForCompletion();
    void SetCompletion();
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `WalChunkIndexInfo`

```
struct WalCmdDumpIndexV2;
struct WalChunkIndexInfo;
struct WalSegmentInfo;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `WalCmd`

```
struct WalEntry;
struct WalCmd;
struct WalCmdCreateDatabaseV2;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `WalCmdAddColumnsV2`

```
struct WalCmdRenameTableV2;
struct WalCmdAddColumnsV2;
struct WalCmdDropColumnsV2;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `WalCmdAlterIndexV2`

```
struct WalCmdCheckpointV2;
struct WalCmdAlterIndexV2;
struct WalCmdCleanup;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `WalCmdAppendV2`

```
struct WalCmdImportV2;
struct WalCmdAppendV2;
struct WalCmdDeleteV2;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `WalCmdCheckpointV2`

```
struct WalSegmentInfo;
struct WalCmdCheckpointV2;
struct WalCmdAlterIndexV2;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `WalCmdCleanup`

```
struct WalCmdAlterIndexV2;
struct WalCmdCleanup;
struct WalCmdCreateTableSnapshot;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `WalCmdCompactV2`

```
struct WalCmdDeleteV2;
struct WalCmdCompactV2;
struct WalCmdDumpIndexV2;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `WalCmdCreateDatabaseV2`

```
struct WalCmd;
struct WalCmdCreateDatabaseV2;
struct WalCmdDropDatabaseV2;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `WalCmdCreateIndexV2`

```
struct WalCmdDropColumnsV2;
struct WalCmdCreateIndexV2;
struct WalCmdDropIndexV2;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `WalCmdCreateTableSnapshot`

```
struct WalCmdCleanup;
struct WalCmdCreateTableSnapshot;
struct WalCmdRestoreTableSnapshot;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `WalCmdCreateTableV2`

```
struct WalCmdDropDatabaseV2;
struct WalCmdCreateTableV2;
struct WalCmdDropTableV2;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `WalCmdDeleteV2`

```
struct WalCmdAppendV2;
struct WalCmdDeleteV2;
struct WalCmdCompactV2;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `WalCmdDropColumnsV2`

```
struct WalCmdAddColumnsV2;
struct WalCmdDropColumnsV2;
struct WalCmdCreateIndexV2;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `WalCmdDropDatabaseV2`

```
struct WalCmdCreateDatabaseV2;
struct WalCmdDropDatabaseV2;
struct WalCmdCreateTableV2;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `WalCmdDropIndexV2`

```
struct WalCmdCreateIndexV2;
struct WalCmdDropIndexV2;
struct WalCmdImportV2;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `WalCmdDropTableV2`

```
struct WalCmdCreateTableV2;
struct WalCmdDropTableV2;
struct WalCmdRenameTableV2;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `WalCmdDumpIndexV2`

```
struct WalCmdCompactV2;
struct WalCmdDumpIndexV2;
struct WalChunkIndexInfo;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `WalCmdImportV2`

```
struct WalCmdDropIndexV2;
struct WalCmdImportV2;
struct WalCmdAppendV2;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `WalCmdRenameTableV2`

```
struct WalCmdDropTableV2;
struct WalCmdRenameTableV2;
struct WalCmdAddColumnsV2;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `WalCmdRestoreDatabaseSnapshot`

```
struct WalCmdRestoreTableSnapshot;
struct WalCmdRestoreDatabaseSnapshot;

```

[↑ Back to docs](new_txn_cppm_docs.md)

### `WalCmdRestoreTableSnapshot`

```
struct WalCmdCreateTableSnapshot;
struct WalCmdRestoreTableSnapshot;
struct WalCmdRestoreDatabaseSnapshot;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `WalEntry`

```

struct WalEntry;
struct WalCmd;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `WalManager`

```

    // WalManager notify the commit bottom half is done
    std::mutex commit_lock_{};
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `WalSegmentInfo`

```
struct WalChunkIndexInfo;
struct WalSegmentInfo;
struct WalCmdCheckpointV2;
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `WriteDataBlockToFile`

```

    Status WriteDataBlockToFile(const std::string &db_name,
                                const std::string &table_name,
```

[↑ Back to docs](new_txn_cppm_docs.md)

### `WriteWAL`

```
    // 3.1 PrepareCommit - multiple thread
    // 3.2 WriteWAL - single threads
    // 3.3 PrepareWriteData - single thread
```

[↑ Back to docs](new_txn_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_txn_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
