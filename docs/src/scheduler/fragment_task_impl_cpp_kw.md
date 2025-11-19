# Keywords Index: fragment_task_impl.cpp

**Source:** `src/scheduler/fragment_task_impl.cpp`
**Total Keywords:** 242

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `auto`

```
u64 FragmentTask::FragmentId() const {
    auto *fragment_context = static_cast<FragmentContext *>(fragment_context_);
    return fragment_context->pl...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `BaseProfiler`

```
    LOG_TRACE(fmt::format("Task: {} of Fragment: {} is running", task_id_, FragmentId()));
    //    infinity::BaseProfiler prof;
    //    prof.Begin...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `BaseTableRef`

```
        TaskProfiler profiler(TaskBinding(), explain_analyze, operator_count_);
        std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> tabl...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `Begin`

```
    //    infinity::BaseProfiler prof;
    //    prof.Begin();
    FragmentContext *fragment_context = (FragmentContext *)fragment_context_;
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `base_table_ref`

```
import :query_context;
import :base_table_ref;
import :defer_op;
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `binding`

```
TaskBinding FragmentTask::TaskBinding() const {
    struct TaskBinding binding{};

```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `bool`

```
    QueryContext *query_context = fragment_context->query_context();
    //    bool enable_profiler = InfinityContext::instance().storage()->catalog()...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `break`

```
                    operator_status = operator_states_[op_idx]->status_;
                    break;
                }
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `Complete`

```
// Finished **OR** Error
bool FragmentTask::IsComplete() { return sink_state_->prev_op_state_->Complete(); }

```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `CompleteTask`

```

bool FragmentTask::CompleteTask() {
    // One thread reach here
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `catalog`

```
    QueryContext *query_context = fragment_context->query_context();
    //    bool enable_profiler = InfinityContext::instance().storage()->catalog()...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `catch`

```
            }
        } catch (RecoverableException &e) {
            LOG_ERROR(e.what());
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `child`

```
    // return false; // FIXME
    // If reach here, child fragment must be stream
    if (source_state_->state_type_ != SourceStateType::kQueue) {
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `completed`

```
    FragmentContext *fragment_context = (FragmentContext *)fragment_context_;
    LOG_TRACE(fmt::format("Task: {} of Fragment: {} is completed", task_...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `const`

```

u64 FragmentTask::FragmentId() const {
    auto *fragment_context = static_cast<FragmentContext *>(fragment_context_);
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)


## D

### `DeferFn`

```
                profiler.StartOperator(operator_refs[op_idx]);
                DeferFn defer_fn([&]() { profiler.StopOperator(operator_states_[op_idx]...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `data`

```
    // For materialized type, we need to run the sink on the last source
    //     - Each execution will fetch data or data reference from source
   ...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `debug`

```
    if (source_state_->state_type_ == SourceStateType::kQueue) {
        // For debug
        LOG_TRACE(PhysOpsToString());
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `defer_fn`

```
                profiler.StartOperator(operator_refs[op_idx]);
                DeferFn defer_fn([&]() { profiler.StopOperator(operator_states_[op_idx]...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `defer_op`

```
import :base_table_ref;
import :defer_op;
import :fragment_context;
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)


## E

### `Each`

```
    // For materialized type, we need to run the sink on the last source
    //     - Each execution will fetch data or data reference from source
   ...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `Empty`

```
    std::unique_lock lock(mutex_);
    if (queue_state->source_queue_.Empty() && status_ == FragmentTaskStatus::kRunning) {
        status_ = Fragment...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `End`

```

        profiler.End();
        fragment_context->FlushProfiler(profiler);
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `Error`

```
            LOG_ERROR(e.what());
            operator_status = Status(e.ErrorCode(), e.what());
        } catch (ParserException &e) {
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `ErrorCode`

```
            LOG_ERROR(e.what());
            operator_status = Status(e.ErrorCode(), e.what());
        } catch (ParserException &e) {
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `Execute`

```

void FragmentTask::OnExecute() {
    LOG_TRACE(fmt::format("Task: {} of Fragment: {} is running", task_id_, FragmentId()));
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `each`

```
    //    FragmentContext *fragment_context = (FragmentContext *)fragment_context_;
    // Init each operator input / output
    operator_states_.resi...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `else`

```
        status_ = FragmentTaskStatus::kError;
    } else if (execute_success) {
        PhysicalSink *sink_op = fragment_context->GetSinkOperator();
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `enable_profiler`

```
    QueryContext *query_context = fragment_context->query_context();
    //    bool enable_profiler = InfinityContext::instance().storage()->catalog()...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `error`

```
    if (source_state_->status_.ok()) {
        // No source error
        std::vector<PhysicalOperator *> &operator_refs = fragment_context->GetOperat...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `execute_success`

```

    bool execute_success{false};
    source_op->Execute(query_context, source_state_.get());
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `execution`

```
    // For materialized type, we need to run the sink on the last source
    //     - Each execution will fetch data or data reference from source
   ...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `explain_analyze`

```
    //    bool enable_profiler = InfinityContext::instance().storage()->catalog()->GetProfile();
    bool explain_analyze = query_context->explain_ana...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)


## F

### `FIXME`

```
bool FragmentTask::QuitFromWorkerLoop() {
    // return false; // FIXME
    // If reach here, child fragment must be stream
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `FillingTableRefs`

```
                execute_success = operator_refs[op_idx]->Execute(query_context, operator_states_[op_idx].get());
                operator_refs[op_idx]...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `Finished`

```

// Finished **OR** Error
bool FragmentTask::IsComplete() { return sink_state_->prev_op_state_->Complete(); }
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `FlushProfiler`

```
        profiler.End();
        fragment_context->FlushProfiler(profiler);
    }
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `For`

```
    // Tell the fragment type:
    // For materialized type, we need to run the sink on the last source
    //     - Each execution will fetch data or...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `Fragment`

```

void FragmentTask::Init() {
    //    FragmentContext *fragment_context = (FragmentContext *)fragment_context_;
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `FragmentContext`

```
void FragmentTask::Init() {
    //    FragmentContext *fragment_context = (FragmentContext *)fragment_context_;
    // Init each operator input / outp...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `FragmentID`

```
    auto *fragment_context = static_cast<FragmentContext *>(fragment_context_);
    return fragment_context->plan_fragment_ptr()->FragmentID();
}
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `FragmentId`

```
void FragmentTask::OnExecute() {
    LOG_TRACE(fmt::format("Task: {} of Fragment: {} is running", task_id_, FragmentId()));
    //    infinity::BasePr...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `FragmentTask`

```

void FragmentTask::Init() {
    //    FragmentContext *fragment_context = (FragmentContext *)fragment_context_;
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `FragmentTaskStatus`

```
        sink_state_->status_ = operator_status;
        status_ = FragmentTaskStatus::kError;
    } else if (execute_success) {
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `false`

```

    bool execute_success{false};
    source_op->Execute(query_context, source_state_.get());
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `fetch`

```
    // For materialized type, we need to run the sink on the last source
    //     - Each execution will fetch data or data reference from source
   ...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `fmt`

```
void FragmentTask::OnExecute() {
    LOG_TRACE(fmt::format("Task: {} of Fragment: {} is running", task_id_, FragmentId()));
    //    infinity::BasePr...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `format`

```
void FragmentTask::OnExecute() {
    LOG_TRACE(fmt::format("Task: {} of Fragment: {} is running", task_id_, FragmentId()));
    //    infinity::BasePr...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `fragment`

```

module infinity_core:fragment_task.impl;

```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `fragment_context`

```
import :defer_op;
import :fragment_context;
import :status;
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `fragment_context_`

```
void FragmentTask::Init() {
    //    FragmentContext *fragment_context = (FragmentContext *)fragment_context_;
    // Init each operator input / outp...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `fragment_id_`

```
    binding.task_id_ = task_id_;
    binding.fragment_id_ = FragmentId();
    return binding;
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `fragment_task`

```

module infinity_core:fragment_task.impl;

```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `from`

```
    // For materialized type, we need to run the sink on the last source
    //     - Each execution will fetch data or data reference from source
   ...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)


## G

### `GetOperators`

```
        // No source error
        std::vector<PhysicalOperator *> &operator_refs = fragment_context->GetOperators();

```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `GetProfile`

```
    QueryContext *query_context = fragment_context->query_context();
    //    bool enable_profiler = InfinityContext::instance().storage()->catalog()...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `GetSinkOperator`

```
    } else if (execute_success) {
        PhysicalSink *sink_op = fragment_context->GetSinkOperator();
        sink_op->Execute(query_context, fragmen...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `GetSourceOperator`

```

    PhysicalSource *source_op = fragment_context->GetSourceOperator();
    if (source_state_->state_type_ == SourceStateType::kQueue) {
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `get`

```
    bool execute_success{false};
    source_op->Execute(query_context, source_state_.get());
    Status operator_status{};
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)


## H

### `has`

```

// Stream fragment source has no data
bool FragmentTask::QuitFromWorkerLoop() {
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `here`

```
    // return false; // FIXME
    // If reach here, child fragment must be stream
    if (source_state_->state_type_ != SourceStateType::kQueue) {
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `InfinityContext`

```
    QueryContext *query_context = fragment_context->query_context();
    //    bool enable_profiler = InfinityContext::instance().storage()->catalog()...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `Init`

```

void FragmentTask::Init() {
    //    FragmentContext *fragment_context = (FragmentContext *)fragment_context_;
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `InputLoad`

```

                operator_refs[op_idx]->InputLoad(query_context, operator_states_[op_idx].get(), table_refs);
                execute_success = operat...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `IsComplete`

```
// Finished **OR** Error
bool FragmentTask::IsComplete() { return sink_state_->prev_op_state_->Complete(); }

```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `i64`

```
        try {
            for (i64 op_idx = operator_count_ - 1; op_idx >= 0; --op_idx) {
                profiler.StartOperator(operator_refs[op_idx]...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `import`

```

import :fragment_task;
import :profiler;
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `indicate`

```
    //     - Each execution will fetch data or data reference from source
    //     - Source operator will indicate the last execution
    // For str...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:fragment_task.impl;

```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `infinity_context`

```
import :status;
import :infinity_context;

```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:fragment_task.impl;

```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `infinity_exception`

```
import :physical_operator;
import :infinity_exception;
import :operator_state;
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `input`

```
    //    FragmentContext *fragment_context = (FragmentContext *)fragment_context_;
    // Init each operator input / output
    operator_states_.resi...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `instance`

```
    QueryContext *query_context = fragment_context->query_context();
    //    bool enable_profiler = InfinityContext::instance().storage()->catalog()...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `LOG_CRITICAL`

```
        } catch (UnrecoverableException &e) {
            LOG_CRITICAL(e.what());
            throw e;
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `LOG_ERROR`

```
        } catch (RecoverableException &e) {
            LOG_ERROR(e.what());
            operator_status = Status(e.ErrorCode(), e.what());
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `LOG_TRACE`

```
void FragmentTask::OnExecute() {
    LOG_TRACE(fmt::format("Task: {} of Fragment: {} is running", task_id_, FragmentId()));
    //    infinity::BasePr...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `last`

```
    // Tell the fragment type:
    // For materialized type, we need to run the sink on the last source
    //     - Each execution will fetch data or...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `lock`

```
bool FragmentTask::TryIntoWorkerLoop() {
    std::unique_lock lock(mutex_);
    if (status_ != FragmentTaskStatus::kPending) {
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `logger`

```
import :plan_fragment;
import :logger;
import :physical_source;
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `loop`

```
        status_ = FragmentTaskStatus::kPending;
        LOG_TRACE(fmt::format("Task: {} of Fragment: {} quits from worker loop", task_id_, FragmentId(...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)


## M

### `materialized`

```
    // Tell the fragment type:
    // For materialized type, we need to run the sink on the last source
    //     - Each execution will fetch data or...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `module`

```

module infinity_core:fragment_task.impl;

```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `must`

```
    // return false; // FIXME
    // If reach here, child fragment must be stream
    if (source_state_->state_type_ != SourceStateType::kQueue) {
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `mutex_`

```
bool FragmentTask::TryIntoWorkerLoop() {
    std::unique_lock lock(mutex_);
    if (status_ != FragmentTaskStatus::kPending) {
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `need`

```
    // Tell the fragment type:
    // For materialized type, we need to run the sink on the last source
    //     - Each execution will fetch data or...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)


## O

### `OnExecute`

```

void FragmentTask::OnExecute() {
    LOG_TRACE(fmt::format("Task: {} of Fragment: {} is running", task_id_, FragmentId()));
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `One`

```
bool FragmentTask::CompleteTask() {
    // One thread reach here
    {
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `OperatorState`

```

    for (const std::unique_ptr<OperatorState> &op : operator_states_) {
        ss << PhysicalOperatorToString(op->operator_type_) << " ";
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `op_idx`

```
        try {
            for (i64 op_idx = operator_count_ - 1; op_idx >= 0; --op_idx) {
                profiler.StartOperator(operator_refs[op_idx]...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `operator`

```
import :physical_sink;
import :physical_operator;
import :infinity_exception;
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `operator_count_`

```
    // Init each operator input / output
    operator_states_.resize(operator_count_);
}
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `operator_refs`

```
        // No source error
        std::vector<PhysicalOperator *> &operator_refs = fragment_context->GetOperators();

```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `operator_state`

```
import :infinity_exception;
import :operator_state;
import :physical_operator_type;
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `operator_states_`

```
    // Init each operator input / output
    operator_states_.resize(operator_count_);
}
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `operator_status`

```
    source_op->Execute(query_context, source_state_.get());
    Status operator_status{};
    if (source_state_->status_.ok()) {
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `operator_type_`

```
    for (const std::unique_ptr<OperatorState> &op : operator_states_) {
        ss << PhysicalOperatorToString(op->operator_type_) << " ";
    }
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `output`

```
    //    FragmentContext *fragment_context = (FragmentContext *)fragment_context_;
    // Init each operator input / output
    operator_states_.resi...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)


## P

### `ParserError`

```
            LOG_ERROR(e.what());
            operator_status = Status::ParserError(e.what());
        } catch (UnrecoverableException &e) {
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `ParserException`

```
            operator_status = Status(e.ErrorCode(), e.what());
        } catch (ParserException &e) {
            LOG_ERROR(e.what());
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `PhysOpsToString`

```
        // For debug
        LOG_TRACE(PhysOpsToString());
    }
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `PhysicalOperator`

```
        // No source error
        std::vector<PhysicalOperator *> &operator_refs = fragment_context->GetOperators();

```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `PhysicalOperatorToString`

```
    for (const std::unique_ptr<OperatorState> &op : operator_states_) {
        ss << PhysicalOperatorToString(op->operator_type_) << " ";
    }
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `PhysicalSink`

```
    } else if (execute_success) {
        PhysicalSink *sink_op = fragment_context->GetSinkOperator();
        sink_op->Execute(query_context, fragmen...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `PhysicalSource`

```

    PhysicalSource *source_op = fragment_context->GetSourceOperator();
    if (source_state_->state_type_ == SourceStateType::kQueue) {
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `parser_assert`

```

import parser_assert;

```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `physical_operator`

```
import :physical_sink;
import :physical_operator;
import :infinity_exception;
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `physical_operator_type`

```
import :operator_state;
import :physical_operator_type;
import :query_context;
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `physical_sink`

```
import :physical_source;
import :physical_sink;
import :physical_operator;
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `physical_source`

```
import :logger;
import :physical_source;
import :physical_sink;
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `plan_fragment`

```
import :profiler;
import :plan_fragment;
import :logger;
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `plan_fragment_ptr`

```
    auto *fragment_context = static_cast<FragmentContext *>(fragment_context_);
    return fragment_context->plan_fragment_ptr()->FragmentID();
}
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `prev_op_state_`

```
// Finished **OR** Error
bool FragmentTask::IsComplete() { return sink_state_->prev_op_state_->Complete(); }

```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `prof`

```
import :fragment_task;
import :profiler;
import :plan_fragment;
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `profiler`

```
import :fragment_task;
import :profiler;
import :plan_fragment;
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)


## Q

### `QueryContext`

```
    FragmentContext *fragment_context = (FragmentContext *)fragment_context_;
    QueryContext *query_context = fragment_context->query_context();
   ...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `QueueSourceState`

```
    }
    auto *queue_state = static_cast<QueueSourceState *>(source_state_.get());

```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `QuitFromWorkerLoop`

```
// Stream fragment source has no data
bool FragmentTask::QuitFromWorkerLoop() {
    // return false; // FIXME
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `query_context`

```
import :physical_operator_type;
import :query_context;
import :base_table_ref;
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `queue`

```
    if (source_state_->state_type_ != SourceStateType::kQueue) {
        // fragment's source is not from queue
        return false;
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `queue_state`

```
    }
    auto *queue_state = static_cast<QueueSourceState *>(source_state_.get());

```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `quits`

```
        status_ = FragmentTaskStatus::kPending;
        LOG_TRACE(fmt::format("Task: {} of Fragment: {} quits from worker loop", task_id_, FragmentId(...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)


## R

### `RecoverableException`

```
            }
        } catch (RecoverableException &e) {
            LOG_ERROR(e.what());
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `reach`

```
    // return false; // FIXME
    // If reach here, child fragment must be stream
    if (source_state_->state_type_ != SourceStateType::kQueue) {
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `reference`

```
    // For materialized type, we need to run the sink on the last source
    //     - Each execution will fetch data or data reference from source
   ...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `reinterpret_cast`

```

FragmentContext *FragmentTask::fragment_context() const { return reinterpret_cast<FragmentContext *>(fragment_context_); }

```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `resize`

```
    // Init each operator input / output
    operator_states_.resize(operator_count_);
}
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `return`

```
    auto *fragment_context = static_cast<FragmentContext *>(fragment_context_);
    return fragment_context->plan_fragment_ptr()->FragmentID();
}
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `run`

```
void FragmentTask::OnExecute() {
    LOG_TRACE(fmt::format("Task: {} of Fragment: {} is running", task_id_, FragmentId()));
    //    infinity::BasePr...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `running`

```
void FragmentTask::OnExecute() {
    LOG_TRACE(fmt::format("Task: {} of Fragment: {} is running", task_id_, FragmentId()));
    //    infinity::BasePr...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `Source`

```
    //     - Each execution will fetch data or data reference from source
    //     - Source operator will indicate the last execution
    // For str...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `SourceStateType`

```
    PhysicalSource *source_op = fragment_context->GetSourceOperator();
    if (source_state_->state_type_ == SourceStateType::kQueue) {
        // For...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `StartOperator`

```
            for (i64 op_idx = operator_count_ - 1; op_idx >= 0; --op_idx) {
                profiler.StartOperator(operator_refs[op_idx]);
           ...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `Status`

```
    source_op->Execute(query_context, source_state_.get());
    Status operator_status{};
    if (source_state_->status_.ok()) {
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `StopOperator`

```
                profiler.StartOperator(operator_refs[op_idx]);
                DeferFn defer_fn([&]() { profiler.StopOperator(operator_states_[op_idx]...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `Stream`

```

// Stream fragment source has no data
bool FragmentTask::QuitFromWorkerLoop() {
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `shared_ptr`

```
        TaskProfiler profiler(TaskBinding(), explain_analyze, operator_count_);
        std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> tabl...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `should`

```
        } else if (status_ != FragmentTaskStatus::kError) {
            UnrecoverableError("Status should be an error status");
        }
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `sink`

```
import :physical_source;
import :physical_sink;
import :physical_operator;
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `sink_op`

```
    } else if (execute_success) {
        PhysicalSink *sink_op = fragment_context->GetSinkOperator();
        sink_op->Execute(query_context, fragmen...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `sink_state_`

```
    if (!operator_status.ok()) {
        sink_state_->status_ = operator_status;
        status_ = FragmentTaskStatus::kError;
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `size_t`

```
        TaskProfiler profiler(TaskBinding(), explain_analyze, operator_count_);
        std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> tabl...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `source`

```
import :logger;
import :physical_source;
import :physical_sink;
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `source_op`

```

    PhysicalSource *source_op = fragment_context->GetSourceOperator();
    if (source_state_->state_type_ == SourceStateType::kQueue) {
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `source_queue_`

```
    std::unique_lock lock(mutex_);
    if (queue_state->source_queue_.Empty() && status_ == FragmentTaskStatus::kRunning) {
        status_ = Fragment...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `source_state_`

```
    PhysicalSource *source_op = fragment_context->GetSourceOperator();
    if (source_state_->state_type_ == SourceStateType::kQueue) {
        // For...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `state_type_`

```
    PhysicalSource *source_op = fragment_context->GetSourceOperator();
    if (source_state_->state_type_ == SourceStateType::kQueue) {
        // For...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `static_cast`

```
u64 FragmentTask::FragmentId() const {
    auto *fragment_context = static_cast<FragmentContext *>(fragment_context_);
    return fragment_context->pl...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `status`

```
import :fragment_context;
import :status;
import :infinity_context;
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `status_`

```
    Status operator_status{};
    if (source_state_->status_.ok()) {
        // No source error
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `still`

```
    }
    LOG_TRACE(fmt::format("Task: {} of Fragment: {} is still running", task_id_, FragmentId()));
    return false;
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `storage`

```
    QueryContext *query_context = fragment_context->query_context();
    //    bool enable_profiler = InfinityContext::instance().storage()->catalog()...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `stream`

```
    //     - Source operator will indicate the last execution
    // For streaming type, we need to run sink each execution

```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `streaming`

```
    //     - Source operator will indicate the last execution
    // For streaming type, we need to run sink each execution

```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `string`

```

std::string FragmentTask::PhysOpsToString() {
    std::stringstream ss;
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `stringstream`

```
std::string FragmentTask::PhysOpsToString() {
    std::stringstream ss;

```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `struct`

```
TaskBinding FragmentTask::TaskBinding() const {
    struct TaskBinding binding{};

```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)


## T

### `TODO`

```
    bool explain_analyze = query_context->explain_analyze();
    // TODO:
    // Tell the fragment type:
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `Task`

```

void FragmentTask::Init() {
    //    FragmentContext *fragment_context = (FragmentContext *)fragment_context_;
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `TaskBinding`

```

        TaskProfiler profiler(TaskBinding(), explain_analyze, operator_count_);
        std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> tab...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `TaskProfiler`

```

        TaskProfiler profiler(TaskBinding(), explain_analyze, operator_count_);
        std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> tab...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `Tell`

```
    // TODO:
    // Tell the fragment type:
    // For materialized type, we need to run the sink on the last source
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `TryFinishFragment`

```
    LOG_TRACE(fmt::format("Task: {} of Fragment: {} is completed", task_id_, FragmentId()));
    return fragment_context->TryFinishFragment();
}
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `TryIntoWorkerLoop`

```

bool FragmentTask::TryIntoWorkerLoop() {
    std::unique_lock lock(mutex_);
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `table_refs`

```
        TaskProfiler profiler(TaskBinding(), explain_analyze, operator_count_);
        std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> tabl...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `task_id_`

```
void FragmentTask::OnExecute() {
    LOG_TRACE(fmt::format("Task: {} of Fragment: {} is running", task_id_, FragmentId()));
    //    infinity::BasePr...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `thread`

```
bool FragmentTask::CompleteTask() {
    // One thread reach here
    {
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `throw`

```
            LOG_CRITICAL(e.what());
            throw e;
        }
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `true`

```
    status_ = FragmentTaskStatus::kRunning;
    return true;
}
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `try`

```
        profiler.Begin();
        try {
            for (i64 op_idx = operator_count_ - 1; op_idx >= 0; --op_idx) {
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `type`

```
import :operator_state;
import :physical_operator_type;
import :query_context;
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `UnrecoverableError`

```
        } else if (status_ != FragmentTaskStatus::kError) {
            UnrecoverableError("Status should be an error status");
        }
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `UnrecoverableException`

```
            operator_status = Status::ParserError(e.what());
        } catch (UnrecoverableException &e) {
            LOG_CRITICAL(e.what());
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `u64`

```

u64 FragmentTask::FragmentId() const {
    auto *fragment_context = static_cast<FragmentContext *>(fragment_context_);
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `unique_lock`

```
bool FragmentTask::TryIntoWorkerLoop() {
    std::unique_lock lock(mutex_);
    if (status_ != FragmentTaskStatus::kPending) {
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `unique_ptr`

```

    for (const std::unique_ptr<OperatorState> &op : operator_states_) {
        ss << PhysicalOperatorToString(op->operator_type_) << " ";
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `unordered_map`

```
        TaskProfiler profiler(TaskBinding(), explain_analyze, operator_count_);
        std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> tabl...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `vector`

```
        // No source error
        std::vector<PhysicalOperator *> &operator_refs = fragment_context->GetOperators();

```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `void`

```

void FragmentTask::Init() {
    //    FragmentContext *fragment_context = (FragmentContext *)fragment_context_;
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `what`

```
        } catch (RecoverableException &e) {
            LOG_ERROR(e.what());
            operator_status = Status(e.ErrorCode(), e.what());
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `will`

```
    // For materialized type, we need to run the sink on the last source
    //     - Each execution will fetch data or data reference from source
   ...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `worker`

```
        status_ = FragmentTaskStatus::kPending;
        LOG_TRACE(fmt::format("Task: {} of Fragment: {} quits from worker loop", task_id_, FragmentId(...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_task_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
