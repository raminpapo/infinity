# Keywords Index: task_scheduler.cppm

**Source:** `src/scheduler/task_scheduler.cppm`
**Total Keywords:** 126

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `all`

```

    // `plan_fragment` can be scheduled because all of its dependencies are met.
    void ScheduleFragment(PlanFragment *plan_fragment);
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `atomic`

```
    std::vector<Worker> worker_array_{};
    std::deque<std::atomic<u64>> worker_workloads_{};

```

[↑ Back to docs](task_scheduler_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `BaseStatement`

```
    // Schedule start fragments
    void Schedule(PlanFragment *plan_fragment_root, const BaseStatement *base_statement);

```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `BlockingQueue`

```

using FragmentTaskBlockQueue = BlockingQueue<FragmentTask *>;

```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `base_statement`

```

import base_statement;

```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `because`

```

    // `plan_fragment` can be scheduled because all of its dependencies are met.
    void ScheduleFragment(PlanFragment *plan_fragment);
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `blocking_queue`

```
import :fragment_task;
import :blocking_queue;

```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `bool`

```
private:
    bool initialized_{false};

```

[↑ Back to docs](task_scheduler_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `Config`

```
public:
    explicit TaskScheduler(Config *config_ptr);

```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `can`

```

    // `plan_fragment` can be scheduled because all of its dependencies are met.
    void ScheduleFragment(PlanFragment *plan_fragment);
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `class`

```

class QueryContext;
class PlanFragment;
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `config_ptr`

```
public:
    explicit TaskScheduler(Config *config_ptr);

```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `const`

```
    // Schedule start fragments
    void Schedule(PlanFragment *plan_fragment_root, const BaseStatement *base_statement);

```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `cpu_id`

```
struct Worker {
    Worker(u64 cpu_id, std::unique_ptr<FragmentTaskBlockQueue> queue, std::unique_ptr<std::thread> thread);
    u64 cpu_id_{0};
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `cpu_id_`

```
    Worker(u64 cpu_id, std::unique_ptr<FragmentTaskBlockQueue> queue, std::unique_ptr<std::thread> thread);
    u64 cpu_id_{0};
    std::unique_ptr<Fr...
```

[↑ Back to docs](task_scheduler_cppm_docs.md)


## D

### `DumpPlanFragment`

```

    void DumpPlanFragment(PlanFragment *plan_fragment);

```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `dependencies`

```

    // `plan_fragment` can be scheduled because all of its dependencies are met.
    void ScheduleFragment(PlanFragment *plan_fragment);
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `deque`

```
    std::vector<Worker> worker_array_{};
    std::deque<std::atomic<u64>> worker_workloads_{};

```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](task_scheduler_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `explicit`

```
public:
    explicit TaskScheduler(Config *config_ptr);

```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `export`

```

export module infinity_core:task_scheduler;

```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](task_scheduler_cppm_docs.md)


## F

### `FindLeastWorkloadWorker`

```
private:
    u64 FindLeastWorkloadWorker();

```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `FragmentTask`

```

using FragmentTaskBlockQueue = BlockingQueue<FragmentTask *>;

```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `FragmentTaskBlockQueue`

```

using FragmentTaskBlockQueue = BlockingQueue<FragmentTask *>;

```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `false`

```
private:
    bool initialized_{false};

```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `fragment_task`

```

import :fragment_task;
import :blocking_queue;
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `fragments`

```

    // Schedule start fragments
    void Schedule(PlanFragment *plan_fragment_root, const BaseStatement *base_statement);
```

[↑ Back to docs](task_scheduler_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](task_scheduler_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](task_scheduler_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `Init`

```

    void Init(Config *config_ptr);

```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `i64`

```

    void WorkerLoop(FragmentTaskBlockQueue *task_queue, i64 worker_id);

```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `import`

```

import :fragment_task;
import :blocking_queue;
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `infinity`

```

export module infinity_core:task_scheduler;

```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:task_scheduler;

```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `initialized_`

```
private:
    bool initialized_{false};

```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `its`

```

    // `plan_fragment` can be scheduled because all of its dependencies are met.
    void ScheduleFragment(PlanFragment *plan_fragment);
```

[↑ Back to docs](task_scheduler_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](task_scheduler_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](task_scheduler_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `met`

```

    // `plan_fragment` can be scheduled because all of its dependencies are met.
    void ScheduleFragment(PlanFragment *plan_fragment);
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `module`

```

export module infinity_core:task_scheduler;

```

[↑ Back to docs](task_scheduler_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](task_scheduler_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](task_scheduler_cppm_docs.md)


## P

### `PlanFragment`

```
class QueryContext;
class PlanFragment;

```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `plan_fragment`

