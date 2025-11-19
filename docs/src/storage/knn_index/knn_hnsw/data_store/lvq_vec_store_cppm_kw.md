# Keywords Index: lvq_vec_store.cppm

**Source:** `src/storage/knn_index/knn_hnsw/data_store/lvq_vec_store.cppm`
**Total Keywords:** 249

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `Append`

```
    void Save(LocalFileHandle &file_handle) const {
        file_handle.Append(&dim_, sizeof(dim_));
        file_handle.Append(mean_.get(), sizeof(Me...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `ArrayPtr`

```

    ArrayPtr<MeanType, OwnMem> mean_;
    GlobalCacheType global_cache_;
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `auto`

```
        for (size_t j = 0; j < dim_; ++j) {
            auto x = static_cast<DataType>(src[j] - mean_[j]);
            lower = std::min(lower, x);
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `Base`

```
template <typename DataType, typename CompressType, typename LVQCache, bool OwnMem>
class LVQVecStoreMetaBase {
public:
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `bias`

```
    DataType scale_;
    DataType bias_;
    LocalCacheType local_cache_;
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `bias_`

```
    DataType scale_;
    DataType bias_;
    LocalCacheType local_cache_;
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `bool`

```

export template <typename DataType, typename CompressType, typename LVQCache, bool OwnMem>
class LVQVecStoreInner;
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `break`

```
            } else {
                break;
            }
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `CONST`

```
    void Dump(std::ostream &os) const {
        os << "[CONST] dim: " << dim_ << ", compress_data_size: " << compress_data_size_ << std::endl;
       ...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `Compress`

```

