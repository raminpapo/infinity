# Keywords Index: mem_index_appender_impl.cpp

**Source:** `src/storage/bg_task/mem_index_appender_impl.cpp`
**Total Keywords:** 177

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `AppendMemIndexBatch`

```
    std::vector<MemoryIndexer *> memory_indexers;
    std::unordered_map<MemoryIndexer *, std::shared_ptr<AppendMemIndexBatch>> memory_indexer_map;
  ...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `AppendMemIndexTask`

```
                    if (storage_mode == StorageMode::kWritable) {
                        auto append_mem_index_task = static_cast<AppendMemIndexTask ...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `AsyncInsertBottom`

```
                        append_mem_index_batch->InsertTask(append_mem_index_task);
                        memory_indexer->AsyncInsertBottom(append_me...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `append_mem_index_batch`

```
                        }
                        AppendMemIndexBatch *append_mem_index_batch = memory_indexer_map[memory_indexer.get()].get();
      ...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `append_mem_index_task`

```
                    if (storage_mode == StorageMode::kWritable) {
                        auto append_mem_index_task = static_cast<AppendMemIndexTask ...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `append_task`

```
            memory_indexer->CommitSync();
            for (auto &append_task : append_mem_index_batch->append_tasks_) {
                append_task->C...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `append_tasks_`

```
            memory_indexer->CommitSync();
            for (auto &append_task : append_mem_index_batch->append_tasks_) {
                append_task->C...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `appender`

```

module infinity_core:mem_index_appender.impl;

```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `auto`

```

        for (const auto &bg_task : tasks) {
            switch (bg_task->type_) {
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `BGTask`

```

void MemIndexAppender::Submit(std::shared_ptr<BGTask> bg_task) {
    task_queue_.Enqueue(std::move(bg_task));
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `BGTaskType`

```
            switch (bg_task->type_) {
                case BGTaskType::kStopProcessor: {
                    stop_task_ = static_cast<StopProcessorTas...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `background`

```
                default: {
                    UnrecoverableError(fmt::format("Invalid background task: {}", (u8)bg_task->type_));
                   ...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `base_memindex`

```
import :infinity_context;
import :base_memindex;
import :status;
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `bg_task`

```
import :mem_index_appender;
import :bg_task;
import :logger;
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `blocking_queue`

```
import :infinity_exception;
import :blocking_queue;
import :infinity_context;
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `break`

```
                    stop_task_ = static_cast<StopProcessorTask *>(bg_task.get());
                    break;
                }
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `CommitSync`

```
            append_mem_index_batch->WaitForCompletion();
            memory_indexer->CommitSync();
            for (auto &append_task : append_mem_ind...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `Complete`

```
            for (auto &append_task : append_mem_index_batch->append_tasks_) {
                append_task->Complete();
            }
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `case`

```
            switch (bg_task->type_) {
                case BGTaskType::kStopProcessor: {
                    stop_task_ = static_cast<StopProcessorTas...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `clear`

```

        memory_indexer_map.clear();
        memory_indexers.clear();
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `column_vector`

```
import :new_txn;
import :column_vector;
import :mem_index;
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `const`

```

        for (const auto &bg_task : tasks) {
            switch (bg_task->type_) {
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `currently`

```
                        if (memory_indexer == nullptr) {
                            // Only used for full text index, currently
                     ...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)


## D

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::DecrObjectCount("MemIndexAppender");
#endif
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `DequeueBulk`

```
    while (true) {
        task_queue_.DequeueBulk(tasks);

```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `default`

```
                }
                default: {
                    UnrecoverableError(fmt::format("Invalid background task: {}", (u8)bg_task->type_));
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `deque`

```
void MemIndexAppender::Process() {
    std::deque<std::shared_ptr<BGTask>> tasks;
    StopProcessorTask *stop_task_{};
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `doc_count_`

```
                                                          append_mem_index_task->seq_inserted_,
                                                      ...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)


## E

### `Enqueue`

```
void MemIndexAppender::Submit(std::shared_ptr<BGTask> bg_task) {
    task_queue_.Enqueue(std::move(bg_task));
    ++task_count_;
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `emplace`

```
                            memory_indexers.push_back(memory_indexer.get());
                            memory_indexer_map.emplace(memory_indexer.get...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `end`

```

module infinity_core:mem_index_appender.impl;

```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `endif`

```
    GlobalResourceUsage::IncrObjectCount("MemIndexAppender");
#endif
}
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `find`

```
                        }
                        if (memory_indexer_map.find(memory_indexer.get()) == memory_indexer_map.end()) {
                   ...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `fmt`

```
                default: {
                    UnrecoverableError(fmt::format("Invalid background task: {}", (u8)bg_task->type_));
                   ...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `format`

```
                default: {
                    UnrecoverableError(fmt::format("Invalid background task: {}", (u8)bg_task->type_));
                   ...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `full`

```
                        if (memory_indexer == nullptr) {
                            // Only used for full text index, currently
                     ...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)


## G

### `GetFulltextIndex`

```
                        auto append_mem_index_task = static_cast<AppendMemIndexTask *>(bg_task.get());
                        std::shared_ptr<MemoryI...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `GetStorageMode`

```
                case BGTaskType::kAppendMemIndex: {
                    StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageMo...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("MemIndexAppender");
#endif
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `get`

```
                case BGTaskType::kStopProcessor: {
                    stop_task_ = static_cast<StopProcessorTask *>(bg_task.get());
                 ...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;

```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)


## I

### `INFINITY_DEBUG`

```
MemIndexAppender::MemIndexAppender() {
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("MemIndexAppender");
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("MemIndexAppender");
#endif
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `InfinityContext`

```
                case BGTaskType::kAppendMemIndex: {
                    StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageMo...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `InsertTask`

```
                        AppendMemIndexBatch *append_mem_index_batch = memory_indexer_map[memory_indexer.get()].get();
                        append_m...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `Invalid`

```
                default: {
                    UnrecoverableError(fmt::format("Invalid background task: {}", (u8)bg_task->type_));
                   ...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `ifdef`

```
MemIndexAppender::MemIndexAppender() {
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("MemIndexAppender");
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `import`

```

import :mem_index_appender;
import :bg_task;
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `index`

```

module infinity_core:mem_index_appender.impl;

```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:mem_index_appender.impl;

```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `infinity_context`

```
import :blocking_queue;
import :infinity_context;
import :base_memindex;
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:mem_index_appender.impl;

```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `infinity_exception`

```
import :logger;
import :infinity_exception;
import :blocking_queue;
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `input_column_`

```
                        append_mem_index_batch->InsertTask(append_mem_index_task);
                        memory_indexer->AsyncInsertBottom(append_me...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `instance`

```
                case BGTaskType::kAppendMemIndex: {
                    StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageMo...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `inverted`

```
                            // Only used for full text index, currently
                            UnrecoverableError("Not inverted index");
        ...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)


## J

### `join`

```
    stop_task->Wait();
    processor_thread_.join();
    LOG_INFO("Mem index appender is stopped.");
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `LOG_INFO`

```
void MemIndexAppender::Start() {
    LOG_INFO("Mem index appender is started.");
    processor_thread_ = std::thread([this] { Process(); });
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `logger`

```
import :bg_task;
import :logger;
import :infinity_exception;
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)


## M

### `Mem`

```

MemIndexAppender::MemIndexAppender() {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `MemIndexAppender`

```

MemIndexAppender::MemIndexAppender() {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `MemoryIndexer`

```
    StopProcessorTask *stop_task_{};
    std::vector<MemoryIndexer *> memory_indexers;
    std::unordered_map<MemoryIndexer *, std::shared_ptr<AppendM...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `make_shared`

```
    LOG_INFO("Mem index appender is stopping.");
    std::shared_ptr<StopProcessorTask> stop_task = std::make_shared<StopProcessorTask>();
    this->S...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `mem_index`

```

module infinity_core:mem_index_appender.impl;

```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `mem_index_`

```

module infinity_core:mem_index_appender.impl;

```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `mem_index_appender`

```

module infinity_core:mem_index_appender.impl;

```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `memory_indexer`

```
import :mem_index;
import :memory_indexer;

```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `memory_indexer_map`

```
    std::vector<MemoryIndexer *> memory_indexers;
    std::unordered_map<MemoryIndexer *, std::shared_ptr<AppendMemIndexBatch>> memory_indexer_map;
  ...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `memory_indexers`

```
    StopProcessorTask *stop_task_{};
    std::vector<MemoryIndexer *> memory_indexers;
    std::unordered_map<MemoryIndexer *, std::shared_ptr<AppendM...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `mode`

```
                case BGTaskType::kAppendMemIndex: {
                    StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageMo...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `module`

```

module infinity_core:mem_index_appender.impl;

```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `move`

```
void MemIndexAppender::Submit(std::shared_ptr<BGTask> bg_task) {
    task_queue_.Enqueue(std::move(bg_task));
    ++task_count_;
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)


## N

### `Not`

```
                            // Only used for full text index, currently
                            UnrecoverableError("Not inverted index");
        ...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `new_txn`

```
import :wal_manager;
import :new_txn_manager;
import :new_txn;
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `new_txn_manager`

```
import :wal_manager;
import :new_txn_manager;
import :new_txn;
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `nullptr`

```
                        std::shared_ptr<MemoryIndexer> memory_indexer = append_mem_index_task->mem_index_->GetFulltextIndex();
                       ...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)


## O

### `Only`

```
                        if (memory_indexer == nullptr) {
                            // Only used for full text index, currently
                     ...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `offset_`

```
                        memory_indexer->AsyncInsertBottom(append_mem_index_task->input_column_,
                                                      ...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)


## P

### `Process`

```
    LOG_INFO("Mem index appender is started.");
    processor_thread_ = std::thread([this] { Process(); });
}
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `processor_thread_`

```
    LOG_INFO("Mem index appender is started.");
    processor_thread_ = std::thread([this] { Process(); });
}
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `push_back`

```
                        if (memory_indexer_map.find(memory_indexer.get()) == memory_indexer_map.end()) {
                            memory_indexers.p...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `row_cnt_`

```
                                                          append_mem_index_task->offset_,
                                                          ap...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `Start`

```

void MemIndexAppender::Start() {
    LOG_INFO("Mem index appender is started.");
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `Stop`

```

void MemIndexAppender::Stop() {
    LOG_INFO("Mem index appender is stopping.");
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `StopProcessorTask`

```
    LOG_INFO("Mem index appender is stopping.");
    std::shared_ptr<StopProcessorTask> stop_task = std::make_shared<StopProcessorTask>();
    this->S...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `StorageMode`

```
                case BGTaskType::kAppendMemIndex: {
                    StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageMo...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `Submit`

```
    std::shared_ptr<StopProcessorTask> stop_task = std::make_shared<StopProcessorTask>();
    this->Submit(stop_task);
    stop_task->Wait();
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `seq_inserted_`

```
                                                          append_mem_index_task->row_cnt_,
                                                          a...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `shared_ptr`

```
    LOG_INFO("Mem index appender is stopping.");
    std::shared_ptr<StopProcessorTask> stop_task = std::make_shared<StopProcessorTask>();
    this->S...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `size`

```

        task_count_ -= tasks.size();

```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `started`

```
void MemIndexAppender::Start() {
    LOG_INFO("Mem index appender is started.");
    processor_thread_ = std::thread([this] { Process(); });
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `static_cast`

```
                case BGTaskType::kStopProcessor: {
                    stop_task_ = static_cast<StopProcessorTask *>(bg_task.get());
                 ...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `status`

```
import :base_memindex;
import :status;
import :wal_manager;
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `stop_task`

```
    LOG_INFO("Mem index appender is stopping.");
    std::shared_ptr<StopProcessorTask> stop_task = std::make_shared<StopProcessorTask>();
    this->S...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `stop_task_`

```
    std::deque<std::shared_ptr<BGTask>> tasks;
    StopProcessorTask *stop_task_{};
    std::vector<MemoryIndexer *> memory_indexers;
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `stopped`

```
    processor_thread_.join();
    LOG_INFO("Mem index appender is stopped.");
}
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `stopping`

```
void MemIndexAppender::Stop() {
    LOG_INFO("Mem index appender is stopping.");
    std::shared_ptr<StopProcessorTask> stop_task = std::make_shared<S...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `storage`

```
                case BGTaskType::kAppendMemIndex: {
                    StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageMo...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `storage_mode`

```
                case BGTaskType::kAppendMemIndex: {
                    StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageMo...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `switch`

```
        for (const auto &bg_task : tasks) {
            switch (bg_task->type_) {
                case BGTaskType::kStopProcessor: {
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)


## T

### `task`

```
import :mem_index_appender;
import :bg_task;
import :logger;
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `task_count_`

```
    task_queue_.Enqueue(std::move(bg_task));
    ++task_count_;
}
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `task_queue_`

```
void MemIndexAppender::Submit(std::shared_ptr<BGTask> bg_task) {
    task_queue_.Enqueue(std::move(bg_task));
    ++task_count_;
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `tasks`

```
void MemIndexAppender::Process() {
    std::deque<std::shared_ptr<BGTask>> tasks;
    StopProcessorTask *stop_task_{};
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `text`

```
import :blocking_queue;
import :infinity_context;
import :base_memindex;
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `thread`

```
    LOG_INFO("Mem index appender is started.");
    processor_thread_ = std::thread([this] { Process(); });
}
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `true`

```
    std::unordered_map<MemoryIndexer *, std::shared_ptr<AppendMemIndexBatch>> memory_indexer_map;
    while (true) {
        task_queue_.DequeueBulk(t...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `type_`

```
        for (const auto &bg_task : tasks) {
            switch (bg_task->type_) {
                case BGTaskType::kStopProcessor: {
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)


## U

### `Uninitialized`

```
                    if (storage_mode == StorageMode::kUnInitialized) {
                        UnrecoverableError("Uninitialized storage mode");
     ...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `UnrecoverableError`

```
                    if (storage_mode == StorageMode::kUnInitialized) {
                        UnrecoverableError("Uninitialized storage mode");
     ...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `unordered_map`

```
    std::vector<MemoryIndexer *> memory_indexers;
    std::unordered_map<MemoryIndexer *, std::shared_ptr<AppendMemIndexBatch>> memory_indexer_map;
  ...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `used`

```
                        if (memory_indexer == nullptr) {
                            // Only used for full text index, currently
                     ...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `vector`

```
import :new_txn;
import :column_vector;
import :mem_index;
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `void`

```

void MemIndexAppender::Start() {
    LOG_INFO("Mem index appender is started.");
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `Wait`

```
    this->Submit(stop_task);
    stop_task->Wait();
    processor_thread_.join();
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `WaitForCompletion`

```
            AppendMemIndexBatch *append_mem_index_batch = memory_indexer_map[memory_indexer].get();
            append_mem_index_batch->WaitForComplet...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `wal_manager`

```
import :status;
import :wal_manager;
import :new_txn_manager;
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `while`

```
    std::unordered_map<MemoryIndexer *, std::shared_ptr<AppendMemIndexBatch>> memory_indexer_map;
    while (true) {
        task_queue_.DequeueBulk(t...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mem_index_appender_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
