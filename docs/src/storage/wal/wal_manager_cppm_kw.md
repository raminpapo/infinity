# Keywords Index: wal_manager.cppm

**Source:** `src/storage/wal/wal_manager.cppm`
**Total Keywords:** 201

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `Admin`

```
    kUnInitialized,
    kAdmin,
    kReadable,
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `access`

```

    // TxnManager and Flush thread access following members
    BlockingQueue<NewTxn *> new_wait_flush_{"WalManager"};
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `all`

```
    // Flush is scheduled regularly. It collects a batch of transactions, sync
    // wal and do parallel committing. Each sync cost ~1s. Each checkpo...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `atomic`

```
    // WalManager state
    std::atomic<bool> running_{};
    std::thread new_flush_thread_{};
```

[↑ Back to docs](wal_manager_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `BGTaskProcessor`

```
export class Storage;
class BGTaskProcessor;
class NewTxn;
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `BlockingQueue`

```
    // TxnManager and Flush thread access following members
    BlockingQueue<NewTxn *> new_wait_flush_{"WalManager"};

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `BottomExecutor`

```
class ForceCheckpointTask;
class BottomExecutor;

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `batch`

```

    void SubmitTxn(std::vector<NewTxn *> &txn_batch);

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `blocking_queue`

```

import :blocking_queue;
import :log_file;
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `bool`

```
export struct ReplayWalOptions {
    bool on_startup_;
    bool is_replay_;
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `bottom_executor_`

```
    FlushOptionType flush_option_{FlushOptionType::kOnlyWrite};
    std::unique_ptr<BottomExecutor> bottom_executor_{nullptr};

```

[↑ Back to docs](wal_manager_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `Checkpoint`

```
class NewTxn;
class CheckpointTaskBase;
class ForceCheckpointTask;
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `CheckpointTaskBase`

```
class NewTxn;
class CheckpointTaskBase;
class ForceCheckpointTask;
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `Cleanup`

```

    // Only Checkpoint/Cleanup thread access following members
    mutable std::mutex last_ckp_ts_mutex_{};
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `CollectWalEntries`

```

    std::vector<std::shared_ptr<WalEntry>> CollectWalEntries() const;

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `Concurrent`

```
private:
    // Concurrent writing WAL is disallowed. So put all WAL writing into a queue
    // and do serial writing.
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `case`

```
    switch (storage_mode) {
        case StorageMode::kUnInitialized: {
            return "Uninitialized";
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `cfg_wal_size_threshold_`

```
public:
    u64 cfg_wal_size_threshold_{};

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `checkpoint`

```
    // Flush is scheduled regularly. It collects a batch of transactions, sync
    // wal and do parallel committing. Each sync cost ~1s. Each checkpo...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `checkpoint_in_progress_`

```
    i64 last_ckp_wal_size_{};
    std::atomic<bool> checkpoint_in_progress_{false};

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `class`

```
namespace infinity {
// class FlushOptionType;

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `collects`

```

    // Flush is scheduled regularly. It collects a batch of transactions, sync
    // wal and do parallel committing. Each sync cost ~1s. Each checkp...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `commit_ts`

```

    void SwapWalFile(TxnTimeStamp max_commit_ts, bool error_if_duplicate);

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `committing`

```
    // Flush is scheduled regularly. It collects a batch of transactions, sync
    // wal and do parallel committing. Each sync cost ~1s. Each checkpo...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `const`

```

    void FlushLogByReplication(const std::vector<std::string> &synced_logs, bool on_startup);

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `cost`

```
    // Flush is scheduled regularly. It collects a batch of transactions, sync
    // wal and do parallel committing. Each sync cost ~1s. Each checkpo...
