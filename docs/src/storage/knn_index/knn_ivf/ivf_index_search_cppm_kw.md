# Keywords Index: ivf_index_search.cppm

**Source:** `src/storage/knn_index/knn_ivf/ivf_index_search.cppm`
**Total Keywords:** 195

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `AddResult`

```
                                       std::bind(&IVF_Search_HandlerT::SatisfyFilter, this, std::placeholders::_1),
                                  ...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `AppendFilter`

```
struct IVF_Filter<false> {
    AppendFilter filter_;
    IVF_Filter(const Bitmask &bitmask, const SegmentOffset max_segment_offset) : filter_(max_segm...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `auto`

```
    std::tuple<size_t, std::unique_ptr<DistanceDataType[]>, std::unique_ptr<SegmentOffset[]>> EndWithoutSort() {
        const auto result_cnt = EndWi...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `Begin`

```
    virtual ~IVF_Search_Handler() = default;
    virtual void Begin() = 0;
    virtual void Search(const IVFIndexInChunk *ivf_index_in_chunk) = 0;
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `Bitmask`

```
struct IVF_Filter<true> {
    BitmaskFilter<SegmentOffset> filter_;
    IVF_Filter(const Bitmask &bitmask, const SegmentOffset max_segment_offset) : f...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `BitmaskFilter`

```
struct IVF_Filter<true> {
    BitmaskFilter<SegmentOffset> filter_;
    IVF_Filter(const Bitmask &bitmask, const SegmentOffset max_segment_offset) : f...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `bind`

```
                                       this->ivf_params_.nprobe_,
                                       std::bind(&IVF_Search_HandlerT::SatisfyFilter...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `bitmask`

```

template <bool use_bitmask>
struct IVF_Filter;
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `bool`

```

template <bool use_bitmask>
struct IVF_Filter;
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `CompareMax`

```
    static_assert(t == LogicalType::kEmbedding || t == LogicalType::kMultiVector);
    static constexpr bool NEED_FLIP = !std::is_same_v<CompareMax<Di...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `class`

```
export template <typename DistanceDataType>
class IVF_Search_Handler {
protected:
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `conditional_t`

```
    static constexpr bool NEED_FLIP = !std::is_same_v<CompareMax<DistanceDataType, SegmentOffset>, C<DistanceDataType, SegmentOffset>>;
    using Resu...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `const`

```
export struct IVF_Search_Params {
    const KnnDistanceBase1 *knn_distance_{};
    const KnnScanSharedData *knn_scan_shared_data_{};
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `constexpr`

```
    static_assert(t == LogicalType::kEmbedding || t == LogicalType::kMultiVector);
    static constexpr bool NEED_FLIP = !std::is_same_v<CompareMax<Di...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)


## D

### `DistanceDataType`

```

export template <typename DistanceDataType>
class IVF_Search_Handler {
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `data_type`

```
import internal_types;
import data_type;
import knn_expr;
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `default`

```
public:
    virtual ~IVF_Search_Handler() = default;
    virtual void Begin() = 0;
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `distance_output_ptr_`

```
    IVF_Search_Params ivf_params_;
    std::unique_ptr<DistanceDataType[]> distance_output_ptr_{};
    std::unique_ptr<SegmentOffset[]> segment_offset...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)


## E

### `EmbeddingDataType`

```
    const void *query_embedding_{};
    EmbeddingDataType query_elem_type_{EmbeddingDataType::kElemInvalid};
    KnnDistanceType knn_distance_type_{Kn...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `EndWithoutSort`

```
    }
    virtual size_t EndWithoutSortAndGetResultSize() = 0;

```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `EndWithoutSortAndGetResultSize`

```
    }
    virtual size_t EndWithoutSortAndGetResultSize() = 0;

