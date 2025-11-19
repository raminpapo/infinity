# Keywords Index: memindex_tracer.cppm

**Source:** `src/storage/tracer/memindex_tracer.cppm`
**Total Keywords:** 169

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `after`

```

    // Need call only once after construction.
    void InitMemUsed();
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `BGMemIndexTracer`

```

export class BGMemIndexTracer : public MemIndexTracer {
public:
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `BaseMemIndex`

```

export class BaseMemIndex;
class NewTxn;
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `begin_row_id_`

```
    SegmentID segment_id_{};
    RowID begin_row_id_{};
    size_t mem_used_{};
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `bool`

```
    size_t row_count_{};
    bool is_emvb_index_{};
};
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `ChooseDump`

```

    static size_t ChooseDump(const std::vector<BaseMemIndex *> &mem_indexes);

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `call`

```

    // Need call only once after construction.
    void InitMemUsed();
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `class`

```

export class BaseMemIndex;
class NewTxn;
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `const`

```

    // Need call only once after construction.
    void InitMemUsed();
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `construction`

```

    // Need call only once after construction.
    void InitMemUsed();
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `cur_index_memory_`

```

    mutable std::mutex mtx_; // protect cur_index_memory_, proposed_dump_ and proposed_dump_size_
    size_t cur_index_memory_ = 0;
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `current`

```
            need_trigger_dump = true;
            LOG_TRACE(fmt::format("mem index limit: {}, current index memory: {}, proposed dump size: {}, trigge...
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)


## D

### `DecreaseMemUsed`

```

    void DecreaseMemUsed(size_t mem_dec);

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `DumpDone`

```
public:
    void DumpDone(std::shared_ptr<MemIndex> mem_index);

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `DumpMemIndexTask`

```
class NewTxnManager;
class DumpMemIndexTask;
class EMVBIndexInMem;
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `db_name`

```
                       std::shared_ptr<std::string> table_name,
                       std::shared_ptr<std::string> db_name,
                       si...
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `db_name_`

```
                       size_t row_count)
        : index_name_(std::move(index_name)), table_name_(std::move(table_name)), db_name_(std::move(db_name)...
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `default`

```

    virtual ~MemIndexTracer() = default;

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `due`

```
            need_trigger_dump = true;
            LOG_TRACE(fmt::format("mem index limit: {}, current index memory: {}, proposed dump size: {}, trigge...
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `dump`

```

    mutable std::mutex mtx_; // protect cur_index_memory_, proposed_dump_ and proposed_dump_size_
    size_t cur_index_memory_ = 0;
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)


## E

### `EMVBIndexInMem`

```
class DumpMemIndexTask;
class EMVBIndexInMem;
class MemIndex;
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `export`

```

export module infinity_core:memindex_tracer;

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)


## F

### `false`

