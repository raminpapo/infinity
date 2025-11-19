# Keywords Index: profiler_impl.cpp

**Source:** `src/main/profiler_impl.cpp`
**Total Keywords:** 304

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `Attempting`

```
    if (active_operator_ != nullptr) {
        UnrecoverableError("Attempting to call StartOperator while another operator is active.");
    }
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `active`

```
    }
    if (active_operator_ != nullptr) {
        UnrecoverableError("Attempting to call StartOperator while another operator is active.");
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `active_operator_`

```
    }
    if (active_operator_ != nullptr) {
        UnrecoverableError("Attempting to call StartOperator while another operator is active.");
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `another`

```
    if (active_operator_ != nullptr) {
        UnrecoverableError("Attempting to call StartOperator while another operator is active.");
    }
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `append`

```
    if (duration.count() <= 1000 * scale) {
        result.append(fmt::format("{}ns", duration.count()));
    } else if (duration.count() <= 1000 * 10...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `auto`

```
std::chrono::nanoseconds BaseProfiler::ElapsedInternal() const {
    auto now = finished_ ? end_ts_ : std::chrono::system_clock::now();

```

[↑ Back to docs](profiler_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `BaseProfiler`

```

void BaseProfiler::Begin() {
    finished_ = false;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `Begin`

```

void BaseProfiler::Begin() {
    finished_ = false;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `BeginTime`

```

std::string BaseProfiler::BeginTime() {

```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `back`

```
void OptimizerProfiler::StartRule(const std::string &rule_name) {
    profilers_.emplace_back(rule_name);
    profilers_.back().Begin();
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `before`

```
    } else {
        UnrecoverableError(fmt::format("Can't start new query phase before current phase({}) is finished", QueryPhaseToString(current_pha...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `begin_ts`

```
    finished_ = false;
    begin_ts_ = std::chrono::system_clock::now();
}
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `begin_ts_`

```
    finished_ = false;
    begin_ts_ = std::chrono::system_clock::now();
}
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `binding_`

```
    std::unique_lock<std::mutex> lk(flush_lock_);
    records_[profiler.binding_.fragment_id_][profiler.binding_.task_id_].push_back(profiler);
}
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `block_id`

```
        size_t input_data_block_count = operator_state->prev_op_state_->data_block_array_.size();
        for (size_t block_id = 0; block_id < input_d...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `buffer`

```

    char buffer[128];
    strftime(buffer, sizeof(buffer), "%T", now_tm);
```

[↑ Back to docs](profiler_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `Can`

```
    } else {
        UnrecoverableError(fmt::format("Can't start new query phase before current phase({}) is finished", QueryPhaseToString(current_pha...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `Commit`

```
        }
        case QueryPhase::kCommit: {
            return "Commit";
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `call`

```
    if (active_operator_ != nullptr) {
        UnrecoverableError("Attempting to call StartOperator while another operator is active.");
    }
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `case`

```
    switch (phase) {
        case QueryPhase::kParser: {
            return "Parser";
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `char`

```

    char buffer[128];
    strftime(buffer, sizeof(buffer), "%T", now_tm);
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `chrono`

```
    finished_ = false;
    begin_ts_ = std::chrono::system_clock::now();
}
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `clear`

```
    if (new_size == 0) {
        deque_.clear();
        return;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `const`

```

    //    const std::chrono::time_point<std::chrono::system_clock, std::chrono::nanoseconds> begin_ts =
    //    const_cast<std::chrono::time_point<...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `const_cast`

```
    //    const std::chrono::time_point<std::chrono::system_clock, std::chrono::nanoseconds> begin_ts =
    //    const_cast<std::chrono::time_point<s...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `constexpr`

```
    std::stringstream ss;
    constexpr size_t profilers_count = magic_enum::enum_integer(QueryPhase::kInvalid);

```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `cost_sum`

```

    double cost_sum = 0;
    for (size_t idx = 0; idx < profilers_count; ++idx) {
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `count`

```
    ns = std::chrono::duration_cast<std::chrono::nanoseconds>(begin_ts_.time_since_epoch()) % 1000000000;
    ss << buffer << ":" << ms.count() << ":"...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `current`

```

    // Validate current query phase.
    if (current_phase_ == QueryPhase::kInvalid) {
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `current_phase_`

```
    // Validate current query phase.
    if (current_phase_ == QueryPhase::kInvalid) {
        current_phase_ = phase;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)


## D

### `DataBlock`

```
        for (size_t block_id = 0; block_id < input_data_block_count; ++block_id) {
            DataBlock *input_data_block = operator_state->prev_op_s...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `data_block_array_`

```
    if (operator_state->prev_op_state_ != nullptr) {
        size_t input_data_block_count = operator_state->prev_op_state_->data_block_array_.size();...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `default`

```
        }
        default: {
            UnrecoverableError("Invalid query phase in query profiler");
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `deque_`

```
    if (new_size == 0) {
        deque_.clear();
        return;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `diff`

```
    if (new_size < deque_.size()) {
        size_t diff = max_size_ - new_size;
        for (size_t i = 0; i < diff; ++i) {
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `double`

```

    double cost_sum = 0;
    for (size_t idx = 0; idx < profilers_count; ++idx) {
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `duration`

```

    ms = std::chrono::duration_cast<std::chrono::milliseconds>(begin_ts_.time_since_epoch()) % 1000;
    cs = std::chrono::duration_cast<std::chrono:...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `duration_cast`

```

    ms = std::chrono::duration_cast<std::chrono::milliseconds>(begin_ts_.time_since_epoch()) % 1000;
    cs = std::chrono::duration_cast<std::chrono:...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)


## E

### `Elapsed`

```

std::chrono::nanoseconds BaseProfiler::ElapsedInternal() const {
    auto now = finished_ ? end_ts_ : std::chrono::system_clock::now();
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `ElapsedInternal`

```

std::chrono::nanoseconds BaseProfiler::ElapsedInternal() const {
    auto now = finished_ ? end_ts_ : std::chrono::system_clock::now();
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `ElapsedTime`

```
                for (const auto &op : operators.timings_) {
                    ss << "    -> " << op.name_ << ": BeginTime: " << op.start_ << ": EndT...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `ElapsedToString`

```

std::string BaseProfiler::ElapsedToString(std::chrono::nanoseconds duration, i64 scale) {
    std::string result;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `End`

```

void BaseProfiler::End() {
    if (finished_)
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `EndTime`

```

std::string BaseProfiler::EndTime() {
    //    const std::chrono::time_point<std::chrono::system_clock, std::chrono::nanoseconds> end_ts =
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `ExecuteRender`

```

void QueryProfiler::ExecuteRender(std::stringstream &ss) const {
    for (const auto &fragment : records_) {
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `Execution`

```
        }
        case QueryPhase::kExecution: {
            return "Execution";
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `elapsed`

```

    i64 elapsed_time = profiler_.Elapsed();

```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `elapsed_`

```

    i64 elapsed_time = profiler_.Elapsed();

```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `elapsed_time`

```

    i64 elapsed_time = profiler_.Elapsed();

```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `elements`

```
std::vector<std::shared_ptr<QueryProfiler>> ProfileHistory::GetElements() {
    std::vector<std::shared_ptr<QueryProfiler>> elements;
    elements.res...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `else`

```
        result.append(fmt::format("{}ns", duration.count()));
    } else if (duration.count() <= 1000 * 1000 * scale) {
        result.append(fmt::for...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `emplace_back`

```
void OptimizerProfiler::StartRule(const std::string &rule_name) {
    profilers_.emplace_back(rule_name);
    profilers_.back().Begin();
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `enable_`

```
void TaskProfiler::StartOperator(const PhysicalOperator *op) {
    if (!enable_) {
        return;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `end`

```
        return;
    end_ts_ = std::chrono::system_clock::now();
    finished_ = true;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `end_`

```
        return;
    end_ts_ = std::chrono::system_clock::now();
    finished_ = true;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `end_ts`

```
        return;
    end_ts_ = std::chrono::system_clock::now();
    finished_ = true;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `end_ts_`

```
        return;
    end_ts_ = std::chrono::system_clock::now();
    finished_ = true;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `endl`

```
    for (const auto &fragment : records_) {
        ss << "Fragment #" << fragment.first << std::endl;
        for (const auto &task : fragment.second...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `enum_integer`

```
    std::stringstream ss;
    constexpr size_t profilers_count = magic_enum::enum_integer(QueryPhase::kInvalid);

```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `enum_value`

```
           << std::endl;
        if (magic_enum::enum_value<QueryPhase>(idx) == QueryPhase::kOptimizer) {
            ss << optimizer_.ToString(4) << ...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)


## F

### `Finalized`

```
            DataBlock *input_data_block = operator_state->prev_op_state_->data_block_array_[block_id].get();
            input_rows += input_data_bloc...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `Flush`

```

void QueryProfiler::Flush(TaskProfiler &&profiler) {
    //    if (!enable_) {
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `Fragment`

```
    for (const auto &fragment : records_) {
        ss << "Fragment #" << fragment.first << std::endl;
        for (const auto &task : fragment.second...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `false`

```
void BaseProfiler::Begin() {
    finished_ = false;
    begin_ts_ = std::chrono::system_clock::now();
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `fill`

```
    std::ostringstream ss;
    ss.fill('0');

```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `finished`

```
void BaseProfiler::Begin() {
    finished_ = false;
    begin_ts_ = std::chrono::system_clock::now();
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `finished_`

```
void BaseProfiler::Begin() {
    finished_ = false;
    begin_ts_ = std::chrono::system_clock::now();
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `first`

```
    for (const auto &fragment : records_) {
        ss << "Fragment #" << fragment.first << std::endl;
        for (const auto &task : fragment.second...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `fixed`

```

    ss.setf(std::ios_base::fixed, std::ios_base::floatfield);
    ss.setf(std::ios_base::showpoint);
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `floatfield`

```

    ss.setf(std::ios_base::fixed, std::ios_base::floatfield);
    ss.setf(std::ios_base::showpoint);
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `flush_lock_`

```

    std::unique_lock<std::mutex> lk(flush_lock_);
    records_[profiler.binding_.fragment_id_][profiler.binding_.task_id_].push_back(profiler);
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `fmt`

```
    if (duration.count() <= 1000 * scale) {
        result.append(fmt::format("{}ns", duration.count()));
    } else if (duration.count() <= 1000 * 10...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `format`

```
    if (duration.count() <= 1000 * scale) {
        result.append(fmt::format("{}ns", duration.count()));
    } else if (duration.count() <= 1000 * 10...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `fragment`

```
    std::unique_lock<std::mutex> lk(flush_lock_);
    records_[profiler.binding_.fragment_id_][profiler.binding_.task_id_].push_back(profiler);
}
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `fragment_end`

```
        i64 fragment_start = std::numeric_limits<i64>::max();
        i64 fragment_end = 0;
        for (const auto &task : fragment.second) {
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `fragment_id`

```
    std::unique_lock<std::mutex> lk(flush_lock_);
    records_[profiler.binding_.fragment_id_][profiler.binding_.task_id_].push_back(profiler);
}
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `fragment_id_`

```
    std::unique_lock<std::mutex> lk(flush_lock_);
    records_[profiler.binding_.fragment_id_][profiler.binding_.task_id_].push_back(profiler);
}
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `fragment_start`

```

        i64 fragment_start = std::numeric_limits<i64>::max();
        i64 fragment_end = 0;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `fragment_total`

```
        }
        i64 fragment_total = fragment_end - fragment_start;

```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `fragments`

```
    for (const auto &fragment : profiler->records_) {
        nlohmann::json json_fragments;
        json_fragments["fragment_id"] = fragment.first;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)


## G

### `GetBegin`

```
    OperatorInformation
        info(active_operator_->GetName(), profiler_.GetBegin(), profiler_.GetEnd(), elapsed_time, input_rows, output_data_size...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `GetElement`

```

QueryProfiler *ProfileHistory::GetElement(size_t index) {
    std::unique_lock<std::mutex> lk(lock_);
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `GetElements`

```

std::vector<std::shared_ptr<QueryProfiler>> ProfileHistory::GetElements() {
    std::vector<std::shared_ptr<QueryProfiler>> elements;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `GetEnd`

```
    OperatorInformation
        info(active_operator_->GetName(), profiler_.GetBegin(), profiler_.GetEnd(), elapsed_time, input_rows, output_data_size...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `GetName`

```
    OperatorInformation
        info(active_operator_->GetName(), profiler_.GetBegin(), profiler_.GetEnd(), elapsed_time, input_rows, output_data_size...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `GetSizeInBytes`

```
        DataBlock *output_data_block = operator_state->data_block_array_[block_id].get();
        output_data_size += output_data_block->Finalized() ?...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `GetTaskProfile`

```

std::vector<TaskProfiler> &QueryProfiler::GetTaskProfile(u64 fragment_id, i64 task_id) { return records_[fragment_id][task_id]; }

```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `get`

```
        for (size_t block_id = 0; block_id < input_data_block_count; ++block_id) {
            DataBlock *input_data_block = operator_state->prev_op_s...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)


## H

### `hpp`

```

#include "magic_enum/magic_enum.hpp"

```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](profiler_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `InputRows`

```
                    ss << "    -> " << op.name_ << ": BeginTime: " << op.start_ << ": EndTime: " << op.end_ << ": ElapsedTime: " << op.elapsed_
      ...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `Invalid`

```
        default: {
            UnrecoverableError("Invalid query phase in query profiler");
        }
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `i64`

```

std::string BaseProfiler::ElapsedToString(std::chrono::nanoseconds duration, i64 scale) {
    std::string result;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `idx`

```
    size_t profiler_count = profilers_.size();
    for (size_t idx = 0; idx < profiler_count; ++idx) {
        const auto &profiler = profilers_[idx];
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `import`

```

import :profiler;
import :infinity_exception;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `include`

```

#include "magic_enum/magic_enum.hpp"

```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `index`

```

QueryProfiler *ProfileHistory::GetElement(size_t index) {
    std::unique_lock<std::mutex> lk(lock_);
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:profiler.impl;

```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:profiler.impl;

```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `infinity_exception`

```
import :profiler;
import :infinity_exception;
import :operator_state;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `info`

```
    OperatorInformation
        info(active_operator_->GetName(), profiler_.GetBegin(), profiler_.GetEnd(), elapsed_time, input_rows, output_data_size...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `infos`

```
                    json_info["output_data_size"] = op.output_data_size_;
                    json_operators["infos"].push_back(json_info);
          ...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `input_data_block`

```
    if (operator_state->prev_op_state_ != nullptr) {
        size_t input_data_block_count = operator_state->prev_op_state_->data_block_array_.size();...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `input_data_block_count`

```
    if (operator_state->prev_op_state_ != nullptr) {
        size_t input_data_block_count = operator_state->prev_op_state_->data_block_array_.size();...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `input_rows`

```

    uint64_t input_rows{};
    if (operator_state->prev_op_state_ != nullptr) {
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `input_rows_`

```
                    ss << "    -> " << op.name_ << ": BeginTime: " << op.start_ << ": EndTime: " << op.end_ << ": ElapsedTime: " << op.elapsed_
      ...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `intent`

```

std::string OptimizerProfiler::ToString(size_t intent) const {
    std::string result;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `ios_base`

```

    ss.setf(std::ios_base::fixed, std::ios_base::floatfield);
    ss.setf(std::ios_base::showpoint);
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `isn`

```
    if (current_phase_ == QueryPhase::kInvalid) {
        UnrecoverableError("Query phase isn't started, yet");
    }
```

[↑ Back to docs](profiler_impl_cpp_docs.md)


## J

### `json`

```

nlohmann::json QueryProfiler::Serialize(const QueryProfiler *profiler) {
    nlohmann::json json;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `json_fragments`

```
    for (const auto &fragment : profiler->records_) {
        nlohmann::json json_fragments;
        json_fragments["fragment_id"] = fragment.first;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `json_info`

```
                for (const auto &op : operators.timings_) {
                    nlohmann::json json_info;
                    json_info["name"] = op.n...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `json_operators`

```

                nlohmann::json json_operators;
                json_operators["times"] = times;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `json_tasks`

```
        for (const auto &task : fragment.second) {
            nlohmann::json json_tasks;
            size_t times = 0;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `LogicalPlan`

```
        }
        case QueryPhase::kLogicalPlan: {
            return "LogicalPlan";
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.
module;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `localtime`

```
    std::time_t now_time_t = std::chrono::system_clock::to_time_t(begin_ts_);
    std::tm *now_tm = std::localtime(&now_time_t);

```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `lock_`

```
    if (operator_state->prev_op_state_ != nullptr) {
        size_t input_data_block_count = operator_state->prev_op_state_->data_block_array_.size();...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)


## M

### `magic_enum`

```

#include "magic_enum/magic_enum.hpp"

```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `max`

```

    i64 start = std::numeric_limits<i64>::max();
    i64 end = 0;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `max_size_`

```

    if (new_size == max_size_) {
        return;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `microseconds`

```
    std::chrono::milliseconds ms;
    std::chrono::microseconds cs;
    std::chrono::nanoseconds ns;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `milliseconds`

```

    std::chrono::milliseconds ms;
    std::chrono::microseconds cs;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `min`

```

    timings_.push_back(std::move(info));
    active_operator_ = nullptr;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `module`

```
// limitations under the License.
module;

```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `move`

```

    timings_.push_back(std::move(info));
    active_operator_ = nullptr;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `mutex`

```

    std::unique_lock<std::mutex> lk(flush_lock_);
    records_[profiler.binding_.fragment_id_][profiler.binding_.task_id_].push_back(profiler);
```

[↑ Back to docs](profiler_impl_cpp_docs.md)


## N

### `name`

```

namespace infinity {

```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `name_`

```
                for (const auto &op : operators.timings_) {
                    ss << "    -> " << op.name_ << ": BeginTime: " << op.start_ << ": EndT...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `nanoseconds`

```

    //    const std::chrono::time_point<std::chrono::system_clock, std::chrono::nanoseconds> begin_ts =
    //    const_cast<std::chrono::time_point<...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `new`

```
    } else {
        UnrecoverableError(fmt::format("Can't start new query phase before current phase({}) is finished", QueryPhaseToString(current_pha...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `new_size`

```

void ProfileHistory::Resize(size_t new_size) {
    std::unique_lock<std::mutex> lk(lock_);
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `nlohmann`

```

nlohmann::json QueryProfiler::Serialize(const QueryProfiler *profiler) {
    nlohmann::json json;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `now`

```
    finished_ = false;
    begin_ts_ = std::chrono::system_clock::now();
}
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `now_time_t`

```
    //    const_cast<std::chrono::time_point<std::chrono::system_clock, std::chrono::nanoseconds>>(begin_ts_);
    std::time_t now_time_t = std::chron...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `now_tm`

```
    std::time_t now_time_t = std::chrono::system_clock::to_time_t(begin_ts_);
    std::tm *now_tm = std::localtime(&now_time_t);

```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `nullptr`

```
    }
    if (active_operator_ != nullptr) {
        UnrecoverableError("Attempting to call StartOperator while another operator is active.");
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `numeric_limits`

```

    i64 start = std::numeric_limits<i64>::max();
    i64 end = 0;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)


## O

### `OperatorInformation`

```

    OperatorInformation
        info(active_operator_->GetName(), profiler_.GetBegin(), profiler_.GetEnd(), elapsed_time, input_rows, output_data_siz...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `OperatorState`

```
}
void TaskProfiler::StopOperator(const OperatorState *operator_state) {
    if (!enable_) {
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `Optimizer`

```

void OptimizerProfiler::StartRule(const std::string &rule_name) {
    profilers_.emplace_back(rule_name);
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `OptimizerProfiler`

```

void OptimizerProfiler::StartRule(const std::string &rule_name) {
    profilers_.emplace_back(rule_name);
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `OutputDataSize`

```
                    ss << "    -> " << op.name_ << ": BeginTime: " << op.start_ << ": EndTime: " << op.end_ << ": ElapsedTime: " << op.elapsed_
      ...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `OutputRows`

```
                    ss << "    -> " << op.name_ << ": BeginTime: " << op.start_ << ": EndTime: " << op.end_ << ": ElapsedTime: " << op.elapsed_
      ...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `operator`

```
import :infinity_exception;
import :operator_state;
import :physical_operator;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `operator_state`

```
import :infinity_exception;
import :operator_state;
import :physical_operator;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `operators`

```
            size_t times = 0;
            for (const auto &operators : task.second) {
                ss << "  |- Times: " << times << std::endl;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `optimizer_`

```
        if (magic_enum::enum_value<QueryPhase>(idx) == QueryPhase::kOptimizer) {
            ss << optimizer_.ToString(4) << std::endl;
        }
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `ostringstream`

```

    std::ostringstream ss;
    ss.fill('0');
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `output_data_block`

```
    uint64_t output_data_size{};
    size_t output_data_block_count = operator_state->data_block_array_.size();
    for (size_t block_id = 0; block_id...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `output_data_block_count`

```
    uint64_t output_data_size{};
    size_t output_data_block_count = operator_state->data_block_array_.size();
    for (size_t block_id = 0; block_id...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `output_data_size`

```
    uint64_t output_rows{};
    uint64_t output_data_size{};
    size_t output_data_block_count = operator_state->data_block_array_.size();
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `output_data_size_`

```
                    ss << "    -> " << op.name_ << ": BeginTime: " << op.start_ << ": EndTime: " << op.end_ << ": ElapsedTime: " << op.elapsed_
      ...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `output_rows`

```

    uint64_t output_rows{};
    uint64_t output_data_size{};
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `output_rows_`

```
                    ss << "    -> " << op.name_ << ": BeginTime: " << op.start_ << ": EndTime: " << op.end_ << ": ElapsedTime: " << op.elapsed_
      ...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)


## P

### `Parser`

```
    switch (phase) {
        case QueryPhase::kParser: {
            return "Parser";
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `PhysicalOperator`

```

void TaskProfiler::StartOperator(const PhysicalOperator *op) {
    if (!enable_) {
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `PhysicalPlan`

```
        }
        case QueryPhase::kPhysicalPlan: {
            return "PhysicalPlan";
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `PipelineBuild`

```
        }
        case QueryPhase::kPipelineBuild: {
            return "PipelineBuild";
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `ProfileHistory`

```

void ProfileHistory::Resize(size_t new_size) {
    std::unique_lock<std::mutex> lk(lock_);
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `phase`

```

std::string QueryProfiler::QueryPhaseToString(QueryPhase phase) {
    switch (phase) {
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `phase_idx`

```
    }
    size_t phase_idx = static_cast<magic_enum::underlying_type_t<QueryPhase>>(phase);

```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `phase_profiler`

```

    BaseProfiler &phase_profiler = profilers_[phase_idx];
    phase_profiler.set_name(QueryPhaseToString(phase));
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `physical_operator`

```
import :operator_state;
import :physical_operator;

```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `pop_back`

```
        for (size_t i = 0; i < diff; ++i) {
            deque_.pop_back();
        }
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `precision`

```
    ss.setf(std::ios_base::showpoint);
    ss.precision(2);
    for (size_t idx = 0; idx < profilers_count; ++idx) {
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `prev_op_state_`

```
    uint64_t input_rows{};
    if (operator_state->prev_op_state_ != nullptr) {
        size_t input_data_block_count = operator_state->prev_op_state_...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `profiler`

```

module infinity_core:profiler.impl;

```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `profiler_`

```

    size_t profiler_count = profilers_.size();
    for (size_t idx = 0; idx < profiler_count; ++idx) {
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `profiler_count`

```

    size_t profiler_count = profilers_.size();
    for (size_t idx = 0; idx < profiler_count; ++idx) {
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `profilers_`

```
void OptimizerProfiler::StartRule(const std::string &rule_name) {
    profilers_.emplace_back(rule_name);
    profilers_.back().Begin();
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `profilers_count`

```
    std::stringstream ss;
    constexpr size_t profilers_count = magic_enum::enum_integer(QueryPhase::kInvalid);

```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `push_back`

```

    timings_.push_back(std::move(info));
    active_operator_ = nullptr;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)


## Q

### `Query`

```

std::string QueryProfiler::QueryPhaseToString(QueryPhase phase) {
    switch (phase) {
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `QueryPhase`

```

std::string QueryProfiler::QueryPhaseToString(QueryPhase phase) {
    switch (phase) {
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `QueryPhaseToString`

```

std::string QueryProfiler::QueryPhaseToString(QueryPhase phase) {
    switch (phase) {
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `QueryProfiler`

```

std::string QueryProfiler::QueryPhaseToString(QueryPhase phase) {
    switch (phase) {
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `query`

```
        default: {
            UnrecoverableError("Invalid query phase in query profiler");
        }
```

[↑ Back to docs](profiler_impl_cpp_docs.md)


## R

### `Resize`

```

void ProfileHistory::Resize(size_t new_size) {
    std::unique_lock<std::mutex> lk(lock_);
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `Rollback`

```
        }
        case QueryPhase::kRollback: {
            return "Rollback";
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `records_`

```
    std::unique_lock<std::mutex> lk(flush_lock_);
    records_[profiler.binding_.fragment_id_][profiler.binding_.task_id_].push_back(profiler);
}
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `result`

```
std::string BaseProfiler::ElapsedToString(std::chrono::nanoseconds duration, i64 scale) {
    std::string result;
    if (duration.count() <= 1000 * s...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `return`

```
    if (finished_)
        return;
    end_ts_ = std::chrono::system_clock::now();
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `row_count`

```
            DataBlock *input_data_block = operator_state->prev_op_state_->data_block_array_[block_id].get();
            input_rows += input_data_bloc...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `rule_name`

```

void OptimizerProfiler::StartRule(const std::string &rule_name) {
    profilers_.emplace_back(rule_name);
```

[↑ Back to docs](profiler_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `Serialize`

```

nlohmann::json QueryProfiler::Serialize(const QueryProfiler *profiler) {
    nlohmann::json json;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `StartOperator`

```

void TaskProfiler::StartOperator(const PhysicalOperator *op) {
    if (!enable_) {
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `StartPhase`

```

void QueryProfiler::StartPhase(QueryPhase phase) {
    if (!enable_) {
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `StartRule`

```

void OptimizerProfiler::StartRule(const std::string &rule_name) {
    profilers_.emplace_back(rule_name);
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `Stop`

```

void OptimizerProfiler::StopRule() { profilers_.back().End(); }

```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `StopOperator`

```
}
void TaskProfiler::StopOperator(const OperatorState *operator_state) {
    if (!enable_) {
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `StopPhase`

```

void QueryProfiler::StopPhase(QueryPhase phase) {
    if (!enable_) {
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `StopRule`

```

void OptimizerProfiler::StopRule() { profilers_.back().End(); }

```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `scale`

```

std::string BaseProfiler::ElapsedToString(std::chrono::nanoseconds duration, i64 scale) {
    std::string result;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `second`

```

    //    const std::chrono::time_point<std::chrono::system_clock, std::chrono::nanoseconds> begin_ts =
    //    const_cast<std::chrono::time_point<...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `seconds`

```

    //    const std::chrono::time_point<std::chrono::system_clock, std::chrono::nanoseconds> begin_ts =
    //    const_cast<std::chrono::time_point<...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `set_name`

```
    BaseProfiler &phase_profiler = profilers_[phase_idx];
    phase_profiler.set_name(QueryPhaseToString(phase));
    phase_profiler.Begin();
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `setf`

```

    ss.setf(std::ios_base::fixed, std::ios_base::floatfield);
    ss.setf(std::ios_base::showpoint);
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `shared_ptr`

```

std::vector<std::shared_ptr<QueryProfiler>> ProfileHistory::GetElements() {
    std::vector<std::shared_ptr<QueryProfiler>> elements;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `showpoint`

```
    ss.setf(std::ios_base::fixed, std::ios_base::floatfield);
    ss.setf(std::ios_base::showpoint);
    ss.precision(2);
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `size`

```
    char buffer[128];
    strftime(buffer, sizeof(buffer), "%T", now_tm);

```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `size_t`

```

std::string OptimizerProfiler::ToString(size_t intent) const {
    std::string result;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `sizeof`

```
    char buffer[128];
    strftime(buffer, sizeof(buffer), "%T", now_tm);

```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `space`

```

namespace infinity {

```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `start`

```
    } else {
        UnrecoverableError(fmt::format("Can't start new query phase before current phase({}) is finished", QueryPhaseToString(current_pha...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `start_`

```
                for (const auto &op : operators.timings_) {
                    ss << "    -> " << op.name_ << ": BeginTime: " << op.start_ << ": EndT...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `started`

```
    if (current_phase_ == QueryPhase::kInvalid) {
        UnrecoverableError("Query phase isn't started, yet");
    }
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `static_cast`

```
    }
    size_t phase_idx = static_cast<magic_enum::underlying_type_t<QueryPhase>>(phase);

```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `strftime`

```
    char buffer[128];
    strftime(buffer, sizeof(buffer), "%T", now_tm);

```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `string`

```

std::string BaseProfiler::BeginTime() {

```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `stringstream`

```

    std::ostringstream ss;
    ss.fill('0');
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `switch`

```
std::string QueryProfiler::QueryPhaseToString(QueryPhase phase) {
    switch (phase) {
        case QueryPhase::kParser: {
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `system_clock`

```
    finished_ = false;
    begin_ts_ = std::chrono::system_clock::now();
}
```

[↑ Back to docs](profiler_impl_cpp_docs.md)


## T

### `Task`

```

void TaskProfiler::StartOperator(const PhysicalOperator *op) {
    if (!enable_) {
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `TaskBuild`

```
        }
        case QueryPhase::kTaskBuild: {
            return "TaskBuild";
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `TaskProfiler`

```

void TaskProfiler::StartOperator(const PhysicalOperator *op) {
    if (!enable_) {
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `Times`

```
            for (const auto &operators : task.second) {
                ss << "  |- Times: " << times << std::endl;
                for (const auto &o...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `ToString`

```

std::string BaseProfiler::ElapsedToString(std::chrono::nanoseconds duration, i64 scale) {
    std::string result;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `task`

```
    std::unique_lock<std::mutex> lk(flush_lock_);
    records_[profiler.binding_.fragment_id_][profiler.binding_.task_id_].push_back(profiler);
}
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `task_end`

```
            i64 task_start = std::numeric_limits<i64>::max();
            i64 task_end = 0;
            for (const auto &operators : task.second) {
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `task_id`

```
    std::unique_lock<std::mutex> lk(flush_lock_);
    records_[profiler.binding_.fragment_id_][profiler.binding_.task_id_].push_back(profiler);
}
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `task_id_`

```
    std::unique_lock<std::mutex> lk(flush_lock_);
    records_[profiler.binding_.fragment_id_][profiler.binding_.task_id_].push_back(profiler);
}
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `task_profiler_`

```
            for (const auto &operators : task.second) {
                task_start = std::min(task_start, operators.task_profiler_.GetBegin());
      ...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `task_start`

```

            i64 task_start = std::numeric_limits<i64>::max();
            i64 task_end = 0;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `task_total`

```
            json_tasks["task_end"] = task_end;
            json_tasks["task_total"] = task_end - task_start;

```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `tasks`

```
        for (const auto &task : fragment.second) {
            nlohmann::json json_tasks;
            size_t times = 0;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `time_point`

```

    //    const std::chrono::time_point<std::chrono::system_clock, std::chrono::nanoseconds> begin_ts =
    //    const_cast<std::chrono::time_point<...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `time_since_epoch`

```

    ms = std::chrono::duration_cast<std::chrono::milliseconds>(begin_ts_.time_since_epoch()) % 1000;
    cs = std::chrono::duration_cast<std::chrono:...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `time_t`

```
    //    const_cast<std::chrono::time_point<std::chrono::system_clock, std::chrono::nanoseconds>>(begin_ts_);
    std::time_t now_time_t = std::chron...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `time_unit`

```
    json["total"] = end - start;
    json["time_unit"] = "ns";

```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `times`

```
            ss << "|- Task #" << task.first << std::endl;
            size_t times = 0;
            for (const auto &operators : task.second) {
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `timings_`

```

    timings_.push_back(std::move(info));
    active_operator_ = nullptr;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `to_time_t`

```
    //    const_cast<std::chrono::time_point<std::chrono::system_clock, std::chrono::nanoseconds>>(begin_ts_);
    std::time_t now_time_t = std::chron...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `total`

```
            json_tasks["task_end"] = task_end;
            json_tasks["task_total"] = task_end - task_start;

```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `true`

```
    end_ts_ = std::chrono::system_clock::now();
    finished_ = true;
}
```

[↑ Back to docs](profiler_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (active_operator_ != nullptr) {
        UnrecoverableError("Attempting to call StartOperator while another operator is active.");
    }
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `u64`

```

std::vector<TaskProfiler> &QueryProfiler::GetTaskProfile(u64 fragment_id, i64 task_id) { return records_[fragment_id][task_id]; }

```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `uint64_t`

```

    uint64_t input_rows{};
    if (operator_state->prev_op_state_ != nullptr) {
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `underlying_type_t`

```
    }
    size_t phase_idx = static_cast<magic_enum::underlying_type_t<QueryPhase>>(phase);

```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `unique_lock`

```

    std::unique_lock<std::mutex> lk(flush_lock_);
    records_[profiler.binding_.fragment_id_][profiler.binding_.task_id_].push_back(profiler);
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)


## V

### `Validate`

```

    // Validate current query phase.
    if (current_phase_ == QueryPhase::kInvalid) {
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `vector`

```

std::vector<TaskProfiler> &QueryProfiler::GetTaskProfile(u64 fragment_id, i64 task_id) { return records_[fragment_id][task_id]; }

```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `void`

```

void BaseProfiler::Begin() {
    finished_ = false;
```

[↑ Back to docs](profiler_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `while`

```
    if (active_operator_ != nullptr) {
        UnrecoverableError("Attempting to call StartOperator while another operator is active.");
    }
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](profiler_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `yet`

```
    if (current_phase_ == QueryPhase::kInvalid) {
        UnrecoverableError("Query phase isn't started, yet");
    }
```

[↑ Back to docs](profiler_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](profiler_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
