# Keywords Index: bg_task.cppm

**Source:** `src/storage/bg_task/bg_task.cppm`
**Total Keywords:** 189

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `AppendMemIndexBatch`

```

export struct AppendMemIndexBatch {
    void InsertTask(AppendMemIndexTask *);
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `AppendMemIndexTask`

```

export class AppendMemIndexTask final : public BGTask {
public:
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `append_tasks_`

```

    std::vector<AppendMemIndexTask *> append_tasks_{};
    u64 task_count_{};
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `async`

```
export struct BGTask {
    BGTask(BGTaskType type, bool async) : type_(type), async_(async) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `async_`

```
export struct BGTask {
    BGTask(BGTaskType type, bool async) : type_(type), async_(async) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](bg_task_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `BGTask`

```

export struct BGTask {
    BGTask(BGTaskType type, bool async) : type_(type), async_(async) {
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `BGTaskInfo`

```

export struct BGTaskInfo {
    explicit BGTaskInfo(BGTaskType type);
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `BGTaskType`

```
export struct BGTask {
    BGTask(BGTaskType type, bool async) : type_(type), async_(async) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `BaseMemIndex`

```
struct ColumnVector;
class BaseMemIndex;
class EMVBIndexInMem;
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `BlockOffset`

```
                       const std::shared_ptr<ColumnVector> &input_column,
                       BlockOffset offset,
                       BlockOffse...
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `begin_row_id`

```
                     SegmentID segment_id,
                     RowID begin_row_id = RowID());

```

[↑ Back to docs](bg_task_cppm_docs.md)

### `begin_row_id_`

```
                           segment_id_,
                           begin_row_id_.segment_id_,
                           begin_row_id_.segment_offset_...
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `bg_task`

```

export module infinity_core:bg_task;

```

[↑ Back to docs](bg_task_cppm_docs.md)

### `bg_task_type`

```
import :status;
import :bg_task_type;

```

[↑ Back to docs](bg_task_cppm_docs.md)

### `bool`

```
export struct BGTask {
    BGTask(BGTaskType type, bool async) : type_(type), async_(async) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](bg_task_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `CheckpointTaskBase`

```

export struct CheckpointTaskBase : public BGTask {
    CheckpointTaskBase(BGTaskType type, bool async) : BGTask(type, async) {}
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `CleanupTask`

```

export class CleanupTask final : public BGTask {
public:
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `ColumnVector`

```
struct MemIndex;
struct ColumnVector;
class BaseMemIndex;
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `Complete`

```

    void Complete() {
        if (async_) {
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `catalog`

```

    std::string ToString() const final { return "New catalog"; }

```

[↑ Back to docs](bg_task_cppm_docs.md)

### `chrono`

```
    BGTaskType type_{BGTaskType::kInvalid};
    std::chrono::system_clock::time_point task_time_{};
};
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `class`

```
struct ColumnVector;
class BaseMemIndex;
class EMVBIndexInMem;
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `command_content`

```
public:
    TestCommandTask(std::string command_content) : BGTask(BGTaskType::kTestCommand, true), command_content_(std::move(command_content)) {}

```

[↑ Back to docs](bg_task_cppm_docs.md)

### `command_content_`

```
public:
    TestCommandTask(std::string command_content) : BGTask(BGTaskType::kTestCommand, true), command_content_(std::move(command_content)) {}

```

[↑ Back to docs](bg_task_cppm_docs.md)

### `complete_`

```

    bool complete_{false};
    mutable std::mutex mutex_{};
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `condition_variable`

```
    mutable std::mutex mutex_{};
    std::condition_variable cv_{};

```

[↑ Back to docs](bg_task_cppm_docs.md)

### `const`

```

    bool IsComplete() const {
        std::unique_lock<std::mutex> locker(mutex_);
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `cur_cleanup_ts`

```

    Status Execute(TxnTimeStamp last_cleanup_ts, TxnTimeStamp &cur_cleanup_ts);
};
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `cv_`

```
    mutable std::mutex mutex_{};
    std::condition_variable cv_{};

```

[↑ Back to docs](bg_task_cppm_docs.md)


## D

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::DecrObjectCount("BGTask");
#endif
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `DumpMemIndexTask`

```

export class DumpMemIndexTask final : public BGTask {
public:
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `db_name`

```
public:
    ManualCompactTask(NewTxn *new_txn, std::string db_name, std::string table_name);

```

[↑ Back to docs](bg_task_cppm_docs.md)

### `db_name_`

```
    NewTxn *new_txn_ = nullptr;
    std::string db_name_;
    std::string table_name_;
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `default`

```

    ~StopProcessorTask() = default;

```

[↑ Back to docs](bg_task_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `doc_count_`

```
    u64 seq_inserted_{};
    u32 doc_count_{};
};
```

[↑ Back to docs](bg_task_cppm_docs.md)


## E

### `EMVBIndexInMem`

```
class BaseMemIndex;
class EMVBIndexInMem;
class NewTxn;
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `Execute`

```

    Status ExecuteWithinTxn();
    Status ExecuteWithNewTxn();
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `ExecuteWithNewTxn`

```
    Status ExecuteWithinTxn();
    Status ExecuteWithNewTxn();

```

[↑ Back to docs](bg_task_cppm_docs.md)

### `ExecuteWithinTxn`

```

    Status ExecuteWithinTxn();
    Status ExecuteWithNewTxn();
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `endif`

```
        GlobalResourceUsage::IncrObjectCount("BGTask");
#endif
    }
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `explicit`

```
export struct BGTaskInfo {
    explicit BGTaskInfo(BGTaskType type);
    std::vector<std::string> task_info_list_{};
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `export`

```

export module infinity_core:bg_task;

```

[↑ Back to docs](bg_task_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bg_task_cppm_docs.md)


## F

### `false`

```
    BGTaskType type_{BGTaskType::kInvalid};
    bool async_{false};

```

[↑ Back to docs](bg_task_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `final`

```

export struct StopProcessorTask final : public BGTask {
    StopProcessorTask() : BGTask(BGTaskType::kStopProcessor, false) {}
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `fmt`

```
    std::string ToString() const override {
        return fmt::format("DumpMemIndexTask: db_name={}, table_name={}, index_name={}, segment_id={}, beg...
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `format`

```
    std::string ToString() const override {
        return fmt::format("DumpMemIndexTask: db_name={}, table_name={}, index_name={}, segment_id={}, beg...
```

[↑ Back to docs](bg_task_cppm_docs.md)


## G

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("BGTask");
#endif
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `global_resource_usage`

```
import row_id;
import global_resource_usage;

```

[↑ Back to docs](bg_task_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bg_task_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bg_task_cppm_docs.md)


## I

### `INFINITY_DEBUG`

```
    BGTask(BGTaskType type, bool async) : type_(type), async_(async) {
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("BGTask");
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("BGTask");
#endif
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `InsertTask`

```
export struct AppendMemIndexBatch {
    void InsertTask(AppendMemIndexTask *);
    void WaitForCompletion();
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `IsComplete`

```

    bool IsComplete() const {
        std::unique_lock<std::mutex> locker(mutex_);
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `i64`

```
export struct NewCheckpointTask final : public CheckpointTaskBase {
    NewCheckpointTask(i64 wal_size) : CheckpointTaskBase(BGTaskType::kCheckpoint, ...
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `ifdef`

```
    BGTask(BGTaskType type, bool async) : type_(type), async_(async) {
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("BGTask");
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `import`

```

import :status;
import :bg_task_type;
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `index_name`

```
                     const std::string &table_name,
                     const std::string &index_name,
                     SegmentID segment_id,
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `index_name_`

```
                           table_name_,
                           index_name_,
                           segment_id_,
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `infinity`

```

export module infinity_core:bg_task;

```

[↑ Back to docs](bg_task_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:bg_task;

```

[↑ Back to docs](bg_task_cppm_docs.md)

### `input_column`

```
    AppendMemIndexTask(const std::shared_ptr<MemIndex> &mem_index,
                       const std::shared_ptr<ColumnVector> &input_column,
         ...
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `input_column_`

```
    std::shared_ptr<MemIndex> mem_index_{};
    std::shared_ptr<ColumnVector> input_column_{};
    BlockOffset offset_{};
```

[↑ Back to docs](bg_task_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bg_task_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `last_cleanup_ts`

```

    Status Execute(TxnTimeStamp last_cleanup_ts, TxnTimeStamp &cur_cleanup_ts);
};
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](bg_task_cppm_docs.md)

### `locker`

```
        }
        std::unique_lock<std::mutex> locker(mutex_);
        cv_.wait(locker, [this] { return complete_; });
```

[↑ Back to docs](bg_task_cppm_docs.md)


## M

### `ManualCompactTask`

```

export class ManualCompactTask final : public BGTask {
public:
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `ManualOptimizeTask`

```

export class ManualOptimizeTask final : public BGTask {
public:
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `MemIndex`

```

struct MemIndex;
struct ColumnVector;
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `mem_index`

```
public:
    AppendMemIndexTask(const std::shared_ptr<MemIndex> &mem_index,
                       const std::shared_ptr<ColumnVector> &input_column,
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `mem_index_`

```
public:
    std::shared_ptr<MemIndex> mem_index_{};
    std::shared_ptr<ColumnVector> input_column_{};
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](bg_task_cppm_docs.md)

### `move`

```
public:
    TestCommandTask(std::string command_content) : BGTask(BGTaskType::kTestCommand, true), command_content_(std::move(command_content)) {}

```

[↑ Back to docs](bg_task_cppm_docs.md)

### `mtx_`

```
    u64 task_count_{};
    mutable std::mutex mtx_{};
    std::condition_variable cv_{};
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `mutable`

```
    bool complete_{false};
    mutable std::mutex mutex_{};
    std::condition_variable cv_{};
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `mutex`

```
    bool complete_{false};
    mutable std::mutex mutex_{};
    std::condition_variable cv_{};
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `mutex_`

```
    bool complete_{false};
    mutable std::mutex mutex_{};
    std::condition_variable cv_{};
```

[↑ Back to docs](bg_task_cppm_docs.md)


## N

### `New`

```
class EMVBIndexInMem;
class NewTxn;

```

[↑ Back to docs](bg_task_cppm_docs.md)

### `NewCheckpointTask`

```

export struct NewCheckpointTask final : public CheckpointTaskBase {
    NewCheckpointTask(i64 wal_size) : CheckpointTaskBase(BGTaskType::kCheckpoint,...
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `NewTxn`

```
class EMVBIndexInMem;
class NewTxn;

```

[↑ Back to docs](bg_task_cppm_docs.md)

### `NotifyCompactTask`

```

export class NotifyCompactTask final : public BGTask {
public:
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `NotifyOptimizeTask`

```

export class NotifyOptimizeTask final : public BGTask {
public:
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](bg_task_cppm_docs.md)

### `new_txn`

```

    NewTxn *new_txn_{};
    i64 wal_size_{};
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `new_txn_`

```

    NewTxn *new_txn_{};
    i64 wal_size_{};
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `notify_one`

```
        complete_ = true;
        cv_.notify_one();
    }
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `nullptr`

```

    NewTxn *new_txn_ = nullptr;
    std::string db_name_;
```

[↑ Back to docs](bg_task_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `offset`

```
                           begin_row_id_.segment_id_,
                           begin_row_id_.segment_offset_);
    }
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `offset_`

```
                           begin_row_id_.segment_id_,
                           begin_row_id_.segment_offset_);
    }
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `override`

```

    std::string ToString() const override { return "CleanupTask"; }

```

[↑ Back to docs](bg_task_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `public`

```

export struct StopProcessorTask final : public BGTask {
    StopProcessorTask() : BGTask(BGTaskType::kStopProcessor, false) {}
```

[↑ Back to docs](bg_task_cppm_docs.md)


## R

### `RowID`

```
                     SegmentID segment_id,
                     RowID begin_row_id = RowID());

```

[↑ Back to docs](bg_task_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `result_status_`

```

    Status result_status_{};

```

[↑ Back to docs](bg_task_cppm_docs.md)

### `return`

```
        if (async_) {
            return;
        }
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `row_cnt`

```
                       BlockOffset offset,
                       BlockOffset row_cnt);

```

[↑ Back to docs](bg_task_cppm_docs.md)

### `row_cnt_`

```
    BlockOffset offset_{};
    BlockOffset row_cnt_{};
    u64 seq_inserted_{};
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `row_id`

```

import row_id;
import global_resource_usage;
```

[↑ Back to docs](bg_task_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `SegmentID`

```
                     const std::string &index_name,
                     SegmentID segment_id,
                     RowID begin_row_id = RowID());
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `Status`

```

    Status result_status_{};

```

[↑ Back to docs](bg_task_cppm_docs.md)

### `Stop`

```

export struct StopProcessorTask final : public BGTask {
    StopProcessorTask() : BGTask(BGTaskType::kStopProcessor, false) {}
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `StopProcessorTask`

```

export struct StopProcessorTask final : public BGTask {
    StopProcessorTask() : BGTask(BGTaskType::kStopProcessor, false) {}
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `segment_id`

```
                     const std::string &index_name,
                     SegmentID segment_id,
                     RowID begin_row_id = RowID());
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `segment_id_`

```
                           index_name_,
                           segment_id_,
                           begin_row_id_.segment_id_,
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `segment_offset_`

```
                           begin_row_id_.segment_id_,
                           begin_row_id_.segment_offset_);
    }
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `seq_inserted_`

```
    BlockOffset row_cnt_{};
    u64 seq_inserted_{};
    u32 doc_count_{};
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `shared_ptr`

```
public:
    AppendMemIndexTask(const std::shared_ptr<MemIndex> &mem_index,
                       const std::shared_ptr<ColumnVector> &input_column,
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `status`

```

import :status;
import :bg_task_type;
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `status_list_`

```
    std::vector<std::string> task_info_list_{};
    std::vector<std::string> status_list_{};
    BGTaskType type_{BGTaskType::kInvalid};
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `string`

```

    virtual std::string ToString() const = 0;
};
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `struct`

```

struct MemIndex;
struct ColumnVector;
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `system_clock`

```
    BGTaskType type_{BGTaskType::kInvalid};
    std::chrono::system_clock::time_point task_time_{};
};
```

[↑ Back to docs](bg_task_cppm_docs.md)


## T

### `Task`

```

export struct BGTask {
    BGTask(BGTaskType type, bool async) : type_(type), async_(async) {
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `TestCommandTask`

```

export class TestCommandTask final : public BGTask {
public:
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `ToString`

```

    virtual std::string ToString() const = 0;
};
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `TxnTimeStamp`

```

    Status Execute(TxnTimeStamp last_cleanup_ts, TxnTimeStamp &cur_cleanup_ts);
};
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `table_name`

```
public:
    ManualCompactTask(NewTxn *new_txn, std::string db_name, std::string table_name);

```

[↑ Back to docs](bg_task_cppm_docs.md)

### `table_name_`

```
    std::string db_name_;
    std::string table_name_;
};
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `task_count_`

```
    std::vector<AppendMemIndexTask *> append_tasks_{};
    u64 task_count_{};
    mutable std::mutex mtx_{};
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `task_info_list_`

```
    explicit BGTaskInfo(BGTaskType type);
    std::vector<std::string> task_info_list_{};
    std::vector<std::string> status_list_{};
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `task_time_`

```
    BGTaskType type_{BGTaskType::kInvalid};
    std::chrono::system_clock::time_point task_time_{};
};
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](bg_task_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `time_point`

```
    BGTaskType type_{BGTaskType::kInvalid};
    std::chrono::system_clock::time_point task_time_{};
};
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `true`

```
        std::unique_lock<std::mutex> locker(mutex_);
        complete_ = true;
        cv_.notify_one();
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `type`

```
import :status;
import :bg_task_type;

```

[↑ Back to docs](bg_task_cppm_docs.md)

### `type_`

```
export struct BGTask {
    BGTask(BGTaskType type, bool async) : type_(type), async_(async) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](bg_task_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `u32`

```
    u64 seq_inserted_{};
    u32 doc_count_{};
};
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `u64`

```
    BlockOffset row_cnt_{};
    u64 seq_inserted_{};
    u32 doc_count_{};
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `unique_lock`

```
        }
        std::unique_lock<std::mutex> locker(mutex_);
        cv_.wait(locker, [this] { return complete_; });
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bg_task_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `vector`

```

    std::vector<AppendMemIndexTask *> append_tasks_{};
    u64 task_count_{};
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `virtual`

```

    virtual ~BGTask() {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `void`

```

    void Wait() {
        if (async_) {
```

[↑ Back to docs](bg_task_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `Wait`

```

    void Wait() {
        if (async_) {
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `WaitForCompletion`

```
    void InsertTask(AppendMemIndexTask *);
    void WaitForCompletion();

```

[↑ Back to docs](bg_task_cppm_docs.md)

### `wait`

```
        std::unique_lock<std::mutex> locker(mutex_);
        cv_.wait(locker, [this] { return complete_; });
    }
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `wal_size`

```
export struct NewCheckpointTask final : public CheckpointTaskBase {
    NewCheckpointTask(i64 wal_size) : CheckpointTaskBase(BGTaskType::kCheckpoint, ...
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `wal_size_`

```
export struct NewCheckpointTask final : public CheckpointTaskBase {
    NewCheckpointTask(i64 wal_size) : CheckpointTaskBase(BGTaskType::kCheckpoint, ...
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bg_task_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bg_task_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bg_task_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
