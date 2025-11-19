# Keywords Index: background_process_impl.cpp

**Source:** `src/storage/bg_task/background_process_impl.cpp`
**Total Keywords:** 183

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `AddTaskInfo`

```
                            }
                            new_txn_mgr->AddTaskInfo(bg_task_info);
                        }
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `auto`

```

        for (const auto &bg_task : tasks) {
            switch (bg_task->type_) {
```

[↑ Back to docs](background_process_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `BGTask`

```

BGTaskProcessor::BGTaskProcessor() = default;
BGTaskProcessor::~BGTaskProcessor() = default;
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `BGTaskInfo`

```
                            TxnTimeStamp clean_ts = cleanup_txn_store->timestamp_;
                            std::shared_ptr<BGTaskInfo> bg_task_inf...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `BGTaskProcessor`

```

BGTaskProcessor::BGTaskProcessor() = default;
BGTaskProcessor::~BGTaskProcessor() = default;
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `BGTaskType`

```
            switch (bg_task->type_) {
                case BGTaskType::kStopProcessor: {
                    LOG_INFO("Stop the background processor")...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `Background`

```
    processor_thread_ = std::thread([this] { Process(); });
    LOG_INFO("Background processor is started.");
}
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `BeginTxnShared`

```
                        auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
                        auto new_txn_shared = ne...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `background`

```

module infinity_core:background_process.impl;

```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `background_process`

```

module infinity_core:background_process.impl;

```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `base_txn_store`

```
import :new_txn_manager;
import :base_txn_store;
import :txn_state;
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `bg_task`

```
import :background_process;
import :bg_task;
import :logger;
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `bg_task_info`

```
                            TxnTimeStamp clean_ts = cleanup_txn_store->timestamp_;
                            std::shared_ptr<BGTaskInfo> bg_task_inf...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `bg_task_type`

```
import :new_txn;
import :bg_task_type;
import :wal_manager;
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `blocking_queue`

```
import :logger;
import :blocking_queue;
import :infinity_exception;
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `bool`

```
void BGTaskProcessor::Process() {
    bool running{true};
    std::deque<std::shared_ptr<BGTask>> tasks;
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `break`

```
                    running = false;
                    break;
                }
```

[↑ Back to docs](background_process_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `Checkpoint`

```
                }
                case BGTaskType::kCheckpoint: {
                    StorageMode storage_mode = InfinityContext::instance().storage()...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `Cleanup`

```
                }
                case BGTaskType::kCleanup: {
                    StorageMode storage_mode = InfinityContext::instance().storage()->G...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `CleanupTxnStore`

```

                        CleanupTxnStore *cleanup_txn_store = static_cast<CleanupTxnStore *>(new_txn_shared->GetTxnStore());
                        i...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `CommitTxn`

```
                        }
                        status = new_txn_mgr->CommitTxn(new_txn_shared.get());
                        if (!status.ok()) {
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `Complete`

```
            task_text_.clear();
            bg_task->Complete();
            LOG_FLUSH();
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `case`

```
            switch (bg_task->type_) {
                case BGTaskType::kStopProcessor: {
                    LOG_INFO("Stop the background processor")...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `checkpoint`

```
                        Status status = Status::OK();
                        auto *checkpoint_task = static_cast<NewCheckpointTask *>(bg_task.get());...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `checkpoint_task`

```
                        Status status = Status::OK();
                        auto *checkpoint_task = static_cast<NewCheckpointTask *>(bg_task.get());...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `clean`

```
                        auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
                        auto new_txn_shared = ne...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `clean_ts`

```
                        if (cleanup_txn_store != nullptr) {
                            TxnTimeStamp clean_ts = cleanup_txn_store->timestamp_;
       ...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `cleanup`

```

                        CleanupTxnStore *cleanup_txn_store = static_cast<CleanupTxnStore *>(new_txn_shared->GetTxnStore());
                        i...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `cleanup_txn_store`

```

                        CleanupTxnStore *cleanup_txn_store = static_cast<CleanupTxnStore *>(new_txn_shared->GetTxnStore());
                        i...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `clear`

```
            }
            task_text_.clear();
            bg_task->Complete();
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `const`

