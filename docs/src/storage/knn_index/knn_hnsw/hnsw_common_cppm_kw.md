# Keywords Index: hnsw_common.cppm

**Source:** `src/storage/knn_index/knn_hnsw/hnsw_common.cppm`
**Total Keywords:** 163

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `AlignTo`

```

export constexpr size_t AlignTo(size_t a, size_t b) { return (a + b - 1) / b * b; }

```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `auto`

```
    std::optional<std::pair<ValueType, LabelType>> Next() {
        auto ret = ptr_;
        if (ret == ptr_end_) {
```

[↑ Back to docs](hnsw_common_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `bool`

```
public:
    virtual bool operator()(const LabelType &vertex_i) const = 0;
};
```

[↑ Back to docs](hnsw_common_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `class`

```
export template <typename DataType, typename LabelType>
class DenseVectorIter {
    const DataType *ptr_;
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `concept`

```
export template <typename Iterator, typename RtnType, typename LabelType>
concept DataIteratorConcept = requires(Iterator iter) {
    typename std::de...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `const`

```

export constexpr size_t AlignTo(size_t a, size_t b) { return (a + b - 1) / b * b; }

```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `constexpr`

```

export constexpr size_t AlignTo(size_t a, size_t b) { return (a + b - 1) / b * b; }

```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `count`

```
    { iter.Next() } -> std::same_as<std::optional<std::pair<RtnType, LabelType>>>;
    // HnswIndexInMem::InsertVecs<Iter> needs row count which might...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)


## D

### `DEFAULT_ITER_BATCH_SIZE`

```
        while (ptr_ != ptr_end_) {
            if (vec_num == DEFAULT_ITER_BATCH_SIZE) {
                res.emplace_back(head, dim_, DEFAULT_ITER_BAT...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `DataIteratorConcept`

```
export template <typename Iterator, typename RtnType, typename LabelType>
concept DataIteratorConcept = requires(Iterator iter) {
    typename std::de...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `DataType`

```

export template <typename DataType, typename LabelType>
class DenseVectorIter {
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `DenseVectorIter`

```
export template <typename DataType, typename LabelType>
class DenseVectorIter {
    const DataType *ptr_;
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `data`

```
    const IdxType *indice_;
    const DataType *data_;
    const i64 *indptr_end_;
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `data_`

```
    const IdxType *indice_;
    const DataType *data_;
    const i64 *indptr_end_;
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `decay_t`

```
concept DataIteratorConcept = requires(Iterator iter) {
    typename std::decay_t<Iterator>::ValueType;
    { iter.Next() } -> std::same_as<std::optio...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `default_values`

```
import :sparse_util;
import :default_values;

```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `different`

```
    { iter.Next() } -> std::same_as<std::optional<std::pair<RtnType, LabelType>>>;
    // HnswIndexInMem::InsertVecs<Iter> needs row count which might...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `dim`

```
    const DataType *ptr_;
    const size_t dim_;
    const DataType *const ptr_end_;
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `dim_`

```
    const DataType *ptr_;
    const size_t dim_;
    const DataType *const ptr_end_;
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `double`

```

export using MeanType = double;
export using VertexType = i32;
```

[↑ Back to docs](hnsw_common_cppm_docs.md)


## E

### `ElementT`

```
    // HnswIndexInMem::InsertVecs<Iter> needs row count which might be different with the vector count,
    // for example MemIndexInserterIter1<Multi...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `emplace_back`

```
            if (vec_num == DEFAULT_ITER_BATCH_SIZE) {
                res.emplace_back(head, dim_, DEFAULT_ITER_BATCH_SIZE, label_ + res.size() * DEFA...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `example`

```
    // HnswIndexInMem::InsertVecs<Iter> needs row count which might be different with the vector count,
    // for example MemIndexInserterIter1<Multi...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `export`

```

export module infinity_core:hnsw_common;

```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)


## F

### `Filter`

```
export template <typename LabelType>
class FilterBase {
public:
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `FilterBase`

```
export template <typename LabelType>
class FilterBase {
public:
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `FilterConcept`

```
export template <typename Filter, typename LabelType>
concept FilterConcept = requires(LabelType label) { std::is_same_v<Filter, std::nullopt_t> || st...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `false`

```
export constexpr HnswInsertConfig kDefaultHnswInsertConfig = {
    .optimize_ = false,
};
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)


## G

### `GetRowCount`

```
    // for example MemIndexInserterIter1<MultiVectorRef<ElementT>>.
    { iter.GetRowCount() } -> std::same_as<size_t>;
};
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)


## H

### `HnswConfig`

```

export struct HnswConfig {
    size_t lvq_buffer_size_;
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `HnswIndexInMem`

```
    { iter.Next() } -> std::same_as<std::optional<std::pair<RtnType, LabelType>>>;
    // HnswIndexInMem::InsertVecs<Iter> needs row count which might...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `HnswInsertConfig`

```

export struct HnswInsertConfig {
    bool optimize_;
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `head`

```
        LabelType vec_num = 0;
        ValueType head = ptr_;
        while (ptr_ != ptr_end_) {
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `hnsw_common`

```

export module infinity_core:hnsw_common;

```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_common_cppm_docs.md)


## I

### `IdxType`

```

export template <typename DataType, typename IdxType, typename LabelType>
class SparseVectorIter {
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `InsertVecs`

```
    { iter.Next() } -> std::same_as<std::optional<std::pair<RtnType, LabelType>>>;
    // HnswIndexInMem::InsertVecs<Iter> needs row count which might...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `Iter`

```

export template <typename Iterator, typename RtnType, typename LabelType>
concept DataIteratorConcept = requires(Iterator iter) {
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `Iterator`

```

export template <typename Iterator, typename RtnType, typename LabelType>
concept DataIteratorConcept = requires(Iterator iter) {
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `i32`

```
export using MeanType = double;
export using VertexType = i32;
export using VertexListSize = i32;
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `i64`

```
class SparseVectorIter {
    const i64 *indptr_;
    const IdxType *indice_;
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `import`

```

import :infinity_exception;
import :sparse_util;
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `indice`

```
    const i64 *indptr_;
    const IdxType *indice_;
    const DataType *data_;
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `indice_`

```
    const i64 *indptr_;
    const IdxType *indice_;
    const DataType *data_;
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `indptr`

```
class SparseVectorIter {
    const i64 *indptr_;
    const IdxType *indice_;
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `indptr_`

```
class SparseVectorIter {
    const i64 *indptr_;
    const IdxType *indice_;
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `indptr_end_`

```
    const DataType *data_;
    const i64 *indptr_end_;
    LabelType label_;
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `infinity`

```

export module infinity_core:hnsw_common;

```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:hnsw_common;

```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `infinity_exception`

```

import :infinity_exception;
import :sparse_util;
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `is_base_of_v`

```
export template <typename Filter, typename LabelType>
concept FilterConcept = requires(LabelType label) { std::is_same_v<Filter, std::nullopt_t> || st...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `is_same_v`

```
export template <typename Filter, typename LabelType>
concept FilterConcept = requires(LabelType label) { std::is_same_v<Filter, std::nullopt_t> || st...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `iter`

```
export template <typename Iterator, typename RtnType, typename LabelType>
concept DataIteratorConcept = requires(Iterator iter) {
    typename std::de...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `LabelType`

```

export template <typename Iterator, typename RtnType, typename LabelType>
concept DataIteratorConcept = requires(Iterator iter) {
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `LayerSize`

```
export using VertexListSize = i32;
export using LayerSize = i32;

```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `label`

```
    const DataType *const ptr_end_;
    LabelType label_;

```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `label_`

```
    const DataType *const ptr_end_;
    LabelType label_;

```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `lvq_buffer_size_`

```
export struct HnswConfig {
    size_t lvq_buffer_size_;
};
```

[↑ Back to docs](hnsw_common_cppm_docs.md)


## M

### `MeanType`

```

export using MeanType = double;
export using VertexType = i32;
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `MemIndexInserterIter1`

```
    // HnswIndexInMem::InsertVecs<Iter> needs row count which might be different with the vector count,
    // for example MemIndexInserterIter1<Multi...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `MultiVectorRef`

```
    // HnswIndexInMem::InsertVecs<Iter> needs row count which might be different with the vector count,
    // for example MemIndexInserterIter1<Multi...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `make_pair`

```
        ptr_ += dim_;
        return std::make_pair(ret, label_++);
    }
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `might`

```
    { iter.Next() } -> std::same_as<std::optional<std::pair<RtnType, LabelType>>>;
    // HnswIndexInMem::InsertVecs<Iter> needs row count which might...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `module`

```

export module infinity_core:hnsw_common;

```

[↑ Back to docs](hnsw_common_cppm_docs.md)


## N

### `Next`

```
    typename std::decay_t<Iterator>::ValueType;
    { iter.Next() } -> std::same_as<std::optional<std::pair<RtnType, LabelType>>>;
    // HnswIndexInM...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `needs`

```
    { iter.Next() } -> std::same_as<std::optional<std::pair<RtnType, LabelType>>>;
    // HnswIndexInMem::InsertVecs<Iter> needs row count which might...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `nnz`

```
        }
        i64 nnz = indptr_[1] - indptr_[0];
        const IdxType *indice = indice_ + indptr_[0];
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `nullopt`

```
        if (ret == ptr_end_) {
            return std::nullopt;
        }
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `nullopt_t`

```
export template <typename Filter, typename LabelType>
concept FilterConcept = requires(LabelType label) { std::is_same_v<Filter, std::nullopt_t> || st...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `offset`

```

    DenseVectorIter(ValueType ptr, size_t dim, size_t vec_num, LabelType offset = 0)
        : ptr_(ptr), dim_(dim), ptr_end_(ptr_ + dim * vec_num), ...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `operator`

```
public:
    virtual bool operator()(const LabelType &vertex_i) const = 0;
};
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `optimize_`

```
export struct HnswInsertConfig {
    bool optimize_;
};
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `optional`

```
    typename std::decay_t<Iterator>::ValueType;
    { iter.Next() } -> std::same_as<std::optional<std::pair<RtnType, LabelType>>>;
    // HnswIndexInM...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_common_cppm_docs.md)


## P

### `pair`

```
    typename std::decay_t<Iterator>::ValueType;
    { iter.Next() } -> std::same_as<std::optional<std::pair<RtnType, LabelType>>>;
    // HnswIndexInM...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `ptr`

```
class DenseVectorIter {
    const DataType *ptr_;
    const size_t dim_;
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `ptr_`

```
class DenseVectorIter {
    const DataType *ptr_;
    const size_t dim_;
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `ptr_end_`

```
    const size_t dim_;
    const DataType *const ptr_end_;
    LabelType label_;
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `public`

```

public:
    using This = DenseVectorIter<DataType, LabelType>;
```

[↑ Back to docs](hnsw_common_cppm_docs.md)


## R

### `RtnType`

```

export template <typename Iterator, typename RtnType, typename LabelType>
concept DataIteratorConcept = requires(Iterator iter) {
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `requires`

```
export template <typename Iterator, typename RtnType, typename LabelType>
concept DataIteratorConcept = requires(Iterator iter) {
    typename std::de...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `ret`

```

export constexpr size_t AlignTo(size_t a, size_t b) { return (a + b - 1) / b * b; }

```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `return`

```

export constexpr size_t AlignTo(size_t a, size_t b) { return (a + b - 1) / b * b; }

```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `row`

```
    { iter.Next() } -> std::same_as<std::optional<std::pair<RtnType, LabelType>>>;
    // HnswIndexInMem::InsertVecs<Iter> needs row count which might...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `SparseVecRef`

```
public:
    using ValueType = SparseVecRef<DataType, IdxType>;

```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `SparseVectorIter`

```
export template <typename DataType, typename IdxType, typename LabelType>
class SparseVectorIter {
    const i64 *indptr_;
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `Split`

```
    using This = DenseVectorIter<DataType, LabelType>;
    using Split = std::vector<This>;
    using ValueType = const DataType *;
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `SplitIter`

```
export template <typename Iter>
concept SplitIter = requires(Iter iter) { typename Iter::Split; };

```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `same_as`

```
    typename std::decay_t<Iterator>::ValueType;
    { iter.Next() } -> std::same_as<std::optional<std::pair<RtnType, LabelType>>>;
    // HnswIndexInM...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `size`

```
export struct HnswConfig {
    size_t lvq_buffer_size_;
};
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `size_t`

```
export struct HnswConfig {
    size_t lvq_buffer_size_;
};
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `sparse_util`

```
import :infinity_exception;
import :sparse_util;
import :default_values;
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `split`

```

    Split split() && {
        Split res;
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `std`

```
concept DataIteratorConcept = requires(Iterator iter) {
    typename std::decay_t<Iterator>::ValueType;
    { iter.Next() } -> std::same_as<std::optio...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `struct`

```

export struct HnswConfig {
    size_t lvq_buffer_size_;
```

[↑ Back to docs](hnsw_common_cppm_docs.md)


## T

### `This`

```
public:
    using This = DenseVectorIter<DataType, LabelType>;
    using Split = std::vector<This>;
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `template`

```

export template <typename Iterator, typename RtnType, typename LabelType>
concept DataIteratorConcept = requires(Iterator iter) {
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `typename`

```

export template <typename Iterator, typename RtnType, typename LabelType>
concept DataIteratorConcept = requires(Iterator iter) {
```

[↑ Back to docs](hnsw_common_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `using`

```

export using MeanType = double;
export using VertexType = i32;
```

[↑ Back to docs](hnsw_common_cppm_docs.md)


## V

### `ValueType`

```
concept DataIteratorConcept = requires(Iterator iter) {
    typename std::decay_t<Iterator>::ValueType;
    { iter.Next() } -> std::same_as<std::optio...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `VertexListSize`

```
export using VertexType = i32;
export using VertexListSize = i32;
export using LayerSize = i32;
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `VertexType`

```
export using MeanType = double;
export using VertexType = i32;
export using VertexListSize = i32;
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `vec_num`

```

    DenseVectorIter(ValueType ptr, size_t dim, size_t vec_num, LabelType offset = 0)
        : ptr_(ptr), dim_(dim), ptr_end_(ptr_ + dim * vec_num), ...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `vector`

```
    { iter.Next() } -> std::same_as<std::optional<std::pair<RtnType, LabelType>>>;
    // HnswIndexInMem::InsertVecs<Iter> needs row count which might...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `vertex_i`

```
public:
    virtual bool operator()(const LabelType &vertex_i) const = 0;
};
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `virtual`

```
public:
    virtual bool operator()(const LabelType &vertex_i) const = 0;
};
```

[↑ Back to docs](hnsw_common_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `which`

```
    { iter.Next() } -> std::same_as<std::optional<std::pair<RtnType, LabelType>>>;
    // HnswIndexInMem::InsertVecs<Iter> needs row count which might...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `while`

```
        ValueType head = ptr_;
        while (ptr_ != ptr_end_) {
            if (vec_num == DEFAULT_ITER_BATCH_SIZE) {
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_common_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](hnsw_common_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_common_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
