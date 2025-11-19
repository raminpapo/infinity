# Keywords Index: optimization_process_impl.cpp

**Source:** `src/storage/bg_task/optimization_process_impl.cpp`
**Total Keywords:** 235

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `AddTaskInfo`

```
    if (!bg_task_info->task_info_list_.empty()) {
        new_txn_mgr->AddTaskInfo(bg_task_info);
    }
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `all`

```
    processor_thread_.join();
    // Ensure all pending tasks are processed before shutdown
    while (!task_queue_.Empty()) {
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `any`

```
            if (bg_task->type_ != BGTaskType::kStopProcessor) {
                // Skip processing any remaining tasks during shutdown
               ...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `auto`

```
        task_queue_.DequeueBulk(tasks);
        for (const auto &bg_task : tasks) {
            if (bg_task->type_ != BGTaskType::kStopProcessor) {
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `BGTask`

```
    while (!task_queue_.Empty()) {
        std::deque<std::shared_ptr<BGTask>> tasks;
        task_queue_.DequeueBulk(tasks);
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `BGTaskInfo`

```

    std::shared_ptr<BGTaskInfo> bg_task_info = std::make_shared<BGTaskInfo>(BGTaskType::kNotifyOptimize);
    Status status = new_txn_shared->Optimiz...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `BGTaskType`

```
        for (const auto &bg_task : tasks) {
            if (bg_task->type_ != BGTaskType::kStopProcessor) {
                // Skip processing any rem...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `BeginTS`

```
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    new_txn_mgr->UpdateTxnBeginTSAndKVInstance(new_txn);
    return ...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `BeginTxnShared`

```
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    auto new_txn_shared = new_txn_mgr->BeginTxnShared(std::make_uniq...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `background`

```
                default: {
                    UnrecoverableError(fmt::format("Invalid background task: {}", (u8)bg_task->type_));
                   ...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `base_memindex`

```
import :infinity_context;
import :base_memindex;
import :status;
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `base_txn_store`

```
import :bg_task;
import :base_txn_store;

```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `before`

```
    processor_thread_.join();
    // Ensure all pending tasks are processed before shutdown
    while (!task_queue_.Empty()) {
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `begin`

```
    auto new_txn_shared = new_txn_mgr->BeginTxnShared(std::make_unique<std::string>("optimize index"), TransactionType::kOptimizeIndex);
    LOG_INFO(...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `bg_task`

```
import :optimization_process;
import :bg_task;
import :logger;
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `bg_task_info`

```

    std::shared_ptr<BGTaskInfo> bg_task_info = std::make_shared<BGTaskInfo>(BGTaskType::kNotifyOptimize);
    Status status = new_txn_shared->Optimiz...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `blocking_queue`

```
import :infinity_exception;
import :blocking_queue;
import :infinity_context;
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `bool`

```
void OptimizationProcessor::Process() {
    bool running = true;
    while (running) {
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `break`

```
                    running = false;
                    break;
                }
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `ChunkID`

```
                size_t size = store_entry.new_chunk_infos_.size();
                std::vector<ChunkID> chunk_ids(size);
                for (size_t i...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `Command`

```
                    if (storage_mode == StorageMode::kWritable) {
                        LOG_DEBUG("Command optimize start.");
                      ...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `Commit`

```
    if (status.ok()) {
        Status commit_status = new_txn_mgr->CommitTxn(new_txn_shared.get());
        if (!commit_status.ok()) {
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `CommitTS`

```
                                                    new_txn_shared->TxnID(),
                                                    new_txn_shared->Commi...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `CommitTxn`

```
    if (status.ok()) {
        Status commit_status = new_txn_mgr->CommitTxn(new_txn_shared.get());
        if (!commit_status.ok()) {
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `Complete`

```
            }
            bg_task->Complete();
        }
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `case`

```
            switch (bg_task->type_) {
                case BGTaskType::kStopProcessor: {
                    running = false;
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `chunk_id_`

```
                for (size_t i = 0; i < size; ++i) {
                    chunk_ids[i] = store_entry.new_chunk_infos_[i].chunk_id_;
                }
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `chunk_ids`

```
                size_t size = store_entry.new_chunk_infos_.size();
                std::vector<ChunkID> chunk_ids(size);
                for (size_t i...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `chunks`

```
                }
                std::string task_text = fmt::format("Txn: {}, commit: {}, optimize index: {}.{}.{} segment: {} with chunks: {} into ...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `clear`

```
        task_count_ -= tasks.size();
        tasks.clear();
    }
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `command`

```
                case BGTaskType::kManualOptimize: {
                    // Triggered by optimize command
                    StorageMode storage_mode ...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `commit`

```
    if (status.ok()) {
        Status commit_status = new_txn_mgr->CommitTxn(new_txn_shared.get());
        if (!commit_status.ok()) {
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `commit_status`

```
    if (status.ok()) {
        Status commit_status = new_txn_mgr->CommitTxn(new_txn_shared.get());
        if (!commit_status.ok()) {
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `compilation_config`

```
import global_resource_usage;
import compilation_config;

```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `const`

```
        task_queue_.DequeueBulk(tasks);
        for (const auto &bg_task : tasks) {
            if (bg_task->type_ != BGTaskType::kStopProcessor) {
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `continue`

```
                // Skip processing any remaining tasks during shutdown
                continue;
            }
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)


## D

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::DecrObjectCount("OptimizationProcessor");
#endif
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `DequeueBulk`

```
        std::deque<std::shared_ptr<BGTask>> tasks;
        task_queue_.DequeueBulk(tasks);
        for (const auto &bg_task : tasks) {
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `db_meta`

```
import :table_meta;
import :db_meta;
import :segment_meta;
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `db_name`

```

Status OptimizationProcessor::NewManualOptimize(NewTxn *new_txn, const std::string &db_name, const std::string &table_name) {
    auto *new_txn_mgr =...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `db_name_`

```
                                                    new_txn_shared->CommitTS(),
                                                    store_entry.db_nam...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `default`

```
                }
                default: {
                    UnrecoverableError(fmt::format("Invalid background task: {}", (u8)bg_task->type_));
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `deprecate_chunks_`

```
                                                    store_entry.segment_id_,
                                                    fmt::join(store_entry...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `deque`

```
    while (!task_queue_.Empty()) {
        std::deque<std::shared_ptr<BGTask>> tasks;
        task_queue_.DequeueBulk(tasks);
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `done`

```
                        NewNotifyOptimize();
                        LOG_DEBUG("Optimize done.");
                    }
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `during`

```
            if (bg_task->type_ != BGTaskType::kStopProcessor) {
                // Skip processing any remaining tasks during shutdown
               ...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)


## E

### `Empty`

```
    // Ensure all pending tasks are processed before shutdown
    while (!task_queue_.Empty()) {
        std::deque<std::shared_ptr<BGTask>> tasks;
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `Enqueue`

```
void OptimizationProcessor::Submit(const std::shared_ptr<BGTask> &bg_task) {
    task_queue_.Enqueue(bg_task);
    ++task_count_;
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `Ensure`

```
    processor_thread_.join();
    // Ensure all pending tasks are processed before shutdown
    while (!task_queue_.Empty()) {
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `else`

```
                    bg_task_info->status_list_.emplace_back("OK");
                } else {
                    bg_task_info->status_list_.emplace_bac...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `emplace_back`

```
                LOG_DEBUG(task_text);
                bg_task_info->task_info_list_.emplace_back(task_text);
                if (commit_status.ok()) {
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `empty`

```

    if (!bg_task_info->task_info_list_.empty()) {
        new_txn_mgr->AddTaskInfo(bg_task_info);
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `end`

```
    GlobalResourceUsage::IncrObjectCount("OptimizationProcessor");
#endif
}
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `endif`

```
    GlobalResourceUsage::IncrObjectCount("OptimizationProcessor");
#endif
}
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `entries_`

```
        if (optimize_idx_store != nullptr) {
            for (const OptimizeIndexStoreEntry &store_entry : optimize_idx_store->entries_) {
           ...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)


## F

### `failed`

```
        if (!commit_status.ok()) {
            LOG_ERROR(fmt::format("Commit optimize all indexes failed: {}", commit_status.message()));
        }
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `false`

```
                case BGTaskType::kStopProcessor: {
                    running = false;
                    break;
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `fmt`

```
    auto new_txn_shared = new_txn_mgr->BeginTxnShared(std::make_unique<std::string>("optimize index"), TransactionType::kOptimizeIndex);
    LOG_INFO(...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `format`

```
    auto new_txn_shared = new_txn_mgr->BeginTxnShared(std::make_unique<std::string>("optimize index"), TransactionType::kOptimizeIndex);
    LOG_INFO(...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)


## G

### `GetStorageMode`

```
                    // Triggered by optimize command
                    StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageM...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `GetTxnStore`

```

        OptimizeIndexTxnStore *optimize_idx_store = static_cast<OptimizeIndexTxnStore *>(new_txn_shared->GetTxnStore());
        if (optimize_idx_sto...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("OptimizationProcessor");
#endif
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `get`

```
    if (status.ok()) {
        Status commit_status = new_txn_mgr->CommitTxn(new_txn_shared.get());
        if (!commit_status.ok()) {
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;
import compilation_config;
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)


## I

### `INFINITY_DEBUG`

```
OptimizationProcessor::OptimizationProcessor() {
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("OptimizationProcessor");
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("OptimizationProcessor");
#endif
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `InfinityContext`

```
Status OptimizationProcessor::NewManualOptimize(NewTxn *new_txn, const std::string &db_name, const std::string &table_name) {
    auto *new_txn_mgr = ...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `Invalid`

```
                default: {
                    UnrecoverableError(fmt::format("Invalid background task: {}", (u8)bg_task->type_));
                   ...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `ifdef`

```
OptimizationProcessor::OptimizationProcessor() {
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("OptimizationProcessor");
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `import`

```

import :optimization_process;
import :bg_task;
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `index`

```
import :infinity_context;
import :base_memindex;
import :status;
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `index_name_`

```
                                                    store_entry.table_name_,
                                                    store_entry.index_nam...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `indexes`

```
    auto new_txn_shared = new_txn_mgr->BeginTxnShared(std::make_unique<std::string>("optimize index"), TransactionType::kOptimizeIndex);
    LOG_INFO(...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:optimization_process.impl;

```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `infinity_context`

```
import :blocking_queue;
import :infinity_context;
import :base_memindex;
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:optimization_process.impl;

```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `infinity_exception`

```
import :logger;
import :infinity_exception;
import :blocking_queue;
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `instance`

```
Status OptimizationProcessor::NewManualOptimize(NewTxn *new_txn, const std::string &db_name, const std::string &table_name) {
    auto *new_txn_mgr = ...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `into`

```
                }
                std::string task_text = fmt::format("Txn: {}, commit: {}, optimize index: {}.{}.{} segment: {} with chunks: {} into ...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)


## J

### `join`

```
    stop_task->Wait();
    processor_thread_.join();
    // Ensure all pending tasks are processed before shutdown
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `LOG_DEBUG`

```

                LOG_DEBUG(task_text);
                bg_task_info->task_info_list_.emplace_back(task_text);
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `LOG_ERROR`

```
        if (!commit_status.ok()) {
            LOG_ERROR(fmt::format("Commit optimize all indexes failed: {}", commit_status.message()));
        }
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `LOG_INFO`

```
void OptimizationProcessor::Start() {
    LOG_INFO("Optimization processor is started.");
    processor_thread_ = std::thread([this] { Process(); });
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `logger`

```
import :bg_task;
import :logger;
import :infinity_exception;
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)


## M

### `ManualOptimizeTask`

```
                        LOG_DEBUG("Command optimize start.");
                        auto *optimize_task = static_cast<ManualOptimizeTask *>(bg_task....
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `make_shared`

```
    LOG_INFO("Optimization processor is stopping.");
    std::shared_ptr<StopProcessorTask> stop_task = std::make_shared<StopProcessorTask>();
    thi...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `make_unique`

```
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    auto new_txn_shared = new_txn_mgr->BeginTxnShared(std::make_uniq...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `message`

```
        if (!commit_status.ok()) {
            LOG_ERROR(fmt::format("Commit optimize all indexes failed: {}", commit_status.message()));
        }
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `mode`

```
                    // Triggered by optimize command
                    StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageM...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `module`

```

module infinity_core:optimization_process.impl;

```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)


## N

### `NewManualOptimize`

```

Status OptimizationProcessor::NewManualOptimize(NewTxn *new_txn, const std::string &db_name, const std::string &table_name) {
    auto *new_txn_mgr =...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `NewNotifyOptimize`

```

void OptimizationProcessor::NewNotifyOptimize() {
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `NewTxn`

```

Status OptimizationProcessor::NewManualOptimize(NewTxn *new_txn, const std::string &db_name, const std::string &table_name) {
    auto *new_txn_mgr =...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `new_chunk_infos_`

```
            for (const OptimizeIndexStoreEntry &store_entry : optimize_idx_store->entries_) {
                size_t size = store_entry.new_chunk_info...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `new_txn`

```
import :txn_state;
import :new_txn_manager;
import :new_txn;
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `new_txn_`

```
import :txn_state;
import :new_txn_manager;
import :new_txn;
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `new_txn_manager`

```
import :txn_state;
import :new_txn_manager;
import :new_txn;
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `new_txn_mgr`

```
Status OptimizationProcessor::NewManualOptimize(NewTxn *new_txn, const std::string &db_name, const std::string &table_name) {
    auto *new_txn_mgr = ...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `new_txn_shared`

```
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    auto new_txn_shared = new_txn_mgr->BeginTxnShared(std::make_uniq...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `nullptr`

```
        OptimizeIndexTxnStore *optimize_idx_store = static_cast<OptimizeIndexTxnStore *>(new_txn_shared->GetTxnStore());
        if (optimize_idx_stor...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)


## O

### `Optimization`

```

OptimizationProcessor::OptimizationProcessor() {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `OptimizationProcessor`

```

OptimizationProcessor::OptimizationProcessor() {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `Optimize`

```

Status OptimizationProcessor::NewManualOptimize(NewTxn *new_txn, const std::string &db_name, const std::string &table_name) {
    auto *new_txn_mgr =...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `OptimizeAllIndexes`

```
    std::shared_ptr<BGTaskInfo> bg_task_info = std::make_shared<BGTaskInfo>(BGTaskType::kNotifyOptimize);
    Status status = new_txn_shared->Optimize...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `OptimizeIndexStoreEntry`

```
        if (optimize_idx_store != nullptr) {
            for (const OptimizeIndexStoreEntry &store_entry : optimize_idx_store->entries_) {
           ...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `OptimizeIndexTxnStore`

```

        OptimizeIndexTxnStore *optimize_idx_store = static_cast<OptimizeIndexTxnStore *>(new_txn_shared->GetTxnStore());
        if (optimize_idx_sto...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `OptimizeTableIndexes`

```
    new_txn_mgr->UpdateTxnBeginTSAndKVInstance(new_txn);
    return new_txn->OptimizeTableIndexes(db_name, table_name);
}
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `optimization_process`

```

module infinity_core:optimization_process.impl;

```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `optimize`

```
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    auto new_txn_shared = new_txn_mgr->BeginTxnShared(std::make_uniq...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `optimize_idx_store`

```

        OptimizeIndexTxnStore *optimize_idx_store = static_cast<OptimizeIndexTxnStore *>(new_txn_shared->GetTxnStore());
        if (optimize_idx_sto...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `optimize_task`

```
                        LOG_DEBUG("Command optimize start.");
                        auto *optimize_task = static_cast<ManualOptimizeTask *>(bg_task....
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)


## P

### `Process`

```

OptimizationProcessor::OptimizationProcessor() {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `pending`

```
    processor_thread_.join();
    // Ensure all pending tasks are processed before shutdown
    while (!task_queue_.Empty()) {
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `processed`

```
    processor_thread_.join();
    // Ensure all pending tasks are processed before shutdown
    while (!task_queue_.Empty()) {
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `processing`

```
            if (bg_task->type_ != BGTaskType::kStopProcessor) {
                // Skip processing any remaining tasks during shutdown
               ...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `processor`

```
void OptimizationProcessor::Start() {
    LOG_INFO("Optimization processor is started.");
    processor_thread_ = std::thread([this] { Process(); });
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `processor_thread_`

```
    LOG_INFO("Optimization processor is started.");
    processor_thread_ = std::thread([this] { Process(); });
}
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)


## R

### `RollBackTxn`

```
        LOG_ERROR(fmt::format("optimize all indexes failed: {}", status.message()));
        Status rollback_status = new_txn_mgr->RollBackTxn(new_txn...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `remaining`

```
            if (bg_task->type_ != BGTaskType::kStopProcessor) {
                // Skip processing any remaining tasks during shutdown
               ...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `result_status_`

```
                        auto *optimize_task = static_cast<ManualOptimizeTask *>(bg_task.get());
                        optimize_task->result_status_ ...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `return`

```
    new_txn_mgr->UpdateTxnBeginTSAndKVInstance(new_txn);
    return new_txn->OptimizeTableIndexes(db_name, table_name);
}
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `rollback_status`

```
        LOG_ERROR(fmt::format("optimize all indexes failed: {}", status.message()));
        Status rollback_status = new_txn_mgr->RollBackTxn(new_txn...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `running`

```
void OptimizationProcessor::Process() {
    bool running = true;
    while (running) {
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `Skip`

```
            if (bg_task->type_ != BGTaskType::kStopProcessor) {
                // Skip processing any remaining tasks during shutdown
               ...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `Start`

```

void OptimizationProcessor::Start() {
    LOG_INFO("Optimization processor is started.");
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `Status`

```

Status OptimizationProcessor::NewManualOptimize(NewTxn *new_txn, const std::string &db_name, const std::string &table_name) {
    auto *new_txn_mgr =...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `Stop`

```

void OptimizationProcessor::Stop() {
    LOG_INFO("Optimization processor is stopping.");
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `StopProcessorTask`

```
    LOG_INFO("Optimization processor is stopping.");
    std::shared_ptr<StopProcessorTask> stop_task = std::make_shared<StopProcessorTask>();
    thi...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `StorageMode`

```
                    // Triggered by optimize command
                    StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageM...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `Submit`

```
    std::shared_ptr<StopProcessorTask> stop_task = std::make_shared<StopProcessorTask>();
    this->Submit(stop_task);
    stop_task->Wait();
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `segment`

```
import :db_meta;
import :segment_meta;
import :bg_task;
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `segment_id_`

```
                                                    store_entry.index_name_,
                                                    store_entry.segment_i...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `segment_meta`

```
import :db_meta;
import :segment_meta;
import :bg_task;
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `shared_ptr`

```
    LOG_INFO("Optimization processor is stopping.");
    std::shared_ptr<StopProcessorTask> stop_task = std::make_shared<StopProcessorTask>();
    thi...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `shutdown`

```
    processor_thread_.join();
    // Ensure all pending tasks are processed before shutdown
    while (!task_queue_.Empty()) {
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `size`

```
            for (const OptimizeIndexStoreEntry &store_entry : optimize_idx_store->entries_) {
                size_t size = store_entry.new_chunk_info...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `size_t`

```
            for (const OptimizeIndexStoreEntry &store_entry : optimize_idx_store->entries_) {
                size_t size = store_entry.new_chunk_info...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `start`

```
void OptimizationProcessor::Start() {
    LOG_INFO("Optimization processor is started.");
    processor_thread_ = std::thread([this] { Process(); });
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `started`

```
void OptimizationProcessor::Start() {
    LOG_INFO("Optimization processor is started.");
    processor_thread_ = std::thread([this] { Process(); });
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `static_cast`

```

        OptimizeIndexTxnStore *optimize_idx_store = static_cast<OptimizeIndexTxnStore *>(new_txn_shared->GetTxnStore());
        if (optimize_idx_sto...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `status`

```
import :base_memindex;
import :status;
import :wal_manager;
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `status_list_`

```
                if (commit_status.ok()) {
                    bg_task_info->status_list_.emplace_back("OK");
                } else {
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `stop_task`

```
    LOG_INFO("Optimization processor is stopping.");
    std::shared_ptr<StopProcessorTask> stop_task = std::make_shared<StopProcessorTask>();
    thi...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `stopped`

```
    }
    LOG_INFO("Optimization processor is stopped.");
}
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `stopping`

```
void OptimizationProcessor::Stop() {
    LOG_INFO("Optimization processor is stopping.");
    std::shared_ptr<StopProcessorTask> stop_task = std::make...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `storage`

```
Status OptimizationProcessor::NewManualOptimize(NewTxn *new_txn, const std::string &db_name, const std::string &table_name) {
    auto *new_txn_mgr = ...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `storage_mode`

```
                    // Triggered by optimize command
                    StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageM...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `store_entry`

```
        if (optimize_idx_store != nullptr) {
            for (const OptimizeIndexStoreEntry &store_entry : optimize_idx_store->entries_) {
           ...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `string`

```

Status OptimizationProcessor::NewManualOptimize(NewTxn *new_txn, const std::string &db_name, const std::string &table_name) {
    auto *new_txn_mgr =...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `switch`

```
        for (const auto &bg_task : tasks) {
            switch (bg_task->type_) {
                case BGTaskType::kStopProcessor: {
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)


## T

### `TransactionType`

```
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    auto new_txn_shared = new_txn_mgr->BeginTxnShared(std::make_uniq...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `Triggered`

```
                case BGTaskType::kManualOptimize: {
                    // Triggered by optimize command
                    StorageMode storage_mode ...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `Txn`

```

Status OptimizationProcessor::NewManualOptimize(NewTxn *new_txn, const std::string &db_name, const std::string &table_name) {
    auto *new_txn_mgr =...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `TxnID`

```
                std::string task_text = fmt::format("Txn: {}, commit: {}, optimize index: {}.{}.{} segment: {} with chunks: {} into {}",
             ...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `table_meta`

```
import :new_txn;
import :table_meta;
import :db_meta;
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `table_name`

```

Status OptimizationProcessor::NewManualOptimize(NewTxn *new_txn, const std::string &db_name, const std::string &table_name) {
    auto *new_txn_mgr =...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `table_name_`

```
                                                    store_entry.db_name_,
                                                    store_entry.table_name_,...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `task`

```
import :optimization_process;
import :bg_task;
import :logger;
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `task_count_`

```
    task_queue_.Enqueue(bg_task);
    ++task_count_;
}
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `task_info_list_`

```
                LOG_DEBUG(task_text);
                bg_task_info->task_info_list_.emplace_back(task_text);
                if (commit_status.ok()) {
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `task_queue_`

```
    // Ensure all pending tasks are processed before shutdown
    while (!task_queue_.Empty()) {
        std::deque<std::shared_ptr<BGTask>> tasks;
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `task_text`

```
                }
                std::string task_text = fmt::format("Txn: {}, commit: {}, optimize index: {}.{}.{} segment: {} with chunks: {} into ...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `tasks`

```
    processor_thread_.join();
    // Ensure all pending tasks are processed before shutdown
    while (!task_queue_.Empty()) {
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `thread`

```
    LOG_INFO("Optimization processor is started.");
    processor_thread_ = std::thread([this] { Process(); });
}
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `true`

```
void OptimizationProcessor::Process() {
    bool running = true;
    while (running) {
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `txn_state`

```
import :wal_manager;
import :txn_state;
import :new_txn_manager;
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `type_`

```
        for (const auto &bg_task : tasks) {
            if (bg_task->type_ != BGTaskType::kStopProcessor) {
                // Skip processing any rem...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)


## U

### `Uninitialized`

```
                    if (storage_mode == StorageMode::kUnInitialized) {
                        UnrecoverableError("Uninitialized storage mode");
     ...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `UnrecoverableError`

```
        if (!rollback_status.ok()) {
            UnrecoverableError(rollback_status.message());
        }
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `UpdateTxnBeginTSAndKVInstance`

```
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    new_txn_mgr->UpdateTxnBeginTSAndKVInstance(new_txn);
    return ...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `vector`

```
                size_t size = store_entry.new_chunk_infos_.size();
                std::vector<ChunkID> chunk_ids(size);
                for (size_t i...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `void`

```

void OptimizationProcessor::Start() {
    LOG_INFO("Optimization processor is started.");
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `Wait`

```
    this->Submit(stop_task);
    stop_task->Wait();
    processor_thread_.join();
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `wal_manager`

```
import :status;
import :wal_manager;
import :txn_state;
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `while`

```
    // Ensure all pending tasks are processed before shutdown
    while (!task_queue_.Empty()) {
        std::deque<std::shared_ptr<BGTask>> tasks;
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](optimization_process_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
