# Keywords Index: memindex_tracer_impl.cpp

**Source:** `src/storage/tracer/memindex_tracer_impl.cpp`
**Total Keywords:** 221

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `all`

```
    std::shared_ptr<NewTxn> new_txn_shared =
        new_txn_mgr->BeginTxnShared(std::make_unique<std::string>("Get all mem indexes"), TransactionType...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `already`

```
            std::lock_guard lck(mtx_);
            // Skip index that is already in proposed dump
            if (proposed_dump_.find(mem_index_detail...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `auto`

```
    size_t cur_index_memory = 0;
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    std::shared_ptr<NewTxn> new_txn...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `BGMemIndexTracer`

```

BGMemIndexTracer::BGMemIndexTracer(size_t index_memory_limit, NewTxnManager *txn_mgr) : MemIndexTracer(index_memory_limit), txn_mgr_(txn_mgr) {
#ifde...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `BaseMemIndex`

```
        auto &mem_index_id = mem_index_ids[i];
        const BaseMemIndex *base_mem_index = mem_index->GetBaseMemIndex();
        detail->mem_index_ =...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `BeginTxnShared`

```
    std::shared_ptr<NewTxn> new_txn_shared =
        new_txn_mgr->BeginTxnShared(std::make_unique<std::string>("Init mem index tracer"), TransactionTy...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `base_mem_index`

```
        auto &mem_index_id = mem_index_ids[i];
        const BaseMemIndex *base_mem_index = mem_index->GetBaseMemIndex();
        detail->mem_index_ =...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `base_memindex`

```
import :memindex_tracer;
import :base_memindex;
import :emvb_index_in_mem;
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `begin`

```
                                                            mem_index_detail->segment_id_,
                                                           ...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `begin_row_id_`

```
                                                            mem_index_detail->segment_id_,
                                                           ...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `bg_task`

```
import :emvb_index_in_mem;
import :bg_task;
import :infinity_context;
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `bool`

```

bool MemIndexTracer::TryTriggerDump() {
    std::vector<std::shared_ptr<DumpMemIndexTask>> dump_tasks = MakeDumpTask();
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `break`

```
        if (!mem_index_detail->is_emvb_index_) {
            break;
        }
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `CommitTxn`

```
    }
    Status status = new_txn_mgr->CommitTxn(new_txn_shared.get());
    if (!status.ok()) {
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `clear`

```
    }
    dump_tasks.clear();
    return true;
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `const`

```
        auto &mem_index_id = mem_index_ids[i];
        const BaseMemIndex *base_mem_index = mem_index->GetBaseMemIndex();
        detail->mem_index_ =...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `continue`

```
        if (mem_index_detail->is_emvb_index_) {
            continue;
        }
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `cur_index_memory`

```
void MemIndexTracer::InitMemUsed() {
    size_t cur_index_memory = 0;
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager()...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `cur_index_memory_`

```
    std::lock_guard lck(mtx_);
    cur_index_memory_ = cur_index_memory;
}
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)


## D

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::DecrObjectCount("BGMemIndexTracer");
#endif
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `DecreaseMemUsed`

```

void MemIndexTracer::DecreaseMemUsed(size_t mem_dec) {
    std::lock_guard lck(mtx_);
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `Dump`

```

bool MemIndexTracer::TryTriggerDump() {
    std::vector<std::shared_ptr<DumpMemIndexTask>> dump_tasks = MakeDumpTask();
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `DumpDone`

```

void MemIndexTracer::DumpDone(std::shared_ptr<MemIndex> mem_index) {
    std::lock_guard lck(mtx_);
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `DumpMemIndexTask`

```
bool MemIndexTracer::TryTriggerDump() {
    std::vector<std::shared_ptr<DumpMemIndexTask>> dump_tasks = MakeDumpTask();
    if (dump_tasks.empty()) {
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `db_name_`

```

        auto dump_task = std::make_shared<DumpMemIndexTask>(mem_index_detail->db_name_,
                                                            m...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `defer_op`

```
import :status;
import :defer_op;

```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `descending`

```
    // Sort the mem indexes.
    // EMVB indexes will be sorted to the front of the list. Non-EMVB indexes will be sorted by mem_used_ in descending o...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `detail`

```
        new_txn_mgr->BeginTxnShared(std::make_unique<std::string>("Init mem index tracer"), TransactionType::kRead);
    std::vector<std::shared_ptr<M...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `dump`

```
import :txn_state;
import :dump_index_process;
import :storage;
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `dump_index_process`

```
import :txn_state;
import :dump_index_process;
import :storage;
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `dump_index_processor`

```
void BGMemIndexTracer::TriggerDump(std::shared_ptr<DumpMemIndexTask> dump_task) {
    auto *dump_index_processor = InfinityContext::instance().storage...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `dump_size`

```
    }
    size_t dump_size = iter->second;
    proposed_dump_.erase(iter);
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `dump_task`

```
bool MemIndexTracer::TryTriggerDump() {
    std::vector<std::shared_ptr<DumpMemIndexTask>> dump_tasks = MakeDumpTask();
    if (dump_tasks.empty()) {
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `dump_tasks`

```
bool MemIndexTracer::TryTriggerDump() {
    std::vector<std::shared_ptr<DumpMemIndexTask>> dump_tasks = MakeDumpTask();
    if (dump_tasks.empty()) {
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)


## E

### `EMVB`

```
    std::vector<std::shared_ptr<MemIndexDetail>> mem_index_details = GetAllMemIndexes(new_txn_shared.get());
    // Generate dump task for all EMVB in...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `else`

```
        cur_index_memory_ -= mem_dec;
    } else {
        LOG_ERROR(fmt::format("DecreaseMemUsed mem_dec {} is larger than cur_index_memory_ {}", mem...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `empty`

```
    std::vector<std::shared_ptr<DumpMemIndexTask>> dump_tasks = MakeDumpTask();
    if (dump_tasks.empty()) {
        return false;
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `emvb_index_in_mem`

```
import :base_memindex;
import :emvb_index_in_mem;
import :bg_task;
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `end`

```
    auto iter = proposed_dump_.find(mem_index);
    if (iter == proposed_dump_.end()) {
        return;
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `endif`

```
    GlobalResourceUsage::IncrObjectCount("BGMemIndexTracer");
#endif
}
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `erase`

```
    size_t dump_size = iter->second;
    proposed_dump_.erase(iter);
    if (proposed_dump_size_ >= dump_size) {
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)


## F

### `false`

```
    if (dump_tasks.empty()) {
        return false;
    }
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `find`

```
    std::lock_guard lck(mtx_);
    auto iter = proposed_dump_.find(mem_index);
    if (iter == proposed_dump_.end()) {
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `fmt`

```
    std::lock_guard lck(mtx_);
    LOG_TRACE(fmt::format("DecreaseMemUsed mem_dec {}, cur_index_memory_ {}", mem_dec, cur_index_memory_));
    if (cur...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `format`

```
    std::lock_guard lck(mtx_);
    LOG_TRACE(fmt::format("DecreaseMemUsed mem_dec {}, cur_index_memory_ {}", mem_dec, cur_index_memory_));
    if (cur...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `front`

```
    // Sort the mem indexes.
    // EMVB indexes will be sorted to the front of the list. Non-EMVB indexes will be sorted by mem_used_ in descending o...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)


## G

### `Generate`

```
    std::vector<std::shared_ptr<MemIndexDetail>> mem_index_details = GetAllMemIndexes(new_txn_shared.get());
    // Generate dump task for all EMVB in...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `Get`

```
        new_txn_mgr->BeginTxnShared(std::make_unique<std::string>("Init mem index tracer"), TransactionType::kRead);
    std::vector<std::shared_ptr<M...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `GetAllMemIndexes`

```
        new_txn_mgr->BeginTxnShared(std::make_unique<std::string>("Init mem index tracer"), TransactionType::kRead);
    std::vector<std::shared_ptr<M...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `GetBaseMemIndex`

```
        auto &mem_index_id = mem_index_ids[i];
        const BaseMemIndex *base_mem_index = mem_index->GetBaseMemIndex();
        detail->mem_index_ =...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `GetBeginRowID`

```
        detail->segment_id_ = mem_index_id.segment_id_;
        detail->begin_row_id_ = mem_index->GetBeginRowID();
        if (!detail->is_emvb_index...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `GetInfo`

```
        if (!detail->is_emvb_index_) {
            MemIndexTracerInfo info = base_mem_index->GetInfo();
            detail->mem_used_ = info.mem_used_...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("BGMemIndexTracer");
#endif
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `get`

```
        new_txn_mgr->BeginTxnShared(std::make_unique<std::string>("Init mem index tracer"), TransactionType::kRead);
    std::vector<std::shared_ptr<M...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `global_resource_usage`

```
import row_id;
import global_resource_usage;

```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)


## I

### `INFINITY_DEBUG`

```
BGMemIndexTracer::BGMemIndexTracer(size_t index_memory_limit, NewTxnManager *txn_mgr) : MemIndexTracer(index_memory_limit), txn_mgr_(txn_mgr) {
#ifdef...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("BGMemIndexTracer");
#endif
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `InfinityContext`

```
    size_t cur_index_memory = 0;
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    std::shared_ptr<NewTxn> new_txn...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `Init`

```

void MemIndexTracer::InitMemUsed() {
    size_t cur_index_memory = 0;
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `InitMemUsed`

```

void MemIndexTracer::InitMemUsed() {
    size_t cur_index_memory = 0;
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `ifdef`

```
BGMemIndexTracer::BGMemIndexTracer(size_t index_memory_limit, NewTxnManager *txn_mgr) : MemIndexTracer(index_memory_limit), txn_mgr_(txn_mgr) {
#ifdef...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `import`

```

import :memindex_tracer;
import :base_memindex;
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `index`

```

module infinity_core:memindex_tracer.impl;

```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `index_memory_limit`

```

BGMemIndexTracer::BGMemIndexTracer(size_t index_memory_limit, NewTxnManager *txn_mgr) : MemIndexTracer(index_memory_limit), txn_mgr_(txn_mgr) {
#ifde...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `index_name_`

```
                                                            mem_index_detail->table_name_,
                                                           ...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `indexes`

```
    std::shared_ptr<NewTxn> new_txn_shared =
        new_txn_mgr->BeginTxnShared(std::make_unique<std::string>("Get all mem indexes"), TransactionType...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:memindex_tracer.impl;

```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `infinity_context`

```
import :bg_task;
import :infinity_context;
import :infinity_exception;
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:memindex_tracer.impl;

```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `infinity_exception`

```
import :infinity_context;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `info`

```
        if (!detail->is_emvb_index_) {
            MemIndexTracerInfo info = base_mem_index->GetInfo();
            detail->mem_used_ = info.mem_used_...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `instance`

```
    size_t cur_index_memory = 0;
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    std::shared_ptr<NewTxn> new_txn...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `is_emvb_index_`

```
    for (auto &mem_index_detail : mem_index_details) {
        if (mem_index_detail->is_emvb_index_) {
            continue;
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `iter`

```
    std::lock_guard lck(mtx_);
    auto iter = proposed_dump_.find(mem_index);
    if (iter == proposed_dump_.end()) {
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `kv_store`

```
import :storage;
import :kv_store;
import :new_catalog;
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `LOG_ERROR`

```
    } else {
        LOG_ERROR(fmt::format("DecreaseMemUsed mem_dec {} is larger than cur_index_memory_ {}", mem_dec, cur_index_memory_));
        cur...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `LOG_INFO`

```
    auto *dump_index_processor = InfinityContext::instance().storage()->dump_index_processor();
    LOG_INFO(fmt::format("Submit dump task: {}", dump_...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `LOG_TRACE`

```
    std::lock_guard lck(mtx_);
    LOG_TRACE(fmt::format("DecreaseMemUsed mem_dec {}, cur_index_memory_ {}", mem_dec, cur_index_memory_));
    if (cur...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `larger`

```
    } else {
        LOG_ERROR(fmt::format("DecreaseMemUsed mem_dec {} is larger than cur_index_memory_ {}", mem_dec, cur_index_memory_));
        cur...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `lck`

```
    }
    std::lock_guard lck(mtx_);
    cur_index_memory_ = cur_index_memory;
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `lhs`

```
              mem_index_details.end(),
              [](const std::shared_ptr<MemIndexDetail> &lhs, const std::shared_ptr<MemIndexDetail> &rhs) {
    ...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `list`

```
    // Sort the mem indexes.
    // EMVB indexes will be sorted to the front of the list. Non-EMVB indexes will be sorted by mem_used_ in descending o...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `lock_guard`

```
    }
    std::lock_guard lck(mtx_);
    cur_index_memory_ = cur_index_memory;
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;
import :txn_state;
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)


## M

### `MakeDumpTask`

```
bool MemIndexTracer::TryTriggerDump() {
    std::vector<std::shared_ptr<DumpMemIndexTask>> dump_tasks = MakeDumpTask();
    if (dump_tasks.empty()) {
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `MemIndex`

```

void MemIndexTracer::InitMemUsed() {
    size_t cur_index_memory = 0;
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `MemIndexDetail`

```
        new_txn_mgr->BeginTxnShared(std::make_unique<std::string>("Init mem index tracer"), TransactionType::kRead);
    std::vector<std::shared_ptr<M...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `MemIndexID`

```
    std::vector<std::shared_ptr<MemIndex>> mem_indexes;
    std::vector<MemIndexID> mem_index_ids;
    Status status = NewCatalog::GetAllMemIndexes(ne...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `MemIndexTracer`

```

void MemIndexTracer::InitMemUsed() {
    size_t cur_index_memory = 0;
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `MemIndexTracerInfo`

```
        if (!detail->is_emvb_index_) {
            MemIndexTracerInfo info = base_mem_index->GetInfo();
            detail->mem_used_ = info.mem_used_...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `make_shared`

```

        auto dump_task = std::make_shared<DumpMemIndexTask>(mem_index_detail->db_name_,
                                                            m...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `make_unique`

```
    std::shared_ptr<NewTxn> new_txn_shared =
        new_txn_mgr->BeginTxnShared(std::make_unique<std::string>("Init mem index tracer"), TransactionTy...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `mem`

```

module infinity_core:memindex_tracer.impl;

```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `mem_dec`

```

void MemIndexTracer::DecreaseMemUsed(size_t mem_dec) {
    std::lock_guard lck(mtx_);
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `mem_index`

```
import :new_txn_manager;
import :mem_index;
import :new_txn;
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `mem_index_`

```
        new_txn_mgr->BeginTxnShared(std::make_unique<std::string>("Init mem index tracer"), TransactionType::kRead);
    std::vector<std::shared_ptr<M...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `mem_index_detail`

```
        new_txn_mgr->BeginTxnShared(std::make_unique<std::string>("Init mem index tracer"), TransactionType::kRead);
    std::vector<std::shared_ptr<M...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `mem_index_details`

```
        new_txn_mgr->BeginTxnShared(std::make_unique<std::string>("Init mem index tracer"), TransactionType::kRead);
    std::vector<std::shared_ptr<M...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `mem_index_id`

```
    std::vector<std::shared_ptr<MemIndex>> mem_indexes;
    std::vector<MemIndexID> mem_index_ids;
    Status status = NewCatalog::GetAllMemIndexes(ne...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `mem_index_ids`

```
    std::vector<std::shared_ptr<MemIndex>> mem_indexes;
    std::vector<MemIndexID> mem_index_ids;
    Status status = NewCatalog::GetAllMemIndexes(ne...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `mem_indexes`

```
    std::vector<std::shared_ptr<MemIndexDetail>> mem_index_details;
    std::vector<std::shared_ptr<MemIndex>> mem_indexes;
    std::vector<MemIndexID...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `mem_used_`

```
        }
        cur_index_memory += mem_index_detail->mem_used_;
    }
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `memindex_tracer`

```

module infinity_core:memindex_tracer.impl;

```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `message`

```
    if (!status.ok()) {
        UnrecoverableError(status.message());
    }
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `module`

```

module infinity_core:memindex_tracer.impl;

```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `most`

```
    std::vector<std::shared_ptr<MemIndexDetail>> mem_index_details = GetAllMemIndexes(new_txn_shared.get());
    // Generate dump task for all EMVB in...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `move`

```
    for (auto &dump_task : dump_tasks) {
        TriggerDump(std::move(dump_task));
    }
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `mtx_`

```
    }
    std::lock_guard lck(mtx_);
    cur_index_memory_ = cur_index_memory;
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)


## N

### `NewCatalog`

```
    std::vector<MemIndexID> mem_index_ids;
    Status status = NewCatalog::GetAllMemIndexes(new_txn, mem_indexes, mem_index_ids);
    if (!status.ok()...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `NewTxn`

```
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    std::shared_ptr<NewTxn> new_txn_shared =
        new_txn_mgr->Be...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `NewTxnManager`

```

BGMemIndexTracer::BGMemIndexTracer(size_t index_memory_limit, NewTxnManager *txn_mgr) : MemIndexTracer(index_memory_limit), txn_mgr_(txn_mgr) {
#ifde...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `Non`

```
    // Sort the mem indexes.
    // EMVB indexes will be sorted to the front of the list. Non-EMVB indexes will be sorted by mem_used_ in descending o...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `new_catalog`

```
import :kv_store;
import :new_catalog;
import :new_txn_manager;
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `new_txn`

```
import :new_catalog;
import :new_txn_manager;
import :mem_index;
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `new_txn_manager`

```
import :new_catalog;
import :new_txn_manager;
import :mem_index;
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `new_txn_mgr`

```
    size_t cur_index_memory = 0;
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    std::shared_ptr<NewTxn> new_txn...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `new_txn_shared`

```
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    std::shared_ptr<NewTxn> new_txn_shared =
        new_txn_mgr->Be...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `non`

```
    std::vector<std::shared_ptr<MemIndexDetail>> mem_index_details = GetAllMemIndexes(new_txn_shared.get());
    // Generate dump task for all EMVB in...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `nullptr`

```
        detail->mem_index_ = mem_index;
        detail->is_emvb_index_ = base_mem_index == nullptr;
        detail->db_name_ = mem_index_id.db_name_;
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `one`

```

void MemIndexTracer::DumpDone(std::shared_ptr<MemIndex> mem_index) {
    std::lock_guard lck(mtx_);
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `order`

```
    // Sort the mem indexes.
    // EMVB indexes will be sorted to the front of the list. Non-EMVB indexes will be sorted by mem_used_ in descending o...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `proposed`

```
    std::lock_guard lck(mtx_);
    auto iter = proposed_dump_.find(mem_index);
    if (iter == proposed_dump_.end()) {
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `proposed_dump_`

```
    std::lock_guard lck(mtx_);
    auto iter = proposed_dump_.find(mem_index);
    if (iter == proposed_dump_.end()) {
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `proposed_dump_size_`

```
    proposed_dump_.erase(iter);
    if (proposed_dump_size_ >= dump_size) {
        proposed_dump_size_ -= dump_size;
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `push_back`

```
                                                            mem_index_detail->begin_row_id_);
        dump_tasks.push_back(std::move(dump_task));
    ...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)


## R

### `Record`

```
            }
            // Record index in proposed dump
            proposed_dump_[mem_index_detail->mem_index_] = mem_index_detail->mem_used_;
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `return`

```
    if (dump_tasks.empty()) {
        return false;
    }
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `rhs`

```
              mem_index_details.end(),
              [](const std::shared_ptr<MemIndexDetail> &lhs, const std::shared_ptr<MemIndexDetail> &rhs) {
    ...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `row_count_`

```
            detail->mem_used_ = info.mem_used_;
            detail->row_count_ = info.row_count_;
        }
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `row_id`

```

import row_id;
import global_resource_usage;
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `Skip`

```
            std::lock_guard lck(mtx_);
            // Skip index that is already in proposed dump
            if (proposed_dump_.find(mem_index_detail...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `Sort`

```

    // Sort the mem indexes.
    // EMVB indexes will be sorted to the front of the list. Non-EMVB indexes will be sorted by mem_used_ in descending ...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `Status`

```
    }
    Status status = new_txn_mgr->CommitTxn(new_txn_shared.get());
    if (!status.ok()) {
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `Submit`

```
    auto *dump_index_processor = InfinityContext::instance().storage()->dump_index_processor();
    LOG_INFO(fmt::format("Submit dump task: {}", dump_...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `second`

```
    }
    size_t dump_size = iter->second;
    proposed_dump_.erase(iter);
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `segment_id_`

```
                                                            mem_index_detail->index_name_,
                                                           ...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `shared_ptr`

```
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    std::shared_ptr<NewTxn> new_txn_shared =
        new_txn_mgr->Be...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `size`

```
void MemIndexTracer::InitMemUsed() {
    size_t cur_index_memory = 0;
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager()...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `size_t`

```
void MemIndexTracer::InitMemUsed() {
    size_t cur_index_memory = 0;
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager()...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `sort`

```
    // Sort the mem indexes.
    // EMVB indexes will be sorted to the front of the list. Non-EMVB indexes will be sorted by mem_used_ in descending o...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `sorted`

```
    // Sort the mem indexes.
    // EMVB indexes will be sorted to the front of the list. Non-EMVB indexes will be sorted by mem_used_ in descending o...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `status`

```
import :new_txn;
import :status;
import :defer_op;
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `storage`

```
import :dump_index_process;
import :storage;
import :kv_store;
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `string`

```
    std::shared_ptr<NewTxn> new_txn_shared =
        new_txn_mgr->BeginTxnShared(std::make_unique<std::string>("Init mem index tracer"), TransactionTy...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)


## T

### `ToString`

```
    auto *dump_index_processor = InfinityContext::instance().storage()->dump_index_processor();
    LOG_INFO(fmt::format("Submit dump task: {}", dump_...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `TransactionType`

```
    std::shared_ptr<NewTxn> new_txn_shared =
        new_txn_mgr->BeginTxnShared(std::make_unique<std::string>("Init mem index tracer"), TransactionTy...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `TriggerDump`

```

bool MemIndexTracer::TryTriggerDump() {
    std::vector<std::shared_ptr<DumpMemIndexTask>> dump_tasks = MakeDumpTask();
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `TryTriggerDump`

```

bool MemIndexTracer::TryTriggerDump() {
    std::vector<std::shared_ptr<DumpMemIndexTask>> dump_tasks = MakeDumpTask();
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `table_name_`

```
        auto dump_task = std::make_shared<DumpMemIndexTask>(mem_index_detail->db_name_,
                                                            me...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `task`

```
import :emvb_index_in_mem;
import :bg_task;
import :infinity_context;
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `than`

```
    } else {
        LOG_ERROR(fmt::format("DecreaseMemUsed mem_dec {} is larger than cur_index_memory_ {}", mem_dec, cur_index_memory_));
        cur...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `that`

```
            std::lock_guard lck(mtx_);
            // Skip index that is already in proposed dump
            if (proposed_dump_.find(mem_index_detail...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `tracer`

```

module infinity_core:memindex_tracer.impl;

```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `triggered`

```
    }
    LOG_TRACE(fmt::format("Dump triggered!"));
    for (auto &dump_task : dump_tasks) {
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `true`

```
    dump_tasks.clear();
    return true;
}
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `txn_mgr`

```
    size_t cur_index_memory = 0;
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    std::shared_ptr<NewTxn> new_txn...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `txn_mgr_`

```

BGMemIndexTracer::BGMemIndexTracer(size_t index_memory_limit, NewTxnManager *txn_mgr) : MemIndexTracer(index_memory_limit), txn_mgr_(txn_mgr) {
#ifde...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `txn_state`

```
import :logger;
import :txn_state;
import :dump_index_process;
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (!status.ok()) {
        UnrecoverableError(status.message());
    }
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `vector`

```
        new_txn_mgr->BeginTxnShared(std::make_unique<std::string>("Init mem index tracer"), TransactionType::kRead);
    std::vector<std::shared_ptr<M...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `void`

```

void MemIndexTracer::InitMemUsed() {
    size_t cur_index_memory = 0;
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `will`

```
    // Sort the mem indexes.
    // EMVB indexes will be sorted to the front of the list. Non-EMVB indexes will be sorted by mem_used_ in descending o...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memindex_tracer_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
