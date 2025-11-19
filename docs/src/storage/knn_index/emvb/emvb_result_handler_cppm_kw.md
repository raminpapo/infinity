# Keywords Index: emvb_result_handler.cppm

**Source:** `src/storage/knn_index/emvb/emvb_result_handler.cppm`
**Total Keywords:** 157

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `Add`

```

    void Add(DistType distance, auto &&id) {
        auto q_id_distance = reservoir_distance_ptr_.get();
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `auto`

```
    }
    auto tmp_d = distance[index];
    auto tmp_i = std::move(id[index]);
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `bool`

```
    using IDType = ID;
    inline static bool Compare(DistanceType a, DistanceType b) { return a < b; }
    static constexpr DistanceType InitialValue...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `break`

```
        if (!Compare::Compare(distance[sub], tmp_d)) {
            break;
        }
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `Compare`

```
template <typename DistType, typename ID>
struct EMVBCompareMin {
    using DistanceType = DistType;
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `CompareReverse`

```
    static constexpr DistanceType InitialValue() { return std::numeric_limits<DistanceType>::lowest(); }
    struct CompareReverse {
        static co...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `capacity_`

```
    u32 top_k_;
    u32 capacity_;
    u32 size_;
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `class`

```

template <class Compare>
class EMVBReservoirResultHandlerT {
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `compress_array`

```
template <typename Compare, typename DistType, typename ID>
inline u32 compress_array(DistType *vals, ID *ids, const u32 n, DistType thresh, u32 n_eq)...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `const`

```
    inline static bool Compare(DistanceType a, DistanceType b) { return a < b; }
    static constexpr DistanceType InitialValue() { return std::numeri...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `constexpr`

```
    inline static bool Compare(DistanceType a, DistanceType b) { return a < b; }
    static constexpr DistanceType InitialValue() { return std::numeri...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `count_lt_and_eq`

```
template <typename Compare, typename DistType>
inline void count_lt_and_eq(const DistType *vals, const u32 n, DistType thresh, u32 &n_lt, u32 &n_eq) {...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)


## D

### `DistType`

```
// EMVB only use min heap
template <typename DistType, typename ID>
struct EMVBCompareMin {
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `DistanceType`

```
struct EMVBCompareMin {
    using DistanceType = DistType;
    using IDType = ID;
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `dis_result`

```
            const auto id_ptr = reservoir_id_ptr_.get();
            const auto dis_result = distance_ptr - 1;
            const auto id_result = id_p...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `distance`

```
template <typename Compare>
inline void EMVBHeapifyDown(typename Compare::DistanceType *distance, typename Compare::IDType *id, const u32 size, u32 in...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `distance_ptr`

```
    DistType threshold_;
    std::unique_ptr<DistType[]> reservoir_distance_ptr_;
    std::unique_ptr<ID[]> reservoir_id_ptr_;
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)


## E

### `EMVB`

```

// EMVB needs move-only ID support
// EMVB only use min heap
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `EMVBCompareMin`

```
template <typename DistType, typename ID>
struct EMVBCompareMin {
    using DistanceType = DistType;
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `EMVBHeapifyDown`

```
template <typename Compare>
inline void EMVBHeapifyDown(typename Compare::DistanceType *distance, typename Compare::IDType *id, const u32 size, u32 in...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `EMVBReservoirResultHandler`

```
template <class Compare>
class EMVBReservoirResultHandlerT {
    using DistType = typename Compare::DistanceType;
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `EMVBReservoirResultHandlerT`

```
template <class Compare>
class EMVBReservoirResultHandlerT {
    using DistType = typename Compare::DistanceType;
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `EndSort`

```

    void EndSort() {
        EndWithoutSort();
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `EndWithoutSort`

```

    void EndWithoutSort() {
        if (size_ > top_k_) {
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `else`

```
            n_lt++;
        } else if (v == thresh) {
            n_eq++;
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `emvb_result_handler`

```

export module infinity_core:emvb_result_handler;

```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `error`

```
    if (n_eq != 0) {
        UnrecoverableError("compress_array error: n_eq != 0");
    }
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `explicit`

```
public:
    explicit EMVBReservoirResultHandlerT(const u32 top_k) : top_k_{top_k}, capacity_{2 * top_k}, size_{0}, threshold_{Compare::InitialValue()}...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `export`

```

export module infinity_core:emvb_result_handler;

```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)


## G

### `GetDistancePtr`

```

    [[nodiscard]] auto GetDistancePtr() { return std::move(reservoir_distance_ptr_); }

```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `GetIdPtr`

```

    [[nodiscard]] auto GetIdPtr() { return std::move(reservoir_id_ptr_); }

```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `GetSize`

```

    [[nodiscard]] auto GetSize() const { return size_; }

```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `GetThreshold`

```

    [[nodiscard]] auto GetThreshold() const { return threshold_; }

```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `get`

```
    void Add(DistType distance, auto &&id) {
        auto q_id_distance = reservoir_distance_ptr_.get();
        auto q_id_id = reservoir_id_ptr_.get(...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)


## H

### `heap`

```
// EMVB needs move-only ID support
// EMVB only use min heap
template <typename DistType, typename ID>
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)


## I

### `IDType`

```
    using DistanceType = DistType;
    using IDType = ID;
    inline static bool Compare(DistanceType a, DistanceType b) { return a < b; }
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `InitialValue`

```
    inline static bool Compare(DistanceType a, DistanceType b) { return a < b; }
    static constexpr DistanceType InitialValue() { return std::numeri...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `id_ptr`

```
    std::unique_ptr<DistType[]> reservoir_distance_ptr_;
    std::unique_ptr<ID[]> reservoir_id_ptr_;

```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `id_result`

```
            const auto dis_result = distance_ptr - 1;
            const auto id_result = id_ptr - 1;
            for (u32 index = result_size / 2; ind...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `ids`

```
template <typename Compare, typename DistType, typename ID>
inline u32 compress_array(DistType *vals, ID *ids, const u32 n, DistType thresh, u32 n_eq)...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `import`

```

import :infinity_exception;

```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `index`

```
template <typename Compare>
inline void EMVBHeapifyDown(typename Compare::DistanceType *distance, typename Compare::IDType *id, const u32 size, u32 in...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `infinity`

```

export module infinity_core:emvb_result_handler;

```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:emvb_result_handler;

```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `infinity_exception`

```

import :infinity_exception;

```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `inline`

```
    using IDType = ID;
    inline static bool Compare(DistanceType a, DistanceType b) { return a < b; }
    static constexpr DistanceType InitialValue...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `int`

```
    u32 q = 0;
    for (int it = 0; it < 200; ++it) {
        count_lt_and_eq<Compare>(vals, n, thresh, n_lt, n_eq);
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `lowest`

```
    inline static bool Compare(DistanceType a, DistanceType b) { return a < b; }
    static constexpr DistanceType InitialValue() { return std::numeri...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)


## M

### `make_unique_for_overwrite`

```
        }
        reservoir_distance_ptr_ = std::make_unique_for_overwrite<DistType[]>(capacity_);
        reservoir_id_ptr_ = std::make_unique_for_ov...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `max`

```
    struct CompareReverse {
        static constexpr DistanceType InitialValue() { return std::numeric_limits<DistanceType>::max(); }
    };
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `median3`

```
template <typename DistType>
inline DistType median3(DistType a, DistType b, DistType c) {
    if (a > b) {
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `min`

```
// EMVB needs move-only ID support
// EMVB only use min heap
template <typename DistType, typename ID>
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `module`

```

export module infinity_core:emvb_result_handler;

```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `move`

```

// EMVB needs move-only ID support
// EMVB only use min heap
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)


## N

### `n_eq`

```
template <typename Compare, typename DistType>
inline void count_lt_and_eq(const DistType *vals, const u32 n, DistType thresh, u32 &n_lt, u32 &n_eq) {...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `n_eq_extra`

```
    }
    const u32 n_eq_extra = q - n_lt;
    auto wp = compress_array<Compare>(vals, ids, n, thresh, n_eq_extra);
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `n_lt`

```
template <typename Compare, typename DistType>
inline void count_lt_and_eq(const DistType *vals, const u32 n, DistType thresh, u32 &n_lt, u32 &n_eq) {...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `needs`

```

// EMVB needs move-only ID support
// EMVB only use min heap
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `new_thresh`

```
        }
        DistType new_thresh = sample_threshold_median3<Compare>(vals, n, thresh_inf, thresh_sup);
        if (new_thresh == thresh_inf) {
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] auto GetThreshold() const { return threshold_; }

```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `numeric_limits`

```
    inline static bool Compare(DistanceType a, DistanceType b) { return a < b; }
    static constexpr DistanceType InitialValue() { return std::numeri...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `only`

```

// EMVB needs move-only ID support
// EMVB only use min heap
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)


## P

### `partition_median3`

```
template <typename Compare, typename DistType, typename ID>
inline DistType partition_median3(DistType *vals, ID *ids, const u32 n, const u32 q_min, c...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `public`

```

public:
    explicit EMVBReservoirResultHandlerT(const u32 top_k) : top_k_{top_k}, capacity_{2 * top_k}, size_{0}, threshold_{Compare::InitialValue()...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)


## Q

### `q_id_distance`

```
    void Add(DistType distance, auto &&id) {
        auto q_id_distance = reservoir_distance_ptr_.get();
        auto q_id_id = reservoir_id_ptr_.get(...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `q_id_id`

```
        auto q_id_distance = reservoir_distance_ptr_.get();
        auto q_id_id = reservoir_id_ptr_.get();
        if (Compare::Compare(threshold_, d...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `q_max`

```
template <typename Compare, typename DistType, typename ID>
inline DistType partition_median3(DistType *vals, ID *ids, const u32 n, const u32 q_min, c...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `q_min`

```
template <typename Compare, typename DistType, typename ID>
inline DistType partition_median3(DistType *vals, ID *ids, const u32 n, const u32 q_min, c...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `q_out`

```
template <typename Compare, typename DistType, typename ID>
inline DistType partition_median3(DistType *vals, ID *ids, const u32 n, const u32 q_min, c...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `reservoir_distance_ptr_`

```
    DistType threshold_;
    std::unique_ptr<DistType[]> reservoir_distance_ptr_;
    std::unique_ptr<ID[]> reservoir_id_ptr_;
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `reservoir_id_ptr_`

```
    std::unique_ptr<DistType[]> reservoir_distance_ptr_;
    std::unique_ptr<ID[]> reservoir_id_ptr_;

```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `result_size`

```
            const auto size = size_;
            const auto result_size = top_k_;
            const auto distance_ptr = reservoir_distance_ptr_.get();
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `return`

```
    using IDType = ID;
    inline static bool Compare(DistanceType a, DistanceType b) { return a < b; }
    static constexpr DistanceType InitialValue...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `sample_threshold_median3`

```
template <typename Compare, typename DistType>
inline DistType sample_threshold_median3(const DistType *vals, const u32 n, DistType thresh_inf, DistTy...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `size`

```
template <typename Compare>
inline void EMVBHeapifyDown(typename Compare::DistanceType *distance, typename Compare::IDType *id, const u32 size, u32 in...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `size_`

```
    n_lt = n_eq = 0;
    for (size_t i = 0; i < n; ++i) {
        auto v = *(vals++);
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `size_t`

```
    n_lt = n_eq = 0;
    for (size_t i = 0; i < n; ++i) {
        auto v = *(vals++);
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `static`

```
    using IDType = ID;
    inline static bool Compare(DistanceType a, DistanceType b) { return a < b; }
    static constexpr DistanceType InitialValue...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `std`

```
    inline static bool Compare(DistanceType a, DistanceType b) { return a < b; }
    static constexpr DistanceType InitialValue() { return std::numeri...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `struct`

```
template <typename DistType, typename ID>
struct EMVBCompareMin {
    using DistanceType = DistType;
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `sub`

```
    auto tmp_i = std::move(id[index]);
    for (u32 sub; (sub = (index << 1)) <= size; index = sub) {
        if (sub + 1 <= size && Compare::Compare(...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `support`

```

// EMVB needs move-only ID support
// EMVB only use min heap
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `swap`

```
    if (a > b) {
        std::swap(a, b);
    }
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)


## T

### `template`

```
// EMVB only use min heap
template <typename DistType, typename ID>
struct EMVBCompareMin {
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `thresh`

```
template <typename Compare, typename DistType>
inline void count_lt_and_eq(const DistType *vals, const u32 n, DistType thresh, u32 &n_lt, u32 &n_eq) {...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `thresh_inf`

```
template <typename Compare, typename DistType>
inline DistType sample_threshold_median3(const DistType *vals, const u32 n, DistType thresh_inf, DistTy...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `thresh_sup`

```
template <typename Compare, typename DistType>
inline DistType sample_threshold_median3(const DistType *vals, const u32 n, DistType thresh_inf, DistTy...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `threshold_`

```
template <typename Compare, typename DistType>
inline DistType sample_threshold_median3(const DistType *vals, const u32 n, DistType thresh_inf, DistTy...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `tmp_d`

```
    }
    auto tmp_d = distance[index];
    auto tmp_i = std::move(id[index]);
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `tmp_i`

```
    auto tmp_d = distance[index];
    auto tmp_i = std::move(id[index]);
    for (u32 sub; (sub = (index << 1)) <= size; index = sub) {
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `top_k`

```
    using ID = typename Compare::IDType;
    u32 top_k_;
    u32 capacity_;
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `top_k_`

```
    using ID = typename Compare::IDType;
    u32 top_k_;
    u32 capacity_;
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `typename`

```
// EMVB only use min heap
template <typename DistType, typename ID>
struct EMVBCompareMin {
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `UnrecoverableError`

```
    if (n_eq != 0) {
        UnrecoverableError("compress_array error: n_eq != 0");
    }
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `u32`

```
template <typename Compare>
inline void EMVBHeapifyDown(typename Compare::DistanceType *distance, typename Compare::IDType *id, const u32 size, u32 in...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `unique_ptr`

```
    DistType threshold_;
    std::unique_ptr<DistType[]> reservoir_distance_ptr_;
    std::unique_ptr<ID[]> reservoir_id_ptr_;
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `using`

```
struct EMVBCompareMin {
    using DistanceType = DistType;
    using IDType = ID;
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `val3`

```
inline DistType sample_threshold_median3(const DistType *vals, const u32 n, DistType thresh_inf, DistType thresh_sup) {
    DistType val3[3];
    u32 ...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `vals`

```
template <typename Compare, typename DistType>
inline void count_lt_and_eq(const DistType *vals, const u32 n, DistType thresh, u32 &n_lt, u32 &n_eq) {...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `void`

```
template <typename Compare>
inline void EMVBHeapifyDown(typename Compare::DistanceType *distance, typename Compare::IDType *id, const u32 size, u32 in...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `while`

```
        const auto id_result = reservoir_id_ptr_.get() - 1;
        while (result_size > 1) {
            std::swap(dis_result[result_size], dis_resul...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_result_handler_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
