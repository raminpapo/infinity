# Keywords Index: fragment_context.cppm

**Source:** `src/scheduler/fragment_context.cppm`
**Total Keywords:** 188

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `all_task_n`

```
export class Notifier {
    size_t all_task_n_ = 0;
    bool error_ = false;
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `all_task_n_`

```
export class Notifier {
    size_t all_task_n_ = 0;
    bool error_ = false;
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `atomic_uint64_t`

```

    std::atomic_uint64_t unfinished_task_n_{0};
    std::atomic_uint64_t unfinished_child_n_{0};
```

[↑ Back to docs](fragment_context_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `BuildTask`

```
public:
    static void BuildTask(QueryContext *query_context, FragmentContext *parent_context, PlanFragment *plan_fragment_ptr, Notifier *notifier);

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `bool`

```
    size_t all_task_n_ = 0;
    bool error_ = false;
    FragmentContext *error_fragment_ctx_ = nullptr;
```

[↑ Back to docs](fragment_context_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `Check`

```

    bool Check() const { return all_task_n_ == 0; };

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `CompactStateData`

```

    std::shared_ptr<CompactStateData> compact_state_data_{};
};
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `ContextType`

```

    [[nodiscard]] inline FragmentType ContextType() const { return fragment_type_; }

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `CreateTasks`

```

    void CreateTasks(i64 parallel_count, i64 operator_count, FragmentContext *parent_context);

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `case`

```
    switch (type) {
        case FragmentType::kInvalid:
            return std::string("Invalid");
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `class`

```

export class PlanFragment;
export class FragmentContext;
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `compact_state_data`

```
import :create_index_data;
import :compact_state_data;
import :query_context;
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `compact_state_data_`

```

    std::shared_ptr<CompactStateData> compact_state_data_{};
};
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `condition_variable`

```
    std::mutex locker_{};
    std::condition_variable cv_{};

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `const`

```

    bool Check() const { return all_task_n_ == 0; };

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `create_index_data`

```
import :knn_scan_data;
import :create_index_data;
import :compact_state_data;
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `cv_`

```
    std::mutex locker_{};
    std::condition_variable cv_{};

```

[↑ Back to docs](fragment_context_cppm_docs.md)


## D

### `DataBlock`

```

    std::vector<std::shared_ptr<DataBlock>> data_array_{};

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `DataTable`

```

    inline std::shared_ptr<DataTable> GetResult() {
        notifier_->Wait();
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `DumpFragmentCtx`

```

    void DumpFragmentCtx();

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `data_array_`

```

    std::vector<std::shared_ptr<DataBlock>> data_array_{};

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `data_block`

```
import :data_table;
import :data_block;
import :knn_scan_data;
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `data_table`

```
import :physical_sink;
import :data_table;
import :data_block;
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `default`

```

    ~SerialMaterializedFragmentCtx() final = default;

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](fragment_context_cppm_docs.md)


## E

### `Enable`

```
    inline void FlushProfiler(TaskProfiler &profiler) {
        if (profiler.Enable()) {
            query_context_->FlushProfiler(std::move(profiler)...
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `enum`

```

export enum class FragmentType {
    kInvalid,
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `error_`

```
    size_t all_task_n_ = 0;
    bool error_ = false;
    FragmentContext *error_fragment_ctx_ = nullptr;
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `error_fragment_ctx`

```
    bool error_ = false;
    FragmentContext *error_fragment_ctx_ = nullptr;

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `error_fragment_ctx_`

```
    bool error_ = false;
    FragmentContext *error_fragment_ctx_ = nullptr;

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `explicit`

```
public:
    explicit FragmentContext(PlanFragment *plan_fragment_ptr, QueryContext *query_context, Notifier *notifier);

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `export`

```

export module infinity_core:fragment_context;

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_context_cppm_docs.md)


## F

### `FinishTask`

```

    void FinishTask() {
        std::unique_lock<std::mutex> lk(locker_);
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `FlushProfiler`

```

    inline void FlushProfiler(TaskProfiler &profiler) {
        if (profiler.Enable()) {
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `FragmentContext`

```
export class PlanFragment;
export class FragmentContext;

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `FragmentTask`

```

    inline std::vector<std::unique_ptr<FragmentTask>> &Tasks() { return tasks_; }

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `FragmentType`

```

export enum class FragmentType {
    kInvalid,
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `FragmentType2String`

```

export std::string FragmentType2String(FragmentType type) {
    switch (type) {
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `false`

```
    size_t all_task_n_ = 0;
    bool error_ = false;
    FragmentContext *error_fragment_ctx_ = nullptr;
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `fetch_add`

```

    inline void IncreaseTask() { unfinished_task_n_.fetch_add(1); }

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `fetch_sub`

```
    bool TryStartFragment() {
        u64 unfinished_child = unfinished_child_n_.fetch_sub(1);
        return unfinished_child == 1;
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `final`

```

export class SerialMaterializedFragmentCtx final : public FragmentContext {
public:
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `fragment_context`

```

export module infinity_core:fragment_context;

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `fragment_ctx`

```
    bool error_ = false;
    FragmentContext *error_fragment_ctx_ = nullptr;

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `fragment_task`

```

import :fragment_task;
import :profiler;
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `fragment_type_`

```
    [[nodiscard]] inline bool IsMaterialize() const {
        return fragment_type_ == FragmentType::kSerialMaterialize || fragment_type_ == FragmentT...
```

[↑ Back to docs](fragment_context_cppm_docs.md)


## G

### `GetOperators`

```

    std::vector<PhysicalOperator *> &GetOperators();

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `GetResult`

```

    inline std::shared_ptr<DataTable> GetResult() {
        notifier_->Wait();
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `GetResultInternal`

```
        if (notifier_->error_fragment_ctx() != nullptr) {
            return notifier_->error_fragment_ctx()->GetResultInternal();
        }
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `GetSinkOperator`

```

    [[nodiscard]] PhysicalSink *GetSinkOperator() const;

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `GetSourceOperator`

```

    [[nodiscard]] PhysicalSource *GetSourceOperator() const;

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_context_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_context_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `IncreaseTask`

```

    inline void IncreaseTask() { unfinished_task_n_.fetch_add(1); }

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `Invalid`

```
export enum class FragmentType {
    kInvalid,
    kSerialMaterialize,
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `IsMaterialize`

```

    [[nodiscard]] inline bool IsMaterialize() const {
        return fragment_type_ == FragmentType::kSerialMaterialize || fragment_type_ == Fragment...
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `i64`

```

    void CreateTasks(i64 parallel_count, i64 operator_count, FragmentContext *parent_context);

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `import`

```

import :fragment_task;
import :profiler;
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `infinity`

```

export module infinity_core:fragment_context;

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:fragment_context;

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `inline`

```

    inline void IncreaseTask() { unfinished_task_n_.fetch_add(1); }

```

[↑ Back to docs](fragment_context_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `KnnScanSharedData`

```
public:
    std::unique_ptr<KnnScanSharedData> knn_scan_shared_data_{};

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `knn_scan_data`

```
import :data_block;
import :knn_scan_data;
import :create_index_data;
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `knn_scan_shared_data_`

```
public:
    std::unique_ptr<KnnScanSharedData> knn_scan_shared_data_{};

```

[↑ Back to docs](fragment_context_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `locker_`

```

    std::mutex locker_{};
    std::condition_variable cv_{};
```

[↑ Back to docs](fragment_context_cppm_docs.md)


## M

### `MakeSinkState`

```

    void MakeSinkState(i64 parallel_count);

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `MakeSourceState`

```

    void MakeSourceState(i64 parallel_count);

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `module`

```

export module infinity_core:fragment_context;

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `move`

```
        if (profiler.Enable()) {
            query_context_->FlushProfiler(std::move(profiler));
        }
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `mutex`

```

    std::mutex locker_{};
    std::condition_variable cv_{};
```

[↑ Back to docs](fragment_context_cppm_docs.md)


## N

### `Notifier`

```

export class Notifier {
    size_t all_task_n_ = 0;
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] PhysicalSink *GetSinkOperator() const;

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `notifier`

```
public:
    static void BuildTask(QueryContext *query_context, FragmentContext *parent_context, PlanFragment *plan_fragment_ptr, Notifier *notifier);

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `notifier_`

```
    inline std::shared_ptr<DataTable> GetResult() {
        notifier_->Wait();

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `notify_one`

```
        if (this->Check()) {
            cv_.notify_one();
        }
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `nullptr`

```
    bool error_ = false;
    FragmentContext *error_fragment_ctx_ = nullptr;

```

[↑ Back to docs](fragment_context_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `operator_count`

```

    void CreateTasks(i64 parallel_count, i64 operator_count, FragmentContext *parent_context);

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_context_cppm_docs.md)


## P

### `ParallelMaterialize`

```
    kSerialMaterialize,
    kParallelMaterialize,
    kParallelStream,
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `ParallelMaterializedFragmentCtx`

```

export class ParallelMaterializedFragmentCtx final : public FragmentContext {
public:
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `ParallelStream`

```
    kParallelMaterialize,
    kParallelStream,
};
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `ParallelStreamFragmentCtx`

```

export class ParallelStreamFragmentCtx final : public FragmentContext {
public:
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `PhysicalOperator`

```

    std::vector<PhysicalOperator *> &GetOperators();

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `PhysicalSink`

```

    [[nodiscard]] PhysicalSink *GetSinkOperator() const;

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `PhysicalSource`

```

    [[nodiscard]] PhysicalSource *GetSourceOperator() const;

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `PlanFragment`

```

export class PlanFragment;
export class FragmentContext;
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `parallel_count`

```

    void CreateTasks(i64 parallel_count, i64 operator_count, FragmentContext *parent_context);

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `parent_context`

```
public:
    static void BuildTask(QueryContext *query_context, FragmentContext *parent_context, PlanFragment *plan_fragment_ptr, Notifier *notifier);

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `physical_operator`

```
import :profiler;
import :physical_operator;
import :physical_source;
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `physical_sink`

```
import :physical_source;
import :physical_sink;
import :data_table;
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `physical_source`

```
import :physical_operator;
import :physical_source;
import :physical_sink;
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `plan_fragment_ptr`

```
public:
    static void BuildTask(QueryContext *query_context, FragmentContext *parent_context, PlanFragment *plan_fragment_ptr, Notifier *notifier);

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `plan_fragment_ptr_`

```

    inline PlanFragment *plan_fragment_ptr() { return plan_fragment_ptr_; }

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `private`

```

private:
    bool TryStartFragment() {
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `profiler`

```
import :fragment_task;
import :profiler;
import :physical_operator;
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `protected`

```

protected:
    virtual std::shared_ptr<DataTable> GetResultInternal() = 0;
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `public`

```

public:
    void SetTaskN(size_t all_task_n) { all_task_n_ = all_task_n; }
```

[↑ Back to docs](fragment_context_cppm_docs.md)


## Q

### `QueryContext`

```
public:
    static void BuildTask(QueryContext *query_context, FragmentContext *parent_context, PlanFragment *plan_fragment_ptr, Notifier *notifier);

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `query_context`

```
import :compact_state_data;
import :query_context;

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `query_context_`

```
        if (profiler.Enable()) {
            query_context_->FlushProfiler(std::move(profiler));
        }
```

[↑ Back to docs](fragment_context_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `return`

```
        case FragmentType::kInvalid:
            return std::string("Invalid");
        case FragmentType::kSerialMaterialize:
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_context_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `SerialMaterialize`

```
    kInvalid,
    kSerialMaterialize,
    kParallelMaterialize,
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `SerialMaterializedFragmentCtx`

```

export class SerialMaterializedFragmentCtx final : public FragmentContext {
public:
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `SetError`

```

    void SetError(FragmentContext *fragment_ctx) {
        std::unique_lock<std::mutex> lk(locker_);
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `SetTaskN`

```
public:
    void SetTaskN(size_t all_task_n) { all_task_n_ = all_task_n; }

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `StartTask`

```

    bool StartTask() {
        std::unique_lock<std::mutex> lk(locker_);
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `shared_ptr`

```

    inline std::shared_ptr<DataTable> GetResult() {
        notifier_->Wait();
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `size_t`

```
export class Notifier {
    size_t all_task_n_ = 0;
    bool error_ = false;
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `static`

```
public:
    static void BuildTask(QueryContext *query_context, FragmentContext *parent_context, PlanFragment *plan_fragment_ptr, Notifier *notifier);

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `std`

```

import std.compat;
import third_party;
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `string`

```

export std::string FragmentType2String(FragmentType type) {
    switch (type) {
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `switch`

```
export std::string FragmentType2String(FragmentType type) {
    switch (type) {
        case FragmentType::kInvalid:
```

[↑ Back to docs](fragment_context_cppm_docs.md)


## T

### `TaskProfiler`

```

    inline void FlushProfiler(TaskProfiler &profiler) {
        if (profiler.Enable()) {
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `Tasks`

```

    void CreateTasks(i64 parallel_count, i64 operator_count, FragmentContext *parent_context);

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `TryFinishFragment`

```

    bool TryFinishFragment();

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `TryFinishFragmentInner`

```

    bool TryFinishFragmentInner() {
        u64 unfinished_task = unfinished_task_n_.fetch_sub(1);
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `TryStartFragment`

```
private:
    bool TryStartFragment() {
        u64 unfinished_child = unfinished_child_n_.fetch_sub(1);
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `task_results_`

```
protected:
    std::unordered_map<u64, std::vector<std::shared_ptr<DataBlock>>> task_results_{};
};
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `tasks_`

```

    inline std::vector<std::unique_ptr<FragmentTask>> &Tasks() { return tasks_; }

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `true`

```
            error_fragment_ctx_ = fragment_ctx;
            error_ = true;
        }
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `type`

```

export std::string FragmentType2String(FragmentType type) {
    switch (type) {
```

[↑ Back to docs](fragment_context_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `u64`

```
    bool TryStartFragment() {
        u64 unfinished_child = unfinished_child_n_.fetch_sub(1);
        return unfinished_child == 1;
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `unfinished_child`

```
    bool TryStartFragment() {
        u64 unfinished_child = unfinished_child_n_.fetch_sub(1);
        return unfinished_child == 1;
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `unfinished_child_n_`

```
    bool TryStartFragment() {
        u64 unfinished_child = unfinished_child_n_.fetch_sub(1);
        return unfinished_child == 1;
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `unfinished_task`

```

    inline void IncreaseTask() { unfinished_task_n_.fetch_add(1); }

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `unfinished_task_n_`

```

    inline void IncreaseTask() { unfinished_task_n_.fetch_add(1); }

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `unique_lock`

```
    void Wait() {
        std::unique_lock<std::mutex> lk(locker_);
        cv_.wait(lk, [&] { return this->Check(); });
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `unique_ptr`

```

    inline std::vector<std::unique_ptr<FragmentTask>> &Tasks() { return tasks_; }

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `unordered_map`

```
protected:
    std::unordered_map<u64, std::vector<std::shared_ptr<DataBlock>>> task_results_{};
};
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_context_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `vector`

```

    std::vector<PhysicalOperator *> &GetOperators();

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `virtual`

```

    virtual ~FragmentContext();

```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `void`

```
public:
    void SetTaskN(size_t all_task_n) { all_task_n_ = all_task_n; }

```

[↑ Back to docs](fragment_context_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `Wait`

```

    void Wait() {
        std::unique_lock<std::mutex> lk(locker_);
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `wait`

```
        std::unique_lock<std::mutex> lk(locker_);
        cv_.wait(lk, [&] { return this->Check(); });
    }
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_context_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fragment_context_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_context_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
