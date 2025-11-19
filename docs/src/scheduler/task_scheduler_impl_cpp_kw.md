# Keywords Index: task_scheduler_impl.cpp

**Source:** `src/scheduler/task_scheduler_impl.cpp`
**Total Keywords:** 267

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `add`

```
    }
    // then add odd cpus
    for (u64 cpu_id = 1; cpu_id < cpu_count; cpu_id += 2) {
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `auto`

```
    LOG_INFO("Shutting down TaskScheduler...");
    for (const auto &worker : worker_array_) {
        worker.queue_->Enqueue(terminate_task.get());
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `BaseStatement`

```

void TaskScheduler::Schedule(PlanFragment *plan_fragment, const BaseStatement *base_statement) {
    if (!initialized_) {
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `base_statement`

```

import base_statement;
import extra_ddl_info;
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `begin`

```
            if (!dequeue_output.empty()) {
                task_lists.insert(task_lists.end(), dequeue_output.begin(), dequeue_output.end());
        ...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `bool`

```
    // DumpPlanFragment(plan_fragment);
    bool use_scheduler = false;
    switch (base_statement->Type()) {
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `break`

```
            use_scheduler = true; // continue;
            break;
        }
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `CPULimit`

```
    const u64 cpu_count = std::thread::hardware_concurrency();
    const u64 config_cpu_limit = config_ptr->CPULimit();
    worker_count_ = std::min(c...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `Children`

```
        fragment_ctx->DumpFragmentCtx();
        for (auto &child : fragment->Children()) {
            TraverseFragmentTree(child.get());
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `CompleteTask`

```
            if (task->IsComplete()) {
                task->CompleteTask();
                finish = true;
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `Config`

```
// Non-static memory methods
TaskScheduler::TaskScheduler(Config *config_ptr) {
    Init(config_ptr);
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `Create`

```

        case StatementType::kCreate: {
            const CreateStatement *create_statement = static_cast<const CreateStatement *>(base_statement);
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `CreateStatement`

```
        case StatementType::kCreate: {
            const CreateStatement *create_statement = static_cast<const CreateStatement *>(base_statement);
   ...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `can`

```
            if (!task->TryIntoWorkerLoop()) {
                UnrecoverableError("Task can't be scheduled");
            }
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `case`

```
    switch (base_statement->Type()) {
        case StatementType::kSelect:
        case StatementType::kExplain:
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `child`

```
        fragment_ctx->DumpFragmentCtx();
        for (auto &child : fragment->Children()) {
            TraverseFragmentTree(child.get());
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `command_statement`

```
import create_statement;
import command_statement;
import global_resource_usage;
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `config`

```
import :task_scheduler;
import :config;
import :status;
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `config_cpu_limit`

```
    const u64 cpu_count = std::thread::hardware_concurrency();
    const u64 config_cpu_limit = config_ptr->CPULimit();
    worker_count_ = std::min(c...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `config_ptr`

```
// Non-static memory methods
TaskScheduler::TaskScheduler(Config *config_ptr) {
    Init(config_ptr);
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `const`

```
void TaskScheduler::Init(Config *config_ptr) {
    const u64 cpu_count = std::thread::hardware_concurrency();
    const u64 config_cpu_limit = config_...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `continue`

```
        case StatementType::kCompact: {
            use_scheduler = true; // continue;
            break;
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `cpu`

```

Worker::Worker(u64 cpu_id, std::unique_ptr<FragmentTaskBlockQueue> queue, std::unique_ptr<std::thread> thread)
    : cpu_id_(cpu_id), queue_(std::mov...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `cpu_count`

```
void TaskScheduler::Init(Config *config_ptr) {
    const u64 cpu_count = std::thread::hardware_concurrency();
    const u64 config_cpu_limit = config_...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `cpu_id`

```

Worker::Worker(u64 cpu_id, std::unique_ptr<FragmentTaskBlockQueue> queue, std::unique_ptr<std::thread> thread)
    : cpu_id_(cpu_id), queue_(std::mov...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `cpu_id_`

```
Worker::Worker(u64 cpu_id, std::unique_ptr<FragmentTaskBlockQueue> queue, std::unique_ptr<std::thread> thread)
    : cpu_id_(cpu_id), queue_(std::move...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `cpu_id_vec`

```

    std::vector<u64> cpu_id_vec;
    cpu_id_vec.reserve(cpu_count);
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `cpus`

```
    cpu_id_vec.reserve(cpu_count);
    // even cpus first
    for (u64 cpu_id = 0; cpu_id < cpu_count; cpu_id += 2) {
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `create`

```
import extra_ddl_info;
import create_statement;
import command_statement;
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `create_info_`

```
            const CreateStatement *create_statement = static_cast<const CreateStatement *>(base_statement);
            if (create_statement->create_i...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `create_statement`

```
import extra_ddl_info;
import create_statement;
import command_statement;
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `ctx`

```
        }
        auto *fragment_ctx = fragment_task->fragment_context();

```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `current_worker_load`

```
    for (u64 worker_id = 1; worker_id < worker_count_ && min_workload; ++worker_id) {
        u64 current_worker_load = worker_workloads_[worker_id];
...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)


## D

### `DDLType`

```
            const CreateStatement *create_statement = static_cast<const CreateStatement *>(base_statement);
            if (create_statement->create_i...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `DUMP`

```
    };
    LOG_INFO(">>> DUMP START");
    TraverseFragmentTree(root);
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::DecrObjectCount("TaskScheduler");
#endif
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `DequeueBulk`

```
            if (task_lists.empty()) {
                task_queue->DequeueBulk(dequeue_output);
            } else {
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `DumpFragmentCtx`

```
                             u64(fragment_ctx)));
        fragment_ctx->DumpFragmentCtx();
        for (auto &child : fragment->Children()) {
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `DumpPlanFragment`

```
    }
    // DumpPlanFragment(plan_fragment);
    bool use_scheduler = false;
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `default`

```
import :fragment_context;
import :default_values;
import :physical_operator_type;
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `default_values`

```
import :fragment_context;
import :default_values;
import :physical_operator_type;
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `dequeue_output`

```
        if (iter == last_iter) {
            std::vector<FragmentTask *> dequeue_output;
            if (task_lists.empty()) {
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `down`

```

    LOG_INFO("Shutting down TaskScheduler...");
    for (const auto &worker : worker_array_) {
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)


## E

### `END`

```
    TraverseFragmentTree(root);
    LOG_INFO(">>> DUMP END");
}
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `Enqueue`

```
    for (const auto &worker : worker_array_) {
        worker.queue_->Enqueue(terminate_task.get());
        worker.thread_->join();
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `else`

```
                return;
            } else {
                UnrecoverableError("Oops! None select and create idnex statement has multiple fragments."...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `emplace_back`

```

        worker_array_.emplace_back(cpu_id, std::move(worker_queue), std::move(worker_thread));
        worker_workloads_[worker_id] = 0;
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `empty`

```

    if (worker_array_.empty()) {
        UnrecoverableError("No cpu is used in scheduler");
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `end`

```
    GlobalResourceUsage::IncrObjectCount("TaskScheduler");
#endif
}
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `endif`

```
    GlobalResourceUsage::IncrObjectCount("TaskScheduler");
#endif
}
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `erase`

```
                fragment_task->CompleteTask();
                iter = task_lists.erase(iter);
                finish = true;
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `error`

```

        bool error = false;
        bool finish = false;
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `even`

```
    cpu_id_vec.reserve(cpu_count);
    // even cpus first
    for (u64 cpu_id = 0; cpu_id < cpu_count; cpu_id += 2) {
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `extra_ddl_info`

```
import base_statement;
import extra_ddl_info;
import create_statement;
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)


## F

### `FindLeastWorkloadWorker`

```

u64 TaskScheduler::FindLeastWorkloadWorker() {
    u64 min_workload = worker_workloads_[0];
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `FinishTask`

```
    } while (!finish);
    task->fragment_context()->notifier()->FinishTask();
}
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `Fragment`

```

Worker::Worker(u64 cpu_id, std::unique_ptr<FragmentTaskBlockQueue> queue, std::unique_ptr<std::thread> thread)
    : cpu_id_(cpu_id), queue_(std::mov...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `FragmentID`

```
        LOG_INFO(fmt::format("Fragment id: {}, type: {}, ctx: {}",
                             fragment->FragmentID(),
                             F...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `FragmentTask`

```

Worker::Worker(u64 cpu_id, std::unique_ptr<FragmentTaskBlockQueue> queue, std::unique_ptr<std::thread> thread)
    : cpu_id_(cpu_id), queue_(std::mov...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `FragmentTaskBlockQueue`

```

Worker::Worker(u64 cpu_id, std::unique_ptr<FragmentTaskBlockQueue> queue, std::unique_ptr<std::thread> thread)
    : cpu_id_(cpu_id), queue_(std::mov...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `FragmentTaskStatus`

```
        task->OnExecute();
        if (task->status() != FragmentTaskStatus::kError) {
            if (task->IsComplete()) {
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `FragmentType2String`

```
                             fragment->FragmentID(),
                             FragmentType2String(fragment->GetFragmentType()),
                  ...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `false`

```
void TaskScheduler::UnInit() {
    initialized_ = false;
    std::unique_ptr<FragmentTask> terminate_task = std::make_unique<FragmentTask>(true);
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `finish`

```

    bool finish = false;
    task->fragment_context()->notifier()->SetTaskN(1);
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `first`

```
    cpu_id_vec.reserve(cpu_count);
    // even cpus first
    for (u64 cpu_id = 0; cpu_id < cpu_count; cpu_id += 2) {
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `fmt`

```
        auto *fragment_ctx = fragment->GetContext();
        LOG_INFO(fmt::format("Fragment id: {}, type: {}, ctx: {}",
                             f...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `format`

```
        auto *fragment_ctx = fragment->GetContext();
        LOG_INFO(fmt::format("Fragment id: {}, type: {}, ctx: {}",
                             f...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `fragment`

```
import :threadutil;
import :fragment_task;
import :logger;
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `fragment_context`

```
import :plan_fragment;
import :fragment_context;
import :default_values;
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `fragment_ctx`

```
        }
        auto *fragment_ctx = fragment_task->fragment_context();

```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `fragment_task`

```
import :threadutil;
import :fragment_task;
import :logger;
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `fragments`

```
            } else {
                UnrecoverableError("Oops! None select and create idnex statement has multiple fragments.");
            }
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `function`

```
void TaskScheduler::DumpPlanFragment(PlanFragment *root) {
    std::function<void(PlanFragment *)> TraverseFragmentTree = [&](PlanFragment *fragment) ...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)


## G

### `GetContext`

```
        if (!plan_fragment->HasChild()) {
            if (plan_fragment->GetContext()->Tasks().size() == 1) {
                FragmentTask *task = pla...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `GetFragmentType`

```
                             fragment->FragmentID(),
                             FragmentType2String(fragment->GetFragmentType()),
                  ...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `GetStartFragments`

```
    std::vector<PlanFragment *> start_fragments;
    size_t task_n = plan_fragment->GetStartFragments(start_fragments);
    plan_fragment->GetContext(...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("TaskScheduler");
#endif
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `generate`

```
            if (create_statement->create_info_->type_ == DDLType::kIndex) {
                // Create index will generate multiple tasks
             ...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `get`

```
        std::unique_ptr<FragmentTaskBlockQueue> worker_queue = std::make_unique<FragmentTaskBlockQueue>("TaskScheduler");
        std::unique_ptr<std:...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `global_resource_usage`

```
import command_statement;
import global_resource_usage;

```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)


## H

### `HasChild`

```
    if (!use_scheduler) {
        if (!plan_fragment->HasChild()) {
            if (plan_fragment->GetContext()->Tasks().size() == 1) {
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `hardware_concurrency`

```
void TaskScheduler::Init(Config *config_ptr) {
    const u64 cpu_count = std::thread::hardware_concurrency();
    const u64 config_cpu_limit = config_...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `has`

```
            } else {
                UnrecoverableError("Oops! None select and create idnex statement has multiple fragments.");
            }
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)


## I

### `INFINITY_DEBUG`

```
    Init(config_ptr);
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("TaskScheduler");
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("TaskScheduler");
#endif
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `Init`

```
TaskScheduler::TaskScheduler(Config *config_ptr) {
    Init(config_ptr);
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `IsComplete`

```
        if (task->status() != FragmentTaskStatus::kError) {
            if (task->IsComplete()) {
                task->CompleteTask();
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `IsTerminator`

```
        auto *fragment_task = *iter;
        if (fragment_task->IsTerminator()) {
            break;
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `i64`

```

void TaskScheduler::WorkerLoop(FragmentTaskBlockQueue *task_queue, i64 worker_id) {
    std::list<FragmentTask *> task_lists;
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `idnex`

```
            } else {
                UnrecoverableError("Oops! None select and create idnex statement has multiple fragments.");
            }
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `ifdef`

```
    Init(config_ptr);
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("TaskScheduler");
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `import`

```

import :task_scheduler;
import :config;
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `index`

```
            if (create_statement->create_info_->type_ == DDLType::kIndex) {
                // Create index will generate multiple tasks
             ...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:task_scheduler.impl;

```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:task_scheduler.impl;

```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :threadutil;
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `initialized`

```

    initialized_ = true;
}
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `initialized_`

```

    initialized_ = true;
}
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `insert`

```
            if (!dequeue_output.empty()) {
                task_lists.insert(task_lists.end(), dequeue_output.begin(), dequeue_output.end());
        ...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `isn`

```
    if (!initialized_) {
        UnrecoverableError("Scheduler isn't initialized");
    }
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `iter`

```
    std::list<FragmentTask *> task_lists;
    auto iter = task_lists.end();
    auto last_iter = task_lists.end();
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)


## J

### `join`

```
        worker.queue_->Enqueue(terminate_task.get());
        worker.thread_->join();
    }
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `LOG_INFO`

```

    LOG_INFO("Shutting down TaskScheduler...");
    for (const auto &worker : worker_array_) {
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `LastWorkerID`

```
    for (auto *task_ptr : task_ptrs) {
        if (task_ptr->LastWorkerID() == -1) {
            u64 worker_id = FindLeastWorkloadWorker();
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `last_iter`

```
    auto iter = task_lists.end();
    auto last_iter = task_lists.end();
    while (true) {
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `list`

```
void TaskScheduler::WorkerLoop(FragmentTaskBlockQueue *task_queue, i64 worker_id) {
    std::list<FragmentTask *> task_lists;
    auto iter = task_lis...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `logger`

```
import :fragment_task;
import :logger;
import :query_context;
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)


## M

### `make_unique`

```
        const u64 cpu_id = cpu_id_vec[worker_id];
        std::unique_ptr<FragmentTaskBlockQueue> worker_queue = std::make_unique<FragmentTaskBlockQue...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `memory`

```

// Non-static memory methods
TaskScheduler::TaskScheduler(Config *config_ptr) {
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `methods`

```

// Non-static memory methods
TaskScheduler::TaskScheduler(Config *config_ptr) {
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `min`

```
    const u64 config_cpu_limit = config_ptr->CPULimit();
    worker_count_ = std::min(cpu_count, config_cpu_limit);
    worker_array_.reserve(worker_c...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `min_workload`

```
u64 TaskScheduler::FindLeastWorkloadWorker() {
    u64 min_workload = worker_workloads_[0];
    u64 min_workload_worker_id = 0;
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `min_workload_worker_id`

```
    u64 min_workload = worker_workloads_[0];
    u64 min_workload_worker_id = 0;
    for (u64 worker_id = 1; worker_id < worker_count_ && min_workload...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `module`

```

module infinity_core:task_scheduler.impl;

```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `move`

```
Worker::Worker(u64 cpu_id, std::unique_ptr<FragmentTaskBlockQueue> queue, std::unique_ptr<std::thread> thread)
    : cpu_id_(cpu_id), queue_(std::move...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `multiple`

```
            if (create_statement->create_info_->type_ == DDLType::kIndex) {
                // Create index will generate multiple tasks
             ...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)


## N

### `Non`

```

// Non-static memory methods
TaskScheduler::TaskScheduler(Config *config_ptr) {
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `None`

```
            } else {
                UnrecoverableError("Oops! None select and create idnex statement has multiple fragments.");
            }
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `notifier`

```
    size_t task_n = plan_fragment->GetStartFragments(start_fragments);
    plan_fragment->GetContext()->notifier()->SetTaskN(task_n);
    for (auto *s...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)


## O

### `OnExecute`

```
        task->TryIntoWorkerLoop();
        task->OnExecute();
        if (task->status() != FragmentTaskStatus::kError) {
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `Oops`

```
            } else {
                UnrecoverableError("Oops! None select and create idnex statement has multiple fragments.");
            }
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `odd`

```
    }
    // then add odd cpus
    for (u64 cpu_id = 1; cpu_id < cpu_count; cpu_id += 2) {
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)


## P

### `Pin`

```
        std::unique_ptr<std::thread> worker_thread = std::make_unique<std::thread>(&TaskScheduler::WorkerLoop, this, worker_queue.get(), worker_id);
 ...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `PlanFragment`

```

void TaskScheduler::Schedule(PlanFragment *plan_fragment, const BaseStatement *base_statement) {
    if (!initialized_) {
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `physical_operator`

```
import :default_values;
import :physical_operator_type;
import :physical_operator;
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `physical_operator_type`

```
import :default_values;
import :physical_operator_type;
import :physical_operator;
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `physical_sink`

```
import :physical_operator;
import :physical_sink;

```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `pin`

```
        // Pin the thread to specific cpu
        ThreadUtil::pin(*worker_thread, cpu_id);

```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `plan_fragment`

```
import :query_context;
import :plan_fragment;
import :fragment_context;
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `push_back`

```
    for (u64 cpu_id = 0; cpu_id < cpu_count; cpu_id += 2) {
        cpu_id_vec.push_back(cpu_id);
    }
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)


## Q

### `QuitFromWorkerLoop`

```
                finish = true;
            } else if (fragment_task->QuitFromWorkerLoop()) {
                --worker_workloads_[worker_id];
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `query_context`

```
import :logger;
import :query_context;
import :plan_fragment;
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `queue`

```

Worker::Worker(u64 cpu_id, std::unique_ptr<FragmentTaskBlockQueue> queue, std::unique_ptr<std::thread> thread)
    : cpu_id_(cpu_id), queue_(std::mov...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `queue_`

```
Worker::Worker(u64 cpu_id, std::unique_ptr<FragmentTaskBlockQueue> queue, std::unique_ptr<std::thread> thread)
    : cpu_id_(cpu_id), queue_(std::move...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)


## R

### `RunTask`

```
                FragmentTask *task = plan_fragment->GetContext()->Tasks()[0].get();
                RunTask(task);
                return;
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `resize`

```
    worker_array_.reserve(worker_count_);
    worker_workloads_.resize(worker_count_);

```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `return`

```
    }
    return min_workload_worker_id;
}
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `root`

```

void TaskScheduler::DumpPlanFragment(PlanFragment *root) {
    std::function<void(PlanFragment *)> TraverseFragmentTree = [&](PlanFragment *fragment)...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `running`

```
        for (auto &task : tasks) {
            // set the status to running
            if (!task->TryIntoWorkerLoop()) {
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)


## S

### `START`

```
    };
    LOG_INFO(">>> DUMP START");
    TraverseFragmentTree(root);
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `Schedule`

```
// Non-static memory methods
TaskScheduler::TaskScheduler(Config *config_ptr) {
    Init(config_ptr);
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `ScheduleFragment`

```

void TaskScheduler::ScheduleFragment(PlanFragment *plan_fragment) {
    std::vector<FragmentTask *> task_ptrs;
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `ScheduleTask`

```
            u64 worker_id = FindLeastWorkloadWorker();
            ScheduleTask(task.get(), worker_id);
        }
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `Scheduler`

```
// Non-static memory methods
TaskScheduler::TaskScheduler(Config *config_ptr) {
    Init(config_ptr);
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `SetError`

```
        } else {
            task->fragment_context()->notifier()->SetError(task->fragment_context());
            finish = true;
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `SetLastWorkID`

```
            fragment_task->OnExecute();
            fragment_task->SetLastWorkID(worker_id);
            if (fragment_task->status() == FragmentTaskSt...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `SetTaskN`

```
    size_t task_n = plan_fragment->GetStartFragments(start_fragments);
    plan_fragment->GetContext()->notifier()->SetTaskN(task_n);
    for (auto *s...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `Shutting`

```

    LOG_INFO("Shutting down TaskScheduler...");
    for (const auto &worker : worker_array_) {
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `StartTask`

```
        bool finish = false;
        if (!fragment_ctx->notifier()->StartTask()) {
            error = true;
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `StatementType`

```
    switch (base_statement->Type()) {
        case StatementType::kSelect:
        case StatementType::kExplain:
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `scheduled`

```
            if (!task->TryIntoWorkerLoop()) {
                UnrecoverableError("Task can't be scheduled");
            }
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `scheduler`

```

module infinity_core:task_scheduler.impl;

```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `select`

```
            } else {
                UnrecoverableError("Oops! None select and create idnex statement has multiple fragments.");
            }
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `set`

```
        for (auto &task : tasks) {
            // set the status to running
            if (!task->TryIntoWorkerLoop()) {
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `shut`

```
    }
    LOG_INFO("TaskScheduler is shut down.");
}
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `size`

```
    worker_array_.reserve(worker_count_);
    worker_workloads_.resize(worker_count_);

```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `size_t`

```
    std::vector<PlanFragment *> start_fragments;
    size_t task_n = plan_fragment->GetStartFragments(start_fragments);
    plan_fragment->GetContext(...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `start_fragments`

```

    std::vector<PlanFragment *> start_fragments;
    size_t task_n = plan_fragment->GetStartFragments(start_fragments);
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `statement`

```

import base_statement;
import extra_ddl_info;
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `static`

```

// Non-static memory methods
TaskScheduler::TaskScheduler(Config *config_ptr) {
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `static_cast`

```
        case StatementType::kCreate: {
            const CreateStatement *create_statement = static_cast<const CreateStatement *>(base_statement);
   ...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `status`

```
import :config;
import :status;
import :infinity_exception;
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `sub_fragment`

```
    plan_fragment->GetContext()->notifier()->SetTaskN(task_n);
    for (auto *sub_fragment : start_fragments) {
        auto &tasks = sub_fragment->Ge...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `switch`

```
    bool use_scheduler = false;
    switch (base_statement->Type()) {
        case StatementType::kSelect:
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)


## T

### `Task`

```

Worker::Worker(u64 cpu_id, std::unique_ptr<FragmentTaskBlockQueue> queue, std::unique_ptr<std::thread> thread)
    : cpu_id_(cpu_id), queue_(std::mov...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `TaskScheduler`

```
// Non-static memory methods
TaskScheduler::TaskScheduler(Config *config_ptr) {
    Init(config_ptr);
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `Tasks`

```
        if (!plan_fragment->HasChild()) {
            if (plan_fragment->GetContext()->Tasks().size() == 1) {
                FragmentTask *task = pla...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `ThreadUtil`

```
        // Pin the thread to specific cpu
        ThreadUtil::pin(*worker_thread, cpu_id);

```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `TraverseFragmentTree`

```
void TaskScheduler::DumpPlanFragment(PlanFragment *root) {
    std::function<void(PlanFragment *)> TraverseFragmentTree = [&](PlanFragment *fragment) ...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `TryDequeueBulk`

```
            } else {
                task_queue->TryDequeueBulk(dequeue_output);
            }
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `TryIntoWorkerLoop`

```
            // set the status to running
            if (!task->TryIntoWorkerLoop()) {
                UnrecoverableError("Task can't be scheduled");
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `Type`

```
    bool use_scheduler = false;
    switch (base_statement->Type()) {
        case StatementType::kSelect:
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `task`

```

module infinity_core:task_scheduler.impl;

```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `task_lists`

```
void TaskScheduler::WorkerLoop(FragmentTaskBlockQueue *task_queue, i64 worker_id) {
    std::list<FragmentTask *> task_lists;
    auto iter = task_lis...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `task_n`

```
    std::vector<PlanFragment *> start_fragments;
    size_t task_n = plan_fragment->GetStartFragments(start_fragments);
    plan_fragment->GetContext(...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `task_ptr`

```
void TaskScheduler::ScheduleFragment(PlanFragment *plan_fragment) {
    std::vector<FragmentTask *> task_ptrs;
    auto &tasks = plan_fragment->GetCon...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `task_ptrs`

```
void TaskScheduler::ScheduleFragment(PlanFragment *plan_fragment) {
    std::vector<FragmentTask *> task_ptrs;
    auto &tasks = plan_fragment->GetCon...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `task_queue`

```

void TaskScheduler::WorkerLoop(FragmentTaskBlockQueue *task_queue, i64 worker_id) {
    std::list<FragmentTask *> task_lists;
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `task_scheduler`

```

module infinity_core:task_scheduler.impl;

```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `tasks`

```
            if (create_statement->create_info_->type_ == DDLType::kIndex) {
                // Create index will generate multiple tasks
             ...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `terminate_task`

```
    initialized_ = false;
    std::unique_ptr<FragmentTask> terminate_task = std::make_unique<FragmentTask>(true);

```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `then`

```
    }
    // then add odd cpus
    for (u64 cpu_id = 1; cpu_id < cpu_count; cpu_id += 2) {
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `thread`

```
import :infinity_exception;
import :threadutil;
import :fragment_task;
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `thread_`

```
Worker::Worker(u64 cpu_id, std::unique_ptr<FragmentTaskBlockQueue> queue, std::unique_ptr<std::thread> thread)
    : cpu_id_(cpu_id), queue_(std::move...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `threadutil`

```
import :infinity_exception;
import :threadutil;
import :fragment_task;
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `true`

```

    initialized_ = true;
}
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `type`

```
import :default_values;
import :physical_operator_type;
import :physical_operator;
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `type_`

```
            const CreateStatement *create_statement = static_cast<const CreateStatement *>(base_statement);
            if (create_statement->create_i...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)


## U

### `UnInit`

```

void TaskScheduler::UnInit() {
    initialized_ = false;
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (worker_array_.empty()) {
        UnrecoverableError("No cpu is used in scheduler");
    }
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `u64`

```

Worker::Worker(u64 cpu_id, std::unique_ptr<FragmentTaskBlockQueue> queue, std::unique_ptr<std::thread> thread)
    : cpu_id_(cpu_id), queue_(std::mov...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `unique_ptr`

```

Worker::Worker(u64 cpu_id, std::unique_ptr<FragmentTaskBlockQueue> queue, std::unique_ptr<std::thread> thread)
    : cpu_id_(cpu_id), queue_(std::mov...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `use_scheduler`

```
    // DumpPlanFragment(plan_fragment);
    bool use_scheduler = false;
    switch (base_statement->Type()) {
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `used`

```
    if (worker_array_.empty()) {
        UnrecoverableError("No cpu is used in scheduler");
    }
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `vector`

```

    std::vector<u64> cpu_id_vec;
    cpu_id_vec.reserve(cpu_count);
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `void`

```

void TaskScheduler::Init(Config *config_ptr) {
    const u64 cpu_count = std::thread::hardware_concurrency();
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `Worker`

```

Worker::Worker(u64 cpu_id, std::unique_ptr<FragmentTaskBlockQueue> queue, std::unique_ptr<std::thread> thread)
    : cpu_id_(cpu_id), queue_(std::mov...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `WorkerLoop`

```
        std::unique_ptr<FragmentTaskBlockQueue> worker_queue = std::make_unique<FragmentTaskBlockQueue>("TaskScheduler");
        std::unique_ptr<std:...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `while`

```
        }
    } while (!finish);
    task->fragment_context()->notifier()->FinishTask();
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `will`

```
            if (create_statement->create_info_->type_ == DDLType::kIndex) {
                // Create index will generate multiple tasks
             ...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `worker`

```
    const u64 config_cpu_limit = config_ptr->CPULimit();
    worker_count_ = std::min(cpu_count, config_cpu_limit);
    worker_array_.reserve(worker_c...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `worker_array_`

```
    worker_count_ = std::min(cpu_count, config_cpu_limit);
    worker_array_.reserve(worker_count_);
    worker_workloads_.resize(worker_count_);
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `worker_count_`

```
    const u64 config_cpu_limit = config_ptr->CPULimit();
    worker_count_ = std::min(cpu_count, config_cpu_limit);
    worker_array_.reserve(worker_c...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `worker_id`

```

    for (u64 worker_id = 0; worker_id < worker_count_; ++worker_id) {
        const u64 cpu_id = cpu_id_vec[worker_id];
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `worker_queue`

```
        const u64 cpu_id = cpu_id_vec[worker_id];
        std::unique_ptr<FragmentTaskBlockQueue> worker_queue = std::make_unique<FragmentTaskBlockQue...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `worker_thread`

```
        std::unique_ptr<FragmentTaskBlockQueue> worker_queue = std::make_unique<FragmentTaskBlockQueue>("TaskScheduler");
        std::unique_ptr<std:...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `worker_workloads_`

```
    worker_array_.reserve(worker_count_);
    worker_workloads_.resize(worker_count_);

```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](task_scheduler_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
