# Keywords Index: result_handler.cppm

**Source:** `src/storage/knn_index/result_handler.cppm`
**Total Keywords:** 200

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `AddResult`

```

    void AddResult(size_t q_id, DistType d, ID i) {
        u32 &size = sizes[q_id];
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `AddResults`

```

    void AddResults(size_t i_start, size_t i_end, size_t j0, size_t j1, const DistType *dis_tab, u32 segment_id, u32 segment_offset_start) {
        ...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `add_row_id`

```
                if (size == top_k) {
                    const auto add_row_id = RowID(segment_id, segment_offset_start + j);
                    if (...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `auto`

```
    }
    auto tmp_d = distance[index];
    auto tmp_i = id[index];
```

[↑ Back to docs](result_handler_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `Begin`

```

    void Begin(size_t i) { sizes[i] = 0; }

```

[↑ Back to docs](result_handler_cppm_docs.md)

### `Bitmask`

```
                    u32 segment_offset_start,
                    Bitmask &bitmask) {
        for (size_t q_id = i_start; q_id < i_end; ++q_id) {
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `bar`

```
        auto &size = sizes[q_id];
        auto &bar = thresholds[q_id];
        if (Compare::Compare(bar, distance)) {
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `begin`

```

    void ReInitialize() { std::fill(sizes.begin(), sizes.end(), 0); }

```

[↑ Back to docs](result_handler_cppm_docs.md)

### `big_prime`

```
    static DistType sample_threshold_median3(const DistType *vals, size_t n, DistType thresh_inf, DistType thresh_sup) {
        size_t big_prime = 67...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `bitmask`

```

    // bitmask is for the segment
    void AddResults(size_t i_start,
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `bool`

```
    using CompareReverse = CompareMax<DistanceType, IDType>;
    static bool Compare(DistanceType a, DistanceType b) { return a < b; }
    static bool...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `break`

```
        if (!Compare::Compare(distance[sub], tmp_d, id[sub], tmp_i)) {
            break;
        }
```

[↑ Back to docs](result_handler_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `Compare`

```
export template <typename DistType, typename ID>
struct CompareMax;

```

[↑ Back to docs](result_handler_cppm_docs.md)

### `CompareMax`

```
export template <typename DistType, typename ID>
struct CompareMax;

```

[↑ Back to docs](result_handler_cppm_docs.md)

### `CompareMin`

```
export template <typename DistType, typename ID>
struct CompareMin {
    using DistanceType = DistType;
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `CompareReverse`

```
    using IDType = ID;
    using CompareReverse = CompareMax<DistanceType, IDType>;
    static bool Compare(DistanceType a, DistanceType b) { return a...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `capacity`

```
    size_t top_k;
    size_t capacity;
    DistType *distance_ptr;
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `class`

```

enum class ResultHandlerType {
    kHeap,
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `compress_array`

```

    static size_t compress_array(DistType *vals, ID *ids, size_t n, DistType thresh, size_t n_eq) {
        size_t wp = 0;
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `const`

```
    static bool Compare(DistanceType a, DistanceType b, IDType i, IDType j) { return (a < b) || ((a == b) && (i > j)); }
    static constexpr Distance...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `constexpr`

```
    static bool Compare(DistanceType a, DistanceType b, IDType i, IDType j) { return (a < b) || ((a == b) && (i > j)); }
    static constexpr Distance...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `count_lt_and_eq`

```

    static void count_lt_and_eq(const DistType *vals, size_t n, DistType thresh, size_t &n_lt, size_t &n_eq) {
        n_lt = n_eq = 0;
```

[↑ Back to docs](result_handler_cppm_docs.md)


## D

### `DistType`

```

export template <typename DistType, typename ID>
struct CompareMax;
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `DistanceType`

```
struct CompareMin {
    using DistanceType = DistType;
    using IDType = ID;
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `default`

```
    explicit ResultHandlerBase(ResultHandlerType type) : type_(type) {}
    ~ResultHandlerBase() = default;
    ResultHandlerType type_{ResultHandlerT...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `dis`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `dis_result`

```
    void End(size_t q_id) {
        auto dis_result = distance_ptr + q_id * top_k;
        auto id_result = id_ptr + q_id * top_k;
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `dis_tab`

```

    void AddResults(size_t i_start, size_t i_end, size_t j0, size_t j1, const DistType *dis_tab, u32 segment_id, u32 segment_offset_start) {
        ...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `dis_tab_i`

```
            auto id = id_ptr + q_id * top_k - 1;
            auto dis_tab_i = dis_tab + (j1 - j0) * (q_id - i_start) - j0;
            for (size_t j =...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `dis_tab_input`

```

    void AddResults(size_t i_start, size_t i_end, size_t j0, size_t j1, const DistType *dis_tab_input, u32 segment_id, u32 segment_offset_start) {
  ...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `distance`

```
template <class Compare>
inline void HeapifyDown(typename Compare::DistanceType *distance, typename Compare::IDType *id, u32 size, u32 index) {
    if...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `distance_ptr`

```
    u32 top_k{};
    DistType *distance_ptr = nullptr;
    ID *id_ptr = nullptr;
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](result_handler_cppm_docs.md)


## E

### `End`

```

    void End(size_t q_id) {
        u32 size = sizes[q_id];
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `EndWithoutSort`

```

    void EndWithoutSort(size_t q_id) {
        if (u32 size = sizes[q_id]; size < top_k) {
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `else`

```
            }
        } else {
            ++size;
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `end`

```

    void Begin(size_t i_start, size_t i_end) {
        for (size_t i = i_start; i < i_end; ++i) {
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `enum`

```

enum class ResultHandlerType {
    kHeap,
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `error`

```
        if (n_eq != 0) {
            UnrecoverableError("compress_array error: n_eq != 0");
        }
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `explicit`

```
public:
    explicit ResultHandlerBase(ResultHandlerType type) : type_(type) {}
    ~ResultHandlerBase() = default;
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `export`

```

export module infinity_core:knn_result_handler;

```

[↑ Back to docs](result_handler_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](result_handler_cppm_docs.md)


## F

### `false`

```
    static constexpr DistanceType InitialValue() { return std::numeric_limits<DistanceType>::lowest(); }
    static constexpr bool IsMax = false;
};
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `fill`

```

    void ReInitialize() { std::fill(sizes.begin(), sizes.end(), 0); }

```

[↑ Back to docs](result_handler_cppm_docs.md)

### `fill_n`

```
        if (size < top_k) {
            std::fill_n(distance + size + 1, top_k - size, Compare::InitialValue());
            for (u32 index = size / 2...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](result_handler_cppm_docs.md)


## G

### `GetDistance0`

```

    [[nodiscard]] DistType GetDistance0(size_t q_id) const { return distance_ptr[q_id * top_k]; }

```

[↑ Back to docs](result_handler_cppm_docs.md)

### `GetSize`

```

    [[nodiscard]] u32 GetSize(size_t q_id) const { return sizes[q_id]; }

```

[↑ Back to docs](result_handler_cppm_docs.md)

### `GetThreshold`

```

    [[nodiscard]] DistType GetThreshold(size_t q_id) const { return thresholds[q_id]; }

```

[↑ Back to docs](result_handler_cppm_docs.md)

### `get`

```
    void AddResult(size_t q_id, DistType distance, ID id) {
        auto q_id_distance = reservoir_distance_ptr.get() + q_id * capacity;
        auto ...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](result_handler_cppm_docs.md)


## H

### `HeapResultHandler`

```
export template <class Compare>
class HeapResultHandler : public ResultHandlerBase {
    using DistType = typename Compare::DistanceType;
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `HeapifyDown`

```
template <class Compare>
inline void HeapifyDown(typename Compare::DistanceType *distance, typename Compare::IDType *id, u32 size, u32 index) {
    if...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](result_handler_cppm_docs.md)


## I

### `ID`

```

export template <typename DistType, typename ID>
struct CompareMax;
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `IDType`

```
    using DistanceType = DistType;
    using IDType = ID;
    using CompareReverse = CompareMax<DistanceType, IDType>;
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `InitialValue`

```
    static bool Compare(DistanceType a, DistanceType b, IDType i, IDType j) { return (a < b) || ((a == b) && (i > j)); }
    static constexpr Distance...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `IsMax`

```
    static constexpr DistanceType InitialValue() { return std::numeric_limits<DistanceType>::lowest(); }
    static constexpr bool IsMax = false;
};
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `IsTrue`

```
                auto segment_offset = segment_offset_start + j;
                if (bitmask.IsTrue(segment_offset)) {
                    auto dis = d...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `i_end`

```

    void Begin(size_t i_start, size_t i_end) {
        for (size_t i = i_start; i < i_end; ++i) {
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `i_start`

```

    void Begin(size_t i_start, size_t i_end) {
        for (size_t i = i_start; i < i_end; ++i) {
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `id_ptr`

```
    DistType *distance_ptr = nullptr;
    ID *id_ptr = nullptr;
    std::vector<u32> sizes;
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `id_result`

```
        auto dis_result = distance_ptr + q_id * top_k;
        auto id_result = id_ptr + q_id * top_k;
        auto q_id_distance = reservoir_distance...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `ids`

```

    static size_t compress_array(DistType *vals, ID *ids, size_t n, DistType thresh, size_t n_eq) {
        size_t wp = 0;
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `idx`

```

    void AddResult(const size_t i, const DistType dis, const ID idx) {
        auto &min_distance = this->distance_ptr[i];
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `import`

```

import :infinity_exception;
import :roaring_bitmap;
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `index`

```
template <class Compare>
inline void HeapifyDown(typename Compare::DistanceType *distance, typename Compare::IDType *id, u32 size, u32 index) {
    if...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `infinity`

```

export module infinity_core:knn_result_handler;

```

[↑ Back to docs](result_handler_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:knn_result_handler;

```

[↑ Back to docs](result_handler_cppm_docs.md)

### `infinity_exception`

```

import :infinity_exception;
import :roaring_bitmap;
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `inline`

```
template <class Compare>
inline void HeapifyDown(typename Compare::DistanceType *distance, typename Compare::IDType *id, u32 size, u32 index) {
    if...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `int`

```

import internal_types;

```

[↑ Back to docs](result_handler_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](result_handler_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `knn_result_handler`

```

export module infinity_core:knn_result_handler;

```

[↑ Back to docs](result_handler_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](result_handler_cppm_docs.md)

### `lowest`

```
    static bool Compare(DistanceType a, DistanceType b, IDType i, IDType j) { return (a < b) || ((a == b) && (i > j)); }
    static constexpr Distance...
```

[↑ Back to docs](result_handler_cppm_docs.md)


## M

### `make_unique_for_overwrite`

```
        }
        reservoir_distance_ptr = std::make_unique_for_overwrite<DistType[]>(n_queries * capacity);
        reservoir_id_ptr = std::make_uniq...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `max`

```
    static bool Compare(DistanceType a, DistanceType b, IDType i, IDType j) { return (a > b) || ((a == b) && (i > j)); }
    static constexpr Distance...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `median3`

```

    static DistType median3(DistType a, DistType b, DistType c) {
        if (a > b) {
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `memcpy`

```
        auto result_size = std::min(size, top_k);
        memcpy(dis_result, q_id_distance, result_size * sizeof(DistType));
        memcpy(id_result,...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `min`

```
    void AddResult(const size_t i, const DistType dis, const ID idx) {
        auto &min_distance = this->distance_ptr[i];
        auto &min_index = t...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `min_distance`

```
    void AddResult(const size_t i, const DistType dis, const ID idx) {
        auto &min_distance = this->distance_ptr[i];
        auto &min_index = t...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `min_index`

```
        auto &min_distance = this->distance_ptr[i];
        auto &min_index = this->id_ptr[i];
        if (Compare::Compare(min_distance, dis)) {
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `module`

```

export module infinity_core:knn_result_handler;

```

[↑ Back to docs](result_handler_cppm_docs.md)


## N

### `n_eq`

```

    static void count_lt_and_eq(const DistType *vals, size_t n, DistType thresh, size_t &n_lt, size_t &n_eq) {
        n_lt = n_eq = 0;
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `n_eq_extra`

```
        }
        size_t n_eq_extra = q - n_lt;
        auto wp = compress_array(vals, ids, n, thresh, n_eq_extra);
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `n_lt`

```

    static void count_lt_and_eq(const DistType *vals, size_t n, DistType thresh, size_t &n_lt, size_t &n_eq) {
        n_lt = n_eq = 0;
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `n_queries`

```
    using ID = typename Compare::IDType;
    size_t n_queries{};
    u32 top_k{};
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](result_handler_cppm_docs.md)

### `new_thresh`

```
            }
            DistType new_thresh = sample_threshold_median3(vals, n, thresh_inf, thresh_sup);
            if (new_thresh == thresh_inf) {
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] DistType GetDistance0(size_t q_id) const { return distance_ptr[q_id * top_k]; }

```

[↑ Back to docs](result_handler_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `nullptr`

```
    u32 top_k{};
    DistType *distance_ptr = nullptr;
    ID *id_ptr = nullptr;
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `numeric_limits`

```
    static bool Compare(DistanceType a, DistanceType b, IDType i, IDType j) { return (a < b) || ((a == b) && (i > j)); }
    static constexpr Distance...
```

[↑ Back to docs](result_handler_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](result_handler_cppm_docs.md)


## P

### `partition_median3`

```

    static DistType partition_median3(DistType *vals, ID *ids, size_t n, size_t q_min, size_t q_max, size_t &q_out) {
        if (n < 3) {
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `public`

```
class ResultHandlerBase {
public:
    explicit ResultHandlerBase(ResultHandlerType type) : type_(type) {}
```

[↑ Back to docs](result_handler_cppm_docs.md)


## Q

### `q_id`

```

    [[nodiscard]] DistType GetDistance0(size_t q_id) const { return distance_ptr[q_id * top_k]; }

```

[↑ Back to docs](result_handler_cppm_docs.md)

### `q_id_distance`

```
    void AddResult(size_t q_id, DistType distance, ID id) {
        auto q_id_distance = reservoir_distance_ptr.get() + q_id * capacity;
        auto ...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `q_id_id`

```
        auto q_id_distance = reservoir_distance_ptr.get() + q_id * capacity;
        auto q_id_id = reservoir_id_ptr.get() + q_id * capacity;
        ...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `q_max`

```

    static DistType partition_median3(DistType *vals, ID *ids, size_t n, size_t q_min, size_t q_max, size_t &q_out) {
        if (n < 3) {
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `q_min`

```

    static DistType partition_median3(DistType *vals, ID *ids, size_t n, size_t q_min, size_t q_max, size_t &q_out) {
        if (n < 3) {
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `q_out`

```

    static DistType partition_median3(DistType *vals, ID *ids, size_t n, size_t q_min, size_t q_max, size_t &q_out) {
        if (n < 3) {
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `query_idx`

```

    void End(size_t query_idx) {}

```

[↑ Back to docs](result_handler_cppm_docs.md)


## R

### `ReInitialize`

```

    void Begin() { ReInitialize(); }

```

[↑ Back to docs](result_handler_cppm_docs.md)

### `ReservoirResultHandler`

```
export template <class Compare>
class ReservoirResultHandler : public ResultHandlerBase {
    using DistType = typename Compare::DistanceType;
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `ResultHandlerBase`

```

class ResultHandlerBase {
public:
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `ResultHandlerType`

```

enum class ResultHandlerType {
    kHeap,
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `RowID`

```
                if (size == top_k) {
                    const auto add_row_id = RowID(segment_id, segment_offset_start + j);
                    if (...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `reservoir_distance_ptr`

```
    std::vector<DistType> thresholds;
    std::unique_ptr<DistType[]> reservoir_distance_ptr;
    std::unique_ptr<ID[]> reservoir_id_ptr;
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `reservoir_id_ptr`

```
    std::unique_ptr<DistType[]> reservoir_distance_ptr;
    std::unique_ptr<ID[]> reservoir_id_ptr;

```

[↑ Back to docs](result_handler_cppm_docs.md)

### `result_size`

```
        auto size = sizes[q_id];
        auto result_size = std::min(size, top_k);
        memcpy(dis_result, q_id_distance, result_size * sizeof(Dist...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `return`

```
    using CompareReverse = CompareMax<DistanceType, IDType>;
    static bool Compare(DistanceType a, DistanceType b) { return a < b; }
    static bool...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `roaring_bitmap`

```
import :infinity_exception;
import :roaring_bitmap;

```

[↑ Back to docs](result_handler_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `SingleBestResultHandler`

```
export template <class Compare>
class SingleBestResultHandler : public ResultHandlerBase {
    using DistType = typename Compare::DistanceType;
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `sample_threshold_median3`

```

    static DistType sample_threshold_median3(const DistType *vals, size_t n, DistType thresh_inf, DistType thresh_sup) {
        size_t big_prime = 6...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `segment`

```

    void AddResults(size_t i_start, size_t i_end, size_t j0, size_t j1, const DistType *dis_tab, u32 segment_id, u32 segment_offset_start) {
        ...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `segment_id`

```

    void AddResults(size_t i_start, size_t i_end, size_t j0, size_t j1, const DistType *dis_tab, u32 segment_id, u32 segment_offset_start) {
        ...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `segment_offset`

```

    void AddResults(size_t i_start, size_t i_end, size_t j0, size_t j1, const DistType *dis_tab, u32 segment_id, u32 segment_offset_start) {
        ...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `segment_offset_start`

```

    void AddResults(size_t i_start, size_t i_end, size_t j0, size_t j1, const DistType *dis_tab, u32 segment_id, u32 segment_offset_start) {
        ...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `size`

```
template <class Compare>
inline void HeapifyDown(typename Compare::DistanceType *distance, typename Compare::IDType *id, u32 size, u32 index) {
    if...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `size_t`

```
    using ID = typename Compare::IDType;
    size_t n_queries{};
    u32 top_k{};
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `sizeof`

```
        auto result_size = std::min(size, top_k);
        memcpy(dis_result, q_id_distance, result_size * sizeof(DistType));
        memcpy(id_result,...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `sizes`

```
    ID *id_ptr = nullptr;
    std::vector<u32> sizes;

```

[↑ Back to docs](result_handler_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `static`

```
    using CompareReverse = CompareMax<DistanceType, IDType>;
    static bool Compare(DistanceType a, DistanceType b) { return a < b; }
    static bool...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `std`

```
    static bool Compare(DistanceType a, DistanceType b, IDType i, IDType j) { return (a < b) || ((a == b) && (i > j)); }
    static constexpr Distance...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `struct`

```
export template <typename DistType, typename ID>
struct CompareMax;

```

[↑ Back to docs](result_handler_cppm_docs.md)

### `sub`

```
    auto tmp_i = id[index];
    for (u32 sub; (sub = (index << 1)) <= size; index = sub) {
        if (sub + 1 <= size && Compare::Compare(distance[su...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `swap`

```
        while (size > 1) {
            std::swap(distance[size], distance[1]);
            std::swap(id[size], id[1]);
```

[↑ Back to docs](result_handler_cppm_docs.md)


## T

### `template`

```

export template <typename DistType, typename ID>
struct CompareMax;
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `thresh`

```
    std::vector<size_t> sizes;
    std::vector<DistType> thresholds;
    std::unique_ptr<DistType[]> reservoir_distance_ptr;
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `thresh_inf`

```

    static DistType sample_threshold_median3(const DistType *vals, size_t n, DistType thresh_inf, DistType thresh_sup) {
        size_t big_prime = 6...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `thresh_sup`

```

    static DistType sample_threshold_median3(const DistType *vals, size_t n, DistType thresh_inf, DistType thresh_sup) {
        size_t big_prime = 6...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `thresholds`

```
    std::vector<size_t> sizes;
    std::vector<DistType> thresholds;
    std::unique_ptr<DistType[]> reservoir_distance_ptr;
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `tmp_d`

```
    }
    auto tmp_d = distance[index];
    auto tmp_i = id[index];
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `tmp_i`

```
    auto tmp_d = distance[index];
    auto tmp_i = id[index];
    for (u32 sub; (sub = (index << 1)) <= size; index = sub) {
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `tmp_min_distance`

```
            auto &min_index = this->id_ptr[i];
            auto tmp_min_distance = min_distance;
            auto tmp_min_j = std::numeric_limits<size...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `tmp_min_j`

```
            auto tmp_min_distance = min_distance;
            auto tmp_min_j = std::numeric_limits<size_t>::max();
            for (u32 j = j0; j < j1...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `top_k`

```
    size_t n_queries{};
    u32 top_k{};
    DistType *distance_ptr = nullptr;
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `true`

```
    static constexpr DistanceType InitialValue() { return std::numeric_limits<DistanceType>::max(); }
    static constexpr bool IsMax = true;
};
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `type`

```

import internal_types;

```

[↑ Back to docs](result_handler_cppm_docs.md)

### `type_`

```
public:
    explicit ResultHandlerBase(ResultHandlerType type) : type_(type) {}
    ~ResultHandlerBase() = default;
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `typename`

```

export template <typename DistType, typename ID>
struct CompareMax;
```

[↑ Back to docs](result_handler_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `UnrecoverableError`

```
        if (n_eq != 0) {
            UnrecoverableError("compress_array error: n_eq != 0");
        }
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `u32`

```
template <class Compare>
inline void HeapifyDown(typename Compare::DistanceType *distance, typename Compare::IDType *id, u32 size, u32 index) {
    if...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `u64`

```
    void End(size_t i_start, size_t i_end) {
        for (u64 q_id = i_start; q_id < i_end; ++q_id) {
            End(q_id);
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `unique_ptr`

```
    std::vector<DistType> thresholds;
    std::unique_ptr<DistType[]> reservoir_distance_ptr;
    std::unique_ptr<ID[]> reservoir_id_ptr;
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `using`

```
struct CompareMin {
    using DistanceType = DistType;
    using IDType = ID;
```

[↑ Back to docs](result_handler_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `val3`

```
        size_t big_prime = 6700417;
        DistType val3[3];
        int vi = 0;
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `vals`

```

    static void count_lt_and_eq(const DistType *vals, size_t n, DistType thresh, size_t &n_lt, size_t &n_eq) {
        n_lt = n_eq = 0;
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `vector`

```
    ID *id_ptr = nullptr;
    std::vector<u32> sizes;

```

[↑ Back to docs](result_handler_cppm_docs.md)

### `void`

```
template <class Compare>
inline void HeapifyDown(typename Compare::DistanceType *distance, typename Compare::IDType *id, u32 size, u32 index) {
    if...
```

[↑ Back to docs](result_handler_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `while`

```
        }
        while (size > 1) {
            std::swap(distance[size], distance[1]);
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](result_handler_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](result_handler_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](result_handler_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