```

[↑ Back to docs](wal_manager_cppm_docs.md)


## D

### `data_dir`

```
    WalManager(Storage *storage, std::string wal_dir, u64 wal_size_threshold, FlushOptionType flush_option);
    WalManager(Storage *storage, std::str...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `data_path`

```
    const std::string &wal_dir() const { return wal_dir_; }
    const std::string &data_path() const { return data_path_; }

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `data_path_`

```
    const std::string &wal_dir() const { return wal_dir_; }
    const std::string &data_path() const { return data_path_; }

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `disallowed`

```
private:
    // Concurrent writing WAL is disallowed. So put all WAL writing into a queue
    // and do serial writing.
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](wal_manager_cppm_docs.md)


## E

### `Each`

```
    // Flush is scheduled regularly. It collects a batch of transactions, sync
    // wal and do parallel committing. Each sync cost ~1s. Each checkpo...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `enum`

```

export enum class StorageMode {
    kUnInitialized,
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `error_if_duplicate`

```

    void SwapWalFile(TxnTimeStamp max_commit_ts, bool error_if_duplicate);

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `export`

```

export module infinity_core:wal_manager;

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_manager_cppm_docs.md)


## F

### `Flush`

```
namespace infinity {
// class FlushOptionType;

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `FlushLogByReplication`

```

    void FlushLogByReplication(const std::vector<std::string> &synced_logs, bool on_startup);

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `FlushOptionType`

```
namespace infinity {
// class FlushOptionType;

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `ForceCheckpointTask`

```
class CheckpointTaskBase;
class ForceCheckpointTask;
class BottomExecutor;
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `false`

```
    i64 last_ckp_wal_size_{};
    std::atomic<bool> checkpoint_in_progress_{false};

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `flush_option`

```
public:
    WalManager(Storage *storage, std::string wal_dir, u64 wal_size_threshold, FlushOptionType flush_option);
    WalManager(Storage *storage, ...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `flush_option_`

```
    std::ofstream ofs_{};
    FlushOptionType flush_option_{FlushOptionType::kOnlyWrite};
    std::unique_ptr<BottomExecutor> bottom_executor_{nullptr...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `following`

```

    // TxnManager and Flush thread access following members
    BlockingQueue<NewTxn *> new_wait_flush_{"WalManager"};
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_manager_cppm_docs.md)


## G

### `GetCommitState`

```
public:
    std::tuple<TxnTimeStamp, i64> GetCommitState();
    void SetLastCkpWalSize(i64 wal_size);
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `GetDiffWalEntryString`

```

    std::vector<std::shared_ptr<std::string>> GetDiffWalEntryString(TxnTimeStamp timestamp) const;
    void UpdateCommitState(TxnTimeStamp commit_ts,...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `GetLastCkpWalSize`

```
private:
    i64 GetLastCkpWalSize();

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `GetReplayEntries`

```

    std::tuple<TransactionID, TxnTimeStamp, TxnTimeStamp> GetReplayEntries(StorageMode targe_storage_mode,
                                          ...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `GetWalFilename`

```

    std::string GetWalFilename() const;

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_manager_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](wal_manager_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `IsCheckpointing`

```
    bool UnsetCheckpoint();
    bool IsCheckpointing() const;

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `i64`

```
    std::vector<std::shared_ptr<std::string>> GetDiffWalEntryString(TxnTimeStamp timestamp) const;
    void UpdateCommitState(TxnTimeStamp commit_ts, ...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `import`

```

import :blocking_queue;
import :log_file;
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `infinity`

```

export module infinity_core:wal_manager;

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:wal_manager;

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `into`

```
private:
    // Concurrent writing WAL is disallowed. So put all WAL writing into a queue
    // and do serial writing.
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `is_replay_`

```
    bool on_startup_;
    bool is_replay_;
    bool sync_from_leader_;
```

[↑ Back to docs](wal_manager_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_manager_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `LastCheckpointTS`

```

    TxnTimeStamp LastCheckpointTS() const;
    void SetLastCheckpointTS(TxnTimeStamp new_last_ckp_ts);
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `last_ckp_ts_`

```
    // Only Checkpoint/Cleanup thread access following members
    mutable std::mutex last_ckp_ts_mutex_{};
    TxnTimeStamp last_ckp_ts_{};
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `last_ckp_ts_mutex_`

```
    // Only Checkpoint/Cleanup thread access following members
    mutable std::mutex last_ckp_ts_mutex_{};
    TxnTimeStamp last_ckp_ts_{};
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `last_ckp_wal_size_`

```
    i64 wal_size_{};
    i64 last_ckp_wal_size_{};
    std::atomic<bool> checkpoint_in_progress_{false};
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `last_swap_wal_ts_`

```
    TxnTimeStamp max_commit_ts_{};
    TxnTimeStamp last_swap_wal_ts_{};
    i64 wal_size_{};
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `log_file`

```
import :blocking_queue;
import :log_file;
import :options;
```

[↑ Back to docs](wal_manager_cppm_docs.md)


## M

### `max_commit_ts`

```

    void SwapWalFile(TxnTimeStamp max_commit_ts, bool error_if_duplicate);

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `max_commit_ts_`

```
    mutable std::mutex mutex2_{};
    TxnTimeStamp max_commit_ts_{};
    TxnTimeStamp last_swap_wal_ts_{};
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `members`

```

    // TxnManager and Flush thread access following members
    BlockingQueue<NewTxn *> new_wait_flush_{"WalManager"};
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `module`

```

export module infinity_core:wal_manager;

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `mutable`

```
    // Flush and Checkpoint threads access following members
    mutable std::mutex mutex2_{};
    TxnTimeStamp max_commit_ts_{};
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `mutex`

```
    // Flush and Checkpoint threads access following members
    mutable std::mutex mutex2_{};
    TxnTimeStamp max_commit_ts_{};
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `mutex2_`

```
    // Flush and Checkpoint threads access following members
    mutable std::mutex mutex2_{};
    TxnTimeStamp max_commit_ts_{};
```

[↑ Back to docs](wal_manager_cppm_docs.md)


## N

### `NewFlush`

```
    // checkpoint for a batch of sync.
    void NewFlush();

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `NewTxn`

```
class BGTaskProcessor;
class NewTxn;
class CheckpointTaskBase;
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `namespace`

```

namespace infinity {
// class FlushOptionType;
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `necessary`

```
    // wal and do parallel committing. Each sync cost ~1s. Each checkpoint cost
    // ~10s. So it's necessary to sync for a batch of transactions, an...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `new_flush_thread_`

```
    std::atomic<bool> running_{};
    std::thread new_flush_thread_{};

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `new_last_ckp_ts`

```
    TxnTimeStamp LastCheckpointTS() const;
    void SetLastCheckpointTS(TxnTimeStamp new_last_ckp_ts);

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `new_wait_flush_`

```
    // TxnManager and Flush thread access following members
    BlockingQueue<NewTxn *> new_wait_flush_{"WalManager"};

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `nullptr`

```
    FlushOptionType flush_option_{FlushOptionType::kOnlyWrite};
    std::unique_ptr<BottomExecutor> bottom_executor_{nullptr};

```

[↑ Back to docs](wal_manager_cppm_docs.md)


## O

### `Only`

```

    // Only Flush thread access following members
    std::ofstream ofs_{};
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `ofs_`

```
    // Only Flush thread access following members
    std::ofstream ofs_{};
    FlushOptionType flush_option_{FlushOptionType::kOnlyWrite};
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `ofstream`

```
    // Only Flush thread access following members
    std::ofstream ofs_{};
    FlushOptionType flush_option_{FlushOptionType::kOnlyWrite};
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `on_startup`

```
export struct ReplayWalOptions {
    bool on_startup_;
    bool is_replay_;
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `on_startup_`

```
export struct ReplayWalOptions {
    bool on_startup_;
    bool is_replay_;
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `options`

```
import :log_file;
import :options;

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](wal_manager_cppm_docs.md)


## P

### `parallel`

```
    // Flush is scheduled regularly. It collects a batch of transactions, sync
    // wal and do parallel committing. Each sync cost ~1s. Each checkpo...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `private`

```

private:
    i64 GetLastCkpWalSize();
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `public`

```
export class WalManager {
public:
    WalManager(Storage *storage, std::string wal_dir, u64 wal_size_threshold, FlushOptionType flush_option);
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `put`

```
private:
    // Concurrent writing WAL is disallowed. So put all WAL writing into a queue
    // and do serial writing.
```

[↑ Back to docs](wal_manager_cppm_docs.md)


## Q

### `queue`

```

import :blocking_queue;
import :log_file;
```

[↑ Back to docs](wal_manager_cppm_docs.md)


## R

### `Readable`

```
    kAdmin,
    kReadable,
    kWritable,
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `ReplayWalEntries`

```

    std::tuple<TransactionID, TxnTimeStamp> ReplayWalEntries(const std::vector<std::shared_ptr<WalEntry>> &replay_entries);

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `ReplayWalOptions`

```

export struct ReplayWalOptions {
    bool on_startup_;
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `regularly`

```

    // Flush is scheduled regularly. It collects a batch of transactions, sync
    // wal and do parallel committing. Each sync cost ~1s. Each checkp...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `replay_entries`

```
    std::tuple<TransactionID, TxnTimeStamp, TxnTimeStamp> GetReplayEntries(StorageMode targe_storage_mode,
                                           ...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `return`

```
        case StorageMode::kUnInitialized: {
            return "Uninitialized";
        }
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `running_`

```
    // WalManager state
    std::atomic<bool> running_{};
    std::thread new_flush_thread_{};
```

[↑ Back to docs](wal_manager_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `SetCheckpointing`

```

    bool SetCheckpointing();
    bool UnsetCheckpoint();
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `SetLastCheckpointTS`

```
    TxnTimeStamp LastCheckpointTS() const;
    void SetLastCheckpointTS(TxnTimeStamp new_last_ckp_ts);

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `SetLastCkpWalSize`

```
    std::tuple<TxnTimeStamp, i64> GetCommitState();
    void SetLastCkpWalSize(i64 wal_size);

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `Start`

```

    void Start();

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `Stop`

```

    void Stop();

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `Storage`

```

export class Storage;
class BGTaskProcessor;
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `StorageMode`

```

export enum class StorageMode {
    kUnInitialized,
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `SubmitTxn`

```

    void SubmitTxn(std::vector<NewTxn *> &txn_batch);

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `SwapWalFile`

```

    void SwapWalFile(TxnTimeStamp max_commit_ts, bool error_if_duplicate);

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `scheduled`

```

    // Flush is scheduled regularly. It collects a batch of transactions, sync
    // wal and do parallel committing. Each sync cost ~1s. Each checkp...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `serial`

```
    // Concurrent writing WAL is disallowed. So put all WAL writing into a queue
    // and do serial writing.
    std::string wal_dir_{};
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `shared_ptr`

```
    std::tuple<TransactionID, TxnTimeStamp, TxnTimeStamp> GetReplayEntries(StorageMode targe_storage_mode,
                                           ...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `state`

```

    // WalManager state
    std::atomic<bool> running_{};
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `std`

```

export std::string ToString(StorageMode storage_mode) {
    switch (storage_mode) {
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `storage`

```

export std::string ToString(StorageMode storage_mode) {
    switch (storage_mode) {
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `storage_`

```

export std::string ToString(StorageMode storage_mode) {
    switch (storage_mode) {
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `storage_mode`

```

export std::string ToString(StorageMode storage_mode) {
    switch (storage_mode) {
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `string`

```

export std::string ToString(StorageMode storage_mode) {
    switch (storage_mode) {
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `struct`

```

struct WalEntry;

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `switch`

```
export std::string ToString(StorageMode storage_mode) {
    switch (storage_mode) {
        case StorageMode::kUnInitialized: {
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `sync`

```
    bool is_replay_;
    bool sync_from_leader_;
};
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `sync_from_leader_`

```
    bool is_replay_;
    bool sync_from_leader_;
};
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `synced_logs`

```

    void FlushLogByReplication(const std::vector<std::string> &synced_logs, bool on_startup);

```

[↑ Back to docs](wal_manager_cppm_docs.md)


## T

### `ToString`

```

export std::string ToString(StorageMode storage_mode) {
    switch (storage_mode) {
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `TransactionID`

```

    std::tuple<TransactionID, TxnTimeStamp, TxnTimeStamp> GetReplayEntries(StorageMode targe_storage_mode,
                                          ...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `TxnManager`

```

    // TxnManager and Flush thread access following members
    BlockingQueue<NewTxn *> new_wait_flush_{"WalManager"};
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `TxnTimeStamp`

```

    void SwapWalFile(TxnTimeStamp max_commit_ts, bool error_if_duplicate);

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `targe_storage_mode`

```

    std::tuple<TransactionID, TxnTimeStamp, TxnTimeStamp> GetReplayEntries(StorageMode targe_storage_mode,
                                          ...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `thread`

```
    std::atomic<bool> running_{};
    std::thread new_flush_thread_{};

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `threads`

```

    // Flush and Checkpoint threads access following members
    mutable std::mutex mutex2_{};
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `timestamp`

```

    std::vector<std::shared_ptr<std::string>> GetDiffWalEntryString(TxnTimeStamp timestamp) const;
    void UpdateCommitState(TxnTimeStamp commit_ts,...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `transactions`

```

    // Flush is scheduled regularly. It collects a batch of transactions, sync
    // wal and do parallel committing. Each sync cost ~1s. Each checkp...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `tuple`

```

    std::tuple<TransactionID, TxnTimeStamp, TxnTimeStamp> GetReplayEntries(StorageMode targe_storage_mode,
                                          ...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `txn_batch`

```

    void SubmitTxn(std::vector<NewTxn *> &txn_batch);

```

[↑ Back to docs](wal_manager_cppm_docs.md)


## U

### `Uninitialized`

```
        case StorageMode::kUnInitialized: {
            return "Uninitialized";
        }
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `UnsetCheckpoint`

```
    bool SetCheckpointing();
    bool UnsetCheckpoint();
    bool IsCheckpointing() const;
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `UpdateCommitState`

```
    std::vector<std::shared_ptr<std::string>> GetDiffWalEntryString(TxnTimeStamp timestamp) const;
    void UpdateCommitState(TxnTimeStamp commit_ts, ...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `u64`

```
public:
    WalManager(Storage *storage, std::string wal_dir, u64 wal_size_threshold, FlushOptionType flush_option);
    WalManager(Storage *storage, ...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `unique_ptr`

```
    FlushOptionType flush_option_{FlushOptionType::kOnlyWrite};
    std::unique_ptr<BottomExecutor> bottom_executor_{nullptr};

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_manager_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `vector`

```

    void SubmitTxn(std::vector<NewTxn *> &txn_batch);

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `void`

```

    void Start();

```

[↑ Back to docs](wal_manager_cppm_docs.md)


## W

### `WAL`

```
private:
    // Concurrent writing WAL is disallowed. So put all WAL writing into a queue
    // and do serial writing.
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `WalEntry`

```

struct WalEntry;

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `WalManager`

```

export class WalManager {
public:
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `Writable`

```
    kReadable,
    kWritable,
};
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `wal`

```

export module infinity_core:wal_manager;

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `wal_dir`

```
public:
    WalManager(Storage *storage, std::string wal_dir, u64 wal_size_threshold, FlushOptionType flush_option);
    WalManager(Storage *storage, ...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `wal_dir_`

```

    const std::string &wal_dir() const { return wal_dir_; }
    const std::string &data_path() const { return data_path_; }
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `wal_manager`

```

export module infinity_core:wal_manager;

```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `wal_path_`

```
    std::string wal_dir_{};
    std::string wal_path_{};
    std::string data_path_{};
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `wal_size`

```
public:
    WalManager(Storage *storage, std::string wal_dir, u64 wal_size_threshold, FlushOptionType flush_option);
    WalManager(Storage *storage, ...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `wal_size_`

```
public:
    WalManager(Storage *storage, std::string wal_dir, u64 wal_size_threshold, FlushOptionType flush_option);
    WalManager(Storage *storage, ...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `wal_size_threshold`

```
public:
    WalManager(Storage *storage, std::string wal_dir, u64 wal_size_threshold, FlushOptionType flush_option);
    WalManager(Storage *storage, ...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](wal_manager_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](wal_manager_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_manager_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
