# Keywords Index: new_txn_manager.cppm

**Source:** `src/storage/new_txn/new_txn_manager.cppm`
**Total Keywords:** 291

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `ActiveTxnCount`

```

    size_t ActiveTxnCount();

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `AddCheckpointInfo`

```

    void AddCheckpointInfo(std::shared_ptr<TxnCheckpointInfo> ckp_info);
    std::vector<std::shared_ptr<TxnCheckpointInfo>> GetCheckpointInfoList() ...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `AddCleanInfo`

```

    void AddCleanInfo(std::shared_ptr<TxnCleanInfo> ckp_info);
    std::vector<std::shared_ptr<TxnCleanInfo>> GetCleanInfoList() const;
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `AddCompactInfo`

```

    void AddCompactInfo(std::shared_ptr<TxnCompactInfo> ckp_info);
    std::vector<std::shared_ptr<TxnCompactInfo>> GetCompactInfoList() const;
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `AddImportInfo`

```

    void AddImportInfo(std::shared_ptr<TxnImportInfo> ckp_info);
    std::vector<std::shared_ptr<TxnImportInfo>> GetImportInfoList() const;
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `AddOptimizeInfo`

```

    void AddOptimizeInfo(std::shared_ptr<TxnOptimizeInfo> ckp_info);
    std::vector<std::shared_ptr<TxnOptimizeInfo>> GetOptimizeInfoList() const;
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `AddTaskInfo`

```
    // Background task info list
    void AddTaskInfo(std::shared_ptr<BGTaskInfo> task_info);
    std::vector<std::shared_ptr<BGTaskInfo>> GetTaskInfo...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `Also`

```
private:
    // Also protected by locker_, to contain append / import / create index / dump mem index txn.
    std::map<TxnTimeStamp, std::shared_ptr<...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `allocator_map_`

```
    // Also protected by locker_, to contain append / import / create index / dump mem index txn.
    std::map<TxnTimeStamp, std::shared_ptr<TxnAlloca...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `append`

```
private:
    // Also protected by locker_, to contain append / import / create index / dump mem index txn.
    std::map<TxnTimeStamp, std::shared_ptr<...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `atomic_bool`

```
    // For stop the txn manager
    std::atomic_bool is_running_{false};

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `atomic_uint64_t`

```

    std::atomic_uint64_t total_committed_txn_count_{0};
    std::atomic_uint64_t total_rollbacked_txn_count_{0};
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `BGTaskInfo`

```
struct TxnContext;
struct BGTaskInfo;
struct TxnInfo;
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `Background`

```

    // Background task info list
    void AddTaskInfo(std::shared_ptr<BGTaskInfo> task_info);
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `BeginRecoveryTxn`

