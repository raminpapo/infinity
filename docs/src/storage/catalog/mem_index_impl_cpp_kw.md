# Keywords Index: mem_index_impl.cpp

**Source:** `src/storage/catalog/mem_index_impl.cpp`
**Total Keywords:** 147

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `BMPIndexInMem`

```

std::shared_ptr<BMPIndexInMem> MemIndex::GetBMPIndex() {
    std::unique_lock<std::mutex> lock(mtx_);
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `BaseMemIndex`

```
size_t MemIndex::GetMemUsed() const {
    const BaseMemIndex *base_mem_index = GetBaseMemIndex();
    if (base_mem_index == nullptr) {
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `base_mem_index`

```
size_t MemIndex::GetMemUsed() const {
    const BaseMemIndex *base_mem_index = GetBaseMemIndex();
    if (base_mem_index == nullptr) {
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `base_memindex`

```
import :mem_index;
import :base_memindex;
import :secondary_index_in_mem;
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `bmp_handler`

```
import :hnsw_handler;
import :bmp_handler;

```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `bmp_index`

```
    return memory_hnsw_index_ == nullptr && memory_ivf_index_ == nullptr && memory_indexer_ == nullptr && memory_secondary_index_ == nullptr &&
      ...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `bool`

```

bool MemIndex::IsNull() const {
    std::unique_lock<std::mutex> lock(mtx_);
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `ClearMemIndex`

```

void MemIndex::ClearMemIndex() {
    std::unique_lock<std::mutex> lock(mtx_);
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `const`

```

size_t MemIndex::GetMemUsed() const {
    const BaseMemIndex *base_mem_index = GetBaseMemIndex();
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `cv_`

```
    std::unique_lock<std::mutex> lock(mtx_);
    cv_.wait(lock, [this] { return !is_updating_; });
    is_updating_ = true;
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)


## D

### `DummyIndexInMem`

```

std::shared_ptr<DummyIndexInMem> MemIndex::GetDummyIndex() {
    std::unique_lock<std::mutex> lock(mtx_);
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `default`

```

MemIndex::~MemIndex() = default;

```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `dummy_index`

```
    return memory_hnsw_index_ == nullptr && memory_ivf_index_ == nullptr && memory_indexer_ == nullptr && memory_secondary_index_ == nullptr &&
      ...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)


## E

### `EMVBIndexInMem`

```
    }
    std::shared_ptr<EMVBIndexInMem> emvb_index = GetEMVBIndex();
    if (emvb_index != nullptr) {
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `else`

```
        res = static_cast<BaseMemIndex *>(memory_hnsw_index_.get());
    } else if (memory_ivf_index_.get() != nullptr) {
        res = static_cast<Ba...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `emvb_index`

```
import :ivf_index_data_in_mem;
import :emvb_index_in_mem;
import :memory_indexer;
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `emvb_index_in_mem`

```
import :ivf_index_data_in_mem;
import :emvb_index_in_mem;
import :memory_indexer;
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)


## F

### `false`

```

    is_dumping_ = false;
}
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)


## G

### `GetBMPIndex`

```

std::shared_ptr<BMPIndexInMem> MemIndex::GetBMPIndex() {
    std::unique_lock<std::mutex> lock(mtx_);
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `GetBaseMemIndex`

```
size_t MemIndex::GetMemUsed() const {
    const BaseMemIndex *base_mem_index = GetBaseMemIndex();
    if (base_mem_index == nullptr) {
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `GetBeginRowID`

```

RowID MemIndex::GetBeginRowID() {
    const BaseMemIndex *base_mem_index = GetBaseMemIndex();
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `GetDummyIndex`

```

std::shared_ptr<DummyIndexInMem> MemIndex::GetDummyIndex() {
    std::unique_lock<std::mutex> lock(mtx_);
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `GetEMVBIndex`

```
    }
    std::shared_ptr<EMVBIndexInMem> emvb_index = GetEMVBIndex();
    if (emvb_index != nullptr) {
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `GetFulltextIndex`

```

std::shared_ptr<MemoryIndexer> MemIndex::GetFulltextIndex() {
    std::unique_lock<std::mutex> lock(mtx_);
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `GetHnswIndex`

```

std::shared_ptr<HnswIndexInMem> MemIndex::GetHnswIndex() {
    std::unique_lock<std::mutex> lock(mtx_);
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `GetIVFIndex`

```

std::shared_ptr<IVFIndexInMem> MemIndex::GetIVFIndex() {
    std::unique_lock<std::mutex> lock(mtx_);
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `GetMemUsed`

```

size_t MemIndex::GetMemUsed() const {
    const BaseMemIndex *base_mem_index = GetBaseMemIndex();
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `GetRowCount`

```

size_t MemIndex::GetRowCount() {
    const BaseMemIndex *base_mem_index = GetBaseMemIndex();
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `GetSecondaryIndex`

```

std::shared_ptr<SecondaryIndexInMem> MemIndex::GetSecondaryIndex() {
    std::unique_lock<std::mutex> lock(mtx_);
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `get`

```
    BaseMemIndex *res = nullptr;
    if (memory_hnsw_index_.get() != nullptr) {
        res = static_cast<BaseMemIndex *>(memory_hnsw_index_.get());
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)


## H

### `HnswIndexInMem`

```

std::shared_ptr<HnswIndexInMem> MemIndex::GetHnswIndex() {
    std::unique_lock<std::mutex> lock(mtx_);
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `hnsw_handler`

```
import :memory_indexer;
import :hnsw_handler;
import :bmp_handler;
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `hnsw_index`

```
    std::unique_lock<std::mutex> lock(mtx_);
    return memory_hnsw_index_ == nullptr && memory_ivf_index_ == nullptr && memory_indexer_ == nullptr &&...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)


## I

### `IVFIndexInMem`

```

std::shared_ptr<IVFIndexInMem> MemIndex::GetIVFIndex() {
    std::unique_lock<std::mutex> lock(mtx_);
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `IsDumping`

```

bool MemIndex::IsDumping() const {
    std::unique_lock<std::mutex> lock(mtx_);
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `IsNull`

```

bool MemIndex::IsNull() const {
    std::unique_lock<std::mutex> lock(mtx_);
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `import`

```

import :mem_index;
import :base_memindex;
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `indexer`

```
import :emvb_index_in_mem;
import :memory_indexer;
import :hnsw_handler;
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:mem_index.impl;

```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:mem_index.impl;

```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `is_dumping`

```

    is_dumping_ = false;
}
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `is_dumping_`

```

    is_dumping_ = false;
}
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `is_updating_`

```
    std::unique_lock<std::mutex> lock(mtx_);
    cv_.wait(lock, [this] { return !is_updating_; });
    is_updating_ = true;
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `ivf_index`

```
import :secondary_index_in_mem;
import :ivf_index_data_in_mem;
import :emvb_index_in_mem;
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `ivf_index_data_in_mem`

```
import :secondary_index_in_mem;
import :ivf_index_data_in_mem;
import :emvb_index_in_mem;
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `LOG_CRITICAL`

```
    if (!is_updating_) {
        LOG_CRITICAL("MemIndex::UpdateEnd is_updating_ is false");
    }
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `lock`

```
bool MemIndex::IsNull() const {
    std::unique_lock<std::mutex> lock(mtx_);
    return memory_hnsw_index_ == nullptr && memory_ivf_index_ == nullptr ...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)


## M

### `MemIndex`

```

MemIndex::~MemIndex() = default;

```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `MemoryIndexer`

```

std::shared_ptr<MemoryIndexer> MemIndex::GetFulltextIndex() {
    std::unique_lock<std::mutex> lock(mtx_);
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `mem_index`

```

module infinity_core:mem_index.impl;

```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `memory_bmp_index_`

```
    return memory_hnsw_index_ == nullptr && memory_ivf_index_ == nullptr && memory_indexer_ == nullptr && memory_secondary_index_ == nullptr &&
      ...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `memory_dummy_index_`

```
    return memory_hnsw_index_ == nullptr && memory_ivf_index_ == nullptr && memory_indexer_ == nullptr && memory_secondary_index_ == nullptr &&
      ...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `memory_emvb_index_`

```
    return memory_hnsw_index_ == nullptr && memory_ivf_index_ == nullptr && memory_indexer_ == nullptr && memory_secondary_index_ == nullptr &&
      ...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `memory_hnsw_index_`

```
    std::unique_lock<std::mutex> lock(mtx_);
    return memory_hnsw_index_ == nullptr && memory_ivf_index_ == nullptr && memory_indexer_ == nullptr &&...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `memory_indexer`

```
import :emvb_index_in_mem;
import :memory_indexer;
import :hnsw_handler;
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `memory_indexer_`

```
    std::unique_lock<std::mutex> lock(mtx_);
    return memory_hnsw_index_ == nullptr && memory_ivf_index_ == nullptr && memory_indexer_ == nullptr &&...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `memory_ivf_index_`

```
    std::unique_lock<std::mutex> lock(mtx_);
    return memory_hnsw_index_ == nullptr && memory_ivf_index_ == nullptr && memory_indexer_ == nullptr &&...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `memory_secondary_index_`

```
    std::unique_lock<std::mutex> lock(mtx_);
    return memory_hnsw_index_ == nullptr && memory_ivf_index_ == nullptr && memory_indexer_ == nullptr &&...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `module`

```

module infinity_core:mem_index.impl;

```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `mtx_`

```
bool MemIndex::IsNull() const {
    std::unique_lock<std::mutex> lock(mtx_);
    return memory_hnsw_index_ == nullptr && memory_ivf_index_ == nullptr ...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `mutex`

```
bool MemIndex::IsNull() const {
    std::unique_lock<std::mutex> lock(mtx_);
    return memory_hnsw_index_ == nullptr && memory_ivf_index_ == nullptr ...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `notify_one`

```
    is_updating_ = false;
    cv_.notify_one();
}
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `nullptr`

```
    const BaseMemIndex *base_mem_index = GetBaseMemIndex();
    if (base_mem_index == nullptr) {
        return 0;
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)


## R

### `RowID`

```

RowID MemIndex::GetBeginRowID() {
    const BaseMemIndex *base_mem_index = GetBaseMemIndex();
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `reset`

```

    memory_hnsw_index_.reset();
    memory_ivf_index_.reset();
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `return`

```
    if (base_mem_index == nullptr) {
        return 0;
    }
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `row_id`

```

import row_id;

```

[↑ Back to docs](mem_index_impl_cpp_docs.md)


## S

### `SecondaryIndexInMem`

```

std::shared_ptr<SecondaryIndexInMem> MemIndex::GetSecondaryIndex() {
    std::unique_lock<std::mutex> lock(mtx_);
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `SetBMPIndex`

```

void MemIndex::SetBMPIndex(std::shared_ptr<BMPIndexInMem> bmp_index) {
    std::unique_lock<std::mutex> lock(mtx_);
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `SetDummyIndex`

```

void MemIndex::SetDummyIndex(std::shared_ptr<DummyIndexInMem> dummy_index) {
    std::unique_lock<std::mutex> lock(mtx_);
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `SetEMVBIndex`

```

void MemIndex::SetEMVBIndex(std::shared_ptr<EMVBIndexInMem> emvb_index) {
    std::unique_lock<std::mutex> lock(mtx_);
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `SetFulltextIndex`

```

void MemIndex::SetFulltextIndex(std::shared_ptr<MemoryIndexer> indexer) {
    std::unique_lock<std::mutex> lock(mtx_);
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `SetHnswIndex`

```

void MemIndex::SetHnswIndex(std::shared_ptr<HnswIndexInMem> hnsw_index) {
    std::unique_lock<std::mutex> lock(mtx_);
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `SetIVFIndex`

```

void MemIndex::SetIVFIndex(std::shared_ptr<IVFIndexInMem> ivf_index) {
    std::unique_lock<std::mutex> lock(mtx_);
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `SetIsDumping`

```
}
void MemIndex::SetIsDumping(bool is_dumping) {
    std::unique_lock<std::mutex> lock(mtx_);
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `SetSecondaryIndex`

```

void MemIndex::SetSecondaryIndex(std::shared_ptr<SecondaryIndexInMem> secondary_index) {
    std::unique_lock<std::mutex> lock(mtx_);
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `secondary_index`

```
import :base_memindex;
import :secondary_index_in_mem;
import :ivf_index_data_in_mem;
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `secondary_index_in_mem`

```
import :base_memindex;
import :secondary_index_in_mem;
import :ivf_index_data_in_mem;
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `shared_ptr`

```
    }
    std::shared_ptr<EMVBIndexInMem> emvb_index = GetEMVBIndex();
    if (emvb_index != nullptr) {
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `size_t`

```

size_t MemIndex::GetMemUsed() const {
    const BaseMemIndex *base_mem_index = GetBaseMemIndex();
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `static_cast`

```
    if (memory_hnsw_index_.get() != nullptr) {
        res = static_cast<BaseMemIndex *>(memory_hnsw_index_.get());
    } else if (memory_ivf_index_.g...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](mem_index_impl_cpp_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `true`

```
    cv_.wait(lock, [this] { return !is_updating_; });
    is_updating_ = true;
}
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `UpdateBegin`

```

void MemIndex::UpdateBegin() {
    std::unique_lock<std::mutex> lock(mtx_);
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `UpdateEnd`

```

void MemIndex::UpdateEnd() {
    std::unique_lock<std::mutex> lock(mtx_);
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `unique_lock`

```
bool MemIndex::IsNull() const {
    std::unique_lock<std::mutex> lock(mtx_);
    return memory_hnsw_index_ == nullptr && memory_ivf_index_ == nullptr ...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `void`

```

void MemIndex::ClearMemIndex() {
    std::unique_lock<std::mutex> lock(mtx_);
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `WaitUpdate`

```

void MemIndex::WaitUpdate() {
    std::unique_lock<std::mutex> lock(mtx_);
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `wait`

```
    std::unique_lock<std::mutex> lock(mtx_);
    cv_.wait(lock, [this] { return !is_updating_; });
    is_updating_ = true;
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mem_index_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
