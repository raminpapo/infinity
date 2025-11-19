# Keywords Index: new_txn_impl.cpp

**Source:** `src/storage/new_txn/new_txn_impl.cpp`
**Total Keywords:** 500

---


## A

### `ADD_COLUMNS_V2`

```
            }
            case WalCommandType::ADD_COLUMNS_V2: {
                if (this->IsReplay()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `ALTER_INDEX_V2`

```
            }
            case WalCommandType::ALTER_INDEX_V2: {
                [[maybe_unused]] auto *optimize_cmd = static_cast<WalCmdAlterIndexV2 ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `APPEND_V2`

```
            }
            case WalCommandType::APPEND_V2: {
                // LOG_INFO(fmt::format("txn: {}  prepare commit append", txn_context_ptr_...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Add`

```

    // Add operation record with table_id for traceability
    std::string operation_msg =
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `AddCacheInfo`

```

void NewTxn::AddCacheInfo(const std::shared_ptr<CacheInfo> &cache_info) {
    std::lock_guard<std::mutex> lock(cache_mtx_);
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `AddColumn`

```

Status NewTxn::AddColumns(const std::string &db_name, const std::string &table_name, const std::vector<std::shared_ptr<ColumnDef>> &column_defs) {

```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `AddColumns`

```

Status NewTxn::AddColumns(const std::string &db_name, const std::string &table_name, const std::vector<std::shared_ptr<ColumnDef>> &column_defs) {

```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `AddColumnsData`

```

    status = this->AddColumnsData(*table_meta, add_columns_cmd->column_defs_, add_columns_cmd->column_idx_list_);
    if (!status.ok()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `AddColumnsTxnStore`

```

    base_txn_store_ = std::make_shared<AddColumnsTxnStore>();
    AddColumnsTxnStore *txn_store = static_cast<AddColumnsTxnStore *>(base_txn_store_.g...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `AddMetaCache`

```

void NewTxn::AddMetaCache(const std::shared_ptr<MetaBaseCache> &meta_base_cache) {
    std::lock_guard<std::mutex> lock(cache_mtx_);
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `AddMetaKeyForCommit`

```

void NewTxn::AddMetaKeyForCommit(const std::string &key) { keys_wait_for_commit_.push_back(key); }

```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `AddNewDB`

```
    const std::string *db_comment = create_db_cmd->db_comment_.empty() ? nullptr : &create_db_cmd->db_comment_;
    Status status = NewCatalog::AddNew...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `AddNewTable`

```
    std::shared_ptr<TableMeta> table_meta;
    status = NewCatalog::AddNewTable(*db_meta, create_table_cmd->table_id_, begin_ts, commit_ts, create_tab...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `AddOperation`

```
        fmt::format("CREATE TABLE {}.{} (db_id: {}, table_id: {})", db_name, *table_def->table_name(), db_meta->db_id_str(), table_id_str);
    txn_co...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `AddSemaphore`

```

void NewTxn::AddSemaphore(std::unique_ptr<std::binary_semaphore> sema) { semas_.push_back(std::move(sema)); }

```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `AppendTxnStore`

```
        case TransactionType::kAppend: {
            return CheckConflictTxnStore(static_cast<const AppendTxnStore &>(*base_txn_store_), previous_txn,...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Attempt`

```
    } else if (db_name_ != db_name) {
        std::unique_ptr<std::string> err_msg = std::make_unique<std::string>(fmt::format("Attempt to get table f...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Begin`

```

TxnTimeStamp NewTxn::BeginTS() const { return txn_context_ptr_->begin_ts_; }

```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `BeginTS`

```

TxnTimeStamp NewTxn::BeginTS() const { return txn_context_ptr_->begin_ts_; }

```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `BlockColumnInfo`

```

std::tuple<std::shared_ptr<BlockColumnInfo>, Status>
NewTxn::GetBlockColumnInfo(const std::string &db_name, const std::string &table_name, SegmentID ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `BlockID`

```
std::tuple<std::shared_ptr<BlockInfo>, Status>
NewTxn::GetBlockInfo(const std::string &db_name, const std::string &table_name, SegmentID segment_id, B...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `BlockInfo`

```

std::tuple<std::shared_ptr<BlockInfo>, Status>
NewTxn::GetBlockInfo(const std::string &db_name, const std::string &table_name, SegmentID segment_id, ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `BlockMeta`

```
    SegmentMeta segment_meta(segment_id, *table_meta);
    BlockMeta block_meta(block_id, segment_meta);
    return block_meta.GetBlockInfo();
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `BlockMetaKey`

```
            //     for (const auto &block_id : segment_info.block_ids_) {
            //     metas.emplace_back(std::make_unique<BlockMetaKey>(restore...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `BufferManager`

```
        LOG_TRACE("Cleanup: No data need to clean. Try to remove all empty directories...");
        BufferManager *buffer_mgr = InfinityContext::inst...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)


## C

### `CHECKPOINT`

```
        txn_context_ptr_->txn_type_ = TransactionType::kSkippedCheckpoint;
        LOG_INFO(fmt::format("Last checkpoint ts {}, this checkpoint begin ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CHECKPOINT_V2`

```
            }
            case WalCommandType::CHECKPOINT_V2: {
                if (this->IsReplay()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CLEANUP`

```
            }
            case WalCommandType::CLEANUP: {
                break;
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `COMMITTING`

```
    if (txn_context_ptr_->state_ != TxnState::kCommitting) {
        UnrecoverableError("Transaction isn't in COMMITTING status.");
    }
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `COMPACT_V2`

```
            }
            case WalCommandType::COMPACT_V2: {
                if (this->IsReplay()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CREATE`

```
    std::string operation_msg =
        fmt::format("CREATE TABLE {}.{} (db_id: {}, table_id: {})", db_name, *table_def->table_name(), db_meta->db_id_...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CREATE_DATABASE_V2`

```
            }
            case WalCommandType::CREATE_DATABASE_V2: {
                if (this->IsReplay()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CREATE_INDEX_V2`

```
            }
            case WalCommandType::CREATE_INDEX_V2: {
                if (this->IsReplay()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CREATE_TABLE_SNAPSHOT`

```
            }
            case WalCommandType::CREATE_TABLE_SNAPSHOT: {
                if (this->IsReplay()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CREATE_TABLE_V2`

```
            }
            case WalCommandType::CREATE_TABLE_V2: {
                if (this->IsReplay()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CacheInfo`

```
        this->SetTxnCommitted();
        if (!MetaCacheAndCacheInfoEmpty()) {
            txn_mgr_->SaveOrResetMetaCacheForReadTxn(this);
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CancelCommitBottom`

```

void NewTxn::CancelCommitBottom() {
    this->SetTxnRollbacked();
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Cannot`

```
    if (column_names.size() == old_column_defs->size()) {
        return Status::NotSupport("Cannot delete all the columns of a table");
    }
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CatalogDbKey`

```
    // Check if the database already exists in kv store
    std::string db_key = KeyEncode::CatalogDbKey(create_db_cmd->db_name_, commit_ts);
    std:...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CatalogDbTagKey`

```
    // Get next table id of the db
    std::string next_table_id_key = KeyEncode::CatalogDbTagKey(create_table_cmd->db_id_, NEXT_TABLE_ID.data());
   ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CatalogError`

```
            if (append_cmd->db_id_ != db_meta->db_id_str() || append_cmd->table_id_ != table_meta->table_id_str()) {
                return Status::Ca...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CatalogIdxChunkKey`

```

    std::string chunk_id_key = KeyEncode::CatalogIdxChunkKey(table_meta->db_id_str(),
                                                             ta...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CatalogIndexKey`

```
    const std::string index_key =
        KeyEncode::CatalogIndexKey(create_index_cmd->db_id_, create_index_cmd->table_id_, *create_index_cmd->index_b...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CatalogMeta`

```

    CatalogMeta catalog_meta(this);
    Status status = catalog_meta.GetDBIDs(db_id_strs_ptr, &db_names_ptr);
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CatalogTableKey`

```
    // Check if the table already exists in kv store
    std::string table_key = KeyEncode::CatalogTableKey(create_table_cmd->db_id_, *create_table_cm...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CatalogTableTagKey`

```

    const std::string next_index_id_key = KeyEncode::CatalogTableTagKey(create_index_cmd->db_id_, create_index_cmd->table_id_, NEXT_INDEX_ID.data());...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Check`

```

void NewTxn::CheckTxnStatus() {
    TxnState txn_state = this->GetTxnState();
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CheckConflict1`

```
    bool retry_query = true;
    bool conflict = txn_mgr_->CheckConflict1(this, conflict_reason, retry_query);
    if (conflict) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CheckConflictTxnStore`

```

bool NewTxn::CheckConflictTxnStore(NewTxn *previous_txn, std::string &cause, bool &retry_query) {
    // FIXME: We will store information for more op...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CheckConflictTxnStores`

```

bool NewTxn::CheckConflictTxnStores(std::shared_ptr<NewTxn> check_txn, std::string &conflict_reason, bool &retry_query) {
    LOG_TRACE(fmt::format("...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CheckSegments`

```
    }
    status = table_meta->CheckSegments({segment_id});
    if (!status.ok()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CheckTxn`

```

void NewTxn::CheckTxnStatus() {
    TxnState txn_state = this->GetTxnState();
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CheckTxnStatus`

```

void NewTxn::CheckTxnStatus() {
    TxnState txn_state = this->GetTxnState();
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Checkpoint`

```
    TransactionType txn_type = GetTxnType();
    if (txn_type != TransactionType::kNewCheckpoint) {
        UnrecoverableError(fmt::format("Expected t...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CheckpointDB`

```
        DBMeta db_meta(db_id_str, db_name, this);
        status = this->CheckpointDB(db_meta, option, txn_store);
        if (!status.ok()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CheckpointOption`

```
    TxnTimeStamp checkpoint_ts = txn_context_ptr_->begin_ts_;
    CheckpointOption option{checkpoint_ts};

```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CheckpointTable`

```
        TableMeta table_meta(db_meta.db_id_str(), table_id_str, table_name, this);
        status = this->CheckpointTable(table_meta, option, ckp_txn_...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CheckpointTxnStore`

```
    }
    base_txn_store_ = std::make_shared<CheckpointTxnStore>(checkpoint_ts, auto_checkpoint);
    auto *txn_store = static_cast<CheckpointTxnStore...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CheckpointforSnapshot`

```

    Status status = this->CheckpointforSnapshot(last_ckp_ts, ckp_txn_store.get(), SnapshotType::kTableSnapshot);
    if (!status.ok()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Checkpointing`

```
    auto *wal_manager = InfinityContext::instance().storage()->wal_manager();
    if (!wal_manager->SetCheckpointing()) {
        // Checkpointing
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `ChunkID`

```

std::tuple<std::vector<std::pair<ChunkID, std::shared_ptr<ChunkIndexMetaInfo>>>, Status>
NewTxn::GetChunkIndexesInfo(const std::string &db_name, cons...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `ChunkIndexMeta`

```

std::tuple<std::vector<std::pair<ChunkID, std::shared_ptr<ChunkIndexMetaInfo>>>, Status>
NewTxn::GetChunkIndexesInfo(const std::string &db_name, cons...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `ChunkIndexMetaInfo`

```

std::tuple<std::vector<std::pair<ChunkID, std::shared_ptr<ChunkIndexMetaInfo>>>, Status>
NewTxn::GetChunkIndexesInfo(const std::string &db_name, cons...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `ChunkIndexMetaKey`

```

                metas.emplace_back(std::make_shared<ChunkIndexMetaKey>(dump_index_txn_store->db_id_str_,
                                            ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Clean`

```
Status NewTxn::RestoreTableSnapshot(const std::string &db_name, const std::shared_ptr<TableSnapshotInfo> &table_snapshot_info) {
    // Cleanup();
   ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CleanBlock`

```
                BlockMeta block_meta(block_meta_key->block_id_, segment_meta);
                Status status = NewCatalog::CleanBlock(block_meta, Usag...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CleanBlockColumn`

```
                ColumnMeta column_meta(column_meta_key->column_def_->id(), block_meta);
                Status status = NewCatalog::CleanBlockColumn(c...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CleanChunkIndex`

```
                ChunkIndexMeta chunk_index_meta(chunk_index_meta_key->chunk_id_, segment_index_meta);
                Status status = NewCatalog::Clea...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CleanDB`

```
                DBMeta db_meta(db_meta_key->db_id_str_, db_meta_key->db_name_, this);
                status = NewCatalog::CleanDB(db_meta, begin_ts, ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CleanSegment`

```
                SegmentMeta segment_meta(segment_meta_key->segment_id_, table_meta);
                status = NewCatalog::CleanSegment(segment_meta, b...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CleanSegmentIndex`

```
                SegmentIndexMeta segment_index_meta(segment_index_meta_key->segment_id_, table_index_meta);
                Status status = NewCatalog...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CleanTable`

```
                                     meta_cache);
                status = NewCatalog::CleanTable(table_meta, begin_ts, UsageFlag::kOther);
          ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CleanTableIndex`

```
                TableIndexMeta table_index_meta(table_index_meta_key->index_id_str_, table_index_meta_key->index_name_, table_meta);
                s...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Cleaning`

```
    if (last_cleanup_ts < visible_ts) {
        LOG_INFO(fmt::format("Cleaning ts < {} dropped entities...", visible_ts));
    } else {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Cleanup`

```
Status NewTxn::RestoreTableSnapshot(const std::string &db_name, const std::shared_ptr<TableSnapshotInfo> &table_snapshot_info) {
    // Cleanup();
   ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CleanupInner`

```

            Status status = CleanupInner(metas);
            // if (status.code_ == ErrorCode::kIOError) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CleanupTxnStore`

```
        case TransactionType::kCleanup: {
            return CheckConflictTxnStore(static_cast<const CleanupTxnStore &>(*base_txn_store_), previous_tx...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `ClearData`

```
        // To avoid the txn is hold by other object and the data in base_txn_store can't be released.
        base_txn_store_->ClearData();
    }
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Collection`

```

// Table and Collection OPs
Status NewTxn::GetTables(const std::string &db_name, std::vector<std::shared_ptr<TableDetail>> &output_table_array) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Column`

```

Status NewTxn::AddColumns(const std::string &db_name, const std::string &table_name, const std::vector<std::shared_ptr<ColumnDef>> &column_defs) {

```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `ColumnDef`

```

Status NewTxn::AddColumns(const std::string &db_name, const std::string &table_name, const std::vector<std::shared_ptr<ColumnDef>> &column_defs) {

```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `ColumnID`

```
    }
    std::map<std::string, ColumnID> column_name_set;
    for (const auto &column_def : *old_column_defs) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `ColumnMeta`

```
            //         for (const auto &column_def : restore_table_txn_store->table_def_->columns()) {
            //             metas.emplace_back(s...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `ColumnMetaKey`

```
            //         for (const auto &column_def : restore_table_txn_store->table_def_->columns()) {
            //             metas.emplace_back(s...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `ColumnNotExist`

```
        } else {
            return Status::ColumnNotExist(column_name);
        }
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Command`

```

        LOG_TRACE(fmt::format("Commit READ txn: {}. begin ts: {}, Command: {}", txn_context_ptr_->txn_id_, BeginTS(), *GetTxnText()));
        return...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Commit`

```
    // If the database does not exist, create it
    status = PrepareCommitCreateDB(create_db_cmd);
    if (!status.ok()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CommitBottom`

```

    CommitBottom();

```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CommitBottomAppend`

```
                auto *append_cmd = static_cast<WalCmdAppendV2 *>(command.get());
                auto status = CommitBottomAppend(append_cmd);
       ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CommitBottomCreateTableSnapshot`

```
                auto *create_table_snapshot_cmd = static_cast<WalCmdCreateTableSnapshot *>(command.get());
                auto status = CommitBottomC...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CommitCheckpointDB`

```
        DBMeta db_meta(db_id_str, db_name, this);
        status = this->CommitCheckpointDB(db_meta, checkpoint_cmd);
        if (!status.ok()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CommitCheckpointTable`

```
        TableMeta table_meta(db_meta.db_id_str(), table_id_str, table_name, this);
        status = this->CommitCheckpointTable(table_meta, checkpoint...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CommitCheckpointTableData`

```
    TxnTimeStamp checkpoint_ts = checkpoint_cmd->max_commit_ts_;
    Status status = CommitCheckpointTableData(table_meta, checkpoint_ts);
    if (!st...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CommitKVInstance`

```
    // Try to commit the transaction
    txn_mgr_->CommitKVInstance(this);

```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CommitRecovery`

```

Status NewTxn::CommitRecovery() {
    // Try to commit the rocksdb transaction
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CommitReplay`

```

Status NewTxn::CommitReplay() {

```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CommitTS`

```

TxnTimeStamp NewTxn::CommitTS() const {
    std::shared_lock<std::shared_mutex> r_locker(rw_locker_);
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CommitTxnBottom`

```

    // Wait until CommitTxnBottom is done.
    std::unique_lock<std::mutex> lk(commit_lock_);
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Committing`

```
    }
    if (txn_state != TxnState::kCommitting && txn_state != TxnState::kStarted) {
        UnrecoverableError(fmt::format("Transaction is in {} st...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CompactTxnStore`

```
        case TransactionType::kCompact: {
            return CheckConflictTxnStore(static_cast<const CompactTxnStore &>(*base_txn_store_), previous_tx...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `ConcatenatePath`

```
        std::string data_dir = InfinityContext::instance().config()->DataDir();
        std::string table_data_dir = VirtualStore::ConcatenatePath(Vir...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Config`

```
            } else {
                Config *config = InfinityContext::instance().config();
                std::string data_dir = config->DataDir();
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `ConflictType`

```
// Database OPs
Status NewTxn::CreateDatabase(const std::string &db_name, ConflictType conflict_type, const std::shared_ptr<std::string> &comment) {
 ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Construct`

```
    u32 latest_column_idx = old_column_defs->size();
    // Construct added columns name map
    std::set<size_t> column_idx_set;
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `ContainsColumn`

```
                for (const auto &column_name : txn_store.column_names_) {
                    if (create_index_txn_store->index_base_->ContainsColumn(...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Copy`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Create`

```
// Database OPs
Status NewTxn::CreateDatabase(const std::string &db_name, ConflictType conflict_type, const std::shared_ptr<std::string> &comment) {
 ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CreateDBSnapshotFile`

```

Status NewTxn::CreateDBSnapshotFile(DBMeta &db_meta, const SnapshotOption &option, CheckpointTxnStore *ckp_txn_store) {
    std::vector<std::string> ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CreateDBTxnStore`

```

    base_txn_store_ = std::make_shared<CreateDBTxnStore>();
    CreateDBTxnStore *txn_store = static_cast<CreateDBTxnStore *>(base_txn_store_.get());
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CreateDatabase`

```
// Database OPs
Status NewTxn::CreateDatabase(const std::string &db_name, ConflictType conflict_type, const std::shared_ptr<std::string> &comment) {
 ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CreateIndex`

```
// Index OPs
Status NewTxn::CreateIndex(const std::string &db_name,
                           const std::string &table_name,
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CreateIndexTxnStore`

```

    base_txn_store_ = std::make_shared<CreateIndexTxnStore>();
    CreateIndexTxnStore *txn_store = static_cast<CreateIndexTxnStore *>(base_txn_store...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CreateTable`

```

Status NewTxn::CreateTable(const std::string &db_name, const std::shared_ptr<TableDef> &table_def, ConflictType conflict_type) {
    if (conflict_typ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CreateTableSnapshot`

```

Status NewTxn::CreateTableSnapshot(const std::string &db_name, const std::string &table_name, const std::string &snapshot_name) {
    // Check if the...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CreateTableSnapshotFile`

```
        TableMeta table_meta(db_meta.db_id_str(), table_id_str, table_name, this);
        status = this->CreateTableSnapshotFile(table_meta, option, ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CreateTableSnapshotTxnStore`

```

    base_txn_store_ = std::make_shared<CreateTableSnapshotTxnStore>();
    CreateTableSnapshotTxnStore *txn_store = static_cast<CreateTableSnapshotTx...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CreateTableTxnStore`

```

    base_txn_store_ = std::make_shared<CreateTableTxnStore>();
    CreateTableTxnStore *txn_store = static_cast<CreateTableTxnStore *>(base_txn_store...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `CurrentObjFinalize`

```
        PersistResultHandler handler(pm);
        PersistWriteResult result = pm->CurrentObjFinalize(true);
        handler.HandleWriteResult(result);
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)


## D

### `DBMeta`

```

    std::shared_ptr<DBMeta> db_meta;
    TxnTimeStamp db_create_ts;
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `DBMetaKey`

```
            case MetaType::kDB: {
                auto *db_meta_key = static_cast<DBMetaKey *>(meta.get());
                std::string db_key = KeyEn...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `DBs`

```

    LOG_DEBUG(fmt::format("{}, got {} DBs.", txn_store->ToString(), db_id_strs_ptr->size()));

```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `DELETE_V2`

```
            }
            case WalCommandType::DELETE_V2: {
                if (this->IsReplay()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `DROP`

```
    // Add operation record with table_id for traceability
    std::string operation_msg = fmt::format("DROP TABLE {}.{} (db_id: {}, table_id: {})", d...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `DROP_COLUMNS_V2`

```
            }
            case WalCommandType::DROP_COLUMNS_V2: {
                if (this->IsReplay()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `DROP_DATABASE_V2`

```
            }
            case WalCommandType::DROP_DATABASE_V2: {
                if (this->IsReplay()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `DROP_INDEX_V2`

```
            }
            case WalCommandType::DROP_INDEX_V2: {
                if (this->IsReplay()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `DROP_TABLE_V2`

```
                if (this->IsReplay()) {
                    // Skip replay of DROP_TABLE_V2 command.
                    break;
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `DUMMY`

```
        switch (command_type) {
            case WalCommandType::DUMMY: {
                break;
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `DUMP_INDEX_V2`

```
            }
            case WalCommandType::DUMP_INDEX_V2: {
                auto *dump_index_cmd = static_cast<WalCmdDumpIndexV2 *>(command.get())...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `DataDir`

```
                Config *config = InfinityContext::instance().config();
                std::string data_dir = config->DataDir();
                Persi...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Database`

```

// Database OPs
Status NewTxn::CreateDatabase(const std::string &db_name, ConflictType conflict_type, const std::shared_ptr<std::string> &comment) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `DatabaseInfo`

```

std::tuple<std::shared_ptr<DatabaseInfo>, Status> NewTxn::GetDatabaseInfo(const std::string &db_name) {
    this->CheckTxnStatus();
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `DatabaseSnapshotInfo`

```

std::tuple<std::shared_ptr<DatabaseSnapshotInfo>, Status> NewTxn::GetDatabaseSnapshotInfo(const std::string &db_name) {
    this->CheckTxn(db_name);
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::DecrObjectCount("NewTxn");
#endif
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `DeferFn`

```
    }
    DeferFn defer([&] { wal_manager->UnsetCheckpoint(); });

```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Delete`

```
                }
                auto *delete_cmd = static_cast<WalCmdDeleteV2 *>(command.get());

```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `DeleteTxnStore`

```
        case TransactionType::kDelete: {
            return CheckConflictTxnStore(static_cast<const DeleteTxnStore &>(*base_txn_store_), previous_txn,...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Deserialize`

```
    // std::shared_ptr<TableSnapshotInfo> table_snapshot;
    // std::tie(table_snapshot, status) = TableSnapshotInfo::Deserialize(snapshot_dir, snaps...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Don`

```

void NewTxn::SetTxnBottomDone() {
    std::shared_lock<std::shared_mutex> r_locker(rw_locker_);
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Drop`

```

Status NewTxn::DropDatabase(const std::string &db_name, ConflictType conflict_type) {
    if (conflict_type == ConflictType::kReplace) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `DropColumns`

```

Status NewTxn::DropColumns(const std::string &db_name, const std::string &table_name, const std::vector<std::string> &column_names) {

```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `DropColumnsData`

```

    status = this->DropColumnsData(*table_meta, drop_columns_cmd->column_ids_);
    if (!status.ok()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `DropColumnsTxnStore`

```

    base_txn_store_ = std::make_shared<DropColumnsTxnStore>();
    auto *txn_store = static_cast<DropColumnsTxnStore *>(base_txn_store_.get());
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `DropDBKey`

```
    // Check if the database is already dropped in kv store
    std::string drop_db_key = KeyEncode::DropDBKey(drop_db_cmd->db_name_, drop_db_cmd->cre...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `DropDBTxnStore`

```

    base_txn_store_ = std::make_shared<DropDBTxnStore>();
    DropDBTxnStore *txn_store = static_cast<DropDBTxnStore *>(base_txn_store_.get());
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `DropDatabase`

```

Status NewTxn::DropDatabase(const std::string &db_name, ConflictType conflict_type) {
    if (conflict_type == ConflictType::kReplace) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `DropDbCache`

```
                }
                system_cache->DropDbCache(std::stoull(db_meta_key->db_id_str_));
                break;
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `DropIndexByName`

```

Status NewTxn::DropIndexByName(const std::string &db_name, const std::string &table_name, const std::string &index_name, ConflictType conflict_type) ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `DropIndexCache`

```
                }
                system_cache->DropIndexCache(std::stoull(table_index_meta_key->db_id_str_),
                                        ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `DropIndexTxnStore`

```

    base_txn_store_ = std::make_shared<DropIndexTxnStore>();
    auto *txn_store = static_cast<DropIndexTxnStore *>(base_txn_store_.get());
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `DropTable`

```

Status NewTxn::DropTable(const std::string &db_name, const std::string &table_name, ConflictType conflict_type) {
    if (conflict_type == ConflictTy...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `DropTableCache`

```
                }
                system_cache->DropTableCache(std::stoull(table_meta_key->db_id_str_), std::stoull(table_meta_key->table_id_str_));
 ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `DropTableColumnKey`

```
        kv_instance_->Put(
            KeyEncode::DropTableColumnKey(drop_columns_cmd->db_id_, drop_columns_cmd->table_id_, drop_columns_cmd->column_n...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `DropTableIndexKey`

```
    // Check if the index is already dropped in kv store
    std::string drop_index_key = KeyEncode::DropTableIndexKey(drop_index_cmd->db_id_,
       ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `DropTableKey`

```
    std::string drop_table_key =
        KeyEncode::DropTableKey(drop_table_cmd->db_id_, drop_table_cmd->table_name_, drop_table_cmd->table_id_, drop_...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `DropTableTxnStore`

```

    base_txn_store_ = std::make_shared<DropTableTxnStore>();
    DropTableTxnStore *txn_store = static_cast<DropTableTxnStore *>(base_txn_store_.get(...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Dummy`

```
        case WalCommandType::DUMMY: {
            return Status::UnexpectedError("Dummy WAL command");
        }
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `DummyTxnStore`

```
Status NewTxn::Dummy() {
    base_txn_store_ = std::make_shared<DummyTxnStore>();
    return Status::OK();
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `DumpMemIndexTxnStore`

```
        case TransactionType::kDumpMemIndex: {
            return CheckConflictTxnStore(static_cast<const DumpMemIndexTxnStore &>(*base_txn_store_), p...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Duplicate`

```
        }
        return Status::DuplicateDatabase(db_name);
    }
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `DuplicateColumnIndex`

```
        if (column_idx_set.contains(column_def->id())) {
            return Status::DuplicateColumnIndex(fmt::format("Duplicate table column index: {}...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `DuplicateColumnName`

```
        if (column_name_set.contains(column_def->name())) {
            return Status::DuplicateColumnName(column_def->name());
        }
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `DuplicateDatabase`

```
        }
        return Status::DuplicateDatabase(db_name);
    }
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `DuplicateTable`

```
        }
        return Status::DuplicateTable(*table_def->table_name());
    } else if (status.code() != ErrorCode::kTableNotExist) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `During`

```
            if (!status.ok()) {
                UnrecoverableError("During PostRollback, cleanup failed.");
            }
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)


## E

### `ErrorCode`

```
    }
    if (status.code() != ErrorCode::kDBNotExist) {
        return status;
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Exists`

```
    if (std::filesystem::exists(snapshot_path)) {
        return Status::SnapshotAlreadyExists(snapshot_name);
    }
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Expected`

```
    if (txn_type != TransactionType::kNewCheckpoint) {
        UnrecoverableError(fmt::format("Expected transaction type is checkpoint."));
    }
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)


## F

### `FIXME`

```
bool NewTxn::CheckConflictTxnStore(NewTxn *previous_txn, std::string &cause, bool &retry_query) {
    // FIXME: We will store information for more ope...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Fail`

```
    if (!status.ok()) {
        return Status(status.code(), std::make_unique<std::string>(fmt::format("Fail to fetch next database id, {}", status.me...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Failed`

```
                if (!remove_status.ok()) {
                    LOG_WARN(fmt::format("Failed to remove import temp directory during rollback: {}", impo...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Finish`

```
                status = txn_allocator_task->status_;
                // LOG_INFO(fmt::format("Finish allocation task: {}, transaction: {}", *this->Ge...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `First`

```

    // First, get the meta info of the table
    std::shared_ptr<DBMeta> db_meta;
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Flush`

```

    status = txn_mgr_->kv_store()->Flush();
    if (!status.ok()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Found`

```
                table_file_count++;
                LOG_DEBUG(fmt::format("Found registered table file: {} -> obj_addr: ({}, {}, {})",
               ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)


## G

### `Get`

```
               TransactionType txn_type)
    : txn_mgr_(txn_manager), buffer_mgr_(txn_mgr_->GetBufferMgr()), wal_entry_(std::make_shared<WalEntry>()),...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetAllFiles`

```
    if (persistence_manager != nullptr) {
        std::unordered_map<std::string, ObjAddr> all_files = persistence_manager->GetAllFiles();
        LOG...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetBeginTimestamp`

```
// void NewTxn::Begin() {
//     TxnTimeStamp ts = txn_mgr_->GetBeginTimestamp(txn_context_ptr_->txn_id_);
//     LOG_TRACE(fmt::format("NewTxn: {} is...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetBlockColumnFilePaths`

```

Status NewTxn::GetBlockColumnFilePaths(const std::string &db_name,
                                       const std::string &table_name,
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetBlockColumnInfo`

```
std::tuple<std::shared_ptr<BlockColumnInfo>, Status>
NewTxn::GetBlockColumnInfo(const std::string &db_name, const std::string &table_name, SegmentID s...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetBlockFilePaths`

```

Status NewTxn::GetBlockFilePaths(const std::string &db_name,
                                 const std::string &table_name,
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetBlockIDs1`

```
    std::vector<BlockID> *block_ids_ptr = nullptr;
    std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
    if (!status.ok()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetBlockInfo`

```
std::tuple<std::shared_ptr<BlockInfo>, Status>
NewTxn::GetBlockInfo(const std::string &db_name, const std::string &table_name, SegmentID segment_id, B...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetBlocksInfo`

```
std::tuple<std::vector<std::shared_ptr<BlockInfo>>, Status>
NewTxn::GetBlocksInfo(const std::string &db_name, const std::string &table_name, SegmentID...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetBufferMgr`

```
               TransactionType txn_type)
    : txn_mgr_(txn_manager), buffer_mgr_(txn_mgr_->GetBufferMgr()), wal_entry_(std::make_shared<WalEntry>()),...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetChunkIDs1`

```
    SegmentIndexMeta segment_index_meta(segment_id, *table_index_meta);
    auto [chunk_ids, chunk_status] = segment_index_meta.GetChunkIDs1();
    if...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetChunkIndexFilePaths`

```

Status NewTxn::GetChunkIndexFilePaths(const std::string &db_name,
                                      const std::string &table_name,
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetChunkIndexInfo`

```

std::tuple<std::shared_ptr<ChunkIndexMetaInfo>, Status> NewTxn::GetChunkIndexInfo(const std::string &db_name,
                                       ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetChunkIndexesInfo`

```
std::tuple<std::vector<std::pair<ChunkID, std::shared_ptr<ChunkIndexMetaInfo>>>, Status>
NewTxn::GetChunkIndexesInfo(const std::string &db_name, const...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetChunkInfo`

```
        ChunkIndexMetaInfo *chunk_index_info_ptr;
        status = chunk_index_meta.GetChunkInfo(chunk_index_info_ptr);
        if (!status.ok()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetCleanedMeta`

```
    std::vector<std::shared_ptr<MetaKey>> metas;
    Status status = new_catalog_->GetCleanedMeta(visible_ts, kv_instance, metas, dropped_keys);
    i...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetColumnDefs`

```
    std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> old_column_defs;
    std::tie(old_column_defs, status) = table_meta->GetColumnDefs();
   ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetColumnFilePaths`

```

Status NewTxn::GetColumnFilePaths(const std::string &db_name,
                                  const std::string &table_name,
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetColumnKeyByColumnName`

```
        std::string column_key;
        std::tie(column_key, status) = table_meta->GetColumnKeyByColumnName(column_name);
        if (!status.ok()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetComment`

```
    }
    status = table_meta->GetComment(*table_info);
    if (!status.ok()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetCurrentCkpTS`

```

TxnTimeStamp NewTxn::GetCurrentCkpTS() const {
    TransactionType txn_type = GetTxnType();
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetDBFilePaths`

```

Status NewTxn::GetDBFilePaths(const std::string &db_name, std::vector<std::string> &file_paths) {
    std::shared_ptr<DBMeta> db_meta;
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetDBID`

```
    CatalogMeta catalog_meta(this);
    Status status = catalog_meta.GetDBIDs(db_id_strs_ptr, &db_names_ptr);
    if (!status.ok()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetDBIDs`

```
    CatalogMeta catalog_meta(this);
    Status status = catalog_meta.GetDBIDs(db_id_strs_ptr, &db_names_ptr);
    if (!status.ok()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetDBMeta`

```
    TxnTimeStamp db_create_ts;
    status = GetDBMeta(db_name, db_meta, db_create_ts);
    if (status.ok()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetDatabaseInfo`

```

std::tuple<std::shared_ptr<DatabaseInfo>, Status> NewTxn::GetDatabaseInfo(const std::string &db_name) {
    this->CheckTxnStatus();
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetDatabaseSnapshotInfo`

```

std::tuple<std::shared_ptr<DatabaseSnapshotInfo>, Status> NewTxn::GetDatabaseSnapshotInfo(const std::string &db_name) {
    this->CheckTxn(db_name);
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetFiles`

```
                                                       snapshot_name,
                                                       table_snapshot_info->GetF...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetFullDataDir`

```
        BufferManager *buffer_mgr = InfinityContext::instance().storage()->buffer_manager();
        auto data_dir_str = buffer_mgr->GetFullDataDir();...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetIndexBase`

```
        TableIndexMeta table_index_meta(index_id_str, index_name_str, *table_meta);
        auto [index_base, index_status] = table_index_meta.GetInde...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetIndexID`

```
    std::vector<std::string> *index_name_strs_ptr = nullptr;
    status = table_meta->GetIndexIDs(index_id_strs_ptr, &index_name_strs_ptr);
    if (!s...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetIndexIDs`

```
    std::vector<std::string> *index_name_strs_ptr = nullptr;
    status = table_meta->GetIndexIDs(index_id_strs_ptr, &index_name_strs_ptr);
    if (!s...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetInstance`

```
    std::unique_ptr<NewTxn> txn =
        std::make_unique<NewTxn>(txn_mgr, 0, begin_ts, commit_ts + 1, commit_ts, kv_code->GetInstance(), nullptr, Tr...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetLastCleanupTS`

```

    TxnTimeStamp last_cleanup_ts = new_catalog_->GetLastCleanupTS();
    TxnTimeStamp oldest_txn_begin_ts = txn_mgr_->GetOldestAliveTS();
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetLastPartOfKey`

```

    std::string create_db_commit_ts = GetLastPartOfKey(db_key, '|');
    TxnTimeStamp commit_ts = txn_context_ptr_->commit_ts_;
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetMemIndex`

```

                std::shared_ptr<MemIndex> mem_index = segment_index_meta.GetMemIndex();
                if (mem_index != nullptr && mem_index->IsDump...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetNextColumnID`

```
    ColumnID next_column_id = 0;
    status = table_meta->GetNextColumnID(next_column_id);
    if (!status.ok()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetNextIndexID`

```
    std::string index_id_str;
    std::tie(index_id_str, status) = table_meta->GetNextIndexID();
    if (!status.ok()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetNextTableID`

```
    // Get the latest table id
    std::tie(table_id_str, status) = db_meta->GetNextTableID();
    if (!status.ok()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetOldestAliveTS`

```
    TxnTimeStamp last_cleanup_ts = new_catalog_->GetLastCleanupTS();
    TxnTimeStamp oldest_txn_begin_ts = txn_mgr_->GetOldestAliveTS();
    TxnTimeS...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetReadCommitTS`

```
        // Don't need to write empty WalEntry (read-only transactions).
        TxnTimeStamp commit_ts = txn_mgr_->GetReadCommitTS(this);
        this...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetSegmentFilePaths`

```
Status
NewTxn::GetSegmentFilePaths(const std::string &db_name, const std::string &table_name, SegmentID segment_id, std::vector<std::string> &file_pat...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetSegmentIDs1`

```
    }
    std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
    if (!status.ok()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetSegmentIndexFilepaths`

```

Status NewTxn::GetSegmentIndexFilepaths(const std::string &db_name,
                                        const std::string &table_name,
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetSegmentIndexInfo`

```
std::tuple<std::shared_ptr<SegmentIndexInfo>, Status>
NewTxn::GetSegmentIndexInfo(const std::string &db_name, const std::string &table_name, const std...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetSegmentInfo`

```
std::tuple<std::shared_ptr<SegmentInfo>, Status>
NewTxn::GetSegmentInfo(const std::string &db_name, const std::string &table_name, SegmentID segment_i...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetSegmentsInfo`

```

std::tuple<std::vector<std::shared_ptr<SegmentInfo>>, Status> NewTxn::GetSegmentsInfo(const std::string &db_name, const std::string &table_name) {
  ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetStorageMode`

```

    StorageMode current_storage_mode = InfinityContext::instance().storage()->GetStorageMode();
    if (current_storage_mode != StorageMode::kWritabl...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetSystemCachePtr`

```
    BufferManager *buffer_mgr = InfinityContext::instance().storage()->buffer_manager();
    SystemCache *system_cache = this->txn_mgr()->GetSystemCac...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetTableDetail`

```
        table_meta->SetDBTableName(db_name, table_name);
        status = table_meta->GetTableDetail(*table_detail);
        table_detail->create_ts_ ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetTableFilePaths`

```

Status NewTxn::GetTableFilePaths(const std::string &db_name, const std::string &table_name, std::vector<std::string> &file_paths) {
    std::shared_p...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetTableID`

```
    TxnTimeStamp create_table_ts;
    status = db_meta->GetTableID(*table_def->table_name(), table_key, table_id_str, create_table_ts);

```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetTableIDs`

```
    std::vector<std::string> *table_names_ptr = nullptr;
    status = db_meta->GetTableIDs(table_id_strs_ptr, &table_names_ptr);
    if (!status.ok())...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetTableIdStr`

```

std::string NewTxn::GetTableIdStr() {
    for (auto &command : wal_entry_->cmds_) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetTableIndexFilePaths`

```

Status NewTxn::GetTableIndexFilePaths(const std::string &db_name,
                                      const std::string &table_name,
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetTableIndexInfo`

```
std::tuple<std::shared_ptr<TableIndexInfo>, Status>
NewTxn::GetTableIndexInfo(const std::string &db_name, const std::string &table_name, const std::st...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetTableIndexMeta`

```
    std::string index_key;
    Status status = GetTableIndexMeta(db_name, table_name, index_name, db_meta, table_meta, table_index_meta, &table_key, &...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetTableInfo`

```

std::tuple<std::shared_ptr<TableInfo>, Status> NewTxn::GetTableInfo(const std::string &db_name, const std::string &table_name) {
    this->CheckTxn(d...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetTableMeta`

```
        TxnTimeStamp create_timestamp;
        status = GetTableMeta(db_name, table_name, db_meta, table_meta, create_timestamp);
        if (!status....
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetTables`

```
// Table and Collection OPs
Status NewTxn::GetTables(const std::string &db_name, std::vector<std::shared_ptr<TableDetail>> &output_table_array) {
    ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetTimestampFromKey`

```
    const std::string &table_id = rename_table_cmd->table_id_;
    const TxnTimeStamp create_ts = infinity::GetTimestampFromKey(old_table_key);

```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetTxnBottomDone`

```

bool NewTxn::GetTxnBottomDone() {
    std::shared_lock<std::shared_mutex> r_locker(rw_locker_);
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetTxnState`

```
void NewTxn::CheckTxnStatus() {
    TxnState txn_state = this->GetTxnState();
    if (txn_state != TxnState::kStarted) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetTxnText`

```

        LOG_TRACE(fmt::format("Commit READ txn: {}. begin ts: {}, Command: {}", txn_context_ptr_->txn_id_, BeginTS(), *GetTxnText()));
        return...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetTxnType`

```
TxnTimeStamp NewTxn::GetCurrentCkpTS() const {
    TransactionType txn_type = GetTxnType();
    if (txn_type != TransactionType::kNewCheckpoint) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetType`

```
    for (auto &command : wal_entry_->cmds_) {
        WalCommandType command_type = command->GetType();
        switch (command_type) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetWALEntry`

```

WalEntry *NewTxn::GetWALEntry() const { return wal_entry_.get(); }

```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GetWriteCommitTS`

```
    } else {
        commit_ts = txn_mgr_->GetWriteCommitTS(shared_from_this());
    }
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("NewTxn");
#endif
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)


## H

### `HandleWriteResult`

```
        PersistWriteResult result = pm->CurrentObjFinalize(true);
        handler.HandleWriteResult(result);
    }
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)


## I

### `IMPORT_V2`

```
            }
            case WalCommandType::IMPORT_V2: {
                if (this->IsReplay()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `INFINITY_DEBUG`

```
    new_catalog_ = InfinityContext::instance().storage()->new_catalog();
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("NewTxn");
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `ImportTxnStore`

```
        case TransactionType::kImport: {
            return CheckConflictTxnStore(static_cast<const ImportTxnStore &>(*base_txn_store_), previous_txn,...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `IncrLatestID`

```
    std::string db_id_str;
    Status status = IncrLatestID(db_id_str, NEXT_DATABASE_ID);
    LOG_TRACE(fmt::format("txn: {}, create db, apply db_id: ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("NewTxn");
#endif
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Index`

```
        if (column_idx_set.contains(column_def->id())) {
            return Status::DuplicateColumnIndex(fmt::format("Duplicate table column index: {}...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `IndexBase`

```
        TableIndexMeta table_index_meta(index_id_str, index_name_str, *table_meta);
        auto [index_base, index_status] = table_index_meta.GetInde...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `IndexOnColumn`

```
            if (index_base->column_name() == column_name) {
                return Status::IndexOnColumn(column_name);
            }
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `InfinityContext`

```
      txn_text_(std::move(txn_text)) {
    new_catalog_ = InfinityContext::instance().storage()->new_catalog();
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Initialize`

```

    // Initialize full-text index cache after table and indexes are restored
    table_meta->SetBeginTS(commit_ts);
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Invalid`

```
        std::unique_ptr<std::string> err_msg = std::make_unique<std::string>(fmt::format("Attempt to get table from another database {}", db_name));
 ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `InvalidIdentifierName`

```
        std::unique_ptr<std::string> err_msg = std::make_unique<std::string>(fmt::format("Attempt to get table from another database {}", db_name));
 ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `InvalidNodeRole`

```
        if (!IsReaderAllowed()) {
            return Status::InvalidNodeRole(fmt::format("This node is: {}, only read-only transaction is allowed.", T...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `IsDumping`

```
                std::shared_ptr<MemIndex> mem_index = segment_index_meta.GetMemIndex();
                if (mem_index != nullptr && mem_index->IsDumpi...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `IsReaderAllowed`

```
    if (current_storage_mode != StorageMode::kWritable) {
        if (!IsReaderAllowed()) {
            return Status::InvalidNodeRole(fmt::format("Th...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `IsReplay`

```

        if (this->IsReplay()) {
            UnrecoverableError("Replay transaction can't be read-only.");
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `IsWriteTransaction`

```

bool NewTxn::IsWriteTransaction() const { return txn_context_ptr_->is_write_transaction_; }

```

[↑ Back to docs](new_txn_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `KVCommitTS`

```

TxnTimeStamp NewTxn::KVCommitTS() const {
    std::shared_lock<std::shared_mutex> r_locker(rw_locker_);
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `KVInstance`

```
               TxnTimeStamp last_commit_ts,
               std::unique_ptr<KVInstance> kv_instance,
               std::shared_ptr<std::string> txn_te...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `KVStore`

```
std::unique_ptr<NewTxn> NewTxn::NewRecoveryTxn(NewTxnManager *txn_mgr, TxnTimeStamp begin_ts, TxnTimeStamp commit_ts) {
    KVStore *kv_code = txn_mgr...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `KeyEncode`

```
    // Check if the database already exists in kv store
    std::string db_key = KeyEncode::CatalogDbKey(create_db_cmd->db_name_, commit_ts);
    std:...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `LOG_DEBUG`

```

    LOG_DEBUG(fmt::format("{}, got {} DBs.", txn_store->ToString(), db_id_strs_ptr->size()));

```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `LOG_ERROR`

```
        } else {
            LOG_ERROR(fmt::format("Replay create db: Database {} with id {} already exists with different id {}, commit ts: {}, txn: ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `LOG_INFO`

```
    current_ckp_ts_ = checkpoint_ts;
    LOG_INFO(fmt::format("checkpoint ts: {}, txn: {}", current_ckp_ts_, txn_context_ptr_->txn_id_));

```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `LOG_TRACE`

```
    Status status = IncrLatestID(db_id_str, NEXT_DATABASE_ID);
    LOG_TRACE(fmt::format("txn: {}, create db, apply db_id: {}", txn_context_ptr_->txn_...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `LOG_WARN`

```
        if (db_id == create_db_cmd->db_id_) {
            LOG_WARN(fmt::format("Skipping replay create db: Database {} with id {} already exists, comm...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Last`

```
        txn_context_ptr_->txn_type_ = TransactionType::kSkippedCheckpoint;
        LOG_INFO(fmt::format("Last checkpoint ts {}, this checkpoint begin ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `LastCheckpointTS`

```

    TxnTimeStamp last_ckp_ts = InfinityContext::instance().storage()->wal_manager()->LastCheckpointTS();
    std::shared_ptr<CheckpointTxnStore> ckp_...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `LastSystemCommitTS`

```

TxnTimeStamp NewTxn::LastSystemCommitTS() const {
    std::shared_lock<std::shared_mutex> r_locker(rw_locker_);
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `LastSystemKVCommitTS`

```

TxnTimeStamp NewTxn::LastSystemKVCommitTS() const {
    std::shared_lock<std::shared_mutex> r_locker(rw_locker_);
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `ListDatabase`

```

Status NewTxn::ListDatabase(std::vector<std::string> &db_names) {
    std::vector<std::string> *db_id_strs_ptr;
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `ListTable`

```
    std::vector<std::string> table_names;
    Status status = this->ListTable(db_name, table_names);
    if (!status.ok()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `LoadSet`

```
    table_meta->SetBeginTS(commit_ts);
    status = table_meta->LoadSet();
    if (!status.ok()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)


## M

### `MAX_TIMESTAMP`

```
                                 abort_ts,
                                 MAX_TIMESTAMP,
                                 meta_cache);
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Make`

```
#endif
    txn_context_ptr_ = TxnContext::Make();
    txn_context_ptr_->txn_id_ = txn_id;
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `ManualDumpIndex`

```

    // ManualDumpIndex(create_table_snapshot_cmd->db_name_, create_table_snapshot_cmd->table_name_);
    //
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `MapMetaToSnapShotInfo`

```
        std::shared_ptr<TableSnapshotInfo> table_snapshot_info;
        std::tie(table_snapshot_info, status) = table_meta->MapMetaToSnapShotInfo(db_n...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `MemIndex`

```
        }
        case TransactionType::kDumpMemIndex: {
            return CheckConflictTxnStore(static_cast<const DumpMemIndexTxnStore &>(*base_txn_...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `MetaBaseCache`

```

void NewTxn::AddMetaCache(const std::shared_ptr<MetaBaseCache> &meta_base_cache) {
    std::lock_guard<std::mutex> lock(cache_mtx_);
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `MetaCache`

```
        this->SetTxnCommitted();
        if (!MetaCacheAndCacheInfoEmpty()) {
            txn_mgr_->SaveOrResetMetaCacheForReadTxn(this);
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `MetaCacheAndCacheInfoEmpty`

```
        this->SetTxnCommitted();
        if (!MetaCacheAndCacheInfoEmpty()) {
            txn_mgr_->SaveOrResetMetaCacheForReadTxn(this);
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `MetaKey`

```

void NewTxn::AddMetaKeyForCommit(const std::string &key) { keys_wait_for_commit_.push_back(key); }

```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `MetaType`

```
        switch (meta->type_) {
            case MetaType::kDB: {
                auto *db_meta_key = static_cast<DBMetaKey *>(meta.get());
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)


## N

### `NEXT_DATABASE_ID`

```
    std::string db_id_str;
    Status status = IncrLatestID(db_id_str, NEXT_DATABASE_ID);
    LOG_TRACE(fmt::format("txn: {}, create db, apply db_id: ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `NEXT_INDEX_ID`

```

    const std::string next_index_id_key = KeyEncode::CatalogTableTagKey(create_index_cmd->db_id_, create_index_cmd->table_id_, NEXT_INDEX_ID.data());...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `NEXT_TABLE_ID`

```
    // Get next table id of the db
    std::string next_table_id_key = KeyEncode::CatalogDbTagKey(create_table_cmd->db_id_, NEXT_TABLE_ID.data());
   ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Need`

```

bool NewTxn::NeedToAllocate() const {
    TransactionType txn_type = TransactionType::kInvalid;
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `NeedToAllocate`

```

bool NewTxn::NeedToAllocate() const {
    TransactionType txn_type = TransactionType::kInvalid;
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `NewCatalog`

```
    const std::string *db_comment = create_db_cmd->db_comment_.empty() ? nullptr : &create_db_cmd->db_comment_;
    Status status = NewCatalog::AddNew...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `NewRecoveryTxn`

```

std::unique_ptr<NewTxn> NewTxn::NewRecoveryTxn(NewTxnManager *txn_mgr, TxnTimeStamp begin_ts, TxnTimeStamp commit_ts) {
    KVStore *kv_code = txn_mg...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `NewReplayTxn`

```

std::unique_ptr<NewTxn> NewTxn::NewReplayTxn(NewTxnManager *txn_mgr,
                                             TransactionID txn_id,
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `NewTxn`

```

NewTxn::NewTxn(NewTxnManager *txn_manager,
               TransactionID txn_id,
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `NewTxnManager`

```

NewTxn::NewTxn(NewTxnManager *txn_manager,
               TransactionID txn_id,
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `NotSupport`

```
    if (conflict_type == ConflictType::kReplace) {
        return Status::NotSupport("ConflictType::kReplace");
    }
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Notify`

```

void NewTxn::NotifyTopHalf() {
    TxnState txn_state = this->GetTxnState();
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `NotifyTopHalf`

```

void NewTxn::NotifyTopHalf() {
    TxnState txn_state = this->GetTxnState();
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)


## O

### `OPs`

```

// Database OPs
Status NewTxn::CreateDatabase(const std::string &db_name, ConflictType conflict_type, const std::shared_ptr<std::string> &comment) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `ObjAddr`

```
    if (persistence_manager != nullptr) {
        std::unordered_map<std::string, ObjAddr> all_files = persistence_manager->GetAllFiles();
        LOG...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `OptimizeIndexTxnStore`

```
        case TransactionType::kOptimizeIndex: {
            return CheckConflictTxnStore(static_cast<const OptimizeIndexTxnStore &>(*base_txn_store_),...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)


## P

### `PersistResultHandler`

```
    if (pm != nullptr) {
        PersistResultHandler handler(pm);
        PersistWriteResult result = pm->CurrentObjFinalize(true);
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `PersistWriteResult`

```
        PersistResultHandler handler(pm);
        PersistWriteResult result = pm->CurrentObjFinalize(true);
        handler.HandleWriteResult(result);
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Persistence`

```

    PersistenceManager *pm = InfinityContext::instance().persistence_manager();
    if (pm != nullptr) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `PersistenceManager`

```

    PersistenceManager *pm = InfinityContext::instance().persistence_manager();
    if (pm != nullptr) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `PopulateIndex`

```
    // TODO: for replayed transaction, meta data need to check if there is duplicated operation.
    // TODO: CreateIndex has populated wal_entry_ via...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `PostCommit`

```
    commit_cv_.wait(lk, [this] { return commit_bottom_done_; });
    PostCommit();
    this->SetTxnCommitted();
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `PostRollback`

```
        txn_mgr_->SendToWAL(this);
        PostRollback(commit_ts);
        this->SetTxnRollbacked();
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `PrepareCommit`

```
    // If the database does not exist, create it
    status = PrepareCommitCreateDB(create_db_cmd);
    if (!status.ok()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `PrepareCommitAddColumns`

```
                auto *add_column_cmd = static_cast<WalCmdAddColumnsV2 *>(command.get());
                Status status = PrepareCommitAddColumns(add_c...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `PrepareCommitCheckpoint`

```
                auto *checkpoint_cmd = static_cast<WalCmdCheckpointV2 *>(command.get());
                Status status = PrepareCommitCheckpoint(check...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `PrepareCommitCompact`

```
                auto *compact_cmd = static_cast<WalCmdCompactV2 *>(command.get());
                Status status = PrepareCommitCompact(compact_cmd);
...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `PrepareCommitCreateDB`

```
    // If the database does not exist, create it
    status = PrepareCommitCreateDB(create_db_cmd);
    if (!status.ok()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `PrepareCommitCreateIndex`

```

    status = PrepareCommitCreateIndex(create_index_cmd);
    if (!status.ok()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `PrepareCommitCreateTable`

```
    // If the table does not exist, create it
    status = PrepareCommitCreateTable(create_table_cmd);
    if (!status.ok()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `PrepareCommitCreateTableSnapshot`

```
                auto *create_table_snapshot_cmd = static_cast<WalCmdCreateTableSnapshot *>(command.get());
                Status status = PrepareComm...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `PrepareCommitDelete`

```

                Status status = PrepareCommitDelete(delete_cmd);
                if (!status.ok()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `PrepareCommitDropColumns`

```
                auto *drop_column_cmd = static_cast<WalCmdDropColumnsV2 *>(command.get());
                Status status = PrepareCommitDropColumns(dr...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `PrepareCommitDropDB`

```

    status = PrepareCommitDropDB(drop_db_cmd);
    if (!status.ok()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `PrepareCommitDropIndex`

```

    status = PrepareCommitDropIndex(drop_index_cmd);
    if (!status.ok()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `PrepareCommitDropTable`

```

    status = PrepareCommitDropTable(drop_table_cmd);
    if (!status.ok()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `PrepareCommitDumpIndex`

```
                auto *dump_index_cmd = static_cast<WalCmdDumpIndexV2 *>(command.get());
                Status status = PrepareCommitDumpIndex(dump_in...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `PrepareCommitImport`

```
                auto *import_cmd = static_cast<WalCmdImportV2 *>(command.get());
                Status status = PrepareCommitImport(import_cmd);
    ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `PrepareCommitRenameTable`

```
                auto *rename_table_cmd = static_cast<WalCmdRenameTableV2 *>(command.get());
                Status status = PrepareCommitRenameTable(r...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `PrepareCommitRestoreDatabaseSnapshot`

```
                auto *restore_database_snapshot_cmd = static_cast<WalCmdRestoreDatabaseSnapshot *>(command.get());
                Status status = Pre...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `PrepareCommitRestoreTableSnapshot`

```
                auto *restore_table_snapshot_cmd = static_cast<WalCmdRestoreTableSnapshot *>(command.get());
                Status status = PrepareCo...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `PrintAllKeyValue`

```
    // auto new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    // new_txn_mgr->PrintAllKeyValue();
    Status status = kv_ins...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Process`

```
    // Use the helper function to process snapshot restoration data
    status = ProcessSnapshotRestorationData(db_name,
                             ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `ProcessSnapshotRestorationData`

```
    // Use the helper function to process snapshot restoration data
    status = ProcessSnapshotRestorationData(db_name,
                             ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Put`

```

    // Put the data into local txn store
    if (base_txn_store_ != nullptr) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)


## R

### `READ`

```

        LOG_TRACE(fmt::format("Commit READ txn: {}. begin ts: {}, Command: {}", txn_context_ptr_->txn_id_, BeginTS(), *GetTxnText()));
        return...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `RENAME_TABLE_V2`

```
            }
            case WalCommandType::RENAME_TABLE_V2: {
                if (this->IsReplay()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `RESTORE_DATABASE_SNAPSHOT`

```
            }
            case WalCommandType::RESTORE_DATABASE_SNAPSHOT: {
                auto *restore_database_snapshot_cmd = static_cast<WalCmdRe...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `RESTORE_TABLE_SNAPSHOT`

```
            }
            case WalCommandType::RESTORE_TABLE_SNAPSHOT: {
                if (this->IsReplay()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `RecoverableError`

```
        std::unique_ptr<std::string> err_msg = std::make_unique<std::string>(fmt::format("Attempt to get table from another database {}", db_name));
 ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `RecursiveCleanupAllEmptyDir`

```
        // Delete empty dir
        VirtualStore::RecursiveCleanupAllEmptyDir(data_dir);
        return Status::OK();
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Remove`

```
            if (VirtualStore::Exists(import_txn_store->import_tmp_path_)) {
                Status remove_status = VirtualStore::RemoveDirectory(impor...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `RemoveClean`

```

    Status status = buffer_mgr->RemoveClean(kv_instance_.get());

```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `RemoveDirectory`

```
            if (VirtualStore::Exists(import_txn_store->import_tmp_path_)) {
                Status remove_status = VirtualStore::RemoveDirectory(impor...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `RemoveSegmentIDs1`

```
                    table_meta(segment_meta_key->db_id_str_, segment_meta_key->table_id_str_, "", kv_instance, begin_ts, MAX_TIMESTAMP, meta_cache);
 ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Rename`

```

Status NewTxn::RenameTable(const std::string &db_name, const std::string &old_table_name, const std::string &new_table_name) {
    this->CheckTxnStat...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `RenameTable`

```

Status NewTxn::RenameTable(const std::string &db_name, const std::string &old_table_name, const std::string &new_table_name) {
    this->CheckTxnStat...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `RenameTableKey`

```

    std::string rename_table_key = KeyEncode::RenameTableKey(db_id, old_table_name, table_id, create_ts);
    std::string rename_table_commit_ts_str;
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `RenameTableTxnStore`

```

    base_txn_store_ = std::make_shared<RenameTableTxnStore>();
    RenameTableTxnStore *txn_store = static_cast<RenameTableTxnStore *>(base_txn_store...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Replay`

```

std::unique_ptr<NewTxn> NewTxn::NewReplayTxn(NewTxnManager *txn_mgr,
                                             TransactionID txn_id,
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `ReplayAddColumns`

```
            Status status = PrepareCommitAddColumns(add_column_cmd);
            // Status status = ReplayAddColumns(add_column_cmd, commit_ts, txn_id...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `ReplayAlterIndexByParams`

```

            Status status = ReplayAlterIndexByParams(alter_index_cmd);
            if (!status.ok()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `ReplayCompact`

```

            Status status = ReplayCompact(compact_cmd, commit_ts, txn_id);
            if (!status.ok()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `ReplayCreateDb`

```

Status NewTxn::ReplayCreateDb(WalCmdCreateDatabaseV2 *create_db_cmd, TxnTimeStamp commit_ts, i64 txn_id) {
    // Check if the database already exist...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `ReplayCreateIndex`

```

Status NewTxn::ReplayCreateIndex(WalCmdCreateIndexV2 *create_index_cmd, TxnTimeStamp commit_ts, i64 txn_id) {
    // Check if the index already exist...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `ReplayCreateTable`

```

Status NewTxn::ReplayCreateTable(WalCmdCreateTableV2 *create_table_cmd, TxnTimeStamp commit_ts, i64 txn_id) {
    // Check if the table already exist...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `ReplayDelete`

```

            Status status = ReplayDelete(delete_cmd, commit_ts, txn_id);
            if (!status.ok()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `ReplayDropColumns`

```
            Status status = PrepareCommitDropColumns(drop_column_cmd);
            // Status status = ReplayDropColumns(drop_column_cmd, commit_ts, tx...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `ReplayDropDb`

```

Status NewTxn::ReplayDropDb(WalCmdDropDatabaseV2 *drop_db_cmd, TxnTimeStamp commit_ts, i64 txn_id) {
    // Check if the database is already dropped ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `ReplayDropIndex`

```

Status NewTxn::ReplayDropIndex(WalCmdDropIndexV2 *drop_index_cmd, TxnTimeStamp commit_ts, i64 txn_id) {

```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `ReplayDropTable`

```

Status NewTxn::ReplayDropTable(WalCmdDropTableV2 *drop_table_cmd, TxnTimeStamp commit_ts, i64 txn_id) {
    // Check if the table is already dropped ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `ReplayDumpIndex`

```

            Status status = ReplayDumpIndex(dump_index_cmd);
            if (!status.ok()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `ReplayImport`

```

            Status status = ReplayImport(import_cmd, commit_ts, txn_id);
            if (!status.ok()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `ReplayRenameTable`

```

Status NewTxn::ReplayRenameTable(WalCmdRenameTableV2 *rename_table_cmd, TxnTimeStamp commit_ts, i64 txn_id) {

```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `ReplayRestoreTableSnapshot`

```

            Status status = ReplayRestoreTableSnapshot(restore_table_cmd, commit_ts, txn_id);
            if (!status.ok()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `ReplayWalCmd`

```

Status NewTxn::ReplayWalCmd(const std::shared_ptr<WalCmd> &command, TxnTimeStamp commit_ts, i64 txn_id) {
    WalCommandType command_type = command->...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Replayed`

```
    if (this->IsReplay()) {
        commit_ts = this->CommitTS(); // Replayed from WAL
    } else {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `ResetMetaCacheAndCacheInfo`

```

void NewTxn::ResetMetaCacheAndCacheInfo() {
    std::lock_guard<std::mutex> lock(cache_mtx_);
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Restore`

```

Status NewTxn::RestoreTableSnapshot(const std::string &db_name, const std::shared_ptr<TableSnapshotInfo> &table_snapshot_info) {
    // Cleanup();
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `RestoreDatabaseSnapshot`

```

Status NewTxn::RestoreDatabaseSnapshot(const std::shared_ptr<DatabaseSnapshotInfo> &database_snapshot_info) {
    // Cleanup();
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `RestoreDatabaseTxnStore`

```

    base_txn_store_ = std::make_shared<RestoreDatabaseTxnStore>();
    RestoreDatabaseTxnStore *txn_store = static_cast<RestoreDatabaseTxnStore *>(ba...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `RestoreFromSnapshot`

```
    // restore metadata of the table
    status = table_meta->RestoreFromSnapshot(const_cast<WalCmdRestoreTableSnapshot *>(restore_table_snapshot_cmd)...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `RestoreSnapshotFiles`

```

    status = table_snapshot_info->RestoreSnapshotFiles(snapshot_dir,
                                                       snapshot_name,
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `RestoreTable`

```

Status NewTxn::RestoreTableSnapshot(const std::string &db_name, const std::shared_ptr<TableSnapshotInfo> &table_snapshot_info) {
    // Cleanup();
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `RestoreTableFromSnapshot`

```

    status = RestoreTableFromSnapshot(restore_table_snapshot_cmd, *db_meta, is_link_files);
    if (!status.ok()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `RestoreTableIndexesFromSnapshot`

```

    status = RestoreTableIndexesFromSnapshot(*table_meta, restore_table_snapshot_cmd->index_cmds_, is_link_files);
    if (!status.ok()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `RestoreTableSnapshot`

```

Status NewTxn::RestoreTableSnapshot(const std::string &db_name, const std::shared_ptr<TableSnapshotInfo> &table_snapshot_info) {
    // Cleanup();
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `RestoreTableTxnStore`

```

    base_txn_store_ = std::make_shared<RestoreTableTxnStore>();
    RestoreTableTxnStore *txn_store = static_cast<RestoreTableTxnStore *>(base_txn_st...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Rollback`

```

void NewTxn::SetTxnRollbacking(TxnTimeStamp rollback_ts) {
    std::unique_lock<std::shared_mutex> w_locker(rw_locker_);
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `RollbackDelete`

```
            DeleteTxnStore *delete_txn_store = static_cast<DeleteTxnStore *>(base_txn_store_.get());
            Status status = RollbackDelete(delete...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)


## S

### `SKIP`

```
        txn_context_ptr_->txn_type_ = TransactionType::kSkippedCheckpoint;
        LOG_INFO(fmt::format("Last checkpoint ts {}, this checkpoint begin ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `STARTED`

```
    if (txn_context_ptr_->state_ != TxnState::kStarted) {
        UnrecoverableError("Transaction isn't in STARTED status.");
    }
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `SaveMetaCacheAndCacheInfo`

```

void NewTxn::SaveMetaCacheAndCacheInfo() {
    MetaCache *meta_cache_ptr = txn_mgr_->storage()->meta_cache();
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `SaveOrResetMetaCacheForReadTxn`

```
        if (!MetaCacheAndCacheInfoEmpty()) {
            txn_mgr_->SaveOrResetMetaCacheForReadTxn(this);
        }
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `SegmentID`

```
std::tuple<std::shared_ptr<SegmentIndexInfo>, Status>
NewTxn::GetSegmentIndexInfo(const std::string &db_name, const std::string &table_name, const std...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `SegmentIndexInfo`

```

std::tuple<std::shared_ptr<SegmentIndexInfo>, Status>
NewTxn::GetSegmentIndexInfo(const std::string &db_name, const std::string &table_name, const st...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `SegmentIndexMeta`

```

    SegmentIndexMeta segment_index_meta(segment_id, *table_index_meta);
    std::shared_ptr<SegmentIndexInfo> segment_index_info = segment_index_meta...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `SegmentIndexMetaKey`

```
                    metas.emplace_back(std::make_shared<SegmentMetaKey>(db_id_str, table_id_str, segment_id));
                    metas.emplace_back(...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `SegmentInfo`

```

std::tuple<std::shared_ptr<SegmentInfo>, Status>
NewTxn::GetSegmentInfo(const std::string &db_name, const std::string &table_name, SegmentID segment_...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `SegmentMeta`

```
    }
    SegmentMeta segment_meta(segment_id, *table_meta);
    std::tie(segment_info, status) = segment_meta.GetSegmentInfo();
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `SegmentMetaKey`

```
                for (SegmentID segment_id : segment_ids) {
                    metas.emplace_back(std::make_shared<SegmentMetaKey>(db_id_str, table_id...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `SendToWAL`

```
        this->SetTxnRollbacking(commit_ts);
        txn_mgr_->SendToWAL(this);
        PostRollback(commit_ts);
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Serialize`

```
    // std::string snapshot_dir = InfinityContext::instance().config()->SnapshotDir();
    // status = table_snapshot_info->Serialize(snapshot_dir, th...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Set`

```
        std::shared_ptr<TableDetail> table_detail = std::make_shared<TableDetail>();
        table_meta->SetDBTableName(db_name, table_name);
        ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `SetBeginTS`

```

void NewTxn::SetBeginTS(TxnTimeStamp begin_ts) {
    LOG_TRACE(fmt::format("NewTxn: {} begins processing. Set begin_ts to: {}", txn_context_ptr_->txn...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `SetCheckpointing`

```
    auto *wal_manager = InfinityContext::instance().storage()->wal_manager();
    if (!wal_manager->SetCheckpointing()) {
        // Checkpointing
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `SetCompletion`

```

    SetCompletion();
}
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `SetDBTableName`

```
        std::shared_ptr<TableDetail> table_detail = std::make_shared<TableDetail>();
        table_meta->SetDBTableName(db_name, table_name);
        ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `SetIsDumping`

```
                if (mem_index != nullptr && mem_index->IsDumping()) {
                    mem_index->SetIsDumping(false);
                }
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `SetLastCheckpointTS`

```
            // Shouldn't set the ckp ts if checkpoint is skipped.
            wal_manager->SetLastCheckpointTS(current_ckp_ts_);
            wal_manag...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `SetLastCkpWalSize`

```
            wal_manager->SetLastCheckpointTS(current_ckp_ts_);
            wal_manager->SetLastCkpWalSize(wal_size_); // Update last checkpoint wal si...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `SetLastCleanupTS`

```
                auto *cmd = static_cast<WalCmdCleanup *>(wal_cmd.get());
                new_catalog_->SetLastCleanupTS(cmd->timestamp_);
            ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `SetNextColumnID`

```
    }
    status = table_meta->SetNextColumnID(next_column_id);
    if (!status.ok()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `SetTxnBegin`

```
//     LOG_TRACE(fmt::format("NewTxn: {} is Begin. begin ts: {}", txn_context_ptr_->txn_id_, ts));
//     this->SetTxnBegin(ts);
// }
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `SetTxnBottomDone`

```

void NewTxn::SetTxnBottomDone() {
    std::shared_lock<std::shared_mutex> r_locker(rw_locker_);
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `SetTxnCommitted`

```

void NewTxn::SetTxnCommitted() {
    std::unique_lock<std::shared_mutex> w_locker(rw_locker_);
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `SetTxnCommitting`

```

void NewTxn::SetTxnCommitting(TxnTimeStamp commit_ts) {
    std::unique_lock<std::shared_mutex> w_locker(rw_locker_);
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `SetTxnKVCommitTS`

```

[[maybe_unused]] void NewTxn::SetTxnKVCommitTS(TxnTimeStamp kv_commit_ts) {
    std::unique_lock<std::shared_mutex> w_locker(rw_locker_);
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `SetTxnRead`

```

void NewTxn::SetTxnRead() { txn_context_ptr_->is_write_transaction_ = false; }

```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `SetTxnRollbacked`

```

void NewTxn::SetTxnRollbacked() {
    std::unique_lock<std::shared_mutex> w_locker(rw_locker_);
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `SetTxnRollbacking`

```

void NewTxn::SetTxnRollbacking(TxnTimeStamp rollback_ts) {
    std::unique_lock<std::shared_mutex> w_locker(rw_locker_);
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `SetTxnWrite`

```

void NewTxn::SetTxnWrite() { txn_context_ptr_->is_write_transaction_ = true; }

```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `SetWalSize`

```

void NewTxn::SetWalSize(i64 wal_size) {
    TransactionType txn_type = GetTxnType();
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Shouldn`

```
        if (!wal_entry_->cmds_.empty()) {
            // Shouldn't set the ckp ts if checkpoint is skipped.
            wal_manager->SetLastCheckpoint...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Skip`

```
        if (db_id == create_db_cmd->db_id_) {
            LOG_WARN(fmt::format("Skipping replay create db: Database {} with id {} already exists, comm...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Skipping`

```
        if (db_id == create_db_cmd->db_id_) {
            LOG_WARN(fmt::format("Skipping replay create db: Database {} with id {} already exists, comm...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `SnapshotAlreadyExists`

```
    if (std::filesystem::exists(snapshot_path)) {
        return Status::SnapshotAlreadyExists(snapshot_name);
    }
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `SnapshotDir`

```
    // copy files from snapshot to data dir
    std::string snapshot_dir = InfinityContext::instance().config()->SnapshotDir();
    std::string snapsh...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `SnapshotOption`

```

Status NewTxn::CreateDBSnapshotFile(DBMeta &db_meta, const SnapshotOption &option, CheckpointTxnStore *ckp_txn_store) {
    std::vector<std::string> ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `SnapshotType`

```

    Status status = this->CheckpointforSnapshot(last_ckp_ts, ckp_txn_store.get(), SnapshotType::kTableSnapshot);
    if (!status.ok()) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Status`

```

void NewTxn::CheckTxnStatus() {
    TxnState txn_state = this->GetTxnState();
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `StorageMode`

```

    StorageMode current_storage_mode = InfinityContext::instance().storage()->GetStorageMode();
    if (current_storage_mode != StorageMode::kWritabl...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `SubmitForAllocation`

```
                auto txn_allocator_task = std::make_shared<TxnAllocatorTask>(this);
                txn_mgr_->SubmitForAllocation(txn_allocator_task);...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Success`

```

    return Status::OK(); // Success
}
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `SystemCache`

```
    BufferManager *buffer_mgr = InfinityContext::instance().storage()->buffer_manager();
    SystemCache *system_cache = this->txn_mgr()->GetSystemCac...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)


## T

### `TABLE`

```
    std::string operation_msg =
        fmt::format("CREATE TABLE {}.{} (db_id: {}, table_id: {})", db_name, *table_def->table_name(), db_meta->db_id_...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `TODO`

```
    std::string rename_table_commit_ts_str;
    // TODO: Check if the table is already renamed in kv store
    Status status = kv_instance_->Get(renam...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Table`

```

// Table and Collection OPs
Status NewTxn::GetTables(const std::string &db_name, std::vector<std::shared_ptr<TableDetail>> &output_table_array) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `TableColumnKey`

```
        kv_instance_->Put(
            KeyEncode::DropTableColumnKey(drop_columns_cmd->db_id_, drop_columns_cmd->table_id_, drop_columns_cmd->column_n...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `TableColumnMetaKey`

```
            case MetaType::kTableColumn: {
                auto *table_column_meta_key = static_cast<TableColumnMetaKey *>(meta.get());
              ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `TableDef`

```

Status NewTxn::CreateTable(const std::string &db_name, const std::shared_ptr<TableDef> &table_def, ConflictType conflict_type) {
    if (conflict_typ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `TableDetail`

```
// Table and Collection OPs
Status NewTxn::GetTables(const std::string &db_name, std::vector<std::shared_ptr<TableDetail>> &output_table_array) {
    ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `TableIndexInfo`

```

std::tuple<std::shared_ptr<TableIndexInfo>, Status>
NewTxn::GetTableIndexInfo(const std::string &db_name, const std::string &table_name, const std::s...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `TableIndexMeta`

```
        const std::string &index_name_str = (*index_name_strs_ptr)[i];
        TableIndexMeta table_index_meta(index_id_str, index_name_str, *table_me...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `TableIndexMetaKey`

```
                std::vector<std::shared_ptr<MetaKey>> metas;
                metas.emplace_back(std::make_unique<TableIndexMetaKey>(create_index_txn_s...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `TableInfo`

```

std::tuple<std::shared_ptr<TableInfo>, Status> NewTxn::GetTableInfo(const std::string &db_name, const std::string &table_name) {
    this->CheckTxn(d...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `TableMeta`

```
        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `TableMetaKey`

```
            case MetaType::kTable: {
                auto *table_meta_key = static_cast<TableMetaKey *>(meta.get());
                std::string table...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `TableSnapshotInfo`

```

    std::shared_ptr<TableSnapshotInfo> table_snapshot_info;

```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `The`

```
                                             std::unique_ptr<KVInstance> kv_instance) {
    TxnTimeStamp last_kv_commit_ts = commit_ts + 1; // The las...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `There`

```
        case TransactionType::kOptimizeIndex: {
            UnrecoverableError("There should be no concurrent optimize txns");
            break;
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `This`

```
        if (!IsReaderAllowed()) {
            return Status::InvalidNodeRole(fmt::format("This node is: {}, only read-only transaction is allowed.", T...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `ToString`

```
    wal_entry_->cmds_.push_back(wal_command);
    txn_context_ptr_->AddOperation(std::make_shared<std::string>(wal_command->ToString()));
    LOG_TRAC...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `ToWalEntry`

```
    if (base_txn_store_.get() != nullptr && GetTxnType() != TransactionType::kCreateIndex) {
        wal_entry_ = base_txn_store_->ToWalEntry(this->Co...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Transaction`

```
NewTxn::NewTxn(NewTxnManager *txn_manager,
               TransactionID txn_id,
               TxnTimeStamp begin_ts,
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `TransactionID`

```
NewTxn::NewTxn(NewTxnManager *txn_manager,
               TransactionID txn_id,
               TxnTimeStamp begin_ts,
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `TransactionType`

```
               std::shared_ptr<std::string> txn_text,
               TransactionType txn_type)
    : txn_mgr_(txn_manager), buffer_mgr_(txn_mgr_->GetB...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `TransactionType2Str`

```
        if (txn_type != GetTxnType()) {
            LOG_DEBUG(fmt::format("Transaction type mismatch: {} vs {}", TransactionType2Str(txn_type), Transa...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Try`

```

    // Try to commit the transaction
    txn_mgr_->CommitKVInstance(this);
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Txn`

```

NewTxn::NewTxn(NewTxnManager *txn_manager,
               TransactionID txn_id,
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `TxnAllocatorTask`

```
                // LOG_INFO(fmt::format("To allocation task: {}, transaction: {}", *this->GetTxnText(), txn_context_ptr_->txn_id_));
                a...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `TxnConflict`

```
        if (retry_query) {
            status = Status::TxnConflict(txn_context_ptr_->txn_id_, fmt::format("NewTxn conflict reason: {}.", conflict_rea...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `TxnConflictNoRetry`

```
        } else {
            status = Status::TxnConflictNoRetry(txn_context_ptr_->txn_id_, fmt::format("NewTxn conflict reason: {}.", conflict_reason...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `TxnContext`

```
#endif
    txn_context_ptr_ = TxnContext::Make();
    txn_context_ptr_->txn_id_ = txn_id;
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `TxnID`

```

TransactionID NewTxn::TxnID() const { return txn_context_ptr_->txn_id_; }

```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `TxnState`

```
void NewTxn::CheckTxnStatus() {
    TxnState txn_state = this->GetTxnState();
    if (txn_state != TxnState::kStarted) {
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `TxnState2Str`

```
    if (txn_state != TxnState::kCommitting && txn_state != TxnState::kStarted) {
        UnrecoverableError(fmt::format("Transaction is in {} status, ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `TxnTimeStamp`

```
               TransactionID txn_id,
               TxnTimeStamp begin_ts,
               TxnTimeStamp last_kv_commit_ts,
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)


## U

### `Unexpected`

```
    if (conflict_type == ConflictType::kInvalid) {
        return Status::UnexpectedError("Unknown ConflictType");
    }
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `UnexpectedError`

```
    if (conflict_type == ConflictType::kInvalid) {
        return Status::UnexpectedError("Unknown ConflictType");
    }
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Unknown`

```
    if (conflict_type == ConflictType::kInvalid) {
        return Status::UnexpectedError("Unknown ConflictType");
    }
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (txn_state != TxnState::kStarted) {
        UnrecoverableError("Transaction isn't started.");
    }
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `UnsetCheckpoint`

```
    }
    DeferFn defer([&] { wal_manager->UnsetCheckpoint(); });

```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Update`

```

    // Update next db id if necessary
    std::string current_next_db_id_str;
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `UpdateKVInstance`

```

void NewTxn::UpdateKVInstance(std::unique_ptr<KVInstance> kv_instance) {
    kv_instance_->Commit();
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `UpdateTxnStore`

```
        case TransactionType::kUpdate: {
            return CheckConflictTxnStore(static_cast<const UpdateTxnStore &>(*base_txn_store_), previous_txn,...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `UsageFlag`

```
                DBMeta db_meta(db_meta_key->db_id_str_, db_meta_key->db_name_, this);
                status = NewCatalog::CleanDB(db_meta, begin_ts, ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Use`

```

    // Use the helper function to process snapshot restoration data
    status = ProcessSnapshotRestorationData(db_name,
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `VirtualStore`

```

            if (VirtualStore::Exists(import_txn_store->import_tmp_path_)) {
                Status remove_status = VirtualStore::RemoveDirectory(impo...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)


## W

### `WAL`

```

WalEntry *NewTxn::GetWALEntry() const { return wal_entry_.get(); }

```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `WRITE`

```
    }
    LOG_TRACE(fmt::format("Committing WRITE txn: {}, begin_ts:{} committing ts: {}, Command: {}",
                          txn_context_ptr_->tx...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Wait`

```
                txn_mgr_->SubmitForAllocation(txn_allocator_task);
                txn_allocator_task->Wait();
                status = txn_allocator_...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `WaitForCompletion`

```
    //        // Wait for dependent transaction finished
    //        conflicted_txn_->WaitForCompletion();
    //    }
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `Wal`

```
               TransactionType txn_type)
    : txn_mgr_(txn_manager), buffer_mgr_(txn_mgr_->GetBufferMgr()), wal_entry_(std::make_shared<WalEntry>()),...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `WalChunkIndexInfo`

```
            for (const auto &chunk_index : segment_index->chunk_index_snapshots_) {
                WalChunkIndexInfo wal_chunk_index_info{};
        ...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `WalCmd`

```

Status NewTxn::ReplayCreateDb(WalCmdCreateDatabaseV2 *create_db_cmd, TxnTimeStamp commit_ts, i64 txn_id) {
    // Check if the database already exist...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `WalCmdAddColumnsV2`

```
                }
                auto *add_column_cmd = static_cast<WalCmdAddColumnsV2 *>(command.get());
                Status status = PrepareComm...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `WalCmdAlterIndexV2`

```
            case WalCommandType::ALTER_INDEX_V2: {
                [[maybe_unused]] auto *optimize_cmd = static_cast<WalCmdAlterIndexV2 *>(command.get...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `WalCmdAppendV2`

```
            case WalCommandType::APPEND_V2: {
                auto *append_cmd = static_cast<WalCmdAppendV2 *>(command.get());
                auto st...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `WalCmdCheckpointV2`

```
                }
                auto *checkpoint_cmd = static_cast<WalCmdCheckpointV2 *>(command.get());
                Status status = PrepareComm...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `WalCmdCleanup`

```
            case WalCommandType::CLEANUP: {
                auto *cmd = static_cast<WalCmdCleanup *>(wal_cmd.get());
                new_catalog_->Set...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `WalCmdCompactV2`

```
                }
                auto *compact_cmd = static_cast<WalCmdCompactV2 *>(command.get());
                Status status = PrepareCommitComp...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `WalCmdCreateDatabaseV2`

```

Status NewTxn::ReplayCreateDb(WalCmdCreateDatabaseV2 *create_db_cmd, TxnTimeStamp commit_ts, i64 txn_id) {
    // Check if the database already exist...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `WalCmdCreateIndexV2`

```

    auto wal_command = std::make_shared<WalCmdCreateIndexV2>(db_name,
                                                             db_meta->db_id_str...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)

### `WalCmdCreateTableSnapshot`

```
                }
                auto *create_table_snapshot_cmd = static_cast<WalCmdCreateTableSnapshot *>(command.get());
                Status st...
```

[↑ Back to docs](new_txn_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
