# Keywords Index: plain_vec_store.cppm

**Source:** `src/storage/knn_index/knn_hnsw/data_store/plain_vec_store.cppm`
**Total Keywords:** 166

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `Append`

```

    void Save(LocalFileHandle &file_handle) const { file_handle.Append(&dim_, sizeof(dim_)); }

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `ArrayPtr`

```
protected:
    ArrayPtr<OtherDataType, OwnMem> ptr_;

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `auto`

```
    static This LoadFromPtr(const char *&ptr, size_t cur_vec_num, const Meta &meta) {
        const auto *p = reinterpret_cast<const DataType *>(ptr);...
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `Base`

```
template <typename OtherDataType, bool OwnMem>
class PlainVecStoreInnerBase {
public:
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `bool`

```
    static This Make(size_t dim) { return This(dim); }
    static This Make(size_t dim, bool) { return This(dim); }

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `CONST`

```
public:
    void Dump(std::ostream &os) const { os << "[CONST] dim: " << dim_ << std::endl; }
};
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `char`

```

    static This LoadFromPtr(const char *&ptr) {
        size_t dim = ReadBufAdv<size_t>(ptr);
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `chunk_num`

```
                          size_t ck_size,
                          size_t chunk_num,
                          size_t last_chunk_size) {
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `chunk_size`

```
                          size_t chunk_num,
                          size_t last_chunk_size) {
        for (size_t i = 0; i < chunk_num; ++i) {
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `ck_size`

```
                          const Meta &meta,
                          size_t ck_size,
                          size_t chunk_num,
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `class`

```
export template <typename DataType>
class PlainVecStoreMeta {
public:
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `const`

```
    using This = PlainVecStoreMeta<DataType>;
    using StoreType = const DataType *;
    using QueryType = const DataType *;
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `cur_vec_num`

```

    size_t GetSizeInBytes(size_t cur_vec_num, const Meta &meta) const { return sizeof(OtherDataType) * cur_vec_num * meta.dim(); }

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)


## D

### `DataType`

```

export template <typename DataType>
class PlainVecStoreMeta {
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `DistanceType`

```
    using QueryType = const DataType *;
    using DistanceType = f32;

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `Dump`

```
public:
    void Dump(std::ostream &os) const { os << "[CONST] dim: " << dim_ << std::endl; }
};
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `data_store_util`

```
import :hnsw_common;
import :data_store_util;

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `data_type`

```

import data_type;
import serialize;
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `default`

```
public:
    PlainVecStoreInnerBase() = default;

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `defined`

```

#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
#include <xmmintrin.h>
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `dim`

```
private:
    PlainVecStoreMeta(size_t dim) : dim_(dim) {}

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `dim_`

```
private:
    PlainVecStoreMeta(size_t dim) : dim_(dim) {}

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `elif`

```
#include <xmmintrin.h>
#elif defined(__GNUC__) && defined(__aarch64__)
#include <simde/x86/sse.h>
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `endif`

```
#include <simde/x86/sse.h>
#endif

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `endl`

```
public:
    void Dump(std::ostream &os) const { os << "[CONST] dim: " << dim_ << std::endl; }
};
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `exchange`

```
    PlainVecStoreMeta() : dim_(0) {}
    // PlainVecStoreMeta(This &&other) : dim_(std::exchange(other.dim_, 0)) {}
    // PlainVecStoreMeta &operator...
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `explicit`

```
public:
    explicit PlainVecStoreInner(const DataType *ptr) { this->ptr_ = ptr; }
    PlainVecStoreInner() = default;
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `export`

```

export module infinity_core:plain_vec_store;

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)


## F

### `f32`

```
    using QueryType = const DataType *;
    using DistanceType = f32;

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `false`

```
export template <typename DataType>
class PlainVecStoreInner<DataType, false> : public PlainVecStoreInnerBase<DataType, false> {
    using This = Plai...
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `file_handle`

```

import :local_file_handle;
import :hnsw_common;
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `fixme`

```
    static This LoadFromPtr(const char *&ptr, size_t cur_vec_num, const Meta &meta) {
        const auto *p = reinterpret_cast<const DataType *>(ptr);...
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)


## G

### `Get`

```

    size_t GetSizeInBytes() const { return sizeof(size_t); }

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `GetSizeInBytes`

```

    size_t GetSizeInBytes() const { return sizeof(size_t); }

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `GetVec`

```
    // Get size of vector in search
    size_t GetVecSizeInBytes() const { return sizeof(DataType) * dim_; }

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `GetVecMut`

```

    void SetVec(size_t idx, const DataType *vec, const Meta &meta, size_t &mem_usage) { std::copy(vec, vec + meta.dim(), GetVecMut(idx, meta)); }

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `GetVecSizeInBytes`

```
    // Get size of vector in search
    size_t GetVecSizeInBytes() const { return sizeof(DataType) * dim_; }

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `GetVecToQuery`

```

