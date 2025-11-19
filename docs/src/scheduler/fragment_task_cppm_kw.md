# Keywords Index: fragment_task.cppm

**Source:** `src/scheduler/fragment_task.cppm`
**Total Keywords:** 137

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_task_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `bool`

```
public:
    explicit FragmentTask(bool terminator = true) : is_terminator_(terminator) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](fragment_task_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `CompleteTask`

```

    bool CompleteTask();

```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `case`

```
    switch (status) {
        case FragmentTaskStatus::kPending:
            return "Pending";
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `class`

```

export class FragmentContext;

```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `const`

```

    [[nodiscard]] inline bool IsTerminator() const { return is_terminator_; }

```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fragment_task_cppm_docs.md)


## D

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::DecrObjectCount("FragmentTask");
#endif
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](fragment_task_cppm_docs.md)


## E

### `Error`

```
    kFinished,
    kError,
};
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `endif`

```
        GlobalResourceUsage::IncrObjectCount("FragmentTask");
#endif
    }
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `enum`

```

export enum class FragmentTaskStatus : i8 {
    kPending,
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `explicit`

```
public:
    explicit FragmentTask(bool terminator = true) : is_terminator_(terminator) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `export`

```

export module infinity_core:fragment_task;

```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_task_cppm_docs.md)


## F

### `Finished`

```
    kRunning,
    kFinished,
    kError,
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `FragmentContext`

```

export class FragmentContext;

```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `FragmentId`

```

    u64 FragmentId() const;

```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `FragmentTask`

```

