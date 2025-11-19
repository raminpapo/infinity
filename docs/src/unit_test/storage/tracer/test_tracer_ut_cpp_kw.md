# Keywords Index: test_tracer_ut.cpp

**Source:** `src/unit_test/storage/tracer/test_tracer_ut.cpp`
**Total Keywords:** 239

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `Append`

```

    void AppendMemIndex(const std::string &index_name, size_t row_cnt, size_t mem_used);

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `AppendMemIndex`

```

    void AppendMemIndex(const std::string &index_name, size_t row_cnt, size_t mem_used);

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `auto`

```
    std::vector<std::shared_ptr<MemIndexDetail>> ret;
    for (auto &iter : memindexes_) {
        std::shared_ptr<MemIndexDetail> detail = std::make_...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `BaseTest`

```

class MemIndexTracerTest : public BaseTest {};

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `BlockingQueue`

```

    BlockingQueue<std::shared_ptr<DumpMemIndexTask>> task_queue_{"TestMemIndexTracer"};
    std::thread dump_thread_;
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `base_memindex`

```

import :base_memindex;
import :mem_index;
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :ut.crash_handler;
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `been`

```
    std::this_thread::sleep_for(std::chrono::seconds(1));
    // Check idx2 has been dumpped.
    std::vector<std::shared_ptr<MemIndexDetail>> details...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `begin`

```
    }
    std::sort(ret.begin(), ret.end(), [](const std::shared_ptr<MemIndexDetail> &lhs, const std::shared_ptr<MemIndexDetail> &rhs) {
        retur...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `bg_task`

```
import :memindex_tracer;
import :bg_task;
import :blocking_queue;
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `blocking_queue`

```
import :bg_task;
import :blocking_queue;
import third_party;
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `break`

```
        if (task.get() == nullptr) {
            break;
        }
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `Check`

```
    std::this_thread::sleep_for(std::chrono::seconds(1));
    // Check idx2 has been dumpped.
    std::vector<std::shared_ptr<MemIndexDetail>> details...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `CrashHandlerGuard`

```
    // Install signal handlers for crash debugging
    infinity::CrashHandlerGuard crash_guard(__FUNCTION__);
    fprintf(stderr, "Starting MemIndexTr...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `cases`

```
TEST_F(MemIndexTracerTest, test1) {
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    infinity::InfinityContext::instanc...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `catalog`

```
public:
    TestMemIndexTracer(size_t index_memory_limit, TestCatalog &catalog) : MemIndexTracer(index_memory_limit), catalog_(catalog) {
        dump...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `catalog_`

```
public:
    TestMemIndexTracer(size_t index_memory_limit, TestCatalog &catalog) : MemIndexTracer(index_memory_limit), catalog_(catalog) {
        dump...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `chrono`

```

    std::this_thread::sleep_for(std::chrono::seconds(1));
    // Check idx2 has been dumpped.
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `class`

```

class TestMemIndexTracer;

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `clear`

```

    void reset() { memindexes_.clear(); }

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `compilation_config`

```

import compilation_config;

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `config`

```

import compilation_config;

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `config_path`

```
    RemoveDbDirs();
    std::shared_ptr<std::string> config_path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_buffer_...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `const`

```

    std::shared_ptr<MemIndex> GetMemIndex(const std::string &index_name);

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `crash`

```
import :ut.base_test;
import :ut.crash_handler;

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `crash_guard`

```
    // Install signal handlers for crash debugging
    infinity::CrashHandlerGuard crash_guard(__FUNCTION__);
    fprintf(stderr, "Starting MemIndexTr...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `crash_handler`

```
import :ut.base_test;
import :ut.crash_handler;

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)


## D

### `DequeueReturn`

```
    while (true) {
        auto task = task_queue_.DequeueReturn();
        if (task.get() == nullptr) {
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `Destroy`

```
TEST_F(MemIndexTracerTest, test1) {
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    infinity::InfinityContext::instanc...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `DummyIndexInMem`

```
        std::shared_ptr<MemIndexDetail> detail = std::make_shared<MemIndexDetail>();
        std::shared_ptr<DummyIndexInMem> memindex = iter.second->...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `Dump`

```

    void DumpMemIndex(const std::string &index_name);

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `DumpDone`

```
    catalog_.DumpMemIndex(task->index_name_);
    this->DumpDone(mem_index);
}
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `DumpMemIndex`

```

    void DumpMemIndex(const std::string &index_name);

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `DumpMemIndexTask`

```

    void TriggerDump(std::shared_ptr<DumpMemIndexTask> task) override {
        LOG_INFO(fmt::format("Submit dump task: {}", task->ToString()));
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `DumpRoutine`

```
    TestMemIndexTracer(size_t index_memory_limit, TestCatalog &catalog) : MemIndexTracer(index_memory_limit), catalog_(catalog) {
        dump_thread_...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `db1`

```
            mem_index = std::make_shared<MemIndex>();
            mem_index->SetDummyIndex(std::make_shared<DummyIndexInMem>("db1", "tbl1", index_name...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `db_name_`

```
        detail->table_name_ = memindex->table_name_;
        detail->db_name_ = memindex->db_name_;
        detail->mem_used_ = memindex->mem_used_;
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `debugging`

```
TEST_F(MemIndexTracerTest, test2) {
    // Install signal handlers for crash debugging
    infinity::CrashHandlerGuard crash_guard(__FUNCTION__);
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `detail`

```
    for (auto &iter : memindexes_) {
        std::shared_ptr<MemIndexDetail> detail = std::make_shared<MemIndexDetail>();
        std::shared_ptr<Dumm...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `details`

```
    // Check idx2 has been dumpped.
    std::vector<std::shared_ptr<MemIndexDetail>> details = catalog.GetMemIndexes();
    EXPECT_EQ(details.size(), ...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `detection`

```
    infinity::CrashHandlerGuard crash_guard(__FUNCTION__);
    fprintf(stderr, "Starting MemIndexTracerTest.test2 with crash detection enabled\n");

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `dirty`

```
TEST_F(MemIndexTracerTest, test1) {
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    infinity::InfinityContext::instanc...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `dump`

```
    TestMemIndexTracer(size_t index_memory_limit, TestCatalog &catalog) : MemIndexTracer(index_memory_limit), catalog_(catalog) {
        dump_thread_...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `dump_thread_`

```
    TestMemIndexTracer(size_t index_memory_limit, TestCatalog &catalog) : MemIndexTracer(index_memory_limit), catalog_(catalog) {
        dump_thread_...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `dumpped`

```
    std::this_thread::sleep_for(std::chrono::seconds(1));
    // Check idx2 has been dumpped.
    std::vector<std::shared_ptr<MemIndexDetail>> details...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
    std::vector<std::shared_ptr<MemIndexDetail>> details = catalog.GetMemIndexes();
    EXPECT_EQ(details.size(), 2);
    for (const auto &detail : de...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `EXPECT_NE`

```
    for (const auto &detail : details) {
        EXPECT_NE(detail->index_name_, "idx2");
    }
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `Earlier`

```
TEST_F(MemIndexTracerTest, test1) {
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    infinity::InfinityContext::instanc...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `Enqueue`

```
    ~TestMemIndexTracer() override {
        task_queue_.Enqueue(nullptr);
        dump_thread_.join();
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `else`

```
            mem_index = iter->second;
        } else {
            mem_index = std::make_shared<MemIndex>();
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `emplace`

```
            mem_index->SetDummyIndex(std::make_shared<DummyIndexInMem>("db1", "tbl1", index_name, 0, tracer_));
            memindexes_.emplace(index_...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `emplace_back`

```
        for (int i = 0; i < thread_n; ++i) {
            threads.emplace_back(test_f, i);
        }
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `enabled`

```
    infinity::CrashHandlerGuard crash_guard(__FUNCTION__);
    fprintf(stderr, "Starting MemIndexTracerTest.test2 with crash detection enabled\n");

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `end`

```

    void AppendMemIndex(const std::string &index_name, size_t row_cnt, size_t mem_used);

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `erase`

```
            memindex = std::move(iter->second);
            memindexes_.erase(iter);
        }
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `find`

```
    std::lock_guard lck(mtx_);
    auto iter = memindexes_.find(index_name);
    if (iter != memindexes_.end()) {
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `first`

```
TEST_F(MemIndexTracerTest, test1) {
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    infinity::InfinityContext::instanc...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `fmt`

```
    void TriggerDump(std::shared_ptr<DumpMemIndexTask> task) override {
        LOG_INFO(fmt::format("Submit dump task: {}", task->ToString()));
     ...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `format`

```
    void TriggerDump(std::shared_ptr<DumpMemIndexTask> task) override {
        LOG_INFO(fmt::format("Submit dump task: {}", task->ToString()));
     ...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `fprintf`

```
    infinity::CrashHandlerGuard crash_guard(__FUNCTION__);
    fprintf(stderr, "Starting MemIndexTracerTest.test2 with crash detection enabled\n");

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)


## G

### `GetAllMemIndexes`

```

    std::vector<std::shared_ptr<MemIndexDetail>> GetAllMemIndexes(NewTxn *new_txn) override { return catalog_.GetMemIndexes(); }

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `GetDummyIndex`

```
        std::shared_ptr<MemIndexDetail> detail = std::make_shared<MemIndexDetail>();
        std::shared_ptr<DummyIndexInMem> memindex = iter.second->...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `GetMemIndex`

```
public:
    std::vector<std::shared_ptr<MemIndexDetail>> GetMemIndexes();

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `GetMemIndexes`

```
public:
    std::vector<std::shared_ptr<MemIndexDetail>> GetMemIndexes();

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `get`

```
        auto task = task_queue_.DequeueReturn();
        if (task.get() == nullptr) {
            break;
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)


## H

### `HandleDump`

```

    void HandleDump(std::shared_ptr<DumpMemIndexTask> task);

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `handlers`

```
TEST_F(MemIndexTracerTest, test2) {
    // Install signal handlers for crash debugging
    infinity::CrashHandlerGuard crash_guard(__FUNCTION__);
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `has`

```
    //    RemoveDbDirs();
    infinity::InfinityContext::instance().InitPhase1(config_path);
    infinity::InfinityContext::instance().InitPhase2();
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `InfinityContext`

```
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    infinity::InfinityContext::instance().UnInit();
    RemoveDbDirs();
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `InitPhase1`

```
    //    RemoveDbDirs();
    infinity::InfinityContext::instance().InitPhase1(config_path);
    infinity::InfinityContext::instance().InitPhase2();
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `InitPhase2`

```
    infinity::InfinityContext::instance().InitPhase1(config_path);
    infinity::InfinityContext::instance().InitPhase2();

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `Install`

```
TEST_F(MemIndexTracerTest, test2) {
    // Install signal handlers for crash debugging
    infinity::CrashHandlerGuard crash_guard(__FUNCTION__);
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `idx`

```

    catalog.AppendMemIndex("idx1", 10, 10);
    catalog.AppendMemIndex("idx2", 30, 30);
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `idx1`

```

    catalog.AppendMemIndex("idx1", 10, 10);
    catalog.AppendMemIndex("idx2", 30, 30);
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `idx2`

```
    catalog.AppendMemIndex("idx1", 10, 10);
    catalog.AppendMemIndex("idx2", 30, 30);
    catalog.AppendMemIndex("idx3", 20, 20);
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `idx3`

```
    catalog.AppendMemIndex("idx2", 30, 30);
    catalog.AppendMemIndex("idx3", 20, 20);

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `idx_i`

```
            for (int i = 0; i < iterate_n; ++i) {
                int idx_i = rand() % index_n;
                std::string idx_name = "idx" + std::to...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `idx_name`

```
                int idx_i = rand() % index_n;
                std::string idx_name = "idx" + std::to_string(idx_i);
                size_t mem = rand(...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :ut.crash_handler;
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `index_memory_limit`

```
public:
    TestMemIndexTracer(size_t index_memory_limit, TestCatalog &catalog) : MemIndexTracer(index_memory_limit), catalog_(catalog) {
        dump...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `index_n`

```

    std::shared_ptr<MemIndex> GetMemIndex(const std::string &index_name);

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `index_name`

```

    std::shared_ptr<MemIndex> GetMemIndex(const std::string &index_name);

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `index_name_`

```
        std::shared_ptr<DummyIndexInMem> memindex = iter.second->GetDummyIndex();
        detail->index_name_ = memindex->index_name_;
        detail-...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.test_tracer;

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `infinity_context`

```
import :new_txn;
import :infinity_context;

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.test_tracer;

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `instance`

```
TEST_F(MemIndexTracerTest, test1) {
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    infinity::InfinityContext::instanc...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `int`

```
    infinity::CrashHandlerGuard crash_guard(__FUNCTION__);
    fprintf(stderr, "Starting MemIndexTracerTest.test2 with crash detection enabled\n");

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `iter`

```
    std::vector<std::shared_ptr<MemIndexDetail>> ret;
    for (auto &iter : memindexes_) {
        std::shared_ptr<MemIndexDetail> detail = std::make_...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `iterate_n`

```
        int max_append_mem = 10;
        int iterate_n = 1000;

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)


## J

### `join`

```
        task_queue_.Enqueue(nullptr);
        dump_thread_.join();
        catalog_.reset();
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `LOG_INFO`

```
    void TriggerDump(std::shared_ptr<DumpMemIndexTask> task) override {
        LOG_INFO(fmt::format("Submit dump task: {}", task->ToString()));
     ...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `lck`

```
std::shared_ptr<MemIndex> TestCatalog::GetMemIndex(const std::string &index_name) {
    std::lock_guard lck(mtx_);
    auto iter = memindexes_.find(in...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `leave`

```
TEST_F(MemIndexTracerTest, test1) {
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    infinity::InfinityContext::instanc...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `lhs`

```
    }
    std::sort(ret.begin(), ret.end(), [](const std::shared_ptr<MemIndexDetail> &lhs, const std::shared_ptr<MemIndexDetail> &rhs) {
        retur...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `lock`

```
import :bg_task;
import :blocking_queue;
import third_party;
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `lock_guard`

```
std::shared_ptr<MemIndex> TestCatalog::GetMemIndex(const std::string &index_name) {
    std::lock_guard lck(mtx_);
    auto iter = memindexes_.find(in...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `logger`

```
import third_party;
import :logger;
import :new_txn;
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)


## M

### `MemIndex`

```

class TestMemIndexTracer;

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `MemIndexDetail`

```
public:
    std::vector<std::shared_ptr<MemIndexDetail>> GetMemIndexes();

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `MemIndexTracer`

```

class TestMemIndexTracer;

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `MemIndexTracerTest`

```

class MemIndexTracerTest : public BaseTest {};

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `make_shared`

```
    for (auto &iter : memindexes_) {
        std::shared_ptr<MemIndexDetail> detail = std::make_shared<MemIndexDetail>();
        std::shared_ptr<Dumm...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `max_append_mem`

```
        int index_n = 10;
        int max_append_mem = 10;
        int iterate_n = 1000;
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `mem`

```

import :base_memindex;
import :mem_index;
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `mem_index`

```
import :base_memindex;
import :mem_index;
import :memindex_tracer;
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `mem_used`

```

    void AppendMemIndex(const std::string &index_name, size_t row_cnt, size_t mem_used);

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `mem_used_`

```
        detail->db_name_ = memindex->db_name_;
        detail->mem_used_ = memindex->mem_used_;
        detail->row_count_ = memindex->row_cnt_;
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `memindex`

```

import :base_memindex;
import :mem_index;
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `memindex_tracer`

```
import :mem_index;
import :memindex_tracer;
import :bg_task;
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `memindexes_`

```

    void reset() { memindexes_.clear(); }

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `memory_limit`

```
public:
    TestMemIndexTracer(size_t index_memory_limit, TestCatalog &catalog) : MemIndexTracer(index_memory_limit), catalog_(catalog) {
        dump...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `move`

```
        if (auto iter = memindexes_.find(index_name); iter != memindexes_.end()) {
            memindex = std::move(iter->second);
            meminde...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `mtx_`

```

    std::mutex mtx_;
    std::unordered_map<std::string, std::shared_ptr<MemIndex>> memindexes_;
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `mutex`

```

    std::mutex mtx_;
    std::unordered_map<std::string, std::shared_ptr<MemIndex>> memindexes_;
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)


## N

### `NewTxn`

```

    std::vector<std::shared_ptr<MemIndexDetail>> GetAllMemIndexes(NewTxn *new_txn) override { return catalog_.GetMemIndexes(); }

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `new_txn`

```
import :logger;
import :new_txn;
import :infinity_context;
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `nullptr`

```
    }
    return nullptr;
}
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `override`

```

    ~TestMemIndexTracer() override {
        task_queue_.Enqueue(nullptr);
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `private`

```

private:
    TestMemIndexTracer *tracer_;
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `public`

```
class TestCatalog {
public:
    void SetTracer(TestMemIndexTracer *tracer) { tracer_ = tracer; }
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `push_back`

```
        detail->row_count_ = memindex->row_cnt_;
        ret.push_back(detail);
    }
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)


## R

### `RemoveDbDirs`

```
    infinity::InfinityContext::instance().UnInit();
    RemoveDbDirs();
    std::shared_ptr<std::string> config_path = std::make_shared<std::string>(s...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `rand`

```
            for (int i = 0; i < iterate_n; ++i) {
                int idx_i = rand() % index_n;
                std::string idx_name = "idx" + std::to...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `reset`

```

    void reset() { memindexes_.clear(); }

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `ret`

```
    std::unique_lock<std::mutex> lock(mtx_);
    std::vector<std::shared_ptr<MemIndexDetail>> ret;
    for (auto &iter : memindexes_) {
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `return`

```
    std::sort(ret.begin(), ret.end(), [](const std::shared_ptr<MemIndexDetail> &lhs, const std::shared_ptr<MemIndexDetail> &rhs) {
        return lhs-...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `rhs`

```
    }
    std::sort(ret.begin(), ret.end(), [](const std::shared_ptr<MemIndexDetail> &lhs, const std::shared_ptr<MemIndexDetail> &rhs) {
        retur...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `row_cnt`

```

    void AppendMemIndex(const std::string &index_name, size_t row_cnt, size_t mem_used);

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `row_cnt_`

```
        detail->mem_used_ = memindex->mem_used_;
        detail->row_count_ = memindex->row_cnt_;
        ret.push_back(detail);
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `row_count_`

```
        detail->mem_used_ = memindex->mem_used_;
        detail->row_count_ = memindex->row_cnt_;
        ret.push_back(detail);
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `SetDummyIndex`

```
            mem_index = std::make_shared<MemIndex>();
            mem_index->SetDummyIndex(std::make_shared<DummyIndexInMem>("db1", "tbl1", index_name...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `SetTracer`

```
public:
    void SetTracer(TestMemIndexTracer *tracer) { tracer_ = tracer; }

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `Starting`

```
    infinity::CrashHandlerGuard crash_guard(__FUNCTION__);
    fprintf(stderr, "Starting MemIndexTracerTest.test2 with crash detection enabled\n");

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `Submit`

```
    void TriggerDump(std::shared_ptr<DumpMemIndexTask> task) override {
        LOG_INFO(fmt::format("Submit dump task: {}", task->ToString()));
     ...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `second`

```
        std::shared_ptr<MemIndexDetail> detail = std::make_shared<MemIndexDetail>();
        std::shared_ptr<DummyIndexInMem> memindex = iter.second->...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `seconds`

```

    std::this_thread::sleep_for(std::chrono::seconds(1));
    // Check idx2 has been dumpped.
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `shared_ptr`

```
public:
    std::vector<std::shared_ptr<MemIndexDetail>> GetMemIndexes();

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `signal`

```
TEST_F(MemIndexTracerTest, test2) {
    // Install signal handlers for crash debugging
    infinity::CrashHandlerGuard crash_guard(__FUNCTION__);
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `size`

```

    void AppendMemIndex(const std::string &index_name, size_t row_cnt, size_t mem_used);

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `size_t`

```

    void AppendMemIndex(const std::string &index_name, size_t row_cnt, size_t mem_used);

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `sleep_for`

```

    std::this_thread::sleep_for(std::chrono::seconds(1));
    // Check idx2 has been dumpped.
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `sort`

```
    }
    std::sort(ret.begin(), ret.end(), [](const std::shared_ptr<MemIndexDetail> &lhs, const std::shared_ptr<MemIndexDetail> &rhs) {
        retur...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `std`

```
public:
    std::vector<std::shared_ptr<MemIndexDetail>> GetMemIndexes();

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `stderr`

```
    infinity::CrashHandlerGuard crash_guard(__FUNCTION__);
    fprintf(stderr, "Starting MemIndexTracerTest.test2 with crash detection enabled\n");

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `string`

```

    std::shared_ptr<MemIndex> GetMemIndex(const std::string &index_name);

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(MemIndexTracerTest, test1) {
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `Test`

```

class TestMemIndexTracer;

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `TestCatalog`

```

class TestCatalog {
public:
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `TestMemIndexTracer`

```

class TestMemIndexTracer;

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `ToString`

```
    void TriggerDump(std::shared_ptr<DumpMemIndexTask> task) override {
        LOG_INFO(fmt::format("Submit dump task: {}", task->ToString()));
     ...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `TriggerDump`

```

    void TriggerDump(std::shared_ptr<DumpMemIndexTask> task) override {
        LOG_INFO(fmt::format("Submit dump task: {}", task->ToString()));
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `table_name_`

```
        detail->index_name_ = memindex->index_name_;
        detail->table_name_ = memindex->table_name_;
        detail->db_name_ = memindex->db_name...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `task`

```
import :memindex_tracer;
import :bg_task;
import :blocking_queue;
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `task_queue_`

```
    ~TestMemIndexTracer() override {
        task_queue_.Enqueue(nullptr);
        dump_thread_.join();
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `tbl1`

```
            mem_index = std::make_shared<MemIndex>();
            mem_index->SetDummyIndex(std::make_shared<DummyIndexInMem>("db1", "tbl1", index_name...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `test1`

```

TEST_F(MemIndexTracerTest, test1) {
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `test2`

```

TEST_F(MemIndexTracerTest, test2) {
    // Install signal handlers for crash debugging
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `test_buffer_obj`

```
    RemoveDbDirs();
    std::shared_ptr<std::string> config_path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_buffer_...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `test_data_path`

```
    RemoveDbDirs();
    std::shared_ptr<std::string> config_path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_buffer_...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `test_f`

```

        auto test_f = [&](int id) {
            for (int i = 0; i < iterate_n; ++i) {
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `test_tracer`

```

module infinity_core:ut.test_tracer;

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `third_party`

```
import :blocking_queue;
import third_party;
import :logger;
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `this_thread`

```

    std::this_thread::sleep_for(std::chrono::seconds(1));
    // Check idx2 has been dumpped.
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `thread`

```
    TestMemIndexTracer(size_t index_memory_limit, TestCatalog &catalog) : MemIndexTracer(index_memory_limit), catalog_(catalog) {
        dump_thread_...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `thread_n`

```
    auto Test = []() {
        int thread_n = 2;
        size_t memory_limit = 50;
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `threads`

```
        };
        std::vector<std::thread> threads;
        for (int i = 0; i < thread_n; ++i) {
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `to_string`

```
                int idx_i = rand() % index_n;
                std::string idx_name = "idx" + std::to_string(idx_i);
                size_t mem = rand(...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `toml`

```
    RemoveDbDirs();
    std::shared_ptr<std::string> config_path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_buffer_...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `tracer`

```

module infinity_core:ut.test_tracer;

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `tracer_`

```
public:
    void SetTracer(TestMemIndexTracer *tracer) { tracer_ = tracer; }

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `true`

```
void TestMemIndexTracer::DumpRoutine() {
    while (true) {
        auto task = task_queue_.DequeueReturn();
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)


## U

### `UnInit`

```
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    infinity::InfinityContext::instance().UnInit();
    RemoveDbDirs();
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `unique_lock`

```
std::vector<std::shared_ptr<MemIndexDetail>> TestCatalog::GetMemIndexes() {
    std::unique_lock<std::mutex> lock(mtx_);
    std::vector<std::shared_p...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `unordered_map`

```
    std::mutex mtx_;
    std::unordered_map<std::string, std::shared_ptr<MemIndex>> memindexes_;
};
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `vector`

```
public:
    std::vector<std::shared_ptr<MemIndexDetail>> GetMemIndexes();

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `void`

```
public:
    void SetTracer(TestMemIndexTracer *tracer) { tracer_ = tracer; }

```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `while`

```
void TestMemIndexTracer::DumpRoutine() {
    while (true) {
        auto task = task_queue_.DequeueReturn();
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_tracer_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
