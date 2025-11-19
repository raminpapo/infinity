# Keywords Index: compaction_process_impl.cpp

**Source:** `src/storage/bg_task/compaction_process_impl.cpp`
**Total Keywords:** 275

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `AddSegment`

```
        }
        compaction_alg->AddSegment(segment_id, segment_row_cnt);
    }
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `AddTaskInfo`

```
        if (!bg_task_info->task_info_list_.empty()) {
            new_txn_mgr->AddTaskInfo(bg_task_info);
        }
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `all`

```
    processor_thread_.join();
    // Ensure all pending tasks are processed before shutdown
    while (!task_queue_.Empty()) {
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `any`

```
            if (bg_task->type_ != BGTaskType::kStopProcessor) {
                // Skip processing any remaining tasks during shutdown
               ...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `auto`

```
        task_queue_.DequeueBulk(tasks);
        for (const auto &bg_task : tasks) {
            if (bg_task->type_ != BGTaskType::kStopProcessor) {
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `BGTask`

```
    while (!task_queue_.Empty()) {
        std::deque<std::shared_ptr<BGTask>> tasks;
        task_queue_.DequeueBulk(tasks);
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `BGTaskInfo`

```

    auto compact_table = [&](const std::string &db_name, const std::string &table_name, std::shared_ptr<BGTaskInfo> &bg_task_info) {
        auto new...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `BGTaskType`

```
        for (const auto &bg_task : tasks) {
            if (bg_task->type_ != BGTaskType::kStopProcessor) {
                // Skip processing any rem...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `Background`

```
void CompactionProcessor::NewNotifyCompact() {
    LOG_TRACE("Background task triggered compaction");
    auto *new_txn_mgr = InfinityContext::instanc...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `BeginTS`

```
                                                          TransactionType::kCompact);
        LOG_INFO(fmt::format("Compact begin ts: {}", new_txn_sha...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `BeginTxn`

```
    {
        auto *new_txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("list table for compaction"), TransactionType::kRead);

```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `BeginTxnShared`

```
    auto compact_table = [&](const std::string &db_name, const std::string &table_name, std::shared_ptr<BGTaskInfo> &bg_task_info) {
        auto new_...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `background`

```
                default: {
                    UnrecoverableError(fmt::format("Invalid background task: {}", (u8)bg_task->type_));
                   ...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `base_memindex`

```
import :infinity_context;
import :base_memindex;
import :status;
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `base_txn_store`

```
import :bg_task;
import :base_txn_store;

```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `before`

```
    processor_thread_.join();
    // Ensure all pending tasks are processed before shutdown
    while (!task_queue_.Empty()) {
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `begin`

```
                                                          TransactionType::kCompact);
        LOG_INFO(fmt::format("Compact begin ts: {}", new_txn_sha...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `bg_task`

```
import :compaction_process;
import :bg_task;
import :logger;
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `bg_task_info`

```

    auto compact_table = [&](const std::string &db_name, const std::string &table_name, std::shared_ptr<BGTaskInfo> &bg_task_info) {
        auto new...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `blocking_queue`

```
import :infinity_exception;
import :blocking_queue;
import :infinity_context;
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `bool`

```
void CompactionProcessor::Process() {
    bool running = true;
    while (running) {
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `break`

```
                    running = false;
                    break;
                }
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `Command`

```
                    if (storage_mode == StorageMode::kWritable) {
                        LOG_DEBUG("Command compact start.");
                       ...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `Commit`

```
        }
        status = new_txn_mgr->CommitTxn(new_txn);
        if (!status.ok()) {
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `CommitTS`

```
                                                        new_txn_shared->TxnID(),
                                                        new_txn_share...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `CommitTxn`

```
        }
        status = new_txn_mgr->CommitTxn(new_txn);
        if (!status.ok()) {
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `Compact`

```

CompactionProcessor::CompactionProcessor() {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `CompactTxnStore`

```

                CompactTxnStore *compact_txn_store = static_cast<CompactTxnStore *>(new_txn_shared->GetTxnStore());
                if (compact_txn_s...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `Compaction`

```

CompactionProcessor::CompactionProcessor() {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `CompactionProcessor`

```

CompactionProcessor::CompactionProcessor() {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `Complete`

```
            }
            bg_task->Complete();
        }
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `case`

```
            switch (bg_task->type_) {
                case BGTaskType::kStopProcessor: {
                    running = false;
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `clear`

```
        task_count_ -= tasks.size();
        tasks.clear();
    }
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `code`

```
            if (!status.ok()) {
                if (status.code() == ErrorCode::kNotFound) {
                    status = Status::OK(); // Ignore the ...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `command`

```
    std::unique_ptr<std::string> result_msg;
    LOG_TRACE(fmt::format("Compact command triggered compaction: {}.{}", db_name, table_name));
    std::...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `commit`

```
            if (status.ok()) {
                Status commit_status = new_txn_mgr->CommitTxn(new_txn_shared.get());
                if (!commit_status...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `commit_status`

```
            if (status.ok()) {
                Status commit_status = new_txn_mgr->CommitTxn(new_txn_shared.get());
                if (!commit_status...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `compact`

```

module infinity_core:compaction_process.impl;

```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `compact_table`

```

    auto compact_table = [&](const std::string &db_name, const std::string &table_name, std::shared_ptr<BGTaskInfo> &bg_task_info) {
        auto new...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `compact_task`

```
                        LOG_DEBUG("Command compact start.");
                        auto *compact_task = static_cast<ManualCompactTask *>(bg_task.get...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `compact_txn_store`

```

                CompactTxnStore *compact_txn_store = static_cast<CompactTxnStore *>(new_txn_shared->GetTxnStore());
                if (compact_txn_s...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `compactible_segment_ids`

```

        std::vector<SegmentID> compactible_segment_ids = GetCompactableSegments(*table_meta, segment_ids);
        if (!compactible_segment_ids.empty...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `compaction`

```

module infinity_core:compaction_process.impl;

```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `compaction_alg`

```
import :new_txn;
import :new_compaction_alg;
import :table_meta;
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `compaction_process`

```

module infinity_core:compaction_process.impl;

```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `compilation_config`

```
import global_resource_usage;
import compilation_config;

```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `const`

```
        task_queue_.DequeueBulk(tasks);
        for (const auto &bg_task : tasks) {
            if (bg_task->type_ != BGTaskType::kStopProcessor) {
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `continue`

```
                // Skip processing any remaining tasks during shutdown
                continue;
            }
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `create_timestamp`

```
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
        status = new_txn_shared->GetTableMeta(db_name, table_nam...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)


## D

### `DBMeta`

```

        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::DecrObjectCount("CompactionProcessor");
#endif
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `DeferFn`

```
        Status status = Status::OK();
        DeferFn defer_fn([&] {
            if (status.ok()) {
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `DequeueBulk`

```
        std::deque<std::shared_ptr<BGTask>> tasks;
        task_queue_.DequeueBulk(tasks);
        for (const auto &bg_task : tasks) {
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `db_meta`

```
import :table_meta;
import :db_meta;
import :segment_meta;
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `db_name`

```

        std::vector<std::string> db_names;
        Status status = new_txn->ListDatabase(db_names);
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `db_name_`

```
                        auto *compact_task = static_cast<ManualCompactTask *>(bg_task.get());
                        compact_task->result_status_ = N...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `db_names`

```

        std::vector<std::string> db_names;
        Status status = new_txn->ListDatabase(db_names);
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `db_table_names`

```
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    std::vector<std::pair<std::string, std::string>> db_table_names;...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `default`

```
                }
                default: {
                    UnrecoverableError(fmt::format("Invalid background task: {}", (u8)bg_task->type_));
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `defer_fn`

```
        Status status = Status::OK();
        DeferFn defer_fn([&] {
            if (status.ok()) {
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `deprecated_segment_ids_`

```
                                                        table_name,
                                                        fmt::join(compact_txn_stor...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `deque`

```
    while (!task_queue_.Empty()) {
        std::deque<std::shared_ptr<BGTask>> tasks;
        task_queue_.DequeueBulk(tasks);
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `during`

```
            if (bg_task->type_ != BGTaskType::kStopProcessor) {
                // Skip processing any remaining tasks during shutdown
               ...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)


## E

### `Empty`

```
    // Ensure all pending tasks are processed before shutdown
    while (!task_queue_.Empty()) {
        std::deque<std::shared_ptr<BGTask>> tasks;
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `Enqueue`

```
void CompactionProcessor::Submit(const std::shared_ptr<BGTask> &bg_task) {
    task_queue_.Enqueue(bg_task);
    ++task_count_;
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `Ensure`

```
    processor_thread_.join();
    // Ensure all pending tasks are processed before shutdown
    while (!task_queue_.Empty()) {
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `ErrorCode`

```
            if (!status.ok()) {
                if (status.code() == ErrorCode::kNotFound) {
                    status = Status::OK(); // Ignore the ...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `else`

```
                        bg_task_info->status_list_.emplace_back("OK");
                    } else {
                        bg_task_info->status_list_...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `emplace_back`

```
            for (const auto &table_name : table_names) {
                db_table_names.emplace_back(db_name, table_name);
            }
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `empty`

```
            segment_ids = *segment_ids_ptr;
            if (segment_ids.empty()) {
                LOG_TRACE(fmt::format("No segment to compact for ta...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `end`

```
    GlobalResourceUsage::IncrObjectCount("CompactionProcessor");
#endif
}
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `endif`

```
    GlobalResourceUsage::IncrObjectCount("CompactionProcessor");
#endif
}
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `erase`

```
            } else {
                segment_ids.erase(std::remove(segment_ids.begin(), segment_ids.end(), unsealed_id), segment_ids.end());
         ...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `error`

```
                if (status.code() == ErrorCode::kNotFound) {
                    status = Status::OK(); // Ignore the error.
                } else {
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)


## F

### `failed`

```
                if (!commit_status.ok()) {
                    LOG_ERROR(fmt::format("Commit compact table {}.{} failed: {}", db_name, table_name, com...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `false`

```
                case BGTaskType::kStopProcessor: {
                    running = false;
                    break;
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `fmt`

```
    auto compact_table = [&](const std::string &db_name, const std::string &table_name, std::shared_ptr<BGTaskInfo> &bg_task_info) {
        auto new_...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `format`

```
    auto compact_table = [&](const std::string &db_name, const std::string &table_name, std::shared_ptr<BGTaskInfo> &bg_task_info) {
        auto new_...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)


## G

### `GetCompactableSegments`

```

        std::vector<SegmentID> compactible_segment_ids = GetCompactableSegments(*table_meta, segment_ids);
        if (!compactible_segment_ids.empty...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `GetInstance`

```
std::vector<SegmentID> CompactionProcessor::GetCompactableSegments(TableMeta &table_meta, const std::vector<SegmentID> &segment_ids) {
    auto compac...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `GetRowCnt1`

```
        SegmentMeta segment_meta(segment_id, table_meta);
        auto [segment_row_cnt, segment_status] = segment_meta.GetRowCnt1();
        if (!seg...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `GetSegmentIDs1`

```
            std::vector<SegmentID> *segment_ids_ptr = nullptr;
            std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
         ...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `GetStorageMode`

```
                    // Triggered by compact command
                    StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageMo...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `GetTableMeta`

```
        TxnTimeStamp create_timestamp;
        status = new_txn_shared->GetTableMeta(db_name, table_name, db_meta, table_meta, create_timestamp);
    ...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `GetTxnStore`

```

                CompactTxnStore *compact_txn_store = static_cast<CompactTxnStore *>(new_txn_shared->GetTxnStore());
                if (compact_txn_s...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `GetUnsealedSegmentID`

```
            SegmentID unsealed_id = 0;
            status = table_meta->GetUnsealedSegmentID(unsealed_id);
            if (!status.ok()) {
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("CompactionProcessor");
#endif
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `get`

```
            if (status.ok()) {
                Status commit_status = new_txn_mgr->CommitTxn(new_txn_shared.get());
                if (!commit_status...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;
import compilation_config;
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)


## I

### `INFINITY_DEBUG`

```
CompactionProcessor::CompactionProcessor() {
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("CompactionProcessor");
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `Ignore`

```
                if (status.code() == ErrorCode::kNotFound) {
                    status = Status::OK(); // Ignore the error.
                } else {
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("CompactionProcessor");
#endif
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `InfinityContext`

```
    LOG_TRACE("Background task triggered compaction");
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    std::vect...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `Invalid`

```
                default: {
                    UnrecoverableError(fmt::format("Invalid background task: {}", (u8)bg_task->type_));
                   ...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `ifdef`

```
CompactionProcessor::CompactionProcessor() {
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("CompactionProcessor");
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `import`

```

import :compaction_process;
import :bg_task;
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:compaction_process.impl;

```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `infinity_context`

```
import :blocking_queue;
import :infinity_context;
import :base_memindex;
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:compaction_process.impl;

```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `infinity_exception`

```
import :logger;
import :infinity_exception;
import :blocking_queue;
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `info`

```

    auto compact_table = [&](const std::string &db_name, const std::string &table_name, std::shared_ptr<BGTaskInfo> &bg_task_info) {
        auto new...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `instance`

```
    LOG_TRACE("Background task triggered compaction");
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    std::vect...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `into`

```
                    // Record compact info
                    std::string task_text = fmt::format("Txn: {}, commit: {}, compact table: {}.{} with seg...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)


## J

### `join`

```
    stop_task->Wait();
    processor_thread_.join();
    // Ensure all pending tasks are processed before shutdown
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `LOG_DEBUG`

```
                    if (storage_mode == StorageMode::kWritable) {
                        LOG_DEBUG("Command compact start.");
                       ...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `LOG_ERROR`

```
                if (!commit_status.ok()) {
                    LOG_ERROR(fmt::format("Commit compact table {}.{} failed: {}", db_name, table_name, com...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `LOG_INFO`

```
void CompactionProcessor::Start() {
    LOG_INFO("Compaction processor is started.");
    processor_thread_ = std::thread([this] { Process(); });
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `LOG_TRACE`

```
void CompactionProcessor::NewNotifyCompact() {
    LOG_TRACE("Background task triggered compaction");
    auto *new_txn_mgr = InfinityContext::instanc...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `ListDatabase`

```
        std::vector<std::string> db_names;
        Status status = new_txn->ListDatabase(db_names);
        if (!status.ok()) {
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `ListTable`

```
            std::vector<std::string> table_names;
            status = new_txn->ListTable(db_name, table_names);
            if (!status.ok()) {
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `list`

```
    {
        auto *new_txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("list table for compaction"), TransactionType::kRead);

```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `logger`

```
import :bg_task;
import :logger;
import :infinity_exception;
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)


## M

### `ManualCompactTask`

```
                        LOG_DEBUG("Command compact start.");
                        auto *compact_task = static_cast<ManualCompactTask *>(bg_task.get...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `make_shared`

```
    LOG_INFO("Compaction processor is stopping.");
    std::shared_ptr<StopProcessorTask> stop_task = std::make_shared<StopProcessorTask>();
    this-...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `make_unique`

```
    {
        auto *new_txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("list table for compaction"), TransactionType::kRead);

```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `message`

```
        if (!status.ok()) {
            UnrecoverableError(status.message());
        }
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `mode`

```
                    // Triggered by compact command
                    StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageMo...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `module`

```

module infinity_core:compaction_process.impl;

```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `move`

```
            } else {
                segment_ids.erase(std::remove(segment_ids.begin(), segment_ids.end(), unsealed_id), segment_ids.end());
         ...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)


## N

### `NewCompactionAlg`

```
std::vector<SegmentID> CompactionProcessor::GetCompactableSegments(TableMeta &table_meta, const std::vector<SegmentID> &segment_ids) {
    auto compac...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `NewManualCompact`

```

Status CompactionProcessor::NewManualCompact(NewTxn *new_txn, const std::string &db_name, const std::string &table_name) {
    auto *new_txn_mgr = In...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `NewNotifyCompact`

```

void CompactionProcessor::NewNotifyCompact() {
    LOG_TRACE("Background task triggered compaction");
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `NewTxn`

```

Status CompactionProcessor::NewManualCompact(NewTxn *new_txn, const std::string &db_name, const std::string &table_name) {
    auto *new_txn_mgr = In...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `new`

```
import :txn_state;
import :new_txn_manager;
import :new_txn;
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `new_compaction_alg`

```
import :new_txn;
import :new_compaction_alg;
import :table_meta;
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `new_segment_id_`

```
                                                        fmt::join(compact_txn_store->deprecated_segment_ids_, ","),
                                  ...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `new_txn`

```
import :txn_state;
import :new_txn_manager;
import :new_txn;
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `new_txn_`

```
import :txn_state;
import :new_txn_manager;
import :new_txn;
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `new_txn_manager`

```
import :txn_state;
import :new_txn_manager;
import :new_txn;
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `new_txn_mgr`

```
    LOG_TRACE("Background task triggered compaction");
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    std::vect...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `new_txn_shared`

```
    auto compact_table = [&](const std::string &db_name, const std::string &table_name, std::shared_ptr<BGTaskInfo> &bg_task_info) {
        auto new_...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `nullptr`

```
                CompactTxnStore *compact_txn_store = static_cast<CompactTxnStore *>(new_txn_shared->GetTxnStore());
                if (compact_txn_st...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)


## P

### `Periodic`

```
                    if (storage_mode == StorageMode::kWritable) {
                        LOG_DEBUG("Periodic compact start.");
                      ...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `Process`

```

CompactionProcessor::CompactionProcessor() {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `pair`

```
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    std::vector<std::pair<std::string, std::string>> db_table_names;...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `pending`

```
    processor_thread_.join();
    // Ensure all pending tasks are processed before shutdown
    while (!task_queue_.Empty()) {
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `periodic`

```
                case BGTaskType::kNotifyCompact: {
                    // Triggered by periodic thread
                    StorageMode storage_mode = ...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `processed`

```
    processor_thread_.join();
    // Ensure all pending tasks are processed before shutdown
    while (!task_queue_.Empty()) {
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `processing`

```
            if (bg_task->type_ != BGTaskType::kStopProcessor) {
                // Skip processing any remaining tasks during shutdown
               ...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `processor`

```
void CompactionProcessor::Start() {
    LOG_INFO("Compaction processor is started.");
    processor_thread_ = std::thread([this] { Process(); });
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `processor_thread_`

```
    LOG_INFO("Compaction processor is started.");
    processor_thread_ = std::thread([this] { Process(); });
}
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)


## R

### `Record`

```
                if (compact_txn_store != nullptr) {
                    // Record compact info
                    std::string task_text = fmt::format...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `RollBackTxn`

```
                LOG_ERROR(fmt::format("Compact table {}.{} failed: {}", db_name, table_name, status.message()));
                Status rollback_statu...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `remaining`

```
            if (bg_task->type_ != BGTaskType::kStopProcessor) {
                // Skip processing any remaining tasks during shutdown
               ...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `remove`

```
            } else {
                segment_ids.erase(std::remove(segment_ids.begin(), segment_ids.end(), unsealed_id), segment_ids.end());
         ...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `result_msg`

```

    std::unique_ptr<std::string> result_msg;
    LOG_TRACE(fmt::format("Compact command triggered compaction: {}.{}", db_name, table_name));
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `result_status_`

```
                        auto *compact_task = static_cast<ManualCompactTask *>(bg_task.get());
                        compact_task->result_status_ = N...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `return`

```
        if (!status.ok()) {
            return;
        }
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `rollback_status`

```
                LOG_ERROR(fmt::format("Compact table {}.{} failed: {}", db_name, table_name, status.message()));
                Status rollback_statu...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `running`

```
void CompactionProcessor::Process() {
    bool running = true;
    while (running) {
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `SegmentID`

```
        }
        std::vector<SegmentID> segment_ids;
        {
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `SegmentMeta`

```
    for (SegmentID segment_id : segment_ids) {
        SegmentMeta segment_meta(segment_id, table_meta);
        auto [segment_row_cnt, segment_status...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `Skip`

```
            if (bg_task->type_ != BGTaskType::kStopProcessor) {
                // Skip processing any remaining tasks during shutdown
               ...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `Start`

```

void CompactionProcessor::Start() {
    LOG_INFO("Compaction processor is started.");
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `Status`

```
        std::vector<std::string> db_names;
        Status status = new_txn->ListDatabase(db_names);
        if (!status.ok()) {
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `Stop`

```

void CompactionProcessor::Stop() {
    LOG_INFO("Compaction processor is stopping.");
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `StopProcessorTask`

```
    LOG_INFO("Compaction processor is stopping.");
    std::shared_ptr<StopProcessorTask> stop_task = std::make_shared<StopProcessorTask>();
    this-...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `StorageMode`

```
                    // Triggered by compact command
                    StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageMo...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `Submit`

```
    std::shared_ptr<StopProcessorTask> stop_task = std::make_shared<StopProcessorTask>();
    this->Submit(stop_task);
    stop_task->Wait();
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `segment`

```
import :db_meta;
import :segment_meta;
import :bg_task;
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `segment_id`

```
                                                        table_name,
                                                        fmt::join(compact_txn_stor...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `segment_ids`

```
                                                        table_name,
                                                        fmt::join(compact_txn_stor...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `segment_ids_ptr`

```
        {
            std::vector<SegmentID> *segment_ids_ptr = nullptr;
            std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `segment_meta`

```
import :db_meta;
import :segment_meta;
import :bg_task;
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `segment_row_cnt`

```
        SegmentMeta segment_meta(segment_id, table_meta);
        auto [segment_row_cnt, segment_status] = segment_meta.GetRowCnt1();
        if (!seg...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `segment_status`

```
        SegmentMeta segment_meta(segment_id, table_meta);
        auto [segment_row_cnt, segment_status] = segment_meta.GetRowCnt1();
        if (!seg...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `segments`

```
                    // Record compact info
                    std::string task_text = fmt::format("Txn: {}, commit: {}, compact table: {}.{} with seg...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `shared_ptr`

```
    LOG_INFO("Compaction processor is stopping.");
    std::shared_ptr<StopProcessorTask> stop_task = std::make_shared<StopProcessorTask>();
    this-...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `shutdown`

```
    processor_thread_.join();
    // Ensure all pending tasks are processed before shutdown
    while (!task_queue_.Empty()) {
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `size`

```
        }
        task_count_ -= tasks.size();
        tasks.clear();
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `start`

```
void CompactionProcessor::Start() {
    LOG_INFO("Compaction processor is started.");
    processor_thread_ = std::thread([this] { Process(); });
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `started`

```
void CompactionProcessor::Start() {
    LOG_INFO("Compaction processor is started.");
    processor_thread_ = std::thread([this] { Process(); });
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `static_cast`

```

                CompactTxnStore *compact_txn_store = static_cast<CompactTxnStore *>(new_txn_shared->GetTxnStore());
                if (compact_txn_s...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `status`

```
import :base_memindex;
import :status;
import :wal_manager;
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `status_list_`

```
                    if (commit_status.ok()) {
                        bg_task_info->status_list_.emplace_back("OK");
                    } else {
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `stop_task`

```
    LOG_INFO("Compaction processor is stopping.");
    std::shared_ptr<StopProcessorTask> stop_task = std::make_shared<StopProcessorTask>();
    this-...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `stopped`

```
    }
    LOG_INFO("Compaction processor is stopped.");
}
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `stopping`

```
void CompactionProcessor::Stop() {
    LOG_INFO("Compaction processor is stopping.");
    std::shared_ptr<StopProcessorTask> stop_task = std::make_sha...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `storage`

```
    LOG_TRACE("Background task triggered compaction");
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    std::vect...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `storage_mode`

```
                    // Triggered by compact command
                    StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageMo...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `string`

```
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    std::vector<std::pair<std::string, std::string>> db_table_names;...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `switch`

```
        for (const auto &bg_task : tasks) {
            switch (bg_task->type_) {
                case BGTaskType::kStopProcessor: {
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)


## T

### `TableMeta`

```
        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `TransactionType`

```
    {
        auto *new_txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("list table for compaction"), TransactionType::kRead);

```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `Triggered`

```
                case BGTaskType::kManualCompact: {
                    // Triggered by compact command
                    StorageMode storage_mode = ...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `Txn`

```
    {
        auto *new_txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("list table for compaction"), TransactionType::kRead);

```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `TxnID`

```
                    std::string task_text = fmt::format("Txn: {}, commit: {}, compact table: {}.{} with segments: {} into {}",
                       ...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `TxnTimeStamp`

```
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
        status = new_txn_shared->GetTableMeta(db_name, table_nam...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `table`

```
import :new_compaction_alg;
import :table_meta;
import :db_meta;
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `table_meta`

```
import :new_compaction_alg;
import :table_meta;
import :db_meta;
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `table_name`

```
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    std::vector<std::pair<std::string, std::string>> db_table_names;...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `table_name_`

```
                        auto *compact_task = static_cast<ManualCompactTask *>(bg_task.get());
                        compact_task->result_status_ = N...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `table_names`

```
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    std::vector<std::pair<std::string, std::string>> db_table_names;...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `task`

```
import :compaction_process;
import :bg_task;
import :logger;
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `task_count_`

```
    task_queue_.Enqueue(bg_task);
    ++task_count_;
}
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `task_info_list_`

```

                    bg_task_info->task_info_list_.emplace_back(task_text);
                    if (commit_status.ok()) {
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `task_queue_`

```
    // Ensure all pending tasks are processed before shutdown
    while (!task_queue_.Empty()) {
        std::deque<std::shared_ptr<BGTask>> tasks;
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `task_text`

```
                    // Record compact info
                    std::string task_text = fmt::format("Txn: {}, commit: {}, compact table: {}.{} with seg...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `tasks`

```
    processor_thread_.join();
    // Ensure all pending tasks are processed before shutdown
    while (!task_queue_.Empty()) {
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `thread`

```
    LOG_INFO("Compaction processor is started.");
    processor_thread_ = std::thread([this] { Process(); });
}
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `tie`

```
            std::vector<SegmentID> *segment_ids_ptr = nullptr;
            std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
         ...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `triggered`

```
void CompactionProcessor::NewNotifyCompact() {
    LOG_TRACE("Background task triggered compaction");
    auto *new_txn_mgr = InfinityContext::instanc...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `true`

```
void CompactionProcessor::Process() {
    bool running = true;
    while (running) {
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `txn_state`

```
import :wal_manager;
import :txn_state;
import :new_txn_manager;
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `type_`

```
        for (const auto &bg_task : tasks) {
            if (bg_task->type_ != BGTaskType::kStopProcessor) {
                // Skip processing any rem...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)


## U

### `Uninitialized`

```
                    if (storage_mode == StorageMode::kUnInitialized) {
                        UnrecoverableError("Uninitialized storage mode");
     ...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `UnrecoverableError`

```
        if (!status.ok()) {
            UnrecoverableError(status.message());
        }
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `UpdateTxnBeginTSAndKVInstance`

```
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    new_txn_mgr->UpdateTxnBeginTSAndKVInstance(new_txn);

```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `unique_ptr`

```

    std::unique_ptr<std::string> result_msg;
    LOG_TRACE(fmt::format("Compact command triggered compaction: {}.{}", db_name, table_name));
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `unsealed_id`

```
            }
            SegmentID unsealed_id = 0;
            status = table_meta->GetUnsealedSegmentID(unsealed_id);
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `vector`

```
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    std::vector<std::pair<std::string, std::string>> db_table_names;...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `void`

```

void CompactionProcessor::Start() {
    LOG_INFO("Compaction processor is started.");
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `Wait`

```
    this->Submit(stop_task);
    stop_task->Wait();
    processor_thread_.join();
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `wal_manager`

```
import :status;
import :wal_manager;
import :txn_state;
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `while`

```
    // Ensure all pending tasks are processed before shutdown
    while (!task_queue_.Empty()) {
        std::deque<std::shared_ptr<BGTask>> tasks;
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compaction_process_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
