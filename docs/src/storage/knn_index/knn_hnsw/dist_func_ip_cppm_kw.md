# Keywords Index: dist_func_ip.cppm

**Source:** `src/storage/knn_index/knn_hnsw/dist_func_ip.cppm`
**Total Keywords:** 204

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `AlignType`

```
    using CompressType = typename MetaType::CompressType;
    using AlignType = typename MetaType::AlignType;

```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `auto`

```
        i32 c1c2_ip = SIMDFunc(v1->compress_vec_, v2->compress_vec_, dim);
        auto scale1 = v1->scale_;
        auto scale2 = v2->scale_;
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `base`

```
private:
    DistanceType Inner(const QueryType &query, const StoreType &base, size_t dim) const {
        // estimate <x, q>
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `bias1`

```
        auto scale2 = v2->scale_;
        auto bias1 = v1->bias_;
        auto bias2 = v2->bias_;
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `bias2`

```
        auto bias1 = v1->bias_;
        auto bias2 = v2->bias_;
        auto [norm1_scale_1, mean_c_scale_1] = v1->local_cache_;
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `bias_`

```
        auto scale2 = v2->scale_;
        auto bias1 = v1->bias_;
        auto bias2 = v2->bias_;
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `CompressType`

```

export template <typename DataType, typename CompressType>
class LVQIPDist;
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `c1c2_ip`

```
        size_t dim = vec_store_meta.dim();
        i32 c1c2_ip = SIMDFunc(v1->compress_vec_, v2->compress_vec_, dim);
        auto scale1 = v1->scale_...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `class`

```
export template <typename DataType, typename CompressType>
class LVQIPDist;

```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `compress`

```
public:
    // for ip distance, const1 = scale * norm1(compress), const2 = scale * <mean, compress>
    using LocalCacheType = std::pair<DataType, Dat...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `compress_vec_`

```
        size_t dim = vec_store_meta.dim();
        i32 c1c2_ip = SIMDFunc(v1->compress_vec_, v2->compress_vec_, dim);
        auto scale1 = v1->scale_...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `conditional_t`

```
private:
    using SIMDFuncType = std::conditional_t<std::is_same_v<DataType, float>, f32, i32> (*)(const DataType *, const DataType *, size_t);

```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `const`

```
private:
    using SIMDFuncType = std::conditional_t<std::is_same_v<DataType, float>, f32, i32> (*)(const DataType *, const DataType *, size_t);

```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `const1`

```
public:
    // for ip distance, const1 = scale * norm1(compress), const2 = scale * <mean, compress>
    using LocalCacheType = std::pair<DataType, Dat...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `const2`

```
public:
    // for ip distance, const1 = scale * norm1(compress), const2 = scale * <mean, compress>
    using LocalCacheType = std::pair<DataType, Dat...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `constexpr`

```
    PlainIPDist(size_t dim) {
        if constexpr (std::is_same<DataType, float>()) {
            if (dim % 16 == 0) {
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)


## D

### `DataStore`

```

    template <typename DataStore>
    DistanceType operator()(const QueryType &v1, VertexType v2_i, const DataStore &data_store, VertexType v1_i = kI...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `DataType`

```

export template <typename DataType, typename CompressType>
class LVQIPDist;
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `DistanceType`

```
    using QueryType = typename VecStoreMeta::QueryType;
    using DistanceType = typename VecStoreMeta::DistanceType;
    using LVQDist = LVQIPDist<Da...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `DumpGlobalCache`

```

    static void DumpGlobalCache(std::ostream &os, const GlobalCacheType &global_cache) {
        os << "norm1_mean: " << global_cache.first << ", nor...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `DumpLocalCache`

```

    static void DumpLocalCache(std::ostream &os, const LocalCacheType &local_cache) {
        os << "norm1: " << local_cache.first << ", mean_c: " <<...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `data_store`

```
    template <typename DataStore>
    DistanceType operator()(const QueryType &v1, VertexType v2_i, const DataStore &data_store, VertexType v1_i = kIn...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `default`

```
    }
    ~PlainIPDist() = default;
    PlainIPDist(size_t dim) {
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `dim`

```
    ~PlainIPDist() = default;
    PlainIPDist(size_t dim) {
        if constexpr (std::is_same<DataType, float>()) {
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `dist`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `dist_func_ip`

```

export module infinity_core:dist_func_ip;

```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `distance`

```
public:
    // for ip distance, const1 = scale * norm1(compress), const2 = scale * <mean, compress>
    using LocalCacheType = std::pair<DataType, Dat...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `double`

```
    // for ip distance, const1 = norm1(mean), const2 = norm2(mean)
    using GlobalCacheType = std::pair<double, double>;

```

[↑ Back to docs](dist_func_ip_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `else`

```
                SIMDFunc = GetSIMD_FUNCTIONS().HNSW_F32IP_16_ptr_;
            } else {
                SIMDFunc = GetSIMD_FUNCTIONS().HNSW_F32IP_ptr_...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `endl`

```
    static void DumpLocalCache(std::ostream &os, const LocalCacheType &local_cache) {
        os << "norm1: " << local_cache.first << ", mean_c: " << ...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `error_`

```
        // estimate ||o_r, q_r||^2
        DistanceType res = MetaType::RecoverL2DistanceSqr(ip_recover / base->error_, base->norm_, query->query_norm...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `estimate`

```
    DistanceType Inner(const QueryType &query, const StoreType &base, size_t dim) const {
        // estimate <x, q>
        // DistanceType ip_estima...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `exchange`

```
    PlainIPDist() : SIMDFunc(nullptr) {}
    PlainIPDist(PlainIPDist &&other) : SIMDFunc(std::exchange(other.SIMDFunc, nullptr)) {}
    PlainIPDist &o...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `export`

```

export module infinity_core:dist_func_ip;

```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)


## F

### `f32`

```
private:
    using SIMDFuncType = std::conditional_t<std::is_same_v<DataType, float>, f32, i32> (*)(const DataType *, const DataType *, size_t);

```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `first`

```
    static void DumpLocalCache(std::ostream &os, const LocalCacheType &local_cache) {
        os << "norm1: " << local_cache.first << ", mean_c: " << ...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `float`

```
private:
    using SIMDFuncType = std::conditional_t<std::is_same_v<DataType, float>, f32, i32> (*)(const DataType *, const DataType *, size_t);

```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)


## G

### `GetSIMD_FUNCTIONS`

```
            if (dim % 16 == 0) {
                SIMDFunc = GetSIMD_FUNCTIONS().HNSW_F32IP_16_ptr_;
            } else {
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `GetVec`

```
    DistanceType operator()(const QueryType &v1, VertexType v2_i, const DataStore &data_store, VertexType v1_i = kInvalidVertex) const {
        retur...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `GlobalCacheType`

```
    // for ip distance, const1 = norm1(mean), const2 = norm2(mean)
    using GlobalCacheType = std::pair<double, double>;

```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `global_cache`

```

    static void DumpGlobalCache(std::ostream &os, const GlobalCacheType &global_cache) {
        os << "norm1_mean: " << global_cache.first << ", nor...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)


## H

### `HNSW_F32IP_16_ptr_`

```
            if (dim % 16 == 0) {
                SIMDFunc = GetSIMD_FUNCTIONS().HNSW_F32IP_16_ptr_;
            } else {
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `HNSW_F32IP_ptr_`

```
            } else {
                SIMDFunc = GetSIMD_FUNCTIONS().HNSW_F32IP_ptr_;
            }
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `HNSW_I8IP_16_ptr_`

```
            } else if (dim % 16 == 0) {
                SIMDFunc = GetSIMD_FUNCTIONS().HNSW_I8IP_16_ptr_;
            } else {
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `HNSW_I8IP_32_ptr_`

```
            } else if (dim % 32 == 0) {
                SIMDFunc = GetSIMD_FUNCTIONS().HNSW_I8IP_32_ptr_;
            } else if (dim % 16 == 0) {
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `HNSW_I8IP_64_ptr_`

```
            if (dim % 64 == 0) {
                SIMDFunc = GetSIMD_FUNCTIONS().HNSW_I8IP_64_ptr_;
            } else if (dim % 32 == 0) {
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `HNSW_I8IP_ptr_`

```
            } else {
                SIMDFunc = GetSIMD_FUNCTIONS().HNSW_I8IP_ptr_;
            }
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `HNSW_U8IP_16_ptr_`

```
            } else if (dim % 16 == 0) {
                SIMDFunc = GetSIMD_FUNCTIONS().HNSW_U8IP_16_ptr_;
            } else {
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `HNSW_U8IP_32_ptr_`

```
            } else if (dim % 32 == 0) {
                SIMDFunc = GetSIMD_FUNCTIONS().HNSW_U8IP_32_ptr_;
            } else if (dim % 16 == 0) {
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `HNSW_U8IP_64_ptr_`

```
            if (dim % 64 == 0) {
                SIMDFunc = GetSIMD_FUNCTIONS().HNSW_U8IP_64_ptr_;
            } else if (dim % 32 == 0) {
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `HNSW_U8IP_ptr_`

```
            } else {
                SIMDFunc = GetSIMD_FUNCTIONS().HNSW_U8IP_ptr_;
            }
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `hnsw_common`

```

import :hnsw_common;
import :plain_vec_store;
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `Inner`

```
    DistanceType operator()(const QueryType &v1, VertexType v2_i, const DataStore &data_store, VertexType v1_i = kInvalidVertex) const {
        retur...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `IpDistanceBetweenQueryAndBinaryCode`

```
        // estimate <x, q>
        // DistanceType ip_estimate = MetaType::IpDistanceBetweenQueryAndBinaryCode(query->query_compress_vec_, base->compr...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `IsApproxZero`

```
        // Recover ip distance
        if (MetaType::IsApproxZero(base->raw_norm_) || MetaType::IsApproxZero(query->query_raw_norm_)) {
            re...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `i32`

```
private:
    using SIMDFuncType = std::conditional_t<std::is_same_v<DataType, float>, f32, i32> (*)(const DataType *, const DataType *, size_t);

```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `i64`

```
    static LocalCacheType MakeLocalCache(const CompressType *c, DataType scale, size_t dim, const MeanType *mean) {
        i64 norm1 = 0;
        Mea...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `import`

```

import :hnsw_common;
import :plain_vec_store;
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `infinity`

```

export module infinity_core:dist_func_ip;

```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:dist_func_ip;

```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `ip_estimate`

```
        // estimate <x, q>
        // DistanceType ip_estimate = MetaType::IpDistanceBetweenQueryAndBinaryCode(query->query_compress_vec_, base->compr...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `ip_recover`

```
        DistanceType ip_estimate = SIMDFunc(query->query_compress_vec_, base->compress_vec_, dim);
        DistanceType ip_recover =
            MetaT...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `is_same`

```
private:
    using SIMDFuncType = std::conditional_t<std::is_same_v<DataType, float>, f32, i32> (*)(const DataType *, const DataType *, size_t);

```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `is_same_v`

```
private:
    using SIMDFuncType = std::conditional_t<std::is_same_v<DataType, float>, f32, i32> (*)(const DataType *, const DataType *, size_t);

```

[↑ Back to docs](dist_func_ip_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `LVQDist`

```
    using DistanceType = typename VecStoreMeta::DistanceType;
    using LVQDist = LVQIPDist<DataType, i8>;
    using RabitqDist = RabitqIPDist<DataTyp...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `LVQIPCache`

```
export template <typename DataType, typename CompressType>
class LVQIPCache {
public:
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `LVQIPDist`

```
export template <typename DataType, typename CompressType>
class LVQIPDist;

```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `LVQVecStoreMetaType`

```
    using RabitqDist = This;
    using VecStoreMetaType = LVQVecStoreMetaType<DataType, CompressType, LVQIPCache<DataType, CompressType>>;
    using S...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `LocalCacheType`

```
    // for ip distance, const1 = scale * norm1(compress), const2 = scale * <mean, compress>
    using LocalCacheType = std::pair<DataType, DataType>;
...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `local_cache`

```

    static void DumpLocalCache(std::ostream &os, const LocalCacheType &local_cache) {
        os << "norm1: " << local_cache.first << ", mean_c: " <<...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `local_cache_`

```
        auto bias2 = v2->bias_;
        auto [norm1_scale_1, mean_c_scale_1] = v1->local_cache_;
        auto [norm1_scale_2, mean_c_scale_2] = v2->lo...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `lvq_vec_store`

```
import :plain_vec_store;
import :lvq_vec_store;
import :rabitq_vec_store;
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)


## M

### `MakeGlobalCache`

```

    static GlobalCacheType MakeGlobalCache(const MeanType *mean, size_t dim) {
        MeanType norm1 = 0;
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `MakeLocalCache`

```

    static LocalCacheType MakeLocalCache(const CompressType *c, DataType scale, size_t dim, const MeanType *mean) {
        i64 norm1 = 0;
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `MeanType`

```

    static LocalCacheType MakeLocalCache(const CompressType *c, DataType scale, size_t dim, const MeanType *mean) {
        i64 norm1 = 0;
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `MetaType`

```
    using RabitqDist = This;
    using VecStoreMetaType = LVQVecStoreMetaType<DataType, CompressType, LVQIPCache<DataType, CompressType>>;
    using S...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `mean`

```
public:
    // for ip distance, const1 = scale * norm1(compress), const2 = scale * <mean, compress>
    using LocalCacheType = std::pair<DataType, Dat...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `mean_c`

```
        i64 norm1 = 0;
        MeanType mean_c = 0;
        for (size_t i = 0; i < dim; i++) {
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `mean_c_scale_1`

```
        auto bias2 = v2->bias_;
        auto [norm1_scale_1, mean_c_scale_1] = v1->local_cache_;
        auto [norm1_scale_2, mean_c_scale_2] = v2->lo...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `mean_c_scale_2`

```
        auto [norm1_scale_1, mean_c_scale_1] = v1->local_cache_;
        auto [norm1_scale_2, mean_c_scale_2] = v2->local_cache_;
        auto [norm1_...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `module`

```

export module infinity_core:dist_func_ip;

```

[↑ Back to docs](dist_func_ip_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `norm1`

```
public:
    // for ip distance, const1 = scale * norm1(compress), const2 = scale * <mean, compress>
    using LocalCacheType = std::pair<DataType, Dat...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `norm1_mean`

```
    static void DumpGlobalCache(std::ostream &os, const GlobalCacheType &global_cache) {
        os << "norm1_mean: " << global_cache.first << ", norm...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `norm1_scale_1`

```
        auto bias2 = v2->bias_;
        auto [norm1_scale_1, mean_c_scale_1] = v1->local_cache_;
        auto [norm1_scale_2, mean_c_scale_2] = v2->lo...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `norm1_scale_2`

```
        auto [norm1_scale_1, mean_c_scale_1] = v1->local_cache_;
        auto [norm1_scale_2, mean_c_scale_2] = v2->local_cache_;
        auto [norm1_...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `norm2`

```
    using LocalCacheType = std::pair<DataType, DataType>;
    // for ip distance, const1 = norm1(mean), const2 = norm2(mean)
    using GlobalCacheType...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `norm2_mean`

```
    static void DumpGlobalCache(std::ostream &os, const GlobalCacheType &global_cache) {
        os << "norm1_mean: " << global_cache.first << ", norm...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `norm_`

```
        // estimate ||o_r, q_r||^2
        DistanceType res = MetaType::RecoverL2DistanceSqr(ip_recover / base->error_, base->norm_, query->query_norm...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `nullptr`

```

    SIMDFuncType SIMDFunc = nullptr;

```

[↑ Back to docs](dist_func_ip_cppm_docs.md)


## O

### `o_r`

```

        // estimate ||o_r, q_r||^2
        DistanceType res = MetaType::RecoverL2DistanceSqr(ip_recover / base->error_, base->norm_, query->query_nor...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `operator`

```
    PlainIPDist(PlainIPDist &&other) : SIMDFunc(std::exchange(other.SIMDFunc, nullptr)) {}
    PlainIPDist &operator=(PlainIPDist &&other) {
        i...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `ostream`

```

    static void DumpLocalCache(std::ostream &os, const LocalCacheType &local_cache) {
        os << "norm1: " << local_cache.first << ", mean_c: " <<...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `other`

```
    PlainIPDist() : SIMDFunc(nullptr) {}
    PlainIPDist(PlainIPDist &&other) : SIMDFunc(std::exchange(other.SIMDFunc, nullptr)) {}
    PlainIPDist &o...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)


## P

### `PlainIPDist`

```
export template <typename DataType>
class PlainIPDist {
public:
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `PlainVecStoreMeta`

```
    using This = PlainIPDist<DataType>;
    using VecStoreMeta = PlainVecStoreMeta<DataType>;
    using StoreType = typename VecStoreMeta::StoreType;
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `pair`

```
    // for ip distance, const1 = scale * norm1(compress), const2 = scale * <mean, compress>
    using LocalCacheType = std::pair<DataType, DataType>;
...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `plain_vec_store`

```
import :hnsw_common;
import :plain_vec_store;
import :lvq_vec_store;
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `private`

```

private:
    using SIMDFuncType = std::conditional_t<std::is_same_v<DataType, float>, f32, i32> (*)(const DataType *, const DataType *, size_t);
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `public`

```
class PlainIPDist {
public:
    using This = PlainIPDist<DataType>;
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)


## Q

### `QueryType`

```
    using StoreType = typename VecStoreMeta::StoreType;
    using QueryType = typename VecStoreMeta::QueryType;
    using DistanceType = typename VecS...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `q_r`

```

        // estimate ||o_r, q_r||^2
        DistanceType res = MetaType::RecoverL2DistanceSqr(ip_recover / base->error_, base->norm_, query->query_nor...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `query`

```
private:
    DistanceType Inner(const QueryType &query, const StoreType &base, size_t dim) const {
        // estimate <x, q>
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `query_compress_vec_`

```
        // estimate <x, q>
        // DistanceType ip_estimate = MetaType::IpDistanceBetweenQueryAndBinaryCode(query->query_compress_vec_, base->compr...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `query_delta_`

```
        DistanceType ip_recover =
            MetaType::RecoverIpDistance(ip_estimate, dim, base->sum_, query->query_sum_, query->query_lower_bound_, ...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `query_lower_bound_`

```
        DistanceType ip_recover =
            MetaType::RecoverIpDistance(ip_estimate, dim, base->sum_, query->query_sum_, query->query_lower_bound_, ...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `query_norm_`

```
        // estimate ||o_r, q_r||^2
        DistanceType res = MetaType::RecoverL2DistanceSqr(ip_recover / base->error_, base->norm_, query->query_norm...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `query_raw_norm_`

```
        // Recover ip distance
        if (MetaType::IsApproxZero(base->raw_norm_) || MetaType::IsApproxZero(query->query_raw_norm_)) {
            re...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `query_sum_`

```
        DistanceType ip_recover =
            MetaType::RecoverIpDistance(ip_estimate, dim, base->sum_, query->query_sum_, query->query_lower_bound_, ...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)


## R

### `RabitqDist`

```
    using LVQDist = LVQIPDist<DataType, i8>;
    using RabitqDist = RabitqIPDist<DataType>;

```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `RabitqIPDist`

```
export template <typename DataType>
class RabitqIPDist;

```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `RabitqVecStoreMetaType`

```
    using RabitqDist = This;
    using MetaType = RabitqVecStoreMetaType<DataType>;
    using StoreType = typename MetaType::StoreType;
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `Rabitq_U8IP_16_ptr_`

```
            } else if (dim % 16 == 0) {
                SIMDFunc = GetSIMD_FUNCTIONS().Rabitq_U8IP_16_ptr_;
            } else {
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `Rabitq_U8IP_32_ptr_`

```
            } else if (dim % 32 == 0) {
                SIMDFunc = GetSIMD_FUNCTIONS().Rabitq_U8IP_32_ptr_;
            } else if (dim % 16 == 0) {
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `Rabitq_U8IP_64_ptr_`

```
            if (dim % 64 == 0) {
                SIMDFunc = GetSIMD_FUNCTIONS().Rabitq_U8IP_64_ptr_;
            } else if (dim % 32 == 0) {
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `Rabitq_U8IP_ptr_`

```
            } else {
                SIMDFunc = GetSIMD_FUNCTIONS().Rabitq_U8IP_ptr_;
            }
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `Recover`

```
        DistanceType ip_recover =
            MetaType::RecoverIpDistance(ip_estimate, dim, base->sum_, query->query_sum_, query->query_lower_bound_, ...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `RecoverIpDistance`

```
        DistanceType ip_recover =
            MetaType::RecoverIpDistance(ip_estimate, dim, base->sum_, query->query_sum_, query->query_lower_bound_, ...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `RecoverL2DistanceSqr`

```
        // estimate ||o_r, q_r||^2
        DistanceType res = MetaType::RecoverL2DistanceSqr(ip_recover / base->error_, base->norm_, query->query_norm...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `rabitq_vec_store`

```
import :lvq_vec_store;
import :rabitq_vec_store;
import :simd_functions;
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `raw_norm_`

```
        // Recover ip distance
        if (MetaType::IsApproxZero(base->raw_norm_) || MetaType::IsApproxZero(query->query_raw_norm_)) {
            re...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `return`

```
        }
        return *this;
    }
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)


## S

### `SIMDFunc`

```
private:
    using SIMDFuncType = std::conditional_t<std::is_same_v<DataType, float>, f32, i32> (*)(const DataType *, const DataType *, size_t);

```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `SIMDFuncType`

```
private:
    using SIMDFuncType = std::conditional_t<std::is_same_v<DataType, float>, f32, i32> (*)(const DataType *, const DataType *, size_t);

```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `StoreType`

```
    using VecStoreMeta = PlainVecStoreMeta<DataType>;
    using StoreType = typename VecStoreMeta::StoreType;
    using QueryType = typename VecStoreM...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `scale`

```
public:
    // for ip distance, const1 = scale * norm1(compress), const2 = scale * <mean, compress>
    using LocalCacheType = std::pair<DataType, Dat...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `scale1`

```
        i32 c1c2_ip = SIMDFunc(v1->compress_vec_, v2->compress_vec_, dim);
        auto scale1 = v1->scale_;
        auto scale2 = v2->scale_;
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `scale2`

```
        auto scale1 = v1->scale_;
        auto scale2 = v2->scale_;
        auto bias1 = v1->bias_;
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `scale_`

```
        i32 c1c2_ip = SIMDFunc(v1->compress_vec_, v2->compress_vec_, dim);
        auto scale1 = v1->scale_;
        auto scale2 = v2->scale_;
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `second`

```
    static void DumpLocalCache(std::ostream &os, const LocalCacheType &local_cache) {
        os << "norm1: " << local_cache.first << ", mean_c: " << ...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `simd_functions`

```
import :rabitq_vec_store;
import :simd_functions;

```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `size_t`

```
private:
    using SIMDFuncType = std::conditional_t<std::is_same_v<DataType, float>, f32, i32> (*)(const DataType *, const DataType *, size_t);

```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `static`

```

    static LocalCacheType MakeLocalCache(const CompressType *c, DataType scale, size_t dim, const MeanType *mean) {
        i64 norm1 = 0;
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `sum_`

```
        DistanceType ip_recover =
            MetaType::RecoverIpDistance(ip_estimate, dim, base->sum_, query->query_sum_, query->query_lower_bound_, ...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)


## T

### `This`

```
public:
    using This = PlainIPDist<DataType>;
    using VecStoreMeta = PlainVecStoreMeta<DataType>;
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `ToLVQDistance`

```

    LVQDist ToLVQDistance(size_t dim) &&;

```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `ToRabitqDistance`

```

    RabitqDist ToRabitqDistance(size_t dim) &&;

```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `template`

```

export template <typename DataType, typename CompressType>
class LVQIPDist;
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `typename`

```

export template <typename DataType, typename CompressType>
class LVQIPDist;
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `using`

```
public:
    using This = PlainIPDist<DataType>;
    using VecStoreMeta = PlainVecStoreMeta<DataType>;
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)


## V

### `VecStoreMeta`

```
    using This = PlainIPDist<DataType>;
    using VecStoreMeta = PlainVecStoreMeta<DataType>;
    using StoreType = typename VecStoreMeta::StoreType;
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `VecStoreMetaType`

```
    using RabitqDist = This;
    using VecStoreMetaType = LVQVecStoreMetaType<DataType, CompressType, LVQIPCache<DataType, CompressType>>;
    using S...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `VertexType`

```
    template <typename DataStore>
    DistanceType operator()(const QueryType &v1, VertexType v2_i, const DataStore &data_store, VertexType v1_i = kIn...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `v1_i`

```
    template <typename DataStore>
    DistanceType operator()(const QueryType &v1, VertexType v2_i, const DataStore &data_store, VertexType v1_i = kIn...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `v2_i`

```
    template <typename DataStore>
    DistanceType operator()(const QueryType &v1, VertexType v2_i, const DataStore &data_store, VertexType v1_i = kIn...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `vec_store_meta`

```
    DistanceType operator()(const QueryType &v1, VertexType v2_i, const DataStore &data_store, VertexType v1_i = kInvalidVertex) const {
        retur...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `void`

```

    static void DumpLocalCache(std::ostream &os, const LocalCacheType &local_cache) {
        os << "norm1: " << local_cache.first << ", mean_c: " <<...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dist_func_ip_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