```

        for (const auto &bg_task : tasks) {
            switch (bg_task->type_) {
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](background_process_impl_cpp_docs.md)


## D

### `DequeueBulk`

```
    while (running) {
        task_queue_.DequeueBulk(tasks);

```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `default`

```

BGTaskProcessor::BGTaskProcessor() = default;
BGTaskProcessor::~BGTaskProcessor() = default;
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `deque`

```
    bool running{true};
    std::deque<std::shared_ptr<BGTask>> tasks;
    while (running) {
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `done`

```
                        }
                        LOG_DEBUG("Checkpoint in background done");
                    }
```

[↑ Back to docs](background_process_impl_cpp_docs.md)


## E

### `Enqueue`

```
    std::shared_ptr<StopProcessorTask> stop_task = std::make_shared<StopProcessorTask>();
    task_queue_.Enqueue(stop_task);
    stop_task->Wait();
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `ExecuteWithNewTxn`

```
                        if (checkpoint_task->new_txn_ == nullptr) {
                            status = checkpoint_task->ExecuteWithNewTxn();
       ...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `ExecuteWithinTxn`

```
                        } else {
                            status = checkpoint_task->ExecuteWithinTxn();
                        }
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `else`

```
                            status = checkpoint_task->ExecuteWithNewTxn();
                        } else {
                            status = check...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `emplace_back`

```
                            std::string task_text = fmt::format("Cleanup task, cleanup timestamp: {}", clean_ts);
                            bg_task_...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)


## F

### `Fail`

```
                        if (!status.ok()) {
                            UnrecoverableError(fmt::format("Fail to checkpoint: {}", status.message()));
 ...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `false`

```
                    }
                    running = false;
                    break;
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `fmt`

```
                        if (!status.ok()) {
                            UnrecoverableError(fmt::format("Fail to checkpoint: {}", status.message()));
 ...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `format`

```
                        if (!status.ok()) {
                            UnrecoverableError(fmt::format("Fail to checkpoint: {}", status.message()));
 ...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)


## G

### `GetStorageMode`

```
                case BGTaskType::kCheckpoint: {
                    StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageMode()...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `GetTxnStore`

```

                        CleanupTxnStore *cleanup_txn_store = static_cast<CleanupTxnStore *>(new_txn_shared->GetTxnStore());
                        i...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `get`

