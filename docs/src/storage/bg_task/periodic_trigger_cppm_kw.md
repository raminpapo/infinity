# Keywords Index: periodic_trigger.cppm

**Source:** `src/storage/bg_task/periodic_trigger.cppm`
**Total Keywords:** 118

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `atomic_int64_t`

```
protected:
    std::atomic_int64_t interval_{};
    std::chrono::system_clock::time_point last_check_{};
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `background_process`

```

import :background_process;
import :compaction_process;
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `bool`

```

    bool Check();

```

[↑ Back to docs](periodic_trigger_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `Check`

```

    bool Check();

```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `CheckpointPeriodicTrigger`

```

export class CheckpointPeriodicTrigger final : public PeriodicTrigger {
public:
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `CleanupPeriodicTrigger`

```

export class CleanupPeriodicTrigger final : public PeriodicTrigger {
public:
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `CleanupTask`

```

class CleanupTask;
class NotifyOptimizeTask;
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `CompactPeriodicTrigger`

```

export class CompactPeriodicTrigger final : public PeriodicTrigger {
public:
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `CompactionProcessor`

```
public:
    explicit CompactPeriodicTrigger(const i64 interval, CompactionProcessor *compact_processor)
        : PeriodicTrigger(interval), compact_p...
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `CreateCleanupTask`

```

    std::shared_ptr<CleanupTask> CreateCleanupTask();

```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `chrono`

```
public:
    explicit PeriodicTrigger(const i64 interval) : interval_(interval), last_check_(std::chrono::system_clock::now()) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `class`

```

class CleanupTask;
class NotifyOptimizeTask;
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `compact_processor`

```
public:
    explicit CompactPeriodicTrigger(const i64 interval, CompactionProcessor *compact_processor)
        : PeriodicTrigger(interval), compact_p...
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `compact_processor_`

```
    explicit CompactPeriodicTrigger(const i64 interval, CompactionProcessor *compact_processor)
        : PeriodicTrigger(interval), compact_processor...
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `compact_task_`

```
    CompactionProcessor *compact_processor_{};
    std::shared_ptr<NotifyCompactTask> compact_task_{};
};
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `compaction_process`

```
import :background_process;
import :compaction_process;
import :optimization_process;
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `const`

```
public:
    explicit PeriodicTrigger(const i64 interval) : interval_(interval), last_check_(std::chrono::system_clock::now()) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)


## D

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::DecrObjectCount("PeriodicTrigger");
#endif
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `duration_`

```
    std::chrono::system_clock::time_point last_check_{};
    std::atomic_int64_t duration_{0};
};
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `endif`

```
        GlobalResourceUsage::IncrObjectCount("PeriodicTrigger");
#endif
    }
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `explicit`

```
public:
    explicit PeriodicTrigger(const i64 interval) : interval_(interval), last_check_(std::chrono::system_clock::now()) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `export`

```

export module infinity_core:periodic_trigger;

```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `final`

```

export class CleanupPeriodicTrigger final : public PeriodicTrigger {
public:
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)


## G

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("PeriodicTrigger");
#endif
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `global_resource_usage`

```

import global_resource_usage;

```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)


## I

### `INFINITY_DEBUG`

```
    explicit PeriodicTrigger(const i64 interval) : interval_(interval), last_check_(std::chrono::system_clock::now()) {
#ifdef INFINITY_DEBUG
        ...
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("PeriodicTrigger");
#endif
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `i64`

```
public:
    explicit PeriodicTrigger(const i64 interval) : interval_(interval), last_check_(std::chrono::system_clock::now()) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `ifdef`

```
    explicit PeriodicTrigger(const i64 interval) : interval_(interval), last_check_(std::chrono::system_clock::now()) {
#ifdef INFINITY_DEBUG
        ...
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `import`

```

import :background_process;
import :compaction_process;
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `infinity`

```

export module infinity_core:periodic_trigger;

```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:periodic_trigger;

```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `interval`

```
public:
    explicit PeriodicTrigger(const i64 interval) : interval_(interval), last_check_(std::chrono::system_clock::now()) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `interval_`

```
public:
    explicit PeriodicTrigger(const i64 interval) : interval_(interval), last_check_(std::chrono::system_clock::now()) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `last_check_`

```
public:
    explicit PeriodicTrigger(const i64 interval) : interval_(interval), last_check_(std::chrono::system_clock::now()) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](periodic_trigger_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](periodic_trigger_cppm_docs.md)


## N

### `NotifyCompactTask`

```
class NotifyOptimizeTask;
class NotifyCompactTask;

```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `NotifyOptimizeTask`

```
class CleanupTask;
class NotifyOptimizeTask;
class NotifyCompactTask;
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `new_interval`

```

    void UpdateInternal(const i64 new_interval) { interval_ = new_interval; }

```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `now`

```
public:
    explicit PeriodicTrigger(const i64 interval) : interval_(interval), last_check_(std::chrono::system_clock::now()) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)


## O

### `OptimizationProcessor`

```
public:
    explicit OptimizeIndexPeriodicTrigger(const i64 interval, OptimizationProcessor *optimize_processor)
        : PeriodicTrigger(interval), ...
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `OptimizeIndexPeriodicTrigger`

```

export class OptimizeIndexPeriodicTrigger final : public PeriodicTrigger {
public:
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `optimization_process`

```
import :compaction_process;
import :optimization_process;
import :wal_manager;
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `optimize_processor`

```
public:
    explicit OptimizeIndexPeriodicTrigger(const i64 interval, OptimizationProcessor *optimize_processor)
        : PeriodicTrigger(interval), ...
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `optimize_processor_`

```
    explicit OptimizeIndexPeriodicTrigger(const i64 interval, OptimizationProcessor *optimize_processor)
        : PeriodicTrigger(interval), optimize...
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `optimize_task_`

```
    OptimizationProcessor *optimize_processor_{};
    std::shared_ptr<NotifyOptimizeTask> optimize_task_{};
};
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `override`

```

    void Trigger() override;
};
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)


## P

### `PeriodicTrigger`

```

export class PeriodicTrigger {
public:
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `periodic_trigger`

```

export module infinity_core:periodic_trigger;

```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `private`

```

private:
    CompactionProcessor *compact_processor_{};
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `protected`

```

protected:
    std::atomic_int64_t interval_{};
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `public`

```
export class PeriodicTrigger {
public:
    explicit PeriodicTrigger(const i64 interval) : interval_(interval), last_check_(std::chrono::system_clock::...
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)


## R

### `Reset`

```

    void Reset() { last_check_ = std::chrono::system_clock::now(); }

```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `shared_ptr`

```

    std::shared_ptr<CleanupTask> CreateCleanupTask();

```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `system_clock`

```
public:
    explicit PeriodicTrigger(const i64 interval) : interval_(interval), last_check_(std::chrono::system_clock::now()) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)


## T

### `Trigger`

```

export class PeriodicTrigger {
public:
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `time_point`

```
    std::atomic_int64_t interval_{};
    std::chrono::system_clock::time_point last_check_{};
    std::atomic_int64_t duration_{0};
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `UpdateInternal`

```

    void UpdateInternal(const i64 new_interval) { interval_ = new_interval; }

```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `virtual`

```

    virtual ~PeriodicTrigger() {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `void`

```

    void UpdateInternal(const i64 new_interval) { interval_ = new_interval; }

```

[↑ Back to docs](periodic_trigger_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `wal_manager`

```
import :optimization_process;
import :wal_manager;

```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](periodic_trigger_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