export enum class FragmentTaskStatus : i8 {
    kPending,
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `FragmentTaskStatus`

```

export enum class FragmentTaskStatus : i8 {
    kPending,
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `FragmentTaskStatus2String`

```

export std::string FragmentTaskStatus2String(FragmentTaskStatus status) {
    switch (status) {
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `false`

```
    void *fragment_context_{};
    bool is_terminator_{false};
    i64 last_worker_id_{-1};
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `fragment_context`

```

    explicit FragmentTask(void *fragment_context, i64 task_id, i64 operator_count)
        : fragment_context_(fragment_context), task_id_(task_id), ...
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `fragment_context_`

```
    explicit FragmentTask(void *fragment_context, i64 task_id, i64 operator_count)
        : fragment_context_(fragment_context), task_id_(task_id), o...
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `fragment_task`

```

export module infinity_core:fragment_task;

```

[↑ Back to docs](fragment_task_cppm_docs.md)


## G

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("FragmentTask");
#endif
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `global_resource_usage`

```

import global_resource_usage;

```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_task_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_task_cppm_docs.md)


## I

### `INFINITY_DEBUG`

```
    explicit FragmentTask(bool terminator = true) : is_terminator_(terminator) {
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("F...
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("FragmentTask");
#endif
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `Init`

```
        : fragment_context_(fragment_context), task_id_(task_id), operator_count_(operator_count) {
        Init();
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `IsComplete`

```

    [[nodiscard]] bool IsComplete();

```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `IsTerminator`

```

    [[nodiscard]] inline bool IsTerminator() const { return is_terminator_; }

```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `i64`

```

    explicit FragmentTask(void *fragment_context, i64 task_id, i64 operator_count)
        : fragment_context_(fragment_context), task_id_(task_id), ...
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `ifdef`

```
    explicit FragmentTask(bool terminator = true) : is_terminator_(terminator) {
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("F...
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `import`

```

import :profiler;
import :operator_state;
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `infinity`

```

export module infinity_core:fragment_task;

```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:fragment_task;

```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `inline`

```

    [[nodiscard]] inline bool IsTerminator() const { return is_terminator_; }

```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `is_terminator_`

```
public:
    explicit FragmentTask(bool terminator = true) : is_terminator_(terminator) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](fragment_task_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_task_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `LastWorkerID`

```

    [[nodiscard]] inline i64 LastWorkerID() const { return last_worker_id_; }

```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `last_worker_id_`

```

    inline void SetLastWorkID(i64 worker_id) { last_worker_id_ = worker_id; }

```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](fragment_task_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `module`

```

export module infinity_core:fragment_task;

```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `mutex`

```
private:
    std::mutex mutex_;

```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `mutex_`

```
private:
    std::mutex mutex_;

```

[↑ Back to docs](fragment_task_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] inline bool IsTerminator() const { return is_terminator_; }

```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_task_cppm_docs.md)


## O

### `OnExecute`

```

    void OnExecute();

```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `OperatorState`

```

    std::vector<std::unique_ptr<OperatorState>> operator_states_{};

```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `operator_count`

```

    explicit FragmentTask(void *fragment_context, i64 task_id, i64 operator_count)
        : fragment_context_(fragment_context), task_id_(task_id), ...
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `operator_count_`

```
    explicit FragmentTask(void *fragment_context, i64 task_id, i64 operator_count)
        : fragment_context_(fragment_context), task_id_(task_id), o...
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `operator_state`

```
import :profiler;
import :operator_state;

```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `operator_states_`

```

    std::vector<std::unique_ptr<OperatorState>> operator_states_{};

```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_task_cppm_docs.md)


## P

### `Pending`

```
export enum class FragmentTaskStatus : i8 {
    kPending,
    kRunning,
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `PhysOpsToString`

```

    std::string PhysOpsToString();

```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `private`

```

private:
    std::mutex mutex_;
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `profiler`

```

import :profiler;
import :operator_state;
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `public`

```
export class FragmentTask {
public:
    explicit FragmentTask(bool terminator = true) : is_terminator_(terminator) {
```

[↑ Back to docs](fragment_task_cppm_docs.md)


## Q

### `QuitFrom`

```

    // TryInto and QuitFrom race on `status_`
    bool TryIntoWorkerLoop();
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `QuitFromWorkerLoop`

```

    bool QuitFromWorkerLoop();

```

[↑ Back to docs](fragment_task_cppm_docs.md)


## R

### `Running`

```
    kPending,
    kRunning,
    kFinished,
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `race`

```

    // TryInto and QuitFrom race on `status_`
    bool TryIntoWorkerLoop();
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `return`

```
        case FragmentTaskStatus::kPending:
            return "Pending";
        case FragmentTaskStatus::kRunning:
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_task_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `SetLastWorkID`

```

    inline void SetLastWorkID(i64 worker_id) { last_worker_id_ = worker_id; }

```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `SinkState`

```

    std::unique_ptr<SinkState> sink_state_{};

```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `SourceState`

```
public:
    std::unique_ptr<SourceState> source_state_{};

```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `sink_state_`

```

    std::unique_ptr<SinkState> sink_state_{};

```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `source_state_`

```
public:
    std::unique_ptr<SourceState> source_state_{};

```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `status`

```

export std::string FragmentTaskStatus2String(FragmentTaskStatus status) {
    switch (status) {
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `status_`

```

    // TryInto and QuitFrom race on `status_`
    bool TryIntoWorkerLoop();
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `std`

```

export std::string FragmentTaskStatus2String(FragmentTaskStatus status) {
    switch (status) {
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `string`

```

export std::string FragmentTaskStatus2String(FragmentTaskStatus status) {
    switch (status) {
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `switch`

```
export std::string FragmentTaskStatus2String(FragmentTaskStatus status) {
    switch (status) {
        case FragmentTaskStatus::kPending:
```

[↑ Back to docs](fragment_task_cppm_docs.md)


## T

### `TaskBinding`

```

    [[nodiscard]] TaskBinding TaskBinding() const;

```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `TaskID`

```

    [[nodiscard]] inline i64 TaskID() const { return task_id_; }

```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `TryInto`

```

    // TryInto and QuitFrom race on `status_`
    bool TryIntoWorkerLoop();
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `TryIntoWorkerLoop`

```
    // TryInto and QuitFrom race on `status_`
    bool TryIntoWorkerLoop();

```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `task_id`

```

    explicit FragmentTask(void *fragment_context, i64 task_id, i64 operator_count)
        : fragment_context_(fragment_context), task_id_(task_id), ...
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `task_id_`

```
    explicit FragmentTask(void *fragment_context, i64 task_id, i64 operator_count)
        : fragment_context_(fragment_context), task_id_(task_id), o...
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `terminator`

```
public:
    explicit FragmentTask(bool terminator = true) : is_terminator_(terminator) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `test`

```

    // for test.
    [[nodiscard]] inline FragmentTaskStatus status() const { return status_; }
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `true`

```
public:
    explicit FragmentTask(bool terminator = true) : is_terminator_(terminator) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](fragment_task_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `u64`

```

    u64 FragmentId() const;

```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `unique_ptr`

```
public:
    std::unique_ptr<SourceState> source_state_{};

```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_task_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `vector`

```

    std::vector<std::unique_ptr<OperatorState>> operator_states_{};

```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `void`

```

    explicit FragmentTask(void *fragment_context, i64 task_id, i64 operator_count)
        : fragment_context_(fragment_context), task_id_(task_id), ...
```

[↑ Back to docs](fragment_task_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `worker_id`

```

    inline void SetLastWorkID(i64 worker_id) { last_worker_id_ = worker_id; }

```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_task_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fragment_task_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_task_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
