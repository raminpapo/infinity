# Keywords Index: bg_task_impl.cpp

**Source:** `src/storage/bg_task/bg_task_impl.cpp`
**Total Keywords:** 190

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `AddTaskInfo`

```
            }
            new_txn_mgr->AddTaskInfo(bg_task_info);
        }
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `AppendMemIndexBatch`

```

void AppendMemIndexBatch::InsertTask(AppendMemIndexTask *task) {
    append_tasks_.emplace_back(task);
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `AppendMemIndexTask`

```

AppendMemIndexTask::AppendMemIndexTask(const std::shared_ptr<MemIndex> &mem_index,
                                       const std::shared_ptr<Colum...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `append_tasks_`

```
void AppendMemIndexBatch::InsertTask(AppendMemIndexTask *task) {
    append_tasks_.emplace_back(task);
    std::unique_lock lock(mtx_);
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `auto`

```
Status NewCheckpointTask::ExecuteWithNewTxn() {
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    auto new_txn_sha...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `BGTask`

```
        if (ckp_idx_store != nullptr) {
            std::shared_ptr<BGTaskInfo> bg_task_info = std::make_shared<BGTaskInfo>(BGTaskType::kCheckpoint);
...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `BGTaskInfo`

```
        if (ckp_idx_store != nullptr) {
            std::shared_ptr<BGTaskInfo> bg_task_info = std::make_shared<BGTaskInfo>(BGTaskType::kCheckpoint);
...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `BGTaskType`

```
        if (ckp_idx_store != nullptr) {
            std::shared_ptr<BGTaskInfo> bg_task_info = std::make_shared<BGTaskInfo>(BGTaskType::kCheckpoint);
...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `BeginTxn`

```
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    auto new_txn_shared = new_txn_mgr->BeginTxnShared(std::make_uniq...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `BeginTxnShared`

```
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    auto new_txn_shared = new_txn_mgr->BeginTxnShared(std::make_uniq...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `BlockOffset`

```
                                       const std::shared_ptr<ColumnVector> &input_column,
                                       BlockOffset offset,
 ...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `base_memindex`

```
import :bg_task;
import :base_memindex;
import :emvb_index_in_mem;
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `base_txn_store`

```
import :mem_index;
import :base_txn_store;

```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `begin_row_id`

```
                                   SegmentID segment_id,
                                   RowID begin_row_id)
    : BGTask(BGTaskType::kDumpMemIndex...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `begin_row_id_`

```
    : BGTask(BGTaskType::kDumpMemIndex, true), db_name_(db_name), table_name_(table_name), index_name_(index_name), segment_id_(segment_id),
      beg...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `bg_task`

```

module infinity_core:bg_task.impl;

```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `bg_task_info`

```
        if (ckp_idx_store != nullptr) {
            std::shared_ptr<BGTaskInfo> bg_task_info = std::make_shared<BGTaskInfo>(BGTaskType::kCheckpoint);
...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `block_id_`

```
                                                    flush_data_entry->segment_id_,
                                                    flush_data_entr...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `Checkpoint`

```

Status NewCheckpointTask::ExecuteWithinTxn() {
    TxnTimeStamp last_checkpoint_ts = InfinityContext::instance().storage()->wal_manager()->LastCheckp...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `CheckpointTxnStore`

```

        auto *ckp_idx_store = static_cast<CheckpointTxnStore *>(new_txn_shared->GetTxnStore());
        if (ckp_idx_store != nullptr) {
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `Cleanup`

```

Status CleanupTask::Execute(TxnTimeStamp last_cleanup_ts, TxnTimeStamp &cur_cleanup_ts) {
    auto *new_txn_mgr = InfinityContext::instance().storage...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `CleanupTask`

```

Status CleanupTask::Execute(TxnTimeStamp last_cleanup_ts, TxnTimeStamp &cur_cleanup_ts) {
    auto *new_txn_mgr = InfinityContext::instance().storage...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `ColumnVector`

```
AppendMemIndexTask::AppendMemIndexTask(const std::shared_ptr<MemIndex> &mem_index,
                                       const std::shared_ptr<Column...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `CommitTS`

```
                                                    new_txn_shared->TxnID(),
                                                    new_txn_shared->Commi...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `CommitTxn`

```
    if (status.ok()) {
        status = new_txn_mgr->CommitTxn(new_txn_shared.get());

```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `checkpoint`

```
Status NewCheckpointTask::ExecuteWithinTxn() {
    TxnTimeStamp last_checkpoint_ts = InfinityContext::instance().storage()->wal_manager()->LastCheckpo...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `checkpointing`

```
    if (new_txn_shared == nullptr) {
        // System is checkpointing
        return Status::OK();
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `chrono`

```

BGTaskInfo::BGTaskInfo(BGTaskType type) : type_(type), task_time_(std::chrono::system_clock::now()) {}

```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `ckp_idx_store`

```

        auto *ckp_idx_store = static_cast<CheckpointTxnStore *>(new_txn_shared->GetTxnStore());
        if (ckp_idx_store != nullptr) {
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `cleanup`

```

Status CleanupTask::Execute(TxnTimeStamp last_cleanup_ts, TxnTimeStamp &cur_cleanup_ts) {
    auto *new_txn_mgr = InfinityContext::instance().storage...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `column_vector`

```
import :txn_state;
import :column_vector;
import :mem_index;
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `commit`

```
            for (const std::shared_ptr<FlushDataEntry> &flush_data_entry : ckp_idx_store->entries_) {
                std::string task_text = fmt::for...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `const`

```
            std::shared_ptr<BGTaskInfo> bg_task_info = std::make_shared<BGTaskInfo>(BGTaskType::kCheckpoint);
            for (const std::shared_ptr<F...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `cur_cleanup_ts`

```

Status CleanupTask::Execute(TxnTimeStamp last_cleanup_ts, TxnTimeStamp &cur_cleanup_ts) {
    auto *new_txn_mgr = InfinityContext::instance().storage...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `cv_`

```
    std::unique_lock<std::mutex> lock(mtx_);
    cv_.wait(lock, [this] { return task_count_ == 0; });
}
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)


## D

### `DumpMemIndexTask`

```

DumpMemIndexTask::DumpMemIndexTask(const std::string &db_name,
                                   const std::string &table_name,
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `data`

```
            std::shared_ptr<BGTaskInfo> bg_task_info = std::make_shared<BGTaskInfo>(BGTaskType::kCheckpoint);
            for (const std::shared_ptr<F...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `db_id_str_`

```
                                                    new_txn_shared->CommitTS(),
                                                    flush_data_entry->...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `db_name`

```

ManualCompactTask::ManualCompactTask(NewTxn *new_txn, std::string db_name, std::string table_name)
    : BGTask(BGTaskType::kManualCompact, false), n...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `db_name_`

```
ManualCompactTask::ManualCompactTask(NewTxn *new_txn, std::string db_name, std::string table_name)
    : BGTask(BGTaskType::kManualCompact, false), ne...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)


## E

### `Execute`

```

Status NewCheckpointTask::ExecuteWithinTxn() {
    TxnTimeStamp last_checkpoint_ts = InfinityContext::instance().storage()->wal_manager()->LastCheckp...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `ExecuteWithNewTxn`

```

Status NewCheckpointTask::ExecuteWithNewTxn() {
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `ExecuteWithinTxn`

```

Status NewCheckpointTask::ExecuteWithinTxn() {
    TxnTimeStamp last_checkpoint_ts = InfinityContext::instance().storage()->wal_manager()->LastCheckp...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `emplace_back`

```
                                                    flush_data_entry->to_flush_);
                bg_task_info->task_info_list_.emplace_back(task_text...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `emvb_index_in_mem`

```
import :base_memindex;
import :emvb_index_in_mem;
import :infinity_context;
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `entries_`

```
            std::shared_ptr<BGTaskInfo> bg_task_info = std::make_shared<BGTaskInfo>(BGTaskType::kCheckpoint);
            for (const std::shared_ptr<F...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)


## F

### `FlushDataEntry`

```
            std::shared_ptr<BGTaskInfo> bg_task_info = std::make_shared<BGTaskInfo>(BGTaskType::kCheckpoint);
            for (const std::shared_ptr<F...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `false`

```
    TxnTimeStamp last_checkpoint_ts = InfinityContext::instance().storage()->wal_manager()->LastCheckpointTS();
    Status status = new_txn_->Checkpoi...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `flush_data_entry`

```
            std::shared_ptr<BGTaskInfo> bg_task_info = std::make_shared<BGTaskInfo>(BGTaskType::kCheckpoint);
            for (const std::shared_ptr<F...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `fmt`

```
            for (const std::shared_ptr<FlushDataEntry> &flush_data_entry : ckp_idx_store->entries_) {
                std::string task_text = fmt::for...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `format`

```
            for (const std::shared_ptr<FlushDataEntry> &flush_data_entry : ckp_idx_store->entries_) {
                std::string task_text = fmt::for...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)


## G

### `GetTxnStore`

```

        auto *ckp_idx_store = static_cast<CheckpointTxnStore *>(new_txn_shared->GetTxnStore());
        if (ckp_idx_store != nullptr) {
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `get`

```
    if (status.ok()) {
        status = new_txn_mgr->CommitTxn(new_txn_shared.get());

```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `InfinityContext`

```
Status NewCheckpointTask::ExecuteWithinTxn() {
    TxnTimeStamp last_checkpoint_ts = InfinityContext::instance().storage()->wal_manager()->LastCheckpo...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `InsertTask`

```

void AppendMemIndexBatch::InsertTask(AppendMemIndexTask *task) {
    append_tasks_.emplace_back(task);
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `import`

```

import :bg_task;
import :base_memindex;
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `index_name`

```
                                   const std::string &table_name,
                                   const std::string &index_name,
                  ...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `index_name_`

```
                                   RowID begin_row_id)
    : BGTask(BGTaskType::kDumpMemIndex, true), db_name_(db_name), table_name_(table_name), inde...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:bg_task.impl;

```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `infinity_context`

```
import :emvb_index_in_mem;
import :infinity_context;
import :storage;
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:bg_task.impl;

```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `infinity_exception`

```
import :new_txn_manager;
import :infinity_exception;
import :txn_state;
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `input_column`

```
AppendMemIndexTask::AppendMemIndexTask(const std::shared_ptr<MemIndex> &mem_index,
                                       const std::shared_ptr<Column...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `input_column_`

```
                                       BlockOffset row_cnt)
    : BGTask(BGTaskType::kAppendMemIndex, false), mem_index_(mem_index), input_column_(inp...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `instance`

```
Status NewCheckpointTask::ExecuteWithinTxn() {
    TxnTimeStamp last_checkpoint_ts = InfinityContext::instance().storage()->wal_manager()->LastCheckpo...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `LastCheckpointTS`

```
Status NewCheckpointTask::ExecuteWithinTxn() {
    TxnTimeStamp last_checkpoint_ts = InfinityContext::instance().storage()->wal_manager()->LastCheckpo...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `last_checkpoint_ts`

```
Status NewCheckpointTask::ExecuteWithinTxn() {
    TxnTimeStamp last_checkpoint_ts = InfinityContext::instance().storage()->wal_manager()->LastCheckpo...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `last_cleanup_ts`

```

Status CleanupTask::Execute(TxnTimeStamp last_cleanup_ts, TxnTimeStamp &cur_cleanup_ts) {
    auto *new_txn_mgr = InfinityContext::instance().storage...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `lock`

```
                                                    flush_data_entry->segment_id_,
                                                    flush_data_entr...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)


## M

### `ManualCompactTask`

```

ManualCompactTask::ManualCompactTask(NewTxn *new_txn, std::string db_name, std::string table_name)
    : BGTask(BGTaskType::kManualCompact, false), n...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `ManualOptimizeTask`

```

ManualOptimizeTask::ManualOptimizeTask(NewTxn *new_txn, std::string db_name, std::string table_name)
    : BGTask(BGTaskType::kManualOptimize, false)...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `MemIndex`

```

DumpMemIndexTask::DumpMemIndexTask(const std::string &db_name,
                                   const std::string &table_name,
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `make_shared`

```
        if (ckp_idx_store != nullptr) {
            std::shared_ptr<BGTaskInfo> bg_task_info = std::make_shared<BGTaskInfo>(BGTaskType::kCheckpoint);
...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `make_unique`

```
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    auto new_txn_shared = new_txn_mgr->BeginTxnShared(std::make_uniq...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `mem_index`

```
import :column_vector;
import :mem_index;
import :base_txn_store;
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `mem_index_`

```
                                       BlockOffset row_cnt)
    : BGTask(BGTaskType::kAppendMemIndex, false), mem_index_(mem_index), input_column_(inp...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `mtx_`

```
    append_tasks_.emplace_back(task);
    std::unique_lock lock(mtx_);
    ++task_count_;
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `mutex`

```
void AppendMemIndexBatch::WaitForCompletion() {
    std::unique_lock<std::mutex> lock(mtx_);
    cv_.wait(lock, [this] { return task_count_ == 0; });
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)


## N

### `NewCheckpointTask`

```

Status NewCheckpointTask::ExecuteWithinTxn() {
    TxnTimeStamp last_checkpoint_ts = InfinityContext::instance().storage()->wal_manager()->LastCheckp...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `NewTxn`

```

Status NewCheckpointTask::ExecuteWithNewTxn() {
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `new_txn`

```
import :storage;
import :new_txn;
import :new_txn_manager;
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `new_txn_`

```
import :new_txn;
import :new_txn_manager;
import :infinity_exception;
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `new_txn_manager`

```
import :new_txn;
import :new_txn_manager;
import :infinity_exception;
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `new_txn_mgr`

```
Status NewCheckpointTask::ExecuteWithNewTxn() {
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    auto new_txn_sha...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `new_txn_shared`

```
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    auto new_txn_shared = new_txn_mgr->BeginTxnShared(std::make_uniq...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `now`

```

BGTaskInfo::BGTaskInfo(BGTaskType type) : type_(type), task_time_(std::chrono::system_clock::now()) {}

```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `nullptr`

```
    auto new_txn_shared = new_txn_mgr->BeginTxnShared(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
    if (new_txn_s...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `offset`

```
                                       const std::shared_ptr<ColumnVector> &input_column,
                                       BlockOffset offset,
 ...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `offset_`

```
                                       BlockOffset row_cnt)
    : BGTask(BGTaskType::kAppendMemIndex, false), mem_index_(mem_index), input_column_(inp...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)


## R

### `RowID`

```
                                   SegmentID segment_id,
                                   RowID begin_row_id)
    : BGTask(BGTaskType::kDumpMemIndex...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `return`

```
    new_txn_->SetWalSize(wal_size_);
    return status;
}
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `row_cnt`

```
                                       BlockOffset offset,
                                       BlockOffset row_cnt)
    : BGTask(BGTaskType::kAppen...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `row_cnt_`

```
                                       BlockOffset row_cnt)
    : BGTask(BGTaskType::kAppendMemIndex, false), mem_index_(mem_index), input_column_(inp...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `row_id`

```

import row_id;

```

[↑ Back to docs](bg_task_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `SegmentID`

```
                                   const std::string &index_name,
                                   SegmentID segment_id,
                           ...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `SetWalSize`

```
    Status status = new_txn_->Checkpoint(last_checkpoint_ts, false);
    new_txn_->SetWalSize(wal_size_);
    return status;
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `Status`

```

Status NewCheckpointTask::ExecuteWithinTxn() {
    TxnTimeStamp last_checkpoint_ts = InfinityContext::instance().storage()->wal_manager()->LastCheckp...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `System`

```
    if (new_txn_shared == nullptr) {
        // System is checkpointing
        return Status::OK();
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `segment_id`

```
                                                    flush_data_entry->table_id_str_,
                                                    flush_data_en...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `segment_id_`

```
                                                    flush_data_entry->table_id_str_,
                                                    flush_data_en...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `shared_ptr`

```
        if (ckp_idx_store != nullptr) {
            std::shared_ptr<BGTaskInfo> bg_task_info = std::make_shared<BGTaskInfo>(BGTaskType::kCheckpoint);
...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `static_cast`

```

        auto *ckp_idx_store = static_cast<CheckpointTxnStore *>(new_txn_shared->GetTxnStore());
        if (ckp_idx_store != nullptr) {
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `status`

```
    TxnTimeStamp last_checkpoint_ts = InfinityContext::instance().storage()->wal_manager()->LastCheckpointTS();
    Status status = new_txn_->Checkpoi...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `status_list_`

```
                bg_task_info->task_info_list_.emplace_back(task_text);
                bg_task_info->status_list_.emplace_back("OK");
            }
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `storage`

```
import :infinity_context;
import :storage;
import :new_txn;
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `string`

```
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    auto new_txn_shared = new_txn_mgr->BeginTxnShared(std::make_uniq...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `system_clock`

```

BGTaskInfo::BGTaskInfo(BGTaskType type) : type_(type), task_time_(std::chrono::system_clock::now()) {}

```

[↑ Back to docs](bg_task_impl_cpp_docs.md)


## T

### `TransactionType`

```
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    auto new_txn_shared = new_txn_mgr->BeginTxnShared(std::make_uniq...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `Txn`

```

Status NewCheckpointTask::ExecuteWithinTxn() {
    TxnTimeStamp last_checkpoint_ts = InfinityContext::instance().storage()->wal_manager()->LastCheckp...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `TxnID`

```
                std::string task_text = fmt::format("Txn: {}, commit: {}, checkpoint data: {}.{}.{}.{} {}",
                                          ...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `TxnTimeStamp`

```
Status NewCheckpointTask::ExecuteWithinTxn() {
    TxnTimeStamp last_checkpoint_ts = InfinityContext::instance().storage()->wal_manager()->LastCheckpo...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `table_id_str_`

```
                                                    flush_data_entry->db_id_str_,
                                                    flush_data_entry...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `table_name`

```

ManualCompactTask::ManualCompactTask(NewTxn *new_txn, std::string db_name, std::string table_name)
    : BGTask(BGTaskType::kManualCompact, false), n...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `table_name_`

```
ManualCompactTask::ManualCompactTask(NewTxn *new_txn, std::string db_name, std::string table_name)
    : BGTask(BGTaskType::kManualCompact, false), ne...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `task`

```

module infinity_core:bg_task.impl;

```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `task_count_`

```
    std::unique_lock lock(mtx_);
    ++task_count_;
}
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `task_info_list_`

```
                                                    flush_data_entry->to_flush_);
                bg_task_info->task_info_list_.emplace_back(task_text...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `task_text`

```
            for (const std::shared_ptr<FlushDataEntry> &flush_data_entry : ckp_idx_store->entries_) {
                std::string task_text = fmt::for...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `task_time_`

```

BGTaskInfo::BGTaskInfo(BGTaskType type) : type_(type), task_time_(std::chrono::system_clock::now()) {}

```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `to_flush_`

```
                                                    flush_data_entry->block_id_,
                                                    flush_data_entry-...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `true`

```
    TxnTimeStamp last_checkpoint_ts = InfinityContext::instance().storage()->wal_manager()->LastCheckpointTS();
    Status status = new_txn_shared->Ch...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `txn`

```
import :storage;
import :new_txn;
import :new_txn_manager;
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `txn_state`

```
import :infinity_exception;
import :txn_state;
import :column_vector;
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `type`

```

BGTaskInfo::BGTaskInfo(BGTaskType type) : type_(type), task_time_(std::chrono::system_clock::now()) {}

```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `type_`

```

BGTaskInfo::BGTaskInfo(BGTaskType type) : type_(type), task_time_(std::chrono::system_clock::now()) {}

```

[↑ Back to docs](bg_task_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `unique_lock`

```
    append_tasks_.emplace_back(task);
    std::unique_lock lock(mtx_);
    ++task_count_;
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `void`

```

void AppendMemIndexBatch::InsertTask(AppendMemIndexTask *task) {
    append_tasks_.emplace_back(task);
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `WaitForCompletion`

```

void AppendMemIndexBatch::WaitForCompletion() {
    std::unique_lock<std::mutex> lock(mtx_);
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `wait`

```
    std::unique_lock<std::mutex> lock(mtx_);
    cv_.wait(lock, [this] { return task_count_ == 0; });
}
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `wal_manager`

```
Status NewCheckpointTask::ExecuteWithinTxn() {
    TxnTimeStamp last_checkpoint_ts = InfinityContext::instance().storage()->wal_manager()->LastCheckpo...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `wal_size_`

```
    Status status = new_txn_->Checkpoint(last_checkpoint_ts, false);
    new_txn_->SetWalSize(wal_size_);
    return status;
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bg_task_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
