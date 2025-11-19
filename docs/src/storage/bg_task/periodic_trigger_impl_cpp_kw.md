# Keywords Index: periodic_trigger_impl.cpp

**Source:** `src/storage/bg_task/periodic_trigger_impl.cpp`
**Total Keywords:** 157

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `after`

```
void CheckpointPeriodicTrigger::Trigger() {
    LOG_INFO(fmt::format("Trigger periodic checkpoint, after {} seconds", duration_.load()));

```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `auto`

```
    }
    const auto now = std::chrono::system_clock::now();
    const auto duration_s = std::chrono::duration_cast<seconds>(now - last_check_);
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `background_process`

```
import :infinity_exception;
import :background_process;
import :compaction_process;
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `bg_processor`

```
std::shared_ptr<CleanupTask> CleanupPeriodicTrigger::CreateCleanupTask() {
    auto *bg_processor = InfinityContext::instance().storage()->bg_processo...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `bg_task`

```
import :compaction_process;
import :bg_task;
import :new_txn_manager;
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `bool`

```

bool PeriodicTrigger::Check() {
    if (interval_ == 0) {
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `Check`

```

bool PeriodicTrigger::Check() {
    if (interval_ == 0) {
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `CheckpointPeriodicTrigger`

```

void CheckpointPeriodicTrigger::Trigger() {
    LOG_INFO(fmt::format("Trigger periodic checkpoint, after {} seconds", duration_.load()));
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `CleanupPeriodicTrigger`

```

std::shared_ptr<CleanupTask> CleanupPeriodicTrigger::CreateCleanupTask() {
    auto *bg_processor = InfinityContext::instance().storage()->bg_process...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `CleanupTask`

```

std::shared_ptr<CleanupTask> CleanupPeriodicTrigger::CreateCleanupTask() {
    auto *bg_processor = InfinityContext::instance().storage()->bg_process...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `CompactPeriodicTrigger`

```

void CompactPeriodicTrigger::Trigger() {
    if (compact_task_ != nullptr and !compact_task_->IsComplete()) {
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `CreateCleanupTask`

```

std::shared_ptr<CleanupTask> CleanupPeriodicTrigger::CreateCleanupTask() {
    auto *bg_processor = InfinityContext::instance().storage()->bg_process...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `CurrentTS`

```
    auto last_ckp_ts = wal_manager->LastCheckpointTS();
    auto cur_ckp_ts = new_txn_mgr->CurrentTS() + 1;
    if (cur_ckp_ts <= last_ckp_ts) {
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `checkpoint`

```
void CheckpointPeriodicTrigger::Trigger() {
    LOG_INFO(fmt::format("Trigger periodic checkpoint, after {} seconds", duration_.load()));

```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `checkpoint_task`

```
    std::tie(max_commit_ts, wal_size) = wal_manager->GetCommitState();
    auto checkpoint_task = std::make_shared<NewCheckpointTask>(wal_size);
    b...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `chrono`

```
    }
    const auto now = std::chrono::system_clock::now();
    const auto duration_s = std::chrono::duration_cast<seconds>(now - last_check_);
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `cleanup_task`

```
void CleanupPeriodicTrigger::Trigger() {
    auto cleanup_task = CreateCleanupTask();
    if (!cleanup_task) {
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `compact`

```
import :background_process;
import :compaction_process;
import :bg_task;
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `compact_processor_`

```
    compact_task_ = std::make_shared<NotifyCompactTask>();
    compact_processor_->Submit(compact_task_);
}
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `compact_task_`

```
void CompactPeriodicTrigger::Trigger() {
    if (compact_task_ != nullptr and !compact_task_->IsComplete()) {
        LOG_DEBUG(fmt::format("Skipping ...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `compaction_process`

```
import :background_process;
import :compaction_process;
import :bg_task;
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `const`

```
    }
    const auto now = std::chrono::system_clock::now();
    const auto duration_s = std::chrono::duration_cast<seconds>(now - last_check_);
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `count`

```
    const auto duration_s = std::chrono::duration_cast<seconds>(now - last_check_);
    const auto duration_tick_cnt = duration_s.count();
    duratio...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `cur_ckp_ts`

```
    auto last_ckp_ts = wal_manager->LastCheckpointTS();
    auto cur_ckp_ts = new_txn_mgr->CurrentTS() + 1;
    if (cur_ckp_ts <= last_ckp_ts) {
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `cur_cleanup_ts`

```
    auto last_cleanup_ts = bg_processor->last_cleanup_ts();
    auto cur_cleanup_ts = new_txn_mgr->GetOldestAliveTS();
    if (cur_cleanup_ts <= last_...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `duration_`

```
    const auto now = std::chrono::system_clock::now();
    const auto duration_s = std::chrono::duration_cast<seconds>(now - last_check_);
    const a...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `duration_cast`

```
    const auto now = std::chrono::system_clock::now();
    const auto duration_s = std::chrono::duration_cast<seconds>(now - last_check_);
    const a...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `duration_s`

```
    const auto now = std::chrono::system_clock::now();
    const auto duration_s = std::chrono::duration_cast<seconds>(now - last_check_);
    const a...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `duration_tick_cnt`

```
    const auto duration_s = std::chrono::duration_cast<seconds>(now - last_check_);
    const auto duration_tick_cnt = duration_s.count();
    duratio...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)


## F

### `false`

```
    if (interval_ == 0) {
        return false;
    }
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `fmt`

```
void CheckpointPeriodicTrigger::Trigger() {
    LOG_INFO(fmt::format("Trigger periodic checkpoint, after {} seconds", duration_.load()));

```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `format`

```
void CheckpointPeriodicTrigger::Trigger() {
    LOG_INFO(fmt::format("Trigger periodic checkpoint, after {} seconds", duration_.load()));

```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)


## G

### `GetCommitState`

```
    i64 wal_size{};
    std::tie(max_commit_ts, wal_size) = wal_manager->GetCommitState();
    auto checkpoint_task = std::make_shared<NewCheckpointTa...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `GetOldestAliveTS`

```
    auto last_cleanup_ts = bg_processor->last_cleanup_ts();
    auto cur_cleanup_ts = new_txn_mgr->GetOldestAliveTS();
    if (cur_cleanup_ts <= last_...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `InfinityContext`

```
std::shared_ptr<CleanupTask> CleanupPeriodicTrigger::CreateCleanupTask() {
    auto *bg_processor = InfinityContext::instance().storage()->bg_processo...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `IsCheckpointing`

```
    }
    if (wal_manager->IsCheckpointing()) {
        LOG_INFO("There is a running checkpoint task, skip this checkpoint triggered by periodic timer...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `IsComplete`

```
void CompactPeriodicTrigger::Trigger() {
    if (compact_task_ != nullptr and !compact_task_->IsComplete()) {
        LOG_DEBUG(fmt::format("Skipping ...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `i64`

```
    TxnTimeStamp max_commit_ts{};
    i64 wal_size{};
    std::tie(max_commit_ts, wal_size) = wal_manager->GetCommitState();
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `import`

```

import :periodic_trigger;
import :logger;
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `index`

```
    if (optimize_task_ != nullptr and !optimize_task_->IsComplete()) {
        LOG_DEBUG(fmt::format("Skipping optimize index task, after {} seconds",...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:periodic_trigger.impl;

```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `infinity_context`

```
import :new_txn_manager;
import :infinity_context;

```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:periodic_trigger.impl;

```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `infinity_exception`

```
import :logger;
import :infinity_exception;
import :background_process;
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `instance`

```
std::shared_ptr<CleanupTask> CleanupPeriodicTrigger::CreateCleanupTask() {
    auto *bg_processor = InfinityContext::instance().storage()->bg_processo...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `interval_`

```
bool PeriodicTrigger::Check() {
    if (interval_ == 0) {
        return false;
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `LOG_DEBUG`

```
    if (cur_ckp_ts <= last_ckp_ts) {
        LOG_DEBUG("No write txn after last checkpoint");
        return;
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `LOG_INFO`

```
void CheckpointPeriodicTrigger::Trigger() {
    LOG_INFO(fmt::format("Trigger periodic checkpoint, after {} seconds", duration_.load()));

```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `LastCheckpointTS`

```
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    auto last_ckp_ts = wal_manager->LastCheckpointTS();
    auto cur...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `last`

```
    const auto now = std::chrono::system_clock::now();
    const auto duration_s = std::chrono::duration_cast<seconds>(now - last_check_);
    const a...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `last_check_`

```
    const auto now = std::chrono::system_clock::now();
    const auto duration_s = std::chrono::duration_cast<seconds>(now - last_check_);
    const a...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `last_ckp_ts`

```
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    auto last_ckp_ts = wal_manager->LastCheckpointTS();
    auto cur...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `last_cleanup_ts`

```

    auto last_cleanup_ts = bg_processor->last_cleanup_ts();
    auto cur_cleanup_ts = new_txn_mgr->GetOldestAliveTS();
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `load`

```
void CheckpointPeriodicTrigger::Trigger() {
    LOG_INFO(fmt::format("Trigger periodic checkpoint, after {} seconds", duration_.load()));

```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `logger`

```
import :periodic_trigger;
import :logger;
import :infinity_exception;
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `long`

```
    duration_.store(duration_tick_cnt);
    if (duration_tick_cnt < static_cast<long>(interval_)) {
        return false;
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)


## M

### `make_shared`

```

    return std::make_shared<CleanupTask>();
}
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `max_commit_ts`

```
    }
    TxnTimeStamp max_commit_ts{};
    i64 wal_size{};
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `move`

```
    auto *bg_processor = InfinityContext::instance().storage()->bg_processor();
    bg_processor->Submit(std::move(cleanup_task));
}
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)


## N

### `NewCheckpointTask`

```
    std::tie(max_commit_ts, wal_size) = wal_manager->GetCommitState();
    auto checkpoint_task = std::make_shared<NewCheckpointTask>(wal_size);
    b...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `NotifyCompactTask`

```
    LOG_DEBUG(fmt::format("Trigger compact task, after {} seconds", duration_.load()));
    compact_task_ = std::make_shared<NotifyCompactTask>();
   ...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `NotifyOptimizeTask`

```
    LOG_DEBUG(fmt::format("Trigger optimize index task, after {} seconds", duration_.load()));
    optimize_task_ = std::make_shared<NotifyOptimizeTas...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `new_txn_manager`

```
import :bg_task;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `new_txn_mgr`

```
    auto *bg_processor = InfinityContext::instance().storage()->bg_processor();
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `now`

```
    }
    const auto now = std::chrono::system_clock::now();
    const auto duration_s = std::chrono::duration_cast<seconds>(now - last_check_);
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `nullptr`

```
    if (cur_cleanup_ts <= last_cleanup_ts) {
        return nullptr;
    }
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)


## O

### `OptimizeIndexPeriodicTrigger`

```

void OptimizeIndexPeriodicTrigger::Trigger() {

```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `optimize`

```

    if (optimize_task_ != nullptr and !optimize_task_->IsComplete()) {
        LOG_DEBUG(fmt::format("Skipping optimize index task, after {} seconds"...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `optimize_processor_`

```
    optimize_task_ = std::make_shared<NotifyOptimizeTask>();
    optimize_processor_->Submit(optimize_task_);
}
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `optimize_task_`

```

    if (optimize_task_ != nullptr and !optimize_task_->IsComplete()) {
        LOG_DEBUG(fmt::format("Skipping optimize index task, after {} seconds"...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)


## P

### `PeriodicTrigger`

```

bool PeriodicTrigger::Check() {
    if (interval_ == 0) {
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `periodic`

```

module infinity_core:periodic_trigger.impl;

```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `periodic_trigger`

```

module infinity_core:periodic_trigger.impl;

```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `return`

```
    if (interval_ == 0) {
        return false;
    }
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `running`

```
    if (wal_manager->IsCheckpointing()) {
        LOG_INFO("There is a running checkpoint task, skip this checkpoint triggered by periodic timer");
  ...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `Skipping`

```
    if (compact_task_ != nullptr and !compact_task_->IsComplete()) {
        LOG_DEBUG(fmt::format("Skipping compact task, after {} seconds", duration...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `Submit`

```
    auto *bg_processor = InfinityContext::instance().storage()->bg_processor();
    bg_processor->Submit(std::move(cleanup_task));
}
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `seconds`

```
    const auto now = std::chrono::system_clock::now();
    const auto duration_s = std::chrono::duration_cast<seconds>(now - last_check_);
    const a...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<CleanupTask> CleanupPeriodicTrigger::CreateCleanupTask() {
    auto *bg_processor = InfinityContext::instance().storage()->bg_process...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `skip`

```
    if (wal_manager->IsCheckpointing()) {
        LOG_INFO("There is a running checkpoint task, skip this checkpoint triggered by periodic timer");
  ...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `static_cast`

```
    duration_.store(duration_tick_cnt);
    if (duration_tick_cnt < static_cast<long>(interval_)) {
        return false;
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `storage`

```
std::shared_ptr<CleanupTask> CleanupPeriodicTrigger::CreateCleanupTask() {
    auto *bg_processor = InfinityContext::instance().storage()->bg_processo...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `store`

```
    const auto duration_tick_cnt = duration_s.count();
    duration_.store(duration_tick_cnt);
    if (duration_tick_cnt < static_cast<long>(interval_...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `system_clock`

```
    }
    const auto now = std::chrono::system_clock::now();
    const auto duration_s = std::chrono::duration_cast<seconds>(now - last_check_);
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)


## T

### `There`

```
    if (wal_manager->IsCheckpointing()) {
        LOG_INFO("There is a running checkpoint task, skip this checkpoint triggered by periodic timer");
  ...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `Trigger`

```

bool PeriodicTrigger::Check() {
    if (interval_ == 0) {
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `TxnTimeStamp`

```
    }
    TxnTimeStamp max_commit_ts{};
    i64 wal_size{};
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `task`

```
import :compaction_process;
import :bg_task;
import :new_txn_manager;
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `tie`

```
    i64 wal_size{};
    std::tie(max_commit_ts, wal_size) = wal_manager->GetCommitState();
    auto checkpoint_task = std::make_shared<NewCheckpointTa...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `timer`

```
    if (wal_manager->IsCheckpointing()) {
        LOG_INFO("There is a running checkpoint task, skip this checkpoint triggered by periodic timer");
  ...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `triggered`

```
    if (wal_manager->IsCheckpointing()) {
        LOG_INFO("There is a running checkpoint task, skip this checkpoint triggered by periodic timer");
  ...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `true`

```
    last_check_ = now;
    return true;
}
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `txn`

```
import :bg_task;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `void`

```

void CleanupPeriodicTrigger::Trigger() {
    auto cleanup_task = CreateCleanupTask();
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `wal_manager`

```
    auto *bg_processor = InfinityContext::instance().storage()->bg_processor();
    auto *wal_manager = InfinityContext::instance().storage()->wal_man...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `wal_size`

```
    TxnTimeStamp max_commit_ts{};
    i64 wal_size{};
    std::tie(max_commit_ts, wal_size) = wal_manager->GetCommitState();
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `write`

```
    if (cur_ckp_ts <= last_ckp_ts) {
        LOG_DEBUG("No write txn after last checkpoint");
        return;
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](periodic_trigger_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
