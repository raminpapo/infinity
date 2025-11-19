# Keywords Index: rabitq_vec_store.cppm

**Source:** `src/storage/knn_index/knn_hnsw/data_store/rabitq_vec_store.cppm`
**Total Keywords:** 349

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `Add`

```

        // Add new vector
        while (true) {
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `Align`

```

size_t AlignUp(size_t num, size_t align_size) { return (num + align_size - 1) & ~(align_size - 1); }

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `AlignType`

```

export template <typename DataType, typename AlignType>
struct RabitqStoreData {
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `AlignUp`

```

size_t AlignUp(size_t num, size_t align_size) { return (num + align_size - 1) & ~(align_size - 1); }

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `Append`

```
    void Save(LocalFileHandle &file_handle) const {
        file_handle.Append(&origin_dim_, sizeof(origin_dim_));
        file_handle.Append(rom_.get...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `ArrayPtr`

```
    size_t origin_dim_;
    ArrayPtr<DataType, OwnMem> rom_;          // Random orthogonal matrix
    ArrayPtr<DataType, OwnMem> rot_centroid_; // Rot...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `align_size`

```

size_t AlignUp(size_t num, size_t align_size) { return (num + align_size - 1) & ~(align_size - 1); }

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `align_size_`

```
    constexpr static DataType tolerance_ = 1e-5;
    constexpr static size_t align_size_ = sizeof(AlignType) * 8;                                     ...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `align_src`

```
        memset(dest, 0, compress_data_size_);
        std::vector<DataType> align_src(dim_, 0);
        std::copy(src, src + origin_dim_, align_src.be...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `all`

```
    ArrayPtr<DataType, OwnMem> rom_;          // Random orthogonal matrix
    ArrayPtr<DataType, OwnMem> rot_centroid_; // Rotation centroid of all ve...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `angle`

```
        for (size_t j = i + 1; j < dim; ++j) {
            DataType angle = 2 * M_PI * dist(gen);
            DataType c = std::cos(angle);
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `assert`

```

#include <cassert>
#include <ostream>
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `auto`

```
    constexpr static size_t compress_bucket_size_ = std::numeric_limits<CompressType>::max() - std::numeric_limits<CompressType>::min(); // 255 for u8...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `Base`

```
template <typename DataType, bool OwnMem>
class RabitqVecStoreMetaBase {
public:
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `bar`

```
    DataType sum_{0};      // sum of bin code: \sum{x_b}
    DataType error_{0};    // error of <o, q>: <\bar{o}, o>
    AlignType compress_vec_[];
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `base_norm`

```