```
inline void MemIndexTracer::IncreaseMemoryUsage(size_t mem_inc) {
    bool need_trigger_dump = false;
    {
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `fmt`

```
        std::lock_guard lck(mtx_);
        LOG_TRACE(fmt::format("IncreaseMemoryUsage mem_inc {}, cur_index_memory_ {}, proposed_dump_size_ {}",
     ...
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `format`

```
        std::lock_guard lck(mtx_);
        LOG_TRACE(fmt::format("IncreaseMemoryUsage mem_inc {}, cur_index_memory_ {}, proposed_dump_size_ {}",
     ...
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)


## G

### `GetAllMemIndexes`

```
protected:
    virtual std::vector<std::shared_ptr<MemIndexDetail>> GetAllMemIndexes(NewTxn *new_txn) = 0;

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `GetMemIndexTracerInfo`

```

    std::vector<MemIndexTracerInfo> GetMemIndexTracerInfo(NewTxn *txn);

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `IncreaseMemoryUsage`

```

    void IncreaseMemoryUsage(size_t mem_inc);

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `InitMemUsed`

```
    // Need call only once after construction.
    void InitMemUsed();

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `import`

```

import :logger;

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `index`

```

export module infinity_core:memindex_tracer;

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `index_memory_limit`

```
public:
    MemIndexTracer(size_t index_memory_limit) : index_memory_limit_(index_memory_limit) {}

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `index_memory_limit_`

```
public:
    MemIndexTracer(size_t index_memory_limit) : index_memory_limit_(index_memory_limit) {}

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `index_name`

```
public:
    MemIndexTracerInfo(std::shared_ptr<std::string> index_name,
                       std::shared_ptr<std::string> table_name,
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `index_name_`

```
                       size_t row_count)
        : index_name_(std::move(index_name)), table_name_(std::move(table_name)), db_name_(std::move(db_name)...
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `infinity`

```

export module infinity_core:memindex_tracer;

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:memindex_tracer;

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `inline`

```

inline void MemIndexTracer::IncreaseMemoryUsage(size_t mem_inc) {
    bool need_trigger_dump = false;
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `is_emvb_index_`

```
    size_t row_count_{};
    bool is_emvb_index_{};
};
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `iterator`

```

    using MemIndexMapIter = std::unordered_set<BaseMemIndex *>::iterator;

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `LOG_TRACE`

```
        std::lock_guard lck(mtx_);
        LOG_TRACE(fmt::format("IncreaseMemoryUsage mem_inc {}, cur_index_memory_ {}, proposed_dump_size_ {}",
     ...
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `lck`

```
    {
        std::lock_guard lck(mtx_);
        LOG_TRACE(fmt::format("IncreaseMemoryUsage mem_inc {}, cur_index_memory_ {}, proposed_dump_size_ {}",
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `lock_guard`

```
    {
        std::lock_guard lck(mtx_);
        LOG_TRACE(fmt::format("IncreaseMemoryUsage mem_inc {}, cur_index_memory_ {}, proposed_dump_size_ {}",
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `logger`

```

import :logger;

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)


## M

### `MakeDumpTask`

```

    std::vector<std::shared_ptr<DumpMemIndexTask>> MakeDumpTask();

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `MemIndex`

```

export class BaseMemIndex;
class NewTxn;
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `MemIndexDetail`

```

export struct MemIndexDetail {
    std::shared_ptr<MemIndex> mem_index_;
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `MemIndexMapIter`

```

    using MemIndexMapIter = std::unordered_set<BaseMemIndex *>::iterator;

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `MemIndexTracer`

```

export struct MemIndexTracerInfo {
public:
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `MemIndexTracerInfo`

```

export struct MemIndexTracerInfo {
public:
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `mem`

```

export module infinity_core:memindex_tracer;

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `mem_dec`

```

    void DecreaseMemUsed(size_t mem_dec);

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `mem_inc`

```

    void IncreaseMemoryUsage(size_t mem_inc);

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `mem_index`

```
export struct MemIndexDetail {
    std::shared_ptr<MemIndex> mem_index_;
    std::string db_name_{};
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `mem_index_`

```
export struct MemIndexDetail {
    std::shared_ptr<MemIndex> mem_index_;
    std::string db_name_{};
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `mem_indexes`

```

    static size_t ChooseDump(const std::vector<BaseMemIndex *> &mem_indexes);

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `mem_used`

```
                       std::shared_ptr<std::string> db_name,
                       size_t mem_used,
                       size_t row_count)
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `mem_used_`

```
                       size_t row_count)
        : index_name_(std::move(index_name)), table_name_(std::move(table_name)), db_name_(std::move(db_name)...
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `memindex_tracer`

```

export module infinity_core:memindex_tracer;

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `memory`

```
public:
    MemIndexTracer(size_t index_memory_limit) : index_memory_limit_(index_memory_limit) {}

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `module`

```

export module infinity_core:memindex_tracer;

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `move`

```
                       size_t row_count)
        : index_name_(std::move(index_name)), table_name_(std::move(table_name)), db_name_(std::move(db_name)...
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `mtx_`

```

    mutable std::mutex mtx_; // protect cur_index_memory_, proposed_dump_ and proposed_dump_size_
    size_t cur_index_memory_ = 0;
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `mutable`

```

    mutable std::mutex mtx_; // protect cur_index_memory_, proposed_dump_ and proposed_dump_size_
    size_t cur_index_memory_ = 0;
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `mutex`

```

    mutable std::mutex mtx_; // protect cur_index_memory_, proposed_dump_ and proposed_dump_size_
    size_t cur_index_memory_ = 0;
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)


## N

### `Need`

```

    // Need call only once after construction.
    void InitMemUsed();
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `NewCatalog`

```
class NewTxn;
struct NewCatalog;
class NewTxnManager;
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `NewTxn`

```
export class BaseMemIndex;
class NewTxn;
struct NewCatalog;
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `NewTxnManager`

```
struct NewCatalog;
class NewTxnManager;
class DumpMemIndexTask;
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `need_trigger_dump`

```
inline void MemIndexTracer::IncreaseMemoryUsage(size_t mem_inc) {
    bool need_trigger_dump = false;
    {
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `new_txn`

```
protected:
    virtual std::vector<std::shared_ptr<MemIndexDetail>> GetAllMemIndexes(NewTxn *new_txn) = 0;

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `once`

```

    // Need call only once after construction.
    void InitMemUsed();
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `only`

```

    // Need call only once after construction.
    void InitMemUsed();
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `override`

```

    ~BGMemIndexTracer() override;

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `private`

```

private:
    bool TryTriggerDump();
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `proposed`

```

    mutable std::mutex mtx_; // protect cur_index_memory_, proposed_dump_ and proposed_dump_size_
    size_t cur_index_memory_ = 0;
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `proposed_dump_`

```

    mutable std::mutex mtx_; // protect cur_index_memory_, proposed_dump_ and proposed_dump_size_
    size_t cur_index_memory_ = 0;
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `proposed_dump_size_`

```

    mutable std::mutex mtx_; // protect cur_index_memory_, proposed_dump_ and proposed_dump_size_
    size_t cur_index_memory_ = 0;
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `protect`

```

protected:
    virtual std::vector<std::shared_ptr<MemIndexDetail>> GetAllMemIndexes(NewTxn *new_txn) = 0;
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `protected`

```

protected:
    virtual std::vector<std::shared_ptr<MemIndexDetail>> GetAllMemIndexes(NewTxn *new_txn) = 0;
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `public`

```
export struct MemIndexTracerInfo {
public:
    MemIndexTracerInfo(std::shared_ptr<std::string> index_name,
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)


## R

### `RowID`

```
    SegmentID segment_id_{};
    RowID begin_row_id_{};
    size_t mem_used_{};
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `return`

```
        if (mem_inc == 0 || index_memory_limit_ == 0) {
            return;
        }
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `row_count`

```
                       size_t mem_used,
                       size_t row_count)
        : index_name_(std::move(index_name)), table_name_(std::move(t...
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `row_count_`

```
        : index_name_(std::move(index_name)), table_name_(std::move(table_name)), db_name_(std::move(db_name)), mem_used_(mem_used),
          row_cou...
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `row_id`

```

import row_id;

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `SegmentID`

```
    std::string index_name_{};
    SegmentID segment_id_{};
    RowID begin_row_id_{};
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `segment_id_`

```
    std::string index_name_{};
    SegmentID segment_id_{};
    RowID begin_row_id_{};
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `shared_ptr`

```
public:
    MemIndexTracerInfo(std::shared_ptr<std::string> index_name,
                       std::shared_ptr<std::string> table_name,
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `size`

```
                       std::shared_ptr<std::string> db_name,
                       size_t mem_used,
                       size_t row_count)
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `size_t`

```
                       std::shared_ptr<std::string> db_name,
                       size_t mem_used,
                       size_t row_count)
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `static`

```

    static size_t ChooseDump(const std::vector<BaseMemIndex *> &mem_indexes);

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `std`

```
public:
    MemIndexTracerInfo(std::shared_ptr<std::string> index_name,
                       std::shared_ptr<std::string> table_name,
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `string`

```
public:
    MemIndexTracerInfo(std::shared_ptr<std::string> index_name,
                       std::shared_ptr<std::string> table_name,
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `struct`

```
class NewTxn;
struct NewCatalog;
class NewTxnManager;
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)


## T

### `TriggerDump`

```
private:
    bool TryTriggerDump();

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `TryTriggerDump`

```
private:
    bool TryTriggerDump();

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `table_name`

```
    MemIndexTracerInfo(std::shared_ptr<std::string> index_name,
                       std::shared_ptr<std::string> table_name,
                      ...
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `table_name_`

```
                       size_t row_count)
        : index_name_(std::move(index_name)), table_name_(std::move(table_name)), db_name_(std::move(db_name)...
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `task`

```

    virtual void TriggerDump(std::shared_ptr<DumpMemIndexTask> task) = 0;

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `trigger`

```
inline void MemIndexTracer::IncreaseMemoryUsage(size_t mem_inc) {
    bool need_trigger_dump = false;
    {
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `true`

```
        if (cur_index_memory_ > index_memory_limit_ + proposed_dump_size_) {
            need_trigger_dump = true;
            LOG_TRACE(fmt::format("...
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `txn`

```

    std::vector<MemIndexTracerInfo> GetMemIndexTracerInfo(NewTxn *txn);

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `txn_mgr`

```
public:
    BGMemIndexTracer(size_t index_memory_limit, NewTxnManager *txn_mgr);

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `txn_mgr_`

```
private:
    NewTxnManager *txn_mgr_;
};
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `unordered_map`

```
    size_t cur_index_memory_ = 0;
    std::unordered_map<std::shared_ptr<MemIndex>, size_t> proposed_dump_{};
    size_t proposed_dump_size_ = 0;
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `unordered_set`

```

    using MemIndexMapIter = std::unordered_set<BaseMemIndex *>::iterator;

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `using`

```

    using MemIndexMapIter = std::unordered_set<BaseMemIndex *>::iterator;

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `vector`

```

    std::vector<MemIndexTracerInfo> GetMemIndexTracerInfo(NewTxn *txn);

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `virtual`

```

    virtual ~MemIndexTracer() = default;

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `void`

```
    // Need call only once after construction.
    void InitMemUsed();

```

[↑ Back to docs](memindex_tracer_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memindex_tracer_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
