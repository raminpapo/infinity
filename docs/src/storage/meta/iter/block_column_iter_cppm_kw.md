# Keywords Index: block_column_iter.cppm

**Source:** `src/storage/meta/iter/block_column_iter.cppm`
**Total Keywords:** 136

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `auto`

```
        const void *ret = col_.data() + cur_ * ele_size_;
        const auto *v_ptr = reinterpret_cast<ValueType>(ret);
        return std::make_pair(...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `BlockOffset`

```

    MemIndexInserterIter1(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_cnt)
        : block_offset_(block...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `block_column_iter`

```

export module infinity_core:block_column_iter;

```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `block_offset`

```

    MemIndexInserterIter1(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_cnt)
        : block_offset_(block...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `block_offset_`

```
    MemIndexInserterIter1(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_cnt)
        : block_offset_(block_...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `buffer_handle`

```

import :buffer_handle;
import :buffer_manager;
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `buffer_manager`

```
import :buffer_handle;
import :buffer_manager;
import :column_vector;
```

[↑ Back to docs](block_column_iter_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `ColumnVector`

```

    MemIndexInserterIter1(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_cnt)
        : block_offset_(block...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `class`

```
export template <typename DataType>
class MemIndexInserterIter1 {
public:
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `col`

```

export module infinity_core:block_column_iter;

```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `col_`

```
    MemIndexInserterIter1(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_cnt)
        : block_offset_(block_...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `column_vector`

```
import :buffer_manager;
import :column_vector;
import :sparse_util;
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `const`

```
    using Split = std::vector<This>;
    using ValueType = const DataType *;

```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `cur_`

```
    MemIndexInserterIter1(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_cnt)
        : block_offset_(block_...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)


## D

### `DEFAULT_ITER_BATCH_SIZE`

```
        while (cur_ != end_) {
            if (vec_num == DEFAULT_ITER_BATCH_SIZE) {
                res.emplace_back(block_offset_, col_, head, DEFAU...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `DataType`

```
namespace infinity {
export template <typename DataType>
class MemIndexInserterIter1 {
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `data`

```
    MemIndexInserterIter1(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_cnt)
        : block_offset_(block_...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `data_ptr`

```
        auto [data_span, index_span, nnz] = col_.GetSparseRaw(cur_++);
        auto *data_ptr = reinterpret_cast<const DataType *>(data_span.data());
...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `data_span`

```
        }
        auto [data_span, index_span, nnz] = col_.GetSparseRaw(cur_++);
        auto *data_ptr = reinterpret_cast<const DataType *>(data_span...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `data_type`

```
    MemIndexInserterIter1(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_cnt)
        : block_offset_(block_...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)


## E

### `ElementT`

```

export template <typename ElementT>
class MemIndexInserterIter1<MultiVectorRef<ElementT>> {
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `ele_size_`

```
    MemIndexInserterIter1(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_cnt)
        : block_offset_(block_...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `embedding_num`

```
        // prepare multi-vector data
        while (multi_vector_cur_ == multi_vector_ref_.embedding_num()) {
            if (cur_ == end_) {
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `emplace_back`

```
            if (vec_num == DEFAULT_ITER_BATCH_SIZE) {
                res.emplace_back(block_offset_, col_, head, DEFAULT_ITER_BATCH_SIZE);
          ...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `end_`

```
    MemIndexInserterIter1(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_cnt)
        : block_offset_(block_...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `export`

```

export module infinity_core:block_column_iter;

```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)


## G

### `GetMultiVectorRaw`

```
            }
            multi_vector_ref_ = col_.GetMultiVectorRaw(cur_++);
            multi_vector_cur_ = 0;
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `GetRowCount`

```

    size_t GetRowCount() const { return row_count_; }

```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `GetSparseRaw`

```
        }
        auto [data_span, index_span, nnz] = col_.GetSparseRaw(cur_++);
        auto *data_ptr = reinterpret_cast<const DataType *>(data_span...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)


## H

### `head`

```
        size_t vec_num = 0;
        BlockOffset head = cur_;
        while (cur_ != end_) {
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_column_iter_cppm_docs.md)


## I

### `IdxType`

```

export template <typename DataType, typename IdxType>
class MemIndexInserterIter1<SparseVecRef<DataType, IdxType>> {
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `import`

```

import :buffer_handle;
import :buffer_manager;
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `index_ptr`

```
        auto *data_ptr = reinterpret_cast<const DataType *>(data_span.data());
        auto *index_ptr = reinterpret_cast<const IdxType *>(index_span....
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `index_span`

```
        }
        auto [data_span, index_span, nnz] = col_.GetSparseRaw(cur_++);
        auto *data_ptr = reinterpret_cast<const DataType *>(data_span...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `infinity`

```

export module infinity_core:block_column_iter;

```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:block_column_iter;

```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](block_column_iter_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](block_column_iter_cppm_docs.md)


## M

### `MemIndexInserterIter1`

```
export template <typename DataType>
class MemIndexInserterIter1 {
public:
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `MultiVectorRef`

```
export template <typename ElementT>
class MemIndexInserterIter1<MultiVectorRef<ElementT>> {
public:
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `make_pair`

```
        const auto *v_ptr = reinterpret_cast<ValueType>(ret);
        return std::make_pair(v_ptr, block_offset_ + cur_++);
    }
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `module`

```

export module infinity_core:block_column_iter;

```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `multi`

```
import :sparse_util;
import :multivector_util;
import :column_vector;
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `multi_vector_cur_`

```
        // prepare multi-vector data
        while (multi_vector_cur_ == multi_vector_ref_.embedding_num()) {
            if (cur_ == end_) {
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `multi_vector_ref_`

```
        // prepare multi-vector data
        while (multi_vector_cur_ == multi_vector_ref_.embedding_num()) {
            if (cur_ == end_) {
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `multivector_util`

```
import :sparse_util;
import :multivector_util;
import :column_vector;
```

[↑ Back to docs](block_column_iter_cppm_docs.md)


## N

### `Next`

```

    std::optional<std::pair<ValueType, SegmentOffset>> Next() {
        if (cur_ == end_) {
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `namespace`

```

namespace infinity {
export template <typename DataType>
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `nnz`

```
        }
        auto [data_span, index_span, nnz] = col_.GetSparseRaw(cur_++);
        auto *data_ptr = reinterpret_cast<const DataType *>(data_span...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `nullopt`

```
        if (cur_ == end_) {
            return std::nullopt;
        }
```

[↑ Back to docs](block_column_iter_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `offset`

```

    MemIndexInserterIter1(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_cnt)
        : block_offset_(block...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `optional`

```

    std::optional<std::pair<ValueType, SegmentOffset>> Next() {
        if (cur_ == end_) {
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_column_iter_cppm_docs.md)


## P

### `pair`

```

    std::optional<std::pair<ValueType, SegmentOffset>> Next() {
        if (cur_ == end_) {
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `prepare`

```
    std::optional<std::pair<const ElementT *, SegmentOffset>> Next() {
        // prepare multi-vector data
        while (multi_vector_cur_ == multi_...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `private`

```

private:
    SegmentOffset block_offset_;
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `public`

```
class MemIndexInserterIter1 {
public:
    using This = MemIndexInserterIter1<DataType>;
```

[↑ Back to docs](block_column_iter_cppm_docs.md)


## R

### `raw_data`

```
        }
        const auto *ret = multi_vector_ref_.raw_data().data() + multi_vector_cur_ * ele_size_;
        ++multi_vector_cur_;
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `reinterpret_cast`

```
        const void *ret = col_.data() + cur_ * ele_size_;
        const auto *v_ptr = reinterpret_cast<ValueType>(ret);
        return std::make_pair(...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `ret`

```
        if (cur_ == end_) {
            return std::nullopt;
        }
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `return`

```
        if (cur_ == end_) {
            return std::nullopt;
        }
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `row_cnt`

```

    MemIndexInserterIter1(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_cnt)
        : block_offset_(block...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `row_count_`

```
    MemIndexInserterIter1(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_cnt)
        : block_offset_(block_...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `SegmentOffset`

```

    MemIndexInserterIter1(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_cnt)
        : block_offset_(block...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `Size`

```
    MemIndexInserterIter1(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_cnt)
        : block_offset_(block_...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `SparseVecRef`

```
export template <typename DataType, typename IdxType>
class MemIndexInserterIter1<SparseVecRef<DataType, IdxType>> {
public:
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `Split`

```
    using This = MemIndexInserterIter1<DataType>;
    using Split = std::vector<This>;
    using ValueType = const DataType *;
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `size_t`

```

    size_t GetRowCount() const { return row_count_; }

```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `sparse_util`

```
import :column_vector;
import :sparse_util;
import :multivector_util;
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `split`

```

    Split split() && {
        Split res;
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](block_column_iter_cppm_docs.md)


## T

### `This`

```
public:
    using This = MemIndexInserterIter1<DataType>;
    using Split = std::vector<This>;
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `template`

```
namespace infinity {
export template <typename DataType>
class MemIndexInserterIter1 {
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `type_info`

```
    MemIndexInserterIter1(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_cnt)
        : block_offset_(block_...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `typename`

```
namespace infinity {
export template <typename DataType>
class MemIndexInserterIter1 {
```

[↑ Back to docs](block_column_iter_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `using`

```
public:
    using This = MemIndexInserterIter1<DataType>;
    using Split = std::vector<This>;
```

[↑ Back to docs](block_column_iter_cppm_docs.md)


## V

### `ValueType`

```
    using Split = std::vector<This>;
    using ValueType = const DataType *;

```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `v_ptr`

```
        const void *ret = col_.data() + cur_ * ele_size_;
        const auto *v_ptr = reinterpret_cast<ValueType>(ret);
        return std::make_pair(...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `vec_num`

```
        Split res;
        size_t vec_num = 0;
        BlockOffset head = cur_;
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `vector`

```
import :buffer_manager;
import :column_vector;
import :sparse_util;
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `void`

```
        }
        const void *ret = col_.data() + cur_ * ele_size_;
        const auto *v_ptr = reinterpret_cast<ValueType>(ret);
```

[↑ Back to docs](block_column_iter_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `while`

```
        BlockOffset head = cur_;
        while (cur_ != end_) {
            if (vec_num == DEFAULT_ITER_BATCH_SIZE) {
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_column_iter_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](block_column_iter_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_column_iter_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