    static inline DistanceType RecoverL2DistanceSqr(DistanceType ip_o_q, DistanceType base_norm, DistanceType query_norm) {
        // RaBitQ equatio...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `base_sum`

```
                                                 DistanceType dim_,
                                                 DistanceType base_sum,
          ...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `begin`

```
        std::vector<DataType> align_src(dim_, 0);
        std::copy(src, src + origin_dim_, align_src.begin());
        std::vector<DataType> rot_src(...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `bin`

```
    DataType norm_{0};     // Norm of normalize vector: ||o_r - c||
    DataType sum_{0};      // sum of bin code: \sum{x_b}
    DataType error_{0};  ...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `bin_code_size`

```
        size_t align_size = MetaType::align_size_;
        size_t bin_code_size = dim_ / align_size;

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `bin_src`

```
        std::vector<DataType> rot_src(dim_, 0);
        auto bin_src = std::make_unique<AlignType[]>(bin_code_size); // 1 dim -> 1 bit

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `bit`

```

export module infinity_core:rabitq_vec_store;

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `bool`

```

export template <typename DataType, bool OwnMem>
class RabitqVecStoreInner;
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `break`

```
            } else {
                break;
            }
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `CONST`

```
    void Dump(std::ostream &os) const {
        os << fmt::format("[CONST] origin_dim: {}, dim: {}, compress_data_size: {}, compress_query_size: {}",
...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `Compress`

```

export template <typename DataType, typename CompressType>
struct RabitqQueryData {
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `CompressToCode`

```

    void CompressToCode(const DataType *src, StoreData *dest) const {
        size_t align_size = MetaType::align_size_;
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `CompressToQuery`

```
        QueryType query(compress_query_size_);
        CompressToQuery(vec, query.inner_.get());
        return query;
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `CompressType`

```

export template <typename DataType, typename CompressType>
struct RabitqQueryData {
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `Compute`

```

        // 2.Compute raw vector Norm for IP or Cos distance
        DataType raw_norm = 0;
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `Cos`

```

        // 2.Compute raw vector Norm for IP or Cos distance
        DataType raw_norm = 0;
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `c_i`

```

    void Prefetch(VertexType vec_i, const Meta &meta) const { _mm_prefetch(reinterpret_cast<const char *>(GetVec(vec_i, meta)), _MM_HINT_T0); }

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `cassert`

```

#include <cassert>
#include <ostream>
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `centroid`

```
    RabitqVecStoreMetaBase(This &&other)
        : origin_dim_(std::exchange(other.origin_dim_, 0)), rom_(std::move(other.rom_)), rot_centroid_(std::m...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `char`

```

        QueryType(size_t compress_data_size) : inner_(new(new char[compress_data_size]) QueryData) {}
        QueryType(QueryType &&other) = default;
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `chunk_num`

```
                          size_t ck_size,
                          size_t chunk_num,
                          size_t last_chunk_size) {
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `chunk_size`

```
                          size_t chunk_num,
                          size_t last_chunk_size) {
        for (size_t i = 0; i < chunk_num; ++i) {
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `ck_size`

```
                          const Meta &meta,
                          size_t ck_size,
                          size_t chunk_num,
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `class`

```
export template <typename DataType, bool OwnMem>
class RabitqVecStoreInner;

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `code`

```
    DataType norm_{0};     // Norm of normalize vector: ||o_r - c||
    DataType sum_{0};      // sum of bin code: \sum{x_b}
    DataType error_{0};  ...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `compat`

```
import std;
import std.compat;
import serialize;
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `compress`

```

/////////////////////////// compress data content ///////////////////////////

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `compress_bucket_size_`

```
    constexpr static size_t align_size_ = sizeof(AlignType) * 8;                                                                         // 8 for u8
 ...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `compress_data_size`

```

        QueryType(size_t compress_data_size) : inner_(new(new char[compress_data_size]) QueryData) {}
        QueryType(QueryType &&other) = default;
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `compress_data_size_`

```
public:
    RabitqVecStoreMetaBase() : origin_dim_(0), dim_(0), compress_data_size_(0), compress_query_size_(0) {}
    RabitqVecStoreMetaBase(This &&o...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `compress_query_size`

```
public:
    RabitqVecStoreMetaBase() : origin_dim_(0), dim_(0), compress_data_size_(0), compress_query_size_(0) {}
    RabitqVecStoreMetaBase(This &&o...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `compress_query_size_`

```
public:
    RabitqVecStoreMetaBase() : origin_dim_(0), dim_(0), compress_data_size_(0), compress_query_size_(0) {}
    RabitqVecStoreMetaBase(This &&o...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `compress_src`

```
        std::vector<DataType> rot_src(dim_, 0);
        auto compress_src = std::make_unique<CompressType[]>(dim_);

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `compress_vec`

```
    DataType error_{0};    // error of <o, q>: <\bar{o}, o>
    AlignType compress_vec_[];
};
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `compress_vec_`

```
    DataType error_{0};    // error of <o, q>: <\bar{o}, o>
    AlignType compress_vec_[];
};
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `compute`

```

        // 6.compute encode error
        DataType error = 0;
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `const`

```
    using QueryData = RabitqQueryData<DataType, CompressType>;
    using StoreType = const StoreData *;
    struct QueryType {
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `const_cast`

```
        size_t dim = AlignUp(origin_dim, MetaType::align_size_);
        auto *rom = reinterpret_cast<DataType *>(const_cast<char *>(ptr));
        pt...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `constexpr`

```

    constexpr static DataType tolerance_ = 1e-5;
    constexpr static size_t align_size_ = sizeof(AlignType) * 8;                                    ...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `content`

```

/////////////////////////// compress data content ///////////////////////////

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `cos`

```
            DataType angle = 2 * M_PI * dist(gen);
            DataType c = std::cos(angle);
            DataType s = std::sin(angle);
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `cur_vec_num`

```
        auto temp_decompress = std::make_unique<DataType[]>(dim);
        size_t cur_vec_num = 0;
        for (const auto [inner, size] : inners) {
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)


## D

### `DataIteratorConcept`

```

    template <typename LabelType, DataIteratorConcept<const DataType *, LabelType> Iterator>
    void Optimize(Iterator &&query_iter, const std::vect...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `DataStore`

```
    ArrayPtr<DataType, OwnMem> rom_;          // Random orthogonal matrix
    ArrayPtr<DataType, OwnMem> rot_centroid_; // Rotation centroid of all ve...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `DataType`

```

template <typename DataType>
void GenerateRandomOrthogonalMatrix(DataType *rom, size_t dim) {
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `Decode`

```

        // 2.Decode to real-valued vector
        for (size_t d = 0; d < dim_; ++d) {
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `Decompress`

```
public:
    void DecompressCode(const StoreType &src, DataType *dest, const DataType *rot_centroid) const {
        DataType inv_sqrt_d_ = 1.0f / std:...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `DecompressCode`

```
public:
    void DecompressCode(const StoreType &src, DataType *dest, const DataType *rot_centroid) const {
        DataType inv_sqrt_d_ = 1.0f / std:...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `DistanceType`

```
    using CompressType = u8; // Compress query per dimension size
    using DistanceType = f32;
    using StoreData = RabitqStoreData<DataType, AlignT...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `Dump`

```

    void Dump(std::ostream &os) const {
        os << fmt::format("[CONST] origin_dim: {}, dim: {}, compress_data_size: {}, compress_query_size: {}",
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `data`

```
import :local_file_handle;
import :data_store_util;
import :infinity_exception;
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `data_store_util`

```
import :local_file_handle;
import :data_store_util;
import :infinity_exception;
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `default`

```
        QueryType(size_t compress_data_size) : inner_(new(new char[compress_data_size]) QueryData) {}
        QueryType(QueryType &&other) = default;
...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `defined`

```

#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
#include <xmmintrin.h>
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `delete`

```
        QueryType(QueryType &&other) = default;
        ~QueryType() { delete[] reinterpret_cast<char *>(inner_.release()); }
    };
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `delta`

```
    DataType query_lower_bound_{0};
    DataType query_delta_{0};
    CompressType query_compress_vec_[];
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `dest`

```

    void CompressToCode(const DataType *src, StoreData *dest) const {
        size_t align_size = MetaType::align_size_;
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `dim`

```
template <typename DataType>
void GenerateRandomOrthogonalMatrix(DataType *rom, size_t dim) {
    std::random_device rd;
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `dim_`

```
    static inline DistanceType RecoverIpDistance(DistanceType ip_xb_qu,
                                                 DistanceType dim_,
          ...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `dimension`

```
    using AlignType = u8;    // Align for 1-bit quantizer
    using CompressType = u8; // Compress query per dimension size
    using DistanceType = f...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `dist`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `distance`

```

        // 2.Compute raw vector Norm for IP or Cos distance
        DataType raw_norm = 0;
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `elif`

```
#include <xmmintrin.h>
#elif defined(__GNUC__) && defined(__aarch64__)
#include <simde/x86/sse.h>
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `else`

```
                ++cur_vec_num;
            } else {
                break;
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `encode`

```

        // 5.encode rot_src (has normalized) to u8
        DataType sum = 0;
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `endif`

```
#include <simde/x86/sse.h>
#endif

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `endl`

```
                          compress_query_size_)
           << std::endl;

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `equation`

```
    static inline DistanceType IpDistanceBetweenQueryAndBinaryCode(const CompressType *query, const AlignType *data, size_t dim) {
        // RaBitQ e...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `error`

```
    DataType sum_{0};      // sum of bin code: \sum{x_b}
    DataType error_{0};    // error of <o, q>: <\bar{o}, o>
    AlignType compress_vec_[];
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `error_`

```
    DataType sum_{0};      // sum of bin code: \sum{x_b}
    DataType error_{0};    // error of <o, q>: <\bar{o}, o>
    AlignType compress_vec_[];
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `estimate`

```
    static inline DistanceType IpDistanceBetweenQueryAndBinaryCode(const CompressType *query, const AlignType *data, size_t dim) {
        // RaBitQ e...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `exchange`

```
    RabitqVecStoreMetaBase(This &&other)
        : origin_dim_(std::exchange(other.origin_dim_, 0)), rom_(std::move(other.rom_)), rot_centroid_(std::m...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `export`

```

export module infinity_core:rabitq_vec_store;

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)


## F

### `f32`

```
    using CompressType = u8; // Compress query per dimension size
    using DistanceType = f32;
    using StoreData = RabitqStoreData<DataType, AlignT...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `fabs`

```
    constexpr static size_t compress_bucket_size_ = std::numeric_limits<CompressType>::max() - std::numeric_limits<CompressType>::min(); // 255 for u8...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `false`

```
export template <typename DataType>
class RabitqVecStoreMeta<DataType, false> : public RabitqVecStoreMetaBase<DataType, false> {
public:
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `file_handle`

```

import :local_file_handle;
import :data_store_util;
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `float`

```
public:
    // DataType type must be i8 & float temporarily
    static_assert(std::is_same<DataType, i8>() || std::is_same<DataType, float>());
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `fmt`

```
    void Dump(std::ostream &os) const {
        os << fmt::format("[CONST] origin_dim: {}, dim: {}, compress_data_size: {}, compress_query_size: {}",
...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `format`

```
    void Dump(std::ostream &os) const {
        os << fmt::format("[CONST] origin_dim: {}, dim: {}, compress_data_size: {}, compress_query_size: {}",
...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)


## G

### `GenerateRandomOrthogonalMatrix`

```
template <typename DataType>
void GenerateRandomOrthogonalMatrix(DataType *rom, size_t dim) {
    std::random_device rd;
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `GetSizeInBytes`

```
public:
    size_t GetSizeInBytes() const { return sizeof(origin_dim_) + dim_ * dim_ * sizeof(DataType) + dim_ * sizeof(DataType); }
    size_t GetVec...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `GetVec`

```
    size_t GetSizeInBytes() const { return sizeof(origin_dim_) + dim_ * dim_ * sizeof(DataType) + dim_ * sizeof(DataType); }
    size_t GetVecSizeInBy...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `GetVecMut`

```

    void SetVec(size_t idx, const DataType *vec, const Meta &meta, size_t &mem_usage) { meta.CompressToCode(vec, GetVecMut(idx, meta)); }

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `GetVecSizeInBytes`

```
    size_t GetSizeInBytes() const { return sizeof(origin_dim_) + dim_ * dim_ * sizeof(DataType) + dim_ * sizeof(DataType); }
    size_t GetVecSizeInBy...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `GetVecToQuery`

```

    QueryType GetVecToQuery(size_t idx, const Meta &meta) const {
        auto query = std::make_unique<DataType[]>(meta.dim());
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `Givens`

```

    // Random Givens Rotation
    for (size_t i = 0; i < dim; ++i) {
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `gen`

```
    std::random_device rd;
    std::mt19937 gen(rd());
    std::uniform_real_distribution<DataType> dist(-1.0, 1.0);
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `get`

```
        std::unique_ptr<QueryData> inner_;
        QueryData *operator->() const { return inner_.get(); }

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)


## H

### `has`

```

        // 5.encode rot_src (has normalized) to u8
        DataType sum = 0;
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `hnsw_common`

```
import :infinity_exception;
import :hnsw_common;
import :mlas_matrix_multiply;
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `Init`

```

    // Initialize the identity matrix
    std::memset(rom, 0, dim * dim * sizeof(DataType));
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `Initialize`

```

    // Initialize the identity matrix
    std::memset(rom, 0, dim * dim * sizeof(DataType));
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `Inner`

```
export template <typename DataType, bool OwnMem>
class RabitqVecStoreInner;

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `Inverse`

```

        // 4.Inverse random projection
        matrixA_multiply_transpose_matrixB_output_to_C(rot_src.data(), rom_.get(), 1, dim_, dim_, dest);
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `IpDistanceBetweenQueryAndBinaryCode`

```

    static inline DistanceType IpDistanceBetweenQueryAndBinaryCode(const CompressType *query, const AlignType *data, size_t dim) {
        // RaBitQ ...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `IsApproxZero`

```
    constexpr static size_t compress_bucket_size_ = std::numeric_limits<CompressType>::max() - std::numeric_limits<CompressType>::min(); // 255 for u8...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `Iterator`

```

    template <typename LabelType, DataIteratorConcept<const DataType *, LabelType> Iterator>
    void Optimize(Iterator &&query_iter, const std::vect...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `identity`

```

    // Initialize the identity matrix
    std::memset(rom, 0, dim * dim * sizeof(DataType));
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `idx`

```

    StoreType GetVec(size_t idx, const Meta &meta) const { return reinterpret_cast<StoreType>(ptr_.get() + idx * meta.compress_data_size()); }

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `import`

```

import :local_file_handle;
import :data_store_util;
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `include`

```

#include <cassert>
#include <ostream>
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `infinity`

```

export module infinity_core:rabitq_vec_store;

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:rabitq_vec_store;

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `infinity_exception`

```
import :data_store_util;
import :infinity_exception;
import :hnsw_common;
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `info`

```

/////////////////////////// meta info of rabitq ///////////////////////////

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `inline`

```

    static inline DistanceType IpDistanceBetweenQueryAndBinaryCode(const CompressType *query, const AlignType *data, size_t dim) {
        // RaBitQ ...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `inner`

```
    struct QueryType {
        std::unique_ptr<QueryData> inner_;
        QueryData *operator->() const { return inner_.get(); }
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `inner_`

```
    struct QueryType {
        std::unique_ptr<QueryData> inner_;
        QueryData *operator->() const { return inner_.get(); }
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `inners`

```
    template <typename LabelType, DataIteratorConcept<const DataType *, LabelType> Iterator>
    void Optimize(Iterator &&query_iter, const std::vecto...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `int`

```
#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
#include <xmmintrin.h>
#elif defined(__GNUC__) && defined(__aarch64__)
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `inv_delta`

```
        delta = (upper_bound - lower_bound) / MetaType::compress_bucket_size_;
        const DataType inv_delta = MetaType::IsApproxZero(delta) ? 0 : ...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `inv_sqrt_d`

```
        // RaBitQ equation: estimate <\bar{x}, \bar{q}>
        DistanceType inv_sqrt_d = 1 / std::sqrt(dim_);
        DistanceType p1 = inv_sqrt_d * ...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `inv_sqrt_d_`

```
    void DecompressCode(const StoreType &src, DataType *dest, const DataType *rot_centroid) const {
        DataType inv_sqrt_d_ = 1.0f / std::sqrt(di...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `ip_estimate`

```
        // RaBitQ equation: estimate <\bar{x_b}, \bar{q_u}>
        DistanceType ip_estimate = 0;
        for (size_t d = 0; d < dim; ++d) {
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `ip_o_q`

```

    static inline DistanceType RecoverL2DistanceSqr(DistanceType ip_o_q, DistanceType base_norm, DistanceType query_norm) {
        // RaBitQ equatio...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `ip_xb_qu`

```

    static inline DistanceType RecoverIpDistance(DistanceType ip_xb_qu,
                                                 DistanceType dim_,
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `is_same`

```
    // DataType type must be i8 & float temporarily
    static_assert(std::is_same<DataType, i8>() || std::is_same<DataType, float>());

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `LabelType`

```

    template <typename LabelType, DataIteratorConcept<const DataType *, LabelType> Iterator>
    void Optimize(Iterator &&query_iter, const std::vect...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `Load`

```

    static This Load(LocalFileHandle &file_handle) {
        size_t origin_dim;
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `LoadFromPtr`

```

    static This LoadFromPtr(const char *&ptr) {
        size_t origin_dim = ReadBufAdv<size_t>(ptr);
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `LocalFileHandle`

```

    void Save(LocalFileHandle &file_handle) const {
        file_handle.Append(&origin_dim_, sizeof(origin_dim_));
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `last_chunk_size`

```
                          size_t chunk_num,
                          size_t last_chunk_size) {
        for (size_t i = 0; i < chunk_num; ++i) {
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `local_file_handle`

```

import :local_file_handle;
import :data_store_util;
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `lower_bound`

```
    DataType query_sum_{0};
    DataType query_lower_bound_{0};
    DataType query_delta_{0};
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `lowest`

```
        DataType lower_bound = std::numeric_limits<DataType>::max();
        DataType upper_bound = std::numeric_limits<DataType>::lowest();
        D...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)


## M

### `M_PI`

```
        for (size_t j = i + 1; j < dim; ++j) {
            DataType angle = 2 * M_PI * dist(gen);
            DataType c = std::cos(angle);
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `Make`

```

    QueryType MakeQuery(const DataType *vec) const {
        QueryType query(compress_query_size_);
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `MakeQuery`

```

    QueryType MakeQuery(const DataType *vec) const {
        QueryType query(compress_query_size_);
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `Mean`

```

        // 5.Quantized query (Mean Scalar Quantization)
        DataType sum = 0;
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `Meta`

```
export template <typename DataType>
class RabitqVecStoreMetaType {
public:
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `MetaType`

```
export template <typename DataType>
class RabitqVecStoreMetaType {
public:
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `make_unique`

```
        std::vector<DataType> rot_src(dim_, 0);
        auto bin_src = std::make_unique<AlignType[]>(bin_code_size); // 1 dim -> 1 bit

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `matrix`

```
import :hnsw_common;
import :mlas_matrix_multiply;

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `max`

```
    constexpr static size_t align_size_ = sizeof(AlignType) * 8;                                                                         // 8 for u8
 ...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `max_vec_num`

```
private:
    RabitqVecStoreInner(size_t max_vec_num, const Meta &meta) { this->ptr_ = std::make_unique<char[]>(max_vec_num * meta.compress_data_size()...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `mem_usage`

```
    template <typename LabelType, DataIteratorConcept<const DataType *, LabelType> Iterator>
    void Optimize(Iterator &&query_iter, const std::vecto...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `memcpy`

```
        size_t dim = meta.dim_;
        std::memcpy(meta.rom_.get(), ptr, dim * dim * sizeof(DataType));
        ptr += dim * dim * sizeof(DataType);
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `memset`

```
    // Initialize the identity matrix
    std::memset(rom, 0, dim * dim * sizeof(DataType));
    for (size_t i = 0; i < dim; ++i) {
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `meta`

```

/////////////////////////// meta info of rabitq ///////////////////////////

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `min`

```
#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
#include <xmmintrin.h>
#elif defined(__GNUC__) && defined(__aarch64__)
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `mlas_matrix_multiply`

```
import :hnsw_common;
import :mlas_matrix_multiply;

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `move`

```
    RabitqVecStoreMetaBase(This &&other)
        : origin_dim_(std::exchange(other.origin_dim_, 0)), rom_(std::move(other.rom_)), rot_centroid_(std::m...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `mt19937`

```
    std::random_device rd;
    std::mt19937 gen(rd());
    std::uniform_real_distribution<DataType> dist(-1.0, 1.0);
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `must`

```
public:
    // DataType type must be i8 & float temporarily
    static_assert(std::is_same<DataType, i8>() || std::is_same<DataType, float>());
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)


## N

### `Next`

```
        while (true) {
            if (auto ret = query_iter.Next(); ret) {
                auto &[vec, _] = *ret;
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `Norm`

```
struct RabitqStoreData {
    DataType raw_norm_{0}; // Norm of raw vector: ||o||^2
    DataType norm_{0};     // Norm of normalize vector: ||o_r - c||
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `new`

```

        QueryType(size_t compress_data_size) : inner_(new(new char[compress_data_size]) QueryData) {}
        QueryType(QueryType &&other) = default;
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `new_centroid`

```
        // Decompress old vector
        auto new_centroid = std::make_unique<DataType[]>(dim);
        auto temp_decompress = std::make_unique<DataTy...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `new_rot_centroid`

```
        // Save rot_centroid
        auto new_rot_centroid = std::make_unique<DataType[]>(dim);
        matrixA_multiply_matrixB_output_to_C(new_centr...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `norm`

```
struct RabitqStoreData {
    DataType raw_norm_{0}; // Norm of raw vector: ||o||^2
    DataType norm_{0};     // Norm of normalize vector: ||o_r - c||
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `norm_`

```
struct RabitqStoreData {
    DataType raw_norm_{0}; // Norm of raw vector: ||o||^2
    DataType norm_{0};     // Norm of normalize vector: ||o_r - c||
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `normalize`

```
    DataType raw_norm_{0}; // Norm of raw vector: ||o||^2
    DataType norm_{0};     // Norm of normalize vector: ||o_r - c||
    DataType sum_{0};   ...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `normalized`

```

        // 5.encode rot_src (has normalized) to u8
        DataType sum = 0;
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `num`

```

size_t AlignUp(size_t num, size_t align_size) { return (num + align_size - 1) & ~(align_size - 1); }

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `numeric_limits`

```
    constexpr static size_t align_size_ = sizeof(AlignType) * 8;                                                                         // 8 for u8
 ...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)


## O

### `Optimize`

```
    template <typename LabelType, DataIteratorConcept<const DataType *, LabelType> Iterator>
    void Optimize(Iterator &&query_iter, const std::vecto...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `OwnMem`

```

export template <typename DataType, bool OwnMem>
class RabitqVecStoreInner;
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `o_r`

```
    DataType raw_norm_{0}; // Norm of raw vector: ||o||^2
    DataType norm_{0};     // Norm of normalize vector: ||o_r - c||
    DataType sum_{0};   ...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `offset`

```

    void Dump(std::ostream &os, size_t offset, size_t chunk_size, const Meta &meta) const {
        for (int i = 0; i < (int)chunk_size; ++i) {
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `old`

```
        size_t dim = this->dim_;
        // Decompress old vector
        auto new_centroid = std::make_unique<DataType[]>(dim);
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `operation`

```

/////////////////////////// data operation of inner ///////////////////////////

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `operator`

```
        std::unique_ptr<QueryData> inner_;
        QueryData *operator->() const { return inner_.get(); }

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `origin_dim`

```
public:
    RabitqVecStoreMetaBase() : origin_dim_(0), dim_(0), compress_data_size_(0), compress_query_size_(0) {}
    RabitqVecStoreMetaBase(This &&o...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `origin_dim_`

```
public:
    RabitqVecStoreMetaBase() : origin_dim_(0), dim_(0), compress_data_size_(0), compress_query_size_(0) {}
    RabitqVecStoreMetaBase(This &&o...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `orthogonal`

```
    size_t origin_dim_;
    ArrayPtr<DataType, OwnMem> rom_;          // Random orthogonal matrix
    ArrayPtr<DataType, OwnMem> rot_centroid_; // Rot...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `ostream`

```
#include <cassert>
#include <ostream>
#include <random>
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `other`

```
        QueryType(size_t compress_data_size) : inner_(new(new char[compress_data_size]) QueryData) {}
        QueryType(QueryType &&other) = default;
...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)


## P

### `Prefetch`

```

    void Prefetch(VertexType vec_i, const Meta &meta) const { _mm_prefetch(reinterpret_cast<const char *>(GetVec(vec_i, meta)), _MM_HINT_T0); }

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `pair`

```
    template <typename LabelType, DataIteratorConcept<const DataType *, LabelType> Iterator>
    void Optimize(Iterator &&query_iter, const std::vecto...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `per`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `private`

```

private:
    RabitqVecStoreMeta(size_t origin_dim) {
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `projection`

```

        // 4.Inverse random projection
        matrixA_multiply_transpose_matrixB_output_to_C(rot_src.data(), rom_.get(), 1, dim_, dim_, dest);
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `protected`

```

protected:
    size_t origin_dim_;
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `ptr`

```
    struct QueryType {
        std::unique_ptr<QueryData> inner_;
        QueryData *operator->() const { return inner_.get(); }
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `ptr_`

```
    void Save(LocalFileHandle &file_handle, size_t cur_vec_num, const Meta &meta) const {
        file_handle.Append(ptr_.get(), cur_vec_num * meta.co...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `public`

```
class RabitqVecStoreMetaType {
public:
    using AlignType = u8;    // Align for 1-bit quantizer
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)


## Q

### `Quantization`

```

        // 5.Quantized query (Mean Scalar Quantization)
        DataType sum = 0;
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `Quantized`

```

        // 5.Quantized query (Mean Scalar Quantization)
        DataType sum = 0;
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `QueryData`

```
export template <typename DataType, typename CompressType>
struct RabitqQueryData {
    DataType query_raw_norm_{0};
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `QueryType`

```
    using StoreType = const StoreData *;
    struct QueryType {
        std::unique_ptr<QueryData> inner_;
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `q_ik`

```
            for (size_t k = 0; k < dim; ++k) {
                DataType q_ik = rom[k * dim + i] * c - rom[k * dim + j] * s;
                DataType q...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `q_jk`

```
                DataType q_ik = rom[k * dim + i] * c - rom[k * dim + j] * s;
                DataType q_jk = rom[k * dim + i] * s + rom[k * dim + j] *...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `q_u`

```
    static inline DistanceType IpDistanceBetweenQueryAndBinaryCode(const CompressType *query, const AlignType *data, size_t dim) {
        // RaBitQ e...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `quantizer`

```
public:
    using AlignType = u8;    // Align for 1-bit quantizer
    using CompressType = u8; // Compress query per dimension size
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `query`

```
struct RabitqQueryData {
    DataType query_raw_norm_{0};
    DataType query_norm_{0};
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `query_compress_vec_`

```
    DataType query_delta_{0};
    CompressType query_compress_vec_[];
};
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `query_delta_`

```
    DataType query_lower_bound_{0};
    DataType query_delta_{0};
    CompressType query_compress_vec_[];
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `query_iter`

```
    template <typename LabelType, DataIteratorConcept<const DataType *, LabelType> Iterator>
    void Optimize(Iterator &&query_iter, const std::vecto...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `query_lower_bound_`

```
    DataType query_sum_{0};
    DataType query_lower_bound_{0};
    DataType query_delta_{0};
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `query_norm`

```
    DataType query_raw_norm_{0};
    DataType query_norm_{0};
    DataType query_sum_{0};
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `query_norm_`

```
    DataType query_raw_norm_{0};
    DataType query_norm_{0};
    DataType query_sum_{0};
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `query_raw_norm_`

```
struct RabitqQueryData {
    DataType query_raw_norm_{0};
    DataType query_norm_{0};
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `query_sum`

```
    DataType query_norm_{0};
    DataType query_sum_{0};
    DataType query_lower_bound_{0};
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `query_sum_`

```
    DataType query_norm_{0};
    DataType query_sum_{0};
    DataType query_lower_bound_{0};
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)


## R

### `RaBitQ`

```
    static inline DistanceType IpDistanceBetweenQueryAndBinaryCode(const CompressType *query, const AlignType *data, size_t dim) {
        // RaBitQ e...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `RabitqQueryData`

```
export template <typename DataType, typename CompressType>
struct RabitqQueryData {
    DataType query_raw_norm_{0};
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `RabitqStoreData`

```
export template <typename DataType, typename AlignType>
struct RabitqStoreData {
    DataType raw_norm_{0}; // Norm of raw vector: ||o||^2
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `RabitqVecStoreInner`

```
export template <typename DataType, bool OwnMem>
class RabitqVecStoreInner;

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `RabitqVecStoreInnerBase`

```
template <typename DataType, bool OwnMem>
class RabitqVecStoreInnerBase {
public:
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `RabitqVecStoreMeta`

```
export template <typename DataType>
class RabitqVecStoreMetaType {
public:
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `RabitqVecStoreMetaBase`

```
template <typename DataType, bool OwnMem>
class RabitqVecStoreMetaBase {
public:
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `RabitqVecStoreMetaType`

```
export template <typename DataType>
class RabitqVecStoreMetaType {
public:
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `Random`

```
template <typename DataType>
void GenerateRandomOrthogonalMatrix(DataType *rom, size_t dim) {
    std::random_device rd;
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `Read`

```
        size_t origin_dim;
        file_handle.Read(&origin_dim, sizeof(origin_dim));
        This meta(origin_dim);
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `ReadBufAdv`

```
    static This LoadFromPtr(const char *&ptr) {
        size_t origin_dim = ReadBufAdv<size_t>(ptr);
        This meta(origin_dim);
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `Recover`

```

    static inline DistanceType RecoverIpDistance(DistanceType ip_xb_qu,
                                                 DistanceType dim_,
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `RecoverIpDistance`

```

    static inline DistanceType RecoverIpDistance(DistanceType ip_xb_qu,
                                                 DistanceType dim_,
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `RecoverL2DistanceSqr`

```

    static inline DistanceType RecoverL2DistanceSqr(DistanceType ip_o_q, DistanceType base_norm, DistanceType query_norm) {
        // RaBitQ equatio...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `Rotation`

```

    // Random Givens Rotation
    for (size_t i = 0; i < dim; ++i) {
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `rabitq`

```

export module infinity_core:rabitq_vec_store;

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `rabitq_vec_store`

```

export module infinity_core:rabitq_vec_store;

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `random`

```
#include <ostream>
#include <random>

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `random_device`

```
void GenerateRandomOrthogonalMatrix(DataType *rom, size_t dim) {
    std::random_device rd;
    std::mt19937 gen(rd());
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `raw`

```
struct RabitqStoreData {
    DataType raw_norm_{0}; // Norm of raw vector: ||o||^2
    DataType norm_{0};     // Norm of normalize vector: ||o_r - c||
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `raw_norm`

```
struct RabitqStoreData {
    DataType raw_norm_{0}; // Norm of raw vector: ||o||^2
    DataType norm_{0};     // Norm of normalize vector: ||o_r - c||
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `raw_norm_`

```
struct RabitqStoreData {
    DataType raw_norm_{0}; // Norm of raw vector: ||o||^2
    DataType norm_{0};     // Norm of normalize vector: ||o_r - c||
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `real`

```
    std::mt19937 gen(rd());
    std::uniform_real_distribution<DataType> dist(-1.0, 1.0);

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `reinterpret_cast`

```
        QueryType(QueryType &&other) = default;
        ~QueryType() { delete[] reinterpret_cast<char *>(inner_.release()); }
    };
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `release`

```
        QueryType(QueryType &&other) = default;
        ~QueryType() { delete[] reinterpret_cast<char *>(inner_.release()); }
    };
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `ret`

```

size_t AlignUp(size_t num, size_t align_size) { return (num + align_size - 1) & ~(align_size - 1); }

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `return`

```

size_t AlignUp(size_t num, size_t align_size) { return (num + align_size - 1) & ~(align_size - 1); }

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `rom`

```
template <typename DataType>
void GenerateRandomOrthogonalMatrix(DataType *rom, size_t dim) {
    std::random_device rd;
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `rom_`

```
    RabitqVecStoreMetaBase(This &&other)
        : origin_dim_(std::exchange(other.origin_dim_, 0)), rom_(std::move(other.rom_)), rot_centroid_(std::m...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `rot_centroid`

```
    RabitqVecStoreMetaBase(This &&other)
        : origin_dim_(std::exchange(other.origin_dim_, 0)), rom_(std::move(other.rom_)), rot_centroid_(std::m...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `rot_centroid_`

```
    RabitqVecStoreMetaBase(This &&other)
        : origin_dim_(std::exchange(other.origin_dim_, 0)), rom_(std::move(other.rom_)), rot_centroid_(std::m...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `rot_src`

```
        std::copy(src, src + origin_dim_, align_src.begin());
        std::vector<DataType> rot_src(dim_, 0);
        auto bin_src = std::make_unique<...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `round`

```
        for (size_t d = 0; d < dim_; ++d) {
            const DataType val = std::round((rot_src[d] - lower_bound) * inv_delta);
            sum += va...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)


## S

### `Save`

```

    void Save(LocalFileHandle &file_handle) const {
        file_handle.Append(&origin_dim_, sizeof(origin_dim_));
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `SaveToPtr`

```

    static void SaveToPtr(LocalFileHandle &file_handle,
                          const std::vector<const This *> &inners,
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `Scalar`

```

        // 5.Quantized query (Mean Scalar Quantization)
        DataType sum = 0;
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `SetVec`

```
                this->DecompressCode(inner->GetVec(i, *this), temp_decompress.get(), new_rot_centroid.get());
                inner->SetVec(i, temp_de...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `StoreData`

```
export template <typename DataType, typename AlignType>
struct RabitqStoreData {
    DataType raw_norm_{0}; // Norm of raw vector: ||o||^2
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `StoreType`

```
    using QueryData = RabitqQueryData<DataType, CompressType>;
    using StoreType = const StoreData *;
    struct QueryType {
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `serialize`

```
import std.compat;
import serialize;

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `simde`

```
#elif defined(__GNUC__) && defined(__aarch64__)
#include <simde/x86/sse.h>
#endif
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `sin`

```
            DataType c = std::cos(angle);
            DataType s = std::sin(angle);
            for (size_t k = 0; k < dim; ++k) {
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `size`

```

size_t AlignUp(size_t num, size_t align_size) { return (num + align_size - 1) & ~(align_size - 1); }

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `size_t`

```

size_t AlignUp(size_t num, size_t align_size) { return (num + align_size - 1) & ~(align_size - 1); }

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `sizeof`

```
    // Initialize the identity matrix
    std::memset(rom, 0, dim * dim * sizeof(DataType));
    for (size_t i = 0; i < dim; ++i) {
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `sqrt`

```
        // RaBitQ equation: estimate <\bar{x}, \bar{q}>
        DistanceType inv_sqrt_d = 1 / std::sqrt(dim_);
        DistanceType p1 = inv_sqrt_d * ...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `src`

```

    void CompressToCode(const DataType *src, StoreData *dest) const {
        size_t align_size = MetaType::align_size_;
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `sse`

```

#include <cassert>
#include <ostream>
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `static`

```

    constexpr static DataType tolerance_ = 1e-5;
    constexpr static size_t align_size_ = sizeof(AlignType) * 8;                                    ...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `static_assert`

```
    // DataType type must be i8 & float temporarily
    static_assert(std::is_same<DataType, i8>() || std::is_same<DataType, float>());

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `static_cast`

```
            if ((data[d / align_size_] >> (d % align_size_)) & 1) {
                ip_estimate += static_cast<DistanceType>(query[d]);
            }
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `std`

```

import std;
import std.compat;
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `store`

```

export module infinity_core:rabitq_vec_store;

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `struct`

```
export template <typename DataType, typename AlignType>
struct RabitqStoreData {
    DataType raw_norm_{0}; // Norm of raw vector: ||o||^2
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `sum`

```
    DataType norm_{0};     // Norm of normalize vector: ||o_r - c||
    DataType sum_{0};      // sum of bin code: \sum{x_b}
    DataType error_{0};  ...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `sum_`

```
    DataType norm_{0};     // Norm of normalize vector: ||o_r - c||
    DataType sum_{0};      // sum of bin code: \sum{x_b}
    DataType error_{0};  ...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)


## T

### `This`

```

    using This = RabitqVecStoreMetaBase<DataType, OwnMem>;
    using Inner = RabitqVecStoreInner<DataType, OwnMem>;
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `temp_decompress`

```
        auto new_centroid = std::make_unique<DataType[]>(dim);
        auto temp_decompress = std::make_unique<DataType[]>(dim);
        size_t cur_ve...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `template`

```

template <typename DataType>
void GenerateRandomOrthogonalMatrix(DataType *rom, size_t dim) {
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `temporarily`

```
public:
    // DataType type must be i8 & float temporarily
    static_assert(std::is_same<DataType, i8>() || std::is_same<DataType, float>());
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `tolerance_`

```

    constexpr static DataType tolerance_ = 1e-5;
    constexpr static size_t align_size_ = sizeof(AlignType) * 8;                                    ...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `true`

```
        // Add new vector
        while (true) {
            if (auto ret = query_iter.Next(); ret) {
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `type`

```

template <typename DataType>
void GenerateRandomOrthogonalMatrix(DataType *rom, size_t dim) {
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `typename`

```

template <typename DataType>
void GenerateRandomOrthogonalMatrix(DataType *rom, size_t dim) {
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `Update`

```

        // Update old vector code
        for (auto [inner, size] : inners) {
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `uniform_real_distribution`

```
    std::mt19937 gen(rd());
    std::uniform_real_distribution<DataType> dist(-1.0, 1.0);

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `unique_ptr`

```
    struct QueryType {
        std::unique_ptr<QueryData> inner_;
        QueryData *operator->() const { return inner_.get(); }
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `upper_bound`

```
        DataType lower_bound = std::numeric_limits<DataType>::max();
        DataType upper_bound = std::numeric_limits<DataType>::lowest();
        D...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `using`

```
public:
    using AlignType = u8;    // Align for 1-bit quantizer
    using CompressType = u8; // Compress query per dimension size
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `VertexType`

```

    void Prefetch(VertexType vec_i, const Meta &meta) const { _mm_prefetch(reinterpret_cast<const char *>(GetVec(vec_i, meta)), _MM_HINT_T0); }

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `val`

```
        for (size_t d = 0; d < dim_; ++d) {
            const DataType val = rot_src[d];
            lower_bound = std::min(lower_bound, val);
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `valued`

```

        // 2.Decode to real-valued vector
        for (size_t d = 0; d < dim_; ++d) {
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `vec`

```

export module infinity_core:rabitq_vec_store;

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `vec_i`

```

    void Prefetch(VertexType vec_i, const Meta &meta) const { _mm_prefetch(reinterpret_cast<const char *>(GetVec(vec_i, meta)), _MM_HINT_T0); }

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `vector`

```
struct RabitqStoreData {
    DataType raw_norm_{0}; // Norm of raw vector: ||o||^2
    DataType norm_{0};     // Norm of normalize vector: ||o_r - c||
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `void`

```
template <typename DataType>
void GenerateRandomOrthogonalMatrix(DataType *rom, size_t dim) {
    std::random_device rd;
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `while`

```
        // Add new vector
        while (true) {
            if (auto ret = query_iter.Next(); ret) {
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)


## X

### `x86`

```

#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
#include <xmmintrin.h>
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `x_b`

```
    DataType norm_{0};     // Norm of normalize vector: ||o_r - c||
    DataType sum_{0};      // sum of bin code: \sum{x_b}
    DataType error_{0};  ...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `x_i`

```
        for (size_t d = 0; d < dim_; ++d) {
            DataType x_i = ((bin_src[d / align_size] >> (d % align_size)) & 1) ? inv_sqrt_d : -inv_sqrt_d;...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `xmmintrin`

```
#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
#include <xmmintrin.h>
#elif defined(__GNUC__) && defined(__aarch64__)
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)


## _

### `_mm_prefetch`

```

    void Prefetch(VertexType vec_i, const Meta &meta) const { _mm_prefetch(reinterpret_cast<const char *>(GetVec(vec_i, meta)), _MM_HINT_T0); }

```

[↑ Back to docs](rabitq_vec_store_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