```
    std::unique_ptr<NewTxn> BeginReplayTxn(const std::shared_ptr<WalEntry> &replay_entries);
    std::unique_ptr<NewTxn> BeginRecoveryTxn();

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `BeginReplayTxn`

```
    NewTxn *BeginTxn(std::unique_ptr<std::string> txn_text, TransactionType txn_type);
    std::unique_ptr<NewTxn> BeginReplayTxn(const std::shared_pt...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `BeginTxn`

```

    std::shared_ptr<NewTxn> BeginTxnShared(std::unique_ptr<std::string> txn_text, TransactionType txn_type);
    NewTxn *BeginTxn(std::unique_ptr<std...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `BeginTxnShared`

```

    std::shared_ptr<NewTxn> BeginTxnShared(std::unique_ptr<std::string> txn_text, TransactionType txn_type);
    NewTxn *BeginTxn(std::unique_ptr<std...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `BufferManager`

```

    BufferManager *GetBufferMgr() const { return buffer_mgr_; }

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `begin`

```

    void CleanupTxnBottomNolock(TransactionID txn_id, TxnTimeStamp begin_ts);

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `begin_ts`

```

    void CleanupTxnBottomNolock(TransactionID txn_id, TxnTimeStamp begin_ts);

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `begin_txn_map_`

```

    std::map<TxnTimeStamp, u64> begin_txn_map_{};                     // Used for clean up TS and txn conflict check txns
    std::map<TxnTimeStamp, ...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `bool`

```

    bool CheckConflict1(NewTxn *txn, std::string &conflict_reason, bool &retry_query);
    void SaveOrResetMetaCacheForReadTxn(NewTxn *txn);
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `bottom_txns_`

```
    std::map<TxnTimeStamp, std::shared_ptr<NewTxn>> check_txn_map_{}; // sorted by commit ts
    std::map<TxnTimeStamp, std::shared_ptr<NewTxn>> botto...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `buffer_manager`

```

import :buffer_manager;
import :txn_state;
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `buffer_mgr_`

```

    BufferManager *GetBufferMgr() const { return buffer_mgr_; }

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `CheckConflict1`

```

    bool CheckConflict1(NewTxn *txn, std::string &conflict_reason, bool &retry_query);
    void SaveOrResetMetaCacheForReadTxn(NewTxn *txn);
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `CleanupTxn`

```

    void CleanupTxn(NewTxn *txn);

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `CleanupTxnBottomNolock`

```

    void CleanupTxnBottomNolock(TransactionID txn_id, TxnTimeStamp begin_ts);

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `CollectInfo`

```
public:
    void CollectInfo(NewTxn *txn);

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `CommitBottom`

```

    void CommitBottom(NewTxn *txn);
    void CommitKVInstance(NewTxn *txn);
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `CommitKVInstance`

```
    void CommitBottom(NewTxn *txn);
    void CommitKVInstance(NewTxn *txn);

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `CommitReplayTxn`

```
    Status CommitTxn(NewTxn *txn, TxnTimeStamp *commit_ts_ptr = nullptr);
    void CommitReplayTxn(NewTxn *txn);

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `CommitTxn`

```
    //[[nodiscard]]
    Status CommitTxn(NewTxn *txn, TxnTimeStamp *commit_ts_ptr = nullptr);
    void CommitReplayTxn(NewTxn *txn);
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `CurrentTS`

```

    // TxnTimeStamp GetCurrentTS();

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `check`

```

    std::map<TxnTimeStamp, u64> begin_txn_map_{};                     // Used for clean up TS and txn conflict check txns
    std::map<TxnTimeStamp, ...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `check_txn_map_`

```
    std::map<TxnTimeStamp, u64> begin_txn_map_{};                     // Used for clean up TS and txn conflict check txns
    std::map<TxnTimeStamp, s...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `checkpoint_info_lock_`

```

    mutable std::mutex checkpoint_info_lock_{};
    std::deque<std::shared_ptr<TxnCheckpointInfo>> ckp_info_list_{};
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `ckp`

```
struct TxnInfo;
struct TxnCheckpointInfo;
struct TxnCompactInfo;
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `ckp_begin_ts_`

```
    TxnTimeStamp last_commit_ts_{};           // record last commit ts, used for conflict check
    TxnTimeStamp ckp_begin_ts_ = UNCOMMIT_TS; // curre...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `ckp_info`

```

    void AddCheckpointInfo(std::shared_ptr<TxnCheckpointInfo> ckp_info);
    std::vector<std::shared_ptr<TxnCheckpointInfo>> GetCheckpointInfoList() ...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `ckp_info_list_`

```
    mutable std::mutex checkpoint_info_lock_{};
    std::deque<std::shared_ptr<TxnCheckpointInfo>> ckp_info_list_{};

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `class`

```

class TxnAllocator;
class TxnAllocatorTask;
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `clean`

```

    std::map<TxnTimeStamp, u64> begin_txn_map_{};                     // Used for clean up TS and txn conflict check txns
    std::map<TxnTimeStamp, ...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `clean_info_list_`

```
    mutable std::mutex clean_info_lock_{};
    std::deque<std::shared_ptr<TxnCleanInfo>> clean_info_list_{};
};
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `clean_info_lock_`

```

    mutable std::mutex clean_info_lock_{};
    std::deque<std::shared_ptr<TxnCleanInfo>> clean_info_list_{};
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `commit`

```
    //[[nodiscard]]
    Status CommitTxn(NewTxn *txn, TxnTimeStamp *commit_ts_ptr = nullptr);
    void CommitReplayTxn(NewTxn *txn);
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `commit_ts`

```
    //[[nodiscard]]
    Status CommitTxn(NewTxn *txn, TxnTimeStamp *commit_ts_ptr = nullptr);
    void CommitReplayTxn(NewTxn *txn);
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `commit_ts_ptr`

```
    //[[nodiscard]]
    Status CommitTxn(NewTxn *txn, TxnTimeStamp *commit_ts_ptr = nullptr);
    void CommitReplayTxn(NewTxn *txn);
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `compact_info_list_`

```
    mutable std::mutex compact_info_lock_{};
    std::deque<std::shared_ptr<TxnCompactInfo>> compact_info_list_{};

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `compact_info_lock_`

```

    mutable std::mutex compact_info_lock_{};
    std::deque<std::shared_ptr<TxnCompactInfo>> compact_info_list_{};
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `conflict`

```

    bool CheckConflict1(NewTxn *txn, std::string &conflict_reason, bool &retry_query);
    void SaveOrResetMetaCacheForReadTxn(NewTxn *txn);
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `conflict_reason`

```

    bool CheckConflict1(NewTxn *txn, std::string &conflict_reason, bool &retry_query);
    void SaveOrResetMetaCacheForReadTxn(NewTxn *txn);
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `const`

```
    NewTxn *BeginTxn(std::unique_ptr<std::string> txn_text, TransactionType txn_type);
    std::unique_ptr<NewTxn> BeginReplayTxn(const std::shared_pt...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `contain`

```
private:
    // Also protected by locker_, to contain append / import / create index / dump mem index txn.
    std::map<TxnTimeStamp, std::shared_ptr<...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `create`

```
private:
    // Also protected by locker_, to contain append / import / create index / dump mem index txn.
    std::map<TxnTimeStamp, std::shared_ptr<...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `current`

```

    TransactionID current_transaction_id() const {
        std::lock_guard guard(locker_);
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `current_transaction_id`

```

    TransactionID current_transaction_id() const {
        std::lock_guard guard(locker_);
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `current_transaction_id_`

```
        std::lock_guard guard(locker_);
        return current_transaction_id_;
    }
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `current_ts_`

```
        std::lock_guard guard(locker_);
        return current_ts_;
    }
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)


## D

### `default_values`

```
import :txn_state;
import :default_values;
import :status;
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `deque`

```
    std::unordered_map<TransactionID, std::shared_ptr<NewTxn>> txn_map_{};
    std::deque<std::shared_ptr<TxnContext>> txn_context_histories_{};

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `dump`

```
private:
    // Also protected by locker_, to contain append / import / create index / dump mem index txn.
    std::map<TxnTimeStamp, std::shared_ptr<...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `explicit`

```
public:
    explicit NewTxnManager(Storage *storage, KVStore *kv_store, TxnTimeStamp start_ts);

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `export`

```

export module infinity_core:new_txn_manager;

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)


## F

### `For`

```
    bool CheckConflict1(NewTxn *txn, std::string &conflict_reason, bool &retry_query);
    void SaveOrResetMetaCacheForReadTxn(NewTxn *txn);

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `false`

```
    // For stop the txn manager
    std::atomic_bool is_running_{false};

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `follower`

```
public:
    // Only used by follower and learner when received the replicated log from leader
    void SetStartTS(TxnTimeStamp new_start_ts) {
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `from`

```
public:
    // Only used by follower and learner when received the replicated log from leader
    void SetStartTS(TxnTimeStamp new_start_ts) {
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `function`

```

    // This function is only used for unit test.
    void SetNewSystemTS(TxnTimeStamp new_system_ts);
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)


## G

### `GetBufferMgr`

```

    BufferManager *GetBufferMgr() const { return buffer_mgr_; }

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `GetCheckCandidateTxns`

```

    std::vector<std::shared_ptr<NewTxn>> GetCheckCandidateTxns(NewTxn *this_txn);

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `GetCheckpointInfoList`

```
    void AddCheckpointInfo(std::shared_ptr<TxnCheckpointInfo> ckp_info);
    std::vector<std::shared_ptr<TxnCheckpointInfo>> GetCheckpointInfoList() c...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `GetCleanInfoList`

```
    void AddCleanInfo(std::shared_ptr<TxnCleanInfo> ckp_info);
    std::vector<std::shared_ptr<TxnCleanInfo>> GetCleanInfoList() const;

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `GetCompactInfoList`

```
    void AddCompactInfo(std::shared_ptr<TxnCompactInfo> ckp_info);
    std::vector<std::shared_ptr<TxnCompactInfo>> GetCompactInfoList() const;

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `GetCurrentTS`

```

    // TxnTimeStamp GetCurrentTS();

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `GetImportInfoList`

```
    void AddImportInfo(std::shared_ptr<TxnImportInfo> ckp_info);
    std::vector<std::shared_ptr<TxnImportInfo>> GetImportInfoList() const;

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `GetOldestAliveTS`

```

    TxnTimeStamp GetOldestAliveTS();

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `GetOptimizeInfoList`

```
    void AddOptimizeInfo(std::shared_ptr<TxnOptimizeInfo> ckp_info);
    std::vector<std::shared_ptr<TxnOptimizeInfo>> GetOptimizeInfoList() const;

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `GetReadCommitTS`

```

    TxnTimeStamp GetReadCommitTS(NewTxn *txn);

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `GetSystemCachePtr`

```

    SystemCache *GetSystemCachePtr() const;

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `GetTaskInfoList`

```
    void AddTaskInfo(std::shared_ptr<BGTaskInfo> task_info);
    std::vector<std::shared_ptr<BGTaskInfo>> GetTaskInfoList() const;

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `GetTxnContextHistories`

```

    std::vector<std::shared_ptr<TxnContext>> GetTxnContextHistoriesNoLock() const;
    std::vector<std::shared_ptr<TxnContext>> GetTxnContextHistorie...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `GetTxnContextHistoriesNoLock`

```

    std::vector<std::shared_ptr<TxnContext>> GetTxnContextHistoriesNoLock() const;
    std::vector<std::shared_ptr<TxnContext>> GetTxnContextHistorie...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `GetTxnInfoArray`

```

    std::vector<TxnInfo> GetTxnInfoArray() const;

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `GetTxnInfoByID`

```

    std::unique_ptr<TxnInfo> GetTxnInfoByID(TransactionID txn_id) const;

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `GetWriteCommitTS`

```

    TxnTimeStamp GetWriteCommitTS(std::shared_ptr<NewTxn> txn);

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `guard`

```
    TransactionID current_transaction_id() const {
        std::lock_guard guard(locker_);
        return current_transaction_id_;
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)


## H

### `happening`

```
    TxnTimeStamp last_commit_ts_{};           // record last commit ts, used for conflict check
    TxnTimeStamp ckp_begin_ts_ = UNCOMMIT_TS; // curre...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `IncreaseCommittedTxnCount`

```

    void IncreaseCommittedTxnCount() { ++total_committed_txn_count_; }

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `IncreaseRollbackedTxnCount`

```

    void IncreaseRollbackedTxnCount() { ++total_rollbacked_txn_count_; }

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `import`

```

import :buffer_manager;
import :txn_state;
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `import_info_list_`

```
    mutable std::mutex import_info_lock_{};
    std::deque<std::shared_ptr<TxnImportInfo>> import_info_list_{};

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `import_info_lock_`

```

    mutable std::mutex import_info_lock_{};
    std::deque<std::shared_ptr<TxnImportInfo>> import_info_list_{};
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `index`

```
private:
    // Also protected by locker_, to contain append / import / create index / dump mem index txn.
    std::map<TxnTimeStamp, std::shared_ptr<...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `infinity`

```

export module infinity_core:new_txn_manager;

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:new_txn_manager;

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `info`

```

    // Background task info list
    void AddTaskInfo(std::shared_ptr<BGTaskInfo> task_info);
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `inline`

```

    inline void Lock() { locker_.lock(); }

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `integer`

```
    TxnTimeStamp last_commit_ts_{};           // record last commit ts, used for conflict check
    TxnTimeStamp ckp_begin_ts_ = UNCOMMIT_TS; // curre...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `is`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `is_running_`

```
    // For stop the txn manager
    std::atomic_bool is_running_{false};

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `KVStore`

```
class NewTxn;
class KVStore;
struct WalEntry;
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `KeyValueNum`

```

    size_t KeyValueNum() const;

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `kv_store`

```
public:
    explicit NewTxnManager(Storage *storage, KVStore *kv_store, TxnTimeStamp start_ts);

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `kv_store_`

```

    KVStore *kv_store() const { return kv_store_; }

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `LastKVCommitTS`

```

    TxnTimeStamp LastKVCommitTS() const {
        std::lock_guard guard(locker_);
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `Lock`

```

    inline void Lock() { locker_.lock(); }

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `last`

```
        std::lock_guard guard(locker_);
        return last_kv_commit_ts_;
    }
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `last_commit_ts_`

```
    TxnTimeStamp last_kv_commit_ts_{};        // record last kv commit ts, used for conflict check
    TxnTimeStamp last_commit_ts_{};           // re...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `last_kv_commit_ts_`

```
        std::lock_guard guard(locker_);
        return last_kv_commit_ts_;
    }
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `latest_transaction_id`

```

    void SetCurrentTransactionID(TransactionID latest_transaction_id);

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `leader`

```
public:
    // Only used by follower and learner when received the replicated log from leader
    void SetStartTS(TxnTimeStamp new_start_ts) {
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `learner`

```
public:
    // Only used by follower and learner when received the replicated log from leader
    void SetStartTS(TxnTimeStamp new_start_ts) {
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `list`

```

    // Background task info list
    void AddTaskInfo(std::shared_ptr<BGTaskInfo> task_info);
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `lock`

```

    inline void Lock() { locker_.lock(); }

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `lock_guard`

```
    TransactionID current_transaction_id() const {
        std::lock_guard guard(locker_);
        return current_transaction_id_;
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `locker_`

```

    inline void Lock() { locker_.lock(); }

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `log`

```
private:
    void UpdateCatalogCache(NewTxn *txn);

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)


## M

### `manager`

```

export module infinity_core:new_txn_manager;

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `map`

```

    std::unordered_map<TransactionID, std::shared_ptr<NewTxn>> txn_map_{};
    std::deque<std::shared_ptr<TxnContext>> txn_context_histories_{};
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `maximum`

```
    TxnTimeStamp last_commit_ts_{};           // record last commit ts, used for conflict check
    TxnTimeStamp ckp_begin_ts_ = UNCOMMIT_TS; // curre...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `mem`

```
private:
    // Also protected by locker_, to contain append / import / create index / dump mem index txn.
    std::map<TxnTimeStamp, std::shared_ptr<...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `module`

```

export module infinity_core:new_txn_manager;

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `mutable`

```
private:
    mutable std::mutex locker_{};
    Storage *storage_{};
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `mutex`

```
private:
    mutable std::mutex locker_{};
    Storage *storage_{};
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)


## N

### `NewTxn`

```
class Storage;
class NewTxn;
class KVStore;
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `NewTxnManager`

```

export class NewTxnManager {
public:
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `new`

```

export module infinity_core:new_txn_manager;

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `new_start_ts`

```
    // Only used by follower and learner when received the replicated log from leader
    void SetStartTS(TxnTimeStamp new_start_ts) {
        std::lo...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `new_system_ts`

```
    // This function is only used for unit test.
    void SetNewSystemTS(TxnTimeStamp new_system_ts);

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `new_txn_manager`

```

export module infinity_core:new_txn_manager;

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `next`

```
    TransactionID current_transaction_id_{0}; // The current transaction id, used for new txn
    TxnTimeStamp current_ts_{};               // The nex...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `nodiscard`

```

    //[[nodiscard]]
    Status CommitTxn(NewTxn *txn, TxnTimeStamp *commit_ts_ptr = nullptr);
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `nullptr`

```
    //[[nodiscard]]
    Status CommitTxn(NewTxn *txn, TxnTimeStamp *commit_ts_ptr = nullptr);
    void CommitReplayTxn(NewTxn *txn);
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)


## O

### `Only`

```
public:
    // Only used by follower and learner when received the replicated log from leader
    void SetStartTS(TxnTimeStamp new_start_ts) {
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `only`

```

    // This function is only used for unit test.
    void SetNewSystemTS(TxnTimeStamp new_system_ts);
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `optimize_info_list_`

```
    mutable std::mutex optimize_info_lock_{};
    std::deque<std::shared_ptr<TxnOptimizeInfo>> optimize_info_list_{};

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `optimize_info_lock_`

```

    mutable std::mutex optimize_info_lock_{};
    std::deque<std::shared_ptr<TxnOptimizeInfo>> optimize_info_list_{};
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)


## P

### `PrepareCommitTS`

```

    TxnTimeStamp PrepareCommitTS() const {
        std::lock_guard guard(locker_);
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `PrintAllDroppedKeys`

```

    void PrintAllDroppedKeys() const;

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `PrintAllKeyValue`

```

    void PrintAllKeyValue() const;

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `PrintPMKeyValue`

```

    void PrintPMKeyValue() const;

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `prepare_commit_ts_`

```
        std::lock_guard guard(locker_);
        return prepare_commit_ts_;
    }
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `private`

```

private:
    void UpdateCatalogCache(NewTxn *txn);
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `protected`

```
private:
    // Also protected by locker_, to contain append / import / create index / dump mem index txn.
    std::map<TxnTimeStamp, std::shared_ptr<...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `public`

```
export class NewTxnManager {
public:
    explicit NewTxnManager(Storage *storage, KVStore *kv_store, TxnTimeStamp start_ts);
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)


## R

### `RemoveMapElementForRollbackNoLock`

```

    void RemoveMapElementForRollbackNoLock(TxnTimeStamp commit_ts, NewTxn *txn_ptr);

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `RollBackTxn`

```

    Status RollBackTxn(NewTxn *txn);

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `received`

```
public:
    // Only used by follower and learner when received the replicated log from leader
    void SetStartTS(TxnTimeStamp new_start_ts) {
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `record`

```
    TxnTimeStamp prepare_commit_ts_{};
    TxnTimeStamp last_kv_commit_ts_{};        // record last kv commit ts, used for conflict check
    TxnTimeS...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `replay_entries`

```
    NewTxn *BeginTxn(std::unique_ptr<std::string> txn_text, TransactionType txn_type);
    std::unique_ptr<NewTxn> BeginReplayTxn(const std::shared_pt...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `replicated`

```
public:
    // Only used by follower and learner when received the replicated log from leader
    void SetStartTS(TxnTimeStamp new_start_ts) {
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `retry_query`

```

    bool CheckConflict1(NewTxn *txn, std::string &conflict_reason, bool &retry_query);
    void SaveOrResetMetaCacheForReadTxn(NewTxn *txn);
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `return`

```

    BufferManager *GetBufferMgr() const { return buffer_mgr_; }

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)


## S

### `SaveOrResetMetaCacheForReadTxn`

```
    bool CheckConflict1(NewTxn *txn, std::string &conflict_reason, bool &retry_query);
    void SaveOrResetMetaCacheForReadTxn(NewTxn *txn);

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `SendToWAL`

```

    void SendToWAL(NewTxn *txn);

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `SetCurrentTransactionID`

```

    void SetCurrentTransactionID(TransactionID latest_transaction_id);

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `SetNewSystemTS`

```
    // This function is only used for unit test.
    void SetNewSystemTS(TxnTimeStamp new_system_ts);

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `SetStartTS`

```
    // Only used by follower and learner when received the replicated log from leader
    void SetStartTS(TxnTimeStamp new_start_ts) {
        std::lo...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `SetSystemCache`

```

    void SetSystemCache(std::unique_ptr<SystemCache> system_cache);

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `Start`

```

    void Start();

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `Status`

```
    //[[nodiscard]]
    Status CommitTxn(NewTxn *txn, TxnTimeStamp *commit_ts_ptr = nullptr);
    void CommitReplayTxn(NewTxn *txn);
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `Stop`

```

    void Stop();

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `Storage`

```
class WalManager;
class Storage;
class NewTxn;
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `SubmitForAllocation`

```

    void SubmitForAllocation(std::shared_ptr<TxnAllocatorTask> txn_allocator_task);

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `SystemCache`

```
struct WalEntry;
class SystemCache;
struct TxnContext;
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `shared_ptr`

```

    std::shared_ptr<NewTxn> BeginTxnShared(std::unique_ptr<std::string> txn_text, TransactionType txn_type);
    NewTxn *BeginTxn(std::unique_ptr<std...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `size_t`

```

    size_t ActiveTxnCount();

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `sorted`

```
    std::map<TxnTimeStamp, u64> begin_txn_map_{};                     // Used for clean up TS and txn conflict check txns
    std::map<TxnTimeStamp, s...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `start_ts`

```
public:
    explicit NewTxnManager(Storage *storage, KVStore *kv_store, TxnTimeStamp start_ts);

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `status`

```
import :default_values;
import :status;

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `std`

```

    std::shared_ptr<NewTxn> BeginTxnShared(std::unique_ptr<std::string> txn_text, TransactionType txn_type);
    NewTxn *BeginTxn(std::unique_ptr<std...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `stop`

```

    // For stop the txn manager
    std::atomic_bool is_running_{false};
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `storage`

```
public:
    explicit NewTxnManager(Storage *storage, KVStore *kv_store, TxnTimeStamp start_ts);

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `storage_`

```
    WalManager *wal_manager() const { return wal_mgr_; }
    Storage *storage() const { return storage_; }

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `string`

```

    std::shared_ptr<NewTxn> BeginTxnShared(std::unique_ptr<std::string> txn_text, TransactionType txn_type);
    NewTxn *BeginTxn(std::unique_ptr<std...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `struct`

```
class KVStore;
struct WalEntry;
class SystemCache;
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `system_cache`

```

    void SetSystemCache(std::unique_ptr<SystemCache> system_cache);

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `system_cache_`

```

    std::shared_ptr<SystemCache> system_cache_{};

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)


## T

### `The`

```

    TransactionID current_transaction_id_{0}; // The current transaction id, used for new txn
    TxnTimeStamp current_ts_{};               // The ne...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `This`

```

    // This function is only used for unit test.
    void SetNewSystemTS(TxnTimeStamp new_system_ts);
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `TransactionID`

```

    std::unique_ptr<TxnInfo> GetTxnInfoByID(TransactionID txn_id) const;

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `TransactionType`

```

    std::shared_ptr<NewTxn> BeginTxnShared(std::unique_ptr<std::string> txn_text, TransactionType txn_type);
    NewTxn *BeginTxn(std::unique_ptr<std...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `TxnAllocator`

```

class TxnAllocator;
class TxnAllocatorTask;
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `TxnAllocatorTask`

```
class TxnAllocator;
class TxnAllocatorTask;
class WalManager;
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `TxnCheckpointInfo`

```
struct TxnInfo;
struct TxnCheckpointInfo;
struct TxnCompactInfo;
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `TxnCleanInfo`

```
struct TxnImportInfo;
struct TxnCleanInfo;

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `TxnCompactInfo`

```
struct TxnCheckpointInfo;
struct TxnCompactInfo;
struct TxnOptimizeInfo;
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `TxnContext`

```
class SystemCache;
struct TxnContext;
struct BGTaskInfo;
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `TxnImportInfo`

```
struct TxnOptimizeInfo;
struct TxnImportInfo;
struct TxnCleanInfo;
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `TxnInfo`

```
struct BGTaskInfo;
struct TxnInfo;
struct TxnCheckpointInfo;
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `TxnOptimizeInfo`

```
struct TxnCompactInfo;
struct TxnOptimizeInfo;
struct TxnImportInfo;
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `TxnTimeStamp`

```
public:
    explicit NewTxnManager(Storage *storage, KVStore *kv_store, TxnTimeStamp start_ts);

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `task`

```

    void SubmitForAllocation(std::shared_ptr<TxnAllocatorTask> txn_allocator_task);

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `task_info`

```
    // Background task info list
    void AddTaskInfo(std::shared_ptr<BGTaskInfo> task_info);
    std::vector<std::shared_ptr<BGTaskInfo>> GetTaskInfo...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `task_info_list_`

```
    mutable std::mutex task_lock_{};
    std::deque<std::shared_ptr<BGTaskInfo>> task_info_list_{};

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `task_lock_`

```
private:
    mutable std::mutex task_lock_{};
    std::deque<std::shared_ptr<BGTaskInfo>> task_info_list_{};
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `test`

```

    // This function is only used for unit test.
    void SetNewSystemTS(TxnTimeStamp new_system_ts);
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `this_txn`

```

    std::vector<std::shared_ptr<NewTxn>> GetCheckCandidateTxns(NewTxn *this_txn);

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `total_committed_txn_count`

```

    void IncreaseCommittedTxnCount() { ++total_committed_txn_count_; }

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `total_committed_txn_count_`

```

    void IncreaseCommittedTxnCount() { ++total_committed_txn_count_; }

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `total_rollbacked_txn_count`

```

    void IncreaseRollbackedTxnCount() { ++total_rollbacked_txn_count_; }

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `total_rollbacked_txn_count_`

```

    void IncreaseRollbackedTxnCount() { ++total_rollbacked_txn_count_; }

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `transaction`

```

    void SetCurrentTransactionID(TransactionID latest_transaction_id);

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `txn`

```

export module infinity_core:new_txn_manager;

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `txn_allocator_`

```

    void SubmitForAllocation(std::shared_ptr<TxnAllocatorTask> txn_allocator_task);

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `txn_allocator_task`

```

    void SubmitForAllocation(std::shared_ptr<TxnAllocatorTask> txn_allocator_task);

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `txn_context_histories_`

```
    std::unordered_map<TransactionID, std::shared_ptr<NewTxn>> txn_map_{};
    std::deque<std::shared_ptr<TxnContext>> txn_context_histories_{};

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `txn_id`

```

    std::unique_ptr<TxnInfo> GetTxnInfoByID(TransactionID txn_id) const;

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `txn_map_`

```

    std::unordered_map<TransactionID, std::shared_ptr<NewTxn>> txn_map_{};
    std::deque<std::shared_ptr<TxnContext>> txn_context_histories_{};
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `txn_ptr`

```

    void RemoveMapElementForRollbackNoLock(TxnTimeStamp commit_ts, NewTxn *txn_ptr);

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `txn_state`

```
import :buffer_manager;
import :txn_state;
import :default_values;
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `txn_text`

```

    std::shared_ptr<NewTxn> BeginTxnShared(std::unique_ptr<std::string> txn_text, TransactionType txn_type);
    NewTxn *BeginTxn(std::unique_ptr<std...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `txn_type`

```

    std::shared_ptr<NewTxn> BeginTxnShared(std::unique_ptr<std::string> txn_text, TransactionType txn_type);
    NewTxn *BeginTxn(std::unique_ptr<std...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `txns`

```

    std::map<TxnTimeStamp, u64> begin_txn_map_{};                     // Used for clean up TS and txn conflict check txns
    std::map<TxnTimeStamp, ...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)


## U

### `UNCOMMIT_TS`

```
    TxnTimeStamp last_commit_ts_{};           // record last commit ts, used for conflict check
    TxnTimeStamp ckp_begin_ts_ = UNCOMMIT_TS; // curre...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `UnLock`

```

    inline void UnLock() { locker_.unlock(); }

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `UpdateCatalogCache`

```
private:
    void UpdateCatalogCache(NewTxn *txn);

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `UpdateTxnBeginTSAndKVInstance`

```

    void UpdateTxnBeginTSAndKVInstance(NewTxn *txn);

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `Used`

```

    std::map<TxnTimeStamp, u64> begin_txn_map_{};                     // Used for clean up TS and txn conflict check txns
    std::map<TxnTimeStamp, ...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `u64`

```

    u64 total_committed_txn_count() const { return total_committed_txn_count_; }

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `unique_ptr`

```

    std::shared_ptr<NewTxn> BeginTxnShared(std::unique_ptr<std::string> txn_text, TransactionType txn_type);
    NewTxn *BeginTxn(std::unique_ptr<std...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `unit`

```

    // This function is only used for unit test.
    void SetNewSystemTS(TxnTimeStamp new_system_ts);
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `unlock`

```

    inline void UnLock() { locker_.unlock(); }

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `unordered_map`

```

    std::unordered_map<TransactionID, std::shared_ptr<NewTxn>> txn_map_{};
    std::deque<std::shared_ptr<TxnContext>> txn_context_histories_{};
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `used`

```

    // This function is only used for unit test.
    void SetNewSystemTS(TxnTimeStamp new_system_ts);
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `vector`

```

    std::vector<TxnInfo> GetTxnInfoArray() const;

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `void`

```

    void Start();

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `WalEntry`

```
class KVStore;
struct WalEntry;
class SystemCache;
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `WalManager`

```
class TxnAllocatorTask;
class WalManager;
class Storage;
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `wait_conflict_ck_`

```

    std::map<TxnTimeStamp, NewTxn *> wait_conflict_ck_{}; // sorted by commit ts

```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `wal_manager`

```

    WalManager *wal_manager() const { return wal_mgr_; }
    Storage *storage() const { return storage_; }
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `wal_mgr_`

```

    WalManager *wal_manager() const { return wal_mgr_; }
    Storage *storage() const { return storage_; }
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `when`

```
public:
    // Only used by follower and learner when received the replicated log from leader
    void SetStartTS(TxnTimeStamp new_start_ts) {
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_manager_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
