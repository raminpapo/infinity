# Keywords Index: dump_index_process_impl.cpp

**Source:** `src/storage/bg_task/dump_index_process_impl.cpp`
**Total Keywords:** 224

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `AddTaskInfo`

```
        if (!bg_task_info->task_info_list_.empty()) {
            new_txn_mgr->AddTaskInfo(bg_task_info);
        }
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `auto`

```
void DumpIndexProcessor::DoDump(DumpMemIndexTask *dump_task) {
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    s...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `BGTask`

```

void DumpIndexProcessor::Submit(std::shared_ptr<BGTask> bg_task) {
    if (task_queue_.TryEnqueue(std::move(bg_task))) {
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `BGTaskInfo`

```
        dump_count++;
        std::shared_ptr<BGTaskInfo> bg_task_info = std::make_shared<BGTaskInfo>(BGTaskType::kDumpMemIndex);
        std::shared_...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `BGTaskType`

```
        dump_count++;
        std::shared_ptr<BGTaskInfo> bg_task_info = std::make_shared<BGTaskInfo>(BGTaskType::kDumpMemIndex);
        std::shared_...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `BeginTxnShared`

```
        std::shared_ptr<NewTxn> new_txn_shared =
            new_txn_mgr->BeginTxnShared(std::make_unique<std::string>("Dump index"), TransactionType:...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `background`

```
                default: {
                    UnrecoverableError(fmt::format("Invalid background task: {}", static_cast<u8>(bg_task->type_)));
      ...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `base_memindex`

```
import :infinity_context;
import :base_memindex;
import :emvb_index_in_mem;
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `base_txn_store`

```
import :txn_state;
import :base_txn_store;

```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `begin_row_id`

```
    SegmentID segment_id = dump_task->segment_id_;
    RowID begin_row_id = dump_task->begin_row_id_;

```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `begin_row_id_`

```
    SegmentID segment_id = dump_task->segment_id_;
    RowID begin_row_id = dump_task->begin_row_id_;

```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `bg_task`

```
import :dump_index_process;
import :bg_task;
import :logger;
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `bg_task_info`

```
        dump_count++;
        std::shared_ptr<BGTaskInfo> bg_task_info = std::make_shared<BGTaskInfo>(BGTaskType::kDumpMemIndex);
        std::shared_...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `blocking_queue`

```
import :infinity_exception;
import :blocking_queue;
import :infinity_context;
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `bool`

```
void DumpIndexProcessor::Process() {
    bool running = true;
    while (running) {
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `break`

```
                    running = false;
                    break;
                }
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `Commit`

```
        if (status.ok()) {
            commit_status = new_txn_mgr->CommitTxn(new_txn_shared.get());
            if (!commit_status.ok()) {
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `CommitTS`

```
                                new_txn_shared->TxnID(),
                                new_txn_shared->CommitTS(),
                                d...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `CommitTxn`

```
        if (status.ok()) {
            commit_status = new_txn_mgr->CommitTxn(new_txn_shared.get());
            if (!commit_status.ok()) {
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `Complete`

```
            }
            bg_task->Complete();
        }
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `case`

```
            switch (bg_task->type_) {
                case BGTaskType::kStopProcessor: {
                    running = false;
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `chunk`

```
                std::string task_text =
                    fmt::format("Txn: {}, commit: {}, dump mem index: {}.{}.{} in segment: {} into chunk:{}",
...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `chunk_id_`

```
                                dump_index_txn_store->segment_ids_[0],
                                dump_index_txn_store->chunk_infos_in_segments_[...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `chunk_infos_in_segments_`

```
                                dump_index_txn_store->segment_ids_[0],
                                dump_index_txn_store->chunk_infos_in_segments_[...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `clear`

```
        task_count_ -= tasks.size();
        tasks.clear();
    }
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `code_`

```
        }
    } while (!commit_status.ok() && rollback_status.ok() && (commit_status.code_ == ErrorCode::kTxnConflict || dump_count <= 5));
}
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `column_vector`

```
import :new_txn;
import :column_vector;
import :mem_index;
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `commit`

```

    Status commit_status = Status::Ignore();
    Status rollback_status = Status::Ignore();
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `commit_status`

```

    Status commit_status = Status::Ignore();
    Status rollback_status = Status::Ignore();
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `const`

```

        for (const auto &bg_task : tasks) {
            switch (bg_task->type_) {
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)


## D

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::DecrObjectCount("DumpIndexProcessor");
#endif
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `DequeueBulk`

```
        std::deque<std::shared_ptr<BGTask>> tasks;
        task_queue_.DequeueBulk(tasks);

```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `DoDump`

```

void DumpIndexProcessor::DoDump(DumpMemIndexTask *dump_task) {
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `Dump`

```

DumpIndexProcessor::DumpIndexProcessor() {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `DumpIndexProcessor`

```

DumpIndexProcessor::DumpIndexProcessor() {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `DumpMemIndex`

```

void DumpIndexProcessor::DoDump(DumpMemIndexTask *dump_task) {
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `DumpMemIndexTask`

```

void DumpIndexProcessor::DoDump(DumpMemIndexTask *dump_task) {
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `DumpMemIndexTxnStore`

```

            DumpMemIndexTxnStore *dump_index_txn_store = static_cast<DumpMemIndexTxnStore *>(new_txn_shared->GetTxnStore());
            if (dump_ind...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `db_name`

```
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    std::string db_name = dump_task->db_name_;
    std::string table...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `db_name_`

```
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    std::string db_name = dump_task->db_name_;
    std::string table...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `default`

```
                }
                default: {
                    UnrecoverableError(fmt::format("Invalid background task: {}", static_cast<u8>(bg_task...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `deque`

```
    while (running) {
        std::deque<std::shared_ptr<BGTask>> tasks;
        task_queue_.DequeueBulk(tasks);
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `done`

```
                        DoDump(dump_task);
                        LOG_DEBUG("Dump index done.");
                    }
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `dump`

```

module infinity_core:dump_index_process.impl;

```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `dump_count`

```
    Status rollback_status = Status::Ignore();
    i64 dump_count = 0;
    do {
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `dump_index_process`

```

module infinity_core:dump_index_process.impl;

```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `dump_index_txn_store`

```

            DumpMemIndexTxnStore *dump_index_txn_store = static_cast<DumpMemIndexTxnStore *>(new_txn_shared->GetTxnStore());
            if (dump_ind...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `dump_task`

```

void DumpIndexProcessor::DoDump(DumpMemIndexTask *dump_task) {
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)


## E

### `ErrorCode`

```
        }
    } while (!commit_status.ok() && rollback_status.ok() && (commit_status.code_ == ErrorCode::kTxnConflict || dump_count <= 5));
}
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `else`

```
        ++task_count_;
    } else {
        LOG_WARN(fmt::format("Task queue of DumpIndexProcessor is full, skip the task. Queue size is {}", task_que...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `emplace_back`

```
                                dump_index_txn_store->chunk_infos_in_segments_[dump_index_txn_store->segment_ids_[0]][0].chunk_id_);
                b...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `empty`

```

        if (!bg_task_info->task_info_list_.empty()) {
            new_txn_mgr->AddTaskInfo(bg_task_info);
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `emvb_index_in_mem`

```
import :base_memindex;
import :emvb_index_in_mem;
import :status;
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `endif`

```
    GlobalResourceUsage::IncrObjectCount("DumpIndexProcessor");
#endif
}
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)


## F

### `failed`

```
            if (!commit_status.ok()) {
                LOG_ERROR(fmt::format("Commit dump mem index {}.{}.{} in segment {} failed: {}",
              ...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `false`

```
                case BGTaskType::kStopProcessor: {
                    running = false;
                    break;
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `fmt`

```
    } else {
        LOG_WARN(fmt::format("Task queue of DumpIndexProcessor is full, skip the task. Queue size is {}", task_queue_.Size()));
    }
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `format`

```
    } else {
        LOG_WARN(fmt::format("Task queue of DumpIndexProcessor is full, skip the task. Queue size is {}", task_queue_.Size()));
    }
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `full`

```
    } else {
        LOG_WARN(fmt::format("Task queue of DumpIndexProcessor is full, skip the task. Queue size is {}", task_queue_.Size()));
    }
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)


## G

### `GetStorageMode`

```
                case BGTaskType::kDumpMemIndex: {
                    StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageMode...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `GetTxnStore`

```

            DumpMemIndexTxnStore *dump_index_txn_store = static_cast<DumpMemIndexTxnStore *>(new_txn_shared->GetTxnStore());
            if (dump_ind...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("DumpIndexProcessor");
#endif
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `get`

```
        if (status.ok()) {
            commit_status = new_txn_mgr->CommitTxn(new_txn_shared.get());
            if (!commit_status.ok()) {
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;
import row_id;
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)


## I

### `INFINITY_DEBUG`

```
DumpIndexProcessor::DumpIndexProcessor() {
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("DumpIndexProcessor");
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `Ignore`

```

    Status commit_status = Status::Ignore();
    Status rollback_status = Status::Ignore();
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("DumpIndexProcessor");
#endif
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `InfinityContext`

```
void DumpIndexProcessor::DoDump(DumpMemIndexTask *dump_task) {
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    s...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `Invalid`

```
                default: {
                    UnrecoverableError(fmt::format("Invalid background task: {}", static_cast<u8>(bg_task->type_)));
      ...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `i64`

```
    Status rollback_status = Status::Ignore();
    i64 dump_count = 0;
    do {
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `ifdef`

```
DumpIndexProcessor::DumpIndexProcessor() {
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("DumpIndexProcessor");
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `import`

```

import :dump_index_process;
import :bg_task;
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `index`

```

module infinity_core:dump_index_process.impl;

```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `index_name`

```
    std::string table_name = dump_task->table_name_;
    std::string index_name = dump_task->index_name_;
    SegmentID segment_id = dump_task->segmen...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `index_name_`

```
    std::string table_name = dump_task->table_name_;
    std::string index_name = dump_task->index_name_;
    SegmentID segment_id = dump_task->segmen...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:dump_index_process.impl;

```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `infinity_context`

```
import :blocking_queue;
import :infinity_context;
import :base_memindex;
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:dump_index_process.impl;

```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `infinity_exception`

```
import :logger;
import :infinity_exception;
import :blocking_queue;
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `instance`

```
void DumpIndexProcessor::DoDump(DumpMemIndexTask *dump_task) {
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    s...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `into`

```
                std::string task_text =
                    fmt::format("Txn: {}, commit: {}, dump mem index: {}.{}.{} in segment: {} into chunk:{}",
...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)


## J

### `join`

```
    stop_task->Wait();
    processor_thread_.join();
    LOG_INFO("Dump index processor is stopped.");
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `LOG_DEBUG`

```
                        auto dump_task = static_cast<DumpMemIndexTask *>(bg_task.get());
                        LOG_DEBUG(dump_task->ToString());
   ...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `LOG_ERROR`

```
            if (!commit_status.ok()) {
                LOG_ERROR(fmt::format("Commit dump mem index {}.{}.{} in segment {} failed: {}",
              ...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `LOG_INFO`

```
void DumpIndexProcessor::Start() {
    LOG_INFO("Dump index processor is started.");
    processor_thread_ = std::thread([this] { Process(); });
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `LOG_WARN`

```
    } else {
        LOG_WARN(fmt::format("Task queue of DumpIndexProcessor is full, skip the task. Queue size is {}", task_queue_.Size()));
    }
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `logger`

```
import :bg_task;
import :logger;
import :infinity_exception;
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)


## M

### `make_shared`

```
    LOG_INFO("Dump index processor is stopping.");
    std::shared_ptr<StopProcessorTask> stop_task = std::make_shared<StopProcessorTask>();
    this-...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `make_unique`

```
        std::shared_ptr<NewTxn> new_txn_shared =
            new_txn_mgr->BeginTxnShared(std::make_unique<std::string>("Dump index"), TransactionType:...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `mem`

```
import :infinity_context;
import :base_memindex;
import :emvb_index_in_mem;
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `mem_index`

```
import :column_vector;
import :mem_index;
import :memory_indexer;
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `memory_indexer`

```
import :mem_index;
import :memory_indexer;
import :txn_state;
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `message`

```
                                      segment_id,
                                      commit_status.message()));
            }
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `mode`

```
                case BGTaskType::kDumpMemIndex: {
                    StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageMode...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `module`

```

module infinity_core:dump_index_process.impl;

```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `move`

```
void DumpIndexProcessor::Submit(std::shared_ptr<BGTask> bg_task) {
    if (task_queue_.TryEnqueue(std::move(bg_task))) {
        ++task_count_;
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)


## N

### `NewTxn`

```
        std::shared_ptr<BGTaskInfo> bg_task_info = std::make_shared<BGTaskInfo>(BGTaskType::kDumpMemIndex);
        std::shared_ptr<NewTxn> new_txn_sh...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `new_txn`

```
import :wal_manager;
import :new_txn_manager;
import :new_txn;
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `new_txn_manager`

```
import :wal_manager;
import :new_txn_manager;
import :new_txn;
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `new_txn_mgr`

```
void DumpIndexProcessor::DoDump(DumpMemIndexTask *dump_task) {
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    s...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `new_txn_shared`

```
        std::shared_ptr<BGTaskInfo> bg_task_info = std::make_shared<BGTaskInfo>(BGTaskType::kDumpMemIndex);
        std::shared_ptr<NewTxn> new_txn_sh...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `nullptr`

```
            DumpMemIndexTxnStore *dump_index_txn_store = static_cast<DumpMemIndexTxnStore *>(new_txn_shared->GetTxnStore());
            if (dump_inde...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)


## P

### `Process`

```

DumpIndexProcessor::DumpIndexProcessor() {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `processor`

```
void DumpIndexProcessor::Start() {
    LOG_INFO("Dump index processor is started.");
    processor_thread_ = std::thread([this] { Process(); });
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `processor_thread_`

```
    LOG_INFO("Dump index processor is started.");
    processor_thread_ = std::thread([this] { Process(); });
}
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)


## Q

### `Queue`

```
    } else {
        LOG_WARN(fmt::format("Task queue of DumpIndexProcessor is full, skip the task. Queue size is {}", task_queue_.Size()));
    }
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `queue`

```
import :infinity_exception;
import :blocking_queue;
import :infinity_context;
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)


## R

### `RollBackTxn`

```
                fmt::format("Dump mem index {}.{}.{} in segment: {} failed: {}", db_name, table_name, index_name, segment_id, status.message()));
    ...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `RowID`

```
    SegmentID segment_id = dump_task->segment_id_;
    RowID begin_row_id = dump_task->begin_row_id_;

```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `rollback_status`

```
    Status commit_status = Status::Ignore();
    Status rollback_status = Status::Ignore();
    i64 dump_count = 0;
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `row_id`

```
import global_resource_usage;
import row_id;

```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `running`

```
void DumpIndexProcessor::Process() {
    bool running = true;
    while (running) {
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `SegmentID`

```
    std::string index_name = dump_task->index_name_;
    SegmentID segment_id = dump_task->segment_id_;
    RowID begin_row_id = dump_task->begin_row_...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `Size`

```
    } else {
        LOG_WARN(fmt::format("Task queue of DumpIndexProcessor is full, skip the task. Queue size is {}", task_queue_.Size()));
    }
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `Start`

```

void DumpIndexProcessor::Start() {
    LOG_INFO("Dump index processor is started.");
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `Status`

```

    Status commit_status = Status::Ignore();
    Status rollback_status = Status::Ignore();
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `Stop`

```

void DumpIndexProcessor::Stop() {
    LOG_INFO("Dump index processor is stopping.");
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `StopProcessorTask`

```
    LOG_INFO("Dump index processor is stopping.");
    std::shared_ptr<StopProcessorTask> stop_task = std::make_shared<StopProcessorTask>();
    this-...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `StorageMode`

```
                case BGTaskType::kDumpMemIndex: {
                    StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageMode...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `Submit`

```
    std::shared_ptr<StopProcessorTask> stop_task = std::make_shared<StopProcessorTask>();
    this->Submit(stop_task);
    stop_task->Wait();
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `save`

```
                        LOG_DEBUG(dump_task->ToString());
                        // Trigger transaction to save the mem index
                       ...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `segment`

```
    std::string index_name = dump_task->index_name_;
    SegmentID segment_id = dump_task->segment_id_;
    RowID begin_row_id = dump_task->begin_row_...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `segment_id`

```
    std::string index_name = dump_task->index_name_;
    SegmentID segment_id = dump_task->segment_id_;
    RowID begin_row_id = dump_task->begin_row_...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `segment_id_`

```
    std::string index_name = dump_task->index_name_;
    SegmentID segment_id = dump_task->segment_id_;
    RowID begin_row_id = dump_task->begin_row_...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `segment_ids_`

```
                                dump_index_txn_store->index_name_,
                                dump_index_txn_store->segment_ids_[0],
            ...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `shared_ptr`

```
    LOG_INFO("Dump index processor is stopping.");
    std::shared_ptr<StopProcessorTask> stop_task = std::make_shared<StopProcessorTask>();
    this-...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `size`

```
    } else {
        LOG_WARN(fmt::format("Task queue of DumpIndexProcessor is full, skip the task. Queue size is {}", task_queue_.Size()));
    }
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `skip`

```
    } else {
        LOG_WARN(fmt::format("Task queue of DumpIndexProcessor is full, skip the task. Queue size is {}", task_queue_.Size()));
    }
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `started`

```
void DumpIndexProcessor::Start() {
    LOG_INFO("Dump index processor is started.");
    processor_thread_ = std::thread([this] { Process(); });
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `static_cast`

```

            DumpMemIndexTxnStore *dump_index_txn_store = static_cast<DumpMemIndexTxnStore *>(new_txn_shared->GetTxnStore());
            if (dump_ind...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `status`

```
import :emvb_index_in_mem;
import :status;
import :wal_manager;
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `status_list_`

```
                if (commit_status.ok()) {
                    bg_task_info->status_list_.emplace_back("OK");
                } else {
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `stop_task`

```
    LOG_INFO("Dump index processor is stopping.");
    std::shared_ptr<StopProcessorTask> stop_task = std::make_shared<StopProcessorTask>();
    this-...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `stopped`

```
    processor_thread_.join();
    LOG_INFO("Dump index processor is stopped.");
}
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `stopping`

```
void DumpIndexProcessor::Stop() {
    LOG_INFO("Dump index processor is stopping.");
    std::shared_ptr<StopProcessorTask> stop_task = std::make_shar...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `storage`

```
void DumpIndexProcessor::DoDump(DumpMemIndexTask *dump_task) {
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    s...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `storage_mode`

```
                case BGTaskType::kDumpMemIndex: {
                    StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageMode...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `string`

```
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    std::string db_name = dump_task->db_name_;
    std::string table...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `switch`

```
        for (const auto &bg_task : tasks) {
            switch (bg_task->type_) {
                case BGTaskType::kStopProcessor: {
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)


## T

### `Task`

```
    LOG_INFO("Dump index processor is stopping.");
    std::shared_ptr<StopProcessorTask> stop_task = std::make_shared<StopProcessorTask>();
    this-...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `ToString`

```
                        auto dump_task = static_cast<DumpMemIndexTask *>(bg_task.get());
                        LOG_DEBUG(dump_task->ToString());
   ...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `TransactionType`

```
        std::shared_ptr<NewTxn> new_txn_shared =
            new_txn_mgr->BeginTxnShared(std::make_unique<std::string>("Dump index"), TransactionType:...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `Trigger`

```
                        LOG_DEBUG(dump_task->ToString());
                        // Trigger transaction to save the mem index
                       ...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `TryEnqueue`

```
void DumpIndexProcessor::Submit(std::shared_ptr<BGTask> bg_task) {
    if (task_queue_.TryEnqueue(std::move(bg_task))) {
        ++task_count_;
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `Txn`

```
        std::shared_ptr<BGTaskInfo> bg_task_info = std::make_shared<BGTaskInfo>(BGTaskType::kDumpMemIndex);
        std::shared_ptr<NewTxn> new_txn_sh...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `TxnID`

```
                    fmt::format("Txn: {}, commit: {}, dump mem index: {}.{}.{} in segment: {} into chunk:{}",
                                new_txn_...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `table_name`

```
    std::string db_name = dump_task->db_name_;
    std::string table_name = dump_task->table_name_;
    std::string index_name = dump_task->index_name...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `table_name_`

```
    std::string db_name = dump_task->db_name_;
    std::string table_name = dump_task->table_name_;
    std::string index_name = dump_task->index_name...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `task`

```
import :dump_index_process;
import :bg_task;
import :logger;
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `task_count_`

```
    if (task_queue_.TryEnqueue(std::move(bg_task))) {
        ++task_count_;
    } else {
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `task_info_list_`

```
                                dump_index_txn_store->chunk_infos_in_segments_[dump_index_txn_store->segment_ids_[0]][0].chunk_id_);
                b...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `task_queue_`

```
void DumpIndexProcessor::Submit(std::shared_ptr<BGTask> bg_task) {
    if (task_queue_.TryEnqueue(std::move(bg_task))) {
        ++task_count_;
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `task_text`

```
            if (dump_index_txn_store != nullptr) {
                std::string task_text =
                    fmt::format("Txn: {}, commit: {}, dump ...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `tasks`

```
    while (running) {
        std::deque<std::shared_ptr<BGTask>> tasks;
        task_queue_.DequeueBulk(tasks);
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `thread`

```
    LOG_INFO("Dump index processor is started.");
    processor_thread_ = std::thread([this] { Process(); });
}
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `transaction`

```
                        LOG_DEBUG(dump_task->ToString());
                        // Trigger transaction to save the mem index
                       ...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `true`

```
void DumpIndexProcessor::Process() {
    bool running = true;
    while (running) {
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `txn_state`

```
import :memory_indexer;
import :txn_state;
import :base_txn_store;
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `type_`

```
        for (const auto &bg_task : tasks) {
            switch (bg_task->type_) {
                case BGTaskType::kStopProcessor: {
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)


## U

### `Uninitialized`

```
                    if (storage_mode == StorageMode::kUnInitialized) {
                        UnrecoverableError("Uninitialized storage mode");
     ...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `UnrecoverableError`

```
            if (!rollback_status.ok()) {
                UnrecoverableError(rollback_status.message());
            }
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `void`

```

void DumpIndexProcessor::Start() {
    LOG_INFO("Dump index processor is started.");
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `Wait`

```
    this->Submit(stop_task);
    stop_task->Wait();
    processor_thread_.join();
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `wal_manager`

```
import :status;
import :wal_manager;
import :new_txn_manager;
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `while`

```
        }
    } while (!commit_status.ok() && rollback_status.ok() && (commit_status.code_ == ErrorCode::kTxnConflict || dump_count <= 5));
}
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dump_index_process_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
