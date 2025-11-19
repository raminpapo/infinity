# Keywords Index: new_txn_manager_impl.cpp

**Source:** `src/storage/new_txn/new_txn_manager_impl.cpp`
**Total Keywords:** 500

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `ActiveTxnCount`

```

size_t NewTxnManager::ActiveTxnCount() {
    std::unique_lock w_lock(locker_);
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `AddCheckpointInfo`

```

            this->AddCheckpointInfo(ckp_info);
            break;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `AddCleanInfo`

```
            }
            this->AddCleanInfo(clean_info);
            break;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `AddCompactInfo`

```

            this->AddCompactInfo(compact_info);
            break;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `AddImportInfo`

```

            this->AddImportInfo(import_info);
            break;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `AddNewDbCache`

```
                CreateDBTxnStore *txn_store = static_cast<CreateDBTxnStore *>(base_txn_store);
                system_cache_->AddNewDbCache(txn_store-...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `AddNewIndexCache`

```
                for (const auto &index_cmd : txn_store->index_cmds_) {
                    system_cache_->AddNewIndexCache(txn_store->db_id_, txn_stor...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `AddNewTableCache`

```
                CreateTableTxnStore *txn_store = static_cast<CreateTableTxnStore *>(base_txn_store);
                system_cache_->AddNewTableCache(t...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `AddOptimizeInfo`

```
                }
                this->AddOptimizeInfo(optimize_info);
            } else {
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `AddTaskInfo`

```

void NewTxnManager::AddTaskInfo(std::shared_ptr<BGTaskInfo> task_info) {
    std::lock_guard<std::mutex> lock(task_lock_);
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Already`

```
    TxnTimeStamp this_begin_ts = this_txn->BeginTS();
    TxnTimeStamp this_commit_ts = this_txn->CommitTS(); // Already got commit ts, but without kv...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Another`

```
        } else {
            LOG_WARN(fmt::format("Another checkpoint txn is started in {}, new txn: {} checkpoint start at {} will do nothing, not st...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `ApplySegmentIDs`

```
                if (!txn_store->segment_infos_.empty()) {
                    system_cache_->ApplySegmentIDs(txn_store->db_id_, txn_store->table_id_, ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Assign`

```

    // Assign a new txn id
    u64 new_txn_id = ++current_transaction_id_;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `able`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `add`

```
    if (txn->NeedToAllocate()) {
        // LOG_INFO(fmt::format("allocate map add: {}, ts: {}", txn->TxnID(), commit_ts));
        allocator_map_.emp...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `after`

```
                    //                              t3 begin (begin_ts 511) (last_kv_commit 511)
                    // t2 must begin after t1 kv comm...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `again`

```
                // Obviously, other txn after this txn commit might also conflict with this txn, due to the kv commit ts reason. But when commit other...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `all`

```
import :new_catalog;
import :txn_allocator;
import :txn_allocator_task;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `all_key_values`

```
    ss << "Persistence Manager keys and values: " << std::endl;
    std::vector<std::pair<std::string, std::string>> all_key_values = kv_store_->GetAl...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `all_read_txns`

```
    std::vector<std::shared_ptr<NewTxn>> check_txns = GetCheckCandidateTxns(txn);
    bool all_read_txns = true;
    for (const auto &check_txn : chec...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `allocate`

```
    if (txn->NeedToAllocate()) {
        // LOG_INFO(fmt::format("allocate map add: {}, ts: {}", txn->TxnID(), commit_ts));
        allocator_map_.emp...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `allocation`

```
        txn_allocator_->Submit(allocator_map_.begin()->second);
        // LOG_INFO(fmt::format("SubmitForAllocation:: remove allocation ts: {}", allo...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `allocator_map_`

```
        // LOG_INFO(fmt::format("allocate map add: {}, ts: {}", txn->TxnID(), commit_ts));
        allocator_map_.emplace(commit_ts, nullptr);
    }
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `already`

```
    if (!changed) {
        LOG_INFO("NewTxnManager::Stop already stopped");
        return;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `also`

```
                // SKIP, other txn is started after this txn commit
                // Obviously, other txn after this txn commit might also conflict ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `any`

```

    // Check if current txn is started before any write-able txn. If no, the meta should be inserted into cache. Otherwise, the read meta could be
  ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `auto`

```
    std::unique_lock<std::mutex> w_locker(locker_);
    auto it = txn_map_.begin();
    while (it != txn_map_.end()) {
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `auto_check_point_`

```
            CheckpointTxnStore *checkpoint_txn_store = static_cast<CheckpointTxnStore *>(base_txn_store);
            ckp_info->auto_flush_ = checkpoi...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `auto_flush_`

```
            CheckpointTxnStore *checkpoint_txn_store = static_cast<CheckpointTxnStore *>(base_txn_store);
            ckp_info->auto_flush_ = checkpoi...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `avoid`

```

    // Update catalog cache outside of locker_ to avoid lock-order-inversion
    for (auto &it_txn : txns_to_update) {
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `BGTaskInfo`

```

void NewTxnManager::AddTaskInfo(std::shared_ptr<BGTaskInfo> task_info) {
    std::lock_guard<std::mutex> lock(task_lock_);
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `BaseTxnStore`

```

    //    BaseTxnStore *base_txn_store = txn->GetTxnStore();
    //    if (base_txn_store != nullptr) {
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Before`

```
        //        LOG_INFO(
        //            fmt::format("Before submit task: {}, transaction id: {}, commit_ts: {}", *txn_ptr->GetTxnText(), txn...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Begin`

```

std::shared_ptr<NewTxn> NewTxnManager::BeginTxnShared(std::unique_ptr<std::string> txn_text, TransactionType txn_type) {
    // Check if the is_runni...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `BeginRecoveryTxn`

```

std::unique_ptr<NewTxn> NewTxnManager::BeginRecoveryTxn() {
    // Check if the is_running_ is true
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `BeginReplayTxn`

```

std::unique_ptr<NewTxn> NewTxnManager::BeginReplayTxn(const std::shared_ptr<WalEntry> &wal_entry) {
    // Check if the is_running_ is true
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `BeginTS`

```
    bool is_write_transaction = txn->IsWriteTransaction();
    TxnTimeStamp begin_ts = txn->BeginTS();
    TransactionID txn_id = txn->TxnID();
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `BeginTxn`

```

std::shared_ptr<NewTxn> NewTxnManager::BeginTxnShared(std::unique_ptr<std::string> txn_text, TransactionType txn_type) {
    // Check if the is_runni...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `BeginTxnShared`

```

std::shared_ptr<NewTxn> NewTxnManager::BeginTxnShared(std::unique_ptr<std::string> txn_text, TransactionType txn_type) {
    // Check if the is_runni...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `But`

```
                // SKIP, other txn is started after this txn commit
                // Obviously, other txn after this txn commit might also conflict ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `back`

```

    if (txn->GetTxnState() == TxnState::kRollbacking) {
        this->RemoveMapElementForRollbackNoLock(txn->CommitTS(), txn);
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `base_txn_store`

```
import :catalog_cache;
import :base_txn_store;
import :meta_cache;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `before`

```

    // Check if current txn is started before any write-able txn. If no, the meta should be inserted into cache. Otherwise, the read meta could be
  ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `begin`

```
    std::unique_lock<std::mutex> w_locker(locker_);
    auto it = txn_map_.begin();
    while (it != txn_map_.end()) {
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `begin_ts`

```
    // Record the start ts of the txn
    TxnTimeStamp begin_ts = current_ts_ + 1;

```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `begin_ts_`

```
    if (txn_type == TransactionType::kNewCheckpoint) {
        if (ckp_begin_ts_ == UNCOMMIT_TS) {
            LOG_DEBUG(fmt::format("Checkpoint txn i...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `begin_txn_iter`

```
void NewTxnManager::CleanupTxnBottomNolock(TransactionID txn_id, TxnTimeStamp begin_ts) {
    auto begin_txn_iter = begin_txn_map_.find(begin_ts);
   ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `begin_txn_map_`

```
    txn_map_[new_txn_id] = new_txn;
    ++begin_txn_map_[begin_ts];
    //    begin_txns_.emplace(begin_ts, new_txn_id);
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `begin_txns_`

```
    ++begin_txn_map_[begin_ts];
    //    begin_txns_.emplace(begin_ts, new_txn_id);

```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `bg_task`

```
import :infinity_context;
import :bg_task;
import :kv_store;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `bool`

```

    bool expected = true;
    bool changed = is_running_.compare_exchange_strong(expected, false);
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `bottom`

```
    check_txn_map_.emplace(commit_ts, txn);
    bottom_txns_.emplace(commit_ts, txn);
    if (txn->NeedToAllocate()) {
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `bottom_txns_`

```
    check_txn_map_.emplace(commit_ts, txn);
    bottom_txns_.emplace(commit_ts, txn);
    if (txn->NeedToAllocate()) {
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `break`

```
            all_read_txns = false;
            break;
        }
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `buffer_manager`

```
import :logger;
import :buffer_manager;
import :default_values;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `buffer_mgr_`

```
NewTxnManager::NewTxnManager(Storage *storage, KVStore *kv_store, TxnTimeStamp start_ts)
    : storage_(storage), buffer_mgr_(storage->buffer_manager(...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `CancelCommitBottom`

```
        if (txn_ptr != nullptr) {
            txn_ptr->CancelCommitBottom();
        }
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Check`

```
std::shared_ptr<NewTxn> NewTxnManager::BeginTxnShared(std::unique_ptr<std::string> txn_text, TransactionType txn_type) {
    // Check if the is_runnin...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `CheckConflict1`

```

bool NewTxnManager::CheckConflict1(NewTxn *txn, std::string &conflict_reason, bool &retry_query) {

```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `CheckConflictTxnStores`

```
    for (std::shared_ptr<NewTxn> &check_txn : check_txns) {
        if (txn->CheckConflictTxnStores(check_txn, conflict_reason, retry_query)) {
      ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Checkpoint`

```

    if (txn_type == TransactionType::kNewCheckpoint) {
        if (ckp_begin_ts_ == UNCOMMIT_TS) {
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `CheckpointTxnStore`

```
            BaseTxnStore *base_txn_store = txn->GetTxnStore();
            CheckpointTxnStore *checkpoint_txn_store = static_cast<CheckpointTxnStore *...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Cleanup`

```
    CollectInfo(txn);
    CleanupTxn(txn);
    return status;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `CleanupTxn`

```
    CollectInfo(txn);
    CleanupTxn(txn);
    return status;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `CleanupTxnBottomNolock`

```

            CleanupTxnBottomNolock(txn_id, begin_ts);
        }
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `CleanupTxnStore`

```
            if (base_txn_store != nullptr) {
                CleanupTxnStore *cleanup_txn_store = static_cast<CleanupTxnStore *>(base_txn_store);
    ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `CollectInfo`

```
    }
    CollectInfo(txn);
    CleanupTxn(txn);
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Command`

```
    } else {
        LOG_DEBUG(fmt::format("Begin new txn: {}. begin ts: {}, Command: {}", new_txn_id, begin_ts, *txn_text));
    }
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Commit`

```
        if (txn_ptr != nullptr) {
            txn_ptr->CancelCommitBottom();
        }
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `CommitBottom`

```
        if (txn_ptr != nullptr) {
            txn_ptr->CancelCommitBottom();
        }
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `CommitKVInstance`

```

void NewTxnManager::CommitKVInstance(NewTxn *txn) {
    // Generate meta cache items
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `CommitReplay`

```

void NewTxnManager::CommitReplayTxn(NewTxn *txn) {
    Status status = txn->CommitReplay();
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `CommitReplayTxn`

```

void NewTxnManager::CommitReplayTxn(NewTxn *txn) {
    Status status = txn->CommitReplay();
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `CommitTS`

```
// Prepare to commit ReadTxn
TxnTimeStamp NewTxnManager::GetReadCommitTS(NewTxn *txn) {
    std::lock_guard guard(locker_);
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `CommitTxn`

```

Status NewTxnManager::CommitTxn(NewTxn *txn, TxnTimeStamp *commit_ts_ptr) {

```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `CompactTxnStore`

```
            if (base_txn_store != nullptr) {
                CompactTxnStore *compact_txn_store = static_cast<CompactTxnStore *>(base_txn_store);
    ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Create`

```

    // Create txn instance
    auto new_txn = std::make_shared<NewTxn>(this,
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `CreateDBTxnStore`

```
                // base_txn_store means the creation with ignore if exists
                CreateDBTxnStore *txn_store = static_cast<CreateDBTxnStore ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `CreateIndexTxnStore`

```
                // base_txn_store means the creation with ignore if exists
                CreateIndexTxnStore *txn_store = static_cast<CreateIndexTxn...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `CreateTableTxnStore`

```
                // base_txn_store means the creation with ignore if exists
                CreateTableTxnStore *txn_store = static_cast<CreateTableTxn...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `cache`

```
import :storage;
import :catalog_cache;
import :base_txn_store;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `can`

```
    if (is_running_.load() == false) {
        UnrecoverableError("NewTxnManager is not running, cannot create txn");
    }
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `cannot`

```
    if (is_running_.load() == false) {
        UnrecoverableError("NewTxnManager is not running, cannot create txn");
    }
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `case`

```
    switch (txn->GetTxnType()) {
        case TransactionType::kCreateDB: {
            BaseTxnStore *base_txn_store = txn->GetTxnStore();
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `catalog`

```
import :kv_store;
import :new_catalog;
import :txn_allocator;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `catalog_cache`

```
import :storage;
import :catalog_cache;
import :base_txn_store;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `changed`

```
    bool expected = true;
    bool changed = is_running_.compare_exchange_strong(expected, false);
    if (!changed) {
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `check`

```
        } else {
            LOG_WARN(fmt::format("Another checkpoint txn is started in {}, new txn: {} checkpoint start at {} will do nothing, not st...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `check_txn`

```
    wait_conflict_ck_.emplace(commit_ts, nullptr);
    check_txn_map_.emplace(commit_ts, txn);
    bottom_txns_.emplace(commit_ts, txn);
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `check_txn_map_`

```
    wait_conflict_ck_.emplace(commit_ts, nullptr);
    check_txn_map_.emplace(commit_ts, txn);
    bottom_txns_.emplace(commit_ts, txn);
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `check_txns`

```

    std::vector<std::shared_ptr<NewTxn>> check_txns = GetCheckCandidateTxns(txn);
    LOG_DEBUG(fmt::format("CheckConflict1:: Txn {} check conflict w...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `checkpoint`

```
        } else {
            LOG_WARN(fmt::format("Another checkpoint txn is started in {}, new txn: {} checkpoint start at {} will do nothing, not st...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `checkpoint_info_lock_`

```
void NewTxnManager::AddCheckpointInfo(std::shared_ptr<TxnCheckpointInfo> ckp_info) {
    std::lock_guard<std::mutex> lock(checkpoint_info_lock_);
    ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `checkpoint_ts_`

```
            ckp_info->auto_flush_ = checkpoint_txn_store->auto_check_point_;
            ckp_info->checkpoint_ts_ = checkpoint_txn_store->max_commit_t...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `checkpoint_txn_store`

```
            BaseTxnStore *base_txn_store = txn->GetTxnStore();
            CheckpointTxnStore *checkpoint_txn_store = static_cast<CheckpointTxnStore *...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `chunk_id_`

```
                    optimize_info->deprecated_chunk_ids_ = optimize_index_entry.deprecate_chunks_;
                    optimize_info->new_chunk_id_ = ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `ckp_begin_ts_`

```
    if (txn_type == TransactionType::kNewCheckpoint) {
        if (ckp_begin_ts_ == UNCOMMIT_TS) {
            LOG_DEBUG(fmt::format("Checkpoint txn i...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `ckp_info`

```
        case TransactionType::kNewCheckpoint: {
            std::shared_ptr<TxnCheckpointInfo> ckp_info = std::make_shared<TxnCheckpointInfo>();
     ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `ckp_info_list`

```
    std::lock_guard<std::mutex> lock(checkpoint_info_lock_);
    if (ckp_info_list_.size() >= DEFAULT_TXN_HISTORY_SIZE) {
        ckp_info_list_.pop_f...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `ckp_info_list_`

```
    std::lock_guard<std::mutex> lock(checkpoint_info_lock_);
    if (ckp_info_list_.size() >= DEFAULT_TXN_HISTORY_SIZE) {
        ckp_info_list_.pop_f...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `clean_info`

```
        case TransactionType::kCleanup: {
            std::shared_ptr<TxnCleanInfo> clean_info = std::make_shared<TxnCleanInfo>();
            clean_i...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `clean_info_list`

```
    std::lock_guard<std::mutex> lock(clean_info_lock_);
    if (clean_info_list_.size() >= DEFAULT_TXN_HISTORY_SIZE) {
        clean_info_list_.pop_fr...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `clean_info_list_`

```
    std::lock_guard<std::mutex> lock(clean_info_lock_);
    if (clean_info_list_.size() >= DEFAULT_TXN_HISTORY_SIZE) {
        clean_info_list_.pop_fr...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `clean_info_lock_`

```
void NewTxnManager::AddCleanInfo(std::shared_ptr<TxnCleanInfo> clean_info) {
    std::lock_guard<std::mutex> lock(clean_info_lock_);
    if (clean_inf...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `cleanup_txn_store`

```
            if (base_txn_store != nullptr) {
                CleanupTxnStore *cleanup_txn_store = static_cast<CleanupTxnStore *>(base_txn_store);
    ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `clear`

```
    }
    txn_map_.clear();
    LOG_INFO("NewTxn manager is stopped");
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `cmd`

```
    std::vector<std::shared_ptr<EraseBaseCache>> items_to_erase;
    for (const auto &cmd : wal_entry->cmds_) {
        std::vector<std::shared_ptr<Er...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `cmds_`

```
    std::vector<std::shared_ptr<EraseBaseCache>> items_to_erase;
    for (const auto &cmd : wal_entry->cmds_) {
        std::vector<std::shared_ptr<Er...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `command`

```
    if (txn_text == nullptr) {
        LOG_DEBUG(fmt::format("Begin new txn: {}, begin ts: {}, No command text", new_txn_id, begin_ts));
    } else {
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `commit`

```
    : storage_(storage), buffer_mgr_(storage->buffer_manager()), wal_mgr_(storage->wal_manager()), kv_store_(kv_store), current_ts_(start_ts),
      p...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `commit_ts`

```
    : storage_(storage), buffer_mgr_(storage->buffer_manager()), wal_mgr_(storage->wal_manager()), kv_store_(kv_store), current_ts_(start_ts),
      p...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `commit_ts_`

```
    : storage_(storage), buffer_mgr_(storage->buffer_manager()), wal_mgr_(storage->wal_manager()), kv_store_(kv_store), current_ts_(start_ts),
      p...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `commit_ts_ptr`

```

Status NewTxnManager::CommitTxn(NewTxn *txn, TxnTimeStamp *commit_ts_ptr) {

```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `committed`

```
            if (other_kv_commit_ts < this_begin_ts || is_rollback) {
                // SKIP, other txn is committed before this txn begin
           ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `committed_`

```
            if (txn->GetTxnState() == TxnState::kCommitted) {
                ckp_info->committed_ = true;
            }
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `compact_info`

```
        case TransactionType::kCompact: {
            std::shared_ptr<TxnCompactInfo> compact_info = std::make_shared<TxnCompactInfo>();
            c...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `compact_info_list`

```
    std::lock_guard<std::mutex> lock(compact_info_lock_);
    if (compact_info_list_.size() >= DEFAULT_TXN_HISTORY_SIZE) {
        compact_info_list_....
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `compact_info_list_`

```
    std::lock_guard<std::mutex> lock(compact_info_lock_);
    if (compact_info_list_.size() >= DEFAULT_TXN_HISTORY_SIZE) {
        compact_info_list_....
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `compact_info_lock_`

```
void NewTxnManager::AddCompactInfo(std::shared_ptr<TxnCompactInfo> compact_info) {
    std::lock_guard<std::mutex> lock(compact_info_lock_);
    if (c...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `compact_txn_store`

```
            if (base_txn_store != nullptr) {
                CompactTxnStore *compact_txn_store = static_cast<CompactTxnStore *>(base_txn_store);
    ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `compare_exchange_strong`

```
    bool expected = true;
    bool changed = is_running_.compare_exchange_strong(expected, false);
    if (!changed) {
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `condition`

```
    while (it != txn_map_.end()) {
        // remove and notify the wal manager condition variable
        NewTxn *txn_ptr = it->second.get();
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `conflict`

```
    TxnTimeStamp commit_ts = prepare_commit_ts_;
    wait_conflict_ck_.emplace(commit_ts, nullptr);
    check_txn_map_.emplace(commit_ts, txn);
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `conflict_reason`

```

bool NewTxnManager::CheckConflict1(NewTxn *txn, std::string &conflict_reason, bool &retry_query) {

```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `conflicts`

```
                    // case 1
                    //  t1               commit     kv commit (509) -- no conflicts
                    //  |-----------...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `const`

```

std::unique_ptr<NewTxn> NewTxnManager::BeginReplayTxn(const std::shared_ptr<WalEntry> &wal_entry) {
    // Check if the is_running_ is true
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `context_ptr`

```

    for (const auto &context_ptr : txn_context_histories_) {
        txn_context_histories.emplace_back(context_ptr);
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `continue`

```
                // Same txn, SKIP
                continue;
            }
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `could`

```

    // Check if current txn is started before any write-able txn. If no, the meta should be inserted into cache. Otherwise, the read meta could be
  ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `count`

```
    if (begin_txn_iter->second == 0) {
        UnrecoverableError(fmt::format("CleanupTxnBottomNolock: Txn count with begin ts: {} in begin_txn_map_ i...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `create`

```
    if (is_running_.load() == false) {
        UnrecoverableError("NewTxnManager is not running, cannot create txn");
    }
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `creation`

```
            if (base_txn_store != nullptr) {
                // base_txn_store means the creation with ignore if exists
                CreateDBTxnSto...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `current`

```
NewTxnManager::NewTxnManager(Storage *storage, KVStore *kv_store, TxnTimeStamp start_ts)
    : storage_(storage), buffer_mgr_(storage->buffer_manager(...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `current_transaction_id`

```
    // Assign a new txn id
    u64 new_txn_id = ++current_transaction_id_;

```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `current_transaction_id_`

```
    // Assign a new txn id
    u64 new_txn_id = ++current_transaction_id_;

```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `current_ts_`

```
NewTxnManager::NewTxnManager(Storage *storage, KVStore *kv_store, TxnTimeStamp start_ts)
    : storage_(storage), buffer_mgr_(storage->buffer_manager(...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)


## D

### `DEFAULT_TASK_HISTORY_SIZE`

```
    std::lock_guard<std::mutex> lock(task_lock_);
    if (task_info_list_.size() >= DEFAULT_TASK_HISTORY_SIZE) {
        task_info_list_.pop_front(); ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `DEFAULT_TXN_HISTORY_SIZE`

```
            std::shared_ptr<NewTxn> txn_ptr = txn_map_[txn_id];
            if (txn_context_histories_.size() >= DEFAULT_TXN_HISTORY_SIZE) {
         ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::DecrObjectCount("NewTxnManager");
#endif
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `DropDBTxnStore`

```
            //            if (base_txn_store != nullptr) {
            //                DropDBTxnStore *drop_db_txn_store = static_cast<DropDBTxnStor...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `DropDbCache`

```
            //                DropDBTxnStore *drop_db_txn_store = static_cast<DropDBTxnStore *>(base_txn_store);
            //                system_...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `DropIndexCache`

```
            //                DropIndexTxnStore *txn_store = static_cast<DropIndexTxnStore *>(base_txn_store);
            //                system_ca...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `DropIndexTxnStore`

```
            //            if (base_txn_store != nullptr) {
            //                DropIndexTxnStore *txn_store = static_cast<DropIndexTxnStore ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `DropTableCache`

```
            //                DropTableTxnStore *txn_store = static_cast<DropTableTxnStore *>(base_txn_store);
            //                system_ca...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `DropTableTxnStore`

```
            //            if (base_txn_store != nullptr) {
            //                DropTableTxnStore *txn_store = static_cast<DropTableTxnStore ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Dropped`

```

void NewTxnManager::PrintAllDroppedKeys() const {
    std::stringstream ss;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `db_id`

```
                CreateDBTxnStore *txn_store = static_cast<CreateDBTxnStore *>(base_txn_store);
                system_cache_->AddNewDbCache(txn_store-...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `db_id_`

```
                CreateDBTxnStore *txn_store = static_cast<CreateDBTxnStore *>(base_txn_store);
                system_cache_->AddNewDbCache(txn_store-...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `db_id_str_`

```
                RestoreDatabaseTxnStore *txn_store = static_cast<RestoreDatabaseTxnStore *>(base_txn_store);
                u64 db_id = std::stoull(t...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `db_name_`

```
                CreateDBTxnStore *txn_store = static_cast<CreateDBTxnStore *>(base_txn_store);
                system_cache_->AddNewDbCache(txn_store-...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `default`

```
import :buffer_manager;
import :default_values;
import :wal_manager;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `default_values`

```
import :buffer_manager;
import :default_values;
import :wal_manager;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `defer_op`

```
import :wal_manager;
import :defer_op;
import :infinity_context;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `deprecate_chunks_`

```
                    optimize_info->segment_id_ = optimize_index_entry.segment_id_;
                    optimize_info->deprecated_chunk_ids_ = optimize...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `deprecated`

```
    // Check if current txn is started before any write-able txn. If no, the meta should be inserted into cache. Otherwise, the read meta could be
   ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `deprecated_chunk_ids_`

```
                    optimize_info->segment_id_ = optimize_index_entry.segment_id_;
                    optimize_info->deprecated_chunk_ids_ = optimize...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `deprecated_segment_ids_`

```
                CompactTxnStore *compact_txn_store = static_cast<CompactTxnStore *>(base_txn_store);
                compact_info->deprecated_segment_...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `don`

```

    if (!txn->readonly()) {
        // For non-readonly, don't save meta cache
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `done`

```
        if (iter->second == nullptr) {
            UnrecoverableError(fmt::format("NewTxn {} has already done bottom", txn_id));
        }
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `double`

```
    if (!is_running_) {
        // FIXME: protect the double stop, the double stop need to be fixed.
        LOG_INFO("WAL manager was stopped...");
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `drop`

```
            //            BaseTxnStore *base_txn_store = txn->GetTxnStore();
            //            // base_txn_store means the drop with ignore
  ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `drop_db_txn_store`

```
            //            if (base_txn_store != nullptr) {
            //                DropDBTxnStore *drop_db_txn_store = static_cast<DropDBTxnStor...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `dropped`

```
    std::stringstream ss;
    ss << "All dropped keys: " << std::endl;
    // Get all key-value pairs from the KV store
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `dropped_keys_`

```
                CleanupTxnStore *cleanup_txn_store = static_cast<CleanupTxnStore *>(base_txn_store);
                clean_info->dropped_keys_ = clean...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `due`

```
                // SKIP, other txn is started after this txn commit
                // Obviously, other txn after this txn commit might also conflict ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `during`

```

        // We do not update catalog cache during replay as system_cache_ is still nullptr right now.
        return;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)


## E

### `Erase`

```
    WalEntry *wal_entry = txn->GetWALEntry();
    std::vector<std::shared_ptr<EraseBaseCache>> items_to_erase;
    for (const auto &cmd : wal_entry->c...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `EraseAndCommitKV`

```
    MetaCache *meta_cache_ptr = this->storage_->meta_cache();
    Status status = meta_cache_ptr->EraseAndCommitKV(items_to_erase, txn->kv_instance_.g...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `EraseBaseCache`

```
    WalEntry *wal_entry = txn->GetWALEntry();
    std::vector<std::shared_ptr<EraseBaseCache>> items_to_erase;
    for (const auto &cmd : wal_entry->c...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `else`

```
            ckp_begin_ts_ = begin_ts;
        } else {
            LOG_WARN(fmt::format("Another checkpoint txn is started in {}, new txn: {} checkpoi...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `emplace`

```
    ++begin_txn_map_[begin_ts];
    //    begin_txns_.emplace(begin_ts, new_txn_id);

```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `emplace_back`

```
        txn_info.txn_text_ = txn_pair.second->GetTxnText();
        res.emplace_back(txn_info);
    }
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `empty`

```
    if (txn->GetTxnStore() != nullptr) {
        UnrecoverableError("Txn store isn't empty, not read-only transaction");
    }
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `end`

```
    GlobalResourceUsage::IncrObjectCount("NewTxnManager");
#endif
    NewCatalog::Init(kv_store_);
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `endif`

```
    GlobalResourceUsage::IncrObjectCount("NewTxnManager");
#endif
    NewCatalog::Init(kv_store_);
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `endl`

```
    std::stringstream ss;
    ss << "All store key and value: " << std::endl;
    ss << kv_store_->ToString();
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `ensure`

```

        // ensure notify top half orderly per commit_ts
        while (!bottom_txns_.empty()) {
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `entries_`

```
            ckp_info->checkpoint_ts_ = checkpoint_txn_store->max_commit_ts_;
            if (!checkpoint_txn_store->entries_.empty()) {
              ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `entry`

```
import :txn_state;
import :wal_entry;
import :infinity_exception;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `erase`

```
            txn_array.push_back(wait_conflict_ck_.begin()->second);
            wait_conflict_ck_.erase(wait_conflict_ck_.begin());
        } while (!...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `error`

```
            if (current_ts_ > it_ts || it_ts > prepare_commit_ts_) {
                UnrecoverableError(fmt::format("Commit ts error: {}, {}, {}", cur...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `exceeds`

```
    if (task_info_list_.size() >= DEFAULT_TASK_HISTORY_SIZE) {
        task_info_list_.pop_front(); // Remove the oldest task info if the list exceeds...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `exists`

```
            if (base_txn_store != nullptr) {
                // base_txn_store means the creation with ignore if exists
                CreateDBTxnSto...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `expected`

```

    bool expected = true;
    bool changed = is_running_.compare_exchange_strong(expected, false);
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)


## F

### `FIXME`

```
    if (!is_running_) {
        // FIXME: protect the double stop, the double stop need to be fixed.
        LOG_INFO("WAL manager was stopped...");
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Fail`

```
    if (!status.ok()) {
        UnrecoverableError(fmt::format("Fail to commit replay txn: {}", status.message()));
    }
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `For`

```

void NewTxnManager::SaveOrResetMetaCacheForReadTxn(NewTxn *txn) {

```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `false`

```
    : storage_(storage), buffer_mgr_(storage->buffer_manager()), wal_mgr_(storage->wal_manager()), kv_store_(kv_store), current_ts_(start_ts),
      p...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `find`

```
    std::unique_lock w_lock(locker_);
    auto iter = txn_map_.find(txn_id);
    if (iter == txn_map_.end()) {
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `first`

```
    }
    if (wait_conflict_ck_.begin()->first > commit_ts) {
        UnrecoverableError(fmt::format("NewTxnManager::SendToWAL wait_conflict_ck_.begin...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `first_begin_ts`

```

    TxnTimeStamp first_begin_ts = begin_txn_map_.begin()->first;
    while (!check_txn_map_.empty() && check_txn_map_.begin()->second->KVCommitTS() <...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `fixed`

```
    if (!is_running_) {
        // FIXME: protect the double stop, the double stop need to be fixed.
        LOG_INFO("WAL manager was stopped...");
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `fmt`

```
        if (ckp_begin_ts_ == UNCOMMIT_TS) {
            LOG_DEBUG(fmt::format("Checkpoint txn is started in {}", begin_ts));
            ckp_begin_ts_...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `format`

```
        if (ckp_begin_ts_ == UNCOMMIT_TS) {
            LOG_DEBUG(fmt::format("Checkpoint txn is started in {}", begin_ts));
            ckp_begin_ts_...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `found`

```
        if (iter == bottom_txns_.end()) {
            UnrecoverableError(fmt::format("NewTxn: {} not found in bottom txn", txn_id));
        }
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `from`

```
    } else {
        // For read-only NewTxn only remove txn from txn_map
        std::lock_guard guard(locker_);
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)


## G

### `Generate`

```
void NewTxnManager::CommitKVInstance(NewTxn *txn) {
    // Generate meta cache items
    txn->GetTxnStore();
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Get`

```
                                            last_commit_ts_,
                                            kv_store_->GetInstance(),
                   ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `GetAllKeyValue`

```
    ss << "Persistence Manager keys and values: " << std::endl;
    std::vector<std::pair<std::string, std::string>> all_key_values = kv_store_->GetAl...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `GetCheckCandidateTxns`

```

    std::vector<std::shared_ptr<NewTxn>> check_txns = GetCheckCandidateTxns(txn);
    LOG_DEBUG(fmt::format("CheckConflict1:: Txn {} check conflict w...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `GetCheckpointInfoList`

```

std::vector<std::shared_ptr<TxnCheckpointInfo>> NewTxnManager::GetCheckpointInfoList() const {
    std::vector<std::shared_ptr<TxnCheckpointInfo>> ck...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `GetCleanInfoList`

```

std::vector<std::shared_ptr<TxnCleanInfo>> NewTxnManager::GetCleanInfoList() const {
    std::vector<std::shared_ptr<TxnCleanInfo>> clean_info_list;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `GetCompactInfoList`

```

std::vector<std::shared_ptr<TxnCompactInfo>> NewTxnManager::GetCompactInfoList() const {
    std::vector<std::shared_ptr<TxnCompactInfo>> compact_inf...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `GetCurrentTS`

```

// TxnTimeStamp NewTxnManager::GetCurrentTS() {
//     std::lock_guard guard(locker_);
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `GetImportInfoList`

```

std::vector<std::shared_ptr<TxnImportInfo>> NewTxnManager::GetImportInfoList() const {
    std::vector<std::shared_ptr<TxnImportInfo>> import_info_li...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `GetInstance`

```
                                            last_commit_ts_,
                                            kv_store_->GetInstance(),
                   ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `GetOldestAliveTS`

```

TxnTimeStamp NewTxnManager::GetOldestAliveTS() {
    std::lock_guard guard(locker_);
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `GetOptimizeInfoList`

```

std::vector<std::shared_ptr<TxnOptimizeInfo>> NewTxnManager::GetOptimizeInfoList() const {
    std::vector<std::shared_ptr<TxnOptimizeInfo>> optimize...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `GetReadCommitTS`

```
// Prepare to commit ReadTxn
TxnTimeStamp NewTxnManager::GetReadCommitTS(NewTxn *txn) {
    std::lock_guard guard(locker_);
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `GetSystemCachePtr`

```

SystemCache *NewTxnManager::GetSystemCachePtr() const { return system_cache_.get(); }

```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `GetTaskInfoList`

```

std::vector<std::shared_ptr<BGTaskInfo>> NewTxnManager::GetTaskInfoList() const {
    std::lock_guard<std::mutex> lock(task_lock_);
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `GetTxnBottomDone`

```
            }
            if (it_txn->GetTxnBottomDone() == false) {
                break;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `GetTxnContextHistories`

```

std::vector<std::shared_ptr<TxnContext>> NewTxnManager::GetTxnContextHistoriesNoLock() const {

```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `GetTxnContextHistoriesNoLock`

```

std::vector<std::shared_ptr<TxnContext>> NewTxnManager::GetTxnContextHistoriesNoLock() const {

```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `GetTxnInfoArray`

```

std::vector<TxnInfo> NewTxnManager::GetTxnInfoArray() const {
    std::vector<TxnInfo> res;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `GetTxnInfoByID`

```

std::unique_ptr<TxnInfo> NewTxnManager::GetTxnInfoByID(TransactionID txn_id) const {
    std::unique_lock w_lock(locker_);
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `GetTxnState`

```

    if (txn->GetTxnState() == TxnState::kRollbacking) {
        this->RemoveMapElementForRollbackNoLock(txn->CommitTS(), txn);
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `GetTxnStore`

```

    if (txn->GetTxnStore() != nullptr) {
        UnrecoverableError("Txn store isn't empty, not read-only transaction");
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `GetTxnText`

```
        txn_info.txn_id_ = txn_pair.first;
        txn_info.txn_text_ = txn_pair.second->GetTxnText();
        res.emplace_back(txn_info);
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `GetTxnType`

```
    if (status.ok()) {
        TransactionType txn_type = txn->GetTxnType();
        if (txn_type == TransactionType::kNewCheckpoint or txn_type == Tr...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `GetWALEntry`

```
    // Put meta cache items with kv_instance
    WalEntry *wal_entry = txn->GetWALEntry();
    std::vector<std::shared_ptr<EraseBaseCache>> items_to_e...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `GetWriteCommitTS`

```
// Prepare to commit WriteTxn
TxnTimeStamp NewTxnManager::GetWriteCommitTS(std::shared_ptr<NewTxn> txn) {
    std::lock_guard guard(locker_);
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("NewTxnManager");
#endif
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `get`

```
        // remove and notify the wal manager condition variable
        NewTxn *txn_ptr = it->second.get();
        if (txn_ptr != nullptr) {
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;

```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `got`

```
    TxnTimeStamp this_begin_ts = this_txn->BeginTS();
    TxnTimeStamp this_commit_ts = this_txn->CommitTS(); // Already got commit ts, but without kv...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `guard`

```

    std::lock_guard guard(locker_);

```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)


## H

### `half`

```

        // ensure notify top half orderly per commit_ts
        while (!bottom_txns_.empty()) {
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `has`

```
        if (iter->second == nullptr) {
            UnrecoverableError(fmt::format("NewTxn {} has already done bottom", txn_id));
        }
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `have`

```
        if (iter->second->TxnID() != txn_id) {
            UnrecoverableError(fmt::format("NewTxn {} and {} have the same commit ts {}", iter->second-...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)


## I

### `INFINITY_DEBUG`

```
      prepare_commit_ts_(start_ts), is_running_(false) {
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("NewTxnManager");
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `ImportTxnStore`

```
            if (base_txn_store != nullptr) {
                ImportTxnStore *import_txn_store = static_cast<ImportTxnStore *>(base_txn_store);
       ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("NewTxnManager");
#endif
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Init`

```
#endif
    NewCatalog::Init(kv_store_);
}
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Invalid`

```
            default: {
                UnrecoverableError(fmt::format("Invalid transaction status: {}", TxnState2Str(txn_state)));
            }
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `IsReplay`

```

    if (txn->IsReplay()) {
        UnrecoverableError("Replay transaction can't be read-only.");
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `IsWriteTransaction`

```
void NewTxnManager::CleanupTxn(NewTxn *txn) {
    bool is_write_transaction = txn->IsWriteTransaction();
    TxnTimeStamp begin_ts = txn->BeginTS();
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `ifdef`

```
      prepare_commit_ts_(start_ts), is_running_(false) {
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("NewTxnManager");
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `ignore`

```
            if (base_txn_store != nullptr) {
                // base_txn_store means the creation with ignore if exists
                CreateDBTxnSto...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `import`

```

import :new_txn_manager;
import :new_txn;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `import_info`

```
        case TransactionType::kImport: {
            std::shared_ptr<TxnImportInfo> import_info = std::make_shared<TxnImportInfo>();
            impor...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `import_info_list`

```
    std::lock_guard<std::mutex> lock(import_info_lock_);
    if (import_info_list_.size() >= DEFAULT_TXN_HISTORY_SIZE) {
        import_info_list_.pop...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `import_info_list_`

```
    std::lock_guard<std::mutex> lock(import_info_lock_);
    if (import_info_list_.size() >= DEFAULT_TXN_HISTORY_SIZE) {
        import_info_list_.pop...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `import_info_lock_`

```
void NewTxnManager::AddImportInfo(std::shared_ptr<TxnImportInfo> import_info) {
    std::lock_guard<std::mutex> lock(import_info_lock_);
    if (impor...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `import_txn_store`

```
            if (base_txn_store != nullptr) {
                ImportTxnStore *import_txn_store = static_cast<ImportTxnStore *>(base_txn_store);
       ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `index_base_`

```
                CreateIndexTxnStore *txn_store = static_cast<CreateIndexTxnStore *>(base_txn_store);
                system_cache_->AddNewIndexCache(t...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `index_cmd`

```
                }
                for (const auto &index_cmd : txn_store->index_cmds_) {
                    system_cache_->AddNewIndexCache(txn_store...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `index_cmds_`

```
                }
                for (const auto &index_cmd : txn_store->index_cmds_) {
                    system_cache_->AddNewIndexCache(txn_store...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `index_id_`

```
                for (const auto &index_cmd : txn_store->index_cmds_) {
                    system_cache_->AddNewIndexCache(txn_store->db_id_, txn_stor...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `index_name_`

```
                CreateIndexTxnStore *txn_store = static_cast<CreateIndexTxnStore *>(base_txn_store);
                system_cache_->AddNewIndexCache(t...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:new_txn_manager.impl;

```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `infinity_context`

```
import :defer_op;
import :infinity_context;
import :bg_task;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:new_txn_manager.impl;

```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `infinity_exception`

```
import :wal_entry;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `info`

```
import :meta_cache;
import :txn_info;

```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `insert`

```

    // Check if current txn is started before any write-able txn. If no, the meta should be inserted into cache. Otherwise, the read meta could be
  ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `inserted`

```

    // Check if current txn is started before any write-able txn. If no, the meta should be inserted into cache. Otherwise, the read meta could be
  ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `instance`

```

    // Create txn instance
    auto new_txn = std::make_shared<NewTxn>(this,
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `into`

```

    // Check if current txn is started before any write-able txn. If no, the meta should be inserted into cache. Otherwise, the read meta could be
  ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `inversion`

```

    // Update catalog cache outside of locker_ to avoid lock-order-inversion
    for (auto &it_txn : txns_to_update) {
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `is_rollback`

```
            TxnState other_txn_state = other_txn->GetTxnState();
            bool is_rollback = (other_txn_state == TxnState::kRollbacking) || (other_...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `is_running_`

```
    : storage_(storage), buffer_mgr_(storage->buffer_manager()), wal_mgr_(storage->wal_manager()), kv_store_(kv_store), current_ts_(start_ts),
      p...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `is_write_transaction`

```
void NewTxnManager::CleanupTxn(NewTxn *txn) {
    bool is_write_transaction = txn->IsWriteTransaction();
    TxnTimeStamp begin_ts = txn->BeginTS();
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `isn`

```
    if (txn->GetTxnStore() != nullptr) {
        UnrecoverableError("Txn store isn't empty, not read-only transaction");
    }
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `it_ts`

```
    : storage_(storage), buffer_mgr_(storage->buffer_manager()), wal_mgr_(storage->wal_manager()), kv_store_(kv_store), current_ts_(start_ts),
      p...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `it_txn`

```
            TxnTimeStamp it_ts = iter->first;
            std::shared_ptr<NewTxn> it_txn = iter->second;
            if (current_ts_ > it_ts || it_ts ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `items`

```

    // For read-only txn check if previous txn is writable txn. If so, remove the items to cache.
    std::vector<std::shared_ptr<NewTxn>> check_txns...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `items_to_erase`

```
    WalEntry *wal_entry = txn->GetWALEntry();
    std::vector<std::shared_ptr<EraseBaseCache>> items_to_erase;
    for (const auto &cmd : wal_entry->c...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `items_to_erase_part`

```
    for (const auto &cmd : wal_entry->cmds_) {
        std::vector<std::shared_ptr<EraseBaseCache>> items_to_erase_part = cmd->ToCachedMeta(commit_ts)...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `iter`

```
    std::unique_lock w_lock(locker_);
    auto iter = txn_map_.find(txn_id);
    if (iter == txn_map_.end()) {
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `KVCommitTS`

```
    }
    txn->SetTxnKVCommitTS(kv_commit_ts);
}
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `KVStore`

```

NewTxnManager::NewTxnManager(Storage *storage, KVStore *kv_store, TxnTimeStamp start_ts)
    : storage_(storage), buffer_mgr_(storage->buffer_manager...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Key`

```

void NewTxnManager::PrintAllKeyValue() const {
    std::stringstream ss;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `KeyValueNum`

```

size_t NewTxnManager::KeyValueNum() const { return kv_store_->KeyValueNum(); }

```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `key`

```
    std::stringstream ss;
    ss << "All store key and value: " << std::endl;
    ss << kv_store_->ToString();
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `keys`

```
    std::stringstream ss;
    ss << "Persistence Manager keys and values: " << std::endl;
    std::vector<std::pair<std::string, std::string>> all_key...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `kv_commit`

```
                                            begin_ts,
                                            last_kv_commit_ts_,
                                ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `kv_commit_ts`

```
                                            begin_ts,
                                            last_kv_commit_ts_,
                                ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `kv_instance`

```
    TxnTimeStamp commit_ts = txn->CommitTS();
    // Put meta cache items with kv_instance
    WalEntry *wal_entry = txn->GetWALEntry();
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `kv_instance_`

```
    MetaCache *meta_cache_ptr = this->storage_->meta_cache();
    Status status = meta_cache_ptr->EraseAndCommitKV(items_to_erase, txn->kv_instance_.g...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `kv_store`

```
import :bg_task;
import :kv_store;
import :new_catalog;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `kv_store_`

```
NewTxnManager::NewTxnManager(Storage *storage, KVStore *kv_store, TxnTimeStamp start_ts)
    : storage_(storage), buffer_mgr_(storage->buffer_manager(...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `LOG_DEBUG`

```
        if (ckp_begin_ts_ == UNCOMMIT_TS) {
            LOG_DEBUG(fmt::format("Checkpoint txn is started in {}", begin_ts));
            ckp_begin_ts_...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `LOG_FLUSH`

```
    }
    LOG_FLUSH();
}
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `LOG_INFO`

```
    is_running_.store(true, std::memory_order::relaxed);
    LOG_INFO("NewTxnManager is started.");
}
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `LOG_TRACE`

```
    while (!check_txn_map_.empty() && check_txn_map_.begin()->second->KVCommitTS() < first_begin_ts) {
        LOG_TRACE(fmt::format("Pop check txn, i...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `LOG_WARN`

```
        } else {
            LOG_WARN(fmt::format("Another checkpoint txn is started in {}, new txn: {} checkpoint start at {} will do nothing, not st...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `LastSystemCommitTS`

```
    TxnTimeStamp this_last_system_kv_commit_ts = this_txn->LastSystemKVCommitTS();
    TxnTimeStamp this_last_system_commit_ts = this_txn->LastSystemC...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `LastSystemKVCommitTS`

```
    TransactionID this_txn_id = this_txn->TxnID();
    TxnTimeStamp this_last_system_kv_commit_ts = this_txn->LastSystemKVCommitTS();
    TxnTimeStamp...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `last_commit_ts`

```
                                            last_kv_commit_ts_,
                                            last_commit_ts_,
                         ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `last_commit_ts_`

```
                                            last_kv_commit_ts_,
                                            last_commit_ts_,
                         ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `last_kv_commit`

```
                                            begin_ts,
                                            last_kv_commit_ts_,
                                ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `last_kv_commit_ts_`

```
                                            begin_ts,
                                            last_kv_commit_ts_,
                                ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `list`

```
    std::lock_guard<std::mutex> lock(task_lock_);
    if (task_info_list_.size() >= DEFAULT_TASK_HISTORY_SIZE) {
        task_info_list_.pop_front(); ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `load`

```
    // Check if the is_running_ is true
    if (is_running_.load() == false) {
        UnrecoverableError("NewTxnManager is not running, cannot create...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `lock`

```
    LOG_INFO("NewTxn manager is stopping...");
    std::unique_lock<std::mutex> w_locker(locker_);
    auto it = txn_map_.begin();
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `lock_guard`

```

    std::lock_guard guard(locker_);

```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `locker_`

```
    LOG_INFO("NewTxn manager is stopping...");
    std::unique_lock<std::mutex> w_locker(locker_);
    auto it = txn_map_.begin();
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;
import :buffer_manager;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `looking`

```
    for (const auto &[key, value] : all_key_values) {
        // Check if the key is a PM key by looking for "pm|" prefix
        if (key.find("pm|") ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)


## M

### `Manager`

```

NewTxnManager::NewTxnManager(Storage *storage, KVStore *kv_store, TxnTimeStamp start_ts)
    : storage_(storage), buffer_mgr_(storage->buffer_manager...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `MetaCache`

```

void NewTxnManager::SaveOrResetMetaCacheForReadTxn(NewTxn *txn) {

```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `make_shared`

```
void NewTxnManager::Start() {
    txn_allocator_ = std::make_shared<TxnAllocator>(storage_);
    txn_allocator_->Start();
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `make_unique`

```
    }
    return std::make_unique<TxnInfo>(iter->first, iter->second->GetTxnText());
}
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `manager`

```

module infinity_core:new_txn_manager.impl;

```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `map`

```
    std::unique_lock<std::mutex> w_locker(locker_);
    auto it = txn_map_.begin();
    while (it != txn_map_.end()) {
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `max_commit_ts_`

```
            ckp_info->auto_flush_ = checkpoint_txn_store->auto_check_point_;
            ckp_info->checkpoint_ts_ = checkpoint_txn_store->max_commit_t...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `means`

```
            if (base_txn_store != nullptr) {
                // base_txn_store means the creation with ignore if exists
                CreateDBTxnSto...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `memory_order`

```

    is_running_.store(true, std::memory_order::relaxed);
    LOG_INFO("NewTxnManager is started.");
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `message`

```
    if (!status.ok()) {
        UnrecoverableError(fmt::format("Fail to commit replay txn: {}", status.message()));
    }
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `meta`

```
import :base_txn_store;
import :meta_cache;
import :txn_info;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `meta_cache`

```
import :base_txn_store;
import :meta_cache;
import :txn_info;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `meta_cache_ptr`

```

    MetaCache *meta_cache_ptr = this->storage_->meta_cache();
    Status status = meta_cache_ptr->EraseAndCommitKV(items_to_erase, txn->kv_instance_....
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `metas_`

```
                clean_info->dropped_keys_ = cleanup_txn_store->dropped_keys_;
                clean_info->metas_ = cleanup_txn_store->metas_;
        ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `might`

```
                // SKIP, other txn is started after this txn commit
                // Obviously, other txn after this txn commit might also conflict ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `module`

```

module infinity_core:new_txn_manager.impl;

```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `move`

```
    while (it != txn_map_.end()) {
        // remove and notify the wal manager condition variable
        NewTxn *txn_ptr = it->second.get();
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `must`

```
                    //                              t3 begin (begin_ts 511) (last_kv_commit 511)
                    // t2 must begin after t1 kv comm...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `mutex`

```
    LOG_INFO("NewTxn manager is stopping...");
    std::unique_lock<std::mutex> w_locker(locker_);
    auto it = txn_map_.begin();
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)


## N

### `NeedToAllocate`

```
    bottom_txns_.emplace(commit_ts, txn);
    if (txn->NeedToAllocate()) {
        // LOG_INFO(fmt::format("allocate map add: {}, ts: {}", txn->TxnID(...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `NewCatalog`

```
#endif
    NewCatalog::Init(kv_store_);
}
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `NewRecoveryTxn`

```
    // Create txn instance
    std::unique_ptr<NewTxn> recovery_txn = NewTxn::NewRecoveryTxn(this, begin_ts, commit_ts);
    return recovery_txn;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `NewReplayTxn`

```
    // Create txn instance
    std::unique_ptr<NewTxn> replay_txn = NewTxn::NewReplayTxn(this, txn_id, begin_ts, commit_ts, kv_store_->GetInstance());...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `NewTxn`

```

NewTxnManager::NewTxnManager(Storage *storage, KVStore *kv_store, TxnTimeStamp start_ts)
    : storage_(storage), buffer_mgr_(storage->buffer_manager...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `NewTxnManager`

```

NewTxnManager::NewTxnManager(Storage *storage, KVStore *kv_store, TxnTimeStamp start_ts)
    : storage_(storage), buffer_mgr_(storage->buffer_manager...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `NotifyTopHalf`

```
        UpdateCatalogCache(it_txn.get());
        it_txn->NotifyTopHalf();
    }
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `need`

```
    if (!is_running_) {
        // FIXME: protect the double stop, the double stop need to be fixed.
        LOG_INFO("WAL manager was stopped...");
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `new`

```

module infinity_core:new_txn_manager.impl;

```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `new_begin_ts`

```
    TxnTimeStamp old_begin_ts = txn->BeginTS();
    TxnTimeStamp new_begin_ts = current_ts_ + 1;
    if (new_begin_ts == old_begin_ts) {
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `new_catalog`

```
import :kv_store;
import :new_catalog;
import :txn_allocator;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `new_chunk_id_`

```
                    optimize_info->deprecated_chunk_ids_ = optimize_index_entry.deprecate_chunks_;
                    optimize_info->new_chunk_id_ = ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `new_chunk_infos_`

```
                    optimize_info->deprecated_chunk_ids_ = optimize_index_entry.deprecate_chunks_;
                    optimize_info->new_chunk_id_ = ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `new_segment_id_`

```
                compact_info->deprecated_segment_ids_ = compact_txn_store->deprecated_segment_ids_;
                compact_info->new_segment_id_ = co...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `new_system_ts`

```

void NewTxnManager::SetNewSystemTS(TxnTimeStamp new_system_ts) {
    std::lock_guard guard(locker_);
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `new_txn`

```

module infinity_core:new_txn_manager.impl;

```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `new_txn_id`

```
    // Assign a new txn id
    u64 new_txn_id = ++current_transaction_id_;

```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `new_txn_manager`

```

module infinity_core:new_txn_manager.impl;

```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `non`

```
    if (!txn->readonly()) {
        // For non-readonly, don't save meta cache
        return;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `nothing`

```
        } else {
            LOG_WARN(fmt::format("Another checkpoint txn is started in {}, new txn: {} checkpoint start at {} will do nothing, not st...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `notify`

```
    while (it != txn_map_.end()) {
        // remove and notify the wal manager condition variable
        NewTxn *txn_ptr = it->second.get();
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `now`

```

        // We do not update catalog cache during replay as system_cache_ is still nullptr right now.
        return;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `null`

```
        NewTxn *txn_ptr = it->second.get();
        if (txn_ptr != nullptr) {
            txn_ptr->CancelCommitBottom();
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `nullptr`

```
        NewTxn *txn_ptr = it->second.get();
        if (txn_ptr != nullptr) {
            txn_ptr->CancelCommitBottom();
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)


## O

### `Obviously`

```
                // SKIP, other txn is started after this txn commit
                // Obviously, other txn after this txn commit might also conflict ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `OptimizeIndexTxnStore`

```
            } else {
                OptimizeIndexTxnStore *optimize_index_store = static_cast<OptimizeIndexTxnStore *>(base_txn_store);
             ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Otherwise`

```

    // Check if current txn is started before any write-able txn. If no, the meta should be inserted into cache. Otherwise, the read meta could be
  ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `old_begin_ts`

```
    std::lock_guard guard(locker_);
    TxnTimeStamp old_begin_ts = txn->BeginTS();
    TxnTimeStamp new_begin_ts = current_ts_ + 1;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `old_it`

```

    auto old_it = begin_txn_map_.find(old_begin_ts);
    if (old_it == begin_txn_map_.end()) {
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `oldest`

```
    if (task_info_list_.size() >= DEFAULT_TASK_HISTORY_SIZE) {
        task_info_list_.pop_front(); // Remove the oldest task info if the list exceeds...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `ongoing_txn_pair`

```

    for (const auto &ongoing_txn_pair : txn_map_) {
        txn_context_histories.push_back(ongoing_txn_pair.second->txn_context());
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `only`

```
    if (txn->GetTxnStore() != nullptr) {
        UnrecoverableError("Txn store isn't empty, not read-only transaction");
    }
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `optimize_index_entry`

```
                OptimizeIndexTxnStore *optimize_index_store = static_cast<OptimizeIndexTxnStore *>(base_txn_store);
                for (const auto &o...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `optimize_index_store`

```
            } else {
                OptimizeIndexTxnStore *optimize_index_store = static_cast<OptimizeIndexTxnStore *>(base_txn_store);
             ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `optimize_info`

```
            if (base_txn_store == nullptr) {
                std::shared_ptr<TxnOptimizeInfo> optimize_info = std::make_shared<TxnOptimizeInfo>();
   ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `optimize_info_list`

```
    std::lock_guard<std::mutex> lock(optimize_info_lock_);
    if (optimize_info_list_.size() >= DEFAULT_TXN_HISTORY_SIZE) {
        optimize_info_lis...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `optimize_info_list_`

```
    std::lock_guard<std::mutex> lock(optimize_info_lock_);
    if (optimize_info_list_.size() >= DEFAULT_TXN_HISTORY_SIZE) {
        optimize_info_lis...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `optimize_info_lock_`

```
void NewTxnManager::AddOptimizeInfo(std::shared_ptr<TxnOptimizeInfo> optimize_info) {
    std::lock_guard<std::mutex> lock(optimize_info_lock_);
    i...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `order`

```

    is_running_.store(true, std::memory_order::relaxed);
    LOG_INFO("NewTxnManager is started.");
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `orderly`

```

        // ensure notify top half orderly per commit_ts
        while (!bottom_txns_.empty()) {
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `other`

```
        } else {
            LOG_WARN(fmt::format("Another checkpoint txn is started in {}, new txn: {} checkpoint start at {} will do nothing, not st...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `other_begin_ts`

```
            TxnTimeStamp other_commit_ts = other_txn->CommitTS();
            TxnTimeStamp other_begin_ts = other_txn->BeginTS();
            TxnState...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `other_commit_ts`

```
            TxnTimeStamp other_kv_commit_ts = other_txn->KVCommitTS();
            TxnTimeStamp other_commit_ts = other_txn->CommitTS();
            T...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `other_kv_commit_ts`

```
            }
            TxnTimeStamp other_kv_commit_ts = other_txn->KVCommitTS();
            TxnTimeStamp other_commit_ts = other_txn->CommitTS();
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `other_txn`

```
        res.reserve(check_txn_map_.size());
        for (const auto &other_txn_pair : check_txn_map_) {
            const std::shared_ptr<NewTxn> &oth...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `other_txn_pair`

```
        res.reserve(check_txn_map_.size());
        for (const auto &other_txn_pair : check_txn_map_) {
            const std::shared_ptr<NewTxn> &oth...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `other_txn_state`

```
            TxnTimeStamp other_begin_ts = other_txn->BeginTS();
            TxnState other_txn_state = other_txn->GetTxnState();
            bool is_r...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `outside`

```

    // Update catalog cache outside of locker_ to avoid lock-order-inversion
    for (auto &it_txn : txns_to_update) {
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)


## P

### `Persistence`

```
    std::stringstream ss;
    ss << "Persistence Manager keys and values: " << std::endl;
    std::vector<std::pair<std::string, std::string>> all_key...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Pop`

```
    while (!check_txn_map_.empty() && check_txn_map_.begin()->second->KVCommitTS() < first_begin_ts) {
        LOG_TRACE(fmt::format("Pop check txn, i...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Prepare`

```

// Prepare to commit ReadTxn
TxnTimeStamp NewTxnManager::GetReadCommitTS(NewTxn *txn) {
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `PrintAllDroppedKeys`

```

void NewTxnManager::PrintAllDroppedKeys() const {
    std::stringstream ss;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `PrintAllKeyValue`

```

void NewTxnManager::PrintAllKeyValue() const {
    std::stringstream ss;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `PrintPMKeyValue`

```

void NewTxnManager::PrintPMKeyValue() const {
    std::stringstream ss;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Put`

```
    TxnTimeStamp commit_ts = txn->CommitTS();
    // Put meta cache items with kv_instance
    WalEntry *wal_entry = txn->GetWALEntry();
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `pair`

```

    for (const auto &txn_pair : txn_map_) {
        TxnInfo txn_info;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `pairs`

```
    ss << "All dropped keys: " << std::endl;
    // Get all key-value pairs from the KV store
    std::vector<std::pair<std::string, std::string>> all...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `per`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `pop_front`

```
            if (txn_context_histories_.size() >= DEFAULT_TXN_HISTORY_SIZE) {
                txn_context_histories_.pop_front();
            }
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `prefix`

```
    for (const auto &[key, value] : all_key_values) {
        // Check if the key is a PM key by looking for "pm|" prefix
        if (key.find("pm|") ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `prepare_commit_ts_`

```
    : storage_(storage), buffer_mgr_(storage->buffer_manager()), wal_mgr_(storage->wal_manager()), kv_store_(kv_store), current_ts_(start_ts),
      p...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `previous`

```

    // For read-only txn check if previous txn is writable txn. If so, remove the items to cache.
    std::vector<std::shared_ptr<NewTxn>> check_txns...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `protect`

```
    if (!is_running_) {
        // FIXME: protect the double stop, the double stop need to be fixed.
        LOG_INFO("WAL manager was stopped...");
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `push_back`

```
        do {
            txn_array.push_back(wait_conflict_ck_.begin()->second);
            wait_conflict_ck_.erase(wait_conflict_ck_.begin());
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `put`

```
    if (is_running_.load() == false) {
        UnrecoverableError("NewTxnManager is not running, cannot put wal entry");
    }
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)


## R

### `Read`

```

// Prepare to commit ReadTxn
TxnTimeStamp NewTxnManager::GetReadCommitTS(NewTxn *txn) {
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `ReadTxn`

```

// Prepare to commit ReadTxn
TxnTimeStamp NewTxnManager::GetReadCommitTS(NewTxn *txn) {
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Record`

```

    // Record the start ts of the txn
    TxnTimeStamp begin_ts = current_ts_ + 1;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Remove`

```
    if (txn->GetTxnState() == TxnState::kRollbacking) {
        this->RemoveMapElementForRollbackNoLock(txn->CommitTS(), txn);
    } else {
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `RemoveMapElementForRollbackNoLock`

```
    if (txn->GetTxnState() == TxnState::kRollbacking) {
        this->RemoveMapElementForRollbackNoLock(txn->CommitTS(), txn);
    } else {
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Replay`

```

std::unique_ptr<NewTxn> NewTxnManager::BeginReplayTxn(const std::shared_ptr<WalEntry> &wal_entry) {
    // Check if the is_running_ is true
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Reset`

```

void NewTxnManager::SaveOrResetMetaCacheForReadTxn(NewTxn *txn) {

```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `ResetMetaCacheAndCacheInfo`

```
            LOG_DEBUG(fmt::format("Reset meta cache and cache info for read txn {}", txn->TxnID()));
            txn->ResetMetaCacheAndCacheInfo();
  ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `RestoreDatabaseTxnStore`

```
            if (base_txn_store != nullptr) {
                RestoreDatabaseTxnStore *txn_store = static_cast<RestoreDatabaseTxnStore *>(base_txn_stor...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `RestoreTableTxnStore`

```
            if (base_txn_store != nullptr) {
                RestoreTableTxnStore *txn_store = static_cast<RestoreTableTxnStore *>(base_txn_store);
  ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `RollBackTxn`

```

Status NewTxnManager::RollBackTxn(NewTxn *txn) {
    Status status = txn->Rollback();
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Rollback`

```

    if (txn->GetTxnState() == TxnState::kRollbacking) {
        this->RemoveMapElementForRollbackNoLock(txn->CommitTS(), txn);
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `read`

```
    if (!changed) {
        LOG_INFO("NewTxnManager::Stop already stopped");
        return;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `readonly`

```

    if (!txn->readonly()) {
        // For non-readonly, don't save meta cache
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `reason`

```

bool NewTxnManager::CheckConflict1(NewTxn *txn, std::string &conflict_reason, bool &retry_query) {

```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `recovery_txn`

```
    // Create txn instance
    std::unique_ptr<NewTxn> recovery_txn = NewTxn::NewRecoveryTxn(this, begin_ts, commit_ts);
    return recovery_txn;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)


## S

### `SKIP`

```
            if (this_txn_id == other_txn->TxnID()) {
                // Same txn, SKIP
                continue;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Same`

```
            if (this_txn_id == other_txn->TxnID()) {
                // Same txn, SKIP
                continue;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Save`

```

void NewTxnManager::SaveOrResetMetaCacheForReadTxn(NewTxn *txn) {

```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `SaveMetaCacheAndCacheInfo`

```
        LOG_DEBUG(fmt::format("Save meta cache and cache info for read txn {}", txn->TxnID()));
        txn->SaveMetaCacheAndCacheInfo();
    }
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `SaveOrResetMetaCacheForReadTxn`

```

void NewTxnManager::SaveOrResetMetaCacheForReadTxn(NewTxn *txn) {

```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `SendToWAL`

```

void NewTxnManager::SendToWAL(NewTxn *txn) {
    // Check if the is_running_ is true
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `SetBeginTS`

```
    }
    txn->SetBeginTS(new_begin_ts);
    ++begin_txn_map_[new_begin_ts];
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `SetCurrentTransactionID`

```

void NewTxnManager::SetCurrentTransactionID(TransactionID current_transaction_id) {
    std::lock_guard guard(locker_);
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `SetNewSystemTS`

```

void NewTxnManager::SetNewSystemTS(TxnTimeStamp new_system_ts) {
    std::lock_guard guard(locker_);
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `SetSystemCache`

```

void NewTxnManager::SetSystemCache(std::unique_ptr<SystemCache> system_cache) {
    system_cache_ = std::move(system_cache);
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `SetTxnBottomDone`

```
    if (txn->IsReplay()) {
        txn->SetTxnBottomDone();

```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `SetTxnKVCommitTS`

```
    }
    txn->SetTxnKVCommitTS(kv_commit_ts);
}
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `SetTxnRead`

```
    TxnTimeStamp commit_ts = current_ts_ + 1;
    txn->SetTxnRead();
    return commit_ts;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `SetTxnWrite`

```
    }
    txn->SetTxnWrite();
    return commit_ts;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Start`

```

void NewTxnManager::Start() {
    txn_allocator_ = std::make_shared<TxnAllocator>(storage_);
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Status`

```

Status NewTxnManager::CommitTxn(NewTxn *txn, TxnTimeStamp *commit_ts_ptr) {

```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Stop`

```

void NewTxnManager::Stop() {
    if (!is_running_) {
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Storage`

```

NewTxnManager::NewTxnManager(Storage *storage, KVStore *kv_store, TxnTimeStamp start_ts)
    : storage_(storage), buffer_mgr_(storage->buffer_manager...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Submit`

```
        } while (!wait_conflict_ck_.empty() && wait_conflict_ck_.begin()->second != nullptr);
        wal_mgr_->SubmitTxn(txn_array);
    }
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `SubmitForAllocation`

```

void NewTxnManager::SubmitForAllocation(std::shared_ptr<TxnAllocatorTask> txn_allocator_task) {
    // Check if the is_running_ is true
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `SubmitTxn`

```
        } while (!wait_conflict_ck_.empty() && wait_conflict_ck_.begin()->second != nullptr);
        wal_mgr_->SubmitTxn(txn_array);
    }
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Suspended`

```
    //        if (pair.second == nullptr) {
    //            LOG_INFO(fmt::format("Suspended null task: commit_ts: {}", pair.first));
    //        }...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `SystemCache`

```

void NewTxnManager::SetSystemCache(std::unique_ptr<SystemCache> system_cache) {
    system_cache_ = std::move(system_cache);
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)


## T

### `This`

```
            const std::shared_ptr<NewTxn> &other_txn = other_txn_pair.second;
            //            LOG_TRACE(fmt::format("This txn: {}, check txn...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `ToCachedMeta`

```
    for (const auto &cmd : wal_entry->cmds_) {
        std::vector<std::shared_ptr<EraseBaseCache>> items_to_erase_part = cmd->ToCachedMeta(commit_ts)...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `ToString`

```
    ss << "All store key and value: " << std::endl;
    ss << kv_store_->ToString();
    LOG_INFO(ss.str());
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `TransactionID`

```

std::unique_ptr<TxnInfo> NewTxnManager::GetTxnInfoByID(TransactionID txn_id) const {
    std::unique_lock w_lock(locker_);
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `TransactionType`

```

std::shared_ptr<NewTxn> NewTxnManager::BeginTxnShared(std::unique_ptr<std::string> txn_text, TransactionType txn_type) {
    // Check if the is_runni...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Txn`

```

NewTxnManager::NewTxnManager(Storage *storage, KVStore *kv_store, TxnTimeStamp start_ts)
    : storage_(storage), buffer_mgr_(storage->buffer_manager...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `TxnAllocator`

```
void NewTxnManager::Start() {
    txn_allocator_ = std::make_shared<TxnAllocator>(storage_);
    txn_allocator_->Start();
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `TxnAllocatorTask`

```

void NewTxnManager::SubmitForAllocation(std::shared_ptr<TxnAllocatorTask> txn_allocator_task) {
    // Check if the is_running_ is true
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `TxnCheckpointInfo`

```
        case TransactionType::kNewCheckpoint: {
            std::shared_ptr<TxnCheckpointInfo> ckp_info = std::make_shared<TxnCheckpointInfo>();
     ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `TxnCleanInfo`

```
        case TransactionType::kCleanup: {
            std::shared_ptr<TxnCleanInfo> clean_info = std::make_shared<TxnCleanInfo>();
            clean_i...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `TxnCompactInfo`

```
        case TransactionType::kCompact: {
            std::shared_ptr<TxnCompactInfo> compact_info = std::make_shared<TxnCompactInfo>();
            c...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `TxnContext`

```

std::vector<std::shared_ptr<TxnContext>> NewTxnManager::GetTxnContextHistoriesNoLock() const {

```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `TxnID`

```
    if (txn->NeedToAllocate()) {
        // LOG_INFO(fmt::format("allocate map add: {}, ts: {}", txn->TxnID(), commit_ts));
        allocator_map_.emp...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `TxnImportInfo`

```
        case TransactionType::kImport: {
            std::shared_ptr<TxnImportInfo> import_info = std::make_shared<TxnImportInfo>();
            impor...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `TxnInfo`

```

std::vector<TxnInfo> NewTxnManager::GetTxnInfoArray() const {
    std::vector<TxnInfo> res;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `TxnOptimizeInfo`

```
            if (base_txn_store == nullptr) {
                std::shared_ptr<TxnOptimizeInfo> optimize_info = std::make_shared<TxnOptimizeInfo>();
   ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `TxnState`

```

    if (txn->GetTxnState() == TxnState::kRollbacking) {
        this->RemoveMapElementForRollbackNoLock(txn->CommitTS(), txn);
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `TxnState2Str`

```
            default: {
                UnrecoverableError(fmt::format("Invalid transaction status: {}", TxnState2Str(txn_state)));
            }
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `TxnTimeStamp`

```

NewTxnManager::NewTxnManager(Storage *storage, KVStore *kv_store, TxnTimeStamp start_ts)
    : storage_(storage), buffer_mgr_(storage->buffer_manager...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)


## U

### `UNCOMMIT_TS`

```
    if (txn_type == TransactionType::kNewCheckpoint) {
        if (ckp_begin_ts_ == UNCOMMIT_TS) {
            LOG_DEBUG(fmt::format("Checkpoint txn i...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (is_running_.load() == false) {
        UnrecoverableError("NewTxnManager is not running, cannot create txn");
    }
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Update`

```

    // Update catalog cache outside of locker_ to avoid lock-order-inversion
    for (auto &it_txn : txns_to_update) {
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `UpdateCatalogCache`

```
    for (auto &it_txn : txns_to_update) {
        UpdateCatalogCache(it_txn.get());
        it_txn->NotifyTopHalf();
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `UpdateKVInstance`

```

    txn->UpdateKVInstance(kv_store_->GetInstance());
}
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `UpdateTxnBeginTSAndKVInstance`

```

void NewTxnManager::UpdateTxnBeginTSAndKVInstance(NewTxn *txn) {
    std::lock_guard guard(locker_);
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)


## W

### `WAL`

```
        // FIXME: protect the double stop, the double stop need to be fixed.
        LOG_INFO("WAL manager was stopped...");
        return;
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `WalEntry`

```

std::unique_ptr<NewTxn> NewTxnManager::BeginReplayTxn(const std::shared_ptr<WalEntry> &wal_entry) {
    // Check if the is_running_ is true
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Will`

```
    prepare_commit_ts_ = current_ts_ + 2;
    TxnTimeStamp commit_ts = current_ts_ + 2; // Will not be used
    TxnTimeStamp begin_ts = current_ts_ + ...
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `Writable`

```
        } else {
            // Writable Txn
            LOG_DEBUG(fmt::format("Reset meta cache and cache info for read txn {}", txn->TxnID()));
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)

### `WriteTxn`

```

// Prepare to commit WriteTxn
TxnTimeStamp NewTxnManager::GetWriteCommitTS(std::shared_ptr<NewTxn> txn) {
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_txn_manager_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
