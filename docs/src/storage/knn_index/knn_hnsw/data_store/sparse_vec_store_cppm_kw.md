# Keywords Index: sparse_vec_store.cppm

**Source:** `src/storage/knn_index/knn_hnsw/data_store/sparse_vec_store.cppm`
**Total Keywords:** 157

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `Append`

```

    void Save(LocalFileHandle &file_handle) const { file_handle.Append(&max_dim_, sizeof(max_dim_)); }

```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `auto`

```
    static This Make(size_t max_vec_num, const Meta &meta, size_t &mem_usage) {
        auto ret = This(max_vec_num, meta);
        mem_usage += sizeo...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `bool`

```
    using QueryType = SparseVecRef<DataType, IdxType>;
    using DistanceType = std::conditional_t<std::is_same_v<DataType, bool>, IdxType, std::condi...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `CONST`

```
public:
    void Dump(std::ostream &os) const { os << "[CONST] max dim: " << max_dim_ << std::endl; }
};
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `char`

```
        const SparseVecEle &vec = vecs_[idx];
        _mm_prefetch((const char *)vec.indices_.get(), _MM_HINT_T0);
        _mm_prefetch((const char *)...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `chunk_size`

```
public:
    void Dump(std::ostream &os, size_t offset, size_t chunk_size, const Meta &meta) const {
        for (int i = 0; i < (int)chunk_size; ++i) ...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `class`

```
export template <typename DataType, typename IdxType>
class SparseVecStoreMeta {
public:
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `conditional_t`

```
    using QueryType = SparseVecRef<DataType, IdxType>;
    using DistanceType = std::conditional_t<std::is_same_v<DataType, bool>, IdxType, std::condi...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `const`

```

    void Save(LocalFileHandle &file_handle) const { file_handle.Append(&max_dim_, sizeof(max_dim_)); }

```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `cur_vec_num`

```

    void Save(LocalFileHandle &file_handle, size_t cur_vec_num, const Meta &meta) const {
        size_t nnz = 0;
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)


## D

### `DataType`

```

export template <typename DataType, typename IdxType>
class SparseVecStoreMeta {
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `DistanceType`

```
    using QueryType = SparseVecRef<DataType, IdxType>;
    using DistanceType = std::conditional_t<std::is_same_v<DataType, bool>, IdxType, std::condi...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `Dump`

```
public:
    void Dump(std::ostream &os) const { os << "[CONST] max dim: " << max_dim_ << std::endl; }
};
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `data`

```
        auto indice = std::make_unique_for_overwrite<IdxType[]>(nnz);
        auto data = std::make_unique_for_overwrite<DataType[]>(nnz);
        for...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `data_`

```
            std::copy(vec.indices_.get(), vec.indices_.get() + vec.nnz_, indice.get() + indptr[i]);
            std::copy(vec.data_.get(), vec.data_.g...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `default`

```
public:
    SparseVecStoreMeta() = default;
    static This Make(size_t max_dim) { return This(max_dim); }
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `defined`

```

#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
#include <xmmintrin.h>
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `dim`

```
private:
    SparseVecStoreMeta(size_t max_dim) : max_dim_(max_dim) {}

```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `dst`

```
    void SetVec(size_t idx, const SparseVecRef &vec, const Meta &meta, size_t &mem_usage) {
        SparseVecEle &dst = vecs_[idx];
        dst.nnz_ =...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `elif`

```
#include <xmmintrin.h>
#elif defined(__GNUC__) && defined(__aarch64__)
#include <simde/x86/sse.h>
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `endif`

```
#include <simde/x86/sse.h>
#endif

```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `endl`

```
public:
    void Dump(std::ostream &os) const { os << "[CONST] max dim: " << max_dim_ << std::endl; }
};
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `export`

```

export module infinity_core:sparse_vec_store;

```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)


## F

### `f32`

```
    using QueryType = SparseVecRef<DataType, IdxType>;
    using DistanceType = std::conditional_t<std::is_same_v<DataType, bool>, IdxType, std::condi...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `f64`

```
    using QueryType = SparseVecRef<DataType, IdxType>;
    using DistanceType = std::conditional_t<std::is_same_v<DataType, bool>, IdxType, std::condi...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `file_handle`

```

import :local_file_handle;
import :hnsw_common;
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)


## G

### `Get`

```

    // Get size of vector in search
    size_t GetVecSizeInBytes() const { return sizeof(DataType) * max_dim_; }
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `GetVec`

```
    // Get size of vector in search
    size_t GetVecSizeInBytes() const { return sizeof(DataType) * max_dim_; }

```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `GetVecSizeInBytes`

```
    // Get size of vector in search
    size_t GetVecSizeInBytes() const { return sizeof(DataType) * max_dim_; }

```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `GetVecToQuery`

```

    SparseVecRef GetVecToQuery(size_t idx, const Meta &meta) const { return GetVec(idx, meta); }

```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `get`

```
            const SparseVecEle &vec = vecs_[i];
            std::copy(vec.indices_.get(), vec.indices_.get() + vec.nnz_, indice.get() + indptr[i]);
  ...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)


## H

### `hnsw_common`

```
import :local_file_handle;
import :hnsw_common;
import :sparse_util;
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)


