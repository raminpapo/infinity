# Keywords Index: profiler.cppm

**Source:** `src/main/profiler.cppm`
**Total Keywords:** 215

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](profiler_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](profiler_cppm_docs.md)

### `active_operator_`

```
    BaseProfiler profiler_;
    const PhysicalOperator *active_operator_ = nullptr;
};
```

[↑ Back to docs](profiler_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](profiler_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](profiler_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](profiler_cppm_docs.md)

### `auto`

```
private:
    [[nodiscard]] static inline auto Now() { return std::chrono::high_resolution_clock::now(); }

```

[↑ Back to docs](profiler_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `BaseProfiler`

```

export class BaseProfiler {
public:
```

[↑ Back to docs](profiler_cppm_docs.md)

### `Begin`

```
    // Start the profiler
    void Begin();

```

[↑ Back to docs](profiler_cppm_docs.md)

### `BeginTime`

```

    std::string BeginTime();

```

[↑ Back to docs](profiler_cppm_docs.md)

### `begin`

```

    // Return the elapsed time from begin, if the profiler is ended, it will return total elapsed time.
    [[nodiscard]] inline i64 Elapsed() const ...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `begin_ts_`

```

    [[nodiscard]] inline i64 GetBegin() const { return begin_ts_.time_since_epoch().count(); }

```

[↑ Back to docs](profiler_cppm_docs.md)

### `binding`

```
public:
    TaskProfiler(TaskBinding binding, bool enable, size_t operators_len) : binding_(binding), enable_(enable) {
        if (!enable_) {
```

[↑ Back to docs](profiler_cppm_docs.md)

### `binding_`

```
public:
    TaskProfiler(TaskBinding binding, bool enable, size_t operators_len) : binding_(binding), enable_(enable) {
        if (!enable_) {
```

[↑ Back to docs](profiler_cppm_docs.md)

### `bool`

```

    bool finished_ = false;
    std::string name_{};
```

[↑ Back to docs](profiler_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](profiler_cppm_docs.md)

### `chrono`

```

    static std::string ElapsedToString(std::chrono::nanoseconds duration, i64 scale = 1);

```

[↑ Back to docs](profiler_cppm_docs.md)

### `class`

```

export class BaseProfiler {
public:
```

[↑ Back to docs](profiler_cppm_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](profiler_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `const`

```

    [[nodiscard]] std::string ElapsedToString(i64 scale = 1) const;

```

[↑ Back to docs](profiler_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](profiler_cppm_docs.md)

### `count`

```
    // Return the elapsed time from begin, if the profiler is ended, it will return total elapsed time.
    [[nodiscard]] inline i64 Elapsed() const {...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `current_phase_`

```
    OptimizerProfiler optimizer_;
    QueryPhase current_phase_{QueryPhase::kInvalid};

```

[↑ Back to docs](profiler_cppm_docs.md)


## D

### `default`

```
public:
    BaseProfiler() = default;

```

[↑ Back to docs](profiler_cppm_docs.md)

### `deque`

```
    mutable std::mutex lock_{};
    std::deque<std::shared_ptr<QueryProfiler>> deque_{};
    size_t max_size_{};
```

[↑ Back to docs](profiler_cppm_docs.md)

### `deque_`

```
    mutable std::mutex lock_{};
    std::deque<std::shared_ptr<QueryProfiler>> deque_{};
    size_t max_size_{};
```

[↑ Back to docs](profiler_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `duration`

```

    static std::string ElapsedToString(std::chrono::nanoseconds duration, i64 scale = 1);

```

[↑ Back to docs](profiler_cppm_docs.md)


## E

### `Elapsed`

```

    [[nodiscard]] std::string ElapsedToString(i64 scale = 1) const;

```

[↑ Back to docs](profiler_cppm_docs.md)

### `ElapsedAt`

```

    i64 ElapsedAt(size_t index) { return profilers_[index].Elapsed(); }

```

[↑ Back to docs](profiler_cppm_docs.md)

### `ElapsedInternal`

```
    // Return the elapsed time from begin, if the profiler is ended, it will return total elapsed time.
    [[nodiscard]] inline i64 Elapsed() const {...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `ElapsedToString`

```

    [[nodiscard]] std::string ElapsedToString(i64 scale = 1) const;

```

[↑ Back to docs](profiler_cppm_docs.md)

### `Enable`

```

    bool Enable() const { return enable_; }

```

[↑ Back to docs](profiler_cppm_docs.md)

### `End`

```

    // End the profiler
    void End();
```

[↑ Back to docs](profiler_cppm_docs.md)

### `EndTime`

```

    std::string EndTime();

```

[↑ Back to docs](profiler_cppm_docs.md)

### `Enqueue`

```

    void Enqueue(std::shared_ptr<QueryProfiler> &&profiler) {
        std::unique_lock<std::mutex> lk(lock_);
```

[↑ Back to docs](profiler_cppm_docs.md)

### `ExecuteRender`

```

    void ExecuteRender(std::stringstream &ss) const;
};
```

[↑ Back to docs](profiler_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `elapsed`

```

    // Return the elapsed time from begin, if the profiler is ended, it will return total elapsed time.
    [[nodiscard]] inline i64 Elapsed() const ...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `elapsed_`

```
    OperatorInformation(const OperatorInformation &other)
        : name_(other.name_), start_(other.start_), end_(other.end_), elapsed_(other.elapsed...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `emplace_front`

```

        deque_.emplace_front(profiler);
    }
```

[↑ Back to docs](profiler_cppm_docs.md)

### `enable`

```
public:
    TaskProfiler(TaskBinding binding, bool enable, size_t operators_len) : binding_(binding), enable_(enable) {
        if (!enable_) {
```

[↑ Back to docs](profiler_cppm_docs.md)

### `enable_`

```
public:
    TaskProfiler(TaskBinding binding, bool enable, size_t operators_len) : binding_(binding), enable_(enable) {
        if (!enable_) {
```

[↑ Back to docs](profiler_cppm_docs.md)

### `end`

```

    // Return the elapsed time from begin, if the profiler is ended, it will return total elapsed time.
    [[nodiscard]] inline i64 Elapsed() const ...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `end_`

```

    [[nodiscard]] inline i64 GetEnd() const { return end_ts_.time_since_epoch().count(); }

```

[↑ Back to docs](profiler_cppm_docs.md)

### `end_ts_`

```

    [[nodiscard]] inline i64 GetEnd() const { return end_ts_.time_since_epoch().count(); }

```

[↑ Back to docs](profiler_cppm_docs.md)

### `ended`

```

    // Return the elapsed time from begin, if the profiler is ended, it will return total elapsed time.
    [[nodiscard]] inline i64 Elapsed() const ...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `enum`

```

export enum class QueryPhase : i8 {
    kParser = 0,
```

[↑ Back to docs](profiler_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `explicit`

```

    explicit BaseProfiler(std::string name) : name_(std::move(name)) {}

```

[↑ Back to docs](profiler_cppm_docs.md)

### `export`

```

export module infinity_core:profiler;

```

[↑ Back to docs](profiler_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](profiler_cppm_docs.md)


## F

### `Flush`

```

    void Flush(TaskProfiler &&profiler);

```

[↑ Back to docs](profiler_cppm_docs.md)

### `false`

```

    bool finished_ = false;
    std::string name_{};
```

[↑ Back to docs](profiler_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `finished_`

```

    bool finished_ = false;
    std::string name_{};
```

[↑ Back to docs](profiler_cppm_docs.md)

### `flush_lock_`

```

    std::mutex flush_lock_{};
    std::unordered_map<u64, std::unordered_map<i64, std::vector<TaskProfiler>>> records_{};
```

[↑ Back to docs](profiler_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `fragment_id`

```
export struct TaskBinding {
    u64 fragment_id_{};
    i64 task_id_{};
```

[↑ Back to docs](profiler_cppm_docs.md)

### `fragment_id_`

```
export struct TaskBinding {
    u64 fragment_id_{};
    i64 task_id_{};
```

[↑ Back to docs](profiler_cppm_docs.md)

### `from`

```

    // Return the elapsed time from begin, if the profiler is ended, it will return total elapsed time.
    [[nodiscard]] inline i64 Elapsed() const ...
```

[↑ Back to docs](profiler_cppm_docs.md)


## G

### `GetBegin`

```

    [[nodiscard]] inline i64 GetBegin() const { return begin_ts_.time_since_epoch().count(); }

```

[↑ Back to docs](profiler_cppm_docs.md)

### `GetElement`

```

    QueryProfiler *GetElement(size_t index);

```

[↑ Back to docs](profiler_cppm_docs.md)

### `GetElements`

```

    std::vector<std::shared_ptr<QueryProfiler>> GetElements();
};
```

[↑ Back to docs](profiler_cppm_docs.md)

### `GetEnd`

```

    [[nodiscard]] inline i64 GetEnd() const { return end_ts_.time_since_epoch().count(); }

```

[↑ Back to docs](profiler_cppm_docs.md)

### `GetTaskProfile`

```

    std::vector<TaskProfiler> &GetTaskProfile(u64 fragment_id, i64 task_id);

```

[↑ Back to docs](profiler_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](profiler_cppm_docs.md)


## H

### `HistoryCapacity`

```

    size_t HistoryCapacity() const {
        std::unique_lock<std::mutex> lk(lock_);
```

[↑ Back to docs](profiler_cppm_docs.md)

### `high_resolution_clock`

```
private:
    [[nodiscard]] static inline auto Now() { return std::chrono::high_resolution_clock::now(); }

```

[↑ Back to docs](profiler_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](profiler_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](profiler_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](profiler_cppm_docs.md)

### `i32`

```

    OperatorInformation(std::string name, i64 start, i64 end, i64 elapsed, u16 input_rows, i32 output_data_size, u16 output_rows)
        : name_(std...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `i64`

```

    [[nodiscard]] std::string ElapsedToString(i64 scale = 1) const;

```

[↑ Back to docs](profiler_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `import`

```

import :infinity_type;

```

[↑ Back to docs](profiler_cppm_docs.md)

### `index`

```

    i64 ElapsedAt(size_t index) { return profilers_[index].Elapsed(); }

```

[↑ Back to docs](profiler_cppm_docs.md)

### `infinity`

```

export module infinity_core:profiler;

```

[↑ Back to docs](profiler_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:profiler;

```

[↑ Back to docs](profiler_cppm_docs.md)

### `infinity_type`

```

import :infinity_type;

```

[↑ Back to docs](profiler_cppm_docs.md)

### `inline`

```
    // Return the elapsed time from begin, if the profiler is ended, it will return total elapsed time.
    [[nodiscard]] inline i64 Elapsed() const {...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `input_rows`

```
    OperatorInformation(const OperatorInformation &other)
        : name_(other.name_), start_(other.start_), end_(other.end_), elapsed_(other.elapsed...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `input_rows_`

```
    OperatorInformation(const OperatorInformation &other)
        : name_(other.name_), start_(other.start_), end_(other.end_), elapsed_(other.elapsed...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `intent`

```

    [[nodiscard]] std::string ToString(size_t intent = 0) const;

```

[↑ Back to docs](profiler_cppm_docs.md)


## J

### `json`

```

    static nlohmann::json Serialize(const QueryProfiler *profiler);

```

[↑ Back to docs](profiler_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](profiler_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](profiler_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](profiler_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](profiler_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](profiler_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](profiler_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](profiler_cppm_docs.md)

### `lock_`

```

    std::mutex flush_lock_{};
    std::unordered_map<u64, std::unordered_map<i64, std::vector<TaskProfiler>>> records_{};
```

[↑ Back to docs](profiler_cppm_docs.md)


## M

### `magic_enum`

```
    std::unordered_map<u64, std::unordered_map<i64, std::vector<TaskProfiler>>> records_{};
    std::vector<BaseProfiler> profilers_{static_cast<magic...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `max_size_`

```
    std::deque<std::shared_ptr<QueryProfiler>> deque_{};
    size_t max_size_{};

```

[↑ Back to docs](profiler_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `module`

```

export module infinity_core:profiler;

```

[↑ Back to docs](profiler_cppm_docs.md)

### `move`

```

    explicit BaseProfiler(std::string name) : name_(std::move(name)) {}

```

[↑ Back to docs](profiler_cppm_docs.md)

### `mutable`

```
private:
    mutable std::mutex lock_{};
    std::deque<std::shared_ptr<QueryProfiler>> deque_{};
```

[↑ Back to docs](profiler_cppm_docs.md)

### `mutex`

```

    std::mutex flush_lock_{};
    std::unordered_map<u64, std::unordered_map<i64, std::vector<TaskProfiler>>> records_{};
```

[↑ Back to docs](profiler_cppm_docs.md)


## N

### `Now`

```
private:
    [[nodiscard]] static inline auto Now() { return std::chrono::high_resolution_clock::now(); }

```

[↑ Back to docs](profiler_cppm_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](profiler_cppm_docs.md)

### `name_`

```

    explicit BaseProfiler(std::string name) : name_(std::move(name)) {}

```

[↑ Back to docs](profiler_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](profiler_cppm_docs.md)

### `nanoseconds`

```

    static std::string ElapsedToString(std::chrono::nanoseconds duration, i64 scale = 1);

```

[↑ Back to docs](profiler_cppm_docs.md)

### `new_size`

```

    void Resize(size_t new_size);

```

[↑ Back to docs](profiler_cppm_docs.md)

### `nlohmann`

```

    static nlohmann::json Serialize(const QueryProfiler *profiler);

```

[↑ Back to docs](profiler_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] std::string ElapsedToString(i64 scale = 1) const;

```

[↑ Back to docs](profiler_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `now`

```
private:
    [[nodiscard]] static inline auto Now() { return std::chrono::high_resolution_clock::now(); }

```

[↑ Back to docs](profiler_cppm_docs.md)

### `nullptr`

```
    BaseProfiler profiler_;
    const PhysicalOperator *active_operator_ = nullptr;
};
```

[↑ Back to docs](profiler_cppm_docs.md)


## O

### `OperatorInformation`

```

struct OperatorInformation {
    OperatorInformation() = default;
```

[↑ Back to docs](profiler_cppm_docs.md)

### `OperatorState`

```
export class PlanFragment;
class OperatorState;

```

[↑ Back to docs](profiler_cppm_docs.md)

### `OptimizerProfiler`

```

export class OptimizerProfiler {
public:
```

[↑ Back to docs](profiler_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](profiler_cppm_docs.md)

### `operator`

```

    OperatorInformation &operator=(OperatorInformation &&other) {
        if (this != &other) {
```

[↑ Back to docs](profiler_cppm_docs.md)

### `operators_len`

```
public:
    TaskProfiler(TaskBinding binding, bool enable, size_t operators_len) : binding_(binding), enable_(enable) {
        if (!enable_) {
```

[↑ Back to docs](profiler_cppm_docs.md)

### `optimizer`

```

    OptimizerProfiler &optimizer() { return optimizer_; }

```

[↑ Back to docs](profiler_cppm_docs.md)

### `optimizer_`

```

    OptimizerProfiler &optimizer() { return optimizer_; }

```

[↑ Back to docs](profiler_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](profiler_cppm_docs.md)

### `other`

```

    OperatorInformation(const OperatorInformation &other)
        : name_(other.name_), start_(other.start_), end_(other.end_), elapsed_(other.elapse...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `output_data_size`

```
        : name_(other.name_), start_(other.start_), end_(other.end_), elapsed_(other.elapsed_), input_rows_(other.input_rows_),
          output_data_...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `output_data_size_`

```
        : name_(other.name_), start_(other.start_), end_(other.end_), elapsed_(other.elapsed_), input_rows_(other.input_rows_),
          output_data_...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `output_rows`

```
        : name_(other.name_), start_(other.start_), end_(other.end_), elapsed_(other.elapsed_), input_rows_(other.input_rows_),
          output_data_...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `output_rows_`

```
        : name_(other.name_), start_(other.start_), end_(other.end_), elapsed_(other.elapsed_), input_rows_(other.input_rows_),
          output_data_...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `output_state`

```

    void StopOperator(const OperatorState *output_state);

```

[↑ Back to docs](profiler_cppm_docs.md)


## P

### `PhysicalOperator`

```

class PhysicalOperator;
export class PlanFragment;
```

[↑ Back to docs](profiler_cppm_docs.md)

### `PlanFragment`

```
class PhysicalOperator;
export class PlanFragment;
class OperatorState;
```

[↑ Back to docs](profiler_cppm_docs.md)

### `ProfileHistory`

```

export class ProfileHistory {
private:
```

[↑ Back to docs](profiler_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `phase`

```

    void StartPhase(QueryPhase phase);

```

[↑ Back to docs](profiler_cppm_docs.md)

### `pop_back`

```
        if (deque_.size() >= max_size_) {
            deque_.pop_back();
        }
```

[↑ Back to docs](profiler_cppm_docs.md)

### `private`

```

private:
    [[nodiscard]] static inline auto Now() { return std::chrono::high_resolution_clock::now(); }
```

[↑ Back to docs](profiler_cppm_docs.md)

### `profiler`

```

export module infinity_core:profiler;

```

[↑ Back to docs](profiler_cppm_docs.md)

### `profiler_`

```
        if (enable_) {
            task_profiler_.Begin();
        }
```

[↑ Back to docs](profiler_cppm_docs.md)

### `profilers_`

```
private:
    std::vector<BaseProfiler> profilers_;
};
```

[↑ Back to docs](profiler_cppm_docs.md)

### `public`

```
export class BaseProfiler {
public:
    BaseProfiler() = default;
```

[↑ Back to docs](profiler_cppm_docs.md)


## Q

### `QueryPhase`

```

export enum class QueryPhase : i8 {
    kParser = 0,
```

[↑ Back to docs](profiler_cppm_docs.md)

### `QueryPhaseToString`

```

    static std::string QueryPhaseToString(QueryPhase phase);

```

[↑ Back to docs](profiler_cppm_docs.md)

### `QueryProfiler`

```

export class QueryProfiler {
public:
```

[↑ Back to docs](profiler_cppm_docs.md)


## R

### `Resize`

```

    void Resize(size_t new_size);

```

[↑ Back to docs](profiler_cppm_docs.md)

### `Return`

```

    // Return the elapsed time from begin, if the profiler is ended, it will return total elapsed time.
    [[nodiscard]] inline i64 Elapsed() const ...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `records_`

```
    std::mutex flush_lock_{};
    std::unordered_map<u64, std::unordered_map<i64, std::vector<TaskProfiler>>> records_{};
    std::vector<BaseProfiler...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](profiler_cppm_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](profiler_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](profiler_cppm_docs.md)

### `return`

```

    // Return the elapsed time from begin, if the profiler is ended, it will return total elapsed time.
    [[nodiscard]] inline i64 Elapsed() const ...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](profiler_cppm_docs.md)

### `rule_name`

```
public:
    void StartRule(const std::string &rule_name);

```

[↑ Back to docs](profiler_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `Serialize`

```

    static nlohmann::json Serialize(const QueryProfiler *profiler);

```

[↑ Back to docs](profiler_cppm_docs.md)

### `Start`

```

    // Start the profiler
    void Begin();
```

[↑ Back to docs](profiler_cppm_docs.md)

### `StartOperator`

```

    void StartOperator(const PhysicalOperator *op);

```

[↑ Back to docs](profiler_cppm_docs.md)

### `StartPhase`

```

    void StartPhase(QueryPhase phase);

```

[↑ Back to docs](profiler_cppm_docs.md)

### `StartRule`

```
public:
    void StartRule(const std::string &rule_name);

```

[↑ Back to docs](profiler_cppm_docs.md)

### `Stop`

```

    void StopRule();

```

[↑ Back to docs](profiler_cppm_docs.md)

### `StopOperator`

```

    void StopOperator(const OperatorState *output_state);

```

[↑ Back to docs](profiler_cppm_docs.md)

### `StopPhase`

```

    void StopPhase(QueryPhase phase);

```

[↑ Back to docs](profiler_cppm_docs.md)

### `StopRule`

```

    void StopRule();

```

[↑ Back to docs](profiler_cppm_docs.md)

### `scale`

```

    [[nodiscard]] std::string ElapsedToString(i64 scale = 1) const;

```

[↑ Back to docs](profiler_cppm_docs.md)

### `set_name`

```
    [[nodiscard]] const std::string &name() const { return name_; }
    void set_name(const std::string &name) { name_ = name; }

```

[↑ Back to docs](profiler_cppm_docs.md)

### `shared_ptr`

```
    mutable std::mutex lock_{};
    std::deque<std::shared_ptr<QueryProfiler>> deque_{};
    size_t max_size_{};
```

[↑ Back to docs](profiler_cppm_docs.md)

### `size`

```
        : name_(other.name_), start_(other.start_), end_(other.end_), elapsed_(other.elapsed_), input_rows_(other.input_rows_),
          output_data_...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `size_t`

```

    [[nodiscard]] std::string ToString(size_t intent = 0) const;

```

[↑ Back to docs](profiler_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](profiler_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `start`

```
    OperatorInformation(const OperatorInformation &other)
        : name_(other.name_), start_(other.start_), end_(other.end_), elapsed_(other.elapsed...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `start_`

```
    OperatorInformation(const OperatorInformation &other)
        : name_(other.name_), start_(other.start_), end_(other.end_), elapsed_(other.elapsed...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `static`

```

    static std::string ElapsedToString(std::chrono::nanoseconds duration, i64 scale = 1);

```

[↑ Back to docs](profiler_cppm_docs.md)

### `static_cast`

```
    std::unordered_map<u64, std::unordered_map<i64, std::vector<TaskProfiler>>> records_{};
    std::vector<BaseProfiler> profilers_{static_cast<magic...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `std`

```

import std.compat;
import third_party;
```

[↑ Back to docs](profiler_cppm_docs.md)

### `string`

```

    explicit BaseProfiler(std::string name) : name_(std::move(name)) {}

```

[↑ Back to docs](profiler_cppm_docs.md)

### `stringstream`

```

    void ExecuteRender(std::stringstream &ss) const;
};
```

[↑ Back to docs](profiler_cppm_docs.md)

### `struct`

```

struct OperatorInformation {
    OperatorInformation() = default;
```

[↑ Back to docs](profiler_cppm_docs.md)

### `system_clock`

```

    std::chrono::time_point<std::chrono::system_clock> begin_ts_{};
    std::chrono::time_point<std::chrono::system_clock> end_ts_{};
```

[↑ Back to docs](profiler_cppm_docs.md)


## T

### `TaskBinding`

```

export struct TaskBinding {
    u64 fragment_id_{};
```

[↑ Back to docs](profiler_cppm_docs.md)

### `TaskProfiler`

```

export class TaskProfiler {
public:
```

[↑ Back to docs](profiler_cppm_docs.md)

### `TimePoint`

```
    // std::chrono::system_clock<std::chrono::high_resolution_clock, std::chrono::nanoseconds> end_ts_{};
    // TimePoint<std::chrono::high_resolutio...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `ToString`

```

    [[nodiscard]] std::string ElapsedToString(i64 scale = 1) const;

```

[↑ Back to docs](profiler_cppm_docs.md)

### `task_id`

```
    u64 fragment_id_{};
    i64 task_id_{};
};
```

[↑ Back to docs](profiler_cppm_docs.md)

### `task_id_`

```
    u64 fragment_id_{};
    i64 task_id_{};
};
```

[↑ Back to docs](profiler_cppm_docs.md)

### `task_profiler_`

```
        if (enable_) {
            task_profiler_.Begin();
        }
```

[↑ Back to docs](profiler_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](profiler_cppm_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](profiler_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `time`

```

    // Return the elapsed time from begin, if the profiler is ended, it will return total elapsed time.
    [[nodiscard]] inline i64 Elapsed() const ...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `time_point`

```

    std::chrono::time_point<std::chrono::system_clock> begin_ts_{};
    std::chrono::time_point<std::chrono::system_clock> end_ts_{};
```

[↑ Back to docs](profiler_cppm_docs.md)

### `time_since_epoch`

```

    [[nodiscard]] inline i64 GetBegin() const { return begin_ts_.time_since_epoch().count(); }

```

[↑ Back to docs](profiler_cppm_docs.md)

### `timings_`

```
        }
        timings_.reserve(operators_len);
    }
```

[↑ Back to docs](profiler_cppm_docs.md)

### `total`

```

    // Return the elapsed time from begin, if the profiler is ended, it will return total elapsed time.
    [[nodiscard]] inline i64 Elapsed() const ...
```

[↑ Back to docs](profiler_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](profiler_cppm_docs.md)

### `u16`

```

    OperatorInformation(std::string name, i64 start, i64 end, i64 elapsed, u16 input_rows, i32 output_data_size, u16 output_rows)
        : name_(std...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `u64`

```
export struct TaskBinding {
    u64 fragment_id_{};
    i64 task_id_{};
```

[↑ Back to docs](profiler_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](profiler_cppm_docs.md)

### `underlying_type_t`

```
    std::unordered_map<u64, std::unordered_map<i64, std::vector<TaskProfiler>>> records_{};
    std::vector<BaseProfiler> profilers_{static_cast<magic...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `unique_lock`

```
    explicit ProfileHistory(size_t size) {
        std::unique_lock<std::mutex> lk(lock_);
        max_size_ = size;
```

[↑ Back to docs](profiler_cppm_docs.md)

### `unordered_map`

```
    std::mutex flush_lock_{};
    std::unordered_map<u64, std::unordered_map<i64, std::vector<TaskProfiler>>> records_{};
    std::vector<BaseProfiler...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](profiler_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](profiler_cppm_docs.md)

### `vector`

```
private:
    std::vector<BaseProfiler> profilers_;
};
```

[↑ Back to docs](profiler_cppm_docs.md)

### `void`

```
    // Start the profiler
    void Begin();

```

[↑ Back to docs](profiler_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `will`

```

    // Return the elapsed time from begin, if the profiler is ended, it will return total elapsed time.
    [[nodiscard]] inline i64 Elapsed() const ...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](profiler_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](profiler_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](profiler_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](profiler_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](profiler_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
