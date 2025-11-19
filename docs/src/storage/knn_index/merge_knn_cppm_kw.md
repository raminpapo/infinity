# Keywords Index: merge_knn.cppm

**Source:** `src/storage/knn_index/merge_knn.cppm`
**Total Keywords:** 190

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `AddResult`

```
    virtual u32 GetSize(size_t q_id) const = 0;
    virtual void AddResult(size_t q_id, DistType d, RowID i) = 0;
    virtual ~MergeKnnResultHandler()...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `auto`

```
        for (u16 j = 0; j < row_cnt; ++j, y_j += dim) {
            auto dist = dist_f(x_i, y_j, dim);
            result_handler_->AddResult(i, dist,...
```

[↑ Back to docs](merge_knn_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `Begin`

```
public:
    virtual void Begin() = 0;
    virtual void End() = 0;
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `Bitmask`

```
                u16 block_id,
                const Bitmask &bitmask);

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `begin`

```
    i64 total_count_{};
    bool begin_{false};
    u64 query_count_{};
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `begin_`

```
    i64 total_count_{};
    bool begin_{false};
    u64 query_count_{};
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `bitmask`

```
                u16 block_id,
                const Bitmask &bitmask);

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `block_id`

```
public:
    void Search(const QueryElemType *query, const QueryElemType *data, u32 dim, DistFunc dist_f, u16 row_cnt, u32 segment_id, u16 block_id);

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `bool`

```

template <bool use_threshold>
struct KnnThresholdT {};
```

[↑ Back to docs](merge_knn_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `Compare`

```
        if constexpr (use_threshold) {
            if (C<DistType, RowID>::Compare(d, this->knn_threshold_)) {
                return;
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `class`

```

export class KnnScanSharedData;

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `const`

```
    virtual void EndWithoutSort() = 0;
    virtual u32 GetSize(size_t q_id) const = 0;
    virtual void AddResult(size_t q_id, DistType d, RowID i) = ...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `constexpr`

```
    void AddResult(size_t q_id, DistType d, RowID i) override {
        if constexpr (use_threshold) {
            if (C<DistType, RowID>::Compare(d, ...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `count`

```
public:
    explicit MergeKnn(const u64 query_count, const u64 topk, const std::optional<f32> knn_threshold)
        : total_count_(0), query_count_(q...
```

[↑ Back to docs](merge_knn_cppm_docs.md)


## D

### `DEFAULT_BLOCK_CAPACITY`

```
    this->total_count_ += row_cnt;
    u32 segment_offset_start = block_id * DEFAULT_BLOCK_CAPACITY;
    for (u64 i = 0; i < this->query_count_; ++i) ...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `DistFunc`

```
class MergeKnn final : public MergeKnnBase {
    using DistFunc = DistType (*)(const QueryElemType *, const QueryElemType *, size_t);

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `DistType`

```

export template <typename DistType>
class MergeKnnResultHandler {
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `data`

```
public:
    static std::unique_ptr<MergeKnnBase> Make(KnnScanSharedData *knn_scan_shared_data);

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `default`

```
import :roaring_bitmap;
import :default_values;

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `default_values`

```
import :roaring_bitmap;
import :default_values;

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `dim`

```
public:
    void Search(const QueryElemType *query, const QueryElemType *data, u32 dim, DistFunc dist_f, u16 row_cnt, u32 segment_id, u16 block_id);

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `dist`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `dist_f`

```
public:
    void Search(const QueryElemType *query, const QueryElemType *data, u32 dim, DistFunc dist_f, u16 row_cnt, u32 segment_id, u16 block_id);

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `distance`

```
public:
    MergeKnnResultHandlerT(size_t n_queries, size_t top_k, DistType *distance, RowID *id)
        requires(!use_threshold)
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `distance_array_`

```
        : total_count_(0), query_count_(query_count), topk_(topk), idx_array_(std::make_unique_for_overwrite<RowID[]>(topk * query_count)),
          ...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](merge_knn_cppm_docs.md)


## E

### `End`

```
    virtual void Begin() = 0;
    virtual void End() = 0;
    virtual void EndWithoutSort() = 0;
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `EndWithoutSort`

```
    virtual void End() = 0;
    virtual void EndWithoutSort() = 0;
    virtual u32 GetSize(size_t q_id) const = 0;
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `end`

```
    unique_ids_vec.reserve(unique_ids.size());
    unique_ids_vec.insert(unique_ids_vec.end(), unique_ids.begin(), unique_ids.end());
    return uniqu...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `exceeds`

```
    if (idx >= this->query_count_) {
        UnrecoverableError("Query index exceeds the limit");
    }
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `explicit`

```
public:
    explicit MergeKnn(const u64 query_count, const u64 topk, const std::optional<f32> knn_threshold)
        : total_count_(0), query_count_(q...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `export`

```

export module infinity_core:merge_knn;

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](merge_knn_cppm_docs.md)


## F

### `f32`

```
struct KnnThresholdT<true> {
    f32 knn_threshold_ = {};
};
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `false`

```
    }
    return std::make_unique<MergeKnnResultHandlerT<ResultHandler, C, DistType, false>>(n_queries, top_k, distance, id);
}
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `final`

```
template <template <typename> typename ResultHandler, template <typename, typename> typename C, typename DistType, bool use_threshold>
class MergeKnnR...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](merge_knn_cppm_docs.md)


## G

### `GetDistances`

```

    DistType *GetDistances() const;

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `GetDistancesByIdx`

```

    DistType *GetDistancesByIdx(u64 idx) const;

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `GetIDs`

```

    RowID *GetIDs() const;

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `GetIDsByIdx`

```

    RowID *GetIDsByIdx(u64 idx) const;

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `GetKnnThreshold`

```

export std::optional<f32> GetKnnThreshold(const std::vector<InitParameter> &opt_params);

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `GetMergeKnnResultHandler`

```
std::unique_ptr<MergeKnnResultHandler<DistType>>
GetMergeKnnResultHandler(const size_t n_queries, const size_t top_k, DistType *distance, RowID *id, c...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `GetSize`

```
    virtual void EndWithoutSort() = 0;
    virtual u32 GetSize(size_t q_id) const = 0;
    virtual void AddResult(size_t q_id, DistType d, RowID i) = ...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `GetUniqueIDs`

```

    std::vector<RowID> GetUniqueIDs() const;

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `get`

```
                                                                                   topk,
                                                             ...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](merge_knn_cppm_docs.md)


## H

### `HeapResultHandler`

```
          distance_array_(std::make_unique_for_overwrite<DistType[]>(topk * query_count)) {
        result_handler_ = GetMergeKnnResultHandler<HeapRes...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `has_value`

```
GetMergeKnnResultHandler(const size_t n_queries, const size_t top_k, DistType *distance, RowID *id, const std::optional<f32> threshold) {
    if (thre...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](merge_knn_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `InitParameter`

```

export std::optional<f32> GetKnnThreshold(const std::vector<InitParameter> &opt_params);

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `IsAllTrue`

```
                                                  const Bitmask &bitmask) {
    if (bitmask.IsAllTrue()) {
        Search(query, data, dim, dist_f, ro...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `IsTrue`

```
        for (u16 j = 0; j < row_cnt; ++j, y_j += dim) {
            if (bitmask.IsTrue(j)) {
                if (i == 0) {
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `i64`

```

    i64 total_input_count() const { return total_count_; }

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `idx`

```
    explicit MergeKnn(const u64 query_count, const u64 topk, const std::optional<f32> knn_threshold)
        : total_count_(0), query_count_(query_cou...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `idx_array`

```
    explicit MergeKnn(const u64 query_count, const u64 topk, const std::optional<f32> knn_threshold)
        : total_count_(0), query_count_(query_cou...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `idx_array_`

```
    explicit MergeKnn(const u64 query_count, const u64 topk, const std::optional<f32> knn_threshold)
        : total_count_(0), query_count_(query_cou...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `import`

```

import :knn_result_handler;
import :infinity_exception;
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `index`

```
    if (idx >= this->query_count_) {
        UnrecoverableError("Query index exceeds the limit");
    }
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `infinity`

```

export module infinity_core:merge_knn;

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:merge_knn;

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `infinity_exception`

```
import :knn_result_handler;
import :infinity_exception;
import :roaring_bitmap;
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `insert`

```
        for (u16 j = 0; j < result_handler_->GetSize(i); ++j) {
            unique_ids.insert(idx_array[j]);
        }
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `internal_types`

```

import internal_types;
import statement_common;
```

[↑ Back to docs](merge_knn_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `KnnScanSharedData`

```

export class KnnScanSharedData;

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `KnnThresholdT`

```
template <bool use_threshold>
struct KnnThresholdT {};

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `knn_result_handler`

```

import :knn_result_handler;
import :infinity_exception;
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `knn_scan_shared_data`

```
public:
    static std::unique_ptr<MergeKnnBase> Make(KnnScanSharedData *knn_scan_shared_data);

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `knn_threshold`

```
struct KnnThresholdT<true> {
    f32 knn_threshold_ = {};
};
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `knn_threshold_`

```
struct KnnThresholdT<true> {
    f32 knn_threshold_ = {};
};
```

[↑ Back to docs](merge_knn_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](merge_knn_cppm_docs.md)


## M

### `Make`

```
public:
    static std::unique_ptr<MergeKnnBase> Make(KnnScanSharedData *knn_scan_shared_data);

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `MergeKnn`

```

export class MergeKnnBase {
public:
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `MergeKnnBase`

```

export class MergeKnnBase {
public:
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `MergeKnnResultHandler`

```
export template <typename DistType>
class MergeKnnResultHandler {
public:
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `MergeKnnResultHandlerT`

```
template <template <typename> typename ResultHandler, template <typename, typename> typename C, typename DistType, bool use_threshold>
class MergeKnnR...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `make_unique`

```
    if (threshold.has_value()) {
        return std::make_unique<MergeKnnResultHandlerT<ResultHandler, C, DistType, true>>(n_queries, top_k, distance,...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `make_unique_for_overwrite`

```
    explicit MergeKnn(const u64 query_count, const u64 topk, const std::optional<f32> knn_threshold)
        : total_count_(0), query_count_(query_cou...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `merge_knn`

```

export module infinity_core:merge_knn;

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `min`

```
    }
    result_size_ = std::min<u32>(topk_, result_handler_->GetSize(0));
    result_handler_->End();
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `module`

```

export module infinity_core:merge_knn;

```

[↑ Back to docs](merge_knn_cppm_docs.md)


## N

### `n_queries`

```
public:
    MergeKnnResultHandlerT(size_t n_queries, size_t top_k, DistType *distance, RowID *id)
        requires(!use_threshold)
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](merge_knn_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `opt_params`

```

export std::optional<f32> GetKnnThreshold(const std::vector<InitParameter> &opt_params);

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `optional`

```
std::unique_ptr<MergeKnnResultHandler<DistType>>
GetMergeKnnResultHandler(const size_t n_queries, const size_t top_k, DistType *distance, RowID *id, c...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `override`

```
        : RH(n_queries, top_k, distance, id), KnnThresholdT<use_threshold>(threshold) {}
    void Begin() override { RH::Begin(); }
    void End() ove...
```

[↑ Back to docs](merge_knn_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `private`

```

private:
    i64 total_count_{};
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `public`

```
export class MergeKnnBase {
public:
    static std::unique_ptr<MergeKnnBase> Make(KnnScanSharedData *knn_scan_shared_data);
```

[↑ Back to docs](merge_knn_cppm_docs.md)


## Q

### `Query`

```

export template <typename QueryElemType, template <typename, typename> typename C, typename DistType>
class MergeKnn final : public MergeKnnBase {
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `QueryElemType`

```

export template <typename QueryElemType, template <typename, typename> typename C, typename DistType>
class MergeKnn final : public MergeKnnBase {
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `q_id`

```
    virtual void EndWithoutSort() = 0;
    virtual u32 GetSize(size_t q_id) const = 0;
    virtual void AddResult(size_t q_id, DistType d, RowID i) = ...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `query`

```
public:
    explicit MergeKnn(const u64 query_count, const u64 topk, const std::optional<f32> knn_threshold)
        : total_count_(0), query_count_(q...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `query_count`

```
public:
    explicit MergeKnn(const u64 query_count, const u64 topk, const std::optional<f32> knn_threshold)
        : total_count_(0), query_count_(q...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `query_count_`

```
    explicit MergeKnn(const u64 query_count, const u64 topk, const std::optional<f32> knn_threshold)
        : total_count_(0), query_count_(query_cou...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `query_id`

```

    void Search(size_t query_id, const DistType *dist, const RowID *row_ids, u16 count);

```

[↑ Back to docs](merge_knn_cppm_docs.md)


## R

### `ResultHandler`

```
export template <typename DistType>
class MergeKnnResultHandler {
public:
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `RowID`

```
    virtual u32 GetSize(size_t q_id) const = 0;
    virtual void AddResult(size_t q_id, DistType d, RowID i) = 0;
    virtual ~MergeKnnResultHandler()...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `requires`

```
    MergeKnnResultHandlerT(size_t n_queries, size_t top_k, DistType *distance, RowID *id)
        requires(!use_threshold)
        : RH(n_queries, top...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `result_handler_`

```
          distance_array_(std::make_unique_for_overwrite<DistType[]>(topk * query_count)) {
        result_handler_ = GetMergeKnnResultHandler<HeapRes...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `result_size_`

```
    std::unique_ptr<DistType[]> distance_array_{};
    std::optional<u32> result_size_;

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `return`

```
    void EndWithoutSort() override { RH::EndWithoutSort(); }
    u32 GetSize(size_t q_id) const override { return RH::GetSize(q_id); }
    void AddRes...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `roaring_bitmap`

```
import :infinity_exception;
import :roaring_bitmap;
import :default_values;
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `row_cnt`

```
public:
    void Search(const QueryElemType *query, const QueryElemType *data, u32 dim, DistFunc dist_f, u16 row_cnt, u32 segment_id, u16 block_id);

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `row_ids`

```

    void Search(const DistType *dist, const RowID *row_ids, u16 count);

```

[↑ Back to docs](merge_knn_cppm_docs.md)


## S

### `Search`

```
public:
    void Search(const QueryElemType *query, const QueryElemType *data, u32 dim, DistFunc dist_f, u16 row_cnt, u32 segment_id, u16 block_id);

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `segment_id`

```
public:
    void Search(const QueryElemType *query, const QueryElemType *data, u32 dim, DistFunc dist_f, u16 row_cnt, u32 segment_id, u16 block_id);

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `segment_offset`

```

    void Search(const QueryElemType *query, const QueryElemType *data, u32 dim, DistFunc dist_f, u32 segment_id, u32 segment_offset);

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `segment_offset_start`

```
    this->total_count_ += row_cnt;
    u32 segment_offset_start = block_id * DEFAULT_BLOCK_CAPACITY;
    for (u64 i = 0; i < this->query_count_; ++i) ...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `set`

```

    void Search(const QueryElemType *query, const QueryElemType *data, u32 dim, DistFunc dist_f, u32 segment_id, u32 segment_offset);

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `size`

```
    virtual void EndWithoutSort() = 0;
    virtual u32 GetSize(size_t q_id) const = 0;
    virtual void AddResult(size_t q_id, DistType d, RowID i) = ...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `size_t`

```
    virtual void EndWithoutSort() = 0;
    virtual u32 GetSize(size_t q_id) const = 0;
    virtual void AddResult(size_t q_id, DistType d, RowID i) = ...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `statement_common`

```
import internal_types;
import statement_common;

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `static`

```
public:
    static std::unique_ptr<MergeKnnBase> Make(KnnScanSharedData *knn_scan_shared_data);

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `std`

```
public:
    static std::unique_ptr<MergeKnnBase> Make(KnnScanSharedData *knn_scan_shared_data);

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `struct`

```
template <bool use_threshold>
struct KnnThresholdT {};

```

[↑ Back to docs](merge_knn_cppm_docs.md)


## T

### `template`

```

export template <typename DistType>
class MergeKnnResultHandler {
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `threshold`

```

template <bool use_threshold>
struct KnnThresholdT {};
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `top_k`

```
public:
    MergeKnnResultHandlerT(size_t n_queries, size_t top_k, DistType *distance, RowID *id)
        requires(!use_threshold)
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `topk`

```
public:
    explicit MergeKnn(const u64 query_count, const u64 topk, const std::optional<f32> knn_threshold)
        : total_count_(0), query_count_(q...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `topk_`

```
    explicit MergeKnn(const u64 query_count, const u64 topk, const std::optional<f32> knn_threshold)
        : total_count_(0), query_count_(query_cou...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `total_count_`

```
    explicit MergeKnn(const u64 query_count, const u64 topk, const std::optional<f32> knn_threshold)
        : total_count_(0), query_count_(query_cou...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `total_input_count`

```

    i64 total_input_count() const { return total_count_; }

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `true`

```
template <>
struct KnnThresholdT<true> {
    f32 knn_threshold_ = {};
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `typename`

```

export template <typename DistType>
class MergeKnnResultHandler {
```

[↑ Back to docs](merge_knn_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `UnrecoverableError`

```
    if (idx >= this->query_count_) {
        UnrecoverableError("Query index exceeds the limit");
    }
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `u16`

```
public:
    void Search(const QueryElemType *query, const QueryElemType *data, u32 dim, DistFunc dist_f, u16 row_cnt, u32 segment_id, u16 block_id);

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `u32`

```
    virtual void EndWithoutSort() = 0;
    virtual u32 GetSize(size_t q_id) const = 0;
    virtual void AddResult(size_t q_id, DistType d, RowID i) = ...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `u64`

```
public:
    explicit MergeKnn(const u64 query_count, const u64 topk, const std::optional<f32> knn_threshold)
        : total_count_(0), query_count_(q...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `unique_ids`

```
std::vector<RowID> MergeKnn<QueryElemType, C, DistType>::GetUniqueIDs() const {
    std::set<RowID> unique_ids;
    std::vector<RowID> unique_ids_vec;
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `unique_ids_vec`

```
    std::set<RowID> unique_ids;
    std::vector<RowID> unique_ids_vec;
    for (u64 i = 0; i < this->query_count_; ++i) {
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `unique_ptr`

```
public:
    static std::unique_ptr<MergeKnnBase> Make(KnnScanSharedData *knn_scan_shared_data);

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `use_threshold`

```

template <bool use_threshold>
struct KnnThresholdT {};
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `using`

```
class MergeKnnResultHandlerT final : public MergeKnnResultHandler<DistType>, ResultHandler<C<DistType, RowID>>, KnnThresholdT<use_threshold> {
    usi...
```

[↑ Back to docs](merge_knn_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `value`

```
import :roaring_bitmap;
import :default_values;

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `vector`

```

export std::optional<f32> GetKnnThreshold(const std::vector<InitParameter> &opt_params);

```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `virtual`

```

    virtual ~MergeKnnBase() = default;
};
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `void`

```
public:
    virtual void Begin() = 0;
    virtual void End() = 0;
```

[↑ Back to docs](merge_knn_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](merge_knn_cppm_docs.md)


## X

### `x_i`

```
    for (u64 i = 0; i < this->query_count_; ++i) {
        const QueryElemType *x_i = query + i * dim;
        const QueryElemType *y_j = data;
```

[↑ Back to docs](merge_knn_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `y_j`

```
        const QueryElemType *x_i = query + i * dim;
        const QueryElemType *y_j = data;
        for (u16 j = 0; j < row_cnt; ++j, y_j += dim) {
```

[↑ Back to docs](merge_knn_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](merge_knn_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
