# Keywords Index: base_memindex.cppm

**Source:** `src/storage/tracer/base_memindex.cppm`
**Total Keywords:** 123

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `Append`

```

    void Append(size_t row_cnt, size_t mem_used) {
        {
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_memindex_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `BaseMemIndex`

```

export class BaseMemIndex : public std::enable_shared_from_this<BaseMemIndex> {
public:
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `base_memindex`

```

export module infinity_core:base_memindex;

```

[↑ Back to docs](base_memindex_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `ChunkIndexMetaInfo`

```

    virtual const ChunkIndexMetaInfo GetChunkIndexMetaInfo() const = 0;

```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `chunk1`

```
        std::lock_guard lck(mtx_);
        return ChunkIndexMetaInfo{"chunk1", RowID(segment_id_, 0), row_cnt_, 0, mem_used_};
    }
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `chunk_index_meta`

```
import :memindex_tracer;
import :chunk_index_meta;

```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `class`

```

export class BaseMemIndex : public std::enable_shared_from_this<BaseMemIndex> {
public:
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `const`

```

    virtual MemIndexTracerInfo GetInfo() const = 0;

```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](base_memindex_cppm_docs.md)


## D

### `DecreaseMemUsed`

```
        if (tracer_ != nullptr) {
            tracer_->DecreaseMemUsed(mem_used_);
        }
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `DecreaseMemoryUsageBase`

```
    void IncreaseMemoryUsageBase(size_t mem);
    void DecreaseMemoryUsageBase(size_t mem);

```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `DummyIndexInMem`

```
// Only for test
export class DummyIndexInMem : public BaseMemIndex {
public:
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `Dump`

```

    void Dump() {}

```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `db_name`

```
public:
    std::string db_name_;
    std::string table_name_;
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `db_name_`

```
public:
    std::string db_name_;
    std::string table_name_;
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `default`

```
public:
    virtual ~BaseMemIndex() = default;

```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](base_memindex_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `enable_shared_from_this`

```

export class BaseMemIndex : public std::enable_shared_from_this<BaseMemIndex> {
public:
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `export`

```

export module infinity_core:base_memindex;

```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_memindex_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_memindex_cppm_docs.md)


## G

### `GetBeginRowID`

```

    virtual RowID GetBeginRowID() const = 0;

```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `GetChunkIndexMetaInfo`

```

    virtual const ChunkIndexMetaInfo GetChunkIndexMetaInfo() const = 0;

```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `GetInfo`

```

    virtual MemIndexTracerInfo GetInfo() const = 0;

```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `GetMemUsed`

```

    size_t GetMemUsed() const;

```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `GetRowCount`

```

    size_t GetRowCount() const;

```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_memindex_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_memindex_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `IncreaseMemoryUsage`

```
protected:
    void IncreaseMemoryUsageBase(size_t mem);
    void DecreaseMemoryUsageBase(size_t mem);
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `IncreaseMemoryUsageBase`

```
protected:
    void IncreaseMemoryUsageBase(size_t mem);
    void DecreaseMemoryUsageBase(size_t mem);
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `import`

```

import :memindex_tracer;
import :chunk_index_meta;
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `index_name`

```
    std::string table_name_;
    std::string index_name_;
    SegmentID segment_id_ = 0;
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `index_name_`

```
    std::string table_name_;
    std::string index_name_;
    SegmentID segment_id_ = 0;
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `infinity`

```

export module infinity_core:base_memindex;

```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:base_memindex;

```

[↑ Back to docs](base_memindex_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_memindex_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `lck`

```
        {
            std::lock_guard lck(mtx_);
            row_cnt_ += row_cnt;
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `lock_guard`

```
        {
            std::lock_guard lck(mtx_);
            row_cnt_ += row_cnt;
```

[↑ Back to docs](base_memindex_cppm_docs.md)


## M

### `MemIndexTracer`

```

    virtual MemIndexTracerInfo GetInfo() const = 0;

```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `MemIndexTracerInfo`

```

    virtual MemIndexTracerInfo GetInfo() const = 0;

```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `make_shared`

```
        std::lock_guard lck(mtx_);
        return MemIndexTracerInfo(std::make_shared<std::string>(index_name_),
                                  std...
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `mem`

```

export module infinity_core:base_memindex;

```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `mem_used`

```
        if (tracer_ != nullptr) {
            tracer_->DecreaseMemUsed(mem_used_);
        }
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `mem_used_`

```
        if (tracer_ != nullptr) {
            tracer_->DecreaseMemUsed(mem_used_);
        }
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `memindex_tracer`

```

import :memindex_tracer;
import :chunk_index_meta;
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `module`

```

export module infinity_core:base_memindex;

```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `move`

```
    DummyIndexInMem(std::string db_name, std::string table_name, std::string index_name, SegmentID segment_id, MemIndexTracer *tracer)
        : db_na...
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `mtx_`

```
        {
            std::lock_guard lck(mtx_);
            row_cnt_ += row_cnt;
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `mutable`

```

    mutable std::mutex mtx_; // protect row_cnt_, mem_used_;
    size_t row_cnt_{};
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `mutex`

```

    mutable std::mutex mtx_; // protect row_cnt_, mem_used_;
    size_t row_cnt_{};
```

[↑ Back to docs](base_memindex_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `nullptr`

```
    ~DummyIndexInMem() {
        if (tracer_ != nullptr) {
            tracer_->DecreaseMemUsed(mem_used_);
```

[↑ Back to docs](base_memindex_cppm_docs.md)


## O

### `Only`

```

// Only for test
export class DummyIndexInMem : public BaseMemIndex {
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `override`

```

    MemIndexTracerInfo GetInfo() const override {
        std::lock_guard lck(mtx_);
```

[↑ Back to docs](base_memindex_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `protect`

```

protected:
    void IncreaseMemoryUsageBase(size_t mem);
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `protected`

```

protected:
    void IncreaseMemoryUsageBase(size_t mem);
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `public`

```

export class BaseMemIndex : public std::enable_shared_from_this<BaseMemIndex> {
public:
```

[↑ Back to docs](base_memindex_cppm_docs.md)


## R

### `RowID`

```

    virtual RowID GetBeginRowID() const = 0;

```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `return`

```
        std::lock_guard lck(mtx_);
        return MemIndexTracerInfo(std::make_shared<std::string>(index_name_),
                                  std...
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `row_cnt`

```

    void Append(size_t row_cnt, size_t mem_used) {
        {
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `row_cnt_`

```
            std::lock_guard lck(mtx_);
            row_cnt_ += row_cnt;
            mem_used_ += mem_used;
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `row_id`

```

import row_id;

```

[↑ Back to docs](base_memindex_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `SegmentID`

```
    std::string index_name_;
    SegmentID segment_id_ = 0;
};
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `segment_id`

```
    std::string index_name_;
    SegmentID segment_id_ = 0;
};
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `segment_id_`

```
    std::string index_name_;
    SegmentID segment_id_ = 0;
};
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `size_t`

```

    size_t GetMemUsed() const;

```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `std`

```

export class BaseMemIndex : public std::enable_shared_from_this<BaseMemIndex> {
public:
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `string`

```
public:
    std::string db_name_;
    std::string table_name_;
```

[↑ Back to docs](base_memindex_cppm_docs.md)


## T

### `table_name`

```
    std::string db_name_;
    std::string table_name_;
    std::string index_name_;
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `table_name_`

```
    std::string db_name_;
    std::string table_name_;
    std::string index_name_;
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `test`

```

// Only for test
export class DummyIndexInMem : public BaseMemIndex {
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `tracer`

```

import :memindex_tracer;
import :chunk_index_meta;
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `tracer_`

```
        : db_name_(std::move(db_name)), table_name_(std::move(table_name)), index_name_(std::move(index_name)), segment_id_(segment_id),
          tra...
```

[↑ Back to docs](base_memindex_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_memindex_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `virtual`

```
public:
    virtual ~BaseMemIndex() = default;

```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `void`

```
protected:
    void IncreaseMemoryUsageBase(size_t mem);
    void DecreaseMemoryUsageBase(size_t mem);
```

[↑ Back to docs](base_memindex_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_memindex_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](base_memindex_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_memindex_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