## I

### `IdxType`

```

export template <typename DataType, typename IdxType>
class SparseVecStoreMeta {
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `i32`

```
        file_handle.Append(&nnz, sizeof(nnz));
        auto indptr = std::make_unique_for_overwrite<i32[]>(cur_vec_num + 1);
        indptr[0] = 0;
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `idx`

```

    void SetVec(size_t idx, const SparseVecRef &vec, const Meta &meta, size_t &mem_usage) {
        SparseVecEle &dst = vecs_[idx];
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `import`

```

import :local_file_handle;
import :hnsw_common;
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `include`

```
#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
#include <xmmintrin.h>
#elif defined(__GNUC__) && defined(__aarch64__)
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `indice`

```
        indptr[0] = 0;
        auto indice = std::make_unique_for_overwrite<IdxType[]>(nnz);
        auto data = std::make_unique_for_overwrite<DataTy...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `indices_`

```
            const SparseVecEle &vec = vecs_[i];
            std::copy(vec.indices_.get(), vec.indices_.get() + vec.nnz_, indice.get() + indptr[i]);
  ...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `indptr`

```
        file_handle.Append(&nnz, sizeof(nnz));
        auto indptr = std::make_unique_for_overwrite<i32[]>(cur_vec_num + 1);
        indptr[0] = 0;
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `infinity`

```

export module infinity_core:sparse_vec_store;

```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:sparse_vec_store;

```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `int`

```
#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
#include <xmmintrin.h>
#elif defined(__GNUC__) && defined(__aarch64__)
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `is_same_v`