```
    // Schedule start fragments
    void Schedule(PlanFragment *plan_fragment_root, const BaseStatement *base_statement);

```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `plan_fragment_root`

```
    // Schedule start fragments
    void Schedule(PlanFragment *plan_fragment_root, const BaseStatement *base_statement);

```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `private`

```

private:
    u64 FindLeastWorkloadWorker();
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `public`

```
export class TaskScheduler {
public:
    explicit TaskScheduler(Config *config_ptr);
```

[↑ Back to docs](task_scheduler_cppm_docs.md)


## Q

### `QueryContext`

```

class QueryContext;
class PlanFragment;
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `queue`

```
import :fragment_task;
import :blocking_queue;

```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `queue_`

```
    u64 cpu_id_{0};
    std::unique_ptr<FragmentTaskBlockQueue> queue_{};
    std::unique_ptr<std::thread> thread_{};
```

[↑ Back to docs](task_scheduler_cppm_docs.md)


## R

### `RunTask`

```

    void RunTask(FragmentTask *task);

```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](task_scheduler_cppm_docs.md)


## S

### `Schedule`

```

export class TaskScheduler {
public:
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `ScheduleFragment`

```
    // `plan_fragment` can be scheduled because all of its dependencies are met.
    void ScheduleFragment(PlanFragment *plan_fragment);

```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `ScheduleTask`

```

    void ScheduleTask(FragmentTask *task, u64 worker_id);

```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `scheduled`

```

    // `plan_fragment` can be scheduled because all of its dependencies are met.
    void ScheduleFragment(PlanFragment *plan_fragment);
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `start`

```

    // Schedule start fragments
    void Schedule(PlanFragment *plan_fragment_root, const BaseStatement *base_statement);
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `std`

```
struct Worker {
    Worker(u64 cpu_id, std::unique_ptr<FragmentTaskBlockQueue> queue, std::unique_ptr<std::thread> thread);
    u64 cpu_id_{0};
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `struct`

```

struct Worker {
    Worker(u64 cpu_id, std::unique_ptr<FragmentTaskBlockQueue> queue, std::unique_ptr<std::thread> thread);
```

[↑ Back to docs](task_scheduler_cppm_docs.md)


## T

### `TaskScheduler`

```

export class TaskScheduler {
public:
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `task`

```

export module infinity_core:task_scheduler;

```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `task_queue`

```

    void WorkerLoop(FragmentTaskBlockQueue *task_queue, i64 worker_id);

```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `task_scheduler`

```

export module infinity_core:task_scheduler;

```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `thread`

```
struct Worker {
    Worker(u64 cpu_id, std::unique_ptr<FragmentTaskBlockQueue> queue, std::unique_ptr<std::thread> thread);
    u64 cpu_id_{0};
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `thread_`

```
    std::unique_ptr<FragmentTaskBlockQueue> queue_{};
    std::unique_ptr<std::thread> thread_{};
};
```

[↑ Back to docs](task_scheduler_cppm_docs.md)


## U

### `UnInit`

```

    void UnInit();

```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `u64`

```
struct Worker {
    Worker(u64 cpu_id, std::unique_ptr<FragmentTaskBlockQueue> queue, std::unique_ptr<std::thread> thread);
    u64 cpu_id_{0};
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `unique_ptr`

```
struct Worker {
    Worker(u64 cpu_id, std::unique_ptr<FragmentTaskBlockQueue> queue, std::unique_ptr<std::thread> thread);
    u64 cpu_id_{0};
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `using`

```

using FragmentTaskBlockQueue = BlockingQueue<FragmentTask *>;

```

[↑ Back to docs](task_scheduler_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `vector`

```

    std::vector<Worker> worker_array_{};
    std::deque<std::atomic<u64>> worker_workloads_{};
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `void`

```

    void Init(Config *config_ptr);

```

[↑ Back to docs](task_scheduler_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `Worker`

```

struct Worker {
    Worker(u64 cpu_id, std::unique_ptr<FragmentTaskBlockQueue> queue, std::unique_ptr<std::thread> thread);
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `WorkerLoop`

```

    void WorkerLoop(FragmentTaskBlockQueue *task_queue, i64 worker_id);

```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `worker_array_`

```

    std::vector<Worker> worker_array_{};
    std::deque<std::atomic<u64>> worker_workloads_{};
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `worker_count_`

```

    u64 worker_count_{0};
};
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `worker_id`

```

    void ScheduleTask(FragmentTask *task, u64 worker_id);

```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `worker_workloads_`

```
    std::vector<Worker> worker_array_{};
    std::deque<std::atomic<u64>> worker_workloads_{};

```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](task_scheduler_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](task_scheduler_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](task_scheduler_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