```
                        Status status = Status::OK();
                        auto *checkpoint_task = static_cast<NewCheckpointTask *>(bg_task.get());...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;

```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](background_process_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `InfinityContext`

```
                case BGTaskType::kCheckpoint: {
                    StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageMode()...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `Invalid`

```
                default: {
                    UnrecoverableError(fmt::format("Invalid background task: {}", static_cast<u8>(bg_task->type_)));
      ...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `import`

```

import :background_process;
import :bg_task;
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:background_process.impl;

```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `infinity_context`

```
import :infinity_exception;
import :infinity_context;
import :status;
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:background_process.impl;

```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `infinity_exception`

```
import :blocking_queue;
import :infinity_exception;
import :infinity_context;
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `instance`

```
                case BGTaskType::kCheckpoint: {
                    StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageMode()...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)


## J

### `join`

```
    stop_task->Wait();
    processor_thread_.join();
    LOG_INFO("Background processor is stopped.");
```

[↑ Back to docs](background_process_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `LOG_DEBUG`

```
                    if (storage_mode == StorageMode::kWritable) {
                        LOG_DEBUG("Checkpoint in background");

```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `LOG_FLUSH`

```
            bg_task->Complete();
            LOG_FLUSH();
        }
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `LOG_INFO`

```
    processor_thread_ = std::thread([this] { Process(); });
    LOG_INFO("Background processor is started.");
}
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `locker`

```
                    {
                        std::unique_lock<std::mutex> locker(task_mutex_);
                        task_text_ = bg_task->ToString...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `logger`

```
import :bg_task;
import :logger;
import :blocking_queue;
```

[↑ Back to docs](background_process_impl_cpp_docs.md)


## M

### `make_shared`

```
    LOG_INFO("Background processor is stopping.");
    std::shared_ptr<StopProcessorTask> stop_task = std::make_shared<StopProcessorTask>();
    task_...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `make_unique`

```
                        auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
                        auto new_txn_shared = ne...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `message`

```
                        if (!status.ok()) {
                            UnrecoverableError(fmt::format("Fail to checkpoint: {}", status.message()));
 ...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `mode`

```
                case BGTaskType::kCheckpoint: {
                    StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageMode()...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `module`

```

module infinity_core:background_process.impl;

```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `move`

```
    ++task_count_;
    task_queue_.Enqueue(std::move(bg_task));
}
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `mutex`

```
                    {
                        std::unique_lock<std::mutex> locker(task_mutex_);
                        task_text_ = bg_task->ToString...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)


## N

### `NewCheckpointTask`

```
                        Status status = Status::OK();
                        auto *checkpoint_task = static_cast<NewCheckpointTask *>(bg_task.get());...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `new_txn`

```
import :status;
import :new_txn;
import :bg_task_type;
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `new_txn_`

```
import :wal_manager;
import :new_txn_manager;
import :base_txn_store;
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `new_txn_manager`

```
import :wal_manager;
import :new_txn_manager;
import :base_txn_store;
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `new_txn_mgr`

```
                    if (storage_mode == StorageMode::kWritable or storage_mode == StorageMode::kReadable) {
                        auto *new_txn_mgr ...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `new_txn_shared`

```
                        auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
                        auto new_txn_shared = ne...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `nullptr`

```
                        auto *checkpoint_task = static_cast<NewCheckpointTask *>(bg_task.get());
                        if (checkpoint_task->new_txn_...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](background_process_impl_cpp_docs.md)


## P

### `Process`

```

BGTaskProcessor::BGTaskProcessor() = default;
BGTaskProcessor::~BGTaskProcessor() = default;
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `processor`

```
void BGTaskProcessor::Start() {
    processor_thread_ = std::thread([this] { Process(); });
    LOG_INFO("Background processor is started.");
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `processor_thread_`

```
void BGTaskProcessor::Start() {
    processor_thread_ = std::thread([this] { Process(); });
    LOG_INFO("Background processor is started.");
```

[↑ Back to docs](background_process_impl_cpp_docs.md)


## R

### `RecoverableError`

```
                            } else {
                                RecoverableError(status);
                                bg_task_info->status_li...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `running`

```
void BGTaskProcessor::Process() {
    bool running{true};
    std::deque<std::shared_ptr<BGTask>> tasks;
```

[↑ Back to docs](background_process_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `Start`

```

void BGTaskProcessor::Start() {
    processor_thread_ = std::thread([this] { Process(); });
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `Status`

```

                        Status status = Status::OK();
                        auto *checkpoint_task = static_cast<NewCheckpointTask *>(bg_task.get())...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `Stop`

```

void BGTaskProcessor::Stop() {
    LOG_INFO("Background processor is stopping.");
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `StopProcessorTask`

```
    LOG_INFO("Background processor is stopping.");
    std::shared_ptr<StopProcessorTask> stop_task = std::make_shared<StopProcessorTask>();
    task_...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `StorageMode`

```
                case BGTaskType::kCheckpoint: {
                    StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageMode()...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `Submit`

```

void BGTaskProcessor::Submit(std::shared_ptr<BGTask> bg_task) {
    ++task_count_;
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `shared_ptr`

```
    LOG_INFO("Background processor is stopping.");
    std::shared_ptr<StopProcessorTask> stop_task = std::make_shared<StopProcessorTask>();
    task_...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `size`

```
        }
        task_count_ -= tasks.size();
        tasks.clear();
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `started`

```
    processor_thread_ = std::thread([this] { Process(); });
    LOG_INFO("Background processor is started.");
}
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `static_cast`

```
                        Status status = Status::OK();
                        auto *checkpoint_task = static_cast<NewCheckpointTask *>(bg_task.get());...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `status`

```
import :infinity_context;
import :status;
import :new_txn;
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `status_list_`

```
                            if (status.ok()) {
                                bg_task_info->status_list_.emplace_back("OK");
                        ...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `stop_task`

```
    LOG_INFO("Background processor is stopping.");
    std::shared_ptr<StopProcessorTask> stop_task = std::make_shared<StopProcessorTask>();
    task_...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `stopped`

```
    processor_thread_.join();
    LOG_INFO("Background processor is stopped.");
}
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `stopping`

```
void BGTaskProcessor::Stop() {
    LOG_INFO("Background processor is stopping.");
    std::shared_ptr<StopProcessorTask> stop_task = std::make_shared<...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `storage`

```
                case BGTaskType::kCheckpoint: {
                    StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageMode()...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `storage_mode`

```
                case BGTaskType::kCheckpoint: {
                    StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageMode()...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `string`

```
                        auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
                        auto new_txn_shared = ne...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `switch`

```
        for (const auto &bg_task : tasks) {
            switch (bg_task->type_) {
                case BGTaskType::kStopProcessor: {
```

[↑ Back to docs](background_process_impl_cpp_docs.md)


## T

### `ToString`

```
                        std::unique_lock<std::mutex> locker(task_mutex_);
                        task_text_ = bg_task->ToString();
                  ...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `TransactionType`

```
                        auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
                        auto new_txn_shared = ne...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `TxnTimeStamp`

```
                        if (cleanup_txn_store != nullptr) {
                            TxnTimeStamp clean_ts = cleanup_txn_store->timestamp_;
       ...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `task`

```
import :background_process;
import :bg_task;
import :logger;
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `task_count_`

```
void BGTaskProcessor::Submit(std::shared_ptr<BGTask> bg_task) {
    ++task_count_;
    task_queue_.Enqueue(std::move(bg_task));
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `task_info_list_`

```
                            std::string task_text = fmt::format("Cleanup task, cleanup timestamp: {}", clean_ts);
                            bg_task_...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `task_mutex_`

```
                    {
                        std::unique_lock<std::mutex> locker(task_mutex_);
                        task_text_ = bg_task->ToString...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `task_queue_`

```
    std::shared_ptr<StopProcessorTask> stop_task = std::make_shared<StopProcessorTask>();
    task_queue_.Enqueue(stop_task);
    stop_task->Wait();
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `task_text`

```
                        std::unique_lock<std::mutex> locker(task_mutex_);
                        task_text_ = bg_task->ToString();
                  ...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `task_text_`

```
                        std::unique_lock<std::mutex> locker(task_mutex_);
                        task_text_ = bg_task->ToString();
                  ...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `tasks`

```
    bool running{true};
    std::deque<std::shared_ptr<BGTask>> tasks;
    while (running) {
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `thread`

```
void BGTaskProcessor::Start() {
    processor_thread_ = std::thread([this] { Process(); });
    LOG_INFO("Background processor is started.");
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `timestamp`

```
                        if (cleanup_txn_store != nullptr) {
                            TxnTimeStamp clean_ts = cleanup_txn_store->timestamp_;
       ...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `timestamp_`

```
                        if (cleanup_txn_store != nullptr) {
                            TxnTimeStamp clean_ts = cleanup_txn_store->timestamp_;
       ...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `true`

```
void BGTaskProcessor::Process() {
    bool running{true};
    std::deque<std::shared_ptr<BGTask>> tasks;
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `txn_state`

```
import :base_txn_store;
import :txn_state;

```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `type_`

```
        for (const auto &bg_task : tasks) {
            switch (bg_task->type_) {
                case BGTaskType::kStopProcessor: {
```

[↑ Back to docs](background_process_impl_cpp_docs.md)


## U

### `Uninitialized`

```
                    if (storage_mode == StorageMode::kUnInitialized) {
                        UnrecoverableError("Uninitialized storage mode");
     ...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `UnrecoverableError`

```
                    if (storage_mode == StorageMode::kUnInitialized) {
                        UnrecoverableError("Uninitialized storage mode");
     ...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `unique_lock`

```
                    {
                        std::unique_lock<std::mutex> locker(task_mutex_);
                        task_text_ = bg_task->ToString...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `void`

```

void BGTaskProcessor::Start() {
    processor_thread_ = std::thread([this] { Process(); });
```

[↑ Back to docs](background_process_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `Wait`

```
    task_queue_.Enqueue(stop_task);
    stop_task->Wait();
    processor_thread_.join();
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `wal_manager`

```
import :bg_task_type;
import :wal_manager;
import :new_txn_manager;
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `while`

```
    std::deque<std::shared_ptr<BGTask>> tasks;
    while (running) {
        task_queue_.DequeueBulk(tasks);
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](background_process_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](background_process_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](background_process_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