```
    using QueryType = SparseVecRef<DataType, IdxType>;
    using DistanceType = std::conditional_t<std::is_same_v<DataType, bool>, IdxType, std::condi...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `Load`

```

    static This Load(LocalFileHandle &file_handle) {
        size_t max_dim;
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `LocalFileHandle`

```

    void Save(LocalFileHandle &file_handle) const { file_handle.Append(&max_dim_, sizeof(max_dim_)); }

```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `local_file_handle`

```

import :local_file_handle;
import :hnsw_common;
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)


## M

### `Make`

```
    SparseVecStoreMeta() = default;
    static This Make(size_t max_dim) { return This(max_dim); }
    static This Make(size_t max_dim, bool) { return...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `MakeQuery`

```

    QueryType MakeQuery(QueryVecType vec) const { return vec; }

```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `Meta`

```
export template <typename DataType, typename IdxType>
class SparseVecStoreMeta {
public:
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `make_unique_for_overwrite`

```
private:
    SparseVecStoreInner(size_t max_vec_num, const Meta &meta) : vecs_(std::make_unique_for_overwrite<SparseVecEle[]>(max_vec_num)) {}

```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `max`

```
private:
    SparseVecStoreMeta(size_t max_dim) : max_dim_(max_dim) {}

```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `max_dim`

```
private:
    SparseVecStoreMeta(size_t max_dim) : max_dim_(max_dim) {}

```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `max_dim_`

```
private:
    SparseVecStoreMeta(size_t max_dim) : max_dim_(max_dim) {}

```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `max_vec_num`

```
private:
    SparseVecStoreInner(size_t max_vec_num, const Meta &meta) : vecs_(std::make_unique_for_overwrite<SparseVecEle[]>(max_vec_num)) {}

```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `mem_usage`

```

    static This Make(size_t max_vec_num, const Meta &meta, size_t &mem_usage) {
        auto ret = This(max_vec_num, meta);
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `meta`

```
private:
    SparseVecStoreInner(size_t max_vec_num, const Meta &meta) : vecs_(std::make_unique_for_overwrite<SparseVecEle[]>(max_vec_num)) {}

```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `nnz`

```
    void Save(LocalFileHandle &file_handle, size_t cur_vec_num, const Meta &meta) const {
        size_t nnz = 0;
        for (size_t i = 0; i < cur_v...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `nnz_`

```
        for (size_t i = 0; i < cur_vec_num; ++i) {
            nnz += vecs_[i].nnz_;
        }
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `offset`

```
public:
    void Dump(std::ostream &os, size_t offset, size_t chunk_size, const Meta &meta) const {
        for (int i = 0; i < (int)chunk_size; ++i) ...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `optimize`

```
        mem_usage += sizeof(SparseVecEle) * max_vec_num;
        for (size_t i = 0; i < cur_vec_num; ++i) { // todo: optimize it
            SparseVec...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `ostream`

```
public:
    void Dump(std::ostream &os) const { os << "[CONST] max dim: " << max_dim_ << std::endl; }
};
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)


## P

### `Prefetch`

```

    void Prefetch(size_t idx, const Meta &meta) const {
        const SparseVecEle &vec = vecs_[idx];
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `private`

```

private:
    SparseVecStoreMeta(size_t max_dim) : max_dim_(max_dim) {}
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `public`

```
class SparseVecStoreMeta {
public:
    using This = SparseVecStoreMeta<DataType, IdxType>;
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)


## Q

### `QueryType`

```
    using StoreType = SparseVecRef<DataType, IdxType>;
    using QueryType = SparseVecRef<DataType, IdxType>;
    using DistanceType = std::conditiona...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `QueryVecType`

```
    using This = SparseVecStoreMeta<DataType, IdxType>;
    using QueryVecType = SparseVecRef<DataType, IdxType>;
    using StoreType = SparseVecRef<D...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)


## R

### `Read`

```
        size_t max_dim;
        file_handle.Read(&max_dim, sizeof(max_dim));
        return This(max_dim);
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `ret`

```
    SparseVecStoreMeta() = default;
    static This Make(size_t max_dim) { return This(max_dim); }
    static This Make(size_t max_dim, bool) { return...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `return`

```
    SparseVecStoreMeta() = default;
    static This Make(size_t max_dim) { return This(max_dim); }
    static This Make(size_t max_dim, bool) { return...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)


## S

### `Save`

```

    void Save(LocalFileHandle &file_handle) const { file_handle.Append(&max_dim_, sizeof(max_dim_)); }

```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `SetVec`

```

    void SetVec(size_t idx, const SparseVecRef &vec, const Meta &meta, size_t &mem_usage) {
        SparseVecEle &dst = vecs_[idx];
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `SparseVecEle`

```
    using SparseVecRef = SparseVecRef<DataType, IdxType>;
    using SparseVecEle = SparseVecEle<DataType, IdxType>;

```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `SparseVecRef`

```
    using This = SparseVecStoreMeta<DataType, IdxType>;
    using QueryVecType = SparseVecRef<DataType, IdxType>;
    using StoreType = SparseVecRef<D...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `SparseVecStoreInner`

```
export template <typename DataType, typename IdxType>
class SparseVecStoreInner {
public:
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `SparseVecStoreMeta`

```
export template <typename DataType, typename IdxType>
class SparseVecStoreMeta {
public:
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `StoreType`

```
    using QueryVecType = SparseVecRef<DataType, IdxType>;
    using StoreType = SparseVecRef<DataType, IdxType>;
    using QueryType = SparseVecRef<Da...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `search`

```

    // Get size of vector in search
    size_t GetVecSizeInBytes() const { return sizeof(DataType) * max_dim_; }
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `simde`

```
#elif defined(__GNUC__) && defined(__aarch64__)
#include <simde/x86/sse.h>
#endif
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `size`

```
private:
    SparseVecStoreMeta(size_t max_dim) : max_dim_(max_dim) {}

```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `size_t`

```
private:
    SparseVecStoreMeta(size_t max_dim) : max_dim_(max_dim) {}

```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `sizeof`

```

    void Save(LocalFileHandle &file_handle) const { file_handle.Append(&max_dim_, sizeof(max_dim_)); }

```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `sparse_util`

```
import :hnsw_common;
import :sparse_util;

```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `sparse_vec_store`

```

export module infinity_core:sparse_vec_store;

```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `sse`

```
#elif defined(__GNUC__) && defined(__aarch64__)
#include <simde/x86/sse.h>
#endif
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `static`

```
    SparseVecStoreMeta() = default;
    static This Make(size_t max_dim) { return This(max_dim); }
    static This Make(size_t max_dim, bool) { return...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)


## T

### `This`

```
public:
    using This = SparseVecStoreMeta<DataType, IdxType>;
    using QueryVecType = SparseVecRef<DataType, IdxType>;
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `template`

```

export template <typename DataType, typename IdxType>
class SparseVecStoreMeta {
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `todo`

```
        mem_usage += sizeof(SparseVecEle) * max_vec_num;
        for (size_t i = 0; i < cur_vec_num; ++i) { // todo: optimize it
            SparseVec...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `typename`

```

export template <typename DataType, typename IdxType>
class SparseVecStoreMeta {
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `unique_ptr`

```
private:
    std::unique_ptr<SparseVecEle[]> vecs_;

```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `using`

```
public:
    using This = SparseVecStoreMeta<DataType, IdxType>;
    using QueryVecType = SparseVecRef<DataType, IdxType>;
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `vec`

```

export module infinity_core:sparse_vec_store;

```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `vecs_`

```
private:
    SparseVecStoreInner(size_t max_vec_num, const Meta &meta) : vecs_(std::make_unique_for_overwrite<SparseVecEle[]>(max_vec_num)) {}

```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `vector`

```

    // Get size of vector in search
    size_t GetVecSizeInBytes() const { return sizeof(DataType) * max_dim_; }
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `void`

```

    void Save(LocalFileHandle &file_handle) const { file_handle.Append(&max_dim_, sizeof(max_dim_)); }

```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)


## X

### `x86`

```

#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
#include <xmmintrin.h>
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `xmmintrin`

```
#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
#include <xmmintrin.h>
#elif defined(__GNUC__) && defined(__aarch64__)
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)


## _

### `_mm_prefetch`

```
        const SparseVecEle &vec = vecs_[idx];
        _mm_prefetch((const char *)vec.indices_.get(), _MM_HINT_T0);
        _mm_prefetch((const char *)...
```

[↑ Back to docs](sparse_vec_store_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