```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `else`

```
            result_handler_.AddResult(0, d, i);
        } else {
            static_assert(t == LogicalType::kMultiVector);
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `explicit`

```

    explicit IVF_Search_Handler(const IVF_Search_Params &ivf_params) : ivf_params_(ivf_params) {
        distance_output_ptr_ = std::make_unique_for_...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `export`

```

export module infinity_core:ivf_index_search;

```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)


## F

### `f32`

```
class IVF_Search_HandlerT final : public IVF_Search_Handler<DistanceDataType> {
    static_assert(std::is_same_v<DistanceDataType, f32>); // KnnDistan...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `false`

```
template <>
struct IVF_Filter<false> {
    AppendFilter filter_;
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `filter_`

```
struct IVF_Filter<true> {
    BitmaskFilter<SegmentOffset> filter_;
    IVF_Filter(const Bitmask &bitmask, const SegmentOffset max_segment_offset) : f...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `final`

```
          typename MultiVectorInnerTopnIndexType = void>
class IVF_Search_HandlerT final : public IVF_Search_Handler<DistanceDataType> {
    static_as...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `fmt`

```
        if (top_k <= 0) {
            RecoverableError(Status::SyntaxError(fmt::format("Invalid topk: {}", top_k)));
            return nullptr;
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `format`

```
        if (top_k <= 0) {
            RecoverableError(Status::SyntaxError(fmt::format("Invalid topk: {}", top_k)));
            return nullptr;
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)


## G

### `GetIVFIndexStoragePtr`

```
    void Search(const IVFIndexInChunk *ivf_index_in_chunk) override {
        const auto *ivf_index_storage = ivf_index_in_chunk->GetIVFIndexStoragePt...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `GetIVFSearchHandler`

```
std::unique_ptr<IVF_Search_Handler<DistanceDataType>>
GetIVFSearchHandler(const IVF_Search_Params &ivf_params, const Bitmask &bitmask, const SegmentOf...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `GetSize`

```
        result_handler_.EndWithoutSort();
        const auto result_cnt = result_handler_.GetSize(0);
        if constexpr (NEED_FLIP) {
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `get`

```
        : IVF_Search_Handler<DistanceDataType>(ivf_params), filter_(bitmask, max_segment_offset),
          result_handler_(1, this->ivf_params_.topk_...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)


## H

### `HeapResultHandler`

```
    using ResultHandler = std::conditional_t<t == LogicalType::kEmbedding,
                                             HeapResultHandler<CompareMax<D...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)


## I

### `IVFIndexInChunk`

```
    virtual void Begin() = 0;
    virtual void Search(const IVFIndexInChunk *ivf_index_in_chunk) = 0;
    virtual void Search(const IVFIndexInMem *ivf...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `IVFIndexInMem`

```
    virtual void Search(const IVFIndexInChunk *ivf_index_in_chunk) = 0;
    virtual void Search(const IVFIndexInMem *ivf_index_in_mem) = 0;
    std::t...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `IVF_Filter`

```
template <bool use_bitmask>
struct IVF_Filter;

```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `IVF_Search_Handler`

```
export template <typename DistanceDataType>
class IVF_Search_Handler {
protected:
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `IVF_Search_HandlerT`

```
          typename MultiVectorInnerTopnIndexType = void>
class IVF_Search_HandlerT final : public IVF_Search_Handler<DistanceDataType> {
    static_as...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `IVF_Search_Params`

```

export struct IVF_Search_Params {
    const KnnDistanceBase1 *knn_distance_{};
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `Invalid`

```
    const void *query_embedding_{};
    EmbeddingDataType query_elem_type_{EmbeddingDataType::kElemInvalid};
    KnnDistanceType knn_distance_type_{Kn...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `i32`

```
    KnnDistanceType knn_distance_type_{KnnDistanceType::kInvalid};
    i32 nprobe_{1};

```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `i64`

```
    const KnnScanSharedData *knn_scan_shared_data_{};
    i64 topk_{};
    const void *query_embedding_{};
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `import`

```

import :knn_scan_data;
import :knn_result_handler;
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `infinity`

```

export module infinity_core:ivf_index_search;

```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:ivf_index_search;

```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `infinity_exception`

```
import :multivector_result_handler;
import :infinity_exception;
import :status;
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `is_same_v`

```
class IVF_Search_HandlerT final : public IVF_Search_Handler<DistanceDataType> {
    static_assert(std::is_same_v<DistanceDataType, f32>); // KnnDistan...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `ivf_index_data`

```
import :knn_filter;
import :ivf_index_data;
import :ivf_index_data_in_mem;
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `ivf_index_data_in_mem`

```
import :ivf_index_data;
import :ivf_index_data_in_mem;
import :ivf_index_storage;
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `ivf_index_in_chunk`

```
    virtual void Begin() = 0;
    virtual void Search(const IVFIndexInChunk *ivf_index_in_chunk) = 0;
    virtual void Search(const IVFIndexInMem *ivf...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `ivf_index_in_mem`

```
    virtual void Search(const IVFIndexInChunk *ivf_index_in_chunk) = 0;
    virtual void Search(const IVFIndexInMem *ivf_index_in_mem) = 0;
    std::t...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `ivf_index_search`

```

export module infinity_core:ivf_index_search;

```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `ivf_index_storage`

```
import :ivf_index_data_in_mem;
import :ivf_index_storage;
import :search_top_1;
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `ivf_params`

```
protected:
    IVF_Search_Params ivf_params_;
    std::unique_ptr<DistanceDataType[]> distance_output_ptr_{};
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `ivf_params_`

```
protected:
    IVF_Search_Params ivf_params_;
    std::unique_ptr<DistanceDataType[]> distance_output_ptr_{};
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `KNN`

```
    } else {
        static_assert(false, "Invalid LogicalType for KNN");
        return nullptr;
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `KnnDistanceBase1`

```
export struct IVF_Search_Params {
    const KnnDistanceBase1 *knn_distance_{};
    const KnnScanSharedData *knn_scan_shared_data_{};
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `KnnDistanceType`

```
    EmbeddingDataType query_elem_type_{EmbeddingDataType::kElemInvalid};
    KnnDistanceType knn_distance_type_{KnnDistanceType::kInvalid};
    i32 np...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `KnnScanFunctionData`

```

    static IVF_Search_Params Make(const KnnScanFunctionData *knn_scan_function_data);
};
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `KnnScanSharedData`

```
    const KnnDistanceBase1 *knn_distance_{};
    const KnnScanSharedData *knn_scan_shared_data_{};
    i64 topk_{};
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `knn_distance_`

```
export struct IVF_Search_Params {
    const KnnDistanceBase1 *knn_distance_{};
    const KnnScanSharedData *knn_scan_shared_data_{};
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `knn_distance_type_`

```
    EmbeddingDataType query_elem_type_{EmbeddingDataType::kElemInvalid};
    KnnDistanceType knn_distance_type_{KnnDistanceType::kInvalid};
    i32 np...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `knn_expr`

```
import data_type;
import knn_expr;

```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `knn_filter`

```
import :roaring_bitmap;
import :knn_filter;
import :ivf_index_data;
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `knn_result_handler`

```
import :knn_scan_data;
import :knn_result_handler;
import :multivector_result_handler;
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `knn_scan_data`

```

import :knn_scan_data;
import :knn_result_handler;
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `knn_scan_function_data`

```

    static IVF_Search_Params Make(const KnnScanFunctionData *knn_scan_function_data);
};
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `knn_scan_shared_data_`

```
    const KnnDistanceBase1 *knn_distance_{};
    const KnnScanSharedData *knn_scan_shared_data_{};
    i64 topk_{};
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `LogicalType`

```

template <LogicalType t,
          template <typename, typename> typename C,
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `larger`

```
        }
        RecoverableError(Status::SyntaxError(fmt::format("Unsupported topk : {}, which is larger than u32::max()", top_k)));
        return ...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)


## M

### `Make`

```

    static IVF_Search_Params Make(const KnnScanFunctionData *knn_scan_function_data);
};
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `MultiVectorInnerTopnIndexType`

```
          bool use_bitmask,
          typename MultiVectorInnerTopnIndexType = void>
class IVF_Search_HandlerT final : public IVF_Search_Handler<Dista...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `MultiVectorResultHandler`

```
                                             HeapResultHandler<CompareMax<DistanceDataType, SegmentOffset>>,
                                         ...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `make_unique`

```
    explicit IVF_Search_Handler(const IVF_Search_Params &ivf_params) : ivf_params_(ivf_params) {
        distance_output_ptr_ = std::make_unique_for_o...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `make_unique_for_overwrite`

```
    explicit IVF_Search_Handler(const IVF_Search_Params &ivf_params) : ivf_params_(ivf_params) {
        distance_output_ptr_ = std::make_unique_for_o...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `max`

```
    BitmaskFilter<SegmentOffset> filter_;
    IVF_Filter(const Bitmask &bitmask, const SegmentOffset max_segment_offset) : filter_(bitmask) {}
    boo...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `max_segment_offset`

```
    BitmaskFilter<SegmentOffset> filter_;
    IVF_Filter(const Bitmask &bitmask, const SegmentOffset max_segment_offset) : filter_(bitmask) {}
    boo...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `move`

```
        const auto result_cnt = EndWithoutSortAndGetResultSize();
        return {result_cnt, std::move(distance_output_ptr_), std::move(segment_offse...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `multivector_result_handler`

```
import :knn_result_handler;
import :multivector_result_handler;
import :infinity_exception;
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)


## N

### `NEED_FLIP`

```
    static_assert(t == LogicalType::kEmbedding || t == LogicalType::kMultiVector);
    static constexpr bool NEED_FLIP = !std::is_same_v<CompareMax<Di...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `nprobe_`

```
    KnnDistanceType knn_distance_type_{KnnDistanceType::kInvalid};
    i32 nprobe_{1};

```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `nullptr`

```
            RecoverableError(Status::SyntaxError(fmt::format("Invalid topk: {}", top_k)));
            return nullptr;
        }
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `numeric_limits`

```
        }
        if (top_k <= std::numeric_limits<u8>::max()) {
            return std::make_unique<IVF_Search_HandlerT<t, C, DistanceDataType, use_b...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `operator`

```
    IVF_Filter(const Bitmask &bitmask, const SegmentOffset max_segment_offset) : filter_(bitmask) {}
    bool operator()(const SegmentOffset segment_o...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `override`

```
          result_handler_(1, this->ivf_params_.topk_, this->distance_output_ptr_.get(), this->segment_offset_output_ptr_.get()) {}
    void Begin() ov...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `placeholders`

```
                                       this->ivf_params_.nprobe_,
                                       std::bind(&IVF_Search_HandlerT::SatisfyFilter...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `protected`

```
class IVF_Search_Handler {
protected:
    IVF_Search_Params ivf_params_;
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `public`

```

public:
    virtual ~IVF_Search_Handler() = default;
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)


## Q

### `query_elem_type_`

```
    const void *query_embedding_{};
    EmbeddingDataType query_elem_type_{EmbeddingDataType::kElemInvalid};
    KnnDistanceType knn_distance_type_{Kn...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `query_embedding_`

```
    i64 topk_{};
    const void *query_embedding_{};
    EmbeddingDataType query_elem_type_{EmbeddingDataType::kElemInvalid};
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)


## R

### `RecoverableError`

```
        if (top_k <= 0) {
            RecoverableError(Status::SyntaxError(fmt::format("Invalid topk: {}", top_k)));
            return nullptr;
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `ResultHandler`

```
    static constexpr bool NEED_FLIP = !std::is_same_v<CompareMax<DistanceDataType, SegmentOffset>, C<DistanceDataType, SegmentOffset>>;
    using Resu...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `result_cnt`

```
    std::tuple<size_t, std::unique_ptr<DistanceDataType[]>, std::unique_ptr<SegmentOffset[]>> EndWithoutSort() {
        const auto result_cnt = EndWi...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `result_handler_`

```
    IVF_Filter<use_bitmask> filter_;
    ResultHandler result_handler_;

```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `return`

```
        const auto result_cnt = EndWithoutSortAndGetResultSize();
        return {result_cnt, std::move(distance_output_ptr_), std::move(segment_offse...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `roaring_bitmap`

```
import :status;
import :roaring_bitmap;
import :knn_filter;
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)


## S

### `SatisfyFilter`

```
                                       this->ivf_params_.nprobe_,
                                       std::bind(&IVF_Search_HandlerT::SatisfyFilter...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `Search`

```

export struct IVF_Search_Params {
    const KnnDistanceBase1 *knn_distance_{};
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `SearchIndex`

```
        const auto *ivf_index_storage = ivf_index_in_chunk->GetIVFIndexStoragePtr();
        ivf_index_storage->SearchIndex(this->ivf_params_.knn_dist...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `SegmentOffset`

```
    std::unique_ptr<DistanceDataType[]> distance_output_ptr_{};
    std::unique_ptr<SegmentOffset[]> segment_offset_output_ptr_{};

```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `Status`

```
        if (top_k <= 0) {
            RecoverableError(Status::SyntaxError(fmt::format("Invalid topk: {}", top_k)));
            return nullptr;
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `SyntaxError`

```
        if (top_k <= 0) {
            RecoverableError(Status::SyntaxError(fmt::format("Invalid topk: {}", top_k)));
            return nullptr;
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `search_top_1`

```
import :ivf_index_storage;
import :search_top_1;
import :search_top_k;
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `search_top_k`

```
import :search_top_1;
import :search_top_k;

```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `segment_offset`

```
    std::unique_ptr<DistanceDataType[]> distance_output_ptr_{};
    std::unique_ptr<SegmentOffset[]> segment_offset_output_ptr_{};

```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `segment_offset_output_ptr_`

```
    std::unique_ptr<DistanceDataType[]> distance_output_ptr_{};
    std::unique_ptr<SegmentOffset[]> segment_offset_output_ptr_{};

```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `size_t`

```
    }
    virtual size_t EndWithoutSortAndGetResultSize() = 0;

```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `static`

```

    static IVF_Search_Params Make(const KnnScanFunctionData *knn_scan_function_data);
};
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `static_assert`

```
class IVF_Search_HandlerT final : public IVF_Search_Handler<DistanceDataType> {
    static_assert(std::is_same_v<DistanceDataType, f32>); // KnnDistan...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `status`

```
import :infinity_exception;
import :status;
import :roaring_bitmap;
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `struct`

```

export struct IVF_Search_Params {
    const KnnDistanceBase1 *knn_distance_{};
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)


## T

### `template`

```

export template <typename DistanceDataType>
class IVF_Search_Handler {
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `than`

```
        }
        RecoverableError(Status::SyntaxError(fmt::format("Unsupported topk : {}, which is larger than u32::max()", top_k)));
        return ...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `top_k`

```
import :search_top_1;
import :search_top_k;

```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `topk`

```
    const KnnScanSharedData *knn_scan_shared_data_{};
    i64 topk_{};
    const void *query_embedding_{};
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `topk_`

```
    const KnnScanSharedData *knn_scan_shared_data_{};
    i64 topk_{};
    const void *query_embedding_{};
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `true`

```
template <>
struct IVF_Filter<true> {
    BitmaskFilter<SegmentOffset> filter_;
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `tuple`

```
    virtual void Search(const IVFIndexInMem *ivf_index_in_mem) = 0;
    std::tuple<size_t, std::unique_ptr<DistanceDataType[]>, std::unique_ptr<Segmen...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `typename`

```

export template <typename DistanceDataType>
class IVF_Search_Handler {
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `Unsupported`

```
        }
        RecoverableError(Status::SyntaxError(fmt::format("Unsupported topk : {}, which is larger than u32::max()", top_k)));
        return ...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `u16`

```
        }
        if (top_k <= std::numeric_limits<u16>::max()) {
            return std::make_unique<IVF_Search_HandlerT<t, C, DistanceDataType, use_...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `u32`

```
        if constexpr (NEED_FLIP) {
            for (u32 i = 0; i < result_cnt; ++i) {
                this->distance_output_ptr_[i] = -(this->distance...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `unique_ptr`

```
    IVF_Search_Params ivf_params_;
    std::unique_ptr<DistanceDataType[]> distance_output_ptr_{};
    std::unique_ptr<SegmentOffset[]> segment_offset...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `use_bitmask`

```

template <bool use_bitmask>
struct IVF_Filter;
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `using`

```
    static constexpr bool NEED_FLIP = !std::is_same_v<CompareMax<DistanceDataType, SegmentOffset>, C<DistanceDataType, SegmentOffset>>;
    using Resu...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `virtual`

```
    }
    virtual size_t EndWithoutSortAndGetResultSize() = 0;

```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `void`

```
    i64 topk_{};
    const void *query_embedding_{};
    EmbeddingDataType query_elem_type_{EmbeddingDataType::kElemInvalid};
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `which`

```
        }
        RecoverableError(Status::SyntaxError(fmt::format("Unsupported topk : {}, which is larger than u32::max()", top_k)));
        return ...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_search_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