export template <typename DataType, typename LocalCacheType, typename CompressType>
struct LVQData {
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `CompressTo`

```
        LVQQuery query(compress_data_size_);
        CompressTo(vec, query.inner_.get());
        return query;
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `CompressType`

```

export template <typename DataType, typename LocalCacheType, typename CompressType>
struct LVQData {
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `char`

```

        LVQQuery(size_t compress_data_size) : inner_(new(new char[compress_data_size]) LVQData) {}
        LVQQuery(size_t compress_data_size, const ...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `chunk_num`

```
                          size_t ck_size,
                          size_t chunk_num,
                          size_t last_chunk_size) {
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `chunk_size`

```
                          size_t chunk_num,
                          size_t last_chunk_size) {
        for (size_t i = 0; i < chunk_num; ++i) {
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `ck_size`

```
                          const Meta &meta,
                          size_t ck_size,
                          size_t chunk_num,
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `class`

```
export template <typename DataType, typename CompressType, typename LVQCache, bool OwnMem>
class LVQVecStoreInner;

```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `compress`

```
    LocalCacheType local_cache_;
    CompressType compress_vec_[];
};
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `compress_data_size`

```

        LVQQuery(size_t compress_data_size) : inner_(new(new char[compress_data_size]) LVQData) {}
        LVQQuery(size_t compress_data_size, const ...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `compress_data_size_`

```
public:
    LVQVecStoreMetaBase() : dim_(0), compress_data_size_(0), normalize_(false) {}
    LVQVecStoreMetaBase(This &&other)
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `compress_vec`

```
    LocalCacheType local_cache_;
    CompressType compress_vec_[];
};
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `compress_vec_`

```
    LocalCacheType local_cache_;
    CompressType compress_vec_[];
};
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `const`

```
        std::unique_ptr<LVQData> inner_;
        LVQData *operator->() const { return inner_.get(); }

```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `const_cast`

```
        size_t dim = ReadBufAdv<size_t>(ptr);
        auto *mean = reinterpret_cast<MeanType *>(const_cast<char *>(ptr));
        ptr += sizeof(MeanTy...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `constexpr`

```
    static_assert(std::is_same<CompressType, i8>() || std::is_same<CompressType, void>());
    constexpr static size_t max_bucket_idx_ = std::numeric_...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `cur_vec_num`

```
        auto temp_decompress = std::make_unique<DataType[]>(this->dim_);
        size_t cur_vec_num = 0;
        for (const auto [inner, size] : inner...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)


## D

### `DataIteratorConcept`

```

    template <typename LabelType, DataIteratorConcept<const DataType *, LabelType> Iterator>
    void Optimize(Iterator &&query_iter, const std::vect...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `DataType`

```

export template <typename DataType, typename LocalCacheType, typename CompressType>
struct LVQData {
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `Decompress`

```
protected:
    void DecompressByMeanTo(const LVQData *src, const MeanType *mean, DataType *dest) const {
        const CompressType *compress = src->c...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `DecompressByMeanTo`

```
protected:
    void DecompressByMeanTo(const LVQData *src, const MeanType *mean, DataType *dest) const {
        const CompressType *compress = src->c...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `DecompressTo`

```

    void DecompressTo(const LVQData *src, DataType *dest) const { DecompressByMeanTo(src, mean_.get(), dest); };

```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `DistanceType`

```
    using QueryType = LVQQuery;
    using DistanceType = f32;
};
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `Dump`

```
public:
    void Dump(std::ostream &os) const {
        os << "[CONST] dim: " << dim_ << ", compress_data_size: " << compress_data_size_ << std::endl;
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `DumpGlobalCache`

```
        os << std::endl;
        LVQCache::DumpGlobalCache(os, global_cache_);
    }
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `DumpLocalCache`

```
            os << std::endl;
            LVQCache::DumpLocalCache(os, vec->local_cache_);
        }
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `data`

```
import :hnsw_common;
import :data_store_util;

```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `data_store_util`

```
import :hnsw_common;
import :data_store_util;

```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `default`

```
        }
        LVQQuery(LVQQuery &&other) = default;
        ~LVQQuery() { delete[] reinterpret_cast<char *>(inner_.release()); }
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `defined`

```

#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
#include <xmmintrin.h>
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `delete`

```
        LVQQuery(LVQQuery &&other) = default;
        ~LVQQuery() { delete[] reinterpret_cast<char *>(inner_.release()); }
    };
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `dest`

```

    void CompressTo(const DataType *src, LVQData *dest) const {
        std::unique_ptr<DataType[]> normalized;
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `dim`

```
public:
    LVQVecStoreMetaBase() : dim_(0), compress_data_size_(0), normalize_(false) {}
    LVQVecStoreMetaBase(This &&other)
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `dim_`

```
public:
    LVQVecStoreMetaBase() : dim_(0), compress_data_size_(0), normalize_(false) {}
    LVQVecStoreMetaBase(This &&other)
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `elif`

```
#include <xmmintrin.h>
#elif defined(__GNUC__) && defined(__aarch64__)
#include <simde/x86/sse.h>
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `else`

```
                std::fill(normalized.get(), normalized.get() + this->dim_, 0);
            } else {
                for (size_t j = 0; j < this->dim_;...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `endif`

```
#include <simde/x86/sse.h>
#endif

```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `endl`

```
    void Dump(std::ostream &os) const {
        os << "[CONST] dim: " << dim_ << ", compress_data_size: " << compress_data_size_ << std::endl;
       ...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `exchange`

```
    LVQVecStoreMetaBase(This &&other)
        : dim_(std::exchange(other.dim_, 0)), compress_data_size_(std::exchange(other.compress_data_size_, 0)), ...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `export`

```

export module infinity_core:lvq_vec_store;

```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)


## F

### `f32`

```
    using QueryType = LVQQuery;
    using DistanceType = f32;
};
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `false`

```
public:
    LVQVecStoreMetaBase() : dim_(0), compress_data_size_(0), normalize_(false) {}
    LVQVecStoreMetaBase(This &&other)
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `file_handle`

```

import :local_file_handle;
import :hnsw_common;
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `fill`

```
            if (norm == 0) {
                std::fill(normalized.get(), normalized.get() + this->dim_, 0);
            } else {
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `floor`

```
            for (size_t j = 0; j < dim_; ++j) {
                auto c = std::floor((src[j] - mean_[j] - bias) * scale_inv + 0.5);
                ass...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)


## G

### `Get`

```

    size_t GetSizeInBytes() const { return sizeof(dim_) + sizeof(MeanType) * dim_ + sizeof(GlobalCacheType); }

```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `GetSizeInBytes`

```

    size_t GetSizeInBytes() const { return sizeof(dim_) + sizeof(MeanType) * dim_ + sizeof(GlobalCacheType); }

```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `GetVec`

```
    // Get size of vector in search
    size_t GetVecSizeInBytes() const { return compress_data_size_; }

```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `GetVecMut`

```

    void SetVec(size_t idx, const DataType *vec, const Meta &meta, size_t &mem_usage) { meta.CompressTo(vec, GetVecMut(idx, meta)); }

```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `GetVecSizeInBytes`

```
    // Get size of vector in search
    size_t GetVecSizeInBytes() const { return compress_data_size_; }

```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `GetVecToQuery`

```

    QueryType GetVecToQuery(size_t idx, const Meta &meta) const { return QueryType(meta.compress_data_size(), GetVec(idx, meta)); }

```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `GlobalCacheType`

```
    using LocalCacheType = LVQCache::LocalCacheType;
    using GlobalCacheType = LVQCache::GlobalCacheType;
    using LVQData = LVQVecStoreMetaType<Da...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `get`

```
        std::unique_ptr<LVQData> inner_;
        LVQData *operator->() const { return inner_.get(); }

```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `global_cache`

```
        : dim_(std::exchange(other.dim_, 0)), compress_data_size_(std::exchange(other.compress_data_size_, 0)), mean_(std::move(other.mean_)),
       ...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `global_cache_`

```
        : dim_(std::exchange(other.dim_, 0)), compress_data_size_(std::exchange(other.compress_data_size_, 0)), mean_(std::move(other.mean_)),
       ...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)


## H

### `hnsw_common`

```
import :local_file_handle;
import :hnsw_common;
import :data_store_util;
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `Inner`

```
export template <typename DataType, typename CompressType, typename LVQCache, bool OwnMem>
class LVQVecStoreInner;

```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `Iterator`

```

    template <typename LabelType, DataIteratorConcept<const DataType *, LabelType> Iterator>
    void Optimize(Iterator &&query_iter, const std::vect...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `idx`

```
    static_assert(std::is_same<CompressType, i8>() || std::is_same<CompressType, void>());
    constexpr static size_t max_bucket_idx_ = std::numeric_...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `import`

```

import :local_file_handle;
import :hnsw_common;
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `infinity`

```

export module infinity_core:lvq_vec_store;

```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:lvq_vec_store;

```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `inner`

```
    struct LVQQuery {
        std::unique_ptr<LVQData> inner_;
        LVQData *operator->() const { return inner_.get(); }
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `inner_`

```
    struct LVQQuery {
        std::unique_ptr<LVQData> inner_;
        LVQData *operator->() const { return inner_.get(); }
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `inners`

```
    template <typename LabelType, DataIteratorConcept<const DataType *, LabelType> Iterator>
    void Optimize(Iterator &&query_iter, const std::vecto...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `int`

```
#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
#include <xmmintrin.h>
#elif defined(__GNUC__) && defined(__aarch64__)
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `is_same`

```
    // Compress type must be i8 temporarily
    static_assert(std::is_same<CompressType, i8>() || std::is_same<CompressType, void>());
    constexpr s...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `is_same_v`

```
        file_handle.Read(meta.mean_.get(), sizeof(MeanType) * dim);
        if constexpr (!std::is_same_v<GlobalCacheType, std::tuple<>>) {
          ...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `LVQCache`

```

export template <typename DataType, typename CompressType, typename LVQCache, bool OwnMem>
class LVQVecStoreInner;
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `LVQData`

```
export template <typename DataType, typename LocalCacheType, typename CompressType>
struct LVQData {
    DataType scale_;
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `LVQQuery`

```
    using LVQData = LVQData<DataType, LocalCacheType, CompressType>;
    struct LVQQuery {
        std::unique_ptr<LVQData> inner_;
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `LVQVecStoreInner`

```
export template <typename DataType, typename CompressType, typename LVQCache, bool OwnMem>
class LVQVecStoreInner;

```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `LVQVecStoreInnerBase`

```
template <typename DataType, typename CompressType, typename LVQCache, bool OwnMem>
class LVQVecStoreInnerBase {
public:
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `LVQVecStoreMeta`

```
export template <typename DataType, typename CompressType, typename LVQCache>
class LVQVecStoreMetaType {
public:
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `LVQVecStoreMetaBase`

```
template <typename DataType, typename CompressType, typename LVQCache, bool OwnMem>
class LVQVecStoreMetaBase {
public:
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `LVQVecStoreMetaType`

```
export template <typename DataType, typename CompressType, typename LVQCache>
class LVQVecStoreMetaType {
public:
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `LabelType`

```

    template <typename LabelType, DataIteratorConcept<const DataType *, LabelType> Iterator>
    void Optimize(Iterator &&query_iter, const std::vect...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `Load`

```

    static This Load(LocalFileHandle &file_handle) {
        size_t dim;
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `LoadFromPtr`

```

    static This LoadFromPtr(const char *&ptr) {
        size_t dim = ReadBufAdv<size_t>(ptr);
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `LocalCacheType`

```

export template <typename DataType, typename LocalCacheType, typename CompressType>
struct LVQData {
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `LocalFileHandle`

```

    void Save(LocalFileHandle &file_handle) const {
        file_handle.Append(&dim_, sizeof(dim_));
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `last_chunk_size`

```
                          size_t chunk_num,
                          size_t last_chunk_size) {
        for (size_t i = 0; i < chunk_num; ++i) {
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `local_cache_`

```
    DataType bias_;
    LocalCacheType local_cache_;
    CompressType compress_vec_[];
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `local_file_handle`

```

import :local_file_handle;
import :hnsw_common;
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `lower`

```

        DataType lower = std::numeric_limits<DataType>::max();
        DataType upper = -std::numeric_limits<DataType>::max();
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `lvq_vec_store`

```

export module infinity_core:lvq_vec_store;

```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)


## M

### `Make`

```

    LVQQuery MakeQuery(const DataType *vec) const {
        LVQQuery query(compress_data_size_);
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `MakeGlobalCache`

```
        std::fill(this->mean_.get(), this->mean_.get() + dim, 0);
        this->global_cache_ = LVQCache::MakeGlobalCache(this->mean_.get(), dim);
   ...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `MakeLocalCache`

```
        dest->bias_ = bias;
        dest->local_cache_ = LVQCache::MakeLocalCache(compress, scale, dim_, mean_.get());
    }
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `MakeQuery`

```

    LVQQuery MakeQuery(const DataType *vec) const {
        LVQQuery query(compress_data_size_);
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `Mean`

```

    size_t GetSizeInBytes() const { return sizeof(dim_) + sizeof(MeanType) * dim_ + sizeof(GlobalCacheType); }

```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `MeanType`

```

    size_t GetSizeInBytes() const { return sizeof(dim_) + sizeof(MeanType) * dim_ + sizeof(GlobalCacheType); }

```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `Meta`

```
export template <typename DataType, typename CompressType, typename LVQCache>
class LVQVecStoreMetaType {
public:
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `make_unique`

```
        if (normalize_) {
            normalized = std::make_unique_for_overwrite<DataType[]>(this->dim_);
            DataType norm = 0;
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `make_unique_for_overwrite`

```
        if (normalize_) {
            normalized = std::make_unique_for_overwrite<DataType[]>(this->dim_);
            DataType norm = 0;
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `max`

```
    static_assert(std::is_same<CompressType, i8>() || std::is_same<CompressType, void>());
    constexpr static size_t max_bucket_idx_ = std::numeric_...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `max_bucket_idx_`

```
    static_assert(std::is_same<CompressType, i8>() || std::is_same<CompressType, void>());
    constexpr static size_t max_bucket_idx_ = std::numeric_...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `max_vec_num`

```
private:
    LVQVecStoreInner(size_t max_vec_num, const Meta &meta) { this->ptr_ = std::make_unique<char[]>(max_vec_num * meta.compress_data_size()); ...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `mean`

```
    LVQVecStoreMetaBase(This &&other)
        : dim_(std::exchange(other.dim_, 0)), compress_data_size_(std::exchange(other.compress_data_size_, 0)), ...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `mean_`

```
    LVQVecStoreMetaBase(This &&other)
        : dim_(std::exchange(other.dim_, 0)), compress_data_size_(std::exchange(other.compress_data_size_, 0)), ...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `mem_usage`

```
    template <typename LabelType, DataIteratorConcept<const DataType *, LabelType> Iterator>
    void Optimize(Iterator &&query_iter, const std::vecto...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `memcpy`

```
        LVQQuery(size_t compress_data_size, const LVQData *data) : LVQQuery(compress_data_size) {
            memcpy(reinterpret_cast<char *>(inner_.g...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `meta`

```
        file_handle.Read(&dim, sizeof(dim));
        This meta(dim);
        file_handle.Read(meta.mean_.get(), sizeof(MeanType) * dim);
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `min`

```
#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
#include <xmmintrin.h>
#elif defined(__GNUC__) && defined(__aarch64__)
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `move`

```
    LVQVecStoreMetaBase(This &&other)
        : dim_(std::exchange(other.dim_, 0)), compress_data_size_(std::exchange(other.compress_data_size_, 0)), ...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `must`

```
public:
    // Compress type must be i8 temporarily
    static_assert(std::is_same<CompressType, i8>() || std::is_same<CompressType, void>());
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)


## N

### `Next`

```
        while (true) {
            if (auto ret = query_iter.Next(); ret) {
                auto &[vec, _] = *ret;
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `new`

```

        LVQQuery(size_t compress_data_size) : inner_(new(new char[compress_data_size]) LVQData) {}
        LVQQuery(size_t compress_data_size, const ...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `new_mean`

```
    void Optimize(Iterator &&query_iter, const std::vector<std::pair<Inner *, size_t>> &inners, size_t &mem_usage) {
        auto new_mean = std::make...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `norm`

```
public:
    LVQVecStoreMetaBase() : dim_(0), compress_data_size_(0), normalize_(false) {}
    LVQVecStoreMetaBase(This &&other)
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `normalize`

```
public:
    LVQVecStoreMetaBase() : dim_(0), compress_data_size_(0), normalize_(false) {}
    LVQVecStoreMetaBase(This &&other)
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `normalize_`

```
public:
    LVQVecStoreMetaBase() : dim_(0), compress_data_size_(0), normalize_(false) {}
    LVQVecStoreMetaBase(This &&other)
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `normalized`

```
    void CompressTo(const DataType *src, LVQData *dest) const {
        std::unique_ptr<DataType[]> normalized;
        if (normalize_) {
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `numeric_limits`

```
    static_assert(std::is_same<CompressType, i8>() || std::is_same<CompressType, void>());
    constexpr static size_t max_bucket_idx_ = std::numeric_...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)


## O

### `Optimize`

```
    template <typename LabelType, DataIteratorConcept<const DataType *, LabelType> Iterator>
    void Optimize(Iterator &&query_iter, const std::vecto...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `OwnMem`

```

export template <typename DataType, typename CompressType, typename LVQCache, bool OwnMem>
class LVQVecStoreInner;
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `offset`

```
public:
    void Dump(std::ostream &os, size_t offset, size_t chunk_size, const Meta &meta) const {
        for (int i = 0; i < (int)chunk_size; ++i) ...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `operator`

```
        std::unique_ptr<LVQData> inner_;
        LVQData *operator->() const { return inner_.get(); }

```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `ostream`

```
public:
    void Dump(std::ostream &os) const {
        os << "[CONST] dim: " << dim_ << ", compress_data_size: " << compress_data_size_ << std::endl;
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `other`

```
        }
        LVQQuery(LVQQuery &&other) = default;
        ~LVQQuery() { delete[] reinterpret_cast<char *>(inner_.release()); }
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)


## P

### `Prefetch`

```

    void Prefetch(VertexType vec_i, const Meta &meta) const { _mm_prefetch(reinterpret_cast<const char *>(GetVec(vec_i, meta)), _MM_HINT_T0); }

```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `pair`

```
    template <typename LabelType, DataIteratorConcept<const DataType *, LabelType> Iterator>
    void Optimize(Iterator &&query_iter, const std::vecto...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `private`

```

private:
    LVQVecStoreMeta(size_t dim) {
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `protected`

```

protected:
    void DecompressByMeanTo(const LVQData *src, const MeanType *mean, DataType *dest) const {
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `ptr`

```
    struct LVQQuery {
        std::unique_ptr<LVQData> inner_;
        LVQData *operator->() const { return inner_.get(); }
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `ptr_`

```
    void Save(LocalFileHandle &file_handle, size_t cur_vec_num, const Meta &meta) const {
        file_handle.Append(ptr_.get(), cur_vec_num * meta.co...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `public`

```
class LVQVecStoreMetaType {
public:
    using LocalCacheType = LVQCache::LocalCacheType;
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)


## Q

### `QueryType`

```
    using StoreType = const LVQData *;
    using QueryType = LVQQuery;
    using DistanceType = f32;
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `query`

```
    LVQQuery MakeQuery(const DataType *vec) const {
        LVQQuery query(compress_data_size_);
        CompressTo(vec, query.inner_.get());
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `query_iter`

```
    template <typename LabelType, DataIteratorConcept<const DataType *, LabelType> Iterator>
    void Optimize(Iterator &&query_iter, const std::vecto...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)


## R

### `Read`

```
        size_t dim;
        file_handle.Read(&dim, sizeof(dim));
        This meta(dim);
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `ReadBufAdv`

```
    static This LoadFromPtr(const char *&ptr) {
        size_t dim = ReadBufAdv<size_t>(ptr);
        This meta(dim);
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `reinterpret_cast`

```
        LVQQuery(size_t compress_data_size, const LVQData *data) : LVQQuery(compress_data_size) {
            memcpy(reinterpret_cast<char *>(inner_.g...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `release`

```
        LVQQuery(LVQQuery &&other) = default;
        ~LVQQuery() { delete[] reinterpret_cast<char *>(inner_.release()); }
    };
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `ret`

```
        std::unique_ptr<LVQData> inner_;
        LVQData *operator->() const { return inner_.get(); }

```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `return`

```
        std::unique_ptr<LVQData> inner_;
        LVQData *operator->() const { return inner_.get(); }

```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)


## S

### `Save`

```

    void Save(LocalFileHandle &file_handle) const {
        file_handle.Append(&dim_, sizeof(dim_));
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `SaveToPtr`

```

    static void SaveToPtr(LocalFileHandle &file_handle,
                          const std::vector<const This *> &inners,
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `SetVec`

```
                this->DecompressByMeanTo(inner->GetVec(i, *this), new_mean.get(), temp_decompress.get());
                inner->SetVec(i, temp_decomp...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `StoreType`

```

    using StoreType = const LVQData *;
    using QueryType = LVQQuery;
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `same_as`

```
        file_handle.Append(mean_.get(), sizeof(MeanType) * dim_);
        if constexpr (!std::same_as<GlobalCacheType, std::tuple<>>) {
            fi...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `scale`

```
struct LVQData {
    DataType scale_;
    DataType bias_;
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `scale_`

```
struct LVQData {
    DataType scale_;
    DataType bias_;
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `scale_inv`

```
        } else {
            DataType scale_inv = 1 / scale;
            for (size_t j = 0; j < dim_; ++j) {
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `search`

```

    // Get size of vector in search
    size_t GetVecSizeInBytes() const { return compress_data_size_; }
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `serialize`

```

import serialize;

```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `simde`

```
#elif defined(__GNUC__) && defined(__aarch64__)
#include <simde/x86/sse.h>
#endif
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `size`

```

        LVQQuery(size_t compress_data_size) : inner_(new(new char[compress_data_size]) LVQData) {}
        LVQQuery(size_t compress_data_size, const ...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `size_t`

```

        LVQQuery(size_t compress_data_size) : inner_(new(new char[compress_data_size]) LVQData) {}
        LVQQuery(size_t compress_data_size, const ...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `sizeof`

```

    size_t GetSizeInBytes() const { return sizeof(dim_) + sizeof(MeanType) * dim_ + sizeof(GlobalCacheType); }

```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `sqrt`

```
            }
            norm = std::sqrt(norm);
            if (norm == 0) {
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `src`

```

    void CompressTo(const DataType *src, LVQData *dest) const {
        std::unique_ptr<DataType[]> normalized;
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `sse`

```

#include <cassert>

```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `static`

```
    // Compress type must be i8 temporarily
    static_assert(std::is_same<CompressType, i8>() || std::is_same<CompressType, void>());
    constexpr s...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `static_assert`

```
    // Compress type must be i8 temporarily
    static_assert(std::is_same<CompressType, i8>() || std::is_same<CompressType, void>());
    constexpr s...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `static_cast`

```
        for (size_t j = 0; j < dim_; ++j) {
            auto x = static_cast<DataType>(src[j] - mean_[j]);
            lower = std::min(lower, x);
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `struct`

```
export template <typename DataType, typename LocalCacheType, typename CompressType>
struct LVQData {
    DataType scale_;
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)


## T

### `This`

```

    using This = LVQVecStoreMetaBase<DataType, CompressType, LVQCache, OwnMem>;
    using Inner = LVQVecStoreInner<DataType, CompressType, LVQCache, ...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `temp_decompress`

```
        auto new_mean = std::make_unique<MeanType[]>(this->dim_);
        auto temp_decompress = std::make_unique<DataType[]>(this->dim_);
        siz...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `template`

```

export template <typename DataType, typename LocalCacheType, typename CompressType>
struct LVQData {
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `temporarily`

```
public:
    // Compress type must be i8 temporarily
    static_assert(std::is_same<CompressType, i8>() || std::is_same<CompressType, void>());
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `test`

```

    // for unit test
    const MeanType *mean() const { return mean_.get(); }
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `true`

```
        }
        while (true) {
            if (auto ret = query_iter.Next(); ret) {
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `tuple`

```
        file_handle.Append(mean_.get(), sizeof(MeanType) * dim_);
        if constexpr (!std::same_as<GlobalCacheType, std::tuple<>>) {
            fi...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `type`

```

export template <typename DataType, typename LocalCacheType, typename CompressType>
struct LVQData {
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `typename`

```

export template <typename DataType, typename LocalCacheType, typename CompressType>
struct LVQData {
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `unique_ptr`

```
    struct LVQQuery {
        std::unique_ptr<LVQData> inner_;
        LVQData *operator->() const { return inner_.get(); }
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `unit`

```

    // for unit test
    const MeanType *mean() const { return mean_.get(); }
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `upper`

```
        DataType lower = std::numeric_limits<DataType>::max();
        DataType upper = -std::numeric_limits<DataType>::max();
        for (size_t j =...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `using`

```
public:
    using LocalCacheType = LVQCache::LocalCacheType;
    using LVQData = LVQData<DataType, LocalCacheType, CompressType>;
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `VertexType`

```

    void Prefetch(VertexType vec_i, const Meta &meta) const { _mm_prefetch(reinterpret_cast<const char *>(GetVec(vec_i, meta)), _MM_HINT_T0); }

```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `vec`

```

export module infinity_core:lvq_vec_store;

```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `vec_i`

```

    void Prefetch(VertexType vec_i, const Meta &meta) const { _mm_prefetch(reinterpret_cast<const char *>(GetVec(vec_i, meta)), _MM_HINT_T0); }

```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `vector`

```

    // Get size of vector in search
    size_t GetVecSizeInBytes() const { return compress_data_size_; }
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `void`

```
    // Compress type must be i8 temporarily
    static_assert(std::is_same<CompressType, i8>() || std::is_same<CompressType, void>());
    constexpr s...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `while`

```
        }
        while (true) {
            if (auto ret = query_iter.Next(); ret) {
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)


## X

### `x86`

```

#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
#include <xmmintrin.h>
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `xmmintrin`

```
#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
#include <xmmintrin.h>
#elif defined(__GNUC__) && defined(__aarch64__)
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)


## _

### `_mm_prefetch`

```

    void Prefetch(VertexType vec_i, const Meta &meta) const { _mm_prefetch(reinterpret_cast<const char *>(GetVec(vec_i, meta)), _MM_HINT_T0); }

```

[↑ Back to docs](lvq_vec_store_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