    const OtherDataType *GetVecToQuery(size_t idx, const Meta &meta) const { return GetVec(idx, meta); }

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `get`

```
    void Save(LocalFileHandle &file_handle, size_t cur_vec_num, const Meta &meta) const {
        file_handle.Append(ptr_.get(), sizeof(OtherDataType)...
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)


## H

### `hnsw_common`

```
import :local_file_handle;
import :hnsw_common;
import :data_store_util;
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `idx`

```

    const OtherDataType *GetVec(size_t idx, const Meta &meta) const { return ptr_.get() + idx * meta.dim(); }

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `import`

```

import :local_file_handle;
import :hnsw_common;
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `infinity`

```

export module infinity_core:plain_vec_store;

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:plain_vec_store;

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `inners`

```
    static void SaveToPtr(LocalFileHandle &file_handle,
                          const std::vector<const This *> &inners,
                          c...
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `int`

```
#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
#include <xmmintrin.h>
#elif defined(__GNUC__) && defined(__aarch64__)
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `Load`

```

    static This Load(LocalFileHandle &file_handle) {
        size_t dim;
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `LoadFromPtr`

```

    static This LoadFromPtr(const char *&ptr) {
        size_t dim = ReadBufAdv<size_t>(ptr);
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `LocalFileHandle`

```

    void Save(LocalFileHandle &file_handle) const { file_handle.Append(&dim_, sizeof(dim_)); }

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `last_chunk_size`

```
                          size_t chunk_num,
                          size_t last_chunk_size) {
        for (size_t i = 0; i < chunk_num; ++i) {
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `local_file_handle`

```

import :local_file_handle;
import :hnsw_common;
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)


## M

### `Make`

```

    static This Make(size_t dim) { return This(dim); }
    static This Make(size_t dim, bool) { return This(dim); }
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `MakeQuery`

```

    QueryType MakeQuery(const DataType *vec) const { return vec; }

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `Meta`

```
export template <typename DataType>
class PlainVecStoreMeta {
public:
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `make_unique`

```
protected:
    PlainVecStoreInner(size_t max_vec_num, const Meta &meta) { this->ptr_ = std::make_unique<DataType[]>(max_vec_num * meta.dim()); }

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `max_vec_num`

```
protected:
    PlainVecStoreInner(size_t max_vec_num, const Meta &meta) { this->ptr_ = std::make_unique<DataType[]>(max_vec_num * meta.dim()); }

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `mem_usage`

```

    static This Make(size_t max_vec_num, const Meta &meta, size_t &mem_usage) {
        mem_usage += sizeof(DataType) * max_vec_num * meta.dim();
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `memcpy`

```
        This ret(max_vec_num, meta);
        std::memcpy(ret.ptr_.get(), ptr, sizeof(DataType) * cur_vec_num * meta.dim());
        ptr += sizeof(Data...
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `meta`

```

    size_t GetSizeInBytes(size_t cur_vec_num, const Meta &meta) const { return sizeof(OtherDataType) * cur_vec_num * meta.dim(); }

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)


## O

### `OtherDataType`

```

template <typename OtherDataType, bool OwnMem>
class PlainVecStoreInnerBase {
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `OwnMem`

```

template <typename OtherDataType, bool OwnMem>
class PlainVecStoreInnerBase {
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `offset`

```
public:
    void Dump(std::ostream &os, size_t offset, size_t chunk_size, const Meta &meta) const {
        for (int i = 0; i < (int)chunk_size; i++) ...
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `operator`

```
    // PlainVecStoreMeta(This &&other) : dim_(std::exchange(other.dim_, 0)) {}
    // PlainVecStoreMeta &operator=(This &&other) {
    //     if (this...
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `ostream`

```
public:
    void Dump(std::ostream &os) const { os << "[CONST] dim: " << dim_ << std::endl; }
};
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `other`

```
    PlainVecStoreMeta() : dim_(0) {}
    // PlainVecStoreMeta(This &&other) : dim_(std::exchange(other.dim_, 0)) {}
    // PlainVecStoreMeta &operator...
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)


## P

### `PlainVecStoreInner`

```
template <typename OtherDataType, bool OwnMem>
class PlainVecStoreInnerBase {
public:
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `PlainVecStoreInnerBase`

```
template <typename OtherDataType, bool OwnMem>
class PlainVecStoreInnerBase {
public:
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `PlainVecStoreMeta`

```
export template <typename DataType>
class PlainVecStoreMeta {
public:
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `Prefetch`

```

    void Prefetch(VertexType vec_i, const Meta &meta) const { _mm_prefetch(reinterpret_cast<const char *>(GetVec(vec_i, meta)), _MM_HINT_T0); }

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `plain_vec_store`

```

export module infinity_core:plain_vec_store;

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `private`

```

private:
    PlainVecStoreMeta(size_t dim) : dim_(dim) {}
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `protected`

```

protected:
    ArrayPtr<OtherDataType, OwnMem> ptr_;
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `ptr`

```

    static This LoadFromPtr(const char *&ptr) {
        size_t dim = ReadBufAdv<size_t>(ptr);
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `ptr_`

```
    void Save(LocalFileHandle &file_handle, size_t cur_vec_num, const Meta &meta) const {
        file_handle.Append(ptr_.get(), sizeof(OtherDataType)...
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `public`

```
class PlainVecStoreMeta {
public:
    using This = PlainVecStoreMeta<DataType>;
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)


## Q

### `QueryType`

```
    using StoreType = const DataType *;
    using QueryType = const DataType *;
    using DistanceType = f32;
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)


## R

### `Read`

```
        size_t dim;
        file_handle.Read(&dim, sizeof(dim));
        return This(dim);
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `ReadBufAdv`

```
    static This LoadFromPtr(const char *&ptr) {
        size_t dim = ReadBufAdv<size_t>(ptr);
        return This(dim);
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `reinterpret_cast`

```

    void Prefetch(VertexType vec_i, const Meta &meta) const { _mm_prefetch(reinterpret_cast<const char *>(GetVec(vec_i, meta)), _MM_HINT_T0); }

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `ret`

```
    //     }
    //     return *this;
    // }
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `return`

```
    //     }
    //     return *this;
    // }
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)


## S

### `Save`

```

    void Save(LocalFileHandle &file_handle) const { file_handle.Append(&dim_, sizeof(dim_)); }

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `SaveToPtr`

```

    static void SaveToPtr(LocalFileHandle &file_handle,
                          const std::vector<const This *> &inners,
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `SetVec`

```

    void SetVec(size_t idx, const DataType *vec, const Meta &meta, size_t &mem_usage) { std::copy(vec, vec + meta.dim(), GetVecMut(idx, meta)); }

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `StoreType`

```
    using This = PlainVecStoreMeta<DataType>;
    using StoreType = const DataType *;
    using QueryType = const DataType *;
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `search`

```

    // Get size of vector in search
    size_t GetVecSizeInBytes() const { return sizeof(DataType) * dim_; }
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `serialize`

```
import data_type;
import serialize;

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `simde`

```
#elif defined(__GNUC__) && defined(__aarch64__)
#include <simde/x86/sse.h>
#endif
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `size`

```
private:
    PlainVecStoreMeta(size_t dim) : dim_(dim) {}

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `size_t`

```
private:
    PlainVecStoreMeta(size_t dim) : dim_(dim) {}

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `sizeof`

```

    size_t GetSizeInBytes() const { return sizeof(size_t); }

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `sse`

```

#include <cassert>

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `static`

```

    static This Make(size_t dim) { return This(dim); }
    static This Make(size_t dim, bool) { return This(dim); }
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)


## T

### `This`

```
public:
    using This = PlainVecStoreMeta<DataType>;
    using StoreType = const DataType *;
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `template`

```

export template <typename DataType>
class PlainVecStoreMeta {
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `typename`

```

export template <typename DataType>
class PlainVecStoreMeta {
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `using`

```
public:
    using This = PlainVecStoreMeta<DataType>;
    using StoreType = const DataType *;
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `VertexType`

```

    void Prefetch(VertexType vec_i, const Meta &meta) const { _mm_prefetch(reinterpret_cast<const char *>(GetVec(vec_i, meta)), _MM_HINT_T0); }

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `vec`

```

export module infinity_core:plain_vec_store;

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `vec_i`

```

    void Prefetch(VertexType vec_i, const Meta &meta) const { _mm_prefetch(reinterpret_cast<const char *>(GetVec(vec_i, meta)), _MM_HINT_T0); }

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `vector`

```

    // Get size of vector in search
    size_t GetVecSizeInBytes() const { return sizeof(DataType) * dim_; }
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `void`

```

    void Save(LocalFileHandle &file_handle) const { file_handle.Append(&dim_, sizeof(dim_)); }

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)


## X

### `x86`

```

#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
#include <xmmintrin.h>
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `xmmintrin`

```
#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
#include <xmmintrin.h>
#elif defined(__GNUC__) && defined(__aarch64__)
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](plain_vec_store_cppm_docs.md)


## _

### `_mm_prefetch`

```

    void Prefetch(VertexType vec_i, const Meta &meta) const { _mm_prefetch(reinterpret_cast<const char *>(GetVec(vec_i, meta)), _MM_HINT_T0); }

```

[↑ Back to docs](plain_vec_store_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
