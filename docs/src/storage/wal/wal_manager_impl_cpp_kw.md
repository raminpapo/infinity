# Keywords Index: wal_manager_impl.cpp

**Source:** `src/storage/wal/wal_manager_impl.cpp`
**Total Keywords:** 500

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `Attention`

```

 *  phase 1(⬅️): - find the checkpoint entry in the wal.log file. ( Attention: From back to front find the first checkpoint entry)
 *           - get...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `act_size`

```
        log_entry->WriteAdv(ptr);
        i32 act_size = ptr - buf_ptr->data();
        if (exp_size != act_size) {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `active`

```
    {
        auto [active_wal_info, wal_infos] = WalFile::ParseWalFilenames(wal_dir_);
        if (!wal_infos.empty()) {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `active_wal_info`

```
    {
        auto [active_wal_info, wal_infos] = WalFile::ParseWalFilenames(wal_dir_);
        if (!wal_infos.empty()) {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `actual`

```
        if (exp_size != act_size) {
            UnrecoverableError(fmt::format("WalManager::Flush WalEntry estimated size {} differ with the actual on...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `admin_statement`

```
import extra_ddl_info;
import admin_statement;
import global_resource_usage;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `all`

```

    // pop all the entries in the queue. and notify the condition variable.
    new_wait_flush_.Enqueue(nullptr);
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `always`

```
            case StorageMode::kWritable: {
                // once wal is not empty, a checkpoint should always be found in leader or standalone mode....
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `app`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `auto`

```
    {
        auto [temp_wal_info, wal_infos] = WalFile::ParseWalFilenames(wal_dir_);
        if (wal_infos.size() > 1) {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `Begin`

```

    LOG_TRACE("Begin to stop txn manager.");
    // Notify txn manager to stop.
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `BeginReplayTxn`

```

        std::unique_ptr<NewTxn> replay_txn = txn_mgr->BeginReplayTxn(replay_entry);
        for (const auto &cmd : replay_entry->cmds_) {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `BeginTS`

```
                LOG_INFO(fmt::format("Checkpoint begin at {}, cur txn commit_ts: {}, txn_id: {}, swap to new wal file",
                              ...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `BottomExecutor`

```

    bottom_executor_ = std::make_unique<BottomExecutor>();
    bottom_executor_->Start(storage_->config()->BottomExecutorWorker());
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `BottomExecutorWorker`

```
    bottom_executor_ = std::make_unique<BottomExecutor>();
    bottom_executor_->Start(storage_->config()->BottomExecutorWorker());
    LOG_INFO("WAL ...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `back`

```
import :bg_task;
import :background_process;
import :infinity_exception;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `background_process`

```
import :bg_task;
import :background_process;
import :infinity_exception;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `bad`

```
            if (wal_entry.get() == nullptr) {
                UnrecoverableError("Found unexpected bad wal entry");
            }
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `base_table_ref`

```
import :index_base;
import :base_table_ref;
import :cluster_manager;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `batch`

```

// Flush is scheduled regularly. It collects a batch of transactions, sync
// wal and do parallel committing. Each sync cost ~1s. Each checkpoint cos...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `because`

```
    std::scoped_lock lock(mutex2_);
    if (commit_ts <= max_commit_ts_ || wal_size < wal_size_ /*equal when replay because both are 0*/) {
        //...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `been`

```

    TxnTimeStamp max_checkpoint_ts = 0; // the max commit ts that has been checkpointed
    std::vector<std::shared_ptr<WalEntry>> log_entries;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `begin`

```
        if (wal_infos.size() > 1) {
            std::sort(wal_infos.begin(), wal_infos.end(), [](const WalFileInfo &a, const WalFileInfo &b) {
       ...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `bg_task`

```
import :status;
import :bg_task;
import :background_process;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `binary`

```
    // TODO: recovery from wal checkpoint
    ofs_ = std::ofstream(wal_path_, std::ios::app | std::ios::binary);
    if (!ofs_.is_open()) {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `block_index`

```
import :wal_entry;
import :block_index;
import :bottom_executor;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `bool`

```
    LOG_INFO("WAL manager is starting...");
    bool expected = false;
    bool changed = running_.compare_exchange_strong(expected, true);
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `both`

```
    std::scoped_lock lock(mutex2_);
    if (commit_ts <= max_commit_ts_ || wal_size < wal_size_ /*equal when replay because both are 0*/) {
        //...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `bottom`

```
import :block_index;
import :bottom_executor;
import :config;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `bottom_executor`

```
import :block_index;
import :bottom_executor;
import :config;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `bottom_executor_`

```

    bottom_executor_ = std::make_unique<BottomExecutor>();
    bottom_executor_->Start(storage_->config()->BottomExecutorWorker());
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `branch`

```
            default: {
                UnrecoverableError("Unreachable branch");
            }
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `break`

```
                catalog_dir = std::filesystem::path(fmt::format("{}/{}", catalog_path, checkpoint_cmd->catalog_name_)).parent_path().string();
       ...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `brief`

```
/**
 * @brief Swap the wal file to a new one.
 * We will swap a new wal file when the current wal file is too large.
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `buf`

```
        // Serialize the log entry
        std::shared_ptr<std::string> buf_ptr = std::make_shared<std::string>();
        buf_ptr->resize(exp_size);
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `buf_ptr`

```
        // Serialize the log entry
        std::shared_ptr<std::string> buf_ptr = std::make_shared<std::string>();
        buf_ptr->resize(exp_size);
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `build_fast_rough_filter_task`

```
import :compact_state_data;
import :build_fast_rough_filter_task;
import :log_file;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)


## C

### `CHECKPOINT`

```
/*****************************************************************************
 * CHECKPOINT WAL FILE
 ***********************************************...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `CHECKPOINT_V2`

```
            if (wal_entry->IsCheckPoint(cmd)) {
                if (cmd->GetType() == WalCommandType::CHECKPOINT_V2) {
                    auto checkp...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `CMD`

```
            for (const std::shared_ptr<WalCmd> &cmd : entry->cmds_) {
                LOG_TRACE(fmt::format("TXN: {}, WAL CMD: {}", entry->txn_id_, cm...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `Check`

```
    new_flush_thread_ = std::thread([this] { NewFlush(); });
    // checkpoint_thread_ = std::thread([this] { CheckpointTimer(); });

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `Checkpoint`

```
    new_flush_thread_ = std::thread([this] { NewFlush(); });
    // checkpoint_thread_ = std::thread([this] { CheckpointTimer(); });

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `CheckpointTimer`

```
    new_flush_thread_ = std::thread([this] { NewFlush(); });
    // checkpoint_thread_ = std::thread([this] { CheckpointTimer(); });

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `ClusterManager`

```
    std::deque<NewTxn *> txn_batch{};
    ClusterManager *cluster_manager = nullptr;
    while (running_.load()) {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `CollectWalEntries`

```

std::vector<std::shared_ptr<WalEntry>> WalManager::CollectWalEntries() const {
    std::vector<std::shared_ptr<WalEntry>> wal_entries;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `Commit`

```
            switch (txn_state) {
                case TxnState::kCommitting: {
                    break;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `CommitReplayTxn`

```

        txn_mgr->CommitReplayTxn(replay_txn.get());
    }
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `CommitTS`

```
                                     txn->BeginTS(),
                                     txn->CommitTS(),
                                     txn->T...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `Create`

```

    // Create a new wal file with the original name.
    ofs_ = std::ofstream(wal_path_, std::ios::app | std::ios::binary);
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `c_str`

```
    for (const std::string &synced_log : synced_logs) {
        ofs_.write(synced_log.c_str(), synced_log.size());
    }
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `case`

```
            switch (txn_state) {
                case TxnState::kCommitting: {
                    break;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `catalog`

```
    std::vector<std::shared_ptr<WalEntry>> log_entries;
    std::string catalog_dir = "";

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `catalog_dir`

```
    std::vector<std::shared_ptr<WalEntry>> log_entries;
    std::string catalog_dir = "";

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `catalog_name_`

```
                std::string catalog_path = fmt::format("{}/{}", data_path_, "catalog");
                catalog_dir = std::filesystem::path(fmt::forma...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `catalog_path`

```
                max_checkpoint_ts = checkpoint_cmd->max_commit_ts_;
                std::string catalog_path = fmt::format("{}/{}", data_path_, "catal...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `catch`

```
            }
        } catch (RecoverableException &e) {
            LOG_ERROR(e.what());
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `cfg_wal_size_threshold_`

```
WalManager::WalManager(Storage *storage, std::string wal_dir, std::string data_dir, u64 wal_size_threshold, FlushOptionType flush_option)
    : cfg_wa...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `changed`

```
    bool expected = false;
    bool changed = running_.compare_exchange_strong(expected, true);
    if (!changed)
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `char`

```
        buf_ptr->resize(exp_size);
        char *ptr = buf_ptr->data();
        log_entry->WriteAdv(ptr);
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `checkpoint`

```
    : cfg_wal_size_threshold_(wal_size_threshold), wal_dir_(wal_dir), wal_path_(wal_dir + "/" + WalFile::TempWalFilename()), data_path_(data_dir),
   ...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `checkpoint_cmd`

```

            WalCmdCheckpoint *checkpoint_cmd = nullptr;
            if (wal_entry->IsCheckPoint(checkpoint_cmd)) {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `checkpoint_in_progress_`

```
    : cfg_wal_size_threshold_(wal_size_threshold), wal_dir_(wal_dir), wal_path_(wal_dir + "/" + WalFile::TempWalFilename()), data_path_(data_dir),
   ...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `checkpoint_thread_`

```
    new_flush_thread_ = std::thread([this] { NewFlush(); });
    // checkpoint_thread_ = std::thread([this] { CheckpointTimer(); });

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `checkpointed`

```

    TxnTimeStamp max_checkpoint_ts = 0; // the max commit ts that has been checkpointed
    std::vector<std::shared_ptr<WalEntry>> log_entries;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `checksum`

```
 *  ---------------- -------------------------  --------------------------------------------------------------------------------------------------
 * ...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `clean`

```
                UnrecoverableError("Found unexpected bad wal entry");
                // TODO: clean the wal entries, disk break will reach this place...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `clear`

```
        }
        txn_batch.clear();

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `close`

```

    ofs_.close();
    LOG_INFO("WAL manager is stopped.");
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `cluster_manager`

```
import :base_table_ref;
import :cluster_manager;
import :txn_state;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `cmd`

```

            WalCmdCheckpoint *checkpoint_cmd = nullptr;
            if (wal_entry->IsCheckPoint(checkpoint_cmd)) {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `cmds_`

```

            if (entry->cmds_.empty()) {
                continue;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `collects`

```

// Flush is scheduled regularly. It collects a batch of transactions, sync
// wal and do parallel committing. Each sync cost ~1s. Each checkpoint cos...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `column_def`

```
import global_resource_usage;
import column_def;

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `commit`

```
            std::sort(wal_infos.begin(), wal_infos.end(), [](const WalFileInfo &a, const WalFileInfo &b) {
                return a.max_commit_ts_ > b...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `commit_ts`

```
            std::sort(wal_infos.begin(), wal_infos.end(), [](const WalFileInfo &a, const WalFileInfo &b) {
                return a.max_commit_ts_ > b...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `commit_ts_`

```
            std::sort(wal_infos.begin(), wal_infos.end(), [](const WalFileInfo &a, const WalFileInfo &b) {
                return a.max_commit_ts_ > b...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `committing`

```
// Flush is scheduled regularly. It collects a batch of transactions, sync
// wal and do parallel committing. Each sync cost ~1s. Each checkpoint cost...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `compact_state_data`

```
import :infinity_exception;
import :compact_state_data;
import :build_fast_rough_filter_task;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `compare_exchange_strong`

```
    bool expected = false;
    bool changed = running_.compare_exchange_strong(expected, true);
    if (!changed)
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `condition`

```

    // pop all the entries in the queue. and notify the condition variable.
    new_wait_flush_.Enqueue(nullptr);
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `config`

```
import :bottom_executor;
import :config;

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `const`

```

TxnTimeStamp WalManager::LastCheckpointTS() const {
    std::lock_guard guard(last_ckp_ts_mutex_);
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `continue`

```
            LOG_WARN("WalManager::Dequeue empty batch logs");
            continue;
        }
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `cost`

```
// Flush is scheduled regularly. It collects a batch of transactions, sync
// wal and do parallel committing. Each sync cost ~1s. Each checkpoint cost...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `create`

```

        // Rename the old WAL file and open new WAL file, use the max_commit_ts. If duplicate filename, just remove current WAL file and create a new...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `cur`

```
            if (txn->GetTxnType() == TransactionType::kNewCheckpoint) {
                LOG_INFO(fmt::format("Checkpoint begin at {}, cur txn commit_t...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `current`

```

        // Rename the old WAL file and open new WAL file, use the max_commit_ts. If duplicate filename, just remove current WAL file and create a new...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)


## D

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::DecrObjectCount("WalManager");
#endif
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `Delete`

```
        } else {
            LOG_INFO(fmt::format("Delete WAL file: {}", wal_path_));
            VirtualStore::DeleteFile(wal_path_);
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `DeleteFile`

```
            LOG_INFO(fmt::format("Delete WAL file: {}", wal_path_));
            VirtualStore::DeleteFile(wal_path_);
        }
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `Dequeue`

```
    while (running_.load()) {
        new_wait_flush_.DequeueBulk(txn_batch);
        if (txn_batch.empty()) {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `DequeueBulk`

```
    while (running_.load()) {
        new_wait_flush_.DequeueBulk(txn_batch);
        if (txn_batch.empty()) {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `data`

```
import :infinity_context;
import :data_access_state;
import :status;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `data_access_state`

```
import :infinity_context;
import :data_access_state;
import :status;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `data_dir`

```

WalManager::WalManager(Storage *storage, std::string wal_dir, std::string data_dir, u64 wal_size_threshold, FlushOptionType flush_option)
    : cfg_w...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `data_path_`

```
WalManager::WalManager(Storage *storage, std::string wal_dir, std::string data_dir, u64 wal_size_threshold, FlushOptionType flush_option)
    : cfg_wa...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `default`

```
import :log_file;
import :default_values;
import :defer_op;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `default_values`

```
import :log_file;
import :default_values;
import :defer_op;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `defer_op`

```
import :default_values;
import :defer_op;
import :index_base;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `deque`

```

    std::deque<NewTxn *> txn_batch{};
    ClusterManager *cluster_manager = nullptr;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `differ`

```
        if (exp_size != act_size) {
            UnrecoverableError(fmt::format("WalManager::Flush WalEntry estimated size {} differ with the actual on...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `directory`

```
            LOG_ERROR(fmt::format("WAL file: {} does not exist", wal_path_));
            LOG_ERROR(fmt::format("To list the files in WAL directory: {...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `disk`

```
                UnrecoverableError("Found unexpected bad wal entry");
                // TODO: clean the wal entries, disk break will reach this place...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `does`

```
        if (!VirtualStore::Exists(wal_path_)) {
            LOG_ERROR(fmt::format("WAL file: {} does not exist", wal_path_));
            LOG_ERROR(fm...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `done`

```

            LOG_TRACE(fmt::format("WalManager::Flush done writing wal for txn_id {}, commit_ts {}", entry->txn_id_, entry->commit_ts_));

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `duplicate`

```

        // Rename the old WAL file and open new WAL file, use the max_commit_ts. If duplicate filename, just remove current WAL file and create a new...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)


## E

### `Each`

```
// Flush is scheduled regularly. It collects a batch of transactions, sync
// wal and do parallel committing. Each sync cost ~1s. Each checkpoint cost...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `Empty`

```

            // Empty WalEntry (read-only transactions) shouldn't go into WalManager.
            WalEntry *entry = txn->GetWALEntry();
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `Enqueue`

```
    // pop all the entries in the queue. and notify the condition variable.
    new_wait_flush_.Enqueue(nullptr);

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `EnqueueBulk`

```
    }
    new_wait_flush_.EnqueueBulk(txn_array);
}
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `Exists`

```
        return;
    if (!VirtualStore::Exists(wal_dir_)) {
        VirtualStore::MakeDirectory(wal_dir_);
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `else`

```
        new_txn_mgr->Stop();
    } else {
        UnrecoverableError("WAL manager stop failed: txn manager is nullptr");
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `emplace_back`

```
        // LOG_TRACE(fmt::format("SYNC: {}", log_entry->ToString()));
        log_strings.emplace_back(buf_ptr);
    }
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `empty`

```
    }
    if (wal_list.empty()) {
        LOG_INFO(fmt::format("No checkpoint found, terminate replaying WAL"));
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `end`

```
    GlobalResourceUsage::IncrObjectCount("WalManager");
#endif
}
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `endif`

```
    GlobalResourceUsage::IncrObjectCount("WalManager");
#endif
}
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `entries`

```

    // pop all the entries in the queue. and notify the condition variable.
    new_wait_flush_.Enqueue(nullptr);
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `entry`

```
import :meta_info;
import :wal_entry;
import :block_index;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `equal`

```
    std::scoped_lock lock(mutex2_);
    if (commit_ts <= max_commit_ts_ || wal_size < wal_size_ /*equal when replay because both are 0*/) {
        //...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `error_if_duplicate`

```
 */
void WalManager::SwapWalFile(const TxnTimeStamp max_commit_ts, bool error_if_duplicate) {
    if (max_commit_ts <= last_swap_wal_ts_) {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `error_msg`

```
                if (wal_entry.get() == nullptr) {
                    std::string error_msg = "Found unexpected bad wal entry when got replicate logs"...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `estimated`

```
        if (exp_size != act_size) {
            UnrecoverableError(fmt::format("WalManager::Flush WalEntry estimated size {} differ with the actual on...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `exist`

```
        if (!VirtualStore::Exists(wal_path_)) {
            LOG_ERROR(fmt::format("WAL file: {} does not exist", wal_path_));
            LOG_ERROR(fm...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `exists`

```
        if (error_if_duplicate) {
            UnrecoverableError(fmt::format("File: {}, exists!", new_file_path));
        } else {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `exp_size`

```
    for (const auto &log_entry : log_entries) {
        i32 exp_size = log_entry->GetSizeInBytes();

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `expect`

```
    LOG_INFO("WAL manager is starting...");
    bool expected = false;
    bool changed = running_.compare_exchange_strong(expected, true);
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `expected`

```
    LOG_INFO("WAL manager is starting...");
    bool expected = false;
    bool changed = running_.compare_exchange_strong(expected, true);
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `extra_ddl_info`

```

import extra_ddl_info;
import admin_statement;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)


## F

### `FILE`

```
/*****************************************************************************
 * CHECKPOINT WAL FILE
 ***********************************************...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `FIXME`

```
            case FlushOptionType::kOnlyWrite: {
                ofs_.flush(); // FIXME: not flush, only write
                break;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `Fail`

```
    if (!ofs_.is_open()) {
        UnrecoverableError(fmt::format("Failed to open wal file: {}", wal_path_));
    }
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `Failed`

```
    if (!ofs_.is_open()) {
        UnrecoverableError(fmt::format("Failed to open wal file: {}", wal_path_));
    }
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `File`

```
WalManager::WalManager(Storage *storage, std::string wal_dir, std::string data_dir, u64 wal_size_threshold, FlushOptionType flush_option)
    : cfg_wa...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `Find`

```
            wal_list.push_back(temp_wal_info->path_);
            LOG_INFO(fmt::format("Find temp wal file: {}", temp_wal_info->path_));
        }
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `Flush`

```

WalManager::WalManager(Storage *storage, std::string wal_dir, std::string data_dir, u64 wal_size_threshold, FlushOptionType flush_option)
    : cfg_w...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `FlushLogByReplication`

```

void WalManager::FlushLogByReplication(const std::vector<std::string> &synced_logs, bool on_startup) {
    if (on_startup) {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `FlushOptionType`

```

WalManager::WalManager(Storage *storage, std::string wal_dir, std::string data_dir, u64 wal_size_threshold, FlushOptionType flush_option)
    : cfg_w...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `Found`

```
            if (wal_entry.get() == nullptr) {
                UnrecoverableError("Found unexpected bad wal entry");
            }
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `From`

```

 *  phase 1(⬅️): - find the checkpoint entry in the wal.log file. ( Attention: From back to front find the first checkpoint entry)
 *           - get...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `failed`

```
    } else {
        UnrecoverableError("WAL manager stop failed: txn manager is nullptr");
    }
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `false`

```
    : cfg_wal_size_threshold_(wal_size_threshold), wal_dir_(wal_dir), wal_path_(wal_dir + "/" + WalFile::TempWalFilename()), data_path_(data_dir),
   ...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `file_size`

```
        try {
            auto file_size = VirtualStore::GetFileSize(wal_path_);
            if (file_size > cfg_wal_size_threshold_) {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `filename`

```
            for (const auto &entry : entries) {
                const auto &filename = entry->path().string();
                LOG_ERROR(fmt::format("...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `files`

```
                std::string catalog_path = fmt::format("{}/{}", data_path_, "catalog");
                catalog_dir = std::filesystem::path(fmt::forma...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `filesystem`

```
                std::string catalog_path = fmt::format("{}/{}", data_path_, "catalog");
                catalog_dir = std::filesystem::path(fmt::forma...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `find`

```
        WalListIterator iterator(wal_list);
        // phase 1: find the max commit ts and catalog path
        LOG_INFO("Replay phase 1: find the max...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `finished`

```

        LOG_TRACE("WAL flush is finished.");
    }
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `first`

```
 *                                                  ｜      ｜                      ⬇️
 *                                                  ｜------｜-----...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `flush`

```

WalManager::WalManager(Storage *storage, std::string wal_dir, std::string data_dir, u64 wal_size_threshold, FlushOptionType flush_option)
    : cfg_w...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `flush_option`

```

WalManager::WalManager(Storage *storage, std::string wal_dir, std::string data_dir, u64 wal_size_threshold, FlushOptionType flush_option)
    : cfg_w...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `flush_option_`

```
    : cfg_wal_size_threshold_(wal_size_threshold), wal_dir_(wal_dir), wal_path_(wal_dir + "/" + WalFile::TempWalFilename()), data_path_(data_dir),
   ...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `fmt`

```
    if (!ofs_.is_open()) {
        UnrecoverableError(fmt::format("Failed to open wal file: {}", wal_path_));
    }
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `focus`

```
 * Just rename the current wal file to a new one, and create a new wal file with
 * the original name. So we only focus on the current wal file: wal.l...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `format`

```
    if (!ofs_.is_open()) {
        UnrecoverableError(fmt::format("Failed to open wal file: {}", wal_path_));
    }
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `found`

```
    if (wal_list.empty()) {
        LOG_INFO(fmt::format("No checkpoint found, terminate replaying WAL"));
        return log_strings;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `from`

```
    }
    // TODO: recovery from wal checkpoint
    ofs_ = std::ofstream(wal_path_, std::ios::app | std::ios::binary);
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `front`

```

 *  phase 1(⬅️): - find the checkpoint entry in the wal.log file. ( Attention: From back to front find the first checkpoint entry)
 *           - get...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)


## G

### `GetCommitState`

```

std::tuple<TxnTimeStamp, i64> WalManager::GetCommitState() {
    std::scoped_lock lock(mutex2_);
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `GetDiffWalEntryString`

```

std::vector<std::shared_ptr<std::string>> WalManager::GetDiffWalEntryString(TxnTimeStamp start_timestamp) const {

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `GetFileSize`

```
        try {
            auto file_size = VirtualStore::GetFileSize(wal_path_);
            if (file_size > cfg_wal_size_threshold_) {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `GetLastCkpWalSize`

```

i64 WalManager::GetLastCkpWalSize() {
    std::lock_guard guard(mutex2_);
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `GetReplayEntries`

```

std::tuple<TransactionID, TxnTimeStamp, TxnTimeStamp> WalManager::GetReplayEntries(StorageMode targe_storage_mode,
                                  ...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `GetServerRole`

```

            if (InfinityContext::instance().GetServerRole() == NodeRole::kLeader) {
                if (cluster_manager == nullptr) {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `GetSizeInBytes`

```
    for (const auto &log_entry : log_entries) {
        i32 exp_size = log_entry->GetSizeInBytes();

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `GetTxnState`

```
            }
            TxnState txn_state = txn->GetTxnState();

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `GetTxnType`

```

            if (txn->GetTxnType() == TransactionType::kNewCheckpoint) {
                LOG_INFO(fmt::format("Checkpoint begin at {}, cur txn commit_...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `GetType`

```
            if (wal_entry->IsCheckPoint(cmd)) {
                if (cmd->GetType() == WalCommandType::CHECKPOINT_V2) {
                    auto checkp...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `GetWALEntry`

```
            // Empty WalEntry (read-only transactions) shouldn't go into WalManager.
            WalEntry *entry = txn->GetWALEntry();

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `GetWalFilename`

```

std::string WalManager::GetWalFilename() const { return wal_path_; }

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("WalManager");
#endif
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `get`

```
            auto wal_entry = iterator.Next();
            if (wal_entry.get() == nullptr) {
                UnrecoverableError("Found unexpected bad w...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `global_resource_usage`

```
import admin_statement;
import global_resource_usage;
import column_def;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `got`

```
                if (wal_entry.get() == nullptr) {
                    std::string error_msg = "Found unexpected bad wal entry when got replicate logs"...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `greater`

```
        // if (replay_entries[replay_count]->commit_ts_ < max_checkpoint_ts) {
        //     UnrecoverableError(fmt::format("Wal Replay: Commit ts sh...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `guard`

```
TxnTimeStamp WalManager::LastCheckpointTS() const {
    std::lock_guard guard(last_ckp_ts_mutex_);
    return last_ckp_ts_ == UNCOMMIT_TS ? 0 : last_c...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)


## H

### `HasNext`

```
        LOG_INFO("Replay phase 1: find the max commit ts and catalog path");
        while (iterator.HasNext()) {
            auto wal_entry = iterato...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `has`

```
        }
        if (temp_wal_info.has_value()) {
            wal_list.push_back(temp_wal_info->path_);
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `has_value`

```
        }
        if (temp_wal_info.has_value()) {
            wal_list.push_back(temp_wal_info->path_);
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)


## I

### `INFINITY_DEBUG`

```
      last_ckp_ts_(UNCOMMIT_TS) {
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("WalManager");
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("WalManager");
#endif
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `InfinityContext`

```

            if (InfinityContext::instance().GetServerRole() == NodeRole::kLeader) {
                if (cluster_manager == nullptr) {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `IsCheckPoint`

```
            WalCmdCheckpoint *checkpoint_cmd = nullptr;
            if (wal_entry->IsCheckPoint(checkpoint_cmd)) {
                max_checkpoint_ts =...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `IsCheckpointing`

```

bool WalManager::IsCheckpointing() const { return checkpoint_in_progress_; }

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `i32`

```
    for (const auto &log_entry : log_entries) {
        i32 exp_size = log_entry->GetSizeInBytes();

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `i64`

```
 *****************************************************************************/
void WalManager::UpdateCommitState(TxnTimeStamp commit_ts, i64 wal_siz...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `ifdef`

```
      last_ckp_ts_(UNCOMMIT_TS) {
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("WalManager");
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `import`

```

import :wal_manager;
import :logger;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `index_base`

```
import :defer_op;
import :index_base;
import :base_table_ref;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:wal_manager.impl;

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `infinity_context`

```
import :virtual_store;
import :infinity_context;
import :data_access_state;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:wal_manager.impl;

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `infinity_exception`

```
import :background_process;
import :infinity_exception;
import :compact_state_data;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `instance`

```

            if (InfinityContext::instance().GetServerRole() == NodeRole::kLeader) {
                if (cluster_manager == nullptr) {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `int64_t`

```
 *  phase 3(➡️): - replay the entries by the order of the wal.log
 * @return int64_t The max commit timestamp of the transactions in the wal file.
 *
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `into`

```

            // Empty WalEntry (read-only transactions) shouldn't go into WalManager.
            WalEntry *entry = txn->GetWALEntry();
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `ios`

```
    // TODO: recovery from wal checkpoint
    ofs_ = std::ofstream(wal_path_, std::ios::app | std::ios::binary);
    if (!ofs_.is_open()) {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `is_open`

```
    ofs_ = std::ofstream(wal_path_, std::ios::app | std::ios::binary);
    if (!ofs_.is_open()) {
        UnrecoverableError(fmt::format("Failed to op...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `is_replay_`

```
        LOG_DEBUG(replay_entry->ToString());
        // ReplayWalOptions options{.on_startup_ = false, .is_replay_ = true, .sync_from_leader_ = false}...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `iterator`

```
        // if no checkpoint, max_checkpoint_ts is 0
        WalListIterator iterator(wal_list);
        // phase 1: find the max commit ts and catalog...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)


## J

### `Just`

```
 * We will swap a new wal file when the current wal file is too large.
 * Just rename the current wal file to a new one, and create a new wal file wit...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `join`

```
    LOG_TRACE("Stop the new flush thread");
    new_flush_thread_.join();

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `jump`

```
 *                                                          ｜
 *                                                          ➡️ ------ |       ...  (jump...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `just`

```

        // Rename the old WAL file and open new WAL file, use the max_commit_ts. If duplicate filename, just remove current WAL file and create a new...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `LOG_CRITICAL`

```
        } catch (UnrecoverableException &e) {
            LOG_CRITICAL(e.what());
            throw e;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `LOG_DEBUG`

```
        const std::shared_ptr<WalEntry> &replay_entry = replay_entries[replay_count];
        LOG_DEBUG(replay_entry->ToString());
        // ReplayWa...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `LOG_ERROR`

```
        if (!VirtualStore::Exists(wal_path_)) {
            LOG_ERROR(fmt::format("WAL file: {} does not exist", wal_path_));
            LOG_ERROR(fm...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `LOG_INFO`

```
void WalManager::Start() {
    LOG_INFO("WAL manager is starting...");
    bool expected = false;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `LOG_TRACE`

```

    LOG_TRACE("Begin to stop txn manager.");
    // Notify txn manager to stop.
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `LOG_WARN`

```
        if (txn_batch.empty()) {
            LOG_WARN("WalManager::Dequeue empty batch logs");
            continue;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `LastCheckpointTS`

```

TxnTimeStamp WalManager::LastCheckpointTS() const {
    std::lock_guard guard(last_ckp_ts_mutex_);
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `Latest`

```

    LOG_INFO(fmt::format("Latest txn commit_ts: {}, latest txn id: {}", last_commit_ts, last_txn_id));
    // storage_->catalog()->next_txn_id_ = las...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `ListDirectory`

```
            LOG_ERROR(fmt::format("To list the files in WAL directory: {}", wal_dir_));
            auto [entries, status] = VirtualStore::ListDirecto...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `large`

```

        // Check if the wal file is too large, swap to a new one.
        try {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `larger`

```
            if (file_size > cfg_wal_size_threshold_) {
                LOG_INFO(fmt::format("WAL size: {} is larger than threshold: {}", file_size, cf...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `last`

```
    : cfg_wal_size_threshold_(wal_size_threshold), wal_dir_(wal_dir), wal_path_(wal_dir + "/" + WalFile::TempWalFilename()), data_path_(data_dir),
   ...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `last_ckp_ts_`

```
      storage_(storage), running_(false), flush_option_(flush_option), last_ckp_wal_size_(0), checkpoint_in_progress_(false),
      last_ckp_ts_(UNCOM...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `last_ckp_ts_mutex_`

```
TxnTimeStamp WalManager::LastCheckpointTS() const {
    std::lock_guard guard(last_ckp_ts_mutex_);
    return last_ckp_ts_ == UNCOMMIT_TS ? 0 : last_c...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `last_ckp_wal_size_`

```
    : cfg_wal_size_threshold_(wal_size_threshold), wal_dir_(wal_dir), wal_path_(wal_dir + "/" + WalFile::TempWalFilename()), data_path_(data_dir),
   ...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `last_commit_ts`

```
    replay_entries.clear();
    TxnTimeStamp last_commit_ts = 0; // last wal commit ts

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `last_swap_wal_ts_`

```
void WalManager::SwapWalFile(const TxnTimeStamp max_commit_ts, bool error_if_duplicate) {
    if (max_commit_ts <= last_swap_wal_ts_) {
        LOG_WA...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `last_txn_id`

```
    LOG_INFO(fmt::format("Replay phase 3: replay {} entries", replay_entries.size()));
    TransactionID last_txn_id = 0;
    TxnTimeStamp last_commit...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `latest`

```

    LOG_INFO(fmt::format("Latest txn commit_ts: {}, latest txn id: {}", last_commit_ts, last_txn_id));
    // storage_->catalog()->next_txn_id_ = las...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `leader`

```
            case StorageMode::kWritable: {
                // once wal is not empty, a checkpoint should always be found in leader or standalone mode....
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `list`

```

    std::vector<std::string> wal_list{};
    {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `load`

```
WalManager::~WalManager() {
    if (running_.load()) {
        Stop();
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `lock`

```
import :wal_entry;
import :block_index;
import :bottom_executor;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `lock_guard`

```
TxnTimeStamp WalManager::LastCheckpointTS() const {
    std::lock_guard guard(last_ckp_ts_mutex_);
    return last_ckp_ts_ == UNCOMMIT_TS ? 0 : last_c...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `log`

```
import :wal_manager;
import :logger;
import :new_txn_manager;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `log_entries`

```
    TxnTimeStamp max_checkpoint_ts = 0; // the max commit ts that has been checkpointed
    std::vector<std::shared_ptr<WalEntry>> log_entries;
    st...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `log_entry`

```

    for (const auto &log_entry : log_entries) {
        i32 exp_size = log_entry->GetSizeInBytes();
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `log_file`

```
import :build_fast_rough_filter_task;
import :log_file;
import :default_values;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `log_strings`

```

    std::vector<std::shared_ptr<std::string>> log_strings;

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `logger`

```
import :wal_manager;
import :logger;
import :new_txn_manager;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `logs`

```
        if (txn_batch.empty()) {
            LOG_WARN("WalManager::Dequeue empty batch logs");
            continue;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `low`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)


## M

### `MakeDirectory`

```
    if (!VirtualStore::Exists(wal_dir_)) {
        VirtualStore::MakeDirectory(wal_dir_);
    }
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `Manager`

```

WalManager::WalManager(Storage *storage, std::string wal_dir, std::string data_dir, u64 wal_size_threshold, FlushOptionType flush_option)
    : cfg_w...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `mainloop`

```
void WalManager::NewFlush() {
    LOG_TRACE("WalManager::Flush log mainloop begin");

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `make_shared`

```
        // Serialize the log entry
        std::shared_ptr<std::string> buf_ptr = std::make_shared<std::string>();
        buf_ptr->resize(exp_size);
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `make_unique`

```

    bottom_executor_ = std::make_unique<BottomExecutor>();
    bottom_executor_->Start(storage_->config()->BottomExecutorWorker());
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `manager`

```

module infinity_core:wal_manager.impl;

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `max`

```
            std::sort(wal_infos.begin(), wal_infos.end(), [](const WalFileInfo &a, const WalFileInfo &b) {
                return a.max_commit_ts_ > b...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `max_checkpoint_ts`

```

    TxnTimeStamp max_checkpoint_ts = 0; // the max commit ts that has been checkpointed
    std::vector<std::shared_ptr<WalEntry>> log_entries;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `max_commit`

```
            std::sort(wal_infos.begin(), wal_infos.end(), [](const WalFileInfo &a, const WalFileInfo &b) {
                return a.max_commit_ts_ > b...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `max_commit_ts`

```
            std::sort(wal_infos.begin(), wal_infos.end(), [](const WalFileInfo &a, const WalFileInfo &b) {
                return a.max_commit_ts_ > b...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `max_commit_ts_`

```
            std::sort(wal_infos.begin(), wal_infos.end(), [](const WalFileInfo &a, const WalFileInfo &b) {
                return a.max_commit_ts_ > b...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `max_transaction_id`

```

    TransactionID max_transaction_id = 0;
    TxnTimeStamp max_checkpoint_ts = 0; // the max commit ts that has been checkpointed
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `message`

```
            if (!status.ok()) {
                UnrecoverableError(status.message());
            }
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `meta_info`

```
import :txn_state;
import :meta_info;
import :wal_entry;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `min`

```
import extra_ddl_info;
import admin_statement;
import global_resource_usage;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `mode`

```

std::tuple<TransactionID, TxnTimeStamp, TxnTimeStamp> WalManager::GetReplayEntries(StorageMode targe_storage_mode,
                                  ...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `module`

```

module infinity_core:wal_manager.impl;

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `most`

```
 *  the wal.log file is the current wal file.
 *  the most recent wal.log file is the current wal file.
 *
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `mutex2_`

```
void WalManager::UpdateCommitState(TxnTimeStamp commit_ts, i64 wal_size) {
    std::scoped_lock lock(mutex2_);
    if (commit_ts <= max_commit_ts_ || ...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)


## N

### `NewFlush`

```
    wal_size_ = 0;
    new_flush_thread_ = std::thread([this] { NewFlush(); });
    // checkpoint_thread_ = std::thread([this] { CheckpointTimer(); })...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `NewTxn`

```
    // Notify txn manager to stop.
    if (NewTxnManager *new_txn_mgr = storage_->new_txn_manager(); new_txn_mgr) {
        new_txn_mgr->Stop();
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `NewTxnManager`

```
    // Notify txn manager to stop.
    if (NewTxnManager *new_txn_mgr = storage_->new_txn_manager(); new_txn_mgr) {
        new_txn_mgr->Stop();
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `Next`

```
        LOG_INFO("Replay phase 1: find the max commit ts and catalog path");
        while (iterator.HasNext()) {
            auto wal_entry = iterato...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `NodeRole`

```

            if (InfinityContext::instance().GetServerRole() == NodeRole::kLeader) {
                if (cluster_manager == nullptr) {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `Notify`

```
    LOG_TRACE("Begin to stop txn manager.");
    // Notify txn manager to stop.
    if (NewTxnManager *new_txn_mgr = storage_->new_txn_manager(); new_...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `necessary`

```
// wal and do parallel committing. Each sync cost ~1s. Each checkpoint cost
// ~10s. So it's necessary to sync for a batch of transactions, and to
// ...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `new`

```
import :logger;
import :new_txn_manager;
import :new_txn;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `new_file_path`

```

    std::string new_file_path = fmt::format("{}/{}", wal_dir_, WalFile::WalFilename(max_commit_ts));
    LOG_INFO(fmt::format("Wal {} swap to new pat...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `new_flush_thread_`

```
    wal_size_ = 0;
    new_flush_thread_ = std::thread([this] { NewFlush(); });
    // checkpoint_thread_ = std::thread([this] { CheckpointTimer(); })...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `new_last_ckp_ts`

```

void WalManager::SetLastCheckpointTS(TxnTimeStamp new_last_ckp_ts) {
    std::lock_guard guard(last_ckp_ts_mutex_);
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `new_txn`

```
import :logger;
import :new_txn_manager;
import :new_txn;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `new_txn_manager`

```
import :logger;
import :new_txn_manager;
import :new_txn;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `new_txn_mgr`

```
    // Notify txn manager to stop.
    if (NewTxnManager *new_txn_mgr = storage_->new_txn_manager(); new_txn_mgr) {
        new_txn_mgr->Stop();
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `new_wait_flush_`

```
    // pop all the entries in the queue. and notify the condition variable.
    new_wait_flush_.Enqueue(nullptr);

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `next_txn_id_`

```
    LOG_INFO(fmt::format("Latest txn commit_ts: {}, latest txn id: {}", last_commit_ts, last_txn_id));
    // storage_->catalog()->next_txn_id_ = last...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `normal`

```
 *                                                                    - case 1: the entry is a checkpoint entry, jump it.
 *                          ...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `notify`

```

    // pop all the entries in the queue. and notify the condition variable.
    new_wait_flush_.Enqueue(nullptr);
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `nullptr`

```
    } else {
        UnrecoverableError("WAL manager stop failed: txn manager is nullptr");
    }
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)


## O

### `Open`

```
    }
    LOG_INFO(fmt::format("Open wal file: {}", wal_path_));

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `ofs_`

```
    // TODO: recovery from wal checkpoint
    ofs_ = std::ofstream(wal_path_, std::ios::app | std::ios::binary);
    if (!ofs_.is_open()) {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `ofstream`

```
    // TODO: recovery from wal checkpoint
    ofs_ = std::ofstream(wal_path_, std::ios::app | std::ios::binary);
    if (!ofs_.is_open()) {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `old`

```

WalManager::WalManager(Storage *storage, std::string wal_dir, std::string data_dir, u64 wal_size_threshold, FlushOptionType flush_option)
    : cfg_w...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `on_startup`

```

void WalManager::FlushLogByReplication(const std::vector<std::string> &synced_logs, bool on_startup) {
    if (on_startup) {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `on_startup_`

```
        LOG_DEBUG(replay_entry->ToString());
        // ReplayWalOptions options{.on_startup_ = false, .is_replay_ = true, .sync_from_leader_ = false}...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `once`

```
            case StorageMode::kWritable: {
                // once wal is not empty, a checkpoint should always be found in leader or standalone mode....
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `one`

```
        if (exp_size != act_size) {
            UnrecoverableError(fmt::format("WalManager::Flush WalEntry estimated size {} differ with the actual on...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `only`

```

            // Empty WalEntry (read-only transactions) shouldn't go into WalManager.
            WalEntry *entry = txn->GetWALEntry();
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `open`

```
    ofs_ = std::ofstream(wal_path_, std::ios::app | std::ios::binary);
    if (!ofs_.is_open()) {
        UnrecoverableError(fmt::format("Failed to op...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `options`

```
        LOG_DEBUG(replay_entry->ToString());
        // ReplayWalOptions options{.on_startup_ = false, .is_replay_ = true, .sync_from_leader_ = false}...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `order`

```
 *
 *                                                                    phase 3: replay the entries by the order of the wal.log
 *                   ...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `original`

```
 * Just rename the current wal file to a new one, and create a new wal file with
 * the original name. So we only focus on the current wal file: wal.l...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)


## P

### `ParseWalFilenames`

```
    {
        auto [temp_wal_info, wal_infos] = WalFile::ParseWalFilenames(wal_dir_);
        if (wal_infos.size() > 1) {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `PrepareLogs`

```
                }
                cluster_manager->PrepareLogs(buf);
            }
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `parallel`

```
// Flush is scheduled regularly. It collects a batch of transactions, sync
// wal and do parallel committing. Each sync cost ~1s. Each checkpoint cost...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `param`

```
 * replaying the wal file, we will just start with the wal.log file.
 * @param max_commit_ts The max commit timestamp of the transactions in the
 * cu...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `parent_path`

```
                std::string catalog_path = fmt::format("{}/{}", data_path_, "catalog");
                catalog_dir = std::filesystem::path(fmt::forma...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `path`

```
WalManager::WalManager(Storage *storage, std::string wal_dir, std::string data_dir, u64 wal_size_threshold, FlushOptionType flush_option)
    : cfg_wa...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `path_`

```
WalManager::WalManager(Storage *storage, std::string wal_dir, std::string data_dir, u64 wal_size_threshold, FlushOptionType flush_option)
    : cfg_wa...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `per`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `phase`

```
        WalListIterator iterator(wal_list);
        // phase 1: find the max commit ts and catalog path
        LOG_INFO("Replay phase 1: find the max...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `place`

```
        // LOG_TRACE(fmt::format("SYNC: {}", log_entry->ToString()));
        log_strings.emplace_back(buf_ptr);
    }
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `pop`

```

    // pop all the entries in the queue. and notify the condition variable.
    new_wait_flush_.Enqueue(nullptr);
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `ptr`

```
    } else {
        UnrecoverableError("WAL manager stop failed: txn manager is nullptr");
    }
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `push_back`

```
        if (temp_wal_info.has_value()) {
            wal_list.push_back(temp_wal_info->path_);
            LOG_INFO(fmt::format("Find temp wal file: {...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)


## Q

### `queue`

```

    // pop all the entries in the queue. and notify the condition variable.
    new_wait_flush_.Enqueue(nullptr);
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)


## R

### `REPLAY`

```
/*****************************************************************************
 * REPLAY WAL FILE
 ***************************************************...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `RecoverableException`

```
            }
        } catch (RecoverableException &e) {
            LOG_ERROR(e.what());
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `Rename`

```

        // Rename the old WAL file and open new WAL file, use the max_commit_ts. If duplicate filename, just remove current WAL file and create a new...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `Replay`

```
        // phase 1: find the max commit ts and catalog path
        LOG_INFO("Replay phase 1: find the max commit ts and catalog path");
        while...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `ReplayWalCmd`

```

            Status status = replay_txn->ReplayWalCmd(cmd, replay_entry->commit_ts_, replay_entry->txn_id_);
            if (!status.ok()) {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `ReplayWalEntries`

```

std::tuple<TransactionID, TxnTimeStamp> WalManager::ReplayWalEntries(const std::vector<std::shared_ptr<WalEntry>> &replay_entries) {
    // phase 3: ...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `ReplayWalOptions`

```
        LOG_DEBUG(replay_entry->ToString());
        // ReplayWalOptions options{.on_startup_ = false, .is_replay_ = true, .sync_from_leader_ = false}...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `reach`

```
                UnrecoverableError("Found unexpected bad wal entry");
                // TODO: clean the wal entries, disk break will reach this place...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `read`

```
    wal_size_ = 0;
    new_flush_thread_ = std::thread([this] { NewFlush(); });
    // checkpoint_thread_ = std::thread([this] { CheckpointTimer(); })...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `recent`

```
 *  the wal.log file is the current wal file.
 *  the most recent wal.log file is the current wal file.
 *
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `recovery`

```
    }
    // TODO: recovery from wal checkpoint
    ofs_ = std::ofstream(wal_path_, std::ios::app | std::ios::binary);
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `regularly`

```

// Flush is scheduled regularly. It collects a batch of transactions, sync
// wal and do parallel committing. Each sync cost ~1s. Each checkpoint cos...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `remove`

```

        // Rename the old WAL file and open new WAL file, use the max_commit_ts. If duplicate filename, just remove current WAL file and create a new...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `rename`

```
        // one.
        LOG_INFO("FlushLogByReplication, rename old WAL file and open new WAL");
        SwapWalFile(max_commit_ts, false);
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `replay`

```
    if (wal_list.empty()) {
        LOG_INFO(fmt::format("No checkpoint found, terminate replaying WAL"));
        return log_strings;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `replay_count`

```

    for (size_t replay_count = 0; replay_count < replay_entries.size(); ++replay_count) {
        // if (replay_entries[replay_count]->commit_ts_ < m...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `replay_entries`

```
std::tuple<TransactionID, TxnTimeStamp, TxnTimeStamp> WalManager::GetReplayEntries(StorageMode targe_storage_mode,
                                   ...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `replay_entry`

```

        const std::shared_ptr<WalEntry> &replay_entry = replay_entries[replay_count];
        LOG_DEBUG(replay_entry->ToString());
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `replay_txn`

```

        std::unique_ptr<NewTxn> replay_txn = txn_mgr->BeginReplayTxn(replay_entry);
        for (const auto &cmd : replay_entry->cmds_) {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `replaying`

```
    if (wal_list.empty()) {
        LOG_INFO(fmt::format("No checkpoint found, terminate replaying WAL"));
        return log_strings;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `replicate`

```
                if (wal_entry.get() == nullptr) {
                    std::string error_msg = "Found unexpected bad wal entry when got replicate logs"...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `resize`

```
        std::shared_ptr<std::string> buf_ptr = std::make_shared<std::string>();
        buf_ptr->resize(exp_size);
        char *ptr = buf_ptr->data()...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `return`

```
    if (!changed)
        return;
    if (!VirtualStore::Exists(wal_dir_)) {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `reverse`

```

    std::reverse(log_entries.begin(), log_entries.end());
    log_strings.reserve(log_entries.size());
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `running_`

```
    : cfg_wal_size_threshold_(wal_size_threshold), wal_dir_(wal_dir), wal_path_(wal_dir + "/" + WalFile::TempWalFilename()), data_path_(data_dir),
   ...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)


## S

### `SYNC`

```

        // LOG_TRACE(fmt::format("SYNC: {}", log_entry->ToString()));
        log_strings.emplace_back(buf_ptr);
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `Serialize`

```

        // Serialize the log entry
        std::shared_ptr<std::string> buf_ptr = std::make_shared<std::string>();
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `SetCheckpointing`

```

bool WalManager::SetCheckpointing() {
    bool expect = false;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `SetLastCheckpointTS`

```

void WalManager::SetLastCheckpointTS(TxnTimeStamp new_last_ckp_ts) {
    std::lock_guard guard(last_ckp_ts_mutex_);
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `SetLastCkpWalSize`

```

void WalManager::SetLastCkpWalSize(i64 wal_size) {
    std::lock_guard guard(mutex2_);
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `Skip`

```
    if (max_commit_ts <= last_swap_wal_ts_) {
        LOG_WARN(fmt::format("Skip swap wal file, max_commit_ts: {} <= last_swap_wal_ts_: {}", max_commi...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `Start`

```

void WalManager::Start() {
    LOG_INFO("WAL manager is starting...");
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `Status`

```

            Status status = replay_txn->ReplayWalCmd(cmd, replay_entry->commit_ts_, replay_entry->txn_id_);
            if (!status.ok()) {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `Stop`

```
    if (running_.load()) {
        Stop();
    }
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `Storage`

```

WalManager::WalManager(Storage *storage, std::string wal_dir, std::string data_dir, u64 wal_size_threshold, FlushOptionType flush_option)
    : cfg_w...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `StorageMode`

```

std::tuple<TransactionID, TxnTimeStamp, TxnTimeStamp> WalManager::GetReplayEntries(StorageMode targe_storage_mode,
                                  ...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `Submit`

```

void WalManager::SubmitTxn(std::vector<NewTxn *> &txn_array) {
    if (!running_.load()) {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `SubmitTxn`

```

void WalManager::SubmitTxn(std::vector<NewTxn *> &txn_array) {
    if (!running_.load()) {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `Swap`

```
                                     txn->TxnID()));
                this->SwapWalFile(max_commit_ts_, true);
            }
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `SwapWalFile`

```
                                     txn->TxnID()));
                this->SwapWalFile(max_commit_ts_, true);
            }
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `SyncLogs`

```
        if (InfinityContext::instance().GetServerRole() == NodeRole::kLeader) {
            cluster_manager->SyncLogs();
        }
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `System`

```
    // TxnTimeStamp system_start_ts = last_commit_ts + 1;
    // LOG_INFO(fmt::format("System start ts: {}", system_start_ts));
    return {last_txn_i...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `scheduled`

```

// Flush is scheduled regularly. It collects a batch of transactions, sync
// wal and do parallel committing. Each sync cost ~1s. Each checkpoint cos...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `scoped_lock`

```
void WalManager::UpdateCommitState(TxnTimeStamp commit_ts, i64 wal_size) {
    std::scoped_lock lock(mutex2_);
    if (commit_ts <= max_commit_ts_ || ...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `second`

```
            case FlushOptionType::kFlushPerSecond: {
                ofs_.flush(); // FIXME: not flush, flush per second
                break;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `set`

```

bool WalManager::UnsetCheckpoint() {
    bool expect = true;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `shared_ptr`

```

std::vector<std::shared_ptr<std::string>> WalManager::GetDiffWalEntryString(TxnTimeStamp start_timestamp) const {

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `should`

```

            // Empty WalEntry (read-only transactions) shouldn't go into WalManager.
            WalEntry *entry = txn->GetWALEntry();
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `shouldn`

```

            // Empty WalEntry (read-only transactions) shouldn't go into WalManager.
            WalEntry *entry = txn->GetWALEntry();
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `size`

```

WalManager::WalManager(Storage *storage, std::string wal_dir, std::string data_dir, u64 wal_size_threshold, FlushOptionType flush_option)
    : cfg_w...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `size_t`

```

WalManager::WalManager(Storage *storage, std::string wal_dir, std::string data_dir, u64 wal_size_threshold, FlushOptionType flush_option)
    : cfg_w...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `sort`

```
        if (wal_infos.size() > 1) {
            std::sort(wal_infos.begin(), wal_infos.end(), [](const WalFileInfo &a, const WalFileInfo &b) {
       ...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `standalone`

```
            case StorageMode::kWritable: {
                // once wal is not empty, a checkpoint should always be found in leader or standalone mode....
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `start`

```
void WalManager::Start() {
    LOG_INFO("WAL manager is starting...");
    bool expected = false;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `start_timestamp`

```

std::vector<std::shared_ptr<std::string>> WalManager::GetDiffWalEntryString(TxnTimeStamp start_timestamp) const {

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `started`

```
    bottom_executor_->Start(storage_->config()->BottomExecutorWorker());
    LOG_INFO("WAL manager is started.");
}
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `starting`

```
void WalManager::Start() {
    LOG_INFO("WAL manager is starting...");
    bool expected = false;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `state`

```
import :infinity_context;
import :data_access_state;
import :status;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `static_cast`

```
                if (cmd->GetType() == WalCommandType::CHECKPOINT_V2) {
                    auto checkpoint_cmd = static_cast<WalCmdCheckpointV2 *>(cmd...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `status`

```
import :data_access_state;
import :status;
import :bg_task;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `stop`

```
void WalManager::Stop() {
    LOG_INFO("WAL manager is stopping...");

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `stopped`

```
    if (!changed) {
        LOG_INFO("WAL manager was stopped...");
        return;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `stopping`

```
void WalManager::Stop() {
    LOG_INFO("WAL manager is stopping...");

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `storage`

```
import :new_txn;
import :storage;
import :virtual_store;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `storage_`

```
    : cfg_wal_size_threshold_(wal_size_threshold), wal_dir_(wal_dir), wal_path_(wal_dir + "/" + WalFile::TempWalFilename()), data_path_(data_dir),
   ...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `string`

```

WalManager::WalManager(Storage *storage, std::string wal_dir, std::string data_dir, u64 wal_size_threshold, FlushOptionType flush_option)
    : cfg_w...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `swap`

```
            if (txn->GetTxnType() == TransactionType::kNewCheckpoint) {
                LOG_INFO(fmt::format("Checkpoint begin at {}, cur txn commit_t...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `switch`

```

            switch (txn_state) {
                case TxnState::kCommitting: {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `sync`

```

// Flush is scheduled regularly. It collects a batch of transactions, sync
// wal and do parallel committing. Each sync cost ~1s. Each checkpoint cos...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `sync_from_leader_`

```
        LOG_DEBUG(replay_entry->ToString());
        // ReplayWalOptions options{.on_startup_ = false, .is_replay_ = true, .sync_from_leader_ = false}...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `synced_log`

```

void WalManager::FlushLogByReplication(const std::vector<std::string> &synced_logs, bool on_startup) {
    if (on_startup) {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `synced_logs`

```

void WalManager::FlushLogByReplication(const std::vector<std::string> &synced_logs, bool on_startup) {
    if (on_startup) {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `system_start_ts`

```

    // TxnTimeStamp system_start_ts = last_commit_ts + 1;
    // LOG_INFO(fmt::format("System start ts: {}", system_start_ts));
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)


## T

### `TODO`

```
    }
    // TODO: recovery from wal checkpoint
    ofs_ = std::ofstream(wal_path_, std::ios::app | std::ios::binary);
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `TXN`

```
            for (const std::shared_ptr<WalCmd> &cmd : entry->cmds_) {
                LOG_TRACE(fmt::format("TXN: {}, WAL CMD: {}", entry->txn_id_, cm...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `TempWalFilename`

```
WalManager::WalManager(Storage *storage, std::string wal_dir, std::string data_dir, u64 wal_size_threshold, FlushOptionType flush_option)
    : cfg_wa...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `Terminate`

```
                // terminate entry
                LOG_INFO("Terminate WAL Manager flush thread");
                running_ = false;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `The`

```
 * replaying the wal file, we will just start with the wal.log file.
 * @param max_commit_ts The max commit timestamp of the transactions in the
 * cu...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `ToString`

```
            }
            LOG_INFO(wal_entry->ToString());

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `TransactionID`

```

std::tuple<TransactionID, TxnTimeStamp, TxnTimeStamp> WalManager::GetReplayEntries(StorageMode targe_storage_mode,
                                  ...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `TransactionType`

```

            if (txn->GetTxnType() == TransactionType::kNewCheckpoint) {
                LOG_INFO(fmt::format("Checkpoint begin at {}, cur txn commit_...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `TxnID`

```
                                     txn->CommitTS(),
                                     txn->TxnID()));
                this->SwapWalFile(max_commi...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `TxnState`

```
            }
            TxnState txn_state = txn->GetTxnState();

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `TxnState2Str`

```
                default: {
                    UnrecoverableError(fmt::format("NewTxnManager::Flush: txn state is {}, not committing", TxnState2Str(tx...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `TxnTimeStamp`

```

TxnTimeStamp WalManager::LastCheckpointTS() const {
    std::lock_guard guard(last_ckp_ts_mutex_);
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `targe_storage_mode`

```

std::tuple<TransactionID, TxnTimeStamp, TxnTimeStamp> WalManager::GetReplayEntries(StorageMode targe_storage_mode,
                                  ...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `temp`

```
    {
        auto [temp_wal_info, wal_infos] = WalFile::ParseWalFilenames(wal_dir_);
        if (wal_infos.size() > 1) {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `temp_wal_info`

```
    {
        auto [temp_wal_info, wal_infos] = WalFile::ParseWalFilenames(wal_dir_);
        if (wal_infos.size() > 1) {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `terminate`

```
    if (wal_list.empty()) {
        LOG_INFO(fmt::format("No checkpoint found, terminate replaying WAL"));
        return log_strings;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `than`

```
            if (file_size > cfg_wal_size_threshold_) {
                LOG_INFO(fmt::format("WAL size: {} is larger than threshold: {}", file_size, cf...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `that`

```

    TxnTimeStamp max_checkpoint_ts = 0; // the max commit ts that has been checkpointed
    std::vector<std::shared_ptr<WalEntry>> log_entries;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `thread`

```
    wal_size_ = 0;
    new_flush_thread_ = std::thread([this] { NewFlush(); });
    // checkpoint_thread_ = std::thread([this] { CheckpointTimer(); })...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `threshold`

```

WalManager::WalManager(Storage *storage, std::string wal_dir, std::string data_dir, u64 wal_size_threshold, FlushOptionType flush_option)
    : cfg_w...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `throw`

```
            LOG_CRITICAL(e.what());
            throw e;
        }
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `time`

```

std::vector<std::shared_ptr<std::string>> WalManager::GetDiffWalEntryString(TxnTimeStamp start_timestamp) const {

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `timestamp`

```

std::vector<std::shared_ptr<std::string>> WalManager::GetDiffWalEntryString(TxnTimeStamp start_timestamp) const {

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `too`

```

        // Check if the wal file is too large, swap to a new one.
        try {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `transactions`

```

// Flush is scheduled regularly. It collects a batch of transactions, sync
// wal and do parallel committing. Each sync cost ~1s. Each checkpoint cos...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `true`

```
    bool expected = false;
    bool changed = running_.compare_exchange_strong(expected, true);
    if (!changed)
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `try`

```
import :meta_info;
import :wal_entry;
import :block_index;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `tuple`

```

std::tuple<TxnTimeStamp, i64> WalManager::GetCommitState() {
    std::scoped_lock lock(mutex2_);
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `txn`

```
import :logger;
import :new_txn_manager;
import :new_txn;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `txn_array`

```

void WalManager::SubmitTxn(std::vector<NewTxn *> &txn_array) {
    if (!running_.load()) {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `txn_batch`

```

    std::deque<NewTxn *> txn_batch{};
    ClusterManager *cluster_manager = nullptr;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `txn_id`

```
            if (txn->GetTxnType() == TransactionType::kNewCheckpoint) {
                LOG_INFO(fmt::format("Checkpoint begin at {}, cur txn commit_t...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `txn_id_`

```
            for (const std::shared_ptr<WalCmd> &cmd : entry->cmds_) {
                LOG_TRACE(fmt::format("TXN: {}, WAL CMD: {}", entry->txn_id_, cm...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `txn_mgr`

```
    // Notify txn manager to stop.
    if (NewTxnManager *new_txn_mgr = storage_->new_txn_manager(); new_txn_mgr) {
        new_txn_mgr->Stop();
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `txn_state`

```
import :cluster_manager;
import :txn_state;
import :meta_info;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)


## U

### `UNCOMMIT_TS`

```
      storage_(storage), running_(false), flush_option_(flush_option), last_ckp_wal_size_(0), checkpoint_in_progress_(false),
      last_ckp_ts_(UNCOM...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `Unreachable`

```
            default: {
                UnrecoverableError("Unreachable branch");
            }
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (!ofs_.is_open()) {
        UnrecoverableError(fmt::format("Failed to open wal file: {}", wal_path_));
    }
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `UnrecoverableException`

```
            LOG_ERROR(e.what());
        } catch (UnrecoverableException &e) {
            LOG_CRITICAL(e.what());
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `UnsetCheckpoint`

```

bool WalManager::UnsetCheckpoint() {
    bool expect = true;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `UpdateCommitState`

```

            UpdateCommitState(entry->commit_ts_, wal_size_ + act_size);
        }
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `u64`

```

WalManager::WalManager(Storage *storage, std::string wal_dir, std::string data_dir, u64 wal_size_threshold, FlushOptionType flush_option)
    : cfg_w...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `unexpected`

```
            if (wal_entry.get() == nullptr) {
                UnrecoverableError("Found unexpected bad wal entry");
            }
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `unique_ptr`

```

        std::unique_ptr<NewTxn> replay_txn = txn_mgr->BeginReplayTxn(replay_entry);
        for (const auto &cmd : replay_entry->cmds_) {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `VirtualStore`

```
        return;
    if (!VirtualStore::Exists(wal_dir_)) {
        VirtualStore::MakeDirectory(wal_dir_);
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `variable`

```

    // pop all the entries in the queue. and notify the condition variable.
    new_wait_flush_.Enqueue(nullptr);
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `vector`

```

void WalManager::SubmitTxn(std::vector<NewTxn *> &txn_array) {
    if (!running_.load()) {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `virtual_store`

```
import :storage;
import :virtual_store;
import :infinity_context;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `void`

```

void WalManager::Start() {
    LOG_INFO("WAL manager is starting...");
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)


## W

### `WAL`

```
void WalManager::Start() {
    LOG_INFO("WAL manager is starting...");
    bool expected = false;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `Wal`

```

WalManager::WalManager(Storage *storage, std::string wal_dir, std::string data_dir, u64 wal_size_threshold, FlushOptionType flush_option)
    : cfg_w...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `WalCmd`

```

            WalCmdCheckpoint *checkpoint_cmd = nullptr;
            if (wal_entry->IsCheckPoint(checkpoint_cmd)) {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `WalCmdCheckpoint`

```

            WalCmdCheckpoint *checkpoint_cmd = nullptr;
            if (wal_entry->IsCheckPoint(checkpoint_cmd)) {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `WalCmdCheckpointV2`

```
                if (cmd->GetType() == WalCommandType::CHECKPOINT_V2) {
                    auto checkpoint_cmd = static_cast<WalCmdCheckpointV2 *>(cmd...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `WalCommandType`

```
            if (wal_entry->IsCheckPoint(cmd)) {
                if (cmd->GetType() == WalCommandType::CHECKPOINT_V2) {
                    auto checkp...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `WalEntry`

```

std::vector<std::shared_ptr<std::string>> WalManager::GetDiffWalEntryString(TxnTimeStamp start_timestamp) const {

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `WalFile`

```
WalManager::WalManager(Storage *storage, std::string wal_dir, std::string data_dir, u64 wal_size_threshold, FlushOptionType flush_option)
    : cfg_wa...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `WalFileInfo`

```
        if (wal_infos.size() > 1) {
            std::sort(wal_infos.begin(), wal_infos.end(), [](const WalFileInfo &a, const WalFileInfo &b) {
       ...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `WalFilename`

```
WalManager::WalManager(Storage *storage, std::string wal_dir, std::string data_dir, u64 wal_size_threshold, FlushOptionType flush_option)
    : cfg_wa...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `WalListIterator`

```
        // if no checkpoint, max_checkpoint_ts is 0
        WalListIterator iterator(wal_list);
        // phase 1: find the max commit ts and catalog...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `WalManager`

```

WalManager::WalManager(Storage *storage, std::string wal_dir, std::string data_dir, u64 wal_size_threshold, FlushOptionType flush_option)
    : cfg_w...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `When`

```
 * Just rename the current wal file to a new one, and create a new wal file with
 * the original name. So we only focus on the current wal file: wal.l...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `WriteAdv`

```
        char *ptr = buf_ptr->data();
        log_entry->WriteAdv(ptr);
        i32 act_size = ptr - buf_ptr->data();
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `wal`

```

module infinity_core:wal_manager.impl;

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `wal_dir`

```

WalManager::WalManager(Storage *storage, std::string wal_dir, std::string data_dir, u64 wal_size_threshold, FlushOptionType flush_option)
    : cfg_w...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `wal_dir_`

```
WalManager::WalManager(Storage *storage, std::string wal_dir, std::string data_dir, u64 wal_size_threshold, FlushOptionType flush_option)
    : cfg_wa...
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `wal_entries`

```
std::vector<std::shared_ptr<WalEntry>> WalManager::CollectWalEntries() const {
    std::vector<std::shared_ptr<WalEntry>> wal_entries;

```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `wal_entry`

```
import :meta_info;
import :wal_entry;
import :block_index;
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)

### `wal_info`

```
    {
        auto [temp_wal_info, wal_infos] = WalFile::ParseWalFilenames(wal_dir_);
        if (wal_infos.size() > 1) {
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](wal_manager_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
